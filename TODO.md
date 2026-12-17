# kle-oss-packages TODO

Status: the `pinp` and `ls-go` package definitions exist and build locally through a generated Makefile. See `../klepkg/docs/design.md` for the design baseline and canonical decisions/deferrals (§16), and `../AGENTS.md` for workspace rules.

Package definitions must not depend on bundle-local paths; a package should be usable by more than one bundle.

## Create the `pinp` package

Goal: the first real package, and deliberately the smallest one. It is a download-and-republish package — no compilation, no build dependencies. It exercises artifact acquisition, checksum verification, and a single-file passthrough output.

- Upstream repository: https://github.com/Toliak/podman-in-podman
- Release asset: https://github.com/Toliak/podman-in-podman/releases/download/v0.0.0-test1/pinp-linux-amd64.tar.gz
- Mechanism: download that artifact and verify its checksum. That is all.
- Output: the **same** `.tar.gz` archive, declared as one named artifact (passthrough).

### Settled decisions

- Download happens inside the `Containerfile`; build-time source fetch is allowed. `init`-time prefetch and hermetic offline builds are deferred (§16, item 10).
- Output is a raw single-file passthrough artifact: the same `.tar.gz` is published byte-identically; dependents receive a file, not an extracted tree (§16, item 11).
- The release URL pattern, version, and per-architecture SHA-256 defaults are pinned together in committed package metadata (`ARG.yaml`/`INFO.yaml`) and updated together; `PINP_VERSION`, `PINP_SHA256_AMD64`, and `PINP_SHA256_ARM64` are non-secret build ARGs that bundles may override; checksums are not fetched from a same-origin `*.sha256` asset.
- `linux/amd64` and `linux/arm64` are supported; canonical `arm64` maps to upstream `aarch64` asset naming, and unsupported targets must fail explicitly (§16, item 12).

### Tasks

- [x] Create `pinp/` with `INFO.yaml`, `ARG.yaml`, and `Containerfile`; add `overlay/` only if actually needed.
- [x] In `INFO.yaml`: `name: pinp`, version/revision matching `v0.0.0-test1`, no build dependencies, and one raw passthrough output pointing at the downloaded archive (exact schema field belongs to schema design).
- [x] In `Containerfile`: use `ARG BASE_IMAGE` with `FROM ${BASE_IMAGE}` so the target supplies the base image; download the release tarball inside the Containerfile and verify the SHA-256 from the matching architecture ARG before publishing.
- [x] Pin the release URL pattern, version, and per-architecture SHA-256 defaults together in `ARG.yaml`; update all of them on release bumps (§16, item 10).
- [x] Publish the archive byte-identically to the upstream `.tar.gz` as a raw file artifact; no `.tar.zst` wrapper (§16, item 11).
- [x] Support `linux/amd64` and `linux/arm64` with per-architecture checksums and output `path`/`filename` using `${KLEPKG_ARTIFACT_ARCH}`.
- [x] End the Containerfile in an artifact-only `scratch` stage suitable for `podman build --output`.
- [x] Document how to update the version, URL, and checksum for a future upstream release.

### Open questions

None. The checksum, download, passthrough, and arm64 questions are settled or deferred; see `../klepkg/docs/design.md` §16. Configured values reaching packages remain deferred there (§16, item 5) and are not a `pinp` decision.


## Create the `ls-go` package

- [x] Pin upstream `v1.0.2` commit `29066878b772c55ce6347eed04859e2a1338872b`, source archive SHA-256, and multi-architecture Go builder image.
- [x] Build static `linux/amd64` and `linux/arm64` binaries from source with `CGO_ENABLED=0` using reserved build/artifact platform ARGs.
- [x] Assert ELF architecture and absence of `PT_INTERP`; create the `.tar.zst` archive inside the Containerfile and declare it as an explicit file output containing the binary and MIT license.
- [x] Declare explicit Containerfile selector for the Debian family over both artifact and build platforms.
