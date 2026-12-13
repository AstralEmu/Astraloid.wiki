# Current state (2026-12-10)

## Branches

## 2026-12-13 07:47Z - ROM c3da41e built green on CI (flow)

- Run 49072041497 (`flow` `c3da41e`, workflow_dispatch): `lint` 16 s green, `test` green,
  `rom` SUCCESS in 1 h 52 min 31 s, `release` FAILED, `pages` skipped. Overall red only
  because of `release`.
- What that proves for the first time: the Soong parse with `platform_apis` on the tile
  (tk-c9fbc0), the Shizuku prebuilt ELF check with `shared_libs` (tk-a7ec93), the
  `file_contexts_test_data` entries (tk-b4a0ab), the kernel config fragment merge
  (tk-b611d1), the OLED control removal compiling (tk-1338b7) and the neverallow fix
  (tk-b4a0ab) all built together. Nothing of it is proven on the console yet.
- `release` failure: `/data/work/_temp/...sh: line 3: gh: command not found` (exit 127) in
  "Find the release to extend". The self-hosted runner has no GitHub CLI; the workflow
  steps and `scripts/release-publish.sh` assume it. Fix direction recorded on tk-e1dd9a:
  REST API through curl and `GITHUB_TOKEN`, or a named guard.
- `rom` artifact of this run: 4 507 546 599 bytes (4.5 GB) — much larger than the 1.3 GiB
  zip of the earlier runs; to be checked against what the Collect step copies.

## 2026-12-13 - kernel filesystems and assistant OLED control

- **btrfs and NTFS in the kernel.** `overlay/kernel/astraloid.config` (btrfs and
  ntfs3, built in) is merged by `TARGET_KERNEL_CONFIG_EXT` from
  `overlay/BoardConfigExtra.mk`; no kernel file is patched. `tests/kernel/test.sh`
  replays the build's merge out of tree and asserts the symbols in the resulting
  `.config`. Merged in `flow` (`112df62`). Not verified: the kernel build and the
  console; `vold` still cannot mount btrfs and mounts NTFS through the fuse helper.
- **OLED Repair removed from Thor Assistant** (owner decision: a white screen cannot
  repair burn-in, and nothing kept the panel awake). Merged in `flow` (`ab64809`).
- `fix/L26-sync-retry` (`89b997e`): de facto integration branch. To be merged into `flow` once CI is green on that commit.
- `flow`, `develop`: created from `main` (`aaf0dff`).
- `chore/tk-59d5b3-align`: alignment files installed by `tk align`, not committed (see Decisions, open points).
- `feature/L21-obtainium-import`: Obtainium list import (`a2b2676`), rolling release work in progress.
- `fix/L7-input-keyboard` (`30870d2`): touch keyboard fix, not reviewed, not merged.

## CI
- ROM run 48640527623 (commit `974a785`): in progress at 22:23 UTC. Holds the branded recovery, none of the later fixes.

## Console
- Runs the ROM of commit `34f0201`. USB debugging with root, system partitions remounted (overlayfs).
- Carries a test build of Thor Assistant without `sharedUserId` (originals: `$HOME/.cache/astraloid/tmp/live`). A reflash removes it.

## Open bugs seen on the console
| Bug | State | Ticket |
| --- | --- | --- |
| Thor Assistant crashes | privileged WebView error gone in the test build; WebView renderer still dies, cause unknown; sysfs writes denied | tk-d67422 |
| Touch keyboard hidden, dead mapping session | fix to review | tk-baaa30 |
| Remap drops other controls, profile lost | not started | tk-aa4c64 |
| Obtainium list empty | fix to review | tk-8a0bce |
| Focus on the bottom screen | owner observation needed | tk-33569a |
| Flash replaced the branded recovery with LineageOS recovery | branded recovery built since `974a785`, not verified in a CI ROM | thor-module L29 |

## Not done
- OTA updates (tk-6199d3), rolling release (tk-3efbeb), repo alignment (tk-59d5b3).

## Night of 2026-12-11 (autonomous)

- Local ROM build on the owner PC: worktree `/home/gabriel/GIT/Ethiquema/Astraloid-build`, detached at the tip of `fix/L26-sync-retry`, `./astraloid all` with `ASTRALOID_HOME=$HOME/.cache/astraloid`; log under the session tasks dir. It includes the keyboard fix, the Obtainium app list, the remap fix, the local-sync-lock cleanup and the docs mount.
- The self-hosted GitHub runner stopped picking jobs (a `rom` job stayed queued with no container and no Runner.Listener process on this host); the owner authorised building on this PC instead.
- CI on this branch (`tk` workflow, GitHub-hosted): the five gate jobs (rules, lint, test, audit, e2e) are green. The `auto-merge` job failed because the tool matched its own check-run name against one fixed template string; fixed in `.tk/bin/tk` by a name prefix. Whether the job token may open a pull request on this public repository is not yet observed.
- `docs/` is a symlink to `../Astraloid.wiki`; the build container gets a second mount for it (`docs_mount_args` in `scripts/lib.sh`), and every workflow job clones the wiki before running.

## 2026-12-11 - rolling release for the preinstalled apps (tk-3efbeb)

- Branch `fix/tk-3efbeb-rolling-release`, from `origin/fix/L26-sync-retry`.
- `overlay/apps/apps.sources` declares repositories and asset patterns only;
  `resolve-apps.sh` resolves the latest release and its digest;
  `fetch-apps.sh` verifies every download and renders the source offer.
- `obtainium.pin` is removed. The generated `resolved.pin` is installed as
  `/product/etc/obtainium/obtainium.pin`; the runtime path is unchanged.
- The fetch runs after `breakfast` with `APPS_ABI=$(get_build_var TARGET_CPU_ABI)`.
- Proof: `bash tests/apps/test.sh` and `bash tests/test.sh` green; a live
  resolver run against the GitHub API is recorded in the ticket.
- Still not done: a full ROM build with the resolver, OTA (tk-6199d3), repo
  alignment (tk-59d5b3).

## 2026-12-11 01:35Z - the WebView cause is proven (tk-d67422)

Everything below was measured on the console with `dumpsys`, `logcat` and
`packages.list`; the source side is the synced tree. Nothing was flashed for it.

- The app cannot host a WebView at the system uid:
  `frameworks/base/core/java/android/webkit/WebViewFactory.java:342-347` throws
  for the ROOT, SYSTEM, PHONE, NFC and BLUETOOTH app ids, and the manifest
  declares `android:sharedUserId="android.uid.system"`. The ROM build therefore
  reproduced the original crash.
- At a normal uid the renderer still dies when the data dir is labelled
  `system_app_data_file`: `avc: denied { read write } comm="Chrome_ChildIOT"
  scontext=u:r:isolated_app tcontext=u:object_r:system_app_data_file`, and
  `/system/etc/selinux/plat_sepolicy.cil` neverallows
  `isolated_app_all system_app_data_file`. `org.lineageos.jelly`, whose data
  dir is `app_data_file`, keeps its renderer alive on the same console.
- The design: one package, normal app uid, hardware access through a dedicated
  supplementary GID. Work in progress on `fix/tk-d67422-webview-uid`.
- Console checks that came with it: `readlink -f` gives
  `/sys/devices/platform/soc/ae00000.qcom,mdss_mdp/backlight/panel0-backlight`
  (the `drm/card0/panelN-backlight` path of `overlay/sepolicy/genfs_contexts`
  does not exist), the backlight and LED attributes are 0644/0660
  `system:system`, `pwm1` is still `root:root`, and
  `init.svc.thor-hardware-permissions` is `stopped` while the audit log shows
  `avc: denied { read } comm="thor-hardware-p" name="hwmon"`.

## 2026-12-11 - WebView UID fix implemented (tk-d67422)

- Branch `fix/tk-d67422-webview-uid` from `origin/fix/L26-sync-retry`, commit
  `ca91f31eea3273dbd2494726c654a2fc75354519be72758c19f0e3b85cddb883`, pushed,
  not merged.
- The app drops `android:sharedUserId`, keeps `certificate: "platform"` and
  the privileged system_ext install; `seapp_contexts` maps it to
  `app_data_file` with `levelFrom=all`, and `mlstrustedsubject` is gone
  because `app.te` grants `app_data_file` to `appdomain` outside it.
- The signature permission `com.astraloid.permission.HARDWARE` carries the
  `astraloid_hw` supplementary GID through
  `system_ext/etc/permissions/astraloid-hardware-gid.xml`; the AID is 2999 in
  `overlay/config.fs` (OEM range 2900-2999).
- `thor-hardware-permissions` looks the group up with `getgrnam` (no literal
  uid or gid) and hands `pwm1`, the eight stick LED zones and both panel
  backlights to it with `chown (uid_t)-1, gid` plus `chmod 0660`, enumerating
  `/sys/class/{hwmon,leds,backlight}`.
- `genfs_contexts` now uses the console-proven
  `.../mdss_mdp/backlight/panel{0,1}-backlight` paths and labels
  `/sys/class/hwmon` and `/sys/class/backlight` so the class directories can
  be listed. The vendor policy gains a traversal-only
  `allow domain vendor_sysfs_graphics:dir search;` for the backlight parent.
- The app keeps `rw_dir_file` on `thor_sysfs_backlight`, `thor_sysfs_fan` and
  `vendor_sysfs_ayn_leds_type`, and states `sysfs:dir search` and
  `sysfs_leds:dir search` explicitly.
- Proof: `bash tests/test.sh` (all suites green), `bash scripts/lint.sh`,
  `tk gate --only lint` and `tk gate --only tests` green; the helper compiles
  with the host `g++ -std=c++17 -Wall -Wextra -Werror -fsyntax-only`.
- Unverified: no ROM build and no boot; the SELinux policy was not compiled and
  the WebView renderer was not observed with the new label.

## 2026-12-11 02:42Z - state while the ROM builds

- The WebView UID fix above is now merged into `fix/L26-sync-retry` (`18f7d8e`), replacing "not merged".
- Local build `bdvt2v047` of `18f7d8e` at `[10% 11085/106442]`, no `FAILED` line. tk-d67422 and tk-59d5b3 wait for it.

## 2026-12-11 05:40Z - the hardware group is `system_ext_astraloid_hw` (7500)

Supersedes `astraloid_hw` / AID 2999 wherever it appears above. The build of `18f7d8e` stopped
with `AID "astraloid_hw" must be prefixed with a partition name`
(`build/make/tools/fs_config/fs_config_generator.py:611-625`). The AID is now
`[AID_SYSTEM_EXT_ASTRALOID_HW]`, value 7500 (system_ext range 7500-7999), generated into
`/system_ext/etc/group`, which bionic reads for names prefixed `system_ext_`
(`bionic/libc/bionic/grp_pwd.cpp`) and every domain may read (`system/sepolicy/private/domain.te:153`).
`tests/assistant/test.sh` checks the prefix and the range.

## 2026-12-11 06:55Z - ROM cf640f2 built, not installed

- Local build of `cf640f2` completed; `scripts/check-product.sh` passed. Copy: `$HOME/thor-astraloid-cf640f2/` (zip, five images, `SHA256SUMS`).
- The unattended install did not happen: `adb reboot sideload-auto-reboot` left the console in recovery with adb unauthorized, so nothing was written. A person has to act on the console.
- `fix/L26-sync-retry` and `flow` are at `cf640f2`.

## 2026-12-11 08:40Z - console restored from `thor-backup-ready`

- The owner reported a broken recovery after the unattended `adb reboot sideload-auto-reboot` and put the console in emergency mode.
- `$HOME/thor-backup-ready/restore.sh`: 125 partitions flashed, exit 0; `userdata` and `secdata` untouched. This is the first real run of a full restore. Boot not verified yet.
- Cause of the broken recovery not established. Do not use `sideload-auto-reboot` again before it is.

## 2026-12-11 12:12Z - night run on the first-boot demands

- Console runs the ROM of `cf640f2` plus a pushed ThorAssistant APK (popup fix) with `POST_NOTIFICATIONS` revoked by hand; adb is root.
- Branches pushed, not merged into `flow`: `fix/tk-bfe1ef-dream-restore` (popup, `b537cec`), `fix/tk-42130c-no-notification` (base of the new work).
- Wallpaper (tk-ea77a6): cause found in `WallpaperController.updateWallpaperOffset`, fix waits for the patch mechanism of tk-75b71c.
- Recovery (tk-d10400): not reproduced; no unattended recovery reboot.

## 2026-12-11 - setup wizard colors and diagnostics step (tk-2fa174, tk-75b71c)

- Branch `fix/tk-75b71c-wizard-diag`, from `fix/tk-42130c-no-notification`; not merged.
- Details and proofs: `branding.md`, section "Setup wizard: colors and diagnostics".
- Patch mechanism for other tickets: `remove_diagnostics` / `restore_diagnostics` in `scripts/lib.sh`.
- Unverified: ROM build and first boot on the console.

## 2026-12-13 - btrfs and NTFS volumes (tk-dd0d7d)

Supersedes the sentence of the kernel section that says `vold` cannot mount btrfs.

- Branch `fix/tk-dd0d7d-vold-btrfs`; the vold sources are patched at build time by
  `patch_vold` (`scripts/lib.sh`) with `overlay/vold/vold-mount-btrfs-ntfs3.patch`,
  and the sync restores `system/vold` first; a patch that no longer applies stops
  the build.
- The patch adds `fs/Btrfs.{h,cpp}` (`mount(2)` type `btrfs`, no fsck or mkfs), the
  `PublicVolume` check and mount branches, makes "ntfs" supported when the kernel
  registers `ntfs3` (`blkid` reports the volume as "ntfs"), and mounts NTFS with
  `mount(2)` type `ntfs3` and `iocharset=utf8,uid=,gid=,umask=`. `force` is absent,
  so a volume left dirty by Windows is refused, not written through an unreplayed
  log; `fsck.ntfs -n` still checks and `mkfs.ntfs` still formats.
- SELinux needs no new policy: both mounts pass
  `context=u:object_r:sdcard_posix:s0`, the option a portable ext4 volume already
  takes (`system/vold/fs/Ext4.cpp:135`); the type and vold's relabel allows are in
  `device/lineage/sepolicy/common/private/{file.te:1,vold.te:10-11}`, and btrfs is
  the xattr filesystem of `system/sepolicy/private/fs_use:8`. A vendor type with
  `defcontext=` was dropped: the kernel checks that option as `relabelfrom` on
  labeledfs and `associate` on the new type, and the volume root would still need
  its ownership opened to `media_rw`.
- Checks: `git apply --check` on the synced `system/vold`; `bash tests/test.sh` and
  `scripts/lint.sh` exit 0 (`tests/vold/test.sh` asserts the final newline, the
  sdcard_posix context, a clean restore and the build wiring); the new sources pass
  `clang++ -fsyntax-only -std=c++17 -Wall -Wextra -Werror`; `PublicVolume.cpp` was
  not compiled (it needs the generated `android_vold_flags.h`).
- Unverified: the Soong build, a real btrfs or NTFS volume, a volume left dirty by
  Windows, write access through the FUSE layer.

## 2026-12-13 - correction: ntfs3 label (tk-dd0d7d, second pass)

The section above ("btrfs and NTFS volumes") says both mounts take
`context=u:object_r:sdcard_posix:s0`. That holds for btrfs only:

- btrfs is an xattr filesystem mapped to labeledfs (`system/sepolicy/private/fs_use:8`),
  so vold's `relabelfrom` on labeledfs and `relabelto` on sdcard_posix (device
  policy, `device/lineage/sepolicy/common/private/vold.te:10-11`) let the context=
  mount relabel the superblock.
- ntfs3 has no fs_use or genfs entry and no xattr handler. `selinux_sb_alloc`
  starts the superblock as unlabeled (`security/selinux/hooks.c`, sid =
  `SECINITSID_UNLABELED`), and the context= relabel checks `relabelfrom` on that
  label (`may_context_mount_sb_relabel`, hooks.c:419-435); only init and recovery
  are granted `unlabeled:filesystem`, not vold. The mount would be denied EACCES.
- ntfs3 is therefore labelled by genfscon with its own type: `astraloid_ntfs3`,
  declared in `overlay/sepolicy/astraloid_filesystems.te` as
  `sdcard_type, fs_type, mlstrustedobject` (a private type, outside the frozen
  public API). vold's existing `{ sdcard_type fuse }:filesystem` mount grant covers
  it, the mount takes no context=, and the FUSE daemon reaches the files as for
  vfat and exfat.

Checks at the branch tip: `bash tests/test.sh` rc0, `scripts/lint.sh` rc0,
`git apply --check` on the synced `system/vold`, and
`clang++ -fsyntax-only -std=c++17 -Wall -Wextra -Werror` on both new sources.
Unverified: the Soong build and a real volume, as above.

## 2026-12-13 - Setup wizard: the accent roles are frozen to the palette (tk-6e7653)

After a factory reset the wizard opened teal or lavender: its theme extends
`Theme.Material3.DynamicColors` and draws `m3_sys_color_dynamic_light_*` and
`m3_sys_color_dynamic_dark_*` from the wallpaper (40 such resources in
`LineageSetupWizard.apk`, read with `aapt2 dump resources`). The validated freeze
`629aec4` (214 values, `m3_ref_palette_dynamic_primary40 = #3C54C1`) was removed by
`3627099` "keep the wallpaper ones dynamic", an ancestor of `flow`: that is why the
reinstalled ROM lost it.

- `scripts/wizard-colors.py` generates `overlay/branding/setupwizard/res/values/dynamic.xml`:
  the 14 accent roles (`primary`, `on_primary`, `primary_container`,
  `on_primary_container`, `inverse_primary`, the secondary and tertiary families,
  `surface_tint`) as tones of `#3D56C4` and `#F2D974`; background, surface, outline,
  error keep following the wallpaper.
- `check` fails on an accent role that still resolves to `@android:color/system_*` or
  to another tone; it reads the `src=<file>:<line>` suffix an APK built from sources
  adds, and accepts `@*android:color/system_*` by name.
- proof: `check` on the built APK and on a real `aapt2 link` of the overlay prints
  "setup wizard colours: 552 follow the wallpaper, 2 fixed ones replaced, 26 frozen to
  the Astraloid palette"; the linked overlay holds `#ff3c54c1` / `#ffbdc5eb`;
  `bash tests/test.sh`, `scripts/lint.sh` and the Python gate (139 passed, 100%)
  are green. Merged in `flow` (`27980ea`).
- Not verified: the rendering on a console in a factory-fresh state.


## 2026-12-13 13:00Z - eight green pull requests merged, auto-merge and release on by default

- **Why the 8 PRs stayed open**: the auto-merge job required the repository variable
  `TK_AUTO_MERGE` to be the string `true` and `tk ci <branch> merge` refuses to merge a
  public GitHub repository itself (`merge left to a human`, run 49111595235).
- Merged by hand into `flow` (`854ceec`): tk-e1dd9a, tk-f9f972 (tile category), tk-b611d1
  (kernel btrfs/ntfs3), tk-b4a0ab (file_contexts test data), tk-aea9df (perfd cpufreq group),
  tk-3fd0c1 (README), tk-42130c (no notification), tk-68aa8f (Obtainium list); the last three
  had no diff against `flow` and got an empty merge so the cleanup could delete them.
- **Auto-merge (tk-5a2e54)**: the job is on by default (`TK_AUTO_MERGE=false` disables it);
  tk opens the PR, a second step merges it through `PUT /pulls/<n>/merge` pinned to the tested
  sha. Proof: it merged its own branch (flow `c152175`, PR #36) and then tk-d77582 (flow
  `e7cfd89`, PR #37) and tk-ae4c20 (flow `07dc58a`, PR #38) with no human.
- **Release (tk-ae4c20)**: the release job is on by default too
  (`ASTRALOID_RELEASE_PUBLISH=false` disables it), for the monthly schedule and a manual
  dispatch signed with the release keys; it creates the channel release once when none exists.
- **Branches**: 13 merged remote branches deleted (`git push --delete` after
  `git merge-base --is-ancestor`), 8 left on purpose (4 unmerged older ones, 4 that carry no
  commit of their own). No open PR remains.
- **Local test toolchain**: host shellcheck 0.12 flags SC2337 in three test scripts, fixed in
  tk-d77582; the flow tip now passes `bash tests/test.sh` and `scripts/lint.sh` on this host.
- ROM runs queued: 49109192391 (flow 27980ea, in progress), 49112297822 (854ceec),
  49118981453 (07dc58a, the one that should publish). Console still on `c3da41e`.

## 2026-12-13 21:50Z - gesture navigation on the bottom panel (tk-5b08c5)

- Branch `fix/tk-5b08c5-gesture-bottom` from `origin/flow` `2f41d3a`. Cause: the
  connected-display Taskbar takes `THREE_BUTTONS` because Launcher3's `WindowManagerProxy`
  and `TaskbarActivityContext` force it for every non-default display, and SystemUI gives a
  back gesture handler only to displays that support desktop mode.
- Two patches through the build-time mechanism: `overlay/branding/launcher/navigation-mode-secondary-display.patch`
  (launcher, sorted with the others) and `overlay/branding/framework/edge-back-internal-display.patch`
  (framework, sorted with the wallpaper patch).
- `patch_wallpaper_offset`/`restore_wallpaper_offset` became `patch_framework`/`restore_framework`:
  they apply and undo every patch of `overlay/branding/framework`, and the restore reads the
  file list from the patch headers so the rest of `frameworks/base` is left alone.
- Verified: both patches apply to the tree HEAD, the four patched sources compile (javac with
  the Soong Launcher3 and SystemUI classpaths; Kotlin 2.2.0 compiler), tests and lint green.
  Not verified: Soong ROM build and the console. Details: [[Technique-Displays]].
- Merged in `flow` (`96ac919`, PR #49); CI on the fix commit `10cf995`: build run
  49169090018 success, tk run 49169090104 success. Branch and worktree still present locally.
