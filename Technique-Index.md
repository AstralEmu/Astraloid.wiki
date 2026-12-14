# Documentation index

The documentation lives in this wiki. In the repository, `docs/` is a symlink
to the wiki checkout kept next to it: `docs/install.md` and `install.md` are
the same page.

## Using the console

| Page | What it covers |
| --- | --- |
| [[install]] | Bootloader, flashing from recovery, first boot, updates, backup, known limits |
| [[dev-loop]] | Incremental module build and live deploy over adb |

## The system

| Page | What it covers |
| --- | --- |
| [[apps]] | Preinstalled apps: Obtainium, the emulation pack, the fetch at build time |
| [[branding]] | Boot animation, logos, names, setup wizard, recovery |
| [[charging]] | Charging control on the Thor |
| [[defaults]] | System defaults restored from the old module |
| [[hardware]] | Fan, LEDs, backlight, battery: hardware control without su |
| [[media-notices]] | Thor media apps, third-party notices, Android 17 compatibility |
| [[performance]] | Performance governor |
| [[pixel-shift]] | OLED pixel shift from a system_server service |
| [[Technique-Config-Packs]] | Config packs: app settings from a verified release, merged in three ways, user lines never touched |
| [[release]] | Release delivery below the release asset limit |
| [[Handoff-Current-State]] | Removable volumes: btrfs and NTFS through vold and the kernel drivers (section of 2026-12-13) |
| [[thor-assistant-third-party-notices]] | Third-party notices of every bundled npm package |

## Policy and build

| Page | What it covers |
| --- | --- |
| [[Technique-Rolling-Release]] | Rolling release: no hand-maintained version pin |
| [[Technique-OTA]] | Over-the-air updates (open) |
| [[Technique-Rules]] | The code-law rulebook applied to the repository |
| [[compile-audit]] | Compile audit of the overlay against the synced tree |
| [[Technique-Displays]] | The two panels, the focus and the secondary launcher |
| [[Technique-Keyboard-Pin]] | Keyboard pin button: show the keyboard on the bottom panel, setting and patches |

## Project memory

| Page | What it covers |
| --- | --- |
| [[Handoff-Current-State]] | Branches, CI, console state, open bugs |
| [[Handoff-Decisions]] | Decisions and their reasons |
| [[Handoff-Rapport]] | Every demand and its state |
