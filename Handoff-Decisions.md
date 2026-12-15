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

## 2026-12-13, btrfs and NTFS volumes (tk-dd0d7d)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-13 | vold mounts btrfs and ntfs3 with the portable-storage label (`context=u:object_r:sdcard_posix:s0`); no new SELinux type and no vendor rule for a platform domain. | The option is the one a portable ext4 volume already takes (`fs/Ext4.cpp:135`), and the type and vold's relabel allows are already in the tree; a vendor type would need its own associate allow and a root ownership change. |
| 2026-12-13 | NTFS is mounted by the in-kernel `ntfs3` driver; the FUSE helper is no longer a mounter (the fsck and mkfs helpers stay). | The kernel half is built in (tk-b611d1); one mount path, no silent fallback; a dirty volume is refused instead of forced. |

## Open points
- `tk align` writes `RULES.md` at the repository root and a hook refuses loose Markdown there.
- The installed `tk.yml` uses GitHub-hosted runners; every job of this repository runs on the self-hosted runner.
- This repository is in no handoff group, so no hook checks these pages.

## Implementation rule added 2026-12-11 (tk-3efbeb)

| Date | Rule | Why |
| --- | --- | --- |
| 2026-12-11 | A release that publishes neither a digest nor a checksum file fails the build; a license is verified against the GitHub contents API blob SHA-1 and its SHA-256 is recorded. | No artifact is trusted without verification, and GitHub publishes no SHA-256 for repository files. |

## 2026-12-11, after the first boot of cf640f2

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-11 | The primary display is the top screen; fix it with a build-time patch. Launch targets are never forced: a tap launches on the touched screen, a long press offers top or bottom. | Stock AYN behaviour; the report was about the primary screen, not about where games open. |
| 2026-12-11 | The Obtainium list fills itself, with no launcher entry (an apk is fine if hidden); Obtainium opens at the end of the first-boot wizard. | Nothing to start by hand. |
| 2026-12-11 | The LineageOS diagnostics step of the wizard is removed: off and never shown. | Owner demand. |
| 2026-12-11 | Repository alignment is total, with no exception, and is not asked about again. | Owner demand. |
| 2026-12-11 | GitHub Pages uses the GitHub Actions source. | Enabled by the owner. |
| 2026-12-11 | The agent may create the release signing keys, at the default location (`~/.android-certs`). Supersedes the 2026-12-10 row "no secret is created by the agent". | The owner wants to find them easily. |
| 2026-12-11 | The Magisk module is the established design: adapt it, never reinvent it. For every bug, compare with the module first and remove the port's divergence. | Owner order after a service rewrite where one added permission was the cause (tk-42130c). |
| 2026-12-11 | No notification appears in the shade for a background service of the ROM. | Owner order, stated several times. |
| 2026-12-12 | Shizuku for Obtainium is the `thedjchi/Shizuku` fork, chosen on purpose as a persistent fork, set up by default; the server runs from init as the shell uid and Obtainium gets `moe.shizuku.manager.permission.API_V23` through `default-permissions`. Phase 1 study only, no code; the licence call (upstream README forbids the name and the application id) and the phase 2 design stay open. | Owner order 2026-12-12: Obtainium must install pretending to be Google Play and update silently, with no setup by hand. |

## 2026-12-11, release and updates (owner, restated after a question that should not have been asked)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-11 | The release signing keys are the ones created at `~/.android-certs`; the signed OTA of tk-6199d3 is merged into `flow` with no further confirmation. | The owner allowed the agent to create the keys at the default location and wants the console to keep updating after the repository is abandoned. |
| 2026-12-11 | The ROM zip is published whole, never split. The scheduled build is monthly. A dated build is added to the latest human release; the original build and the 4 most recent dated builds are kept (tk-e1dd9a). | Zip measured 1.29 GiB, below the 2 GiB asset limit. |
| 2026-12-11 | Build caches on GitHub Actions: the app resolver must not call the API unconditionally (token, conditional requests, download cache). | Rate limit of the API; re-downloading an unchanged source is useless. |

## 2026-12-12, Shizuku (tk-f9f972)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-12 | Shizuku ships active by default: the thedjchi fork, started by an init service as the shell user, no launcher icon, reachable from the Android Settings homepage. | An emulation console needs a store that installs and updates silently; the fork survives reboots and the user must not set it up at each boot. |
| 2026-12-12 | Obtainium's Shizuku permission (`moe.shizuku.manager.permission.API_V23`) is granted by default, `fixed="false"` (revocable). | Owner pre-authorised Obtainium; the grant stays scoped to that package and revocable. |
| 2026-12-12 | The fork is used on purpose, not upstream Shizuku. | Owner chose the persistent fork. |

### Correction 2026-12-13 (tk-dd0d7d)

Supersedes the "both mounts with sdcard_posix" row above, for ntfs3.

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-13 | The portable-storage context= applies to btrfs only; ntfs3 gets a private type in `sdcard_type` through genfscon and is mounted without context=. | vold may not relabel the unlabeled superblock an ntfs3 mount starts from (the type has no fs_use or genfs entry); genfscon needs no relabel and matches vfat and exfat. |


## 2026-12-13, CI: merge and release without the owner (owner order, repeated)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-13 | The auto-merge job runs on every ticket branch by default; `TK_AUTO_MERGE=false` is the only off switch. It opens the pull request and merges it pinned to the tested sha, then deletes the branch. | The owner asked why eight green pull requests were waiting; the job needed a repository variable that only the owner can set, and tk refuses to merge a public repository itself. |
| 2026-12-13 | Release publishing runs by default for the monthly build and a release-signed dispatch; `ASTRALOID_RELEASE_PUBLISH=false` disables it; the channel release `astraloid` is created once and edited afterwards. | Owner order: releases and the OTA page. The variable made a validated feature wait on a manual setting. |
| 2026-12-13 | A branch this job merged is deleted by the job itself. | A push made with the job token starts no workflow, so the cleanup job never saw those merges and branches piled up. |
## 2026-12-13, long-term maintenance (owner decision)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-13 | No automated "keepalive" commit. The owner keeps the repository alive himself (a real change every couple of months). | GitHub disables the scheduled workflows of a public repository after 60 days without repository activity, and a disabled workflow refuses every trigger until re-enabled (docs.github.com). A machine-made commit would be activity unrelated to the publication of the project, which the owner judges unfair use. |
| 2026-12-13 | GitHub Pages is enabled (owner setting done days ago); the feed answering 404 is only the absence of a successful deploy so far. | The pages job was skipped in run 49137044705 because the release job failed before it; the first green release run deploys the feed. |

## 2026-12-13, kernel page size (tk-1cbe10)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-13 | Stay on 4 KB pages (owner). | 375 of 403 closed aarch64 binaries under `vendor/ayn/**/proprietary` are aligned for 4 KB only; f2fs of this 5.15 tree refuses another page size. |


## 2026-12-14, release shape (tk-1b942b)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-14 | One release per built commit (zip and five flash images); a rebuild of the same commit appends its dated zip; push to `main` publishes; product version is Astraloid v1.x (owner). | Owner: the releases were not conform, too many files, and the product is at v1. |

## 2026-12-14, Paris time zone label (tk-f29018)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-14 | The zone name is data: a `display_label` attribute on the SettingsLib `<timezone>` entry, read by name into a zone-id to label map; no zone id in Java. | Upstream shows the CLDR long name for a zone of the locale's country, which for a French locale is "heure normale d'Europe centrale" for Paris as for Brussels. A case for Europe/Paris would hardcode one city; the attribute leaves every zone without it on the upstream heuristic. |
| 2026-12-14 | The Updater app shows the Astraloid release and its text through a static overlay and a build-time patch; `ro.lineage.build.version` is not changed. | The app filters updates on the LineageOS values; only the display may differ. The release tag is baked in the ROM and the publication refuses another one. |

## 2026-12-14, no gesture navigation on the bottom screen (tk-e798bc)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-14 | The bottom screen has no system gesture (supersedes tk-5b08c5, gesture navigation on both screens). Reading taken by the agent: no navigation bar either, the physical buttons cover back and home. | Owner: the bottom screen is the one always touched, gestures there get triggered all the time. |

## 2026-12-14, config packs (tk-98547f)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-14 | A config pack is a zip asset of a GitHub release in a mirror repository; Thor Assistant resolves the latest release at runtime from `/product/etc/astraloid/config-packs.sources` and requires a published SHA-256 (digest or checksum asset). | Owner: last-release detection, SHA-256 required, verified download, mirror repo like the other packs. No URL, version or checksum is compiled in, so a new pack needs no ROM change. |
| 2026-12-14 | v1 writes shared storage only and refuses anything outside it, symlinks included; the write is a temporary file renamed over the target. | Owner limit: an app private /data/data config needs the UID/MLS writer and is out of scope. The atomic rename keeps a failed write from truncating the user's file. |
| 2026-12-14 | The conflict choice is inline: red block = the lines the pack replaces/removes, green block = the lines it adds, tap the block to keep that side, per hunk; icon-only apply-all/deny-all; default deny. Auto-apply only when nothing conflicts. | Owner: JetBrains-style inline view on normal themed text, no plain-text patch and no side-by-side; auto-apply with no question when there is no conflict. |
| 2026-12-14 | The French dictionary uses \uXXXX escapes for accents. | The repository guard refuses accented characters in tracked files; the bundle stays ASCII. |


## 2026-12-15, config packs detected per app by package id (tk-99f2e6)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-15 | No pack is listed in the ROM: `config-packs.sources` holds only the mirror repositories. A pack is a release asset named `<package id>.zip`, offered when that package is installed and ignored otherwise. `pack.json` `pack` and `app` must both equal the package id. SHA-256 required, three-way merge, atomic writes and shared-storage-only v1 are unchanged (supersedes the per-pack sources line of tk-98547f). | Owner 2026-12-15: "tu hardcode pas les pack! les pack doive etre auto detecte par app. le plus simple est de nomer les zip par l'id des app android". |

## 2026-12-14, config packs: three-way merge, no per-line choice (tk-98547f)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-14 | The pack merge is three-way: base = what the previous pack applied (base snapshot kept by us with its digest, under `<files>/config-packs/base/`), ours = the disk, theirs = the new pack. A line where ours differs from base is a USER line and is never touched; every other line takes the new pack, added lines included. A file no pack ever applied that differs from the pack is left alone and reported. Supersedes the inline red/green per-hunk choice row above. | Owner correction 2026-12-14: a pack must be updatable forever without ever touching a line the user changed; no question is asked. Per hunk, a nearby user edit would have blocked an unrelated pack change; per line, only the colliding region waits for a later pack. |
| 2026-12-14 | An insertion of one side anchored inside a block of the other is emitted after that block, and the next base snapshot holds the previous base with only the pack changes that were applied; a region a user block covers keeps its old lines. | A probe on the previous revision lost a user line at a pack block and a pack line at a user block, and a deferred pack change recorded as applied was later read as a user deletion. Red then green in tests/assistant/PackMergeTest.java and PackApplyTest.java. |
| 2026-12-14 | The screen is a read-only report per file (what happened, lines kept / updated / added) with icon-only apply-all and deny-all; auto-apply is on by default. | Owner: no per-line prompt. With the merge unable to overwrite a user line, auto-apply no longer risks the user's content. |
| 2026-12-14 | The user's own edits are detected against the base snapshot only, verified by its recorded SHA-256; a snapshot that does not match refuses the pack. | Merging against unknown content would silently treat a user line as ours=base and overwrite it. |
| 2026-12-14 | The line alignment is exact in linear memory (Hirschberg); past 16M cells (base lines x side lines) the file is not merged: it is left alone, reported `large`, and its previous base snapshot is kept. | The previous quadratic table refused to align above 1M cells and then treated the whole file as a user block, silently dropping every pack change to a file of about a thousand lines and recording it as unchanged. A probe on 1500 lines printed changed=false; the bound now fails loud instead. |

## 2026-12-14, recents and the move between screens (tk-07c392)

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-14 | Recents open only on the top screen and list the tasks of both built-in screens; each card carries "Move to top screen" / "Move to bottom screen"; the AYN hold opens that same list from either screen. | Owner: one list to switch an app between the two screens, no recents on the bottom (stock AYN), and the hold keeps working as before. |
| 2026-12-14 | The move reparents the task with `startActivityFromRecents` and a launch display; recents falls back to home when the app leaves the top screen. | Owner: the moved app keeps running; a restart would lose its state. |
| 2026-12-14 | Which screens are panels comes from `DisplayManager` (`TYPE_INTERNAL` displays, the default display is the top one); no display number is written anywhere. | Another ROM revision may number the panels differently, and the test refuses a literal display id in the patch. |
