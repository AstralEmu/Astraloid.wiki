# Release delivery

GitHub refuses release assets of 2 GiB (2147483648 bytes) or more, and a ROM zip is larger. The
`release` job of `.github/workflows/build.yml` therefore publishes the build in parts.

## What is published

The `rom` job copies the five flashable images next to the zip, so a release holds the whole
installation: the ROM zip, the boot stack, and the branded recovery.

`scripts/split-release.sh <source dir> <output dir>` takes the `rom` artifact and writes:

- every file above the part size as `<name>.part000`, `<name>.part001`, ... (default part size
  2000000000 bytes, set `ASTRALOID_RELEASE_PART_BYTES` to change it; values of 2 GiB or more are refused);
- smaller files (`build-info.txt`, `manifest-synced.xml`, `boot.img`, `dtbo.img`, `vbmeta.img`,
  `vendor_boot.img`, `recovery.img`) unchanged;
- `SHA256SUMS`: checksums of every published asset;
- `SHA256SUMS.whole`: checksums of the files that were split (also listed in `SHA256SUMS`).

The source `SHA256SUMS` is verified first and the output is verified after writing.

## Installing from a release

Download every asset of the release into one directory, then, from a clone of the repository at the
release tag:

```
scripts/reassemble.sh <download dir> [output dir]
```

The script checks `SHA256SUMS.whole` against `SHA256SUMS`, each part against `SHA256SUMS`, concatenates
the parts and compares the result to `SHA256SUMS.whole`. A corrupted or missing part fails and no
output file is left. Without the script: `sha256sum --check --ignore-missing SHA256SUMS`, then
`cat <name>.part* > <name>`, then compare with `SHA256SUMS.whole`.

## Enabling the job

The job is disabled. It runs only for a manual dispatch with a `release_tag` while the
`ASTRALOID_RELEASE_PUBLISH` repository variable is `true`; scheduled and push builds never publish.

## Open decisions (L5, not decided here)

- Signing keys: the ROM is not signed with release keys, and the release carries no signature besides
  the checksums (which prove integrity, not origin).
- OTA host: where OTA updates are served from is undecided; GitHub releases are only a download channel.

## Verified and not verified

Verified by `tests/release/test.sh`: split, reassemble and `cmp`, a corrupted part, a missing part, a
forged whole-file list, a bad source checksum, the part size bound. Not verified: a real run of the
`release` job (disabled, and no CI ROM run is allowed from this change), and an upload of a real
multi-GiB asset.

## Update 2026-12-11 (tk-6199d3)

The two open decisions above are settled: release signing keys and an update feed on GitHub Pages,
see [[Technique-OTA]]. A ROM zip built on 2026-12-11 measured 1318 MiB, below the part size, so it
is published whole; the Updater cannot download parts.

## Update 2026-12-12 (tk-e1dd9a): monthly whole-zip build

This update supersedes everything above about parts: the ROM zip is published whole, never split
(1.29 GiB, below the 2 GiB asset limit). `scripts/split-release.sh`, `scripts/reassemble.sh`,
`SHA256SUMS.whole`, `ASTRALOID_RELEASE_PART_BYTES` and their tests are removed.

The build runs monthly (`0 3 1 * *`). The `release` job never creates a release: it edits the latest
human release (or the one named by `release_tag` on a manual dispatch) and adds the dated build.

- `scripts/release-stage.sh <build dir> <stage dir>` verifies `SHA256SUMS`, refuses a ROM zip of 2 GiB or
  more, keeps the zip name (it already carries the date: `lineage-<version>-<date>-<type>-<device>.zip`),
  renames every other file `<date>-<name>` and writes `<date>-SHA256SUMS`.
- `scripts/release-publish.sh <stage dir> <tag>` runs `gh release upload --clobber` (a rerun of the same
  date replaces its assets), then deletes the assets of the dated builds beyond the newest 4.
- `scripts/release-prune.sh` reads asset names on stdin and prints those to delete. Only assets named with
  a build date are ever listed: the original assets of the release are never touched.
  `ASTRALOID_RELEASE_KEEP` (default 4) sets how many dates stay.

To install, download the ROM zip of the wanted build and check it with `<date>-SHA256SUMS`.

The job stays disabled: it runs only while the `ASTRALOID_RELEASE_PUBLISH` repository variable is `true`,
for the monthly schedule and for a manual dispatch with release signing; push builds never publish.
The retention is tested on a fake `gh` (`tests/release/test.sh`); a real run of the job is not verified.


## 2026-12-13 (tk-ae4c20): release publishing is on by default

This supersedes every "disabled" clause above. The release job runs for the monthly
schedule and for a manual dispatch signed with the release keys; the repository variable
`ASTRALOID_RELEASE_PUBLISH` set to `false` is the off switch. When no channel release exists
yet the job creates it once (tag `astraloid`, or `ASTRALOID_RELEASE_TAG`), then adds the dated
build, keeps the original assets and the 4 newest dated builds. Proof: `tests/release/test.sh`
asserts the default and the whole sequence against a stub `curl`; `bash tests/test.sh` and
`scripts/lint.sh` exit 0. Not proven: a real publication (needs the runner's release keys), and
the Pages feed still needs Settings > Pages > Source = GitHub Actions.

### 2026-12-13: the upload host (run 49118981453)

The first real run of the enabled job created/published the channel release `astraloid`, staged
the build and built the feed, then died at "Add the build to the release": `curl: (22) ... 404`.

Cause, proven: release assets are uploaded to `uploads.github.com`, not to `api.github.com`;
the same path on the API host answers 404. `scripts/release-publish.sh` now has an
`upload_call` to `https://uploads.github.com/repos/$GH_REPO/...` (the token still travels in the
private curl config), each asset upload fails loud, and `tests/release/test.sh` asserts the
upload host and refuses the API host for uploads. Branch `fix/tk-e1dd9a-upload-host`
(`e5edb21`), merged by the auto-merge job (flow `3a8b9f2`). Not yet proven: a publication that
finishes (needs the next ROM run).

### 2026-12-13: the zip upload (run 49137044705)

Eight assets were published, then the ROM zip failed: `curl: option --data-binary: out of memory`.
Reproduced with curl 8.5.0 (`ubuntu:24.04`): `--data-binary` fails on a 1396943737 byte file,
`--upload-file` sends every byte. The script now streams with `--upload-file` (PR #42, flow
`0df0dc3`). Not yet proven on the runner: run 49151919491.

## Update 2026-12-14 (tk-1b942b): one release per built commit

This update supersedes everything above about what is published and when.

- A push to `main` (not a markdown-only one, `scripts/rom-needed.sh`), the monthly schedule and a
  release-signed dispatch build and publish. `ASTRALOID_RELEASE_PUBLISH=false` still disables publication.
- A build of a new commit creates release `v<major>.<minor>`, titled `Astraloid v<version> (<date>)`:
  major from the `version-major` file, minor after the latest `v<major>.*` tag, from 0.
- Its assets are `astraloid-<version>-<date>-<type>-<device>.zip`, `boot.img`, `dtbo.img`,
  `vbmeta.img`, `vendor_boot.img` and `recovery.img`. `build-info.txt`, the synced manifest and
  `SHA256SUMS` stay in the CI `rom` artifact; GitHub shows a SHA-256 digest per release asset.
- A rebuild of the same commit adds its dated zip only. The zip of the first build and the 4 newest
  are kept (`ASTRALOID_RELEASE_KEEP`). A different same-day rebuild is named `<date>.<run number>`.
- A new release stays a draft until every file is uploaded.
- The `release_tag` dispatch input and `ASTRALOID_RELEASE_TAG` are removed. The old `astraloid`
  release is neither edited nor deleted.
- The Updater feed keeps version `24.0`: in the synced tree the Updater filters on build timestamp,
  Android SDK level and build type, and only displays the version
  (`UpdatesRepository.filterUpdates`, `util/InstallUtils.getBlockedReason`).

Verified by `tests/release/test.sh` against a stub `curl`. Not verified: a real publication.

### 2026-12-14 (tk-1b942b): assertions of the publication shape, re-checked

`tests/release/test.sh` now also asserts that the monthly schedule and the release-signed
dispatch publish, that a test-signed dispatch cannot, that the release job waits for the ROM
build and verifies `signing=release`, and that `version-major` is tracked by git (a CI checkout
would otherwise have no major version). `tests/ota/test.sh` asserts the feed URL is the
published tag and that its `version` field takes the LineageOS version from the zip name.
Proof: `bash tests/test.sh` and `bash scripts/lint.sh` exit 0. Not verified: a real publication.

### 2026-12-14 (tk-2645e6): release version in the ROM, release text, feed fields

This supersedes "The Updater feed keeps version 24.0" above.

- The `rom` job runs `scripts/release-publish.sh plan-version` and bakes the tag it will be
  published under: `ASTRALOID_RELEASE_VERSION`, property `ro.astraloid.release`, line `release=`
  in `build-info.txt`. The release job refuses a planned tag different from the baked one.
- The release text is the commit subjects since the previous `v<major>.*` release (first one:
  the last 50, with their count), then `<!-- astraloid-release commit=<sha> -->`, which the
  plan reads back. An append keeps the text.
- The feed entry carries `version` (the Astraloid tag) and `description` (that text).
  `ro.lineage.build.version` is unchanged: only the display differs.

Verified by `tests/release/test.sh` (stub `curl`, throwaway repository) and `tests/ota/test.sh`.
Not verified: a real publication.

### 2026-12-15 (tk-6199d3): release and Pages run on main only

Owner decision (security): the release and Pages chain was validated on `main` and must not run on `flow`.

- The `release` job `if` starts with `github.ref == 'refs/heads/main'`, the `pages` job has
  `if: github.ref == 'refs/heads/main'`: on `flow`, any other ref and a `workflow_dispatch` from them both
  jobs are skipped, not failed. A test-signed build is still never published and
  `ASTRALOID_RELEASE_PUBLISH=false` still disables publication.
- A push to `main` (a PR merged into it) already triggered the `rom` job; the `release` `if` already had a push-on-main
  clause. The build signing is `ASTRALOID_SIGNING: ${{ inputs.signing || 'release' }}`: `inputs.signing` is empty on a
  push, so it signs with the release keys.
- The `rom` job no longer runs for a `schedule` event off `main`.
- Concurrency groups are unchanged (`rom-build`, `release`, `push-<ref>`).
- Limit: GitHub runs a schedule from the default branch of the repository, so the monthly rebuild publishes only if
  `main` is the default branch. Not verified on a real run (needs the self-hosted runner).

Proof: `tests/release/test.sh` asserts the `main` gate of both jobs, the `rom` schedule limit, the release default
signing and the push-on-main publish; red before the workflow change, green after.
