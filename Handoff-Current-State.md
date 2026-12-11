# Current state (2026-12-10)

## Branches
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
