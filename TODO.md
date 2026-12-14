# kle-oss-packages TODO

Status: the `pinp` package definition exists and builds locally through a generated Makefile. Committed bundle integration remains pending. See `../DETAILS.md` for the design baseline and canonical decisions/deferrals (§16), and `../AGENTS.md` for workspace rules.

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
- The release URL, version, and hardcoded SHA-256 are pinned together in committed package metadata and updated together; the checksum is ordinary metadata, not an ARG or a same-origin `*.sha256` asset.
- amd64 only initially; arm64 is deferred, and unsupported targets must fail explicitly (§16, item 12).

### Tasks

- [x] Create `pinp/` with `INFO.yaml`, `ARG.yaml`, and `Containerfile`; add `overlay/` only if actually needed.
- [x] In `INFO.yaml`: `name: pinp`, version/revision matching `v0.0.0-test1`, no build dependencies, and one raw passthrough output pointing at the downloaded archive (exact schema field belongs to schema design).
- [x] In `Containerfile`: use `ARG BASE_IMAGE` with `FROM ${BASE_IMAGE}` so the target supplies the base image; download the release tarball inside the Containerfile and verify the hardcoded SHA-256 before publishing.
- [x] Pin the release URL, version, and hardcoded SHA-256 together in the package definition; update all three on release bumps (§16, item 10).
- [x] Publish the archive byte-identically to the upstream `.tar.gz` as a raw passthrough artifact; no `.tar.zst` wrapper (§16, item 11).
- [x] Document how to update the version, URL, and checksum for a future upstream release.
- [ ] Once the `klepkg` end-to-end fixture works, reference this repository from `kle-oss-bundle`, verify, generate, and run `make build PACKAGE=pinp`.

### Open questions

None. The checksum, download, passthrough, and arm64 questions are settled or deferred; see `../DETAILS.md` §16. Configured values reaching packages remain deferred there (§16, item 5) and are not a `pinp` decision.
