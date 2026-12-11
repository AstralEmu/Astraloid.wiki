# Decisions

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-10 | Rolling release: upstream versions are resolved at build time, no hand-maintained pin. | Once validated, the repository must keep working without maintenance. |
| 2026-12-10 | Updates reach the console over the air from GitHub releases, with a GitHub Pages feed for the Updater app. | The repository can be left alone and the console keeps updating. |
| 2026-12-10 | Release signing keys are created and held by the owner; no secret is created by the agent. | thor-module L5. |
| 2026-12-10 | The recovery is rebranded by patching upstream at build time, in CI. | No hand-maintained fork. |
| 2026-12-10 | Pixel shift is a system_server service, with no persistent notification. | Owner condition. |
| 2026-12-10 | The performance governor is ported now and improved later; the wifi watchdog and old bug fixes only after an audit on LineageOS. | LineageOS may not need them. |
| 2026-12-10 | A broken feature is fixed, never removed. | Owner order. |
| 2026-12-10 | A remap must act as the built-in gamepad. | Emulator compatibility. |
| 2026-12-10 | Top screen primary, bottom screen secondary. | Emulator compatibility. |
| 2026-12-10 | Backups use bkerler/edl, no custom script. | A device that can be bricked needs a proven tool. |
| 2026-12-10 | Live debugging on the console comes before paying for a design agent. | Cost. |
| 2026-12-10 | Cocoon is not bundled; thor-als is dropped. | Redistribution; no camera on the device. |

## Open points
- `tk align` writes `RULES.md` at the repository root and a hook refuses loose Markdown there.
- The installed `tk.yml` uses GitHub-hosted runners; every job of this repository runs on the self-hosted runner.
- This repository is in no handoff group, so no hook checks these pages.

## Implementation rule added 2026-12-11 (tk-3efbeb)

| Date | Rule | Why |
| --- | --- | --- |
| 2026-12-11 | A release that publishes neither a digest nor a checksum file fails the build; a license is verified against the GitHub contents API blob SHA-1 and its SHA-256 is recorded. | No artifact is trusted without verification, and GitHub publishes no SHA-256 for repository files. |
