> **Superseded content (2026-12-11, tk-3efbeb):** the sections below describe the
> hand-pinned state of the overlay before the rolling release change. Every
> version, asset name, size and hash they mention is historical; the build now
> resolves the latest upstream release and verifies the published digest. See
> "Rolling resolution" at the end of this page for the current behaviour.

# Preinstalled apps (L21)

This overlay adds one upstream application to the product: Obtainium v1.7.5.
The APK is not committed. The build fetches it from the upstream release,
pins the version and verifies its SHA-256; the same rule applies to the
optional Obtainium emulation pack and to both license texts.

## Shipped files

| Item | Version | License | Installed path |
| --- | --- | --- | --- |
| Obtainium | v1.7.5 | GPL-3.0 | `/product/app/Obtainium/Obtainium.apk` |
| Obtainium emulation pack | v8.2.0 | Unlicense | `/product/etc/obtainium/obtainium-emulation-pack.json` |
| Obtainium license | v1.7.5 | GPL-3.0 | `/product/etc/obtainium/Obtainium-LICENSE.txt` |
| Emulation pack license | v8.2.0 | Unlicense | `/product/etc/obtainium/emulation-pack-LICENSE.txt` |
| Obtainium source offer | v1.7.5 | - | `/product/etc/obtainium/obtainium-source-offer.txt` |
| Obtainium preference defaults | - | - | `/product/etc/obtainium/obtainium-prefs.xml` |

`android_app_import` keeps the upstream signature (`presigned: true`, with
`preprocessed: true`: the APK targets SDK 30 or later, so Soong must not
re-sign or re-align it; proven by `build/soong/scripts/check_prebuilt_presigned_apk.py`
and CI run 48433718934) and installs the APK as a normal unprivileged product app. The pack and the
notices are `prebuilt_etc` files under `/product/etc/obtainium`.

## Pins

`overlay/apps/obtainium.pin` is the single source of truth. Every URL is
versioned and every download is checked before it is moved into place.

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `app-arm64-v8a-release.apk` | 34,089,646 | `dd80da62348d5ad57a8d53ef4247f90d4f58c396a4ab797218ca3eb6d3b96918` |
| `obtainium-emulation-pack-v8.2.0.json` | 93,931 | `d489b5479acf96ac539be7f795b24c44ffacd7fe8161705c18532dd90c3bb683` |
| Obtainium `LICENSE.txt` | 35,149 | `3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986` |
| Emulation pack `LICENSE` | 1,211 | `6b0382b16279f26ff69014300541967a356a666eb0b91b422f6862f6b7dad17e` |

Source offer: the complete corresponding source for Obtainium v1.7.5 is
<https://github.com/ImranR98/Obtainium/tree/v1.7.5>. The same text is
installed on the device in `obtainium-source-offer.txt`.

The emulation pack is a configuration file, not an app. It is installed
read-only at `/product/etc/obtainium/obtainium-emulation-pack.json` and
defines 83 app entries; it does not install them. The pack is metadata only:
each referenced application keeps its own license and is downloaded by
Obtainium from its own source. On a user build the system file picker may not
expose `/product/etc`; if it does not, pull the file with `adb pull` and import
it from the host. The import was not exercised on a device.

## Cocoon is not bundled

Cocoon (`rip.moth.cocoonshell`) is not shipped. On 2026-12-08 the upstream
repository `KansoMirai/CocoonFE` (the former `inssekt/CocoonFE` redirect)
reported no license through the GitHub API (`license: null`) and its
`/license` endpoint returned 404. No redistribution terms were found on the
repository or on `cocoon-shell.com`. Bundling it in a public ROM without a
license would not be redistributable. It can be added only with a written
redistribution permission from the author, or if the project publishes a
license that allows it.

## Filling the Obtainium list

`AstraloidAppList` (`overlay/apps/importer`) hands the pack to Obtainium through
its public deep link `obtainium://apps/<json>`. Obtainium shows its own import
confirmation and writes its own list; the user confirms once.

1. At boot, if the pack holds app ids never sent before, a notification is posted.
2. Tapping it (or the "Emulation app list" launcher icon) opens the confirmation.
3. The ids sent are remembered. They are never sent again by themselves, so an
   entry the user edited or removed stays as the user left it.
4. Daily, on an unmetered network, the app reads the latest release of the
   repository named in `obtainium.pin`, verifies the asset against the SHA-256
   digest GitHub publishes, and offers only the new ids.

If the user cancels the confirmation, the app cannot know it: opening the
launcher icon with nothing pending offers to send the whole list again.

Why this mechanism (Obtainium v1.7.5 sources):

- Obtainium reads one JSON per app from `app_data` in its external files
  directory (`lib/providers/apps_provider_lifecycle.dart`, `getAppsDir`,
  `loadApps`). Writing there without root needs a platform-signed app holding
  `ACCESS_MTP`, which opens the `Android/data` of every app
  (`frameworks/base/services/core/java/com/android/server/StorageManagerService.java`,
  `getMountModeInternal`). Rejected: too much privilege.
- The deep link is exported by `android/app/src/main/AndroidManifest.xml` and
  handled in `lib/pages/home.dart` (`interpretLink`). It needs no permission,
  and no fully silent variant exists: the confirmation is always shown.

The app is an ordinary product app (default certificate, no privileged or
platform permission, no SELinux rule). Its permissions are internet and network
state (update), boot completed (trigger) and notifications (granted by
default, revocable).

Limits:

- Only the `apps` array is sent. The `settings` block of the pack (category
  colours, grouping, update interval) and the preferences the old module merged
  are not applied.
- A later change of an already sent entry (for example a new source URL) is not
  propagated, because Obtainium's list cannot be read to tell whether the user
  changed it.
- An app the user had added by hand with an id of the pack is part of the first
  offer; Obtainium warns about the number of entries it would replace.
- Updated packs are trusted through HTTPS and the GitHub release digest, not a
  pinned hash; the user still confirms the import.

## Installer spoofing is not reproduced

The old Magisk module installed the same APK with:

    pm install -r -i com.android.vending --user 0 <apk>

That overrides the installer package to the Play Store. This overlay does not
reproduce it: the APK is a product preinstall parsed by PackageManager at
first boot, it keeps the upstream signature, and no `pm install` runs at
runtime. The only packaging change is the normal system preinstall path.

## Build integration

`overlay/apps/product.mk` is the product fragment. `overlay/product.mk` must
inherit it with exactly:

    $(call inherit-product, vendor/extra/apps/product.mk)

`scripts/in-container.sh` must fetch the artifacts after every
`apply_overlay` that precedes a build, because `apply_overlay` uses
`rsync --delete` and removes them from `vendor/extra`. Add exactly this line
after `apply_overlay /astraloid /tree` and before the first `m` invocation:

    bash /astraloid/overlay/apps/fetch-apps.sh /tree/vendor/extra/apps

Without that line, Soong fails on the missing `Obtainium.apk` instead of
silently shipping an unverified file. `tests/test.sh` runs
`tests/apps/test.sh` with the other contract tests.

## Verification

From the repository root:

    bash tests/apps/test.sh
    bash tests/test.sh

The apps test checks the pins, the Soong modules, the product fragment, the
absence of committed binaries, the absence of installer spoofing, the absence
of Cocoon in the overlay, the documentation, and the fetch logic with a stub
`curl` (nominal, idempotent, checksum mismatch, download failure). The fetch
logic test uses real `sha256sum`.

## Not verified in this change

- No full ROM build was run: a build was already running, and the task
  forbids sync/build. Soong parsing of `overlay/apps/Android.bp` and the
  installed paths are not proven by a build.
- The emulation pack import was not exercised on a device.
- The GPL source offer was not reviewed by a lawyer; it points at the exact
  upstream tag and installs the license text.
- The APK ABI is `arm64-v8a`, matching the Thor target; no other ABI is
  fetched.

## Rolling resolution (2026-12-11, tk-3efbeb)

This section supersedes the hand pins above. Nothing in the repository names an
upstream version, an asset or a checksum. `overlay/apps/apps.sources` declares,
for each app, the GitHub repository, an asset-name pattern (`{tag}`, `{abi}`)
and the path of its license file. `overlay/apps/resolve-apps.sh` asks the GitHub
releases API for the latest release of each repository, derives the asset name,
and writes `resolved.pin`.

- **Digest.** When the release API publishes a `sha256:` digest for the asset,
  that digest is the expected SHA-256.
- **Checksum file.** When the release publishes no digest, the resolver looks
  for a checksum file of the same release (`<asset>.sha256`, `SHA256SUMS`,
  `<asset>.sha256sum`), downloads it and requires a 64-hex value, with the asset
  name when the file carries one.
- **No digest and no checksum file.** The resolver fails with the exact error;
  it never trusts a download blindly. The owner decides whether that release
  may be used.
- **License.** GitHub publishes no SHA-256 for repository files. The resolver
  reads the license through the contents API at the resolved tag, recomputes
  the git blob SHA-1 and compares it with the published `sha`, then records the
  SHA-256 of the same bytes in `resolved.pin`. `fetch-apps.sh` verifies that
  SHA-256 after downloading the raw file.
- **Build log.** Every resolved version and digest is printed, and the pin is
  written beside the downloads. With `APPS_PIN=/path/to/resolved.pin`, a later
  build skips the API and reuses the pin; without network and without
  `APPS_PIN`, the fetch fails loud with the curl or API error and points at
  `APPS_PIN`. The pin is build output and is never committed.

The ABI is an input of the build, never a name written in the repository:
`scripts/in-container.sh` reads `TARGET_CPU_ABI` after `breakfast`, exports it
as `APPS_ABI`, and the asset pattern selects the matching Obtainium APK. The
fetch runs there, after `apply_overlay` and `breakfast`:

    bash /astraloid/overlay/apps/fetch-apps.sh /tree/vendor/extra/apps

The product fragment is inherited with exactly:

    $(call inherit-product, vendor/extra/apps/product.mk)

The generated `resolved.pin` is installed as `/product/etc/obtainium/obtainium.pin`,
the path the app list reads at runtime, so no runtime dependency on the host is
added. The source offer template `obtainium-source-offer.txt.in` is filled from
the same pin.

Current guarantees:

- No APK, license or pack is committed; a SHA-256 mismatch is fatal and a
  download lands only after its hash matches.
- The pack is Unlicense and remains redistributable; Obtainium is GPL-3.0 and
  ships with its license and source offer.
- Cocoon is still not bundled, for the license reason above.
- Installer spoofing is still not reproduced: no `com.android.vending` installer
  override and no `pm install` at runtime.
- `tests/apps/test.sh` covers the resolver and the fetch with a stub `curl`:
  nominal digest, ABI selection, missing ABI, checksum file, malformed and wrong
  checksum, a release with no digest, a license blob mismatch, the `APPS_PIN`
  offline path and idempotence.

Still not verified: no full ROM build ran with the new resolution, and the
emulation pack import has not been exercised on the device.


## Boot script instead of the helper app (2026-12-11, tk-68aa8f)

This section supersedes "Filling the Obtainium list". `AstraloidAppList` is no
longer shipped (both its modules are `enabled: false`; the files stay until the
owner orders them removed). The list is filled as the old module did it
(`customize.sh`, "OBTAINIUM PACK"): one JSON per app in Obtainium's `app_data`,
with no confirmation, no notification and no launcher icon.

1. `fetch-apps.sh` runs `scripts/split-pack.py`: one `<id>.json` per entry of the
   pack, installed in `/product/etc/obtainium/apps/`.
2. `astraloid-applist` (`overlay/apps/applist`) starts once boot is completed and
   the user storage unlocked. It copies each file once into
   `/data/media/0/Android/data/dev.imranr.obtainium/files/app_data/` and records
   it in `.astraloid-seeded`: an edited or removed app stays as the user left it,
   apps added by a newer ROM arrive with it.
3. `overlay/apps/setupwizard.patch` opens Obtainium when the first-boot wizard
   ends.

Privileges, all of them:

| Grant | Why |
| --- | --- |
| user and group `media_rw` | owner of internal storage |
| group `ext_data_rw` | group of `Android/data` |
| group `package_info` | read `/data/system/packages.list` for Obtainium's UID |
| capability `CHOWN` (DAC and SELinux) | hand the created entries to that UID |
| SELinux `astraloid_applist`: `shell_exec`, `toolbox_exec` execute | run the script and its commands |
| `system_file` read | the entries under `/product/etc` |
| `system_data_file` search, `packages_list_file` read | reach `packages.list` |
| `media_rw_data_file` create and write | the list itself; this type covers all of internal storage, the policy cannot narrow it to one app |

Not ported from the module:

- The preferences (`service.sh:8-36`: categories colours, grouping, update
  interval, welcome screen skipped). They live in Obtainium's private data, and
  the platform neverallows forbid any such domain to create files there
  (`system/sepolicy/private/domain.te`; `checkpolicy` rejects
  `allow astraloid_applist app_data_file:dir create`). Obtainium shows its own
  first-run screens and asks for its own notification permission
  (`lib/main.dart`).
- `installMethod=root`: the ROM has no Magisk.
- The daily pack download (`service.sh`, "OBTAINIUM PACK AUTO-UPDATE"): it only
  wrote a file to `/sdcard` and removed it a minute later.

Ported from the module (2026-12-12, tk-b4a0ab): the preference defaults. A second
one-shot service, `astraloid-obtainium-prefs`, merges the keys the module wrote
(`flutter.categories`, `flutter.groupBy`, `flutter.updateInterval`,
`flutter.welcomeShown`, `flutter.googleVerificationWarningShown`, ...) into
Obtainium's `shared_prefs/FlutterSharedPreferences.xml`. The defaults ship at
`/product/etc/obtainium/obtainium-prefs.xml`; existing values win, so a user's
own choices are never overwritten. Its privileges:

| Grant | Why |
| --- | --- |
| user and group `media_rw`, group `package_info` | boot service identity; read `packages.list` |
| capabilities `SETUID`, `SETGID` | drop to Obtainium's UID before touching its data |
| `astraloid_applist` `self:process setfscreate`, `self:capability { setuid setgid }` | creation context, identity drop |
| `app_data_file` dir create and search, file create, open, read, write, rename, unlink | create or rewrite the file at the app's own UID |
| attribute `mlstrustedsubject` | MLS categories of the data directory; see the compromise below |

Not ported from the module (unchanged):
This heading is superseded on 2026-12-12 for the preferences only; the bullet below is the 2026-12-11 text, the route is under "First run of Obtainium".

- The preferences (`service.sh:8-36`: categories colours, grouping, update
  interval, welcome screen skipped). They live in Obtainium's private data, and
  the platform neverallows forbid any such domain to create files there
  (`system/sepolicy/private/domain.te`; `checkpolicy` rejects
  `allow astraloid_applist app_data_file:dir create`). Obtainium shows its own
  first-run screens and asks for its own notification permission
  (`lib/main.dart`).

The paragraph above is the 2026-12-11 constraint; the route that lifts it is
described under "First run of Obtainium" below (correction of 2026-12-12).

Verified on the host: `tests/apps/test.sh` runs the script on a fake storage;
`checkpolicy` of the tree accepts the domain with the neverallows on;
`host_init_verifier` accepts the rc file; the wizard patch applies on the synced
sources after the diagnostics patch. Not verified: ROM build, service start, SELinux
denials, the list on the console, Obtainium on top after the wizard.

## First run of Obtainium: popups, installer identity, Argosy (2026-12-11, tk-b4a0ab)

Obtainium v1.7.5 sources, popups at the first start:

| Popup | Source | Result |
| --- | --- | --- |
| Notification permission | `lib/main.dart` `_handleFirstRun`: `Permission.notification.request()` | ported: `overlay/apps/default-permissions-obtainium.xml` grants `POST_NOTIFICATIONS` (revocable); a granted request shows no dialog |
| Welcome | `lib/pages/home.dart` `showWelcomeDialogs`: `sp.welcomeShown` | blocked |
| Google verification note | same function: `sp.googleVerificationWarningShown` | blocked |

Blocked: both flags, and the rest of the module's preferences (`service.sh:8-36`:
`flutter.welcomeShown`, `googleVerificationWarningShown`, `categories`, `groupBy`,
`updateInterval`...), live in `shared_prefs/FlutterSharedPreferences.xml`, a private
`app_data_file`. `system/sepolicy/private/domain.te`: the `open` neverallow at
1861-1872 and the `create` neverallow at 1874-1883 exempt only `appdomain`, `artd`,
`installd`, `app_zygote` and `rs` (the dir neverallow at 1805-1830 adds `system_server`,
`zygote`, `runas`, `adbd`, `profman`); no init-started script domain qualifies, and an
`appdomain` cannot open another app's files. Obtainium reads no setting from files
(`apps_provider_import_export.dart:258-260`, `import`, only behind the import dialog;
`home.dart` `interpretLink` asks a confirmation first). The only remaining ways are to
patch and re-sign the upstream APK (loses the upstream signature and Obtainium's
self-update) or to add a root, both outside the established design.

Correction (2026-12-12, tk-b4a0ab): the two `blocked` rows of the table and the
paragraph above describe the constraint; the route below lifts it for the
preferences. The platform neverallows stay as written in the synced tree:
`overlay/apps/sepolicy/domain-applist.patch`, applied by
`patch_appdata_neverallows` (`scripts/lib.sh`) before the build and undone before
a sync, adds `-mlstrustedsubject` to the five app-data neverallows of
`system/sepolicy/private/domain.te` (`{create unlink}` on the file and on the
directory, `:dir *`, `:dir ~r_dir_perms`, `:file_class_set open`); the relabel
neverallow is untouched. `astraloid_applist` carries the `mlstrustedsubject`
attribute and runs the helper at Obtainium's UID (an app's gid is its uid, so no
DAC override): it reads the data directory's own context with `getfilecon`, sets
it as the creation context with `setfscreatecon`, then creates and writes the
file. The file therefore carries the directory's categories
(`s0:c90,c256,c512,c768` on the reference device) and Obtainium's later writes
pass MLS. `setfscreatecon` applies at creation only, which is why the merge runs
in C and not through a shell: no exec between the call and the file. The helper
waits for the data directory (oneshot service, no retry), merges only missing
keys (existing values win) and is idempotent.

Security compromise, deliberate and recorded: the five `-mlstrustedsubject`
exemptions are class-wide, not per-domain. A future domain given both
`mlstrustedsubject` and an `app_data_file` allow would also escape those MLS
neverallows. Today only `astraloid_applist` has such allows (`su` is
mlstrustedsubject but has no `app_data_file` access). The alternatives, a root
service or a re-signed APK, stay ruled out above.

Verified on the host (2026-12-12): `tests/apps/test.sh` compiles the helper for
both paths, runs the merge test, and checks the patch (five exemptions), the
policy, the file contexts and the rc. Not verified yet: ROM build with the patch,
the service on the console, SELinux denials, the list with its sections.

Installer identity (`rootPretendToBeGooglePlay`, `installMethod=root`): blocked. In
v1.7.5 the key `rootPretendToBeGooglePlay` no longer exists; the identity comes from the
per-app `shizukuPretendToBeGooglePlay` or the global one
(`lib/providers/apps_provider_install.dart:1644-1646`,
`lib/installers/installer.dart:5-24`), and is passed only to the root installer
(`root_installer.dart:79-86`, `pm install -i`) and the Shizuku installer
(`shizuku_installer.dart:83-107`). `stock_installer.dart` `installApk` ignores it, so with
the default `system` method (the only one a ROM without root or Shizuku offers) Obtainium
is the installer of record.

Argosy Launcher (RomM): `apps.sources` declares `rommapp/argosy-launcher`.
`resolve-apps.sh` reads its latest release, requires the digest the API publishes (or a
checksum asset) and records tag, asset, digest and URL in `resolved.pin`; `fetch-apps.sh`
then writes `apps/com.nendo.argosy.json` with `scripts/list-entry.py`, replacing the pack's
entry (stable releases only, no version written). Nothing of Argosy is downloaded or shipped:
Obtainium fetches and verifies the APK on the device.

Verified on the host: `tests/apps/test.sh` (resolution with a stub, entry listed),
`tests/python/test_list_entry.py`. Not verified: ROM build, the popups on the console.

Correction of the section above: the directory neverallow that also exempts `system_server`,
`zygote`, `runas`, `adbd` and `profman` ends at `domain.te:1806` (not 1805-1830); none of
those opens files, the file neverallow at 1861-1872 does not list them.

List empty on ed957f7 (tk-b4a0ab, cause not proven, no console): `astraloid-applist.sh` failed for good
when `Android/data` was absent at the trigger; vold creates it at the emulated volume mount
(`system/vold/model/EmulatedVolume.cpp:439`), not ordered with `boot_completed` + `ce_available`, and a
oneshot service is not retried. The script now waits for it (`APPLIST_WAIT`, default 120 s); the test
stubs `sleep`. Unverified on device.

## Shizuku fork study (tk-f9f972, phase 1)

Study only, no code changed. Sources read on 2026-12-12: README.md, LICENSE, SECURITY.md,
.gitmodules, manager/build.gradle, AndroidManifest.xml, ShizukuReceiverStarter.kt,
AdbStartWorker.kt, starter.cpp, ShizukuConfigManager.java, ShizukuService.java,
ShizukuSettings.java, .github/workflows/app.yml of https://github.com/thedjchi/Shizuku
(raw files at master) and the releases API. Items marked UNVERIFIED are analysis, not read in a source.

### 1. Licences

- Fork: README "All code files in this project are licensed under Apache 2.0" and LICENSE is the
  stock Apache License 2.0 text with the appendix placeholders unfilled ("Copyright [yyyy] [name of copyright owner]").
  No NOTICE file at the root (tree listing).
- Upstream RikkaApps/Shizuku: same sentence "All code files in this project are licensed under Apache 2.0", plus a
  trademark-style restriction under "Apache 2.0 section 6": "You are FORBIDDEN to use `Shizuku` as app name or use
  `moe.shizuku.privileged.api` as application id or declare `moe.shizuku.manager.permission.*` permission." and the
  launcher icons only to display Shizuku itself. The fork README does not repeat it but ships the same application id.
- Bundled parts: the API module is a submodule (.gitmodules -> thedjchi/Shizuku-API); its LICENSE starts
  "MIT License / Copyright (c) 2021 RikkaW". Dependencies (build.gradle): libsu 6.0.0, okhttp 4.12.0, bouncycastle
  bcpkix 1.80, androidx, material, rikkax, hiddenapibypass 6.1, ARSCLib, vvb2060 boringssl, lsposed libcxx.
  Their licences were NOT read (UNVERIFIED); dependenciesInfo.includeInApk=false, so the APK carries no notice list.
- Redistribution inside a ROM: Apache-2.0 section 4 allows it if the licence text is given and notices kept. Ship the
  unmodified fork release APK (no rebuild, no rename: the section 6 restriction targets forks that rename or rebuild
  under the id). Add the Apache-2.0 text, the MIT notice of the API and the dependency notices to the ROM notices
  page (same pattern as media-notices). Not legal advice.

### 2. Start after each boot

- README: "More robust start on boot: waits for a Wi-Fi connection before starting the Shizuku service"; "Start on boot:
  Available only when using Wireless Debugging or Root mode".
- BootCompleteReceiver is declared android:enabled="false" in the manifest, so start-on-boot is off until the app
  enables it (settings KEY_START_ON_BOOT). Default: UNVERIFIED for the preference; the receiver default is off.
- Root mode: ShizukuReceiverStarter.rootStart -> Shell.cmd(Starter.internalCommand) via libsu, needs su ("if (!Shell.getShell().isRoot) return").
- ADB mode (Android 11+, TV, or tcp port set): needs WRITE_SECURE_SETTINGS ("if (context.checkSelfPermission(WRITE_SECURE_SETTINGS) == GRANTED) AdbStartWorker.enqueue else showPermissionErrorNotification").
  The worker does Settings.Global.putInt(ADB_ENABLED, 1), then uses tcp port from service.adb.tcp.port / persist.adb.tcp.port
  if > 0, else mDNS discovery of the wireless-debugging TLS port (needs Wi-Fi, 15 s timeout, unlock notification if keyguard).
  It connects to adbd as a client: adb pairing/authorisation of the app key is required once (AdbPairing*). tcp mode default: getBoolean(KEY_TCP_MODE, true).
- So after a reboot it needs: Wi-Fi (unless a tcp port is preset), adbd, a previously authorised adb key, WRITE_SECURE_SETTINGS. It does not work with no network and no root.

### 3. init as uid shell on LineageOS 24 (analysis, UNVERIFIED on device)

- starter.cpp: "if (uid != 0 && uid != 2000) fatal: run Shizuku from non root nor adb user". uid 2000 is shell. The command is
  `<nativeLibraryDir>/libshizuku.so --apk=<base.apk>` (Starter.kt: internalCommand = "$userCommand --apk=${app.applicationInfo.sourceDir}").
  For uid 0 it additionally requires the su domain to allow untrusted_app binder call/transfer.
- An init.rc service (user shell, group shell, oneshot, seclabel u:r:shell:s0) running libshizuku.so is the only boot path with no Wi-Fi/adb/root.
  Needs: a sepolicy rule allowing init to enter the shell domain for that exec, exec of the lib from priv-app (system_file), and a stable path
  (system priv-app lib dir, not /data/app). Must be built and tested on the device; nothing in the fork provides it. LOS 24 = Android 17
  (inference from LOS 23 = Android 16); the fork has Android17Compat and README release note "Android 17 support".
- rish: manager/src/main/assets/rish is a sh wrapper running app_process with rish_shizuku.dex and needs RISH_APPLICATION_ID / MANAGER_APPLICATION_ID; irrelevant to server start.
- Authorisation: the permission is the runtime permission moe.shizuku.manager.permission.API_V23 (protectionLevel dangerous).
  ShizukuConfigManager at load: for every installed package requesting it, allowed = checkPermission(...) == GRANTED (updateLocked with FLAG_ALLOWED).
  getFlagsForUidInternal also returns FLAG_ALLOWED from the runtime grant. Store of flags: /data/user_de/0/com.android.shell/shizuku.json
  (uid + flags + packages, keyed by uid, entries dropped if the uid is gone), runtime grant in the system runtime-permission store.
  Pre-grant for Obtainium by default: a default-permissions exception for dev.imranr.obtainium / moe.shizuku.manager.permission.API_V23, like
  overlay/apps/default-permissions-obtainium.xml does for POST_NOTIFICATIONS. UNVERIFIED: requires Obtainium to request the permission in its manifest
  (Shizuku API consumer) and Shizuku installed (declaring the permission) at grant time.
- "Install pretending Google Play" is not a Shizuku feature in what was read; it is Obtainium's installer setting. UNVERIFIED.

### 4. Release assets and version rule

- Releases API: v13.7.0-thedjchi (prerelease=false, latest, 2026-07-02) asset "shizuku-v13.7.0-thedjchi.apk" 3653986 bytes;
  v13.6.0.r1318-thedjchi, v13.6.0.r1311-thedjchi (stable); v13.6.0.r1349-thedjchi-beta (prerelease=true). One universal APK, no ABI in the name.
- Pattern for apps.sources: ASSET_PATTERN='shizuku-{tag}.apk', resolve the latest non-prerelease (releases/latest excludes prereleases). No {abi}.
- Package id: applicationId = "moe.shizuku.privileged.api" (same as upstream). Signed with the maintainer key (signing.gradle); upstream APK has a different key, they cannot be swapped without uninstall.
- Risk: README "I'm pausing maintenance for the time being"; last release 2026-07-02; Android 17 support only in 13.7.0.
- app.yml attests build provenance ("Attest Build Provenance"), README claims reproducible builds.

### 5. Security impact

- SECURITY.md: "Shizuku provides access to ADB-level and/or root-level privileges". An approved app can call any system binder with the
  server uid (shell 2000, or root 0 in root mode) through ShizukuBinderWrapper: pm/am/settings-level actions, silent install/uninstall,
  grant runtime permissions, read other apps' data allowed to shell. Approval is per uid, persisted, no expiry.
- Fork extras on the device: WRITE_SECURE_SETTINGS held by the manager, toggles ADB_ENABLED and wireless debugging on its own;
  KEY_TCP_MODE default true (adb tcpip, port 5555): adbd listens on TCP after start, auth still by adb keys. REQUEST_INSTALL/DELETE_PACKAGES, INTERNET.
  Exported components without permission: BinderRequestReceiver (REQUEST_BINDER), ManualStartReceiver / ManualStopReceiver (${applicationId}.START/STOP).
  Whether they check the auth_token (ShizukuSettings line 123) was not read. Accessibility service AdbPairingAccessibilityService is exported behind BIND_ACCESSIBILITY_SERVICE.
- Pre-granting API_V23 to Obtainium gives it shell-level power on every boot with no prompt: the update path becomes a full privilege path;
  Obtainium compromise = shell compromise. Keep the grant to that one package, no root mode, no tcp mode by default (to be decided).

### Addendum 2026-12-12 (second reading, tk-f9f972)

- Obtainium side, `lib/providers/settings_provider.dart` (ImranR98/Obtainium main): `enum InstallerMode { system, shizuku, external, root }`;
  `bool get shizukuPretendToBeGooglePlay { return _getBool('shizukuPretendToBeGooglePlay') ?? false; }`. The default is false and the
  value lives in Obtainium's private SharedPreferences, which the ROM cannot write today (tk-b4a0ab: private app_data_file, domain.te neverallows).
  Pretending to be Google Play therefore needs an Obtainium-side default or a preference write, not only Shizuku.
- Fork server config prunes by uid: `ShizukuConfigManager.java:114-147` removes an entry whose uid has gone or whose package list no longer matches,
  so a pre-written `shizuku.json` entry needs the real runtime uid of Obtainium; default-permissions on `moe.shizuku.manager.permission.API_V23`
  (imported at `:153-173`) avoids hard-coding a uid.
- `BootCompleteReceiver` is declared `enabled="false"` (manifest line 220); the fork's own boot start is not active until the app enables it.
- README of the fork: "I'm pausing maintenance for the time being". Latest release `v13.7.0-thedjchi`, single asset `shizuku-v13.7.0-thedjchi.apk`, digest `sha256:6ea6dee65d5ddc626b6b75b2c2f67f8cc547fa47d7b437e6892639c37eaffe43` (releases API).
