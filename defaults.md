# System defaults (L20)

This overlay restores the system defaults that the old Magisk module applied
and that still make sense on a public LineageOS 24 ROM. Every upstream claim
below cites the synced LineageOS source tree; the paths are relative to its
root. Paths inside the old module are relative to that module.

The ROM is public: it must not force a country or a locale. Nothing in this
overlay sets one, and `tests/defaults/test.sh` rejects any attempt to add one.

## Module split (tk-fdb604)

The first-boot settings steps and the swappiness helper are the lineage-linux defaults module now: the ROM
installs it through the shared linux-android action (`.github/workflows/build.yml`, baseline modules), and the
module writes `vendor/extra/defaults/` into the tree with its product fragment
`vendor/extra/defaults/product.mk`, its `defaults-settings` service (the settings steps of
`etc/defaults/options.conf`) and the swappiness it applies at boot (`tests/linux-modules/test.sh`).
`overlay/defaults/` is gone; the swappiness rc and helper described below are historical. What stays in this
overlay is the RRO that seeds the settings database and the first-boot palette, `overlay/defaults-rro/`
(`AstraloidDefaultsOverlay`, `theming_defaults`; the dreams defaults name the Thor dreams service of
`overlay/thor-dream`), inherited from `overlay/product.mk` with:

```make
$(call inherit-product-if-exists, vendor/extra/defaults-rro/product.mk)
Since tk-ef0a60 (module side L29, lineage-linux flow 92892dc) the module's `defaults-swappiness`
service triggers like the vendor, on `sys.boot_completed=1` and in charger mode (the triggers of
`init.qti.kernel.rc`), instead of on the `init.svc.*` property, and the helper waits for the vendor
script itself, bounded at 120 s: an `init.svc.*` property change never dispatches property-trigger
actions on this ROM, so an `init.svc.kernel-post-boot=stopped` trigger is dead code.
```

(`tests/defaults/test.sh`)
## Implemented

### swappiness

| | |
| --- | --- |
| Old module | `service.sh:141-149` wrote 0 to `/proc/sys/vm/swappiness`. |
| Upstream | The vendor post-boot script writes 100 to the same file (`vendor/ayn/qcs8550-common/proprietary/vendor/bin/init.kernel.post_boot.sh:131`). It runs from the `kernel-post-boot` oneshot service, started on `sys.boot_completed=1` (`vendor/ayn/qcs8550-common/proprietary/vendor/etc/init/hw/init.qti.kernel.rc:153-158,160-168`). |
| Mechanism | A vendor init service that runs after the vendor one has stopped: `on property:init.svc.kernel-post-boot=stopped` starts `astraloid-swappiness` (`overlay/defaults/init/astraloid-defaults.rc`). init publishes `init.svc.<name>=stopped` when a oneshot service exits (`system/core/init/service.cpp:337`, documented in `system/core/init/README.md:907`). |
| Trigger, update tk-ef0a60 | Starts on `on property:sys.boot_completed=1` and `on charger`, the triggers the vendor itself uses for `kernel-post-boot` (`init.qti.kernel.rc:153,168`); the helper (`astraloid-defaults.sh`) then waits, bounded to 120 s, for `init.svc.kernel-post-boot` to read `stopped` before writing. A trigger on `init.svc.*` never reaches the actions: a property trigger in a vendor rc must name a property its context may set (`system/core/init/action_parser.cpp:74` refuses an "unexported property trigger"), and the console replay of the kernel-post-boot transition (ROM f834c35, tk-ef0a60) started nothing. |

The trigger is a state transition, not a second `sys.boot_completed` handler:
the ordering between two actions on the same property would depend on rc parse
order, while the `init.svc` property is set after the vendor script has
actually exited.

Update tk-ef0a60: superseding the paragraph above. Two actions on `sys.boot_completed=1` run in rc parse order, but the order between the vendor start and this start no longer matters: the helper reads the `init.svc.kernel-post-boot` value and writes only once it reads `stopped`, so the write follows the vendor script's exit whatever the parse order, and a vendor script that never stops degrades to the vendor value instead of hanging the boot (the wait is bounded).

The write goes through a small script run by `/vendor/bin/sh`
(`overlay/defaults/init/astraloid-defaults.sh`), in the same service form as
the vendor post-boot service itself. An init `write` builtin was rejected:
it would run in the init domain, for which the tree declares no write access
to this file, while the vendor service already proves that the
`/vendor/bin/sh` path can write it.

### Screensaver defaults

| | |
| --- | --- |
| Old module | `customize.sh:154-171` set `screensaver_enabled=1`, `screensaver_activate_on_sleep=1` and `screensaver_components=com.thor.dreams/.ThorDreamService` (secure settings). |
| Upstream | On a fresh database, `SettingsProvider` seeds those three settings from framework resources: `config_dreamsEnabledByDefault`, `config_dreamsActivatedOnSleepByDefault` and `config_dreamsDefaultComponent` (`frameworks/base/packages/SettingsProvider/src/com/android/providers/settings/DatabaseHelper.java:2219-2226`, called from `onCreate` at `:180`). AOSP defaults are true, false and the DeskClock dream (`frameworks/base/core/res/res/values/config.xml:2883,2887,2892`). |
| Mechanism | A static RRO on the `android` package overriding those three resources (`overlay/defaults-rro/res/values/config.xml`). The component is the DreamService installed by the thor-dream fragment (L17), `com.thor.dreams/.ThorDreamService`. |

The RRO is applied before the settings database is created: the system server
starts `OverlayManagerService` at
`frameworks/base/services/java/com/android/server/SystemServer.java:1438-1439`
and installs the system providers later, at `:1664`. Preinstalled vendor
overlays are trusted to override resources that carry no `overlayable`
declaration (`frameworks/base/services/core/java/com/android/server/om/IdmapManager.java:265-273`;
the framework resources declare none). The device tree already ships a static
vendor overlay on `android` with priority 275
(`device/ayn/odin2thor/overlay/Frameworks-Thor-Overlay/AndroidManifest.xml:8-10`),
so this overlay uses the same partition and a higher priority (300).

A default only applies while the setting has no value: a user who changes the
screensaver keeps that choice across updates. The old module re-applied the
values on every boot (`service.sh:376-392`); that behaviour is deliberately
not reproduced, because a ROM default must not override a user setting.

## Dropped

Each item below is either already done by upstream, is a user preference, or
would require an upstream patch or a bootloader change.

| Old default | Reason |
| --- | --- |
| `ro.boot.wificountrycode=FR` (`system.prop`) | A public ROM must not force a country. `ro.boot.*` properties are imported from the bootloader or bootconfig by first-stage init (`system/core/init/property_service.cpp:1386,1395,1404`); a product property cannot set them. Upstream already derives the country from telephony and the locale (`packages/modules/Wifi/service/java/com/android/server/wifi/WifiCountryCode.java:60` and its fallback chain). Fixing it would need a bootloader change or an upstream patch. |
| `ime_fixed=1`, `ime_show_on_second=1`, `screen_focus_lock=1` | Not read anywhere in the synced sources (tree-wide search: no match); they are stock-ROM framework keys and would need a framework patch. Upstream already allows the IME on the bottom screen: the device display settings mark it `shouldShowIme="true"` (`device/ayn/odin2thor/configs/display/display_settings.xml:8-12`), read as the base settings before the data overlay (`frameworks/base/services/core/java/com/android/server/wm/DisplayWindowSettingsProvider.java:54-67`), and per-display focus is enabled (`hardware/ayn/overlay/dualscreen/DualScreenFrameworksResCommon/res/values/config.xml:14`). |
| `show_ime_with_hard_keyboard=1` | The only default for this key is applied by the 124 to 125 settings upgrade (`frameworks/base/packages/SettingsProvider/src/com/android/providers/settings/SettingsProvider.java:4664`), not by fresh database creation (`DatabaseHelper.java:180` loads `loadSettings`, which has no such key). Making it a fresh default needs an upstream patch. |
| `wifi_sleep_policy=2` | Already the AOSP default (`frameworks/base/packages/SettingsProvider/res/values/defaults.xml:53`, loaded at `DatabaseHelper.java:2325`). |
| `wifi_scan_throttle_enabled=0` | The default is hardcoded to true and has no resource (`packages/modules/Wifi/service/java/com/android/server/wifi/WifiSettingsConfigStore.java:83`). Changing it needs a runtime `settings put`, which is not a ROM default. |
| `screen_off_timeout=300000`, `ui_night_mode=2` | User preferences. Upstream defaults are 60 s (`defaults.xml:21`) and unset; a ROM must not choose them for the user. |
| `lockscreen.disabled=1` | A user preference, and it weakens the lock screen. Upstream default is false (`defaults.xml:89`). |
| `burn_in_protection=1` (secure) | AOSP defines `burn_in_protection` only for Wear OS (`Settings.Global.Wearable`, `frameworks/base/core/java/android/provider/Settings.java:21438`); there is no `Settings.Secure` key and no phone framework consumer. Pixel shift for this device is owned by L16 (`docs/pixel-shift.md`). |
| `alert_window_notification_state_com.thor.assistant=0` | Per-app assistant suppression, owned by the assistant app (L11), not a system default. |
| `system/usr/keylayout/gpio-keys.kl` | A gamepad key map, not a system default; input is owned by L8 to L13. |
| Periodic re-application of screen timeout and screensaver | Replaced by real defaults, which are applied once when the setting is absent and then leave the user in control. |

### First-boot Material You palette

| | |
| --- | --- |
| Symptom | On the first boot of a new user the setup wizard and the system UI were teal, not the palette of the Astraloid wallpaper; after setup they took the wallpaper palette. |
| Upstream | While the current user is not set up, `ThemeOverlayController` seeds the Material You palette from the hardware default and stores it in `THEME_CUSTOMIZATION_OVERLAY_PACKAGES` (`frameworks/base/packages/SystemUI/src/com/android/systemui/theme/ThemeOverlayController.java:563-614`); the seed is read from the `theming_defaults` array (`:960-991`). The AOSP array follows the home wallpaper (`frameworks/base/core/res/res/values/config.xml:2738-2740`), `vendor/lineage` replaces it with a fixed teal seed (`vendor/lineage/overlay/common/frameworks/base/core/res/res/values/config.xml:188-190`). |
| Mechanism | The same static RRO overrides `theming_defaults` with the framework value `*|TONAL_SPOT|home_wallpaper`, at priority 400: above the LineageOS framework overlay (300) and the device overlay (275). The wizard and the system UI then open on the palette the Astraloid wallpaper produces, and keep following it like any wallpaper-derived palette. |

## Build integration

> Superseded by the module split at the top (tk-fdb604): the fragment below is
> historical; the module's parts ride the lineage-linux integration and the RRO
> fragment is `overlay/defaults-rro/product.mk`.

`overlay/defaults/product.mk` is the product fragment. `overlay/product.mk`
must inherit it with exactly:

```make
$(call inherit-product-if-exists, vendor/extra/defaults/product.mk)
```

The fragment installs the RRO, the init rc file and the swappiness helper.
It must not edit `overlay/product.mk` itself: each overlay owns its fragment
so independent changes do not conflict.

## Tests

`tests/defaults/test.sh` checks the fragment wiring, the Soong module, the
manifest, the exact set of overridden resources, the component against the
thor-dream manifest, the init service and trigger, the written value, the
absence of any forced country or locale, and the absence of host paths. It
runs from `tests/test.sh`.

## Unverified

- No build was run (a ROM build was already running) and nothing was synced.
  The Soong module was not compiled.
- The RRO defaults and the init trigger were proven against the sources, not
  observed on a device. In particular, the first boot that creates the
  settings database is the only boot where the RRO defaults are copied.
- SELinux policy for the vendor partition is proprietary and not in the
  synced trees. The service deliberately reuses the vendor post-boot service
  form (`/vendor/bin/sh` plus a script) so it runs with the same domain and
  permissions as the service that already writes this file.
- The post-boot gate of the two services (the value wait in
  `astraloid-defaults.sh` and in `overlay/performance/main.c`) is checked on
  the host (compile, contract tests) and, for the trigger mechanism, on the
  console of ROM f834c35 (tk-ef0a60); the behaviour at boot needs a new ROM.

## Module parity (tk-bec8e5)

This section supersedes the rows of "Dropped" it names. Owner order: align with
the old module; a user preference is a first-boot default, never re-forced.

`overlay/module-parity` runs `astraloid-parity` after boot and unlock. Each step
is recorded in a global setting `astraloid_default_<step>` once it succeeded and
never runs again.

| Module | Applied as |
| --- | --- |
| `screen_off_timeout=300000` | `settings put system` |
| `ui_night_mode=2` | `cmd uimode night yes` |
| `lockscreen.disabled=1` | `locksettings set-disabled true` |
| `wifi_scan_throttle_enabled=0` | `cmd wifi set-scan-throttling-enabled disabled` (root only: `WifiShellCommand.java:611-613`) |
| ACC capacity 70-75 | LineageOS charging control: mode limit, 75, recharge margin 5 (overlay on `lineageos.platform`). ACC temperature limits have no LineageOS setting and are not applied |
| debloat (`customize.sh`) | `pm disable-user` of the module's list without `com.odin.*`. The module's Wi-Fi configuration backup is not ported |

Security compromises: the lock screen is off by default, as in the module; the
services run in the platform `shell` domain, one of them with UID root and no
capability. Re-enable a package with `pm enable <package>`.

Correction (tk-45ac63, 2026-12-20): the `wifi_scan_throttle_enabled=0` row
above is applied no longer by a root parity service but by ThorAssistant
itself: the platform-signed app holds `NETWORK_SETTINGS` and calls
`WifiManager.setScanThrottleEnabled(false)` at its first start with unlocked
storage, still recorded under `astraloid_default_wifi_scan_throttle`. No
parity service runs as root any more; the root+shell service existed only for
that one command. The lock-screen compromise and the `shell`-UID parity
service are unchanged.

Also ported: the 8 px panel refresh every four hours (`PixelShiftSchedule`), and
the AYN button waking the device out of the screensaver (`DEVICE_POWER`).
`alert_window_notification_state_com.thor.assistant` needs nothing: the
assistant holds `INTERNAL_SYSTEM_WINDOW`, so no notification is created
(`wm/Session.java:818,839`).

Not ported:

| Module | Why |
| --- | --- |
| OOM `-1000` loop | `android:persistent` is refused by `tests/assistant/test.sh:70`; a root writer needs `dac_override` (`system/sepolicy/private/domain.te:2082`) |
| IME watchdog | its guard reads `mInputMethodTarget` in `dumpsys window`, which this platform does not print (`DisplayContent.java:4152` prints `mImeInputTarget`): a verbatim copy never fires |
| SurfaceFlinger call 1000 | unused code (`SurfaceFlinger.cpp:7515`), no effect |
| `gpio-keys.kl` (194 to HOME) | 194 is the AYN button; the assistant filters `KEYCODE_F24` (`ThorKeyService.java`, `tests/assistant/test.sh:133`) |
| Wi-Fi forensic logger | reads the supplicant socket in `/data/vendor`, closed to system domains (`domain.te:1194-1217`) |
| `ime_fixed`, `ime_show_on_second` | read nowhere in `frameworks/base` |
| Obtainium preferences | app private data (`domain.te:1868-1884`, neverallow) |
| daily pack download | the module deleted the file a minute after writing it; nothing read it |

Unverified: no ROM build, nothing run on a console.

Update (tk-bec8e5): the ACC row above also needs
`lineage_health.charging_control_supports_bypass=false` in the product fragment.
Without it the health HAL advertises bypass, lineage-sdk forces a 1 % recharge
margin, and charging resumes below 74 instead of below 70 (`docs/charging.md`,
"Recharge margin").

## 2026-12-13 - debloat list corrected to LineageOS

The table above names the module's list. The owner checked it on the console
(156ea02, ROM 07dc58a, `pm list packages`): seven of its packages do not exist
on LineageOS, and the list is now the LineageOS ones, disabled once at first
boot (global setting `astraloid_default_debloat`): com.android.bips,
bookmarkprovider, deskclock, dreams.basic, dreams.phototable,
printservice.recommendation, printspooler, providers.calendar, smspush,
wallpaper.livepicker, org.lineageos.audiofx, etar, recorder, twelve. Removed
from the list because LineageOS does not ship them: com.android.calendar,
music, musicfx, soundrecorder, providers.partnerbookmarks,
com.google.android.apps.wellbeing, com.google.android.feedback. Kept installed on
the owner's order: Glimpse, Jelly, Camelot, Calculator, and aptX must never be
touched. Proof: `overlay/module-parity/astraloid-parity.sh`, `tests/module-parity/test.sh`,
merged in `flow` (`883c163`).

## 2026-12-14 - calculator and browser disabled (owner order, tk-8c5560)

Supersedes, for these two only, "Kept installed on the owner's order" above:
Calculator (`com.android.calculator2`) and Jelly (`org.lineageos.jelly`) are now
in the debloat list, disabled at first boot like the other entries. Glimpse,
Camelot and aptX stay untouched. A console whose global setting
`astraloid_default_debloat` is already 1 does not get them: the step never runs
again (console 156ea02: the setting is 1, both packages enabled).


