# Rolling release

Status: **rule in force, application in progress** (ticket tk-3efbeb).

## The rule

Upstream versions are resolved at build time. No version is maintained by hand
in the repository, so the repository keeps working without maintenance once it
is validated:

- applications fetched at build time, with the version and checksums resolved
  by the build, not edited release after release;
- build tools and the container image resolved from their upstream;
- the LineageOS and device sources follow a branch, not a revision pinned once.

The owner stated the rule on 2026-12-10 (tk-3efbeb): "rolling release
everywhere, never a hand-maintained version pin".

## What is already true

- No APK is committed. `overlay/apps/fetch-apps.sh` downloads Obtainium and
  the emulation pack at build time; a SHA-256 mismatch is fatal and a download
  lands only after its hash matches (`overlay/apps/obtainium.pin`,
  `tests/apps/test.sh`).
- The LineageOS and device projects follow a branch: `lineage-24.0` in
  `manifests/astraloid.xml`, the default of `ASTRALOID_BRANCH` in
  `astraloid`, so `repo sync` follows upstream without a hand edit.
- The build container is declared by `container/Containerfile`; the build
  resolves its contents from the package manager.

## What is not done

- `overlay/apps/obtainium.pin` still holds a version, the asset names and the
  hashes written by hand. Resolving them at build time is the work of
  tk-3efbeb.
- The remaining hand-pinned tools are listed and removed in the same ticket.

## The invariant

A resolved version is never trusted blindly: every fetched artifact is checked
against a hash and a mismatch fails the build. A rolling release moves the
version resolution, not the verification.

## Update 2026-12-11 (tk-3efbeb)

The application half is implemented. `overlay/apps/apps.sources` declares only
upstream repositories, asset-name patterns and license paths.
`overlay/apps/resolve-apps.sh` resolves the latest release from the GitHub
releases API, derives the asset for `TARGET_CPU_ABI`, verifies the published
`sha256:` digest (or a checksum file of the release) and writes
`resolved.pin`. `fetch-apps.sh` downloads and verifies every file, renders the
source offer, and reuses `APPS_PIN` for an offline or reproducible build. The
hand-written `obtainium.pin` is removed; the generated pin is installed as
`/product/etc/obtainium/obtainium.pin`.

What remains under the same rule, and the owner decisions it needs:

- The container base `docker.io/library/ubuntu:24.04`, the NodeSource `node_22.x`
  repository, the unversioned `repo` launcher and the GitHub action refs are
  moving upstream lines, not exact pins. They are already resolved at build
  time; whether any of them must be frozen for reproducibility is an owner
  decision.
- The CI Node version moved from an exact patch pin to the major line (`22`).
- A release that publishes no digest and no checksum file now fails the build;
  the owner decides, release by release, whether to trust such an asset.
- GitHub publishes no SHA-256 for repository files, so a license is verified
  against the contents API git blob SHA-1 and its SHA-256 is recorded.

## 2026-12-11 01:05Z - merged, CI green
- `fix/tk-3efbeb-rolling-release` is merged into `fix/L26-sync-retry` (8f80915); tests and lint green.
- The `tk` workflow on `bf80b8d` is green in every gate job; auto-merge is skipped as designed (`vars.TK_AUTO_MERGE` unset).
- Local ROM build restarted at `bf80b8d` from `/home/gabriel/GIT/Ethiquema/Astraloid-build`.

## 2026-12-20 - the toolchain frozen exactly (tk-b62c0a)

The owner decision tk-b62c0a settled the owner-decision list of the 2026-12-11
update, together with the finding F15 of tk-65d43f (mutable refs on the signing
host). Pinned now, the value sitting next to its use in the repository:

- the container base `ubuntu:24.04` by manifest digest, in `container/Containerfile`;
- the `repo` launcher by SHA-256 checksum, verified while the image builds, in
  `container/Containerfile`;
- every GitHub action by commit SHA, the version kept as a trailing comment, in
  `build.yml`, `tk.yml` and `cleanup.yml`;
- the lint images `koalaman/shellcheck` and `rhysd/actionlint` by manifest digest,
  in `scripts/lint.sh`.

`tests/pins/test.sh` refuses the reintroduction of a floating action tag, a bare
`ADD` of the launcher or an unpinned image. Refreshing a pin stays a conscious
act: the one-liners that produced the current values recompute the digest, the
checksum or the commit SHA, the pin and its comment carry the new value, and a
push to the branch decides.

Everything else keeps resolving at build time by the rule above: the NodeSource
`node_22.x` line (its >= 22.12 floor is checked before any build), the apt
content of the container, the `lineage-24.0` manifest branch and every upstream
app release.

