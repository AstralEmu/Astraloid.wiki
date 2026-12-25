# Dev loop: incremental modules and live deploy (L27)

A full ROM build takes hours. A change to one overlay module can be built in
the existing tree and pushed to a connected console in a minute:

    ./astraloid module ThorAssistant
    ./astraloid deploy ThorAssistant

`module` runs `m <module>` inside the same container as `./astraloid build`;
`deploy` runs on the host, where adb lives. `scripts/deploy-module.sh <module>`
is the standalone form of `./astraloid deploy`.

## Module name and installed path

`<module>` is the Soong module name declared in `overlay/**/Android.bp`. The
installed path is derived from the module's own Blueprint properties by
`scripts/module-info.py`; no path, package or module list is hardcoded:

| Blueprint property | Derived installed path |
| --- | --- |
| `system_ext_specific` / `vendor` or `vendor_specific` / `product_specific` / default | partition `system_ext` / `vendor` / `product` / `system` |
| `android_app`, `android_app_import` | `/<partition>/app/<name>/<name>.apk`, or `/<partition>/priv-app/<name>/<name>.apk` with `privileged: true` (`build/soong/java/app.go:853`) |
| `android_app_import` with `filename` | the same directory, with `<filename>` instead of `<name>.apk` (`build/soong/java/app_import.go:461`, `:498-504`) |
| `cc_library_shared`, `cc_prebuilt_library_shared` | `/<partition>/lib64/<stem>.so` or `/<partition>/lib/<stem>.so`, under `relative_install_path` when set; bitnesses from `compile_multilib`, else from an `arch` map |
| `runtime_resource_overlay` | `/<partition>/overlay/[<theme>/]<name>.apk` (`build/soong/java/rro.go:210`) |
| `cc_binary` | `/<partition>/bin/[<relative_install_path>/]<name>` |
| `cc_binary` with `init_rc` | also `/<partition>/etc/init/<rc basename>` |
| `prebuilt_etc` | `/<partition>/etc/[<sub_dir>/]<filename, src basename or name>` |
| `java_library` with `installable: true` | `/<partition>/framework/<name>.jar` |
| `required: [...]` | the required modules' files are pushed too |

The same records carry the app package from its `AndroidManifest.xml`, the init
service declared by `init_rc`, and whether deploy must restart an app or a
service. Build-only modules (`aidl_interface`, libraries) can be built with
`module`; `deploy` refuses them because they install no device artifact.

Examples of module names: `ThorAssistant`, `ThorDream`, `ThorEq`,
`thor-inputd`, `thor-hardware-permissions`, `AstraloidDefaultsOverlay`,
`Obtainium`.

`./astraloid module` validates the name on the host before starting a
container, so a typo fails immediately. `tests/devloop/test.sh` exercises the
derivation against the real overlay and against a synthetic module, so adding a
module to an `Android.bp` needs no script change.

## Deploy

`scripts/deploy-module.sh <module>` (also `./astraloid deploy <module>`)
does, in order:

1. derive every installed file from the module's `Android.bp` and require the
   host artifact under `$ASTRALOID_HOME/tree/out/target/product/<device>/`
   (or `$ANDROID_PRODUCT_OUT`);
2. require `adb get-state` to report `device`;
3. `adb root`, then verify that `adb shell id -u` returns 0 (a production
   build refuses root with a clear error);
4. `adb remount`, then write and remove a test file on each target partition:
   a refused remount or a still read-only partition stops the deploy;
5. create the target directories, `adb push` every file, set its mode
   (`0755` for binaries, `0644` otherwise) and run `restorecon -RF`;
6. restart the app: when a launcher activity resolves, `am force-stop` then
   `am start -n <activity>`; otherwise kill its process (force-stop would
   leave an activity-less app in the stopped state; a sticky service is
   restarted by the system, otherwise the next start loads the new build). Or
   restart the init service (`stop`, `start`, then verify that
   `init.svc.<service>` is `running`). A one-shot service is started once and
   may finish as `stopped`; it is not stopped first.

Init parses `.rc` files and PackageManager reads permission XML and app
manifests at boot. Deploying a changed init service definition, permission file
or manifest therefore still needs a reboot; replacing a binary, APK body or
asset and restarting the process works live.

`ADB` overrides the adb binary. `ASTRALOID_HOME`, `ASTRALOID_DEVICE` and
`ANDROID_PRODUCT_OUT` follow the build settings; `ASTRALOID_DEVICE` uses the
same default as the build.

### Failure modes

| Situation | Message |
| --- | --- |
| no adb device | `no adb device: connect the Thor console with USB debugging enabled` |
| production build | `adb root refused: the device does not run a debuggable build` |
| verity enabled | `adb remount refused: ... (run adb disable-verity, reboot, then retry)` |
| module not built | `artifact not found: ... (run ./astraloid module <name> first)` |
| build-only module | `module <name> installs no device artifact ... nothing to deploy` |

`adb root` and `adb remount` are development-only. Nothing in CI calls the
deploy helper.

## Prebuilt modules

`apply_overlay` uses `rsync --delete`, so it removes the files fetched for a
prebuilt module. `module` runs the `fetch-*.sh` script sitting next to the
module's `Android.bp` before Soong reads it; for `Obtainium` that is
`overlay/apps/fetch-apps.sh`, which verifies every pinned SHA-256. A module
whose directory holds a `ui/package.json` first rebuilds the Thor Assistant UI
bundles that the app's `asset_dirs` consume.

## Verification

    bash tests/test.sh

`tests/devloop/test.sh` covers the installed-path derivation and the deploy
failure modes with a stub adb. `astraloid`, `scripts/*.sh`, `tests/test.sh`
and `tests/devloop/test.sh` pass shellcheck 0.9.0 and 0.12.0 with `-x` and no
disable. Since tk-fdb604 the static check of `tests/test.sh` runs the same
digest-pinned 0.12.0 image as `scripts/lint.sh` (podman or docker, loud without
an engine): the ambient shellcheck of a host must not decide the verdict (build
run 51629452959: the hosted shellcheck reported 32 SC2031 finds that 0.12.0
does not emit, and the pinned lint job passed the same file).

## Unverified

- No ROM build was run, as the task forbids it: `m <module>`, the generated
  artifact paths and the existence checks in `scripts/in-container.sh` are not
  proven against a real LineageOS tree. The Blueprint parsing of
  `scripts/module-info.py` is covered by the host tests, not by Soong.
- No device was connected: `adb root`, `adb remount`, push, `restorecon`, app
  restart and init service restart are exercised only against the stub adb in
  `tests/devloop/test.sh`. The console's remount mode (overlayfs or
  `disable-verity`) and the exact `am start` behaviour after replacing a
  system APK were not observed.
- The SELinux context of pushed files is best-effort: `restorecon -RF` runs,
  but a new binary or a new path still needs a matching policy; validating it
  needs an enforcing build (the ticket note keeps `setenforce 0` for function
  only).

## Update 2026-12-11 (tk-3efbeb)

`overlay/apps/fetch-apps.sh` no longer verifies a SHA-256 read from a committed
pin. It resolves the latest upstream release, derives the asset for
`TARGET_CPU_ABI`, verifies the digest the release publishes (or a checksum file
of the release), and writes `resolved.pin`. The fetch runs after `breakfast`,
because the ABI is only known then; `APPS_PIN` reuses a resolved pin offline.

## Update 2026-12-11 (tk-61cbb6): cleanup after a merge into flow

A branch merged into `flow` is deleted automatically, so branches and worktrees do not pile up.

- Remote: `.github/workflows/cleanup.yml` runs on every push to `flow` (never `pull_request`), with
  `contents: write` for that one job only. It runs `scripts/prune-merged.sh --apply --remote origin`,
  which deletes the remote branches named `<kind>/<ticket>-<slug>` whose tip is an ancestor of
  `origin/flow`. `flow`, `develop` and `main` are never deleted.
- Local: `scripts/prune-merged.sh` is a dry run that prints one line per decision;
  `scripts/prune-merged.sh --apply` acts. It deletes a local branch and its linked worktree only when
  the branch tip is an ancestor of `origin/flow`. It keeps the current branch, the protected names, any
  unmerged branch, a locked or detached worktree and any worktree with uncommitted or untracked files.
  Run `git fetch` first so `origin/flow` is current.
- Settings: `PRUNE_BASE` (default `origin/flow`), `PRUNE_PROTECTED` (default `flow develop main`),
  `PRUNE_REMOTE_PATTERN`.
- Limit: a branch created from `flow` that has no commit of its own is an ancestor of `flow` and counts as
  merged; commit before pushing, or the remote copy is deleted by the next push to `flow`.
- Superseded by tk-61cbb6: a fresh branch is now kept. The name must carry a ticket id
  (`PRUNE_TICKET_PATTERN`, default `<kind>/tk-<hex>-...` or `<kind>/<letter><digits>-...`) and the tip commit
  message must cite it; otherwise the branch and its worktree stay, with the reason
  "no commit of its own citing <ticket>".
- Tested by `tests/prune/test.sh` on a throwaway repository and a bare remote: merged branch deleted,
  unmerged kept, dirty worktree kept, protected names kept, dry run deletes nothing. The workflow itself
  has not run yet.


## Update 2026-12-13 (tk-5a2e54): a green branch merges itself

The eight green pull requests the owner asked about stayed open because two
conditions kept the merge away from the job: the auto-merge job ran only when the
repository variable `TK_AUTO_MERGE` was the string `true`, and `tk ci <branch>
merge` refuses to merge a public GitHub repository itself ("merge left to a
human", run 49111595235).

- The job is now **on by default**; `TK_AUTO_MERGE=false` is the off switch.
- Its first step still runs `tk ci <ref> merge --sha <sha>`: it opens the pull
  request, reads every check of the exact commit and moves the ticket.
- A second step merges that pull request through the REST API
  (`PUT /repos/<repo>/pulls/<n>/merge`) with `"sha": <tested sha>`, so a branch
  that moved after the tests is refused rather than merged untested. HTTP 409
  (GitHub still computing mergeability) is retried; any other answer, or a missing
  pull request, fails the job loud.
- Prerequisite, owner setting: *Settings > Actions > General > Allow GitHub Actions
  to create and approve pull requests*. Without it tk cannot open the pull
  request and the job fails at the lookup.
- Proof (live): branch `fix/tk-5a2e54-auto-merge-public`, `608a43c`, CI green, the job
  itself produced `c152175 Merge pull request #36 from AstralEmu/fix/tk-5a2e54-auto-merge-public`
  on `flow`. `tests/test.sh` asserts the lookup, the merge call and both loud failures.


## Update 2026-12-13 (tk-5a2e54): a green branch merges itself

The eight green pull requests the owner asked about stayed open because two
conditions kept the merge away from the job: the auto-merge job ran only when the
repository variable `TK_AUTO_MERGE` was the string `true`, and `tk ci <branch>
merge` refuses to merge a public GitHub repository itself ("merge left to a
human", run 49111595235).

- The job is now on by default; `TK_AUTO_MERGE=false` is the off switch.
- Its first step still runs `tk ci <ref> merge --sha <sha>`: it opens the pull
  request, reads every check of the exact commit and moves the ticket.
- A second step merges that pull request through the REST API
  (`PUT /repos/<repo>/pulls/<n>/merge`) with `"sha": <tested sha>`, so a branch
  that moved after the tests is refused rather than merged untested. HTTP 409
  (GitHub still computing mergeability) is retried; any other answer, or a missing
  pull request, fails the job loud.
- Prerequisite, owner setting: Settings > Actions > General > Allow GitHub Actions
  to create and approve pull requests. Without it tk cannot open the pull request
  and the job fails at the lookup.
- Proof (live): branch `fix/tk-5a2e54-auto-merge-public`, `608a43c`, CI green, the job
  itself produced `c152175 Merge pull request #36 from AstralEmu/fix/tk-5a2e54-auto-merge-public`
  on `flow`. `tests/test.sh` asserts the lookup, the merge call and both loud failures.
