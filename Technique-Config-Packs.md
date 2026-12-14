# Config packs (tk-98547f)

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

## Checks

`tests/assistant/test.sh` compiles the classes on the host and runs
`tests/assistant/PackManifestTest.java`, `PackDiffTest.java`,
`PackArchiveTest.java`, `PackStoreTest.java` and `PackClientTest.java`: the JSON
strictness, every manifest refusal, the archive limits, the traversal and
symlink refusals, the atomic write, the default-deny merge, the last-release
parsing, the required digest, the checksum-asset fallback and the
digest mismatch. It also checks the sources file, the UI contract (inline
blocks, icon-only buttons, theme tokens, French dictionary) and this page.

`tests/apps/test.sh` checks that `config-packs.sources` is installed by the
product fragment and parses.

## Unverified

- No Soong build of the changed Thor Assistant was run here. The Java sources
  compile with the tree's javac against `framework.jar`, the public and system
  SDK jars and the generated `thor.input` stub; the UI builds as a single
  bundle and passes prettier and oxlint.
- The screen was not seen on a console: the tap targets, the two colours and
  the French labels are unverified on the device.
- A real pack release does not exist yet: the first one has to be published in
  the mirror repository with its SHA-256 for the flow to run end to end.
