# kle-oss-packages TODO

Status: the `pinp` package definition exists and builds locally through a generated Makefile. See `../DETAILS.md` for the design baseline and canonical decisions/deferrals (§16), and `../AGENTS.md` for workspace rules.

Package definitions must not depend on bundle-local paths; a package should be usable by more than one bundle.

## Create the `pinp` package

Goal: the first real package, and deliberately the smallest one. It is a download-and-republish package — no compilation, no build dependencies. It exercises artifact acquisition, checksum verification, and a single-file passthrough output.

- Upstream repository: https://github.com/Toliak/podman-in-podman
- Release asset: https://github.com/Toliak/podman-in-podman/releases/download/v0.0.0-test1/pinp-linux-amd64.tar.gz
- Mechanism: download that artifact and verify its checksum. That is all.
- Output: the **same** `.tar.gz` archive, declared as one named artifact (passthrough).

### Settled decisions

- Download happens inside the `Containerfile`; build-time source fetch is allowed. `init`-time prefetch and hermetic offline builds are deferred (§16, item 10).
- Output is a raw single-file passthrough artifact: the same `.tar.gz` is published byte-identically, not wrapped in `.tar.zst`; dependents receive a file, not an extracted tree (§16, item 11).
- The release URL pattern, version, and SHA-256 defaults are pinned together in committed package metadata (`ARG.yaml`/`INFO.yaml`) and updated together; `PINP_VERSION` and `PINP_SHA256` are non-secret build ARGs that bundles may override; the checksum is not fetched from a same-origin `*.sha256` asset.
- amd64 only initially; arm64 is deferred, and unsupported targets must fail explicitly (§16, item 12).

### Tasks

- [x] Create `pinp/` with `INFO.yaml`, `ARG.yaml`, and `Containerfile`; add `overlay/` only if actually needed.
- [x] In `INFO.yaml`: `name: pinp`, version/revision matching `v0.0.0-test1`, no build dependencies, and one raw passthrough output pointing at the downloaded archive (exact schema field belongs to schema design).
- [x] In `Containerfile`: use `ARG BASE_IMAGE` with `FROM ${BASE_IMAGE}` so the target supplies the base image; download the release tarball inside the Containerfile and verify the SHA-256 from the `PINP_SHA256` ARG before publishing.
- [x] Pin the release URL pattern, version, and SHA-256 defaults together in `ARG.yaml`; update all three on release bumps (§16, item 10).
- [x] Publish the archive byte-identically to the upstream `.tar.gz` as a raw passthrough artifact; no `.tar.zst` wrapper (§16, item 11).
- [x] End the Containerfile in an artifact-only `scratch` stage suitable for `podman build --output`.
- [x] Document how to update the version, URL, and checksum for a future upstream release.

### Open questions

None. The checksum, download, passthrough, and arm64 questions are settled or deferred; see `../DETAILS.md` §16. Configured values reaching packages remain deferred there (§16, item 5) and are not a `pinp` decision.
