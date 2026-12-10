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
