# PixelOS port feasibility (tk-d5a657)

Study only, 2026-12-20: no build, no flash, no tree sync. Question: can the
Astraloid overlay (copied to `vendor/extra`) and its module system be applied to
a PixelOS tree for the Poco F3 (alioth)? Every claim cites the source it was read
from: this repository at the current working tree, or the PixelOS repositories at
a named branch and commit. What was not checked is listed under "Unverified".

## Verdict

The module system applies; the overlay needs three kinds of work.

1. **Works as is** — the loader core: PixelOS's own vendor config still inherits
   `vendor/extra` (`vendor/aosp/config/common.mk:2` and their `vendor/lineage`
   fork `vendor/lineage/config/common.mk:1-2`, PixelOS-AOSP repos,
   `vendor_aosp@fifteen` / `android_vendor_lineage@seventeen-qpr2`), so
   `apply_overlay` (`scripts/lib.sh:55-58`: rsync
   `overlay/` to `vendor/extra/`) plugs in unchanged, as do the product
   fragments (`overlay/product.mk:7-10` pattern) and
   `scripts/module-info.py` (its parser needs no Android tree,
   `scripts/module-info.py:1-30`).
2. **Needs adaptation** — board and device wiring: PixelOS's build has no
   `-include vendor/extra/BoardConfigExtra.mk` (LineageOS
   `android_build@lineage-24.0` `core/board_config.mk:255` has it; PixelOS
   `android_build@seventeen` `core/board_config.mk` has no such line), so the
   SELinux dirs, the fs-config GID, the kernel fragment and the boot-animation
   variable of `overlay/BoardConfigExtra.mk:10,13,17,22,31` need another
   vehicle (a 2-line patch of their `board_config.mk`, or folds into the device
   tree's BoardConfig). The same for `verify_overlay_include`
   (`scripts/lib.sh:236-239` checks only
   `vendor/lineage/config`), the signing mount (`scripts/lib.sh:354`
   onuses `vendor/lineage-priv/keys`; PixelOS uses
   `vendor/aosp/signing/keys`, `vendor/aosp/config/version.mk`), and the
   upstream patches (SetupWizard, Launcher3, bootable/recovery) whose target
   files differ or do not exist on PixelOS.
3. **LineageOS-only, no PixelOS target** — the boot-animation variable
   (`TARGET_BOOTANIMATION` is only read by Lineage's
   `BoardConfigSoong.mk:31-33` behind `INCLUDE_LINEAGE_BOOTANIMATION`, which
   PixelOS's fork forces to `false`, `vendor/lineage/config/common.mk:145-146`;
   PixelOS installs its animation with `PRODUCT_COPY_FILES`,
   `vendor/aosp/config/bootanimation.mk`), `PRODUCT_SYSTEM_SERVER_JARS_EXTRA`
   (pixel shift: defined only in LineageOS's build,
   `android_build@lineage-24.0` `core/product.mk:183` +
   `core/product_config.mk:388`; absent from AOSP main and from PixelOS's
   `android_build@seventeen` `core/product.mk`), the LineageOS OTA channel
   (`lineage.updater.uri`, `overlay/product.mk:40`; PixelOS Updater
   is `net.pixelos.ota`, PixelOS-AOSP `packages_apps_Updater@f82cf0fd`), the
   charging-parity overlays and the `lineage_health` Soong-config namespace
   (charging parity: `overlay/module-parity/res/values/config.xml` on
   `lineageos.platform`; on alioth the health HAL is
   `android.hardware.health-service.qti`, `kona.mk:201`, not Lineage's), and
   the two branding overlays on Lineage packages
   (`overlay/branding/sdk/AndroidManifest.xml:6` `lineageos.platform`,
   `overlay/branding/parts/AndroidManifest.xml:5`
   `org.lineageos.lineageparts`; the lineagesdk is disabled in PixelOS's fork,
   `vendor/lineage/config/common.mk:112`, and no LineageParts repo exists in
   their manifests).

Note the question of content: `thor-assistant`, `thor-dream`, `thor-eq`,
`input`, `performance`, `hardware`, `pixel-shift` are mechanisms around AYN
Thor hardware (their Soong modules, init rc and sepolicy are plain AOSP, their
content names Thor panels and devices). On a Poco F3 that content has no target;
what ports is the pattern, not the modules.

## 1. PixelOS alioth, established from primary sources

### 1.1 Published builds

- The Updater feed of the official channel, in PixelOS-AOSP `official_devices`
  at branch `seventeen` (`bb6737b626d5901b5f1159b2ecaca6c0a474089e`),
  `API/updater/alioth.json`: `PixelOS_alioth-17.0-20261208-1433.zip`,
  <https://download.pixelos.net/seventeen/alioth/PixelOS_alioth-17.0-20261208-1433.zip>,
  sha256 `4da4061bda567199eaceb41361c65bace831874c8cc1b381c2648fc684bac2cf`,
  size 2930397814, `os_sdk_level` 37, `os_patch_level` 2026-12-01, `type` "ci",
  plus an incremental update and `boot`/`dtbo`/`vendor_boot` images.
- `API/downloads/per_device.json` in the same repo: `"alioth": 314979`
  (download counter).
- Install instructions, `API/instructions/alioth.md`: PixelOS recovery only,
  format data mandatory, flash `boot` and `vendor_boot`, firmware
  OS1.0.2.0.TKHMIXM.
- Changelog, `API/changelogs/alioth.md`: 12-Nov-2026 entry with LiveDisplay
  enabled, stock camera, "Upstream kernel with lineage qcom sm8250" — the device
  is actively maintained.

### 1.2 Manifest and device-tree branches

| Repository | Branches (SHA) |
| --- | --- |
| PixelOS-AOSP/android_manifest (current) | `seventeen` `f6569165`, `seventeen-qpr2` `9a1763be` (default), `sixteen` `11ffdb99`; snippets `pixelos.xml` (PixelOS fork of every AOSP repo incl. `vendor/gms`-less base), `lineage.xml` (132 LineageOS/Qualcomm projects), `kernel-{5.15,6.6,6.12,6.18}.xml`, `remove.xml` |
| PixelOS-AOSP/manifest (legacy, Android 15) | `fifteen` `0334d5e4` (default); `snippets/custom.xml` lists `vendor/gms` from <https://gitlab.com/PixelOS-AOSP>, `vendor_aosp`, `device_lineage_sepolicy`, their forks of `bootable_recovery`, `build/soong`, `frameworks_base`, ... |
| PixelOS-AOSP/android_build | `seventeen` `f201c9c3`, default `seventeen-qpr2` `1ea870a9` |
| PixelOS-Devices/device_xiaomi_alioth | default `fifteen` `5ae389d2`; `alioth-staging` `6773bdb4`, `fourteen` `0dd1e1f4`, `fourteen-lineage` `28afee4a`, `thirteen` `0089c711`, `twelve` `7789a252` |
| PixelOS-Devices/device_xiaomi_sm8250-common | `fifteen` `abf80cbc` |
| PixelOS-AOSP/vendor_aosp | default `fifteen` `2887d1b7` ( PixelOS's answer to `vendor/lineage/config`: `common.mk` inherits `vendor/extra` at :2, includes GApps at :7) |
| PixelOS-AOSP/android_vendor_lineage | default `seventeen-qpr2` `63329e49` (kept Lineage skeleton, sdk disabled) |
| gitlab.com/PixelOS-AOSP/vendor_gms | `sixteen` `68298e26` (only branch) |
| PixelOS-AOSP/packages_apps_Updater | `fifteen` = `sixteen` `f82cf0fd` |

The alioth device product (`aosp_alioth.mk`, device_xiaomi_alioth`fifteen`)
inherits `vendor/aosp/config/common_full_phone.mk` and sets
`PRODUCT_BUILD_PROP_OVERRIDES += BuildFingerprint=POCO/alioth_global/alioth:13/TKQ1.221114.001/V816.0.3.0.TKHMIXM:user/release-keys`.
The board builds the kernel from source (`BoardConfigCommon.mk:100`:
`TARGET_KERNEL_SOURCE := kernel/xiaomi/sm8250`) and already uses a
`TARGET_KERNEL_CONFIG` fragment (`device_xiaomi_alioth` `BoardConfig.mk`:
`TARGET_KERNEL_CONFIG += vendor/xiaomi/alioth.config`), the same mechanism as
`overlay/kernel` (`scripts/lib.sh:66`).

### 1.3 Google apps

Shipped by default: `vendor/aosp/config/common.mk:7` includes
`$(call inherit-product, vendor/gms/products/gms.mk)` unconditionally; the
device adds `PRODUCT_GMS_CLIENTID_BASE := android-xiaomi` (`aosp_alioth.mk`).
`vendor_gms/products/gms.mk` (gitlab, `68298e26`) ships sounds, Gboard props,
`GoogleSettingsOverlay`, Pixel SetupWizard feature flags and ends with
`$(call inherit-product, vendor/gms/common/common-vendor.mk)` — the proprietary
GApps layer. Pixel extras (ColumbusService, ParanoidSense, TouchGestures) come
from `vendor/aosp/config/common.mk`. Consequence for this project: a PixelOS
ROM is a GApps ROM; the Astraloid debloat list
(`overlay/module-parity/astraloid-parity.sh`, first-boot defaults incl. an
upstream-app debloat) would need a PixelOS-specific package list.

### 1.4 Fingerprint and device integrity

- The device fingerprint in the tree is the real Xiaomi one
  (`aosp_alioth.mk`, quoted above): `user`/`release-keys`, not a spoof.
- PixelOS carries its own certified-props mechanism:
  `official_devices` `API/updater/CertifiedProps/certified_build_props.json`
  (branch `seventeen`) pins a Pixel fingerprint — `MODEL` "Pixel 10 Pro",
  `DEVICE` "blazer", `FINGERPRINT`
  `google/blazer_beta/blazer:17/DP11.260918.006/16451184:user/release-keys`,
  `TYPE` user, with `spoofBuild`, `spoofProps`, `spoofProvider`,
  `spoofVendingBuild` = 1 and `spoofSignature` = 0, plus
  `certified_build_props.apk`. That is how PixelOS keeps Google Play
  certification-sensitive services working; it is their runtime mechanism, not a
  property of the baseboard.
- Verified boot in the public tree: `BoardConfigCommon.mk:207-220` signs AVB
  with `external/avb/test/data/testkey_rsa4096.pem` and builds vbmeta with
  `--flags 3` — the published zips (built as committed) boot in the orange
  state, like the Thor build that the banking app refuses. PixelOS's answer is
  the CertifiedProps spoof above (Play Integrity level), not a green boot state.
- Build variant: nothing in these repos states user vs userdebug for the
  published alioth zip (the feed carries no variant). See Unverified.

## 2. Overlay parts on a PixelOS alioth tree

| Part (this repo) | On PixelOS alioth | Why (proof) |
| --- | --- | --- |
| `overlay/product.mk`, one fragment per module | portable | `vendor/aosp/config/common.mk:2` inherits `vendor/extra/product.mk` |
| `scripts/module-info.py`, `deploy-module.sh` records | portable | needs no Android tree (`module-info.py:1-30`) |
| `apply_overlay` rsync + local manifest | portable | `scripts/lib.sh:55-58`; the dir is created before rsync |
| `scripts/in-container.sh` sync step | replace the manifest | `repo init` LineageOS at `in-container.sh:65` -> PixelOS manifest (1.2); device repos already in their trees |
| `scripts/in-container.sh` build/module steps | portable | `breakfast`/`m`/`module-info.py` (`in-container.sh:146`, `163`); product name becomes `aosp_alioth` |
| `verify_overlay_include` | adapt | checks `vendor/lineage/config` only (`scripts/lib.sh:236`) |
| `overlay/BoardConfigExtra.mk` (sepolicy dirs, fs-config GID, kernel fragment) | adapt (board hook) | Lineage build `core/board_config.mk:255` \`-include vendor/extra/BoardConfigExtra.mk\`; PixelOS `android_build@seventeen` has no such line |
| `overlay/kernel` fragment + `copy_kernel_config` | portable | same `TARGET_KERNEL_CONFIG` fragment pattern as their alioth tree (`BoardConfig.mk`) |
| `overlay/apps` (Obtainium + Shizuku imports, permissions, rc, seeder) | portable | plain `android_app_import` (`overlay/apps/Android.bp:14,89`), permissions and `init_rc` are AOSP |
| `overlay/apps/setupwizard.patch` (open Obtainium) | Lineage-only | touches `org.lineageos.setupwizard` sources; PixelOS ships Google's wizard via GApps flags |
| `overlay/defaults` (RRO on `android`, swappiness helper) | portable | target `android` (`overlay/defaults/AndroidManifest.xml:11`); vendor init service is AOSP |
| `overlay/thor-assistant`, `thor-dream`, `thor-eq`, `input`, `performance`, `hardware` | mechanisms portable, content Thor-only | Soong apps/daemons/sepolicy are AOSP-shaped; the content drives AYN Thor devices |
| `overlay/pixel-shift` | adapt + content Thor-only | `PRODUCT_SYSTEM_SERVER_JARS_EXTRA` exists only in Lineage's build (`android_build@lineage-24.0` `core/product.mk:183`); the panel schedule is Thor content |
| `overlay/branding`: boot animation by `TARGET_BOOTANIMATION` | Lineage-only | `vendor/lineage/config/BoardConfigSoong.mk:31-33` reads it; PixelOS's fork sets `INCLUDE_LINEAGE_BOOTANIMATION` false (`config/common.mk:145-146`) and copies a fixed zip by screen width (`vendor/aosp/config/bootanimation.mk`) |
| `overlay/branding` sdk + parts overlays | Lineage-only | targets `lineageos.platform` / `org.lineageos.lineageparts` (`AndroidManifest.xml:6`/`:5`); sdk disabled in their fork (`config/common.mk:112`) |
| `overlay/branding` wizard overlay + diagnostics patches | Lineage-only | patch `org.lineageos.setupwizard` and `vendor/lineage` LineageSettingsProvider |
| `overlay/branding` launcher patches | rework | target Lineage Launcher3; PixelOS ships a Pixel launcher via GApps overlay config |
| `overlay/branding` wallpaper-offset framework patch | portable in principle | frameworks/base is their fork; the diff needs a rebase to `android_frameworks_base@seventeen` |
| `overlay/branding` recovery art | rework | patch targets Lineage recovery + `hardware/ayn`; alioth has no separate recovery partition, PixelOS ships its own recovery |
| `overlay/module-parity` (first-boot defaults + debloat) | adapt | settings commands are AOSP (`astraloid-parity.sh`); the debloat list names Lineage apps — rebuild the list for GApps |
| `overlay/module-parity` charging RRO and `lineage_health` config | Lineage-only | RRO targets `lineageos.platform` (`overlay/module-parity/res/values/config.xml`); alioth health HAL is `android.hardware.health-service.qti` (`kona.mk:201`) |
| `lineage.updater.uri` / Astraloid OTA feed | adapt | Lineage Updater property; PixelOS Updater (`net.pixelos.ota`) wants its own feed format on their channel |
| signing path `vendor/lineage-priv/keys` | adapt | `scripts/lib.sh:354`; PixelOS expects `vendor/aosp/signing/keys` (`vendor/aosp/config/version.mk`) |

## 3. Unverified

- Which manifest the published 17.0 alioth zips are built from (PixelOS does not
  record a manifest SHA in `API/updater/alioth.json`; the `seventeen` branch of
  `android_manifest` exists, content cloned and read, but the feed does not name it).
- Build variant (user vs userdebug) and signing keys of the published alioth zip.
- Whether the published zip behaves like the committed config (AVB test keys,
  flags 3) or their CI overrides keys — not in these repositories.
- Whether Google Play Integrity actually passes today on an alioth running that
  zip with the CertifiedProps spoof — needs a device.
- Whether `org.lineageos.platform` resources exist in PixelOS's tree: their
  alioth overlay tree ships static device overlays under `overlay-lineage/`
  (`kona.mk:276`, `overlay-lineage/lineage-sdk/lineage/res/...`) while their
  vendor fork disables the lineage sdk — the published builds pass, the resource
  side is not resolved here.
- Nothing in this study was built or flashed; every "portable" statement above is
  a static reading of both trees, not a build.
