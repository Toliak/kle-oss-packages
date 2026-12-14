# kle-oss-packages TODO

Status: no package definitions yet. See `../DETAILS.md` for the design baseline and `../AGENTS.md` for workspace rules.

Package definitions must not depend on bundle-local paths; a package should be usable by more than one bundle.

## Create the `pinp` package

Goal: the first real package, and deliberately the smallest one. It is a download-and-republish package — no compilation, no build dependencies. It exercises artifact acquisition, checksum verification, and a single-file passthrough output.

- Upstream repository: https://github.com/Toliak/podman-in-podman
- Release asset: https://github.com/Toliak/podman-in-podman/releases/download/v0.0.0-test1/pinp-linux-amd64.tar.gz
- Mechanism: download that artifact and verify its checksum. That is all.
- Output: the **same** `.tar.gz` archive, declared as one named artifact (passthrough).

### Tasks

- [ ] Create `pinp/` with `INFO.yaml`, `ARG.yaml`, and `Containerfile`; add `overlay/` only if actually needed.
- [ ] In `INFO.yaml`: `name: pinp`, version/revision matching `v0.0.0-test1`, no build dependencies, and one output pointing at the downloaded archive.
- [ ] In `Containerfile`: use `ARG BASE_IMAGE` with `FROM ${BASE_IMAGE}` so the target supplies the base image; download the release tarball and verify its checksum before publishing.
- [ ] Record the download URL and checksum handling in the package definition (`ARG.yaml` / `INFO.yaml`) according to the finalized schema.
- [ ] Publish the archive byte-identically to the upstream `.tar.gz`; do not repack into `.tar.zst` for this package.
- [ ] Document how to update the version, URL, and checksum for a future upstream release.
- [ ] Once the `klepkg` end-to-end fixture works, reference this repository from `kle-oss-bundle`, verify, generate, and run `make build PACKAGE=pinp`.

### Open questions

- Where does the expected checksum come from: a hardcoded value in the package definition, an `ARG`, or a companion release asset such as `*.sha256`? No checksum value or URL has been provided yet.
- The asset covers `linux-amd64` only. Does the package gain an `arm64` artifact, and is that expressed with per-target Containerfiles (`debian.Containerfile`, `arch.Containerfile`) or a target-driven URL?
- Does the download happen inside the Containerfile (network during build), or should `klepkg` pre-fetch it as a locked source?
- Does "output is the same archive" mean a **single-file output** rather than a directory, and does passthrough bypass `.tar.zst` packaging? This affects the tool's output contract and must be confirmed.
- How checksums or configured values (e.g. an optional GitHub token) reach packages is deferred by design; do not solve it here.
