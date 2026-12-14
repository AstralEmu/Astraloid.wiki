# Over-the-air updates

Status: **open, nothing implemented** (ticket tk-6199d3).

## The decision

Updates reach the console over the air from GitHub releases, with a GitHub
Pages feed for the Updater app (owner decision, 2026-12-10). The console then
keeps updating while the repository is left alone.

Release signing keys are created and held by the owner; no secret is created by
the agent (owner decision, 2026-12-10).

## Current state

- The ROM has no download channel yet: the OTA channel and signing are not done
  ([[install]], "Get the ROM").
- Release publishing is prepared but disabled: the `release` job of
  `.github/workflows/build.yml` runs only when `ASTRALOID_RELEASE_PUBLISH` is
  `true` and a `release_tag` is given; it splits the ROM below the release
  asset limit and verifies the checksums ([[release]]).
- No Updater configuration, no Pages feed and no signing exist yet.

## Open points

- The release and feed URLs.
- The signing scheme and where the keys live.
- The feed format the Updater app reads and its update check interval.
- Who can publish a release (the owner holds the keys).

These are tracked in tk-6199d3; this page is updated with the implementation.

## Update 2026-12-11 (tk-6199d3): implemented, no release published

This section replaces the status and the open points above.

- **Keys**: 

## Update 2026-12-14 (tk-1b942b): one publication per built commit

This supersedes the "Current state" and "Open points" sections above.

- Publishing is on by default (`ASTRALOID_RELEASE_PUBLISH=false` turns it off). A push to `main`
  (a markdown-only push is skipped by `scripts/rom-needed.sh`), the monthly schedule and a
  release-signed dispatch build and publish; a test-signed build is never published.
- A build of a new commit creates release `v<major>.<minor>` with the ROM zip and the five images
  flashed before it; a rebuild of the same commit appends its dated zip. The old `astraloid`
  release is neither edited nor deleted.
- The feed is built from the zip about to be published, at the URL of that release tag
  (`.../releases/download/$TAG/`), so it advertises the newest build and no other.
- The feed keeps `24.0` in its `version` field: the Updater of the synced tree filters on build
  timestamp, SDK level and type and only displays the version, so the Astraloid version
  (`v1.x`) stays in the release title and in the file name.
- Not verified: a real publication of this shape, and the feed deploy from `main` (the Pages
  environment still refuses the `flow` branch, owner action).
