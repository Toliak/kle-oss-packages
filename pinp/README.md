# pinp

Package definition for the pinned `pinp` release artifact. This is the first
real package in `kle-oss-packages` and intentionally the smallest: it downloads
a published release archive, verifies it, and republishes the exact bytes.

## Upstream

- Repository: <https://github.com/Toliak/podman-in-podman>
- Release: `v0.0.0-test1`

## Pins

The following values are pinned together by default and must always be kept in sync:

| Item | Value |
| ---- | ----- |
| Version | `v0.0.0-test1` |
| URL pattern | `https://github.com/Toliak/podman-in-podman/releases/download/<version>/pinp-linux-<upstream-arch>.tar.gz` |
| `linux/amd64` SHA-256 | `52f096add0108f8cbc1af9a784d0af3b09b70934681a6ec5bd01e2011bd00b2b` |
| `linux/arm64` SHA-256 | `3c4c6a6f60287b416a338bab50be24165c1bbfada2325ac5de623e3825dbb54e` |

Upstream asset names are `pinp-linux-amd64.tar.gz` and
`pinp-linux-aarch64.tar.gz`; the package maps canonical `arm64` to the upstream
`aarch64` asset.

`ARG.yaml` declares `PINP_VERSION`, `PINP_SHA256_AMD64`, and
`PINP_SHA256_ARM64` defaults (checksums are validated as 64 lowercase hex
characters); the Containerfile uses those ARGs to construct the URL and verify
the download. A bundle may override them with `pinp/PINP_VERSION`,
`pinp/PINP_SHA256_AMD64`, or `pinp/PINP_SHA256_ARM64` in `bundle-config.yaml`.
`INFO.yaml` records the package version/revision metadata.

## Supported target and platform

- The Containerfile selector covers the `debian` family for artifact platforms
  `linux/amd64` and `linux/arm64`, and build platforms `linux/amd64` and
  `linux/arm64`. On an amd64 host, an arm64 target can be built without
  emulation because the package only downloads and republishes bytes; the build
  selects the host-native `debian-amd64` environment.
- Unsupported targets must fail explicitly rather than silently falling back to
  amd64.

## Output

Single output named `archive`, declared as a raw file output:

- Container path: `/out/pinp-linux-${KLEPKG_ARTIFACT_ARCH}.tar.gz`
- Published filename: `pinp-linux-${KLEPKG_ARTIFACT_ARCH}.tar.gz`

The `${KLEPKG_ARTIFACT_ARCH}` placeholder expands per node, producing
`pinp-linux-amd64.tar.gz` or `pinp-linux-arm64.tar.gz`. The downloaded upstream
`.tar.gz` is published byte-identically. Dependents that select this artifact
receive the file itself at `archive/<filename>`, not an extracted tree. The
Containerfile ends in an artifact-only `scratch` stage suitable for
`podman build --output`.

## How the checksum is verified

The Containerfile downloads the selected upstream asset with `curl`, writes the
configured matching SHA-256 ARG to a `.sha256` file, and runs `sha256sum -c`
**before** moving the file to `/out`. A mismatch fails the build; nothing is
published on failure. Both checksum ARGs are non-secret build ARGs.

## Updating on a release bump

When upstream publishes a new release, update **all four** pinned values
together and in the same change:

1. `INFO.yaml` — set `version` to the new release tag (e.g. `v0.0.0-test2`).
2. `ARG.yaml` — set `PINP_VERSION` default to the new release tag.
3. `ARG.yaml` — replace `PINP_SHA256_AMD64` and `PINP_SHA256_ARM64` with the
   checksums of the new assets. Obtain them from the upstream release notes or
   `SHA256SUMS`, or verify locally with:

   ```sh
   for arch in amd64 aarch64; do
       curl -fsSL -O \
           "https://github.com/Toliak/podman-in-podman/releases/download/<tag>/pinp-linux-${arch}.tar.gz"
       sha256sum "pinp-linux-${arch}.tar.gz"
   done
   ```

Never update only part of the set; a partial update will fail checksum
verification and is not a valid package revision.
