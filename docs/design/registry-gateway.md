# Universal Packages: registry gateway design

**Status:** Draft · **Last updated:** 2027-01-02

## Summary

Universal Packages will grow from a push/install CLI into `upkg serve`: a stateless gateway that speaks each ecosystem's native registry protocol and stores packages in OCI registries. Developers keep their normal tools and commands (`npm install`, `pip install`, `dotnet restore`). The only change is the registry URL in their existing config.

### Goals

- Private package hosting on any OCI registry (GHCR, ECR, ACR, Harbor, Docker Hub) with no other infrastructure.
- Pull-through to public registries (npmjs, PyPI, nuget.org) so one registry URL serves everything.
- Native developer experience: dependency names, semver ranges, lockfiles and publish commands unchanged.
- One binary that runs locally, self-hosted by a team, or as a public instance, with the same config shape.
- Safe by default against dependency confusion.

### Non-goals (for now)

- Web UI, search and download statistics.
- A user or account system: the OCI registry's own permissions decide access.
- Replacing public registries outright. That is the long-term vision, not the first milestone.

## Background: the current CLI

Today `upkg` supports npm only, through two commands that wrap the ecosystem's own tooling.

```bash
npm pack && upkg push ghcr.io/org/pkg:1.0.0 --type npm
upkg install ghcr.io/org/pkg:1.0.0 --type npm && npm install
```

`install` pulls the tarball into `.universal-packages/` and rewrites `package.json` to a `file:` dependency. This proves OCI storage works, but developers run into it in several places:

| Limitation | Effect on developers |
| --- | --- |
| Pulled tarballs are not committed | A fresh clone or CI run fails on `npm install` |
| `--type` is required | Extra flag on every command, though it could be detected |
| Name and version parsed from the OCI ref | Scoped packages such as `@acme/sdk` cannot be inferred; repo name must match package name |
| `file:` dependencies in `package.json` | No semver ranges, no dedupe, noisy diffs |
| Manual `npm pack` and `npm install` steps | Two extra commands per push or install |
| Placeholder media types (`application/vnd.test.*`) | Artifacts are not self-describing; hard to change once packages exist |

Most of these disappear if `upkg` speaks the registry protocol instead of editing project files.

## Developer experience principles

Where a package is stored is infrastructure, like DNS. It never shows up in how developers refer to packages.

1. **Names stay native.** A dependency reads `"@acme/sdk": "^1.2.0"`, exactly as it would on npmjs.
2. **Commands stay native.** `npm install`, `npm update` and `npm publish` work unchanged. The same holds for pip, NuGet and Go.
3. **Configure once, in the ecosystem's own config file.** The only change is a registry URL in `~/.npmrc`, `pip.conf` or `NuGet.Config`, set per machine or committed per project.
4. **Lockfiles stay normal and portable.** Local and hosted gateways serve identical URL paths, so `package-lock.json` works with either.
5. **Errors explain the fix.** A missing package says which config line would resolve it, not a bare 404.

A typical day with a project that uses an OCI-hosted package:

```bash
git clone github.com/me/app && cd app
npm install              # .npmrc points at the gateway
npm install @acme/sdk    # same command as always
npm publish              # gateway pushes to ghcr.io/acme/npm/sdk:1.3.0
```

## Architecture

One `upkg serve` process listens on one port and routes by path to a protocol adapter per ecosystem (`/npm/`, `/pypi/simple/`, `/nuget/v3/`, `/go/`). Each adapter translates two questions into OCI operations: "which versions of X exist" becomes a tag listing, and "give me X at 1.2.3" becomes a blob pull.

```mermaid
flowchart LR
    subgraph clients ["Clients: native config and commands"]
        npm[npm / pnpm / yarn]
        pip[pip / uv / poetry]
        nuget[dotnet / NuGet]
        go[go]
    end

    subgraph gateway ["upkg serve (stateless, no database)"]
        npmA[npm adapter]
        pypiA[PyPI adapter]
        nugetA[NuGet adapter]
        goA[GOPROXY adapter]
        resolver["Resolver<br/>1. project config<br/>2. gateway mappings<br/>3. domain (later)<br/>4. upstream<br/><i>private names never fall back upstream</i>"]
    end

    oci[("OCI registries<br/>GHCR, ECR, ACR,<br/>Harbor, Docker Hub")]
    upstream[("Public upstreams<br/>npmjs, PyPI, NuGet,<br/>Go module proxy")]

    npm --> npmA
    pip --> pypiA
    nuget --> nugetA
    go --> goA
    npmA --> resolver
    pypiA --> resolver
    nugetA --> resolver
    goA --> resolver
    resolver -- private --> oci
    resolver -- public --> upstream
```

A shared resolver decides where each name lives. Private names resolve only to OCI, and everything else is forwarded to the public upstream. The existing `PackageHandler` interface becomes the adapter layer.

## Naming and resolution

The registry URL carries the OCI location, so the gateway needs no per-scope config and the developer writes only standard npm config lines.

```ini
# ~/.npmrc or a committed project .npmrc
registry=https://upkg.example/npm/                              # pull-through to npmjs
@acme:registry=https://upkg.example/npm/oci/ghcr.io/acme/npm/    # @acme lives in OCI
```

- **`/npm/oci/<location>/`** serves packages from that OCI namespace only. It never falls back to a public registry, so a look-alike public package cannot be substituted. This rules out dependency confusion by construction.
- **`/npm/`** forwards to the configured upstream (npmjs by default). Upstream metadata is returned unchanged, so tarball downloads go directly to the upstream.
- **Package to repository mapping** is by convention: `@acme/sdk` under `ghcr.io/acme/npm/` is the repository `ghcr.io/acme/npm/sdk`, and its versions are the repository's tags.
- **npm never sends its config to the registry.** So the mapping must live in the URL (or in the gateway's own config), never in custom `.npmrc` keys.

### Who maintains the mapping

| Stage | Who | How |
| --- | --- | --- |
| v1, individual | Developer | One `@scope:registry=` line per OCI scope, as with any private npm registry |
| v1, team | Team | Committed project `.npmrc`, or mappings in the team gateway's config |
| Later | Publisher | Domain-based resolution; consumers configure nothing (see [Long-term vision](#long-term-vision-public-packages-on-oci)) |

### Known limitation: transitive OCI dependencies

If `@acme/sdk` depends on another OCI-hosted package `@bob/util`, the consumer must also map `@bob`. The gateway cannot tell which package triggered a request. For private use this is acceptable, because an organisation controls its own scopes. The gateway should return an actionable error: "`@bob/util` is not on npmjs. If it is hosted on OCI, add `@bob:registry=…`".

## Ecosystem fit

Every major ecosystem has a config file that sets where packages come from, so the model carries over. What differs is whether the client can route by package name. Where it cannot, routing moves into the gateway's config.

| Ecosystem | Where it is set | Routes by name | Protocol effort | Fit |
| --- | --- | --- | --- | --- |
| npm, pnpm, yarn | `.npmrc` (`@scope:registry=`) | Yes, by scope | Moderate (packument metadata) | Strong |
| NuGet | `NuGet.Config` (package source mapping) | Yes, by name pattern | Highest (v3 service index) | Strong |
| Go | `GOPROXY`, `go env -w` | Yes, module paths are locations | Low | Strong |
| Maven, Gradle | `~/.m2/settings.xml` mirrors | By repository, not name | Moderate | Good |
| pip, uv, poetry | `pip.conf`, `uv.toml`, `pyproject.toml` | No, single index | Low (Simple API, PEP 503/691) | Gateway must be the only index and handle pull-through |
| Cargo | `~/.cargo/config.toml` | Alternate registries appear in `Cargo.toml` | Moderate | Needs source replacement to stay invisible |

pip matters most here: `--extra-index-url` is the classic dependency-confusion hole. For pip, the gateway serves claimed private names from OCI, forwards everything else to PyPI, and never lets a claimed name fall back.

## Artifact format

Each package version is one OCI artifact that describes itself fully, so a gateway, a CLI or a future crawler can use it with no side database. These choices are hard to change once packages are published, so they come first.

- **Media types per ecosystem**, replacing `application/vnd.test.*`. For example, artifact type `application/vnd.upkg.npm.package.v1` with layer `application/vnd.upkg.npm.tarball.v1+gzip`. Exact names are an open question.
- **Original bytes, never repacked.** The layer is exactly what `npm pack` (or the ecosystem's equivalent) produced. npm lockfiles record a sha512 `integrity` hash of the tarball, so identical bytes keep existing lockfiles valid.
- **Metadata in the manifest.** Annotations or a small config blob hold ecosystem, name, version and dependencies. Listing versions then means listing tags and reading manifests, never downloading tarballs.
- **Versions are tags; lockfiles pin digests.** OCI tags can be moved, so anything needing reproducibility records the manifest digest.
- **Room for signatures.** Signatures, SBOMs and provenance attach through the OCI referrers API (for example cosign). Verification can come later without a format change.

## Auth and deployment

The gateway keeps no state of its own: all package data lives in OCI. It is one binary with no database, easy to self-host, and the public instance is just one deployment of it.

| Mode | Command | Credentials | Use |
| --- | --- | --- | --- |
| Local | `upkg serve` (or a background service via `upkg setup`) | Developer's own, from the Docker credential store | Private packages on a developer machine |
| Per command | `upkg exec -- npm install` | Developer's or CI's own | CI, or no background process |
| Team | `docker run … upkg serve --config team.yaml` | Passthrough of each client's token | Shared gateway for an organisation |
| Public | Same image, no credentials | Anonymous pulls only | Public OCI packages and pull-through, no install for consumers |

```yaml
# team.yaml (all fields optional)
upstreams:
  npm: https://registry.npmjs.org
  pypi: https://pypi.org/simple
sources:            # server-side mappings; required for pip
  pypi:
    "acme-*": ghcr.io/acme/pypi
auth: passthrough   # forward each client's token to the OCI registry
cache: ./cache      # optional local cache
```

With `auth: passthrough`, the token npm or pip already sends is handed to the OCI registry. GHCR, ECR or ACR permissions then decide who can read and publish, and the gateway never manages users.

## Long-term vision: public packages on OCI

The long-term aim is for public projects to publish straight to OCI and skip npmjs, PyPI and nuget.org entirely. Go shows a decentralised package ecosystem can work, and Homebrew and Helm already distribute through OCI registries.

A public registry provides four things that an OCI-native ecosystem must replace:

| Public registry provides | OCI-native answer |
| --- | --- |
| One global namespace | Names tied to domain or registry ownership |
| Immutable versions | Digest-pinned lockfiles, possibly a public checksum log |
| Trust and moderation | Signatures and provenance via OCI referrers |
| Discovery | An optional index that crawls artifacts rather than hosting them |

### Resolving names without consumer config

- **Domain-verified scopes (preferred as the authority).** `@acme.dev/sdk` resolves through `https://acme.dev/.well-known/upkg` to `ghcr.io/acme/npm`. Whoever controls the domain controls the scope. Dots in npm scope names need verifying.
- **Publisher resolution maps (a performance hint).** At publish time, `upkg push` records where each OCI-hosted dependency lives as an annotation. Risk: two packages can map one name to different locations.
- **A central name index (possible convenience).** Maps short scopes to locations and stores no packages, but reintroduces a central service.

### Adoption path

- **Dual publishing.** `upkg push --also-npm` keeps OCI canonical and mirrors to npmjs, so projects move at no risk.
- **Public gateway.** Consumers set one `registry=` URL and install nothing.

The v1 resolver is built as a chain so domain resolution slots in later: project config, then team or gateway mappings, then domain resolution (future), then upstream pull-through.

## Open questions

- [ ] How should `npm publish` to the gateway work: auth, version conflicts, and which OCI location a publish targets?
- [ ] Exact media type and annotation names for each ecosystem.
- [ ] Does npm's `replace-registry-host` behaviour keep lockfiles portable between a local gateway and the hosted one?
- [ ] Fixed default port for the local gateway (4873 is common for local npm registries).
- [ ] Cache policy for upstream metadata and for OCI tag listings.
- [ ] Is a dot valid in an npm scope name, for domain-verified scopes?
- [ ] How the gateway presents dist-tags (`latest`, `next`) and deprecation through OCI tags and annotations.
- [ ] Rate limits and bandwidth costs for the public instance.
- [ ] Should the existing `push` and `install` commands remain, and in what form?

## Roadmap

```mermaid
flowchart TB
    p1["<b>1. Foundations</b><br/>Self-describing artifact format: media types, annotations, digest pinning<br/>Fix docs and naming; end-to-end test against a local registry"]
    g1{{"Gate: artifact format agreed and frozen"}}
    p2["<b>2. npm gateway prototype</b><br/>upkg serve with a read-only npm adapter, OCI location in the URL<br/>Pull-through to npmjs, local credentials, upkg exec for CI"]
    g2{{"Gate: a real project installs with a normal lockfile, locally and in CI"}}
    p3["<b>3. Publish and deploy</b><br/>npm publish through the gateway, passthrough auth<br/>Container image for self-hosting; public instance goes live"]
    g3{{"Gate: self-hosted and public instances running"}}
    p4["<b>4. More ecosystems</b><br/>PyPI adapter with server-side mappings (forces the single-index design)<br/>Then NuGet and GOPROXY adapters"]
    g4{{"Gate: PyPI works end to end with pull-through"}}
    p5["<b>5. Public OCI packages</b><br/>Domain-based resolution and signature verification<br/>Dual publishing to OCI and npmjs (upkg push --also-npm)"]

    p1 --> g1 --> p2 --> g2 --> p3 --> g3 --> p4 --> g4 --> p5
```

Phase 2 is the key experiment: if npm works smoothly through the gateway, each later ecosystem is a protocol adapter rather than new project-file logic.
