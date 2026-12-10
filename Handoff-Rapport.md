# Report

Reviewed-through: none (no prompt ledger: the repository is in no handoff group; rows rebuilt from the session)

| id | date | demand | state | proof |
| --- | --- | --- | --- | --- |
| D1 | 2026-12 | LineageOS-based ROM overlay for the AYN Thor, buildable locally and on the self-hosted CI | IN-PROGRESS | CI run 48600240909 produced a flashable ROM |
| D2 | 2026-12 | Branding: boot animation, logos, names, setup wizard, wallpaper, recovery | DONE-UNVERIFIED | `eb6a7d0`, `7fbde60`; not seen in a flashed ROM |
| D3 | 2026-12-10 | Performance governor | DONE-UNVERIFIED | `3b7ec4c` |
| D4 | 2026-12-10 | Pixel shift on every panel | DONE-UNVERIFIED | `89b997e` |
| D5 | 2026-12-10 | Fix Thor Assistant crash | IN-PROGRESS | tk-d67422 |
| D6 | 2026-12-10 | Fix the touch keyboard without removing key mapping | DONE-UNVERIFIED | `30870d2`, not merged |
| D7 | 2026-12-10 | Fix remapping | OPEN | tk-aa4c64 |
| D8 | 2026-12-10 | Fill the Obtainium list | DONE-UNVERIFIED | `a2b2676`, not merged |
| D9 | 2026-12-10 | Top screen primary | BLOCKED | needs the observed behaviour, tk-33569a |
| D10 | 2026-12-10 | Merge work into `flow`, align the repository | IN-PROGRESS | tk-59d5b3 |
| D11 | 2026-12-10 | Rolling release | IN-PROGRESS | tk-3efbeb |
| D12 | 2026-12-10 | OTA updates from GitHub releases and Pages | OPEN | tk-6199d3 |
| D13 | 2026-12-10 | Align handoff and documentation | IN-PROGRESS | these pages |
| D14 | 2026-12-10 | Obtainium popup after first boot setup | OPEN | thor-module L34 |

## Sliding plan
- Now: rolling release, handoff and documentation.
- Next: keyboard and Obtainium reviews and merges, merge into `flow`, OTA, assistant crash.
- Waits: owner (screen behaviour, signing keys), CI queue.

## Deviations
- Work was stacked on `fix/L26-sync-retry` and never merged into `flow`, which did not exist.
- Upstream app versions were pinned by hand, against the rolling release rule.
- Handoff pages were not written during the work.
