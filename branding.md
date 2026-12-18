# Branding (L28)

## Boot animation

`overlay/branding/bootanimation.zip` is the owner's animation, shipped as is: 1080 x 1080,
30 fps, one looping part of 330 frames, stored (not compressed) as Android expects.

LineageOS builds `bootanimation.zip` with the `gen-bootanimation.zip` generator and installs it
with `prebuilt_media` in `vendor/lineage/bootanimation/Android.bp` (`vendor/lineage/config/common.mk:134`
adds it to the product). The same file reads the `TARGET_BOOTANIMATION` variable
(`vendor/lineage/config/BoardConfigSoong.mk`) and, when it is set, copies that tree-relative file instead of
generating one. `overlay/BoardConfigExtra.mk` sets it to `vendor/extra/branding/bootanimation.zip`
(`build/make/core/board_config.mk:255` reads that file before `config.mk:502` includes `BoardConfigSoong.mk`).
The product keeps one module and one install rule for `/product/media/bootanimation.zip`; the dark-theme
symlink of upstream points to that name.

A first design declared a second `prebuilt_media` module with `overrides: ["bootanimation.zip"]`. CI run
48552237238 refused it: kati stopped with "overriding commands for target
`out/target/product/odin2thor/product/media/bootanimation.zip`", because both modules were installed.
`tests/branding/test.sh` now rejects any overlay module that mentions the animation.

Not verified yet: that the animation shows on the console (needs a device), and that the built file is the
artwork (the image check `scripts/check-product.sh` compares its SHA-256 after the next build). The generator
copies the file without declaring it as an input, so Ninja does not rebuild the animation when only the zip changes.

The zip weighs about 33 MiB and is committed to the repository: each replacement adds that weight
to the history.

## Logos

`overlay/branding/logo_couleur.svg` and `logo_gris.svg` are the sources (four flat paths each).
`scripts/svg-to-vector.py` converts them to Android VectorDrawables: it scales the artwork into
the safe zone of a 108 dp adaptive icon layer and drops the SVG metadata. The results are
committed under `overlay/thor-assistant/res/drawable/` and checked against the converter by
`tests/branding/test.sh` (a stale file fails the test).

| Layer | File |
| --- | --- |
| foreground | `ic_launcher_foreground.xml` (colour logo) |
| monochrome (themed icons, Android 13+) | `ic_launcher_monochrome.xml` (grey logo) |
| background | `ic_launcher_background.xml` (flat dark) |

The adaptive icon is `res/mipmap-anydpi-v26/ic_launcher.xml`; `ThorAssistant` references it with
`android:icon` and `android:roundIcon`. Thor Assistant is the only overlay app with a launcher
entry: `ThorDream` and `ThorEq` have no activity, so they show no icon.

## ROM names (L29)

Two static resource overlays replace the LineageOS names. All proofs are paths of the synced
`lineage-24.0` tree (`$HOME/.cache/astraloid/tree`); no ROM build was run.

| What the user sees | Where it comes from | Overlay |
| --- | --- | --- |
| About phone, row "LineageOS version" | `packages/apps/Settings/res/xml/my_device_info.xml:150-152` (`@*lineageos.platform:string/lineage_version`); the Kotlin preference reads `org.lineageos.platform.internal.R.string.lineage_version` (`packages/apps/Settings/src/com/android/settings/deviceinfo/firmwareversion/LineageVersionDetailPreference.kt:50`) | `AstraloidSdkOverlay` |
| `lineage_api_level`, `lineage_updates`, `lineageos_system_label` | `lineage-sdk/lineage/res/res/values/strings.xml:9,88,90,92` | `AstraloidSdkOverlay` |
| Settings entry "LineageOS Settings", easter egg title, category | `packages/apps/LineageParts/res/values/strings.xml:9,37,654`; label at `packages/apps/LineageParts/AndroidManifest.xml:38` | `AstraloidPartsOverlay` |
| Logo of the version easter egg (tap the version row) | `R.drawable.logo_lineage` read by `PlatLogoActivity.java:60` and `OctopusDrawable.java:76` in `packages/apps/LineageParts/src/org/lineageos/lineageparts/` | `AstraloidPartsOverlay` (`res/drawable/logo_lineage.xml`) |

`lineageos.platform` is the package of `org.lineageos.platform-res` (`lineage-sdk/lineage/res/AndroidManifest.xml:10`,
`lineage-sdk/Android.bp:7`). The AYN device tree already targets it with a static overlay
(`hardware/ayn/overlay/lineage/LineageSDKOverlayCommon/AndroidManifest.xml:8`, priority 100, `vendor: true`), so the
mechanism and the package name are known to be accepted by the platform; Astraloid uses priority 300.
`org.lineageos.lineageparts` is the package of `packages/apps/LineageParts/AndroidManifest.xml:8`, a
`system_ext` app (`packages/apps/LineageParts/Android.bp:19`), hence `system_ext_specific` for its overlay. Neither target
declares `<overlayable>` (no match in `lineage-sdk/lineage/res/res/values`); the overlay is static and preinstalled, and
`IdmapManager.enforceOverlayable` (`frameworks/base/services/core/java/com/android/server/om/IdmapManager.java:256-274`)
enforces policies for overlays that target Q or later, which is the open point below.

The logo drawable is generated by `scripts/svg-to-vector.py --plain` from `logo_couleur.svg` (256 dp on the
longest side, no adaptive safe zone) and checked by `tests/branding/test.sh`.

Strings are overridden in the default locale only. LineageOS ships these strings in 61 locales (`values-*`);
an overlay value in `values/` does not replace a translated `values-xx` entry of the target, so a device set to
French (or any other translated locale) still shows the upstream wording. A French overlay was written and removed:
the repository guard refuses French text in tracked files. Per-locale overlays need an owner decision on that rule.

Superseded on 2026-12-18 (tk-fe6926): the owner ordered every Android locale, and per-locale overlays are
generated. An overlay value in `values/` still does not replace a translated `values-xx` entry of the target,
so every overridden string now ships in every locale of the target; see "Translations: every Android locale"
at the end of this page.

Left unchanged on purpose: the "LineageOS statistics" screen (`anonymous_statistics_*`). It names the LineageOS
statistics service that receives the data, so renaming it would misdescribe where the data goes.

### First-boot setup wizard

`AstraloidSetupWizardOverlay` (`overlay/branding/setupwizard/`) targets `org.lineageos.setupwizard`, a
`system_ext` app (`packages/apps/SetupWizard/app/src/main/AndroidManifest.xml:8`). It replaces `os_name`
(not translated upstream, so "Welcome to ..." says Astraloid in every locale), `drawable/logo`,
`raw/lottie_welcome` (generated by `scripts/lottie-logo.py`) and the button colors.

The other strings are overridden in the default locale only. On the diagnostic data page, a translated
locale builds "send data to %s" from `os_name` and therefore names Astraloid, while the data goes to
LineageOS: open point, it needs per-locale overlays.

Superseded on 2026-12-18 (tk-fe6926): the wizard strings now ship in every locale too, see
"Translations: every Android locale". The diagnostic page still names LineageOS, as the target of the data.

Not verified: Soong build and rendering on a console.

### Default wallpaper

`AstraloidWallpaperOverlay` (`overlay/branding/wallpaper/`) replaces `drawable/default_wallpaper` of the
framework with the owner's picture (2560x1440, stored as a quality 95 JPEG). LineageOS ships its own under
`vendor/lineage/overlay/common/frameworks/base/core/res/res/` in several qualifiers, so the same file is
given for each of them. It applies while the user has not chosen a wallpaper.

Not verified: Soong build, which panels show it, and the crop on each.


### Setup wizard preview picture (tk-2fa174)

The Theme step of the first-boot wizard shows a picture behind the notification demo:
`packages/apps/SetupWizard/app/src/main/res/layout/setup_theme.xml:29-36` references
`@drawable/theme_preview_wallpaper` (`drawable-nodpi/theme_preview_wallpaper.jpg`, 412x412, teal gradient upstream).
`AstraloidSetupWizardOverlay` now replaces it with `overlay/branding/setupwizard/res/drawable-nodpi/theme_preview_wallpaper.jpg`:
the centred square (box 560,0,2000,1440) of the default wallpaper, resized to 412x412 (LANCZOS, JPEG quality 95).
`tests/python/test_wizard_preview.py` checks the size without a codec and recomputes the crop with Pillow (skipped,
with a visible reason, where Pillow is missing: the gate venv has none). Not verified: Soong build, rendering on a console.

### Recovery

Black background, midnight blue as primary color (frame, menu selection), the yellow of the logo as
secondary color (titles, texts), and the Astraloid logo in place of the LineageOS mark, on the
recovery and fastbootd screens and in the install animation. fastbootd keeps its orange. The colors are constants of the recovery C++ code
(`bootable/recovery/recovery_ui/screen_ui.cpp`, `SetColor`) and the pictures belong to one
`prebuilt_res` module per density, so no overlay can change them. The owner chose to patch upstream
here: `brand_recovery` (`scripts/lib.sh`), run before the build, applies
`overlay/branding/recovery/colors.patch`, copies the pictures of that directory and turns the purple
of the other palette pictures midnight blue (`scripts/recovery-images.py`). The sync restores the upstream files first.
The build stops when the patch no longer applies.

The console LEDs light blue in the recovery instead of purple: `overlay/branding/recovery/led.patch`
changes the color of `hardware/ayn/services/recovery_rgb/main.cpp`. fastboot keeps its orange.

The committed pictures derive from the LineageOS ones (Apache-2.0); regenerate them with
`scripts/recovery-art.py <tree>/bootable/recovery overlay/branding/logo_couleur.svg overlay/branding/recovery`.

Not verified: the look on a console.

### Not verified

- Rendering on a device, and that the Settings row, the Settings entry and the easter egg show the new text and logo.
- Soong acceptance of the two modules and their install paths (needs the ROM build of L26).
- That the platform accepts both static overlays: `enforceOverlayable` returns true for an overlay targeting Q or later,
  so a target without `<overlayable>` needs the overlay to be preinstalled and static; this is the same assumption as
  `AstraloidDefaultsOverlay`. Check `cmd overlay list` on the first build.
- Wording in locales other than the default (see above).


## Setup wizard: colors and diagnostics (2026-12-11, tk-2fa174, tk-75b71c)

This section supersedes "the button colors" and the diagnostic data page open point of
"First-boot setup wizard" above.

### Why the wizard kept the stock colors (build cf640f2)

The overlay was built and carried its five colors, but the wizard does not draw with them. Its theme is
`SudThemeGlifExpressive.DayNight`, whose parent is `Theme.Material3.DynamicColors`: `colorPrimary` is
`@color/m3_sys_color_dynamic_light_primary`, which points at `@android:color/system_primary_light`.
In the built `LineageSetupWizard.apk` no style and no XML file references `materialColorPrimary`,
`materialColorOnPrimary` or `setup_compat_footer_primary_button_*`; only `finish_swipe_arrow` was used.

`scripts/wizard-colors.py generate overlay/branding/setupwizard/res` now writes a replacement for every
accent color of the app that follows the system palette (midnight blue primary, logo yellow secondary and
tertiary). `scripts/check-product.sh` runs `wizard-colors.py check` on the built APKs and fails when one
is left, so an upstream change cannot silently bring the stock colors back. Surfaces and neutral colors
still follow the system palette.

### Diagnostics step

`remove_diagnostics` (`scripts/lib.sh`) applies `overlay/branding/diagnostics/*.patch` before the build;
the sync restores the upstream files first, and a patch that no longer applies stops the build.

- `lineage_settings` leaves both wizard scripts: the page is never shown. It also carried the
  navigation keys switch, which only appears on hardware that can disable physical keys.
- The wizard writes `STATS_COLLECTION=0`.
- `vendor/lineage` set `def_stats_collection` to true; it is false now.

Not verified: Soong build (including the patched Kotlin) and rendering on a console.

### Wallpaper offset on the bottom screen

`patch_wallpaper_offset` (`scripts/lib.sh`) applies `overlay/branding/framework/wallpaper-offset.patch` before the build; the sync restores the upstream file first, and a patch that no longer applies stops the build. `WallpaperController.updateWallpaperOffset` (`frameworks/base/services/core/java/com/android/server/wm/WallpaperController.java:340-345`) defaulted the horizontal offset to the left edge (`mWallpaperX=0.0` on display 1); the default is now 0.5 on every display that is not the default one.

Verified: `git apply --check` on the synced tree, `tests/branding/test.sh`. Not verified: Soong build and the centring on a console.

Superseded on 2026-12-12: the Soong build and the centring were verified on the console, see below.

Verified on the console in ROM `c02e22c` (contains `0434fbe`: `git merge-base --is-ancestor 0434fbe c02e22c` exits 0), 2026-12-12:

    adb shell dumpsys window wallpaper
      Window #0 mDisplayId=0 (1920x1080) mWallpaperX=0.0
      Window #1 mDisplayId=1 (1240x1080) mWallpaperX=0.5

Before the patch display 1 was 0.0 (2026-12-11). Both panels captured with `adb exec-out screencap -d <SurfaceFlinger display id> -p` (the numeric ids `-d 0`/`-d 1` are rejected as invalid; `4630946441858561667` is the top panel, `4630946482288158084` the bottom one). Star-logo fill `(67,65,124)` bounding box:

| Panel | Star bbox x | Centre | Panel centre |
| --- | --- | --- | --- |
| top, 1920x1080 | 531-1388 | 959.5 | 960 |
| bottom, 1240x1080 | 235-1003 | 619 | 620 |

With `mWallpaperX=0.5` the 1920-wide frame is cropped to x 340-1580 on the 1240 panel, which puts the star centre at 620: the observed 619. The `git apply --check` on the synced tree and `tests/branding/test.sh` remain as build-time checks.

## Setup wizard: full colour inventory (2026-12-11, tk-79df4f)

This section supersedes "Why the wizard kept the stock colors" and the generated replacement of every accent color above. Freezing the Material You colors of the wizard with a literal midnight blue defeated the automatic adaptation to the wallpaper, and the owner asked for both: the fixed colors of LineageOS become Astraloid colors, the colors Android derives from the wallpaper stay dynamic in light and dark.

### Rule

- Classes: lineage fixed brand (literal, owned by the app, not a library palette), system dynamic (a reference to `system_*` / `accent_*` of the framework, or the dynamic palette files), neutral (grey, transparent), semantic (red error), library (Material, Setup Design, SettingsLib, AppCompat, Leanback palettes and semantic colors, only used when the theme does not take the wallpaper colors).
- Fixed brand colors are replaced by the static RRO `AstraloidSetupWizardOverlay` with the midnight blue `#3D56C4` or the yellow of the logo `#F2D974` (same lightness for the recolored lessons). Dynamic colors are never overridden with a literal.
- `scripts/wizard-colors.py audit <SetupWizard> <overlay res>` reads every colour of the app sources (non-translated resources: values, values-night, drawables, layouts, animations, raw Lottie, and Java/Kotlin) and fails on a fixed upstream colour the overlay leaves, on a replacement that still has one, on a stale recoloured lesson, and on a fixed colour in code. `wizard-colors.py check` reads the built APKs and fails on a fixed app colour left, and on an overlay value that freezes a wallpaper colour. Both run in `scripts/check-product.sh`.

### Inventory of packages/apps/SetupWizard (app/src/main/res and java)

| Where | Colours | Class | Treatment |
| --- | --- | --- | --- |
| values/colors.xml `lineage_accent` | #167C80 (teal) | lineage fixed | #3D56C4 (the logo drawable itself is already replaced) |
| values/colors.xml `finish_swipe_arrow` (ic_nav_home, ic_swipe_up, finish page over the wallpaper) | #82D5C7 (teal) | lineage fixed | #F2D974 |
| values/colors.xml `materialColorPrimary`, `materialColorOnPrimary`, `setup_compat_footer_primary_button_bg_color`, `..._text_color` | `system_primary_light`, `system_on_primary_light` in every theme | system dynamic, light only upstream | values: same references; values-night: `system_primary_dark`, `system_on_primary_dark` (the footer buttons are read by name by Setup Compat) |
| values/colors.xml `button_bar_text_*`, `tv_*` | greys | neutral | unchanged |
| values/config_partner.xml | `dynamic_color_enabled`, `full_dynamic_color_enabled` = true | dynamic colour switch | unchanged |
| drawable/ic_launcher_foreground.xml | #167C80, white alpha gradients | lineage fixed (teal) + neutral | replaced by the vector generated from `logo_couleur.svg` (`svg-to-vector.py`, checked by tests/branding) |
| drawable/ic_launcher_background.xml | #ffffff | neutral | unchanged |
| drawable/ic_*.xml (`?android:colorControlNormal`), setup_item_card_background (`?attr/colorSurfaceBright`), theme_preview_qs (21 fills, all `?attr/color*`) | theme attributes | system dynamic | unchanged |
| raw/lottie_welcome.json | logo picture | replaced earlier (lottie-logo.py) | unchanged |
| raw/lottie_system_nav_3_button.json, lottie_system_nav_fully_gestural.json | fills and strokes: Google blue #1A73E8, #669DF6, #D2E3FC, #E8F0FE tints; greys; red [1,0.316,0.316] | Google fixed blue (foreign), neutral, semantic | blues recoloured to the midnight blue at the same lightness (generated by `wizard-colors.py generate <res> <SetupWizard>`); greys and the red error colour kept |
| java/ | no colour literal | none | audit reads none |
| anim/, layout/, layout-w600dp/, mipmap-anydpi/ | no colour literal | none | audit reads none |

### Libraries merged into the built LineageSetupWizard.apk (aapt2 dump of the build of this tree)

1854 colour entries: 597 reference `system_*` (dynamic), 637 are literals, the rest are state lists and aliases. The check counts 578 wallpaper-following values left alone and 2 fixed app colours replaced. The 225 chromatic literals outside the app are library colours (m3_ref_palette_* 99, settingslib_* 34, sud_* 21, design_* 11, illo_* 10, banner/badge/semantic ones, warm skin tones): Material baseline and Google GLIF fallbacks, used only when the theme does not take the dynamic colors; `vendor/lineage` already maps `sud_color_accent_glif_v3_*` to `accent_device_default_*` (`vendor/lineage/overlay/common/external/setupdesign/main/res/values/colors.xml`). They are not LineageOS colors and are not overridden. Unverified: that no step of the wizard falls back to one of them with dynamic colour on.

### Wallpaper at first boot

`AstraloidWallpaperOverlay` (vendor, static, priority 300) replaces the framework `drawable/default_wallpaper` under every qualifier LineageOS ships; it is in `vendor/overlay` of the build of this tree and the picture is midnight blue (an analysis of the 2560x1440 file gives hue 240, 89% dark pixels and 11% mid tone), so the Material You palette is seeded by the Astraloid blue. No other default wallpaper or fixed seed is set by `vendor/lineage` (no match for a fixed theme seed or `config_defaultWallpaperComponent` in vendor/lineage, device/ayn, hardware/ayn).

### Verified and not verified

Verified on the build output of this tree (`out/`, `LineageSetupWizard.apk` + aapt2 of the tree): overlay compiled and linked with aapt2 against `framework-res.apk` (the `@*android:color/system_*_dark` references link); `wizard-colors.py check` on it: 578 follow the wallpaper, 2 fixed ones replaced; the previous overlay (cf640f2 generation) fails the same check on frozen wallpaper colours and on `lineage_accent`; `wizard-colors.py audit` on `packages/apps/SetupWizard`: 81 fixed colours, all replaced. Not verified: Soong build of the new overlay, rendering on a console, light and dark behaviour of the footer buttons at runtime.

## Setup wizard: first-boot palette seed (2026-12-12, tk-2fa174)

This section explains why the wizard still opened teal after the colour inventory work, and
supersedes nothing: the inventory stands, the palette's seed was the problem.

### Measured on the console, ROM c02e22c

The owner's screenshots of a factory-fresh boot (2026-12-12 04:46 and 05:46) show a teal-grey
wizard (`#a7ced6` button) while the system UI one hour later is lavender (`#c5c2ee`,
seed `#434180`). Reproduced without a factory reset, at 07:2x, by putting the console back in
its first-boot state: `adb shell settings put secure user_setup_complete 0`, delete
`theme_customization_overlay_packages`, reboot. The Theme step then shows exactly the owner's
`#a7ced6` button (sampled from a `screencap` of the bottom panel), and the SystemUI dump
gives:

    mSystemColors={0=[WallpaperColors: ff63a3ad ff63a3ad ff63a3ad h: 0]}
    theming_defaults = ["*|TONAL_SPOT|#63a3ad"]   (aapt2 dump of the device framework-res.apk)

`#63a3ad` is the teal. It comes from `vendor/lineage/overlay/common/frameworks/base/core/res/res/values/config.xml:188-190`,
which replaces the framework `theming_defaults` array (AOSP value: `*|TONAL_SPOT|home_wallpaper`).
While the current user is not set up, SystemUI's `ThemeOverlayController` seeds Material You
from that array and stores the result (`ThemeOverlayController.java:563-614`, seed read at
`:960-991`); after setup the wallpaper colour event replaces the seed with the wallpaper's own
palette, which is why the same console was lavender later. The wizard follows the system palette
(it is a Material 3 dynamic theme), so it showed the teal too.

### Fix and its proof

`overlay/defaults` (static RRO on `android`) now carries
`theming_defaults = *|TONAL_SPOT|home_wallpaper`, the framework value, at priority 400, above
the LineageOS framework overlay (300) and the device overlay (275). Nothing is frozen: the
palette still follows the wallpaper in light and dark.

Verified on the same console, a test RRO with that value pushed to `/vendor/overlay` (the
overlay APK built with the tree's aapt2 against the device framework-res, signed testkey) and a
reboot in the same de-provisioned state:

    mSystemColors={0=[WallpaperColors: ff434180 ff434180 ff434180 h: 0]}
    color_source = home_wallpaper
    Theme step button #c4c2ea  (the system UI's own lavender, cf. #c5c2ee in the owner's shot)

The test RRO was removed, `user_setup_complete` and the theme setting restored, console rebooted
into its normal state (seed `#434180` again). `scripts/check-product.sh` now reads the built
`AstraloidDefaultsOverlay.apk` and fails when its `theming_defaults` is not the wallpaper one,
so a LineageOS sync that moves the seed is caught at build time. `tests/defaults/test.sh` pins
the resource and the priority, `tests/image/test.sh` the built-APK check.

Branch `fix/tk-2fa174-wizard-system-seed`, commit `8108b56`; CI `tk` 49000887393 and
`build` 49000887383 green on that commit. Not verified: the Soong build of this branch and a
factory reset (destructive; the de-provisioned reboot is the same SystemUI code path).
### Console verification (2026-12-12, same ticket)

Supersedes the two "not verified" clauses above: the Soong build and the rendering were checked on the console
156ea02, ROM c02e22c, with the branch's modules built in the synced tree and pushed by `scripts/deploy-module.sh`.

- Seed: `m AstraloidDefaultsOverlay` builds `/vendor/overlay/AstraloidDefaultsOverlay.apk` (aapt2 dump:
  `"*|TONAL_SPOT|home_wallpaper"`); after the push and a reboot with `user_setup_complete=0` and
  `theme_customization_overlay_packages` deleted, SystemUI reports
  `mSystemColors={0=[WallpaperColors: ff434180 ff434180 ff434180 h: 0]}` and `color_source=home_wallpaper`
  (no teal `#63a3ad` from the LineageOS array any more).
- Wizard colours: the Theme step then draws `#c4c2ea` buttons (the system palette derived from the seed), not the
  owner's first-boot `#a7ced6`; the Welcome step reads "Bienvenue sur Astraloid" with the logo.
- Preview: `m AstraloidSetupWizardOverlay` builds the overlay with `res/drawable-nodpi-v4/theme_preview_wallpaper.jpg`
  (sha256 `637e8bb2...` of the committed file, checked on the pulled APK) and the Theme step shows the midnight-blue
  star behind the notification demo.
- Screenshots: `/home/gabriel/TMP/astraloid-wizard-welcome-20261212.png` and
  `/home/gabriel/TMP/astraloid-wizard-theme-step-20261212.png`.

Still not verified: a factory reset (destructive; the de-provisioned reboot runs the same ThemeOverlayController branch).

## Boot animation update (tk-8e038a)

Supersedes the figures of the "Boot animation" section above (1080 x 1080, 330 frames, about 33 MiB). The owner's new
`overlay/branding/bootanimation.zip` read from the file itself: `desc.txt` is `1920 1080 30` then `p 0 0 part0`; one part
`part0` of 225 PNG frames (`0000` to `0224`), each 1920 x 1080, so 7.5 s per loop; 227 zip entries (desc.txt, the `part0/`
directory entry, 225 frames), all stored (not compressed); 41.5 MiB on disk (43,529,256 bytes of content). SHA-256
`5ecc8ea579d49b966824b75b39d7bb651f06b6d4df7ac48280b3ca2f646e67ad`. The commit adds 41 MB to the repository history.

`desc.txt` passes the grammar checked by `tests/branding/test.sh`. The top panel (Display 0) is 1920 x 1080, the size of
the animation. The bottom panel is 1240 x 1080 (see Technique-Displays): the Android player draws frames centred without
rescaling, so the sides are cropped there. Not verified: rendering on both panels (needs a device); the no-rescale
behaviour is from the player's design, not observed.

## Translations: every Android locale (tk-fe6926)

Owner order 2026-12-18: every string Astraloid adds or rebrands exists in every Android locale. This
supersedes the "default locale only" paragraphs above and the "Packs tab English only" rule of
[[Technique-Config-Packs]].

Locale set: the `values-<locale>` directories of `frameworks/base/core/res/res` of the synced tree,
variants such as `television`, `watch`, `gender` and `mcc` dropped (149 locales), plus the 13
locales LineageOS translates and AOSP does not (`tests/i18n/locales-lineage.txt`) for the overlays of
LineageOS apps (LineageParts, lineage-sdk, SetupWizard, Updater). `tests/i18n/check.py` compares the
tracked lists with the synced tree, so a sync that adds or drops a locale fails the test.

Correction 2026-12-18 (same ticket, counted on the tree): the set holds 150 locales, not 149:
`tests/i18n/locales.txt` has 150 entries and `tests/i18n/check.py` matches them against
`frameworks/base/core/res/res`. The overlays of Thor Screen Shield, the pack writer, the Shizuku
tile, the launcher and the keyboard carry those 150; the four LineageOS overlays carry 163
(150 + 13). The Thor Assistant UI holds one file per UI language tag: 80 files serving the 150
locales, and every `en-*` locale reads the English source. Red then green: removing one generated
file makes `tests/i18n/test.sh` fail ("missing 1 key(s)"), restoring it passes. The tree's own
`aapt2` (`out/host/linux-x86/bin/aapt2 compile --dir`) accepted the 11 resource directories.

How the strings are carried:

- Overlay apps (LineageParts, lineage-sdk, SetupWizard, Updater, Thor EQ, Thor Assistant, the Shizuku
  tile): one `res/values-<locale>/strings.xml` per locale beside `res/values/`, generated from the
  English source. For a LineageOS app the upstream translation of that locale is reused when it only
  names LineageOS, and generated otherwise.
- Patched apps keep their English source in the patch: `recents-both-panels.patch`,
  `screen-choice.patch` (`com.android.launcher3`), `pin-keyboard.patch`
  (`com.android.inputmethod.latin`) and `updater.patch` add no `res/values-*` file. The
  translations are static RROs next to them: `AstraloidLauncherStringsOverlay`,
  `AstraloidLatinImeStringsOverlay` and the existing `AstraloidUpdaterOverlay`.
- Thor Assistant UI: `ui/src/lib/i18n.ts` holds the English source and `ui/src/lib/locales/<tag>.json`
  the 80 translations; `ui/src/lib/locale.ts` maps the WebView's `navigator.language` to the file.
- Java and manifests show resources, not literals (`ThorAssistantService`, `EqService`, the
  `android:label` of the assistant, the pack writer and the screen shield).

The translations are machine written, not reviewed by native speakers. Brand names (Astraloid, Thor,
Shizuku), acronyms (FPS, GPU, Hz) and placeholders (`%s`, `{name}`) are left as they are; a
non-ASCII character is written as a `\uXXXX` escape because the repository guard refuses it.

Enforced by `tests/i18n/test.sh`: every translatable key of every resource directory and of the UI
exists in every locale, with the same key set and the same placeholders and no empty value, and the
tracked locale lists equal the synced tree. `tests/branding/recents.sh` adds that the launcher patch
carries no `values-*` file and that the overlay covers the strings the patch adds; `tests/assistant/test.sh`
checks that no visible literal is left in the UI.

Not verified: a Soong build of the new resource directories and the rendering on a console in a
non-English locale. `aapt2 compile` accepted every generated directory on the host.
