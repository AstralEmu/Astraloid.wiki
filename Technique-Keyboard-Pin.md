# Keyboard pinned to the bottom panel (tk-ba0999)

Status: **built, flashed to a Thor console (adb 156ea02) and observed live; two behaviours stay incomplete or unproven, see "Limits and unproven".**

## What the user gets

A pin button in the keyboard's strip (next to the float key). Pinned, the keyboard
shows on the bottom built-in panel even when the focused text field is on the top panel. Unpinned,
the stock behaviour applies: the keyboard follows the field's panel. The choice is kept in a system
setting, so it survives a reboot. **Default: pinned** (owner decision of 2026-12-13: "clavier bottom
par defaut", taken as the ROM default). On a single-panel device the button is absent and nothing
changes.

## How it works

| Part | Where | Role |
| --- | --- | --- |
| Setting | `Settings.System` `astraloid_ime_pinned_to_secondary_display` | 0 = unpinned, anything else or unset = pinned |
| Input method service | `overlay/branding/framework/ime-pinned-secondary-display.patch`: `ImeVisibilityStateComputer.computeImeDisplayId`, `InputMethodManagerService` | Asks the window manager for the pinned display; observes the setting and restarts the current client's input so the IME re-binds on the chosen display |
| Window manager | same patch: `WindowManagerService`, `RootWindowContainer`, `DisplayContent`, `ImeInsetsSourceProvider` | Caches the setting and the pinned display (the first built-in display that is not the default one and whose own IME policy is `LOCAL`: detected, no id written). When pinned, the default display reports the FALLBACK IME policy, so the stock "display that cannot host an IME uses a host display" path puts the keyboard on the pinned display, whose remote insets control target (SystemUI) shows it |
| Keyboard | `overlay/branding/latinime/pin-keyboard-secondary-display.patch` (`SuggestionStripView`, `PinnedDisplayUtils`) | The button, the setting write, `WRITE_SETTINGS` in the manifest, `privileged: true` in `Android.bp` |

Why LatinIME is now privileged: the first try was a plain preinstalled app with `WRITE_SETTINGS`
(protection level `preinstalled`, granted). Observed on the console: the tap crashed LatinIME with
`IllegalArgumentException: You cannot keep your settings in the secure settings`
(`SettingsProvider.warnOrThrowForUndesiredSecureSettingsMutationForTargetSdk`): a non-privileged app
targeting a recent SDK cannot write a `Settings.System` key that is not a public platform setting.
Privileged apps are exempt, so the app moves from `/product/app` to `/product/priv-app`. This is a
privilege increase of the keyboard (no new permission, but it can write any system setting). Flagged
as a compromise; the alternative is registering the key as a public platform setting. The button is
hidden when the app cannot write.

The keyboard writes the setting; the framework observes it (window manager and input method service)
and applies it live, without reboot. The display of the keyboard window is chosen in
`computeImeDisplayId`, at each input start.

## Copy of the field above the keys (tk-06cd10)

The field being typed in may be on the top panel, or under the keyboard, so the keyboard shows a
copy of it above its keys, as the stock firmware does.
`overlay/branding/latinime/mirror-field-secondary-display.patch` turns on the platform's extract
view (`onEvaluateFullscreenMode`, `setExtractViewShown`) when the keyboard is on a built-in display
that is not the default one, the field takes text and the keyboard is not floating. The extract
layout is inflated in a `Theme.DeviceDefault.DayNight` context, so it follows the light and dark
theme without any hard-coded colour.

## Re-pin while a top-panel field is focused (tk-4be23e)

The keyboard moves to the bottom panel at once. Two hides used to reach that panel right after the
show, both found with a temporary trace in `system_server`:

1. The panel has no IME window yet, so its empty control target reported "IME not requested".
2. `updateImeTargetWindow` clears the input target of every other display
   (`DisplayContent.setImeInputTarget(null)`), which told the panel's remote insets controller
   "hidden".

The framework patch ignores both on the pinned display while the default display has an input target.

## Observed on the console (userdebug, adb 156ea02)

- With rebuilt `services.jar` and LatinIME pushed over the ROM (2026-12-14, not a flashed ROM): the
  copy of the top field shows above the keys, in dark and in light; five scripted re-pins and three
  pin-button cycles end with the keyboard drawn on the expected panel; typing reaches the top field;
  the hide key and HOME still close it.

- Pinned, field on the top panel: the keyboard shows on the bottom panel with the pin button; typing
  from the bottom panel writes into the top field.
- Tap on the pin (setting 1 to 0): the keyboard moves to the top panel at once, setting reads 0.
- The setting survives a reboot (read back as 1).
- With LatinIME privileged the tap on the pin no longer crashes the keyboard.

## Limits and unproven

- Fixed by tk-f45b66: the strip text (important notice, suggestions) was drawn under the pin
  button, because the side margin was sized for the float key alone. The start margin now counts
  every start-side key that is not gone. Seen on console 156ea02 (2026-12-14, LatinIME pushed over
  the ROM): floating pinned and unpinned, dark and light, display density 420 and 320, docked.
  Actual words in the suggestion slots, the inline and clipboard strips, and a strip without the
  pin button were not observed.
- Voice dictation with the floating keyboard (tk-f45b66): not reproduced. The console has no speech
  recogniser and no voice input method, so the mic key does nothing there.
- The first field focus after a boot sometimes shows nothing on the bottom panel (same remote target
  state); a later focus shows it. Not compared with the stock ROM, so unknown if it already happens
  without this change.
- Not tested: a single-panel device, a field on the bottom panel while pinned.
- The top app is not resized for a keyboard that is on the other panel.

- "Bottom panel" is the built-in display that is not the default display. On the Thor the default
  display is the top panel (`dumpsys display`: display 0 1920 x 1080, display 1 1240 x 1080), see
  [[Technique-Displays]]. A device whose default display is the bottom one would pin to the top.
- The framework detects the panel with the display type (internal); LatinIME cannot (hidden API)
  and uses the display's product info (built-in connection) instead. A built-in panel without
  product info gets no button although the framework would honour the setting.
- The old module's `ime_fixed` and `ime_show_on_second` keys stay unused ([[defaults]]).
- Patches are applied by `patch_framework` and `patch_latinime` (`scripts/lib.sh`) and undone before
  a sync; a patch that no longer applies stops the build.

## Tests

`tests/ime-pin/test.sh` (wired in `tests/test.sh`): the patches carry no display id, the setting
name is the same on both sides, the default is pinned, the keyboard is privileged, `patch_latinime` /
`restore_latinime` behave like the framework ones, and both patches apply to the HEAD of the synced
tree. The live behaviour above is not covered by a host test.
