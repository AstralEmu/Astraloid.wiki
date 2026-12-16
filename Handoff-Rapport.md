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

## Night of 2026-12-11
| Demand | State | Proof |
| --- | --- | --- |
| A complete ROM for the morning, with every validated fix | IN-PROGRESS | local build in `Astraloid-build`, see [[Handoff-Current-State]] |
| CI usable on the branch (tests, lint, gate) | DONE-PROVEN | `tk` run 48673144356: rules, lint, test, audit, e2e green |
| Docs as a wiki symlink, CI cloning the wiki | DONE-PROVEN | `64e538b`, `scripts/lib.sh:docs_mount_args`, every job in `.github/workflows/tk.yml` |
| Obtainium list filled by an app, not root | DONE-UNVERIFIED | `7c93b9f` restored `overlay/apps/importer`; nothing run on the console |
| Remap keeps the other controls and the per-game profile | DONE-UNVERIFIED | `479551a`; needs a new image and the console |
| Rolling release | OPEN | tk-3efbeb, worker started |
| Top screen primary | BLOCKED | tk-33569a, owner answer recorded as needed |

## 2026-12-11 - rolling release (tk-3efbeb)

| Demand | State | Proof |
| --- | --- | --- |
| D11 rolling release for the preinstalled apps | FIX-TO-REVIEW | branch `fix/tk-3efbeb-rolling-release`; `overlay/apps/apps.sources`, `resolve-apps.sh`, `fetch-apps.sh`; `bash tests/apps/test.sh`, `bash tests/test.sh` |

## 2026-12-11 02:25Z - OTA feed, held

| Demand | State | Proof |
| --- | --- | --- |
| D12 OTA from GitHub releases and Pages | BLOCKED | planner hold on tk-6199d3 (owner decision: signing keys); local branch `fix/tk-6199d3-ota-feed` (`85c441a`, `a523322`), not pushed; `bash tests/ota/test.sh` -> "ota tests passed"; no release run, Pages not enabled, publication step never exercised |

Deformation: the feed was written before the hold was read, and the local `fix/L26-sync-retry` was fast-forwarded by one commit (`85c441a`, not pushed to origin).

## 2026-12-11 06:55Z - ROM cf640f2 built, not installed

- Local build of `cf640f2` completed; `scripts/check-product.sh` passed. Copy: `$HOME/thor-astraloid-cf640f2/` (zip, five images, `SHA256SUMS`).
- The unattended install did not happen: `adb reboot sideload-auto-reboot` left the console in recovery with adb unauthorized, so nothing was written. A person has to act on the console.
- `fix/L26-sync-retry` and `flow` are at `cf640f2`.

## 2026-12-11 09:35Z - first boot reports

| Demand | State | Proof |
| --- | --- | --- |
| Assistant must not open by itself on the lock screen | DONE-PROVEN on the console (module pushed) | `195666b`, 3 sleep/wake replays, 0 window |
| Reproduce the Magisk module | IN-PROGRESS | parity audit, tk-e8ebce: UI sections and several services missing |
| Assistant front as the original | OPEN | tk-617240, removed sections identified |
| Release signing keys at the default location | DONE-PROVEN | `~/.android-certs`; not yet used by the build |
| Wallpaper, Obtainium, wizard (two), recovery, primary screen, long press | OPEN | tk-ea77a6, tk-68aa8f, tk-75b71c, tk-2fa174, tk-d10400, tk-33569a, tk-f22347 |

## 2026-12-11 12:08Z - notification

| Demand | State | Proof |
| --- | --- | --- |
| No permanent Thor Assistant notification | DONE-PROVEN on the console (permission revoked), fix pushed | `fix/tk-42130c-no-notification`; pm revoke -> 0 NotificationRecord, service running |
| Adapt the module, do not reinvent it | IN-PROGRESS | rule added to [[Handoff-Decisions]] |

Deviation: a persistent-app rewrite was started before comparing with the module; discarded, never committed.

## 2026-12-11 - Obtainium list at first boot (tk-68aa8f)

| Demand | State | Proof |
| --- | --- | --- |
| List filled with no manual start, no launcher icon (D8) | FIX-TO-REVIEW, not run on the console | `fix/tk-68aa8f-obtainium-first-boot`, [[apps]] |
| Obtainium opens at the end of the setup wizard (D14) | FIX-TO-REVIEW, not run on the console | `overlay/apps/setupwizard.patch` |
| Remove the unshipped helper app files | OPEN, owner order needed | guards refuse deleting a test and files by shell |

## 2026-12-11 14:13Z - assistant controls (tk-e4c55a)

| Demand | State | Proof |
| --- | --- | --- |
| Assistant must not crash | DONE-PROVEN on the console | reboot after deploy, no thor.assistant crash since |
| Brightness of both panels | DONE-PROVEN on the console (module pushed) | panel0 645, panel1 41 after setting 40 and 10 |
| Current application, volume, refresh rate, theme, focus lock | values read back on the console, visible effect not observed | ThorBridge round trip |
| LEDs, trigger mode, fan, GPU gauge, FPS | OPEN: need a new ROM (policy and boot helper) | MLS query write=0 with categories; policy of cf640f2 has no thor_gpu_reader |
| Obtainium (tk-68aa8f) | IN-PROGRESS | agent running |
| Signed OTA (tk-6199d3) | DONE-UNVERIFIED, branch not merged | 9c2b55f |
| Long press screen menu (tk-f22347) | DONE-UNVERIFIED, branch not merged | 5524e22 |

## 2026-12-11 15:30Z - ROM 031949a built, not installed

| Demand | State | Proof |
| --- | --- | --- |
| LEDs, triggers, fan, GPU, FPS (tk-e4c55a) | DONE-UNVERIFIED, in the ROM | build completed, `check-product.sh` passed, vendor policy holds the two mlstrustedobject types |
| Obtainium (tk-68aa8f), long press menu (tk-f22347) | DONE-UNVERIFIED, in the ROM | `flow` at `031949a`, CI success |
| Signed OTA (tk-6199d3) | branch only | merging changes the signing keys: owner decision |

Files: `$HOME/thor-astraloid-031949a/` (zip, five images, `SHA256SUMS`). Not installed: no unattended recovery reboot.

## 2026-12-12 - Shizuku preinstalled (tk-f9f972)

| Demand | State | Proof |
| --- | --- | --- |
| D15 Shizuku integrated and active by default, without user setup (thedjchi fork) | DONE-UNVERIFIED | branch `fix/tk-f9f972-shizuku`; `overlay/apps/astraloid-shizuku.{rc,sh}`, default grant, Settings tile, launcher patch; live on the console with the same files installed by hand: init service running as `shell` after a cold boot, Obtainium `GRANTED_BY_DEFAULT`, binder reachable; no ROM build yet |



## 2026-12-12 - Shizuku fork phase 1 study (tk-f9f972)

| Demand | State | Proof |
| --- | --- | --- |
| Integrate the thedjchi/Shizuku fork (persistent) so Obtainium installs as Google Play and updates silently; check the licences | PHASE 1 STUDY DONE, no ROM code changed: the licence/rename question and the phase 2 design are open | [[apps]] section "Shizuku fork: phase 1 study, quoted evidence" (origin/master), ticket tk-f9f972 notes |


## 2026-12-12 21:30Z - sepolicy fix merged, Shizuku merged, trailer rebuilt

| Demand | State | Proof |
| --- | --- | --- |
| First boot: app list domain and Obtainium preferences (tk-b4a0ab) | MERGED IN `flow`, ROM run pending | `overlay/apps/sepolicy/domain-applist.patch` declares the domain in platform private policy; run 49014954662 failed at `se_freeze_test` on the earlier public-attribute route; container build with the patch passed `se_freeze_test` and the neverallows; CI green on `8e160ce`; ROM run 49026611165 in progress |
| D15 Shizuku active by default (tk-f9f972) | MERGED IN `flow`, ROM run pending | `fix/tk-f9f972-shizuku` tip `4ce60e7` (ruff format fix `tests/python/test_module_info.py`); `tk ci-status` -> success; ff-merged into `flow` and pushed |
| perfd writes cpufreq (`group root system`) (tk-aea9df) | BRANCH READY, CI PENDING | `fix/tk-aea9df-perfd-cpufreq-group` catch-up merged on `flow` -> `8740b94`; diff against `flow` is the rc line and the test only |
| Presentation video (tk-928a4b) | DELIVERED, OWNER VERDICT PENDING | `$HOME/astraloid-video/astraloid-trailer.mp4`, 52.833 s, 1920x1080, h264+aac; intro cut to the yellow star; four angles read from the repo; CC0 music credited |

Console: 156ea02 attached, ROM `c02e22c` (not the new build). Measured read-only for tk-f30e33: display 0 navigationBars inset frame `[0,1032][1920,1080]` visible=true, 48 px, which is the band the owner sees under the assistant overlay; display 1 inset is 96 px (three-button size) and visible=false.

Damage notices: merges removed files that `flow` had already dropped (`overlay/sepolicy/astraloid_applist.te`, `scripts/split-release.sh`, `scripts/reassemble.sh`, `overlay/module-parity/*` in the old perfd branch); nothing was removed by hand.

## 2026-12-12 22:35Z - second ROM failure, trailer with demos

| Demand | State | Proof |
| --- | --- | --- |
| First boot: app data exemption (tk-b4a0ab) | ROM RUN RED AGAIN, cause proven | run 49026611165 (flow `8e160ce`) failed at `se_freeze_test`: "public attributes were added: astraloid_applist_trusted". The committed patch no longer adds it; the runner keeps its tree, whose `system/sepolicy/public/attributes` still carries the edit of the previous run, and `restore_appdata_neverallows` (`scripts/lib.sh`:173-181) no longer restores that file. Fix under way on the ticket |
| Presentation video (tk-928a4b) | UPDATED, owner verdict pending | 58.833 s; demo page after Turnkey (real Obtainium list capture) and after Complete (assistant Screen & Quick); music "Unsolicited trailer music" by Emma_MA, CC0; no demo for Reliable/Fast (screenrecord fails on the device, assistant overlay blank after a dream cycle) |
| Assistant popup after the screensaver (tk-bfe1ef) | WINDOW RESTORED, RENDERING NOT PROVEN | after a dream cycle with the panel open, the window is back (`dumpsys window windows`, display 1) but screenshots show the launcher through it: the restored overlay is blank. The earlier note proved the window count only |

## 2026-12-13 00:20Z - video demos, categories and icons measured, tk-bfe1ef merged

| Demand | State | Proof |
| --- | --- | --- |
| Presentation video (tk-928a4b) | RECUT, owner verdict pending | `$HOME/astraloid-video/astraloid-trailer.mp4`, 61.845 s, 1920x1080, h264+aac, 16.8 MB. Obtainium demo is now a real `screenrecord --display-id 4630946482288158084` capture (321 frames over 10 s, the list scrolling with its "Emulator 36" section header) instead of 26 stills at 8 fps; the assistant demo shows both panels, the mapper on the top screen and Hardware & Games on the bottom one; UI sounds added (whoosh on each cut, a tick per demo, one low hit on the logo), synthesized so no licence applies |
| Obtainium categories missing (tk-68aa8f) | CAUSE PROVEN, fix in the next ROM | console 156ea02, ROM c02e22c: `/product/etc/obtainium/` has no `obtainium-prefs.xml` and `/system_ext/etc/init` has no `astraloid-obtainium-prefs`, so the app keeps its own three keys and renders a flat list. The pref merged by hand (same rule as `prefs-merge.c`, file owned `u0_a90`, `app_data_file` with its categories): the list immediately shows "Emulator 36" as a section |
| Obtainium icons | NOT ACHIEVABLE FROM THE JSON | `apps_provider_lifecycle.dart` (`updateAppIcon`, `saveApps`) reads the icon from `installedInfo.applicationInfo.getAppIcon` and deletes `iconsCacheDir/<id>.png` when the app is not installed; a pack entry has no icon field |
| Assistant rendering after a dream (tk-bfe1ef) | FIX MERGED | `15d0b21` on `flow`: `ThorOverlay.hide()` destroys the WebView and resets its state, as `ThorTopOverlay.hideEditMode()` already did; CI success on the exact tip; flash and screenshots still to do |
| App-data exemption (tk-b4a0ab) | FIX MERGED | `a42a241` then `1bbcec2` on `flow`: `restore_appdata_neverallows` also restores `public/attributes`; `tests/apps/test.sh` proves it on a throwaway sepolicy repo |

## 2026-12-13 08:30Z - btrfs and NTFS volumes mountable (tk-dd0d7d)

| Demand | State | Proof |
| --- | --- | --- |
| Removable volumes in modern filesystems: btrfs and NTFS usable from Settings and file managers (owner, 2026-12-13: the ROM does not support btrfs and should take ext4, btrfs, NTFS and the other modern formats) | DONE-UNVERIFIED: source delivered, no ROM, no device | branch `fix/tk-dd0d7d-vold-btrfs` (tip in the ticket note); `overlay/vold/vold-mount-btrfs-ntfs3.patch` applies to the synced `system/vold` (`git apply --check`); `bash tests/test.sh` and `scripts/lint.sh` exit 0; no new SELinux policy, mechanism in [[Handoff-Current-State]] |

## 2026-12-13 04:55Z - overlay covers the gesture bar, bottom inset left to the owner (tk-f30e33)

| Demand | State | Proof |
| --- | --- | --- |
| Transparent strip under the top overlay (tk-f30e33 a) | DONE-PROVEN, merged in `flow` | `0c5a4a2`: `setFitInsetsTypes(0)` and `setFitInsetsSides(0)` on the three overlay `LayoutParams` (`ThorOverlay.show`, `ThorTopOverlay.showWhiteMode`, `ThorTopOverlay.showEditMode`); `tests/assistant/test.sh` requires both calls before `addView` on the three sites; CI build 49032893353 and tk 49032893319 success on `0c5a4a2`; the test is green on `6bcf9cf` (2026-12-13) |
| Bottom panel keeps a 96 px navigationBars inset (tk-f30e33 b) | OWNER DECISION PENDING, unchanged | display 1 `InsetsInsets bottom=96` (three-button size) against 48 on display 0 (gestural), `visible=false`, measured 2026-12-12 on console 156ea02, ROM `c02e22c`; ticket note tk-f30e33 |

## 2026-12-13 - correction: ntfs3 label (tk-dd0d7d)

The btrfs/NTFS row above stands (branch, tests, lint) with one correction: ntfs3
is labelled by its own genfscon type (`astraloid_ntfs3`), not by the
portable-storage context= option, which vold may not apply to an ntfs3 superblock
(it starts unlabeled and vold is not granted `unlabeled:filesystem`). btrfs keeps
`context=u:object_r:sdcard_posix:s0`. Mechanism and proofs:
[[Handoff-Current-State]], correction section; branch tip `c731f7d` on
`fix/tk-dd0d7d-vold-btrfs`.


## 2026-12-13 14:00Z - the 8 green PRs, auto-merge and release on by default (owner question)

| Demand | State | Proof |
| --- | --- | --- |
| Merge the 8 green pull requests (owner: "pourquoi il y a 8 pr verte non merge ?") | DONE-PROVEN | cause: the auto-merge job needed `vars.TK_AUTO_MERGE == 'true'` and `tk ci merge` refuses a public repository ("merge left to a human", run 49111595235); merged by hand into `flow` `854ceec` (tk-e1dd9a, tk-f9f972, tk-b611d1, tk-b4a0ab, tk-aea9df, tk-3fd0c1, tk-42130c, tk-68aa8f), 0 open PRs after |
| Auto-merge works on its own (owner order, repeated) | DONE-PROVEN | tk-5a2e54: job on by default, tk opens the PR, a second step merges it pinned to the tested sha; it merged PR #36, #37, #38 and #39 with no human (flow `c152175`, `e7cfd89`, `07dc58a`, `9bbab68`) |
| A merged branch deletes itself | DONE-PROVEN | tk-6899d3: token pushes start no workflow, so the cleanup job never ran on the job's merges; the job now deletes the branch (PR #39 merged, branch gone from origin) |
| Release and OTA page published by default (owner order) | DONE-UNVERIFIED | tk-ae4c20: `ASTRALOID_RELEASE_PUBLISH != 'false'`; the channel release is created once; next ROM run 49118981453 (flow `07dc58a`); the Pages feed still needs the owner's Settings > Pages > Source = GitHub Actions |
| Host test toolchain green on flow | DONE-PROVEN | tk-d77582: SC2337 in three test scripts; flow `e7cfd89` passes `bash tests/test.sh` and `scripts/lint.sh` on this host |
| L1 cleanup | DONE-PROVEN | 13 merged remote branches deleted by hand, 34 local branches and their clean worktrees pruned (`scripts/prune-merged.sh --apply`); 8 branches left on purpose (unmerged or no commit of their own) |


## 2026-12-13 21:30Z - owner QCM on the console, fixes and the night ROM

The owner tested the running ROM (07dc58a) item by item; each line carries his
verdict. QCM = the two-choice list he asked for.

| Demand | State | Proof |
| --- | --- | --- |
| Assistant opens by itself on the lock screen (tk-bfe1ef) | DONE-PROVEN | owner: fixed; note on the ticket |
| Panel after a dream with the panel open comes back blank (tk-bfe1ef, second bug) | DONE-PROVEN | owner: fixed (15d0b21) |
| Controls and gauges: brightness, LEDs, triggers, fan, GPU/FPS, current app (tk-e4c55a) | DONE-PROVEN | owner: fixed |
| OLED Repair removed (tk-1338b7) | DONE-PROVEN | owner: gone |
| No permanent assistant notification (tk-42130c) | DONE-PROVEN | owner: fixed |
| Bottom wallpaper centred (tk-ea77a6) | DONE-PROVEN | owner: fixed |
| Obtainium: no popup, list filled with its categories (tk-b4a0ab, tk-68aa8f) | DONE-PROVEN | owner: fixed |
| Boot animation (tk-8e038a) | DONE-PROVEN | owner: fixed |
| Setup wizard colours on every boot (tk-79df4f, tk-6e7653) | DONE-PROVEN | owner: colours right, live overlay of the reverted build |
| Mapping profiles all show the same config (tk-c1fb85) | DONE-UNVERIFIED: fix merged in `flow` (PR #46, `1d71163`) | cause: every save copied the active slot into `pkg.json`, which is the default profile; the picked slot now goes to `<pkg>.slot` and the engine loads it (`readProfileFile`). `tests/assistant/test.sh`, `tests/test.sh`, lint, javac green |
| Focus lock "auto" broken (tk-617240) | DONE-UNVERIFIED: branch `fix/tk-617240-focus-auto` `1ab6302` | cause: the lock skipped virtual input devices, and with a layout loaded the game only sees "Thor Virtual Gamepad"; virtual pads are bound now |
| Shizuku row has no card or icon in Settings (tk-f9f972) | DONE-UNVERIFIED: merged in `flow` (PR #47, `bc0ca86`) | cause: the tile declared no group key, so DashboardFragment put it straight on the screen; it joins `top_level_system_info_category`, checked against the synced Settings layout |
| Gestures never active on the bottom screen (tk-5b08c5) | DONE-UNVERIFIED: fix merged in `flow` (PR #49, `96ac919`); the 21:50Z section below carries the fix | `DesktopExperienceFlags.java:131` (taskbar on connected displays, on by default) makes `NavigationBarControllerImpl.java:425-429` skip the navigation bar of a non-default display; the gesture mode only drives the default display. Needs the console to tell a Taskbar from a NavigationBar on display 1 before a patch is written |
| btrfs SD card not mounted (tk-b611d1) | BLOCKED-OWNER | the card carries `compat_ro` block-group-tree (0x8), a 6.1 feature the 5.15 kernel lacks; a hand backport touches the on-disk extent tree and cannot be proven without the console. Routes: convert the card once (`btrfstune --convert-from-block-group-tree`, after a backup) or bump the kernel |
| Primary screen: games and gamepad (tk-33569a) | HELD BY OWNER | owner: not tested, he will set his games up first |
| Recovery freezes when left idle (tk-d10400) | IN-PROGRESS | console in recovery since 21:48 but `adb devices` says `unauthorized`; the owner has to pick Advanced > Enable ADB before idle for the capture |
| Final ROM of the night | SCHEDULED | cron 05:30 dispatches `build.yml --ref flow -f signing=release`; `flow` holds the profile, Shizuku row and colour fixes |

Also closed on proof, not on the owner's word: tk-a7ec93 and tk-c9fbc0 (both
commits are ancestors of `flow`, and ROM run 49072041497 is green on them).

## 2026-12-13 19:15Z - first publication attempts

| Demand | State | Proof |
| --- | --- | --- |
| Release on GitHub with the ROM (tk-e1dd9a) | IN-PROGRESS | run 49137044705: `rom` success in 1h52m47s, 8 assets published, zip upload out of memory; fixed (PR #42), run 49151919491 queued |
| OTA feed on GitHub Pages | BLOCKED | Pages answers 404; owner setting Settings > Pages > Source = GitHub Actions (corrected 2026-12-13 21:40Z: the owner had enabled Pages days ago; the 404 is the absence of any successful deploy, because run 49137044705 failed at `release` and `pages` was skipped; `gh run view 49137044705 --json jobs` -> release failure, pages skipped) |

## 2026-12-13 21:50Z - gesture navigation on the bottom panel (tk-5b08c5)

| Demand | State | Proof |
| --- | --- | --- |
| Gesture navigation active on the bottom screen too (owner live test 2026-12-13) | DONE-UNVERIFIED: merged in `flow` (PR #49, `96ac919`), no ROM, no flash | cause proven on console 156ea02 (`CP2A.260605.016`): display 1 `Taskbar` window `fillx96`, `navigationBars` inset `bottom=96` against 48 on display 0, `Taskbar at display 1 mNavMode=THREE_BUTTONS` against `NO_BUTTON` on display 0, `DisplayController.Info (displayId=1) navigationMode=THREE_BUTTONS`, and `EdgeBackGestureHandler` holding only `displayId=0`. Fix: `overlay/branding/launcher/navigation-mode-secondary-display.patch` (external-display test becomes `Display.TYPE_INTERNAL`, taskbar follows the device mode, overlay refresh covers every display) and `overlay/branding/framework/edge-back-internal-display.patch` (back gesture on a built-in display outside desktop mode), applied by `patch_launcher` and the new generic `patch_framework`. Both patches `git apply --check` clean on the synced tree HEAD; the four patched sources compile with the tree's javac and Kotlin 2.2.0 against the Soong classpaths; `tests/branding/test.sh`, `tests/test.sh`, `scripts/lint.sh` green; cause and expectations in [[Technique-Displays]] |

## 2026-12-13 22:00Z - owner questions while the ROM builds

| Demand | State | Proof |
| --- | --- | --- |
| Holding the AYN button opens the recents screen (the console has no recents key) | IN-PROGRESS: merged in `flow` (`304e5b7`, PR #50), no ROM, no flash | `85cb35d`: `ThorKeyService` times a 600 ms hold of `KEYCODE_F24` and injects `KEYCODE_APP_SWITCH` through `InputManager.injectInputEvent`; `INJECT_EVENTS` declared and allowlisted; a short press keeps opening the assistant. `tests/assistant/test.sh`, `tests/test.sh`, `scripts/lint.sh` green; ticket tk-a84bba |
| btrfs card writable | OPEN, blocked by the on-disk format | block-group-tree is a 6.1 feature and no 5.15 backport exists; the card **mounts read-only today** (console 156ea02, `mount -t btrfs -o ro /dev/block/mmcblk1p1` rc 0, label "AYN Thor"); the writable route is one offline conversion (`btrfstune --convert-from-block-group-tree`, installed on the owner PC) or a kernel bump; tk-b611d1 |
| 16 KB pages instead of 4 KB | BLOCKED, proven | the page size is `CONFIG_ARM64_16K_PAGES`, reachable in this tree, but `/data` and `/metadata` are f2fs (`adb shell mount`) and this 5.15 tree refuses any other page size (`fs/f2fs/super.c:4814-4816` "F2FS not supported on PAGE_SIZE(%lu) != %d"): the ROM would not mount /data. Android 16 asks for 16K-compatible apps, not a 16K kernel. Ticket tk-1cbe10 |
| Final ROM with every fix of the evening | IN-PROGRESS | `flow` `304e5b7`; build run 49170016616 dispatched 22:04Z with `signing=release`; runs 49167864872 (21:43Z) and the 05:30 cron were cancelled so one build ships everything |

## 2026-12-13 22:30Z - night orders

| Demand | State | Proof |
| --- | --- | --- |
| Converted btrfs card writable on the console (tk-b611d1) | DONE-PROVEN | owner: card in the console, writing works |
| Pin the touch keyboard to the bottom panel, button in the keyboard UI, bottom by default (tk-ba0999) | IN-PROGRESS | agent ae276679aea07d4ba |
| Console left to the agent for the night; no factory reset (adb would be lost) | IN-PROGRESS | plan: after run 49170016616, install the ROM by A/B update_engine from Android (data and adb kept), then check the fixes |

## 2026-12-14 00:11Z - ROM run 49170016616

| Demand | State | Proof |
| --- | --- | --- |
| Final ROM with every fix of the evening, published whole on GitHub (tk-e1dd9a) | DONE-UNVERIFIED on console: built and published, not yet installed | run 49170016616 rom+release success; release astraloid: zip + 5 images dated 20261213 |
| OTA feed (tk-6199d3) | BLOCKED, owner act | pages job: "Branch flow is not allowed to deploy to github-pages due to environment protection rules"; main is 246 commits behind flow and the monthly cron runs from main: promotion flow -> main by the owner |

## 2026-12-14 01:19Z - keyboard merged, console left as is

| Demand | State | Proof |
| --- | --- | --- |
| Keyboard pinned to the bottom panel by default, pin button (tk-ba0999) | DONE-UNVERIFIED in ROM: seen on console with pushed modules; open: re-pin applies at next focus, first focus after boot sometimes empty; LatinIME became privileged (owner to validate) | e7953c3, PR #51, flow d28c145 |
| Install the night ROM on the console | BLOCKED, owner yes | overlayfs from the module pushes; restore refused (gray zone, owner away) |

## 2026-12-14 04:05Z - morning ROM

| Demand | State | Proof |
| --- | --- | --- |
| ROM with every fix including the keyboard pin | DONE-UNVERIFIED on console | run 49190904098, flow d28c145, astraloid-24.0-20261214 zip |

## 2026-12-14 - debloat: calculator and browser (tk-8c5560)

| Demand | State | Proof |
| --- | --- | --- |
| Disable the LineageOS calculator and browser on first boot | DONE-UNVERIFIED in ROM: host tests pass, not merged; an already installed console does not get them (`astraloid_default_debloat`=1) | aea8131, branch fix/tk-8c5560-debloat-calc-browser |

## 2026-12-14 - debloat merge state (tk-8c5560)

| Demand | State | Proof |
| --- | --- | --- |
| Disable the LineageOS calculator and browser on first boot | MERGED into flow, supersedes the "not merged" row above; DONE-UNVERIFIED on a console | 760ef2c, merge 7931076 (PR #52), host test rc0 |

## 2026-12-14 - release shape (tk-1b942b)

| Demand | State | Proof |
| --- | --- | --- |
| One release per real change, automatic rebuilds update it, only the files needed to flash, Astraloid v1 | BRANCH PUSHED, merge and first real publication pending | 97eff07 on fix/tk-1b942b-release-shape; `bash tests/test.sh` and `bash scripts/lint.sh` rc0 |

## 2026-12-14 - release shape in flow (tk-1b942b)

| Demand | State | Proof |
| --- | --- | --- |
| One release per built change, rebuilds append their dated zip, only the flashable files, Astraloid v1 | MERGED in `flow` (PR #62, `0951f60`); first real publication pending | `97eff07` is an ancestor of `origin/flow`; re-checked on `origin/flow`: `bash tests/test.sh` rc0, `bash scripts/lint.sh` rc0; `tests/release/test.sh` and `tests/ota/test.sh` now assert the schedule and dispatch publication, the `signing=release` guard, the committed `version-major`, and the feed URL of the published tag with the LineageOS `version` field (79ca5af) |

## 2026-12-14 - release shape assertions merged (tk-1b942b)

| Demand | State | Proof |
| --- | --- | --- |
| Stricter assertions of the release shape (schedule and dispatch publication, signing guard, committed major, feed URL) | MERGED in `flow` (PR #63, `3fe30d2`) | `79ca5af`; tk run 49344287445 success on that sha; `bash tests/test.sh` and `bash scripts/lint.sh` rc0 |

## 2026-12-14: Updater app rebrand and release text (tk-2645e6)

| Demand | State | Proof |
| --- | --- | --- |
| "le background de mis a jours montre lineage [...] c'est a rebrand"; update texts based on the GitHub release description | DONE-UNVERIFIED on console | branch `fix/tk-2645e6-updater-brand`; `bash tests/test.sh`, `scripts/lint.sh`, `scripts/gate-python.sh` rc0 |
## 2026-12-14 21:00Z - recents of both panels, with a move action (tk-07c392)

| Demand | State | Proof |
| --- | --- | --- |
| Recents only on the top panel, listing the tasks of both panels, each card with an action that sends the app to the other panel; no recents on the bottom; the AYN hold opens recents on top; a moved app keeps running | MERGED into `flow`, NOT VERIFIED on a console | PR #70, merge commit `01ee355`; `feature/tk-07c392-recents-move` `2719fe5` unchanged in it (`git diff` empty); CI on `2719fe5`: build 49392204071 success, tk 49392204009 success; `overlay/branding/launcher/recents-both-panels.patch`, Technique-Displays 21:20Z entry; `bash tests/branding/recents.sh`, `bash tests/test.sh` and `bash scripts/lint.sh` exit 0; javac and kotlinc 2.2.0 of the tree compile the patched sources |
| French labels were appended after `</resources>` by the merged patch, so aapt2 dropped them | FIXED, NOT VERIFIED on a console | branch `fix/tk-07c392-fr-strings`; ElementTree parse of the applied file red then green, `bash tests/branding/recents.sh` red then green, `bash tests/test.sh` and `bash scripts/lint.sh` rc0 |
| A host guard refuses a move with no launch display, a `startActivity` that would restart the app, and a card launch on the listing panel (tk-07c392) | MERGED in `flow` (PR #73, `6c4ea7b`), NOT VERIFIED on a console | `371471a`, `c92faa7`; `git merge-base --is-ancestor c92faa7 origin/flow` rc0; CI on `c92faa7`: build 49409182025 and tk 49409182024 success; `bash tests/branding/recents.sh`, `bash tests/test.sh` and `bash scripts/lint.sh` rc0 |

- 2026-12-14 22:30Z: a host guard now refuses a move that carries no launch display, a
  `startActivity` in place of `startActivityFromRecents`, and a card launch that would use the
  listing panel instead of the task's own screen. Branch `feature/tk-07c392-recents-move`,
  commit `371471a` (pushed, not merged). Red then green: a copy of the patch with
  `getContext().startActivity(` prints `recents: the move would restart the app instead of moving
  its task` and exits 1; the committed patch prints `recents: ok`. `bash tests/test.sh` ->
  `tests passed`, `bash scripts/lint.sh` exit 0, tree javac 21 and kotlinc 2.2.0 exit 0 on the
  patched sources.

- 2026-12-14 22:40Z: both commits are in `flow` (PR #73, merge commit `6c4ea7b`); CI on
  `c92faa7` is green (build 49409182025, tk 49409182024), and the host checks were re-run green
  on it. The console proof is still missing.

## 2026-12-15 - config packs detected per installed app (tk-99f2e6)

| Demand | State | Proof |
| --- | --- | --- |
| Packs auto-detected per installed app, zip named by the Android package id, no pack in the ROM | built, host-tested, not built by Soong, not seen on a console, no real release in the mirror repository | `bash tests/assistant/test.sh` (PackClientTest: asset name to package id, non-package asset ignored, uninstalled app ignored, id mismatch refused; PackManifestTest; sources file holds no pack id), `bash tests/apps/test.sh`, `bash tests/test.sh`, `bash scripts/lint.sh`, `bash scripts/gate.sh` |

## 2026-12-14 - config packs from a verified release (tk-98547f)

| Demand | State | Proof |
| --- | --- | --- |
| Config pack as a verified release asset, last-release detection, manifest, shared storage, atomic writes, applied digest, auto-apply on install and on a newer pack | built, not built by Soong, not seen on a console | `bash tests/assistant/test.sh` rc0 (PackManifest/Diff/Archive/Store/Client tests), `bash tests/apps/test.sh` rc0, `bash scripts/lint.sh` rc0, `bash scripts/gate.sh` rc0 |
| Inline red/green choice per hunk, icon-only apply-all/deny-all, default deny, French and English | built, not seen on a console | `docs/Technique-Config-Packs.md`; the UI builds (tsc + vite singlefile), prettier and oxlint pass |


## 2026-12-14 - config pack updated forever without touching a user line (tk-98547f)

| Demand | State | Proof |
| --- | --- | --- |
| Three-way merge per file (base snapshot + digest, ours, theirs), user line never touched, pack lines otherwise applied, foreign file left alone and reported | built, host-tested, not seen on a console | `tests/assistant/PackMergeTest.java`, `PackApplyTest.java`, `PackStoreTest.java`; `PackMerge`, `PackApply`, `PackStore.readBase/writeBase` |
| Read-only per-file report (kept / updated / added), icon-only apply-all and deny-all, no per-line prompt, French and English, theme tokens | built, UI bundle not rebuilt here | `overlay/thor-assistant/ui/src/components/config-packs.tsx`, `lib/i18n.ts` |
| Auto-apply on install (LauncherApps, including an unchanged tag through `apps.tsv`) and on a newer pack; nothing baked in the image | built, not seen on a console | `ConfigPacks.refresh(String)`, `ConfigPacks.adopt` |
| v1 limit in UI and docs: an app private /data/data config out of scope | stated | `pack.limit` in both dictionaries; `docs/Technique-Config-Packs.md` |
| No line of either side lost at a block boundary; the base holds only what the pack applied | built, host-tested, not seen on a console | host probe on the previous revision lost a user line and a pack line; `PackMergeTest` (user insertion inside a pack block, pack insertion inside a user block, next base of a deferred and of an applied region) and the `base` assertions of `PackApplyTest` pass |
| A file of a few thousand lines is merged line by line; past the 16M-cell bound it is left alone and reported `large` | built, host-tested, not seen on a console | probe on the previous revision, 1500 lines, pack change silently dropped (`changed=false kept=1500 updated=0`); `PackMergeTest` now covers 1500 lines untouched and user-edited, and the bound; `PackApplyTest` covers the `large` decision |


## 2026-12-14 23:00Z - the ROM job stopped on its own release-version check (tk-2645e6)

| Demand | State | Proof |
| --- | --- | --- |
| The ROM built on `flow` after the Updater work | FIXED AND MERGED, build relaunched | cause, from the sources: `get_build_var PRODUCT_PRODUCT_PROPERTIES` prints the whole list on one line (`build/soong/cmd/soong_ui/main.go`, `dumpVar`: `fmt.Println(varData[varName])`; `dump-many-vars` in `build/make/core/dumpvar.mk`), so the whole-line test added with the release version could never match: run 49405071803, `rom` stopped with "ro.astraloid.release is not v1.0 in PRODUCT_PRODUCT_PROPERTIES" while the non-anchored `ro.astraloid.version` test just above it passed. Fix: `verify_release_property` in `scripts/lib.sh` splits the dump into words and matches the property exactly, an empty version is refused; `tests/test.sh` covers the single-line dump, a missing property, a divergent version and the empty argument. `2bb38e9`, PR #74 (flow `266a86c`), `bash tests/test.sh` rc0, `scripts/lint.sh` rc0 |
| A signed ROM for the morning | IN PROGRESS | run 49415041006, `flow` `266a86c`, `signing=release` |



## 2026-12-14 23:35Z - second ROM build failure and relaunch

| Demand | State | Proof |
| --- | --- | --- |
| ROM run 49415041006 stopped on the launcher patch | FIXED AND MERGED | `recents-both-panels.patch` creates two files, `restore_launcher` only ran `git checkout` and the runner tree persists: "already exists in working directory". `git clean` added to `restore_launcher`; test in `tests/branding/test.sh` red with the same error before the fix. `2a74231`, PR #77 (flow `3d022dc`) |
| Signed ROM with the config packs for the morning | IN PROGRESS | run 49420669232, `flow` `3d022dc`, `signing=release` |



## 2026-12-15 01:48Z - signed ROM of the night published

| Demand | State | Proof |
| --- | --- | --- |
| Signed ROM of `flow` with every merged fix, to test in the morning | DONE-UNVERIFIED on console: built and published, not installed | run 49420669232 (`flow` `3d022dc`): `rom` success, `release` success; release `v1.0`: `astraloid-1.0-20261214-UNOFFICIAL-odin2thor.zip` (1396910181 bytes) + boot, dtbo, recovery, vbmeta, vendor_boot images |
| OTA feed | BLOCKED, owner act | same run, job `pages` failure (environment protection, see 2026-12-13) |


## 2026-12-15 - black recents card (tk-f6a3bf)

| Demand | State | Proof |
| --- | --- | --- |
| An app open on the bottom screen is a black card in the top recents | DONE-UNVERIFIED on console: cause proven on 156ea02 (task 71, `thumbnail=null`), fix is a patch, not flashed | `overlay/branding/launcher/recents-other-panel-snapshot.patch`, `tests/branding/recents.sh` red then green; section in Technique-Displays.md |

## 2026-12-16 - mapping editor and no-scroll dashboards (tk-ac3a01)

| Demand | State | Proof |
| --- | --- | --- |
| 1. Keybind tab: dead height on unequal, oversized margins around the bind list | DONE-PROVEN on console 156ea02 | the checkbox and the use list share one 48 dp row, no reserved spacer, so the 104 css px of nothing left the panel |
| 2. Mouse tab: identical air before the drawing, between the drawing and the slider, and after the slider | DONE-PROVEN on console 156ea02 | three `flex-1` airs measured at 123 css px each on a 902 css px row (eval of the live page) |
| 6. No scroll on the bottom screen, and on every dashboard | DONE-PROVEN on console 156ea02 | `overflow-y-auto` gone from both TabsContent and the mapping popup, kept only by the two Packs app lists; `tests/assistant/test.sh` asserts it |
| 7. A vertical swipe on a Slider must not move its thumb | DONE-UNVERIFIED: built and deployed, gesture not replayed by hand | `ui/src/components/ui/slider.tsx` drops the value change once the movement is 8 px vertical |
| 8. One rebind list shared by the four tabs, so a control taken in any mode shows in all of them | DONE-PROVEN on console 156ea02 | placing A in Touch shows "A PLACE" in the Remap row and strikes A in its palette |

Console 156ea02, bottom panel 1240x1080 and top panel 1920x1080, adb root, no reboot, no setting changed.

## 2026-12-16 17:20 local - mapping editor, second pass (tk-ac3a01)

| Demand | State | Proof |
| --- | --- | --- |
| Use list right-aligned so it no longer touches the checkbox label, and the label much shorter ("Diagonal normalization (disable for anti-cheat)" was too long) | DONE-PROVEN on console 156ea02 | the row reads "Diagonal norm" on the left and the uses hug the right edge; the full wording stays as the label's title |
| Pressing a physical pad button must press it in the overlay again | DONE-PROVEN on console 156ea02 | the palette control lights while the button is held: getComputedStyle(B).boxShadow -> "rgb(231, 228, 240) 0px 0px 0px 3px" held, "none" after release |
| A control could be assigned twice, once in Touch and once in a rebind | DONE-PROVEN on console 156ea02 | taking a control in one mode releases its use in the others: placing B in Touch removed "B -> F4 BIND", remapping A -> B removed "A PLACE" |

Console 156ea02, display 0, adb root, taps and sendevent on the built-in pad, no reboot.
Checks: bash tests/assistant/test.sh rc0, bash tests/test.sh rc0, bash scripts/lint.sh rc0,
./astraloid module ThorAssistant rc0, bash scripts/deploy-module.sh ThorAssistant rc0.
