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
