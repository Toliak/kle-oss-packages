# pinp

Package definition for the pinned `pinp` release artifact. This is the first
real package in `kle-oss-packages` and intentionally the smallest: it downloads
a published release archive, verifies it, and republishes the exact bytes.

## Upstream

- Repository: <https://github.com/Toliak/podman-in-podman>
- Release: `v0.0.0-test1`

## Pin

The following three values are pinned together and must always be kept in sync:

| Item     | Value |
| -------- | ----- |
| Version  | `v0.0.0-test1` |
| URL      | `https://github.com/Toliak/podman-in-podman/releases/download/v0.0.0-test1/pinp-linux-amd64.tar.gz` |
| SHA-256  | `52f096add0108f8cbc1af9a784d0af3b09b70934681a6ec5bd01e2011bd00b2b` |

The URL lives in `Containerfile`; the digest is hardcoded in `Containerfile`;
the version lives in both `INFO.yaml` (`version`) and the download URL.

## Supported target and platform

- **amd64 only** for now. The package consumes the upstream `linux-amd64`
  asset.
- arm64 support is deferred until an upstream arm64 asset and its checksum
  exist. Unsupported targets must fail explicitly rather than silently falling
  back to amd64.

## Output

Single output named `archive`, declared as a **raw passthrough** artifact:

- Container path: `/out/pinp-linux-amd64.tar.gz`
- Published filename: `pinp-linux-amd64.tar.gz`

The downloaded `.tar.gz` is published byte-identically. It is **not** wrapped
in a `.tar.zst`; dependents that select this artifact receive the file itself,
not an extracted tree. The Containerfile ends in an artifact-only `scratch`
stage suitable for `podman build --output`.

## How the checksum is verified

The `Containerfile` downloads the archive with `curl`, writes the hardcoded
digest to a `.sha256` file, and runs `sha256sum -c` **before** moving the file
to `/out`. A mismatch fails the build; nothing is published on failure. The
digest is ordinary metadata and is never passed as a build ARG.

## Updating on a release bump

When upstream publishes a new release, update **all three** pinned values
together and in the same change:

1. `INFO.yaml` — set `version` to the new release tag (e.g. `v0.0.0-test2`).
2. `Containerfile` — update the download URL to the new version's asset.
3. `Containerfile` — replace the hardcoded SHA-256 with the checksum of the new
   asset. Obtain it from the upstream release notes, or verify locally with:

   ```sh
   curl -fsSL -o pinp-linux-amd64.tar.gz \
       https://github.com/Toliak/podman-in-podman/releases/download/<tag>/pinp-linux-amd64.tar.gz
   sha256sum pinp-linux-amd64.tar.gz
   ```

Never update only one of the three; a partial update will fail the checksum
verification and is not a valid package revision.
