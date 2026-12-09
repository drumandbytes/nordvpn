# CLAUDE.md

## Project Overview

A minimal, actively-rebuilt Docker image (`ghcr.io/drumandbytes/nordvpn`) wrapping the official NordVPN Linux client on distroless, since the community alternatives are years stale. Three-stage `Dockerfile`: install the real `.deb` + OS deps on `debian:trixie-slim`, compile a small Go `entrypoint` (`main.go`) to replace the old shell entrypoint/healthcheck (distroless has no shell), copy only the needed binaries/libs onto `gcr.io/distroless/base-debian13`. See [README.md](README.md) for usage/env vars and the Dockerfile's own comments for the exact file-list/multiarch rationale (hard-won: things like `nft`, `sysctl`, `ps` were added only after a specific code path broke at runtime).

## Quick Start

```bash
go build -o entrypoint .
go vet ./...
docker build -t nordvpn .
```

CI (`validate.yml`) runs `drumandbytes/reusable-actions` go-ci + a smoke test that boots the built image with no config and checks it doesn't crash. `validate.yml` also runs `scripts/cli-check.sh` (every CLI verb the entrypoint/README uses still exists; amd64 + arm64) and, as its own workflow `live-test.yml`, `scripts/live-test.sh` (real login, NordLynx, post-quantum, OpenVPN UDP+TCP connect, Meshnet). It runs on push to main, nightly and by hand, never on PRs, and it gates publishing: `build.yml` (release tags) waits for a green Live test run on the tagged commit (the push-to-main run; the tag ref itself can't read the Environment secret), so a release image only ships after one (a failed one leaves the tag unpublished; re-run the Build run once fixed): `NORDVPN_TOKEN` lives in the `live-test` Environment, restricted to `main`, so PR code can't read it. A broken client release is therefore caught after merge, not before. A major client bump makes `upstream-check` open a draft PR so it can't auto-merge.

The Trivy image scan is its own workflow (`security.yml`: PRs plus a weekly run on main), kept out of `validate.yml` so a CVE can't block every Dependabot merge; auto-merge gates on Validate.

## `upstream.lock`: read this before touching it

The Dockerfile pins almost nothing on purpose: `nordvpn`, `iptables`, `iproute2`, `wireguard-tools`, `nftables` install unpinned from their apt channels so the image always ships whatever's currently in NordVPN's `stable` channel and current Debian trixie. That's correct for a VPN client but means the same Dockerfile builds a different image week to week with no commit to hang a version off.

`upstream.lock` is **not a build pin**: nothing reads it at build time. It's a fingerprint of every upstream input that can change the image (nordvpn client version, apt package versions from trixie/trixie-security for every tool and lib copied out of deb-builder, package versions read from the `distroless/base-debian13` image itself, and the Go toolchain version), used purely for *drift detection*. Versions only, never image digests: base images get rebuilt with identical contents, and each digest change used to cut a release.

- `scripts/upstream-lock.sh` recomputes the fingerprint from live sources.
- `.github/workflows/upstream-check.yml` runs it daily, diffs against the committed `upstream.lock`, and if anything moved, opens a PR (as `dnb-robot[bot]`) updating `upstream.lock` and `.nordvpn-version`.
- Merging that PR is what triggers a release: release-please cuts a patch, `build.yml` publishes a new semver image tag.

**Don't hand-edit `upstream.lock`.** It should only ever change via that automated PR. If you need to force a re-check, run `./scripts/upstream-lock.sh` locally and compare, or trigger the `Upstream check` workflow manually (`workflow_dispatch`); don't just bump values by hand.

## Conventions

- Commits: Conventional Commits (`fix(deps):`, `feat:`, `chore(ci):`); release-please reads them for versioning/`CHANGELOG.md`. No `Co-Authored-By` trailers.
- `main` stays releasable; release-please and upstream-check PRs auto-merge via `drumandbytes/reusable-actions`.
- Every published image carries a signed SLSA provenance attestation (see README's "Verifying the image").
