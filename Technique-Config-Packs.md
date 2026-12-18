# Config packs (tk-98547f, tk-99f2e6)

A config pack is a zip published as an asset of a GitHub release in a mirror
repository. The ROM resolves the latest release at runtime, requires the
SHA-256 that release publishes, verifies the download, and offers the pack's
files to the user. Nothing is baked into the image for a pack: no app is added,
no setting is hardcoded, and the ROM ships only Thor Assistant and the list of
mirror repositories.

Owner contract (2026-12-14): last-release detection, SHA-256 required, verified
download, a manifest inside the zip (app package, files, destination paths,
pack version), shared storage only in v1, atomic writes, a per-file applied
digest, optional auto-apply after an install and when a newer pack appears.

## Detection by package id (tk-99f2e6, supersedes the per-pack sources line below)

Owner 2026-12-15: no pack is listed in the ROM; the zip is named by the Android
package id. A pack is a release asset named `<package id>.zip`, detected for
every installed app, and `config-packs.sources` holds only the mirror
repositories, one `<owner/repo>` per line (no pack id, asset name, URL or
version). Thor Assistant reads `https://api.github.com/repos/<owner/repo>/releases`
(newest first, drafts and prereleases skipped), lists the assets and keeps every
asset whose name is a package id plus `.zip` (`PackClient.packageOf`); any other
asset is ignored. Only a package that is installed (`PackageManager`,
`QUERY_ALL_PACKAGES`) is offered; an uninstalled app is ignored. For each
package the newest release holding its asset provides it, so a release that
updates one pack does not hide the others. A new install (`LauncherApps`
callback) or a newer release re-checks. If two mirrors hold the same package,
the first one listed wins. `pack.json` `pack` and `app` must both equal the
package id the zip is named after (`com.aurora.store.zip` holds
`"pack": "com.aurora.store"`); any other value is refused. The SHA-256 rule,
the verified download, the three-way merge, the atomic writes and the v1
shared-storage limit are unchanged. Where the sections below still show the
`<id> <owner/repo> <asset-pattern>` line, `releases/latest` or a pack id such as
`aurora-shizuku`, this section wins.

## Sources

`overlay/apps/config-packs.sources` is installed at
`/product/etc/astraloid/config-packs.sources` (module `config-packs-sources`).
One line per pack:

    <id> <owner/repo> <asset-pattern>

`{tag}` and `{id}` in the pattern are replaced when the release is read. Nothing
else lives in the code: no repository, no URL, no version. Thor Assistant reads
`https://api.github.com/repos/<owner/repo>/releases/latest`, selects the asset
named by the pattern, and requires a digest: the `digest` field the API
publishes (`sha256:<hex>`), or a `<asset>.sha256` / `SHA256SUMS` asset of the
same release. A release that publishes neither is refused, as
`resolve-apps.sh` does at build time.

## The zip

    pack.json
    files/<anything the manifest declares>

`pack.json`:

    {
      "format": 1,
      "pack": "aurora-shizuku",
      "version": "1.3.0",
      "app": "com.aurora.store",
      "files": [
        { "source": "files/shizuku.json",
          "dest": "Android/data/com.aurora.store/files/settings.json" },
        { "source": "files/notes.txt", "dest": "Documents/aurora-notes.txt" }
      ]
    }

Rules the reader enforces (`PackManifest`, `PackArchive`):

- `format` is 1; `pack` matches the id of the sources line; `version` is a
  version string; `app` is a package name.
- A `source` sits under `files/`; a `dest` is relative, with no `..`, no
  backslash, no empty segment and no leading slash. `Android/data/<pkg>` may
  only name the pack's own `app`.
- No two files share a source or a destination. At most 128 files.
- The zip holds `pack.json` and exactly the declared sources: an undeclared
  entry is refused, a declared one missing is refused. Entries are at most
  4 MiB, the whole pack 32 MiB; every file is UTF-8 text (a NUL or an invalid
  byte refuses the pack).

## Where it writes

v1 writes shared storage only: `/storage/emulated/0` and the `Android/data`
directories there. Each destination is resolved and its parent canonicalised,
so a symlink placed inside the shared storage cannot carry a write outside it
(`PackStore.resolve`). A file is written beside its target and renamed over it
(`ATOMIC_MOVE`), so a failure leaves the previous file intact
(`PackStore.write`). The SHA-256 applied per file is recorded in
`<files>/config-packs/applied.tsv`.

**Out of scope in v1 ("out of scope" also appears in the UI):** an app's private `/data/data` configuration. Writing
there needs a privileged helper running at the app's UID with its MLS
categories (the `astraloid-applist` / `obtainium-prefs` pattern) and is a
separate change.

## Auto-apply

`ConfigPacks` registers a `LauncherApps` callback: a pack whose `app` is the
installed package is checked again right after the install. On start it also
checks every source, and a release tag newer than the one last seen
(`seen.tsv`) is offered again.

A pack applies itself with no question only when nothing conflicts: every
target file is absent, or identical to the pack. A file whose settings do not
exist yet has nothing to keep, so it is written silently. Any file that exists
with different content makes the pack wait for the user. The auto-apply switch
of the screen (`getConfigPackAuto`) covers the absent-file case only; a
conflict always asks.

## The conflict screen

The Packs tab lists the sources and their states. Opening one shows each file
inline, on the normal themed text:

- a line the pack would remove or replace sits on the red block
  (`--pack-del`);
- a line the pack would add sits on the green block (`--pack-add`);
- unchanged lines are plain.

Tapping the red block keeps the current lines, tapping the green block takes
the pack's lines, per hunk. Before any tap the current side is kept: the
default is deny. The two icon-only buttons at the top right apply all or deny
all. There is no plain-text patch view and no side-by-side view, as the owner
asked. No colour is written in the component: the two tokens are declared in
`index.css` for the light and the dark theme.

The diff is a line LCS (`PackDiff`); above a million cells a file is shown as
one hunk instead of a diff. A merge keeps, for every hunk, the current side
unless it was accepted, and rebuilds the file byte for byte, trailing newline
included.

## i18n

`ui/src/lib/i18n.ts` holds one dictionary per language (French and English),
selected from `getLanguage()` (the device locale). French accented characters
use `\uXXXX` escapes: the repository guard refuses accented characters in
tracked files.

Superseded on 2026-12-18 (tk-fe6926): the owner ordered every Android locale. `i18n.ts` now holds the
English source only, and `ui/src/lib/locales/<tag>.json` carries one file per Android locale (80
tags), chosen from `navigator.language` by `ui/src/lib/locale.ts`. `tests/i18n/test.sh` checks the
key sets. See "Translations: every Android locale" in [[branding]].

Correction 2026-12-18 (same ticket): the 80 files are one per UI language tag and serve the 150
Android locales of the framework set; an `en-*` locale reads the English source.

## The loader never ends the app (tk-99f2e6)

Console proof (ROM 3d022dc): an SELinux denial of `udp_socket create` made
`HttpsTransport.get` throw a `SecurityException` on the loader thread, and the
uncaught exception killed Thor Assistant at start. Now `PackClient` turns any
unchecked transport failure into a refused pack (`Invalid`), `ConfigPacks.loadAll`
and `load` catch `RuntimeException` per mirror and per pack (state `error`, the
message shown and logged), the executor task `runLoad` catches everything and always
clears the loading flag, and `apply` and `deny` do the same. `PackClientTest`
drives a transport that throws `SecurityException`. The denial itself is fixed in
the sepolicy by another ticket; this only guarantees that a failing network cannot
end the app.

## Checks

`tests/assistant/test.sh` compiles the classes on the host and runs
`tests/assistant/PackManifestTest.java`, `PackDiffTest.java`,
`PackArchiveTest.java`, `PackStoreTest.java` and `PackClientTest.java`: the JSON
strictness, every manifest refusal, the archive limits, the traversal and
symlink refusals, the atomic write, the default-deny merge, the last-release
parsing, the required digest, the checksum-asset fallback and the
digest mismatch. It also checks the sources file, the UI contract (inline
blocks, icon-only buttons, theme tokens, French dictionary) and this page. The
three-way merge is covered by `tests/assistant/PackMergeTest.java` and
`PackApplyTest.java`: a user line kept, a pack change applied beside it, a pack
block colliding with a user block deferred and recorded in the next base, a
large file merged line by line, and a file past the alignment bound reported
`large` without being written.

`tests/apps/test.sh` checks that `config-packs.sources` is installed by the
product fragment and parses.

## Packs tab layout (tk-e94ce2, owner 2026-12-15)

Supersedes the "i18n" section above and the list screen described in the sections before it:
the tab is English only (no French dictionary, no `getLanguage()`), and the list is one compact
row per app.

- Header row: title "Configurations Pack" on the left, the "Auto" pill (download icon) and the
  round refresh button on the right. Sizes are the ones of the other tabs: `text-sm`/`text-xs`,
  `Button size="sm"` (h-7) and `icon-sm`, rows `h-9`, `p-2` padding. No intro text, no
  description paragraph.
- Row: app icon (`PackageManager.getApplicationIcon`, 64 px PNG as base64 in `getConfigPacks()`;
  a letter tile when it cannot be read), app name (`loadLabel`) and one action icon.
  Downloaded (linked) packs sit on top with the unlink icon and an accent row colour; the others
  show the download icon. State is shown by colour and icon; an error is a short text on the row
  only when it happens; a linked pack waiting for review carries a "Review" badge.
- Taps: a pack not downloaded is downloaded alone (`downloadConfigPack(id)`), merged with the
  three-way merge and linked. A linked row unlinks it from auto update
  (`unlinkConfigPack(id)`; the files stay as applied). A linked row with a pending merge opens the
  conflict screen, which is unchanged.
- "Auto" (`setConfigPackAuto`) is the auto update of the packs the user already downloaded. A
  release is read for every detected app, but only a linked pack is fetched: no new pack is ever
  downloaded by Auto, by refresh or by an app install. Refresh re-reads the releases.
- Colours: `getSystemPalette()` hands the Material You tones (`system_accent1`,
  `system_neutral1`, `system_neutral2`) to the tab, which turns them into CSS variables
  scoped on the tab; the theme tokens of `index.css` are the fallback. Sizes and placement do not
  depend on them. A native Android-views rewrite of the whole UI is a separate ticket (tk-d199c4).
- `tests/assistant/test.sh` fails on a non-ASCII character or a French word in a string of the
  packs UI, and on a French dictionary or a language switch.

Verified: `bash tests/assistant/test.sh` red against the old tree and green on this one;
the guard fails on a French word and on an accented character put in the view. Soong build of
`ThorAssistant` and `deploy-module.sh` on console 156ea02: build succeeded, the app restarted, no
crash in logcat. Layout rendered by headless Chromium at 1240x1080 with a fixture bridge and a
fixture palette. Not verified on the console: the tab itself (no pack release exists, and the
panel was not opened because the owner is testing), the real icons and the real system colours.

## Unverified

- No Soong build of the changed Thor Assistant was run here. The Java sources
  compile with the tree's javac against `framework.jar`, the public and system
  SDK jars and the generated `thor.input` stub; the UI builds as a single
  bundle and passes prettier and oxlint.
- The screen was not seen on a console: the tap targets, the two colours and
  the French labels are unverified on the device.
- A real pack release does not exist yet: the first one has to be published in
  the mirror repository with its SHA-256 for the flow to run end to end.


## Three-way merge, without a per-line choice (owner correction 2026-12-14)

The owner replaced the inline red/green per-hunk choice described above with a
three-way merge: a config pack must be updatable forever without ever touching
a line the user changed, and no question is asked. This section is the current
design; the "conflict screen" section above records the previous revision.

Every destination is merged from three versions (`PackMerge`):

- **base snapshot**: the exact bytes the previous pack applied, kept at
  `<files>/config-packs/base/<pack>/<dest>` and checked against the SHA-256 of
  `applied.tsv` before it is trusted; a snapshot that does not match refuses
  the pack instead of merging against unknown content. What is stored is the
  previous base with only the pack changes that were actually applied, so a
  region a user block covered keeps its old lines.
- **ours**: what is on disk now.
- **theirs**: the new pack.

The rule is per line, not per hunk. Base is aligned with each side (line LCS,
one block above a million cells) and the lines a side changed or removed form
blocks. A block of **ours** that differs from base is a USER block: it is
emitted whole and every pack block overlapping it is dropped, so the pack
change that collided is left for a later pack and never written over the user
line. Every other region takes **theirs**, lines the pack added included. Where
both sides only insert at the same place, the user's lines come first and the
pack's additions follow.

Correction (2026-12-14, tk-98547f): the alignment is now exact in linear memory
(Hirschberg's divide and conquer), so the "one block above a million cells"
limit stated above is superseded: a file of a few thousand lines is merged line
by line. A file past the alignment bound (16M cells, base lines x side lines) is
left alone and reported `large`, with its previous base snapshot kept so a later
pack can try again. The old sentence stays above, as the keep-every-line rule
requires.

An insertion of one side anchored inside a block of the other side is emitted
after that block: a line the user added between two lines the pack rewrites
survives, and a pack line added between two lines the user rewrote is applied.
Neither side loses a line to the other.

Per-file decisions (`PackApply.plan`, `PackApply.removal`), all reported, none
asked:

| Situation | Result |
| --- | --- |
| absent on disk, no base snapshot | `create`: the whole file is written |
| on disk, byte-identical to the pack | `unchanged` |
| no base snapshot, differs from the pack | `skip`: left alone and reported |
| base snapshot present, the user deleted the file | `keep`: never recreated |
| base snapshot present, the merge changes the file | `update`: merged bytes written |
| dropped by the pack, still equals base | `delete` |
| dropped by the pack, the user changed it | `keep` |
| dropped by the pack, already absent | `gone`: only the state row goes |
| base snapshot present, past the alignment bound | `large`: left alone and reported |

A written file becomes the next base snapshot, with its digest recorded: the
previous base with only the pack changes that were applied. A pack change
deferred by a collision is therefore still offered by a later pack, instead of
being taken for a line the user deleted.
Auto-apply is now safe by construction and on by default: the merge cannot
overwrite a user line. A package install re-adopts the pack of that app even at
an unchanged tag (`apps.tsv` remembers the package), and a newer release is
adopted on every check.

The screen is a read-only report: per file its destination, what happened
(`create`, `update`, `unchanged`, `skip`, `keep`, `delete`, `gone`) and the
counts of lines kept, updated and added, in the theme tokens `--pack-del` and
`--pack-add` on the normal text. The two icon-only buttons apply all or deny
all of the pack; there is no per-line prompt.

`tests/assistant/PackMergeTest.java` and `PackApplyTest.java` cover the merge
on the host: unchanged, user-edited, added, removed, both sides inserting, a
per-line change beside a user line, CRLF bytes, and every decision of the
table, a user insertion inside a pack block, a pack insertion inside a user
block, and the next base of a deferred and of an applied region. `PackStoreTest.java` covers the base snapshot read back, its digest
check, the recorded app and the removal of a dropped destination. The two new
tests were written first: before `PackMerge` and `PackApply` existed they
failed to compile on the host (red), then passed against the implementation
(green), and one of them caught a lost user block when a pack block covered it.

## The mirror repository (tk-ed65bb)

The mirror named by `config-packs.sources` is a repository of its own,
`AstralEmu/Astraloid-config-packs`; the ROM names it and nothing else. Its source layout is one
directory per package:

- `packs/<package id>/pack.json` plus `files/`. The directory name, `pack` and `app` are
  the same package id, so the release asset is `<package id>.zip`.
- `scripts/validate.py <packs-dir> [<id> ...]` applies the rules of `PackManifest` and
  `PackArchive` to the working tree: the directory name, the exact field set, source and
  destination paths, duplicates, symlinks, NUL bytes, invalid UTF-8, 4 MiB per file and 32 MiB per
  pack. `scripts/build.py` validates again, then writes `<package id>.zip` with `pack.json`
  at the root and no directory entries, beside its `<package id>.zip.sha256`; fixed timestamps
  keep the digest of an unchanged pack.
- `.github/workflows/release.yml` (push to `main` or a `v*` tag) runs the tests and the
  validator, builds every pack and uploads all zips and checksums to a release. The tag is the
  pushed tag, else `vYYYY.MM.DD-<run number>` (UTC date and workflow run number), which
  `PackClient.newer` reads as newer than the previous run. `contents: write` is on the release
  job only; `.github/workflows/validate.yml` (pull requests) is read-only and uses no secret.
- The shipped example is `packs/dev.imranr.obtainium/`, version `0.0.0-example`: a pack of the
  preinstalled Obtainium whose only file adds the sample app entry `{"id": "org.example.app"}`
  used by `tests/apps/test.sh`. It is a placeholder and must be replaced or removed once the real
  pack of that app exists.
- `tests/test.sh` runs the Python tests and `tests/run.sh`: the red path (an invalid pack is
  refused by the validator and by the builder) and the green path (a valid pack builds a
  reproducible zip whose checksum verifies).
- The owner creates the repository, its description and its topics with the commands written in
  `REPO-SETTINGS.txt`; the first push to `main` publishes the example pack.

Unverified: the workflows have not run on GitHub, no repository or release exists yet, and Thor
Assistant has not downloaded a pack from it (there is no release to test against).

## Touch targets of the Packs tab (tk-22c751, 2026-12-15)

Supersedes the size sentence of "Packs tab layout": the tab was unusable on the
bottom panel. The owner measured a refresh button of about 0.4 cm on a 7.5 cm
wide panel and could not press it.

The panel is 1240 x 1080 px at density 320 (scale 2.0), so 1 px is 0.06 mm and
1 dp is 0.12 mm; the WebView runs at that scale. The shadcn "sm" and "icon-sm"
sizes are 28 dp, i.e. 3.4 mm, which is what the first version used.

| Control | Before | After | On the panel |
| --- | --- | --- | --- |
| Refresh (round) | 28 dp | 64 dp (`size-16`) | 7.4 mm measured |
| Auto (pill) | 28 dp high | 64 dp high (`h-16`) | about 7.7 mm |
| Pack row | 36 dp (`h-9`) | 72 dp (`h-18`) | about 8.7 mm |
| Apply-all / deny-all, close | 28 dp | 64 dp | about 7.7 mm |
| Title, row label | text-sm (14) | text-2xl / text-lg | - |

No control of the tab uses `icon-sm` any more. `tests/assistant/test.sh`
asserts the three classes and the absence of the 28 dp and 36 dp ones.

Proof: Soong build of `ThorAssistant`, `scripts/deploy-module.sh` on console
156ea02 and `screencap` of display 1, measured with PIL (circle bounding box
122 x 124 px = 7.4 mm against 56 x 56 px = 3.4 mm before). `bash tests/test.sh`,
`bash scripts/lint.sh` and `bash tests/assistant/test.sh` pass.
Not verified: a real pack row (no pack release exists), the detail screen with
real files.

## The Android Settings look on every tab (tk-ac3a01, 2026-12-15)

Supersedes the tone-based colours and the 64/72 dp Packs controls of the two sections above: the
owner compared every tab with Settings on the same console and rejected both, so the whole
assistant UI (the three tabs of the bottom panel and the mapping overlay of the top panel) now
draws with the Material 3 roles the platform resolves.

- Colours: `ThorJsBridge.getSystemPalette()` returns the resolved framework colours (not the
  reference tones) as `--sys-<role>-light` / `--sys-<role>-dark`; `ui/src/index.css` binds the
  shadcn and drawing tokens to them at the document root, so every screen follows the light/dark
  class the app already toggles. The window is `surface_container`, a list card or a tile
  `surface_bright`, a menu `surface_container_high`, a separator `outline_variant`, the text
  `on_surface` / `on_surface_variant`, a filled control `primary` on `on_primary`. No hex and no
  `hsl()` literal is left in `App.tsx`, `components/mapping-keys.tsx`,
  `components/config-packs.tsx` or `index.css`; the controller glyphs, the keyboard keys, the
  rings and the pack diff lines are tokens too (`--glyph-nintendo`, `--kb-key`, `--chart-cpu`,
  `--pack-add`/`--pack-del`).
- Sizes: 48 dp for every button and icon button (6 mm), 56 dp for a list row, 24 dp for an icon
  inside a button, 20 dp for a row action, 32 dp for an app tile; nothing below 48 dp. The
  keyboard drawing keeps 19 columns inside the 928 dp popup (40 dp wide, 48 dp tall keys) and
  every drawing is fitted to its box instead of being clipped (`FitBox` in `App.tsx`).
- Typography: the system face (Roboto through `system-ui`); a group header is 14 sp medium
  `on_surface_variant`, a screen title 22 sp, a list row title 16 sp, like Settings.
- Tests: `tests/assistant/test.sh` asserts the role mapping in `index.css`, the absence of a
  colour literal in the three UI sources and in `index.css`, the 48/56 dp sizes on every tab,
  the 24 dp tab icons, the 48 dp slider, the fitted drawings and the platform typography; the
  English-only rule of the Packs tab is unchanged.

Measured on console 156ea02 (ROM 3d022dc, density 320), one screencap per panel: bottom panel
1240 x 1080, 1 px = 0.0605 mm; top panel 1920 x 1080, 1 px = 0.0688 mm.

| Control | Pixels | mm | dp |
| --- | --- | --- | --- |
| Auto pill (Packs) | 187 x 92 | 11.31 x 5.57 | 93.5 x 46 |
| Refresh button (Packs) | 92 x 92 | 5.57 x 5.57 | 46 x 46 |
| Mapping editor tab pill and save control | 92 high | 6.3 | 46 |
| Settings list row (top panel, for scale) | 150 | 9.1 | 75 |

Sampled colours on the bottom panel: window `#19191f`, which is
`system_surface_container_dark` (`cmd overlay lookup android
android:color/system_surface_container_dark` -> `#ff19191f`), the same colour Settings shows;
the selected tab indicator and the filled buttons `#c4c2ea` (the primary role, sampled one to
four units below the platform value because of the panel colour transform).

Proof: branch `feature/tk-ac3a01-android-style`, commit `dcb9b4d`; `npm run build` (tsc and
vite) clean, `bash tests/assistant/test.sh`, `bash tests/test.sh`, `bash scripts/lint.sh` and
`bash scripts/gate-node.sh` rc0; `./astraloid module ThorAssistant` and
`bash scripts/deploy-module.sh ThorAssistant` on the console, then every tab opened and
captured. Not proven: a real pack list (the pack source repository does not exist yet, so the
Packs tab shows its error row only).

### Settings measured on the same panel (2026-12-15 23:35Z, tk-ac3a01)

Supersedes the scale comparison above: that table held Settings measured on the top panel against
the assistant on the bottom panel, which mixes two physical scales (1 px = 0.0688 mm there,
0.0605 mm here). Settings was opened on the bottom panel itself for this pass
(`adb shell am start --display 1 -n com.android.settings/.Settings`, console 156ea02, density 320,
display 4630946482288158084), so the two pictures share one scale: 1 px = 0.0605 mm, 1 dp = 0.121 mm,
48 dp = 96 px = 5.81 mm.

| Fact | Settings, display 1 | Thor Assistant, display 1 |
| --- | --- | --- |
| Window colour | `#19191f` (`system_surface_container_dark`) | `#19191f`, same pixel value |
| List card / tile colour | `#2c2b34` (`system_surface_bright_dark`) | `#2c2b34` |
| Card corner radius | 40 px = 20 dp | 20 dp (`--radius: 1.25rem`) |
| Two-line list row | 150 px = 9.07 mm (75 dp) | not used: one-line rows |
| One-line row (Packs) | n/a | 112 px = 6.78 mm (56 dp) |
| Filled button (Auto pill) | - | 92 px = 5.57 mm (46 dp at the sampled column, 48 dp box) |
| Tab bar | - | 96 px = 5.81 mm (48 dp) |
| Mapping editor pill (top panel) | - | 96 px = 6.60 mm (48 dp) |

The 6 mm the owner measured on Settings is its 40 dp filled button inside the 48 dp touch target;
the panel's own 48 dp is 5.81 mm, which is what the assistant now draws.

Proof: branch `feature/tk-ac3a01-android-style`, commit `dcb9b4d`; `./astraloid module ThorAssistant`
and `bash scripts/deploy-module.sh ThorAssistant` from the ticket worktree, then Hardware & Games,
Screen & Quick, Packs, the mapping editor (Touch, Keybind) captured; `python3 -I` with Pillow on the
PNGs for every number above. Not proven: the light theme on the panel (the ROM setting was left
untouched, `cmd uimode night` not queried), and a real pack list (no pack release exists).

### Touch targets measured on the live bundle (2026-12-16 00:00Z, tk-ac3a01)

Corrects the table above on one point: 92 px is the visible fill of a bordered button, not the
box that the touch target uses. `ui/src/components/ui/button.tsx` builds every button with
`border border-transparent bg-clip-padding` on an `h-12` box, so the primary fill of the Packs
Auto pill and of the round refresh button measures 92 px while the control measures 96 px.
Measured on console 156ea02, display 1, one capture (`adb exec-out screencap -p -d
4630946482288158084`, `python3 -I` with Pillow; 1 px = 0.0605 mm):

| Control | Pixels | mm | dp |
| --- | --- | --- | --- |
| Outline button "No app detected" | 816..911 = 96 | 5.81 | 48 |
| Outline pill "120Hz" | 984..1079 = 96 | 5.81 | 48 |
| Filled toggle "Normal" (no border) | 984..1079 = 96 | 5.81 | 48 |
| Auto pill, fill / box | 92 / 96 | 5.57 / 5.81 | 46 / 48 |
| Refresh button, fill / box | 92 / 96 | 5.57 / 5.81 | 46 / 48 |

No control falls below 48 dp once the transparent border is counted; the 46 dp values are the
fill only. The colours were re-checked against the same capture and the platform roles
(`cmd overlay lookup android android:color/<role>_dark`): window `#19191f` =
`system_surface_container_dark`, error row `#24242a` = `system_surface_bright_dark`
`#ff2c2b34` under the 60 percent opacity of a disabled row, primary fill `#c4c2ea` against
`#ffc5c2ee`, divider `#48474f` = `system_outline_variant_dark`.

The deployed APK was proven to hold the committed source rather than an earlier build: the
`assets/assistant.html` pulled from `/system_ext/priv-app/ThorAssistant/ThorAssistant.apk`
hashes to `4d3e0f44b868ae4f4fc203e0045d2675`, the same file a fresh `npm run build` of commit
`dcb9b4d` produces, although the Soong APK file predates that commit by 15 minutes.

Known and left to the owner: in the mapping editor the pad glyph row is `overflow-x-auto` with
`marginRight: 64` (`App.tsx:1286-1289`); at 48 dp the seventeen glyphs are wider than the row,
so the last one (D right) sits past the cut and needs a swipe. It is a scrolling row by design,
not a size or colour defect.

The mapping overlay of the top panel was reopened in the same pass and follows the same roles:
the Keybind view draws its key caps from `--kb-key` / `--kb-key-border` / `--kb-key-text`, its
selected tab pill and checkbox from the primary role, and the Mouse view its drawing and slider
from the outline and primary roles; the window of both is `surface_container`. The error line of
a Packs row samples `#95535d`, which is `system_error_dark` `#fff97386` under the 60 percent
opacity of a disabled row (0.6 x 249 + 0.4 x 25 = 149, 0.6 x 134 + 0.4 x 31 = 93).

### The light half of the roles, proven on the console (2026-12-16 00:46Z, tk-ac3a01)

The light theme was the one item the pass above left unproven. Closed here without touching the
ROM setting: the app's own Theme control (Screen & Quick) was set to Light, the panel captured,
then set back to Dark. Sampled with Pillow on `adb exec-out screencap -p -d
4630946482288158084` and compared with `adb shell cmd overlay lookup android
android:color/<role>_light`:

| Sample | Assistant, light | Platform role |
| --- | --- | --- |
| Window | `#efecf5` | `system_surface_container_light` `#fff0ecf6` |
| Card / tile | `#fbf8fe` | `system_surface_bright_light` `#fffcf8fe` |
| Selected pill | `#e2e0f7` | `system_secondary_container_light` `#ffe3e0f9` |
| Body text | `#32313a` | `system_on_surface_light` `#ff32313b` |
| Outline | `#b2b0bb` | `system_outline_variant_light` `#ffb3b0bc` |

Every sample sits one to two units under the platform value, the same panel colour transform
already recorded for the dark pass. Sizes do not change with the theme: the Focus Lock pill box
is 96 px = 5.81 mm (48 dp) and the Theme pill box is the same.

The mapping overlay of the top panel follows the same mode at creation: with `cmd uimode night`
= yes, a fresh `hide` then `show` gives a window of `#1f1f25` (`system_surface_container_high_dark`
`#ff1f1f26`, the popover role) and its tab pills measure 96 px = 6.60 mm (48 dp; the top panel is
1920 px over 132 mm, 1 px = 0.0688 mm).

Transient to know about: the Theme control writes UiModeManager (`setNightMode`), so setting
the app to Light also puts the platform in light mode until it is set back. It was set back to
Dark (MODE_NIGHT_YES, the value it held before the pass) right after the capture.

## Keyboard drawing against the mapping popup (2026-12-16, tk-ac3a01)

The mapping popup of the top panel offers 926 x 240 dp (window box x 34..1885 px of 1920, the
panel is 1920 px over 132 mm at density 320, 1 px = 0.0688 mm). The 104-key drawing is 966 x 312 dp
at a 48 dp column and a 48 dp row, so a drawing at its natural size runs past both edges: the
package/tab row loses its first line at the top and the palette row is cut at the bottom, and
PrtSc, ScrLk and the numpad need a sideways scroll. Measured on console 156ea02 with Pillow on
`adb exec-out screencap -p -d 4630946441858561667`.

Two directions were tried on the same tree and both are recorded here because they trade one
requirement for another:

| Direction | Result measured | Cost |
| --- | --- | --- |
| Fitted to the popup (FitBox), 40 dp columns, 48 dp rows | whole keyboard, checkbox and palette visible, key box 96 px = 48 dp = 6.60 mm, every label whole | the fitted scale makes a key narrower than 40 dp on screen |
| Natural size in a scroller, 48 dp columns | key box 96 px = 6.60 mm, no scaling at all | the popup scrolls on both axes and the palette row leaves the screen |

Open: one direction per owner decision. `tests/assistant/test.sh` currently asserts the scroller
form (`const UNIT = 48`, `overflow-x-auto` on the keyboard container, no `FitBox` around it), and
the guard refuses any other agent a rewrite of that block, so the fitted form cannot be encoded
until the owner or the session that wrote it changes the assertion.

### Delivered form (2026-12-16 01:03Z, commit a881e9b)

The scroller form is kept, and the vertical half of the problem it carried is fixed instead of
accepted: the popup no longer runs past the panel edges.

- The popup is anchored `top-14 bottom-4` (56 css px below the status bar), its content gaps are
  6 css px, and its own scroll area is `max-h-full`. Before that it grew from the bottom up to
  98 vh and the clock and battery drew over the save button.
- The bound-keys list is rendered only when a binding exists. It was a fixed 48 dp row plus an
  8 dp spacer, empty on a fresh layout, that pushed the palette row off the panel.
- The keyboard keeps 48 x 48 dp keys with a 2 css px row gap (`KBD_HEIGHT` 298 px): every row,
  the anti-cheat checkbox row and the palette are on screen at once.

Measured on console 156ea02, display 0 (`adb exec-out screencap -p -d 4630946441858561667`,
1920 px over 132 mm, 1 px = 0.0688 mm), Pillow on the border lines: the six key rows are 93 px
tall on a 96 px pitch = 48 dp = 6.60 mm, the first row starts at y 243 below the tab bar and the
last ends at y 836, the checkbox row at y 890 and the palette buttons 96 px at y 960..1056.
PrtScr, ScrLk, PgUp/PgDn and the numpad still need the sideways scroll: the drawing is 966 dp
wide and the popup 926 dp.

The rest of the app is unchanged by this pass: display 1 keeps the 48 dp tab bar (96 px =
5.81 mm) and the 56 dp Packs row (112 px = 6.78 mm) over the `#19191f` window role.

`tests/assistant/test.sh` asserts `const UNIT = 48`, `const ROW_H = 48`, `overflow-x-auto` on the
keyboard container, no `FitBox` around `KeyboardView`, and the wider checkbox hit area
(`after:-inset-4`). Red before the change: "mapping-keys.tsx (48 dp wide keys)".

### Gate fixes after the Settings look (tk-ac3a01, 2026-12-17)

- `src/App.tsx` is prettier-formatted again and `package-lock.json` moved vite past the critical
  advisory GHSA-p4f5-76q4-ffq7 (`npm audit fix`, 0 vulnerabilities), so `scripts/gate-node.sh` is green.
- The tab-height guard of `tests/assistant/test.sh` matches `TabsContent\s+value="hw"` so a formatted,
  multi-line tag still satisfies it; the no-scroll assertions are unchanged.
- Console 156ea02 after redeploy: window #19191f (system_surface_container_dark), Trigger Mode and
  FPS pills 96 px = 5.81 mm (48 dp) on the bottom panel. Commit 839407d on feature/tk-ac3a01-android-style.

### Every tab measured on the delivered tip (2026-12-17, tk-ac3a01)

No source change in this pass: the tip is the delivery. `bash tests/assistant/test.sh`,
`bash tests/test.sh`, `bash scripts/lint.sh` and `bash scripts/gate-node.sh` are green on
`839407dec93b5d36c0077a858f959c9887d0162bdbd16945c9f94ed5b4576f57`, pushed once. The colour-literal
guard was proven live: a `.probe { color: #123456; }` line in `index.css` fails with
`error: index.css writes a colour instead of a system role`, then the file is restored.

The deployed bundle is the commit: the md5 of `assets/assistant.html` read from the APK the deploy
pushed is `d23dbc66fffb1475ab7b8e69868f8484`, identical to a fresh `npm run build` of the worktree.
Every tab was opened on console 156ea02 (adb root only, no reboot, no setting changed, no sideload)
and captured with Pillow on `adb exec-out screencap -p -d <id>`:

| Panel and control | Pixels | mm | dp |
| --- | --- | --- | --- |
| bottom 4630946482288158084 (1 px = 0.0605 mm), tab indicator | 6 | 0.36 | 3 |
| bottom, Trigger Mode and FPS pills | 96 | 5.81 | 48 |
| bottom, "No app detected" outline button | 96 | 5.81 | 48 |
| bottom, Packs Auto pill and refresh box | 96 | 5.81 | 48 |
| top 4630946441858561667 (1 px = 0.0688 mm), Touch/Remap/Keybind/Mouse pills | 96 | 6.60 | 48 |
| top, pad chips | 96 | 6.60 | 48 |
| top, keyboard key row | 96 | 6.60 | 48 |

Colours sampled against `cmd overlay lookup android android:color/<role>_dark`: window `#19191f`
= `system_surface_container_dark`, card `#2c2b33` = `system_surface_bright_dark`, separator
`#48474f` = `system_outline_variant_dark`, text `#e6e4ef` = `system_on_surface_dark`, selected tab
`#c4c2ea` = `system_primary_dark`, popup `#1f1f25` = `system_surface_container_high_dark`.

Tabs opened for real: Hardware & Games, Screen & Quick, Packs, mapping editor Touch, Remap,
Keybind, Mouse. The bottom screen fits without scrolling; the keyboard fits the popup. Not
proven in this pass: the light theme (the console is dark) and a populated pack list (no pack
release exists, tk-977526). Pre-existing and left for the owner: the pad glyph row is
`overflow-x-auto`, so its last chip sits past the right cut.

Correction to the "Delivered form (2026-12-16 01:03Z, commit a881e9b)" section above: the keyboard
keys of the delivered tip are 40 dp wide by 48 dp tall (`const UNIT = 40`, `const ROW_H = 48`,
asserted by `tests/assistant/test.sh`), not 48 dp wide. The 48 dp wide form was reverted: 19
columns at 48 dp need 1056 dp and the popup offers 928 dp, and the owner's order is no scroll.


### The last 44 dp control: Display Mode tiles (2026-12-17, tk-ac3a01)

Closes, on one control, the "every control is 48 dp" claim of the sections above. The three
Display Mode tiles of Screen & Quick were Cards sized by their own padding: 88 px = 5.32 mm =
44 dp on the console, the only control below the minimum on the delivered tip 839407d. They now
carry `h-12` (96 px = 5.81 mm = 48 dp); the tonal fill of the chosen tile and the placement are
unchanged, and the whole tab still fits the panel without scrolling (its last row, Theme, ends at
y 1047 of 1080).

Delivered as commit 1630071 on feature/tk-ac3a01-android-style, pushed once. Measured after
`./astraloid module ThorAssistant` and `scripts/deploy-module.sh ThorAssistant` (console
156ea02, adb root only, no reboot, no setting changed, no sideload; the bundle md5 read from the
deployed APK is `a4cd777791931be899eb4e02118ca861`, identical to a fresh `npm run build`),
Pillow on `adb exec-out screencap -p -d 4630946482288158084` (1 px = 0.0605 mm):

| Control | Pixels | mm | dp |
| --- | --- | --- | --- |
| Display Mode tile (was 88) | 96 | 5.81 | 48 |
| "No app detected" outline button | 96 | 5.81 | 48 |
| Trigger Mode / FPS pills | 96 | 5.81 | 48 |
| Packs Auto pill / refresh fill (2 px transparent border) | 92 / 90 | 5.57 / 5.45 | 48 box |

On the top panel (1920 px over 132 mm, 1 px = 0.0688 mm): Touch/Remap/Keybind/Mouse pill 96 px =
6.60 mm; pad chip fill 92 px in a 96 px box; keyboard key pitch 96 px = 48 dp rows.

Settings on the same panel in the same pass: window `#19191f` (the assistant window samples the
same pixel), cards `#2c2b33`, two-line rows 150 px = 9.07 mm. Roles from `cmd overlay lookup
android android:color/<role>_dark`: `system_surface_container_dark` #ff19191f,
`system_surface_bright_dark` #ff2c2b34, `system_outline_variant_dark` #ff484750,
`system_primary_dark` #ffc5c2ee, `system_surface_container_high_dark` #ff1f1f26 (the top
overlay window measured #1f1f25), `system_primary_container_dark` #ff504f74 (the selected pill
measured #555375).

`tests/assistant/test.sh` asserts `'h-12 cursor-pointer transition-colors'` on the tiles: red
before the change ("App.tsx (48 dp Display Mode tile): missing"), green after. The colour-literal
guard was proven red on this tree with a temporary `.probe { color: #123456; }` in
`index.css` (restored). Every tab was opened on this bundle: Hardware & Games, Screen & Quick,
Packs, mapping editor Touch, Remap, Keybind, Mouse.

Checks on the commit: `npm run build`, `bash tests/assistant/test.sh`, `bash tests/test.sh`,
`bash scripts/lint.sh` and `bash scripts/gate-node.sh` all exit 0.

Not proven here: the light theme (the console runs dark) and a populated pack list (no pack
release exists). Unchanged and left to the owner: the pad glyph row is `overflow-x-auto`, so its
last chip sits under the round menu button at the right end, and the keyboard keys are 40 dp wide
by 48 dp tall.

Correction and completion (commit 6a4acbc, same day): the tonal fill of the chosen tile was
declared as `bg-secondary-container`, a role name Tailwind never registered, so no rule was
generated, class merging dropped the Card fill and the current mode drew the page background
(`#19191f`) while the other two tiles kept `#2c2b33`. `index.css` now registers
`--color-secondary-container` and `--color-on-secondary-container` on the secondary pair, and
`tests/assistant/test.sh` refuses any colour class of `src/` that has no rule in the built
stylesheet. On the console the chosen tile measures 96 px = 5.81 mm = 48 dp with fill
`#3a394b` (`system_secondary_container_dark` `#ff3a394d`), the two others `#2c2b33`
(`system_surface_bright_dark`), and the tab still fits without scrolling.

## Start of the service (tk-211b50)

- `ThorAssistantService.onStartCommand` builds the bottom panel WebView once the user is
  unlocked (`ThorOverlay.prepare()`); the page still loads in `show()`.
- `ConfigPacks` publishes the pack list before any download, never holds its monitor during
  network I/O, and runs a failed check again when the default network becomes available
  (`PackRefresh`). Nothing is queued once the service has stopped.
- `tests/assistant/ConfigPacksTest.java` drives the real class against the platform stand-ins
  in `tests/assistant/stubs/`.
- Unverified: Soong build, console behaviour, and the cause of the delay after power-on.
