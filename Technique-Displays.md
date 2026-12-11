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
