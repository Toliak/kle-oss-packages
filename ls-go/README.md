# ls-go

Static Linux builds of [`acarl005/ls-go`](https://github.com/acarl005/ls-go).

## Pin

| Item | Value |
| ---- | ----- |
| Version | `v1.0.2` |
| Commit | `29066878b772c55ce6347eed04859e2a1338872b` |
| Source archive SHA-256 | `d492be8ee7b0ba0156ae338580d17c3f0419ec275b5d0fe920735cb23731fd27` |
| Builder image | `docker.io/library/golang:1.24-bookworm@sha256:1a6d4452c65dea36aac2e2d606b01b4a029ec90cc1ae53890540ce6173ea77ac` |

The source archive is `https://github.com/acarl005/ls-go/archive/<commit>.tar.gz`.
`ARG.yaml` owns the commit, archive checksum, and builder-image pin; a bundle may
override them as `ls-go/LS_GO_COMMIT`, `ls-go/LS_GO_SOURCE_SHA256`, and
`ls-go/LS_GO_BUILDER_IMAGE`. Update all pins together on an upstream bump.

## Output

Single explicit output `archive`, declared as a raw file:

- Container path: `/out/ls-go.tar.zst`
- Published filename: `ls-go.tar.zst`

The Containerfile creates the archive inside its build stage from the rootfs:

- `/usr/bin/ls-go` (mode `0755`)
- `/usr/share/licenses/ls-go/LICENSE`

The build stage installs `tar` and `zstd` into the builder image and produces the
final `.tar.zst` itself; the host performs no archiving. The binary is compiled
with `CGO_ENABLED=0` for `KLEPKG_ARTIFACT_OS` and `KLEPKG_ARTIFACT_ARCH`. The
build stage executes on `KLEPKG_BUILD_PLATFORM`, and the build fails unless the
resulting ELF has no interpreter and matches the expected machine architecture.
Supported artifact/build platforms are `linux/amd64` and `linux/arm64` under
the `debian` build family.
