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
