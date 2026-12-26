> **Superseded content (2026-12-11, tk-3efbeb):** the sections below describe the
> hand-pinned state of the overlay before the rolling release change. Every
> version, asset name, size and hash they mention is historical; the build now
> resolves the latest upstream release and verifies the published digest. See
> "Rolling resolution" at the end of this page for the current behaviour.

# Preinstalled apps (L21)

Module split (tk-fdb604): Obtainium and Shizuku themselves are the lineage-linux
apps module now — build.yml declares the two entries to the shared
linux-android action (modules apps defaults pixel-shift in linux_modules),
which resolves their latest releases, verifies the digests, keeps the upstream
signatures and installs the licenses, notices and permission grants that the
module generates in vendor/extra/apps (tests/linux-modules/test.sh). What stays
in this overlay, overlay/apps-ast, is what the module does not do: the emulation
pack and the Obtainium list entries, the preference defaults and the list
filler, the Shizuku server boot service and the server libraries extracted at
build time from the module's verified APK (scripts/lib.sh,
extract_shizuku_libs), and the Settings tile. The fragment is inherited with:

    $(call inherit-product, vendor/extra/apps-ast/product.mk)

and the list fetch happens after breakfast:

    bash /astraloid/overlay/apps-ast/fetch-apps.sh /tree/vendor/extra/apps-ast

The sections below the banner keep their historical wording.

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

    bash /astraloid/overlay/apps-ast/fetch-apps.sh /tree/vendor/extra/apps-ast

`rsync --delete` and removes them from `vendor/extra`. The fetch ran after
`apply_overlay /astraloid /tree` and before the first `m` invocation:

    bash /astraloid/overlay/apps/fetch-apps.sh /tree/vendor/extra/apps

Superseded (tk-fdb604): the apps-ast remainder retargeted the same fetch to
`bash /astraloid/overlay/apps-ast/fetch-apps.sh /tree/vendor/extra/apps-ast`,
and the lineage-linux apps module now runs it inside the module integration
(`fetch_app_list /tree` in `scripts/in-container.sh`); the module declares the
two apps in `build.yml`.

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

    bash /astraloid/overlay/apps-ast/fetch-apps.sh /tree/vendor/extra/apps-ast

fetch ran there, after `apply_overlay` and `breakfast`:

    bash /astraloid/overlay/apps/fetch-apps.sh /tree/vendor/extra/apps

Superseded (tk-fdb604): the module integration runs it (`fetch_app_list /tree`);
the `apps-ast` form above resolved the same artifacts for the remainder.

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

## Shizuku fork: phase 1 study, quoted evidence (2026-12-12, tk-f9f972)

Study only: no file of the ROM repository changes in this section. Sources read on
2026-12-12: the fork `https://github.com/thedjchi/Shizuku` at `master` (README, LICENSE,
SECURITY.md, .gitmodules, settings.gradle, build.gradle, manager/build.gradle,
manager/src/main/AndroidManifest.xml, the receivers, AdbStartWorker, AdbStarter, starter.cpp,
ShizukuSettings, ShizukuConfigManager, ShizukuService, the API submodule), the releases API,
the downloaded release APK, and the synced `lineage-24.0` tree at
`$HOME/.cache/astraloid/tree`. **UNVERIFIED** marks analysis that no source or command proves.

### Verdicts, one line each

| Point | Verdict |
| --- | --- |
| 1 Licences | Apache-2.0 for the fork and upstream, MIT for the compiled API submodule, no NOTICE file: a ROM may redistribute the unmodified maintainer-signed APK with the licence and notice texts; the upstream README sentence "You are **FORBIDDEN** to use `Shizuku` as app name or use `moe.shizuku.privileged.api` as application id" is not a term of the Apache grant, but relying on that is the owner's legal call. |
| 2 Boot without wireless debugging | No third path in the fork: root, or ADB over Wi-Fi with a previously authorised key and WRITE_SECURE_SETTINGS; nothing restarts the server by itself after a boot. |
| 3 init as uid shell on LineageOS 24 | Possible: `starter.cpp` accepts uid 2000 and the tree already carries the init-to-shell transition via `/system/bin/sh`; needs a supervisor (the starter daemonises), an explicit `--apk` and a fixed library path. The Obtainium approval is a `default-permissions` grant of the dangerous `API_V23`, kept as a runtime grant (`/data/user_de/0/com.android.shell/shizuku.json` is only a uid-keyed cache). |
| 4 Asset and rolling rule | Package id `moe.shizuku.privileged.api`, asset `shizuku-<tag>.apk`, latest stable `v13.7.0-thedjchi` (2026-07-02), one universal APK, digest published; resolve `/releases/latest` with `{tag}`, never `{abi}`, and key on the prerelease flag, not on `-beta`. |
| 5 Security | An approved app gets the server uid (shell 2000, or root in root mode) with a permanent grant: pre-granting Obtainium turns any Obtainium compromise into a shell compromise at every boot. Keep the grant to `dev.imranr.obtainium`, no root mode, no TCP boot path. |


### 1. Licences - Apache-2.0 plus MIT, no NOTICE, ROM redistribution allowed with notices

- Fork `README.md:123`: "All code files in this project are licensed under [Apache 2.0](LICENSE)".
- Fork `LICENSE`: the stock Apache License 2.0 ("Apache License / Version 2.0, January 2004 /
  http://www.apache.org/licenses/"); the appendix keeps the placeholders
  "Copyright [yyyy] [name of copyright owner]". The repository has no `NOTICE` file (tree
  listing: `LICENSE`, no `NOTICE`), so Apache-2.0 section 4(d) has nothing to propagate.
- Upstream `RikkaApps/Shizuku`, `README.md:77-85`: "All code files in this project are licensed
  under Apache 2.0", then "Under Apache 2.0 section 6, specifically: You are **FORBIDDEN** to use
  `Shizuku` as app name or use `moe.shizuku.privileged.api` as application id or declare
  `moe.shizuku.manager.permission.*` permission.", and the launcher icons "unless for displaying
  Shizuku itself". The fork's README has no such sentence (`grep -i forbidden README.md` returns
  nothing), but the fork APK keeps the name, the id and the icons.
- The API is a submodule (`.gitmodules`: `url = https://github.com/thedjchi/Shizuku-API`,
  `branch = master`). Its `LICENSE`: "MIT License" / "Copyright (c) 2021 RikkaW".
  `settings.gradle` builds `:aidl`, `:api`, `:provider`, `:rish`, `:shared`, `:server-shared` from
  that submodule into the APK; `server-shared/.../Service.java` is the code that performs the
  remote transactions. The MIT notice is therefore an obligation of the ROM.
- Declared dependencies, licence read through the GitHub API: libsu Apache-2.0, ARSCLib
  Apache-2.0, AppIconLoader Apache-2.0, RikkaX MIT, okhttp Apache-2.0, gson Apache-2.0,
  Bouncy Castle MIT. The APK ships no licence or notice file (`unzip -l` on the release APK:
  no `META-INF/*LICENSE*` and no `*NOTICE*`), so the ROM must carry them.
- Redistribution inside the ROM: allowed by Apache-2.0 section 4 (ship the licence, keep the
  notices) and by MIT (keep the copyright and permission notice). Ship the unmodified,
  maintainer-signed release APK and add to the notices page the Apache-2.0 text, the MIT text
  with "Copyright (c) 2021 RikkaW", and the dependency notices. The upstream section 6 sentence
  is a trademark-style restriction written in a README, not a term of the Apache grant; the fork
  removed it and ships the same id itself. Astraloid ships the fork's own binary under its own
  name and renames nothing, so the sentence is not triggered by us; whether to rely on that is
  the owner's (legal) call. Not legal advice.

### 2. Boot without wireless debugging - root or an external init only; the fork has no third path

- Fork `README.md`, Requirements: "**Root mode:** Requires a rooted device"; "**Wireless
  Debugging mode:** Works on Android 11+ and all Android TVs"; "**Start on boot:** Available only
  when using Wireless Debugging or Root mode".
- Fork `README.md`, Added Features: "**More robust "start on boot":** waits for a Wi-Fi connection
  before starting the Shizuku service"; "**TCP mode:** (i.e., the `adb tcpip` command) once
  Shizuku successfully starts with Wi-Fi after a reboot, you can stop/restart Shizuku without a
  Wi-Fi connection!" - within that boot; `adb tcpip` does not survive a reboot.
- `ShizukuReceiverStarter.kt:40-54`: root only when the last mode is `LaunchMethod.ROOT`
  (`rootStart`, `Shell.cmd(Starter.internalCommand)` through libsu); ADB only when the last mode
  is `LaunchMethod.ADB`, the SDK is at least R (or the device is a TV, or an adb tcp port is set)
  and `checkSelfPermission(WRITE_SECURE_SETTINGS) == GRANTED`; otherwise
  `Log.w(AppConstants.TAG, "Background start not supported")`.
- `AdbStartWorker.kt:98,110-121`: it sets `Settings.Global.putInt(cr, "adb_wifi_enabled", 1)` and
  waits for Wi-Fi; `:61` discovers the wireless-debugging port over mDNS; `AdbStarter.kt` connects
  to `127.0.0.1:<port>` with an `AdbKey` stored in the app preferences, optionally runs
  `tcpip:5555`, then sends `shell:${Starter.internalCommand}`.
- After each boot the fork therefore needs Wi-Fi, adbd, an already authorised adb key and
  WRITE_SECURE_SETTINGS - or root. `BootCompleteReceiver` is `android:enabled="false"` in the
  manifest (`AndroidManifest.xml:218-225`); the app enables the component when the user turns
  start-on-boot on (`ShizukuSettings.java:137-150`).

### 3. init as uid shell at boot on LineageOS 24 - possible, with the policy already in the tree, and three constraints

LineageOS 24 here is the synced `lineage-24.0` tree whose release configuration is API 37
(`build/release/flag_values/cp2a/RELEASE_PLATFORM_SDK_VERSION.textproto`:
`string_value: "37"`; the policy prebuilts include `system/sepolicy/prebuilts/api/202604`).

- `starter.cpp:208-213`: `uid_t uid = getuid(); if (uid != 0 && uid != 2000) { perrorf("fatal: run
  Shizuku from non root nor adb user (uid=%d).
", uid);` - 2000 is shell. `:305`
  `start_server(apk_path.c_str(), SERVER_CLASS_PATH, SERVER_NAME)` with
  `SERVER_CLASS_PATH "rikka.shizuku.server.ShizukuService"` (`:35`) and
  `SERVER_NAME "shizuku_server"` (`:34`); `:97-110` execs
  `/system/bin/app_process -Djava.class.path=<--apk> ... <main class>`.
- There is no `shizuku_starter` script. The string appears only as the log line
  "info: shizuku_starter exit with 0" (`starter.cpp:154`). The native starter is
  `libshizuku.so`, built as an executable (`manager/src/main/jni/CMakeLists.txt`:
  `add_executable(libshizuku.so starter.cpp misc.cpp selinux.cpp cgroup.cpp)`), and the app
  invokes `<nativeLibraryDir>/libshizuku.so --apk=<base.apk>` (`Starter.kt`, `internalCommand`).
- Entering the shell domain needs no new rule **if** the service starts through `/system/bin/sh`,
  the pattern of `overlay/module-parity/astraloid-parity.rc:3-8`. Proof from the tree:
  `file_contexts:273` labels `/system/bin/sh` `shell_exec`; `private/init.te:24` has
  `domain_trans(init, shell_exec, shell)`, whose macro (`public/te_macros:10-16`) grants
  `allow init shell_exec:file { ... execute ... }`, `allow init shell:process transition` and
  `allow shell shell_exec:file entrypoint`. A service that execs `libshizuku.so` (label
  `system_file`) as its first executable has no such transition and would need a new rule.
- Inside `shell` the server has what it needs, from the same tree: `private/shell.te:26`
  `app_domain(shell)` with the comment "# Run app_process."; `:365-366` `r_dir_file(shell,
  system_file)` and `allow shell system_file:file x_file_perms` (`x_file_perms` is
  `{ getattr execute execute_no_trans map }`, `public/global_macros:25`), so the extracted
  `libshizuku.so` is executable; `/product` and `/system_ext` are `system_file`
  (`file_contexts:523,545`); `:369` `allow shell zygote_exec:file rx_file_perms` and
  `file_contexts:277-278` label `app_process32/64` `zygote_exec`; `private/app.te:431`
  `binder_call(appdomain, appdomain)` covers shell <-> Obtainium binder calls, because shell is
  an appdomain.
- The server state file is `/data/user_de/0/com.android.shell/shizuku.json`
  (`ShizukuConfigManager.java:43-44`), the shell data file: `seapp_contexts:181`
  `user=shell ... domain=shell name=com.android.shell type=shell_data_file`, and
  `shell.te:329-331` allows `shell_data_file` create/write. No new file context is needed.
- rish is not a start path: `manager/src/main/assets/rish` is a `#!/system/bin/sh` wrapper that
  runs `app_process` with `rish_shizuku.dex` and needs `RISH_APPLICATION_ID` and
  `MANAGER_APPLICATION_ID`; it is a terminal client, and Obtainium does not use it.
- App authorisation: `moe.shizuku.manager.permission.API_V23` is
  `android:protectionLevel="dangerous"` (`AndroidManifest.xml:50-56`); `MANAGER` is `signature`
  (`:45-48`). The server accepts a caller whose runtime permission is granted, or the manager uid
  (`ShizukuService.java:194-200`), and at load it does the same for every installed package that
  requests the permission (`ShizukuConfigManager.java:153-173`). Pre-granting to Obtainium is
  therefore a `default-permissions` exception for `dev.imranr.obtainium`, exactly as
  `overlay/apps/default-permissions-obtainium.xml` grants POST_NOTIFICATIONS:
  `DefaultPermissionGrantPolicy.java:1547-1563` reads `etc/default-permissions` from system,
  vendor, odm, product, system_ext and oem, `:1648` requires a system or certificate-matching
  package (a preinstalled app qualifies), and `:1538` passes the `fixed` attribute parsed at
  `:131`. The flags cache is keyed by uid and pruned when the uid or the package list changes
  (`ShizukuConfigManager.java:114-147`), so writing `shizuku.json` in advance is fragile; the
  runtime grant has no uid to guess.
- Three constraints for phase 2:
  1. the starter daemonises: the child runs the server and the parent prints
     "info: shizuku_server pid is ..." then exits (`starter.cpp:136-155`), after `SIGKILL`ing any
     process named `shizuku_server` (`:245-262`). An init `oneshot` service therefore always
     ends, and nothing restarts the server when it dies. A supervisor or a service that owns the
     server is needed; it must also not start a second server in parallel.
  2. pass `--apk=<installed APK>` explicitly; the fallback derives `<dir>/base.apk` from
     `/proc/self/exe` (`starter.cpp:267-292`), which is not the name of a Soong-installed
     prebuilt (`<Module>.apk`).
  3. the release APK is legacy-packaged (`manager/build.gradle:57 useLegacyPackaging = true`) and
     contains `lib/{arm64-v8a,armeabi-v7a,x86,x86_64}/{libadb.so,librish.so,libshizuku.so}`.
     The executable path exists only if the build or PackageManager extracts those libraries;
     install them as separate prebuilt libraries at a fixed path, or verify the extracted path
     on a build. **UNVERIFIED** on a build and on the device.

### 4. Release assets, package id and rolling rule

- `manager/build.gradle:17`: `applicationId = "moe.shizuku.privileged.api"` (same as upstream;
  the two APKs are signed with different keys and cannot replace each other without uninstall).
- `build.gradle:29-34`: `versionCode = git rev-list --count HEAD`; `baseVersionName = "13.7.0"`;
  `versionName = "<baseVersionName>[-beta]-thedjchi"`. The tag created by CI is that version name.
- `manager/build.gradle:127` names the Gradle output
  `shizuku-v<versionName>-<variant>.apk`; `.github/workflows/app.yml` ("Build with Gradle")
  strips `-(debug|release)` and renames it, so the published asset is `shizuku-<tag>.apk`.
- Releases API on 2026-12-12: latest non-prerelease `v13.7.0-thedjchi`, published 2026-07-02,
  one asset `shizuku-v13.7.0-thedjchi.apk`, 3,653,986 bytes,
  `sha256:6ea6dee65d5ddc626b6b75b2c2f67f8cc547fa47d7b437e6892639c37eaffe43`; the downloaded
  file hashes to the same value. The APK is universal: four ABIs, `classes.dex` and
  `assets/rish_shizuku.dex`.
- Rolling rule, in the form `overlay/apps/` already uses: `SHIZUKU_REPO=thedjchi/Shizuku`,
  `SHIZUKU_ASSET_PATTERN='shizuku-{tag}.apk'`, `SHIZUKU_LICENSE_PATH=LICENSE`. `resolve-apps.sh`
  asks `/releases/latest` (`:96`), replaces `{tag}` (`:115`), requires exactly one asset with
  that name (`:116-122`) and a `sha256:` digest (`:126-133`). Do not use `{abi}` (one universal
  APK), and do not key on the `-beta` suffix: `v13.6.0.r1235-thedjchi` has no suffix but is
  `prerelease: true`; the API flag is authoritative and `/releases/latest` excludes pre-releases.
- Import it presigned and unmodified (`preprocessed`/`presigned`, and
  `skip_preprocessed_apk_checks` because of the legacy packaging); never rebuild it. The README
  says "I'm pausing maintenance for the time being" and the last release is 2026-07-02, so the
  resolver is expected to stay at 13.7.0 for a long time; it fails closed if the asset name ever
  changes.

### 5. Security impact - a pre-granted app is the shell uid, permanently

- `SECURITY.md`: "Shizuku provides access to **ADB-level and/or root-level privileges**, so
  security issues may have a high impact." With the server as shell (uid 2000), an approved app
  reaches, through the binder wrapper, every call the shell uid may make: in the API submodule,
  `Service.java:136-137` `transactRemote` runs after `enforceCallingPermission("transactRemote")`,
  `:307-314` `newProcess` runs `Runtime.getRuntime().exec(cmd, env, dir)`, `:211-212`
  `setSystemProperty`. In root mode the same is uid 0.
- The approval is per uid, persists across reboots and has no expiry: `updateFlagsForUid`
  (`ShizukuService.java:405-445`) writes `FLAG_ALLOWED`/`FLAG_DENIED` and force-stops the
  packages; the server also pushes its binder to every installed package that requests the
  permission (`sendBinderToClient`, `:504-540`).
- Exposed with no permission: `BinderRequestReceiver` (`exported="true"`,
  `directBootAware="true"`, action `rikka.shizuku.intent.action.REQUEST_BINDER`,
  `AndroidManifest.xml:207-216`), `ManualStartReceiver` and `ManualStopReceiver`
  (`exported="true"`, actions `${applicationId}.START`/`.STOP`, `:227-243`). Any app can ask for
  the binder or start/stop the server; a transaction still needs API_V23.
  `ShizukuManagerProvider` is exported behind `INTERACT_ACROSS_USERS_FULL` (`:259-266`), a
  system-only permission.
- The manager requests `WRITE_SECURE_SETTINGS` (`AndroidManifest.xml:28-29`) and the server grants
  it to the manager at attach (`ShizukuService.java:274-275`). That lets the app toggle
  `adb_wifi_enabled` (`AdbStartWorker.kt:98,119`) and `ADB_ENABLED` (`AdbStarter.kt` `stopTcp`;
  `ShizukuStateMachine.kt` sets `ADB_ENABLED` to 0). TCP mode defaults to on
  (`ShizukuSettings.java:170-171`, `getBoolean(KEY_TCP_MODE, true)`), port 5555
  (`:178-180`), and runs `tcpip:5555`, so adbd listens on TCP; authentication stays adb-key
  based. These are fork additions, not upstream.
- Consequence for Astraloid: pre-granting API_V23 to Obtainium creates a permanent
  shell-equivalent path with no prompt. Obtainium downloads APKs from the internet, so an
  Obtainium compromise becomes a shell compromise at every boot. Keep the grant to
  `dev.imranr.obtainium` only, do not run the server as root, and leave the fork's ADB/TCP boot
  path unused (the init service bypasses it).
## API rate limit and download cache (2026-12-12, tk-e1dd9a)

`resolve-apps.sh` no longer asks the GitHub API unconditionally.

- **Token.** `GITHUB_TOKEN` (else `GH_TOKEN`) authenticates the API calls: higher quota. It reaches curl through a
  configuration file in the private work directory, never on a command line, and only for `api.github.com`
  URLs. `astraloid` forwards `GITHUB_TOKEN` into the build container by name when the host sets it, and the
  `rom` job sets it from the job token. A token with a space, a control character or a quote is refused.
- **Conditional requests.** The body and the `ETag` of every API answer are stored in `APPS_CACHE_DIR` (default
  `$XDG_CACHE_HOME/astraloid/apps`, else `$HOME/.cache/astraloid/apps`). The next request sends
  `If-None-Match`; a `304` reuses the stored body (the pin is identical) and costs no quota with a token.
- **Download cache.** `fetch-apps.sh` stores each verified download as `downloads/<sha256>` in the same
  directory and restores it, after verifying the digest again, instead of downloading. A damaged entry is
  downloaded again and replaced.

`tests/apps/test.sh` covers these on a stub `curl`: no header without a token, token not on the command line,
`GITHUB_TOKEN` over `GH_TOKEN`, a quote in the token, first run then 304, a changed ETag, an entry without its
ETag, a cache hit without a download, and a damaged cache entry. Not verified: a real GitHub API answer.


## Patch regeneration (2026-12-12, tk-b4a0ab)

CI run 48985349244 failed the ROM build after three hours: the last line of
`overlay/apps/sepolicy/domain-applist.patch` had no final newline, so
`git apply` called the patch corrupt and `scripts/lib.sh:183` stopped the
build. The patch is now the output of `git diff` on a real edit of the synced
`system/sepolicy/private/domain.te` (the same five `-mlstrustedsubject`
exemptions). `tests/apps/test.sh` applies it to
`tests/apps/fixtures/domain-te-neverallows.te`, an exact excerpt of the
upstream neverallow blocks (lines 1764-1883), rejects a copy without its final
newline, and runs `git apply --check` on the synced tree when
`${ASTRALOID_HOME:-$HOME/.cache/astraloid}/tree` exists. Proof: `git apply
--check` returns 0 on the synced tree, and `checkpolicy -M -c 30` compiles the
tree's generated `plat_sepolicy.conf` with the same five insertions (774.8K
.cil, rc 0).

## Shizuku (2026-12-12, tk-f9f972)

Shizuku is preinstalled and active without any user setup. The APK is the
thedjchi fork of Shizuku (upstream paused maintenance; this fork keeps the
server alive across reboots), redistributed unmodified under the Apache License
2.0 and installed as a privileged app under its own package id,
`moe.shizuku.privileged.api` (`overlay/apps/Android.bp`).

- **Resolution.** `apps.sources` declares `SHIZUKU_REPO=thedjchi/Shizuku`, the
  asset pattern `shizuku-{tag}.apk` and the license path; the release API
  digest is verified like the other apps, and no version is written in the
  repository.
- **Why the module name is the package id.** The fork's `ShizukuService` reads
  its own APK path, takes the parent directory name and strips it at the first
  `-` to derive the manager package; a module name that differs from the
  package id makes the server exit with `MANAGER_APP_NOT_FOUND`.
- **Packaging.** The upstream APK uses legacy packaging (compressed JNI
  libraries and dex), so `build/soong/scripts/check_prebuilt_presigned_apk.py`
  cannot pass: `skip_preprocessed_apk_checks: true` is the documented answer,
  and it is accepted only because the APK really carries those issues.
- **Server.** The init service `astraloid-shizuku.rc` declares a `disabled`, `late_start`
  service running `/system/bin/sh /system/bin/astraloid-shizuku` as `user
  shell`, `group shell`, `seclabel u:r:shell:s0`, started by `on
  property:sys.boot_completed=1`. The script execs `app_process` with
  `CLASSPATH=/system/priv-app/moe.shizuku.privileged.api/Shizuku.apk` and
  `-Dshizuku.library.path=/system/lib64`, class
  `rikka.shizuku.server.ShizukuService`, `--nice-name=shizuku_server`.
- **Native libraries.** A bare `app_process` namespace searches only
  `/system/lib64` and `/system_ext/lib64` (proven on the Thor), so the three
  libraries the server loads (`libadb.so`, `librish.so`, `libshizuku.so`) are
  extracted unchanged from the verified APK (`extract_native_libs`,
  `fetch-apps.sh`) and installed as `cc_prebuilt_library_shared` with
  `strip: { none: true }` and `compile_multilib: "64"`. Their `DT_SONAME` and
  `NEEDED` entries (`liblog`, `libm`, `libdl`, `libc`) are those of the APK.
- **Default grant.** `default-permissions-shizuku.xml` grants
  `moe.shizuku.manager.permission.API_V23` to `dev.imranr.obtainium` with
  `fixed="false"`. The platform applies default grants only when the stored
  fingerprint differs from `Build.VERSION.INCREMENTAL`, so the grant lands on
  the first boot of a flashed image (or after a fingerprint change).
- **Security consequence, deliberate and recorded.** Obtainium can run shell
  commands through the server without any prompt, at the shell user's
  privileges. The grant is scoped to that package, revocable in Obtainium's
  permissions (`fixed="false"`), and no other app receives it; the manager
  itself gets no grant.
- **Access.** The manager has no launcher icon: Launcher3's
  `filtered_components` hides
  `moe.shizuku.privileged.api/moe.shizuku.manager.MainActivity` through
  `overlay/branding/launcher/hide-shizuku.patch`, a `git diff` of the synced
  tree applied with the other launcher patches. Android Settings lists the tile
  `AstraloidShizukuTile` (`org.astraloid.shizukutile`, system_ext,
  platform-signed, an activity with `com.android.settings.action.EXTRA_SETTINGS`
  and category `com.android.settings.category.ia.homepage`); it opens the
  manager and finishes.
- **Licenses.** The fork's Apache-2.0 text is fetched and verified at build
  time; the Shizuku-API MIT text is committed (`Shizuku-API-LICENSE.txt`); a
  NOTICE explains what ships and how, including the upstream restriction on the
  Shizuku name and the package id. All three install under
  `/system/etc/licenses/shizuku/`.

Verified live on the Thor (2026-12-12): with the same files installed by hand
on the running image, `init.svc.astraloid-shizuku` is `running` after a cold
boot, the server process is `u:r:shell:s0` under uid `shell`, Obtainium holds
`moe.shizuku.manager.permission.API_V23` with `GRANTED_BY_DEFAULT`, and the
binder call reaches the server end to end.

Not verified: a ROM build containing this overlay, the Soong parse of the new
modules, the installed paths, the tile in Settings and the hidden component in
the launcher. `tests/shizuku/test.sh` covers the derivation and the patch on
the host.


## App-data exemption: public attribute (2026-12-12, tk-b4a0ab)

Correction of the two sections above ("Patch regeneration" and the security
compromise paragraph). ROM run 49000728453 failed at `plat_sepolicy.cil`:
`checkpolicy` refused the private policy naming `astraloid_applist`, a type of
the system_ext policy ("unknown type astraloid_applist"). The platform policy
can exempt a public attribute but cannot name that type.

`overlay/apps/sepolicy/domain-applist.patch` now declares
`astraloid_applist_trusted` in `system/sepolicy/public/attributes` and adds
`-astraloid_applist_trusted` to the five app-data neverallows of
`private/domain.te` and the three of `private/mlstrustedsubject.te`.
`overlay/sepolicy/astraloid_applist.te` attaches the attribute to
`astraloid_applist` only, so no other subject is affected; the class-wide
`-mlstrustedsubject` alternative is itself forbidden by
`private/mlstrustedsubject.te`. The relabel neverallow stays in force.
`scripts/lib.sh` restores `public/attributes` with the two private files
before a sync, and `tests/apps/test.sh` applies the patch to the three upstream
excerpts (`tests/apps/fixtures/public-attributes` is the block around
`attribute mlstrustedsubject;`).

Proof: `m -j12 plat_sepolicy.cil sepolicy.recovery` in the synced tree with the
patch applied returns 0; `bash tests/test.sh` returns 0; `scripts/lint.sh`
returns 0.


## Correction: the private policy route (2026-12-12, tk-b4a0ab)

The public-attribute section above is superseded by what a real ROM run showed.
ROM run 49014954662 (flow `2e7d997`) failed at `se_freeze_test`: "The
following public attributes were added: astraloid_applist_trusted ... You have
tried to change system/sepolicy/public after vendor API freeze". The frozen
level is 202604 (`system/sepolicy/Android.bp`:969-973), and
`build/soong/sepolicy_freeze.go`:58 compares `public/attributes` with
`prebuilts/api/202604`. Adding an attribute to the public API after the freeze
is refused, whatever the attribute is used for.

The patch now declares the domain in platform *private* policy instead:
`overlay/apps/sepolicy/domain-applist.patch` creates
`system/sepolicy/private/astraloid_applist.te` with the type,
`astraloid_applist_exec`, `init_daemon_domain`, the allows,
`typeattribute astraloid_applist mlstrustedsubject;`, `setfscreate` and
`setuid`/`setgid`. It adds the `private/file_contexts` lines and exempts the
type *by name* (`-astraloid_applist`) in the five neverallows of
`private/domain.te` and the three of `private/mlstrustedsubject.te`.
`public/attributes` is not touched, so the freeze test has nothing to compare.
`overlay/sepolicy/astraloid_applist.te` no longer exists: the type is declared
once, by the private patch, because a type belongs to exactly one policy.

Proof: the container build with the patch, `m -j12 plat_sepolicy.cil
sepolicy.recovery system_ext_sepolicy.cil se_freeze_test sepolicy_neverallows`
-> "build completed successfully (07:08)", `se_freeze_test` and "Checking
Neverallows" ran and passed; `bash tests/apps/test.sh` asserts the created
file, its file_contexts lines and the eight named exemptions, applies the patch
to `tests/apps/fixtures/private-file-contexts` and refuses a truncated copy;
`bash tests/test.sh` returns 0. The ROM run on flow `8e160ce` is the remaining
proof.

## File contexts test data (2026-12-13, tk-b4a0ab)

ROM run 49040989135 failed at `plat_file_contexts_data_test`:
`checkfc -t system/sepolicy/private/file_contexts
system/sepolicy/contexts/file_contexts_test_data` warned "No matches for
(/system_ext/bin/astraloid-applist, u:object_r:astraloid_applist_exec:s0)" and
the same for `astraloid-obtainium-prefs`, then "No test entries were found for
the contexts above. You may need to update
system/sepolicy/contexts/file_contexts_test_data". The patch added the two
lines to `private/file_contexts`, but the platform test data still lists no
entry for those paths.

`overlay/apps/sepolicy/domain-applist.patch` now adds both lines to
`contexts/file_contexts_test_data` as well, with the file's own column width
(the path padded to 66 columns). It stays the output of `git diff` on the
synced tree, so the hunk context is the real upstream text.
`tests/apps/test.sh` applies it to
`tests/apps/fixtures/file-contexts-test-data`, an exact excerpt of the
upstream lines 509-514, checks both entries, and, when the synced tree and its
`checkfc` exist, replays the platform check on a patched copy of the five
files the patch touches. `restore_appdata_neverallows` (`scripts/lib.sh`)
now restores `contexts/file_contexts_test_data` with the other files before a
sync, and the test proves the restore.

Proof: `checkfc -t` with the upstream test data and the patched
`private/file_contexts` returns 2 with exactly the two warnings of the ROM
run; with the patched test data it returns 0 and prints nothing. ROM run
pending.

## Aurora Store and Aurora Droid in the list (2026-12-14, tk-fc9de3)

`apps.sources` declares the two gitlab.com projects `AuroraOSS/AuroraStore` and
`AuroraOSS/auroradroid`; `fetch-apps.sh` writes `apps/com.aurora.store.json` and
`apps/com.aurora.adroid.json` with `scripts/list-entry.py` (category `Utilities`). Nothing of
Aurora is downloaded at build time or shipped.

- **Source.** GitLab releases, not F-Droid: the APK is an upload linked from the release text,
  which Obtainium's `lib/app_sources/gitlab.dart` reads. F-Droid's suggested version of the
  Store was 4.8.4 (code 76) while GitLab had 4.8.5.
- **Filter.** A Store release holds `AuroraStore-<v>.apk`, `-hw-` and `-preload-`; the entry
  keeps the first.
- **Integrity.** gitlab.com publishes no digest: nothing is verified beyond HTTPS at first
  install, and Android checks the signature on updates.
- **Not added.** AuroraServices (last release 1.1.1, 2021): a privileged installer.

Verified on console 156ea02 (Obtainium 1.7.5), the two JSON files pushed by `adb` into
`app_data`: both listed under Utilities, Store 4.8.5 and Droid 2.0.1 resolved and installed
with Obtainium as installer. The two apps were then uninstalled and the "unknown apps"
permission reset. Not verified: ROM build, seeding by `astraloid-applist` on first boot.

## Installs through Shizuku (2026-12-14, tk-fc9de3)

Supersedes "keeps its default installer" above (written before the Shizuku service, tk-f9f972).
`obtainium-prefs.xml` now sets `flutter.installMethod=shizuku` and
`flutter.shizukuPretendToBeGooglePlay=true` (keys read in `lib/providers/settings_provider.dart`
of Obtainium 1.7.5). Existing keys win: a console where the user chose an installer keeps it.

Security compromise: Obtainium installs and updates without a system confirmation, with the
shell identity of the Shizuku server. If that server is not running, installs fail in this mode.

**Play identity is not recorded without the Play Store.** `PackageInstallerService.java` resets a
requested installer package that is not installed ("Requested installer package is invalid, reset
it"). On the console, without Google apps, the installer of record is empty, also with
`pm install -i com.android.vending`. The preference takes effect only once
`com.android.vending` is installed (not tested).

Verified on console 156ea02: the XML merged by `astraloid-obtainium-prefs` run by hand as root,
then Aurora Store installed from Obtainium with no system dialog, the "unknown apps" permission
at its default, initiating package `com.android.shell`. Not verified: ROM build, first boot.

## microG in the list, optional (2026-12-14, tk-fc9de3)

`apps.sources` declares two entries from the `microg/GmsCore` GitHub releases:
`com.google.android.gms` (microG Services) and `com.android.vending` (microG Companion),
official builds (not `-hw`). Nothing is preinstalled, downloaded at build time or shipped.

- **Conflict.** Do not install them on a console where Google apps were added by hand: same
  package ids. Each entry carries that note in Obtainium.
- **Signature spoofing** is built into LineageOS (`MicrogUtils`), no patch here. It applies only
  on debuggable builds (the default `userdebug`) to APKs signed with the microG key: a `user`
  build would not spoof.
- **Companion version.** Its version name (0.3.18.40226) never matches the release tag
  (v0.3.18.252432): compared, Obtainium offers the same update for ever. The entry sets
  `versionDetection` off (`MICROG_COMPANION_TRACK=release`).
- **Installer identity.** With the Companion installed, `com.android.vending` exists, so Android
  keeps the Play identity Obtainium requests. This supersedes, for that case, "Play identity is
  not recorded" above. Removing the Companion empties the installer of record again.

Verified on console 156ea02 (Obtainium 1.7.5, JSON pushed by `adb`): both entries resolve and
install through Shizuku without a system dialog; the microG self-check ticks signature spoofing
and both signatures; microG Services and Aurora Store then show installer `com.android.vending`;
the Companion shows no pending update. All test apps were uninstalled. Not verified: Google
account sign-in, push messaging, any app relying on microG, the ROM build, first-boot seeding.
## Two domains for the Obtainium helpers (tk-45ac63)

Correction of the sections above ("App-data exemption", "Correction: the
private policy route" and the two privileges tables). The build patch now
declares a second platform private domain, `astraloid_obtainium_prefs`, with
its own `astraloid_obtainium_prefs_exec`, in
`system/sepolicy/private/astraloid_obtainium_prefs.te`, for the preferences
helper only. The eight app-data neverallow exemptions name that type and still
that one only; the app-list domain (`astraloid_applist`) keeps no
`app_data_file` write, no `setfscreate`, no identity drop and no
`mlstrustedsubject`. The union of the two allow sets is the allow set of the
old single domain, and `contexts/file_contexts_test_data` labels the prefs
binary with its own exec type. `restore_appdata_neverallows`
(`scripts/lib.sh`) removes both created policy files before a sync, and
`tests/apps/test.sh` asserts both files, both exec-type labelings and the
unchanged exemption count. In the privileges table of the preferences helper,
the `self:process setfscreate` row is carried by
`astraloid_obtainium_prefs` from this correction on.
