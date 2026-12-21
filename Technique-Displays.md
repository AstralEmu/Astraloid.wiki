# The two panels on LineageOS (thor-module, tk-33569a)

Status: **diagnosis only, nothing changed**. The owner wants the top panel to be the
primary display so that emulators behave like on the stock firmware. This page records
what was measured on the console and where the code decides it.

## What the console reports

Measured on 2026-12-11 with `dumpsys display`, `dumpsys activity activities` and
`dumpsys window` (read-only; no flash, no adb write):

| Fact | Value |
| --- | --- |
| Display 0 | top panel, `local:4630946441858561667`, 1920 x 1080, internal, `FLAG_ALLOWED_TO_BE_DEFAULT_DISPLAY` |
| Display 1 | bottom panel, `local:4630946482288158084`, 1240 x 1080, internal |
| Home of display 0 | `com.android.launcher3/.uioverrides.QuickstepLauncher` |
| Home of display 1 | `com.android.launcher3/.secondarydisplay.SecondaryDisplayLauncher` |
| Focus | one focused window per display; `mTopFocusedDisplayId` follows the last touched display |

So the framework's *default* display is already the top panel. What makes the bottom
feel primary is that it hosts its own launcher: an app tapped there starts on display 1.

## Where it is decided

| Step | Proof in the synced tree |
| --- | --- |
| The platform names the launcher of a secondary display | `frameworks/base/core/res/res/values/config.xml:5722` (`config_secondaryHomePackage` = `com.android.launcher3`) and `:5725` (`config_useSystemProvidedLauncherForSecondary`) |
| That launcher opens an app on the display it lives on | `packages/apps/Launcher3/src/com/android/launcher3/views/ActivityContext.java:524` (`ActivityOptions.setLaunchDisplayId(v.getDisplay().getDisplayId())`) |
| The secondary home is a launcher3 component, not a separate app | `packages/apps/Launcher3/src/com/android/launcher3/secondarydisplay/SecondaryDisplayLauncher.java`, `PinnedAppsAdapter.java` |

## Options, none applied

- **A. Patch the launch target.** Build-time patch (like the recovery branding) of
  `ActivityContext.getActivityLaunchOptions` for the secondary launcher so its launches
  use `Display.DEFAULT_DISPLAY`. The bottom keeps its grid; a game opens on the top
  panel and the bottom stays usable for its own surfaces.
- **B. Remove the secondary home.** A static RRO setting `config_secondaryHomePackage`
  to empty. What the bottom then shows (nothing, or a blank wallpaper) must be checked
  on the device before choosing it.
- **C. Nothing.** Start games from the top launcher; the bottom remains a second
  launcher.

The owner's choice is required: A changes the platform sources (a patch, not an
overlay), B removes a feature, C leaves the observed behaviour.

## How to verify a fix on the device

    adb shell dumpsys activity activities | grep -E '^Display #|topResumedActivity'

A game launched from the bottom grid must then appear under `Display #0`.

## 2026-12-11, owner decision and second reading (tk-f22347, tk-33569a)

The owner ruled out option A above: a launch target is never forced.

### Long press menu (tk-f22347)

`overlay/branding/launcher/screen-choice.patch`, applied by `patch_launcher` (`scripts/lib.sh`)
before the build and undone before a sync; a patch that no longer applies stops the build.
It adds "Top screen" and "Bottom screen" to the long press menu of the top launcher
(`QuickstepLauncher`) and of the bottom one (`SecondaryDragLayer`). The tap path
(`ActivityContext.getActivityLaunchOptions`) is untouched. "Top" is the default display,
"Bottom" the first other display that is not private; with a single screen neither entry
shows. The labels are English only. The taskbar menu is not patched.

Proof: `git apply --check` on the synced tree, and the tree's JDK 21 `javac` compiles the three
patched Java files against the built Launcher3 classpath (the two new string ids replaced by
an existing one, the prebuilt `R` class predates them). Not verified: Soong build, behaviour on
the console, in particular moving an already running task to the other screen.

`patch_launcher` now syncs the patch with whichever launcher the build fetched: the
LineageOS one, or the PC Launcher3 of the linux module
(`mateusseiboth/android_packages_apps_Launcher3`, pinned `0d4b98e` by
`modules/linux/manifest.xml` of the lineage-linux merge the workflow pin carries). The
fork builds its shortcut list from the same opening lines, so the QuickstepLauncher hunk
keeps the context both trees share and loses its stock-only trailing lines, accepted by
`Regress-Accept` (tk-10c00e). The two launcher revisions are kept as
`tests/branding/fixtures/{lineage,pc}-QuickstepLauncher.java`; `tests/branding/test.sh`
applies the patch to both.

Correction (2026-12-21, tk-10c00e): the paragraph above is superseded. The fork-shaped
file is not a trimmed stock hunk and no Regress-Accept applies:
`overlay/branding/launcher/screen-choice.patch` keeps its committed bytes for the
LineageOS launcher, and the copy beside it,
`overlay/branding/launcher-fork/screen-choice.patch`, is a full regeneration from the
fork tree (mateusseiboth 0d4b98e) carrying the fork hunk `@@ -527,6 +529,7`, which
fits because the fork adds its Linux jump list right after the list first entry.
`patch_launcher` (scripts/lib.sh) selects the fork copy when the synced launcher
carries the fork marker `src/com/android/launcher3/model/LinuxApps.kt`; a stale fork
copy stops the build like the other patches. The two launcher revisions are recorded
as `tests/branding/fixtures/{lineage,pc}-QuickstepLauncher.java` and the fixture tests
apply each patch to its own launcher; the routing of `patch_launcher` is replayed in
tests/branding/test.sh. The red proof: the committed patch refuses the fork fixture
(`the screen-choice patch does not apply to the pc launcher`).

### Primary screen (tk-33569a): cause not proven, nothing changed

| Fact read in the synced tree | Proof |
| --- | --- |
| The top panel is declared the default display | `device/ayn/odin2thor/configs/display/display_layout_configuration.xml`, state 0 |
| Each display keeps its own focus | `hardware/ayn/overlay/dualscreen/DualScreenFrameworksResCommon/res/values/config.xml` (`config_perDisplayFocusEnabled`) |
| A key without a display id, as from a gamepad with no display association, goes to the focused display | `frameworks/native/services/inputflinger/dispatcher/InputDispatcher.cpp`, `getTargetDisplayId` |
| The focused display is the top focused display of the window manager | `frameworks/base/services/core/java/com/android/server/wm/RootWindowContainer.java:482-486` |
| Touching a window moves its display to the top | `wm/WindowState.java` `handleTapOutsideFocusInsideSelf`, `wm/WindowManagerService.java` `onPointerDownOutsideFocusLocked` |

So by the code, one touch on the bottom panel sends the gamepad there. This is a lead: it is
not established that it is what the owner calls "the bottom screen is the main one", and the
two console readings disagree (`mTopFocusedDisplayId` 1, then 0). Needed: how the owner sees
it (after boot, after a touch on the bottom, or without any touch), and in that state:

    adb shell dumpsys window | grep -E 'mTopFocusedDisplayId|mCurrentFocus'
    adb shell dumpsys input | grep -E 'FocusedDisplayId|AssociatedDisplay'

## Gesture navigation on the bottom panel (tk-5b08c5, 2026-12-13)

Superseded by tk-e798bc (section below): the two patches described here are removed from the build.

Status: **cause proven in the sources and on the console, fix merged into `flow` (PR #49, `96ac919`), nothing flashed**.
Owner report 2026-12-13: gesture navigation works on the top screen, never on the bottom one,
which keeps its three-button bar (the 96 px inset of tk-f30e33 b).

### What the console shows

Console 156ea02, build `CP2A.260605.016` (incremental `1797173722`), read-only on 2026-12-13:

| Fact | Command and value |
| --- | --- |
| The device is in gesture mode | `settings get secure navigation_mode` -> `2`; `cmd overlay list` -> `[x] com.android.internal.systemui.navbar.gestural` |
| The bottom panel's bar is a Taskbar | `dumpsys window displays`: display 1 `mNavigationBar=Window{... Taskbar}`, `mHasBottomNavigationBar=true` |
| It is laid out as three-button | display 1 `InsetsSource type=navigationBars frame=[0,984][1240,1080]`, `mInsetsHint=...bottom=96`, flags empty; display 0 has `bottom=48` and `flags=SUPPRESS_SCRIM|ANIMATE_RESIZING` |
| The taskbar itself took three-button mode | `dumpsys activity service com.android.launcher3/com.android.quickstep.TouchInteractionService`: `Taskbar at display 1` `mNavMode=THREE_BUTTONS`, `mWindowLayoutParams.height=96px`; `Taskbar at display 0` `mNavMode=NO_BUTTON`, `height=48px` |
| The per-display information says the same | same dump, `DisplayController.Info (displayId=1)` -> `navigationMode=THREE_BUTTONS`; display 0 -> `NO_BUTTON` |
| No back gesture on the bottom panel | `dumpsys activity service com.android.systemui/.SystemUIService`, `EdgeBackGestureHandler.mDisplayBackGestureHandlers` lists only `DisplayBackGestureHandler (displayId=0)` |

The bar the owner sees is therefore the connected-display Taskbar in three-button mode, not a
SystemUI NavigationBar: `NavigationBarControllerImpl.createNavigationBar` returns early for a
non-default display while `ENABLE_TASKBAR_CONNECTED_DISPLAYS` is on
(`NavigationBarControllerImpl.java:422-429`; the flag is true in
`DesktopExperienceFlags.java:131` and `device_config list` confirms
`lse_desktop_experience/com.android.window.flags.enable_taskbar_connected_displays=true`).

### Where the mode is lost

| Step | Proof in the synced tree |
| --- | --- |
| Launcher3 forces three-button navigation on every display but the default | `packages/apps/Launcher3/src/com/android/launcher3/util/window/WindowManagerProxy.java:518-523`: `getNavigationMode` returns `NavigationMode.THREE_BUTTONS` when `displayId != DEFAULT_DISPLAY`, although the `config_navBarInteractionMode` resource is device-wide (gestural overlay = 2) |
| The taskbar hardcodes it a second time | `.../taskbar/TaskbarActivityContext.java:537-540`: `isPrimaryDisplay() ? DisplayController.getNavigationMode(this) : THREE_BUTTONS` |
| A runtime switch would not reach the bottom panel | `src/com/android/launcher3/display/DisplayControllerImpl.kt:57-59`: the overlay-change callback refreshes `Display.DEFAULT_DISPLAY` only |
| SystemUI refuses a back gesture handler on a non-desktop display | `frameworks/base/packages/SystemUI/src/com/android/systemui/navigationbar/gestural/EdgeBackGestureHandler.java:724-729`: `onDisplayAddSystemDecorations` returns when `isDesktopModeSupportedOnDisplay` is false, which is the case of an internal display that cannot host desktops |

The touch side is already wired: the quickstep dump shows an `InputMonitorResource` for
`displayId=1` next to `displayId=0`, so the swipe monitor exists; its device state reads the
same per-display `navigationMode=THREE_BUTTONS`, and `TouchInteractionHandler.onInputEvent`
then takes the three-button path.

### The fix, through the existing patch mechanism

- `overlay/branding/launcher/navigation-mode-secondary-display.patch` (applied by
  `patch_launcher`, every patch of the directory in sorted order): the external-display test
  becomes `display.getType() != Display.TYPE_INTERNAL` in `WindowManagerProxy`, the taskbar
  returns `DisplayController.getNavigationMode(this)` on every display, the interface comment
  follows, and the overlay refresh covers every connected display. A built-in panel therefore
  reports the device mode; an external display keeps three buttons, as upstream intends.
- `overlay/branding/framework/edge-back-internal-display.patch` (applied by
  `patch_framework`, every patch of `overlay/branding/framework` in sorted order): a built-in
  display gets a `DisplayBackGestureHandler` even when desktop mode is not supported on it; an
  external display still requires desktop mode. `restore_framework` undoes both framework
  patches before a sync.

### What is proven, what is not

Proven on this host: both patches apply to the HEAD revision of the files they touch
(`git apply --check`, also asserted by `tests/branding/test.sh`); the four patched sources
compile with the tree's own toolchain and Soong classpaths (Launcher3 javac response
classpath and `Launcher3QuickStepLib.jar`, SystemUI `SystemUI-core.jar.classpath` and
`SystemUI-core.jar`, Kotlin 2.2.0 `kotlin-compiler-embeddable`), no error; `bash
tests/branding/test.sh`, `bash tests/test.sh` and `scripts/lint.sh` exit 0.

Merged: commit `10cf995` on `fix/tk-5b08c5-gesture-bottom`, merged into `flow` as PR #49
(`96ac919`); CI on that exact commit: build run 49169090018 success, tk run 49169090104
success (event=push, headBranch=fix/tk-5b08c5-gesture-bottom). Rerun on the merged branch
before the push: `bash tests/test.sh` -> "tests passed", `bash scripts/lint.sh` -> exit 0.

Not proven: the Soong build of the whole ROM (the orchestrator dispatches it) and the
behaviour on the console after a flash. Expected after flashing: display 1
`mNavMode=NO_BUTTON`, no back/home/recents buttons on the bottom panel, a gesture handle, the
`navigationBars` inset at the gesture size instead of 96 px, and a
`DisplayBackGestureHandler (displayId=1)` entry. Check with the same three dumps above.

## No system gesture or bar on the bottom panel (tk-e798bc, 2026-12-14)

Status: **written and checked on the host, not committed (owner order needed to delete the
superseded patches), no ROM built, nothing flashed**.

Owner 2026-12-14: the bottom screen is the one used for touch, gestures there get in the way.

| What is suppressed | How | Proof in the synced tree |
| --- | --- | --- |
| Taskbar (the bar with back, home, recents, or the gesture handle) | `initPerDisplayResource` returns null for a built-in non-primary display, so no window and no inset | `quickstep/src/com/android/launcher3/taskbar/TaskbarManagerImpl.java:433-485` |
| SystemUI navigation bar | nothing to patch: skipped on a non-default display while connected-display taskbars are on | `NavigationBarControllerImpl.java:422-429` |
| Swipe up (home, recents) | no `InputMonitorCompat("swipe-up")` on that display, so the launcher never sees its input stream | `quickstep/src/com/android/quickstep/TouchInteractionHandler.java:314-330`, class `InputResource` |
| Back edge swipe | upstream behaviour restored: no handler unless desktop mode is supported on the display | `EdgeBackGestureHandler.java:724-729` |

Launcher3 again reports three-button mode for that display (`WindowManagerProxy.java:518-523`),
which has no visible effect without a taskbar. The retired framework patch stays under
`overlay/branding/framework/retired/`: `restore_framework` reads it to clean the persistent
build tree, and nothing applies it.

The bottom launcher keeps its apps button (`SecondaryDisplayQuickstepDelegateImpl`:
built-in displays report no connected-display taskbar). Its sources hold no one-finger app
drawer swipe for a built-in display: the only swipe detector needs a two-finger trackpad
swipe on an external display.

Expected after flashing: `dumpsys window displays` shows no `mNavigationBar` and no
`navigationBars` inset on display 1; the TouchInteractionService dump lists one
`InputMonitorResource` (displayId=0). This should also stop the stuck recents of tk-751c8a.

### 2026-12-14 20:07Z, correction of the section above (tk-e798bc)

Where the two differ, this addendum is current.

- State: still not committed. The owner has to accept the full replacement of the tk-5b08c5
  launcher patch. Nothing flashed, no ROM built.
- No patch is retired or deleted: both tk-5b08c5 patch files keep their names.
  `overlay/branding/launcher/navigation-mode-secondary-display.patch` now holds the taskbar and
  swipe-up monitor changes, so there is no `framework/retired/` directory and no change in
  `scripts/lib.sh`.
- Back edge swipe: `edge-back-internal-display.patch` now creates no back handler for a built-in
  non-primary display, whether it is added later or present when the handler is enabled, desktop
  capable or not (`EdgeBackGestureHandler.java`, `onDisplayAddSystemDecorations` and the enable
  loop). External displays keep the upstream behaviour.
- Checked on this host: `bash tests/test.sh` exit 0 (includes `git apply --check` on the synced
  tree), `bash scripts/lint.sh` exit 0, javac of `EdgeBackGestureHandler.java` exit 0.

### 2026-12-14 20:15Z, current state (tk-e798bc)

This entry is current where it differs from anything above on this subject.

- Committed. No ROM built, nothing flashed.
- Both tk-5b08c5 patches stay. The taskbar and swipe-up monitor changes are in a new file,
  `overlay/branding/launcher/no-gesture-secondary-display.patch`, applied after
  `navigation-mode-secondary-display.patch`, which is unchanged: Launcher3 reports the device
  navigation mode for that display (not three-button), with no taskbar to draw it.
- Back edge swipe: `edge-back-internal-display.patch` creates no handler for a built-in non-primary
  display, desktop capable or not. There is no `framework/retired/` directory.
- Host checks: `bash tests/test.sh` and `bash scripts/lint.sh` exit 0; the four launcher patches
  apply in sorted order on the synced HEAD.
- Correction of the "Superseded by tk-e798bc" line under the tk-5b08c5 title: the two patches are
  not removed from the build, both stay.
- Merged into `flow` by PR #67 (merge commit `78b53eb`). The "not committed" states written above
  are past.
- App drawer on the bottom home: the apps button. `SecondaryDragLayer.java` only feeds its swipe
  detector with a two-finger trackpad swipe (`usingTwoFingerSwipeOnConnectedDisplay`), so upstream
  has no one-finger drawer swipe there; the patches do not touch it.

### 2026-12-14 21:00Z, recents on both panels with a move action (tk-07c392)

Branch `feature/tk-07c392-recents-move`, commit `2719fe5`, patch
`overlay/branding/launcher/recents-both-panels.patch` (applied by `patch_launcher` in sorted
order, after `hide-shizuku`). Not merged, no ROM built, nothing flashed.

- Rules in `quickstep/util/PanelRouting.java`: a recents view lists a task when the task is on
  its own display, or when the view is the top panel and the task is on another built-in panel;
  recents asked for on a built-in secondary display open on the top one; the move target of a
  top task is the first built-in secondary display, of a secondary task the top one, of an
  external display none. `BuiltInPanels.java` supplies the displays (`DisplayManager`,
  `Display.TYPE_INTERNAL`).
- `RecentsFilterState.getPanelFilter(context, displayId)` replaces the display-id filter in
  `RecentsView` (`onTaskRemoved`, `reloadIfNeeded`), and `onTaskDisplayChanged` keeps a card
  whose task moved to a listed panel, so a moved app stays in the list.
- `TaskShortcutFactory.MOVE_TO_SCREEN` is registered in `TaskOverlayModule`; its label is
  "Move to top screen" / "Move to bottom screen" (`values`, `values-fr`). It calls
  `RecentsView.moveTaskToPanel`: the recents animation finishes to home, then
  `startActivityFromRecents` with `launchDisplayId` and `WINDOWING_MODE_FULLSCREEN`
  (the call `TaskView.launchAsStaticTile` makes), so the task is moved, not restarted; home is
  shown on top when the task went down.
- `TaskView.launchWithoutAnimation` launches on the display of the task, not on the display of
  the TaskView window: a card of the top list can be a bottom task.
- `OverviewCommandHelper` maps the recents commands to the panel that shows recents, once per
  distinct display, so an AYN hold while the bottom panel is focused opens the top list once.

Proof on this host (all on `2719fe5`): the patch applies to the synced tree HEAD
(`git apply --check`, `packages/apps/Launcher3`); the `PanelRouting` rules run through
`tests/branding/PanelRoutingTest.java`; the patched `PanelRouting`, `BuiltInPanels`,
`RecentsFilterState`, `RecentsView` and `TaskShortcutFactory` compile with the tree JDK 21
javac against the Soong classpath and `Launcher3QuickStep.jar`; `TaskView.kt`,
`OverviewCommandHelper.kt` and `Modules.kt` compile with the tree kotlinc 2.2.0; `bash
tests/test.sh` and `bash scripts/lint.sh` exit 0.

Not proven: the Soong build, the screen, and the move itself on the console. The French labels
use \u00e9 and \u2019 escapes: the repository guard refuses accented characters in tracked files.

### 2026-12-14 21:20Z, merged into flow (tk-07c392)

Supersedes the "Not merged" state of the section above; the rest of it still holds.

- Merged by PR #70, merge commit `01ee355` (tip of `origin/flow`). The branch content is
  unchanged: `git diff 2719fe5 origin/flow -- overlay/branding/launcher tests/branding/recents.sh
  tests/branding/PanelRoutingTest.java tests/test.sh` is empty.
- CI on `2719fe5` (push event): build run 49392204071 success, tk run 49392204009 success.
- Rechecked on this host: `bash tests/branding/recents.sh` -> `recents: ok`, `bash
  tests/test.sh` -> `tests passed`, `bash scripts/lint.sh` exit 0.
- Why the top list can carry bottom tasks: the launcher list comes from
  `RecentTasks.getRecentTasksImpl` (`frameworks/base/services/core/java/com/android/server/wm/RecentTasks.java:1056`),
  which walks the global `mTasks` of every display; the per-display filter the upstream launcher
  applied (`RecentsFilterState.getDisplayIdFilter`) was what hid the other panel.
- Why a moved task is not restarted: `startActivityFromRecents` with a launch display reaches
  `RootWindowContainer.anyTaskForId(..., aOptions, ON_TOP)` (`RootWindowContainer.java:3681-3709`),
  which resolves the target from `ActivityOptions.getLaunchDisplayId()` (`RootWindowContainer.java:3184-3198`)
  and `reparent`s the running task. The launcher holds `INTERNAL_SYSTEM_WINDOW` and
  `START_TASKS_FROM_RECENTS` (`quickstep/AndroidManifest.xml:29-33`), so the launch-on-display
  check allows it (`ActivityTaskSupervisor.java:1316`).
- Still not proven: the Soong build, the screen, and the move on the console.

### 2026-12-14 21:55Z, the French labels were written outside the resource root (tk-07c392)

Correction of the merged patch; the move action itself is unchanged.

- Defect: `recents-both-panels.patch` inserted `move_to_top_screen` and
  `move_to_bottom_screen` into `quickstep/res/values-fr/strings.xml` with a zero-context hunk
  at the end of the file. `git apply` accepts it and appends both lines after
  `</resources>` (applied file: line 190 is `</resources>`, lines 191-192 the two strings), so
  the file is no longer well-formed XML (`junk after document element`) and aapt2 drops both
  entries: a console set to French keeps the English wording of the recents menu. The English
  `values/strings.xml` hunk lands inside the root and was correct.
- Fix: the hunk now carries `</resources>` as trailing context (`@@ -190,1 +190,3 @@`), so the
  two strings are inserted before the closing root.
- Proof: ElementTree parse of the applied files fails before the fix
  (`ParseError: junk after document element: line 191`) and passes after; the same parse is now
  part of `tests/branding/recents.sh` against the synced tree; the test also rejects a label
  whose hunk shows no context line after it, which is what an append past the root looks like.
  Red then green: `recents: move_to_top_screen in values-fr is appended after the closing root`
  (exit 1) before the hunk change, `recents: ok` (exit 0) after; `bash tests/test.sh`,
  `bash scripts/lint.sh`, the tree javac and kotlinc all pass on the fixed patch.
- Still not proven: the Soong build, the screen, and the move on the console.

### 2026-12-14 22:20Z, the French-label fix is in flow (tk-07c392)

Supersedes the "branch content is unchanged" sentence of the 21:20Z entry: `origin/flow` now carries
the French-label fix, merged by PR #72, merge commit `0a4ef81` (tip of `origin/flow`).

- `git merge-base --is-ancestor 2719fe5 0a4ef81` exits 0, and so does the same for `84f3f5e`, the
  tip of the fix branch. `git diff 84f3f5e 0a4ef81 -- overlay/branding/launcher/recents-both-panels.patch
  tests/branding/recents.sh` is empty: flow ships the fixed hunk `@@ -190,1 +190,3 @@` with
  `</resources>` as trailing context, and the test that rejects an append past the root.
- Rechecked on this host at `0a4ef81` (detached worktree): `bash tests/branding/recents.sh` ->
  `recents: ok`; `bash tests/test.sh` -> `tests passed`; `bash scripts/lint.sh` exit 0. The
  test applies the patch to a copy of the synced tree HEAD `packages/apps/Launcher3` `b738420` and
  parses the applied `values` and `values-fr` with ElementTree.
- Still not proven: the Soong build, the screen, and the move on the console.

### 2026-12-14 22:30Z, the move is guarded by the host test (tk-07c392)

- Branch `feature/tk-07c392-recents-move`, commits `371471a` (test) and `c92faa7` (README),
  pushed; both sit on `0a4ef81`, the `flow` tip.
- `tests/branding/recents.sh` now also refuses a move with no launch display
  (`options.setLaunchDisplayId(displayId)`), a plain `startActivity` in place of
  `startActivityFromRecents(`, and a card launch that would use the listing panel instead of the
  task's own display (`launchDisplayId = this@TaskView.displayId`). Those are the two properties
  neither the labels nor the XML checks can see.
- Red then green: a copy of the patch with `getContext().startActivity(` in place of
  `startActivityFromRecents(` prints `recents: the move would restart the app instead of moving
  its task` and exits 1; the committed patch prints `recents: ok` and exits 0.
- Re-run on this host at `c92faa7`: `bash tests/branding/recents.sh` -> `recents: ok`;
  `bash tests/test.sh` -> `tests passed`; `bash scripts/lint.sh` exit 0; the tree javac 21 on the
  five Java files of the patch with the Soong `classpath.rsp` and `Launcher3QuickStep.jar` ->
  exit 0 (the two new `R.string` ids replaced by existing ones, the prebuilt R predates them);
  the tree kotlinc 2.2.0 on `TaskView.kt`, `OverviewCommandHelper.kt` and `Modules.kt` with the
  same classpath -> exit 0.
- The README section "Two screens" no longer says a running task cannot be moved.
- Still not proven: the Soong build, the screen, the move and the French labels on the console.

### 2026-12-14 22:40Z, the guard and the README are in flow (tk-07c392)

- Merged by PR #73, merge commit `6c4ea7b` (tip of `origin/flow`). `git merge-base
  --is-ancestor c92faa7 origin/flow` exits 0, and `git diff c92faa7 origin/flow --
  overlay/branding/launcher tests/branding README.md` is empty: flow ships the two guard
  assertions, the red proof and the corrected "Two screens" section.
- CI on `c92faa7` (push event): build run 49409182025 success, tk run 49409182024 success;
  jobs lint, test and scope success, rom, release and pages skipped on a feature branch.
- Rechecked on this host at `c92faa7`: `bash tests/branding/recents.sh` -> `recents: ok`,
  `bash tests/test.sh` -> `tests passed`, `bash scripts/lint.sh` exit 0, and
  `git -C ~/.cache/astraloid/tree/packages/apps/Launcher3 apply --check` on the patch exits 0.
- Still not proven: the Soong build, the screen, the move and the French labels on the console.

### 2026-12-15, black card of an app open on the other panel (tk-f6a3bf)

Symptom (owner, console 156ea02, ROM 3d022dc): an app open on the bottom panel is a black card in the
top recents list (`recents-both-panels.patch`, tk-07c392).

Reproduced on the console (read-only, one launch): `am start --display 1 -n com.android.settings/.Settings`,
then `input -d 0 keyevent KEYCODE_APP_SWITCH`. `dumpsys activity activities`: display 1 holds
`Task{de9aaf4 #71 type=standard A=1000:com.android.settings.root ... visible=true}`, display 0 only home
(`#58`). `screencap -d 4630946441858561667` (top) shows the recents with the Settings card as an empty dark
rectangle; `screencap -d 4630946482288158084` (bottom) shows Settings running.

Proof of the cause: `logcat` (tag `b/417220811`, `TaskUiStateMapper.kt:92`) on the opening of recents:
`Task id: 71, thumbnailData: ThumbnailData(thumbnail=null, ... snapshotId=0), isLocked: false`, and
`TasksRepository.kt:280`: `Current thumbnail: null, replacing with null`. The card state is then
`BackgroundOnly` (`TaskUiStateMapper.kt:84-92`: `thumbnailData?.thumbnail == null`), a plain background.
Why it is null: `TaskThumbnailCache.getThumbnail` (the two coroutine loaders) only calls
`ActivityManagerWrapper.getTaskThumbnail` = `ActivityTaskManagerService.getTaskSnapshotInner`
(`ActivityTaskManagerService.java:4633-4651`), which reads the snapshot cache or the disk; the system takes
a snapshot when a task stops being visible, and this task is still visible on the other panel. The live tile
(`TaskViewModel.kt:108`, `runningTaskIds`) only covers the running task of the recents animation, on the
default display. The older `getThumbnailInBackground` (`TaskThumbnailCache.kt:273-276`) already falls back
to `takeTaskThumbnail`; the two coroutine loaders do not.

Fix: `overlay/branding/launcher/recents-other-panel-snapshot.patch` (own file, sorted after
`recents-both-panels.patch`, independent of it, `git diff` of the synced tree). `TaskThumbnailCache.loadThumbnail`
asks the stored snapshot first; when there is none and `task.key.displayId != Display.DEFAULT_DISPLAY` it takes
a fresh one (`takeTaskThumbnail` -> `SnapshotController.takeTaskSnapshot`, any visible task, display independent,
`SnapshotController.java:413-440`). Tasks of the default display are untouched.

Proof on this host: `bash tests/branding/recents.sh` red before the patch existed
(`recents: the other panel snapshot patch is missing`, exit 1), green after (`recents: ok`); the patch
applies to the synced Launcher3 HEAD; the patched `TaskThumbnailCache.kt` compiles with the tree kotlinc
2.2.0 against the Soong `classpath.rsp` and `Launcher3QuickStep.jar` (exit 0, no error).

2026-12-18, the fix above was not enough (owner, ROM 495a21e: empty on the first opening, filled after
HOME and reopening): the copy preloaded while the app was starting was held in the task and the cache,
and reused. The patch now reuses no held or cached copy for a task of a non-default display and takes a
fresh snapshot first; the stored one only serves when none can be taken.

Proven on console 156ea02 (ROM 495a21e, 2026-12-18, `app_process` probe calling
`ITaskSnapshotManager`, Settings visible on display 1): `getTaskSnapshot` returns null,
`takeTaskSnapshot(updateCache=true)` returns a 1240x1080 snapshot with `mIsRealSnapshot=true`.
The patched `TaskThumbnailCache.kt` compiles with the tree kotlinc. A `Launcher3QuickStep` module built
from the local tree (older than the ROM) crash-loops: verify this on a ROM build only.

Not proven: the Soong build, and the fix on a flashed ROM (the card showing the app). Not run on the console:
the framework call `takeTaskSnapshot` for a task of display 1 (read from source only).
