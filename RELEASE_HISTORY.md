# TIA Structure Builder - release history

Only the newest version is kept under Releases (that is what the app updates to). Older versions are listed here, newest first.

## v10.7.5 - 2026-12-20

- Fixed blank rows in the hardware catalog for articles that TIA gives no type name (about 7 % of the catalog: the V2.0 signal modules such as 6ES7 223-1BL32-0XB0, the S7-300 interface modules, media modules ...). v10.7.4 only covered a missing article number. The row now shows the start of the description, or the article number when there is none. The same name is used in the details panel, in "Added ..." and in My hardware.
- HMI choices renamed so each says what it does: "Alarm + event definitions only" (definitions and missing tags, no page) and "Keep my existing HMI tags" (pages are built, your HMI tags are never changed or removed, missing ones are added; untick to create and update all tags). Before: "Alarm + event definitions" and "Pages only - don't touch existing HMI tags".
- Reading a PLC now writes one line to the activity log saying whether its diagnostics were found, and why the PLC I/O racks, Network and Remote PLC pages are offered or greyed.

## v10.7.4 - 2026-12-20

- Fixed blk_mixer_cycle call in sequence (lad_writer.py) to match the updated lucid_ interface (Cycle/On_Time as DInt, Time_Unit as Int, internal TIMER, no obsolete RT/TIMER pins).
- Fixed Add equipment blocking on spare channels (*_spare tags are no longer counted as used and are cleanly replaced when assigning new tags).
- Fixed blank rows in the hardware catalog when older V1.0 modules have empty article numbers.
- Fixed New project 5 Add-ons vertical spacing so bottom spinboxes are not clipped on 1366x768 screens.
- TIA V18 compatibility: lad_writer uses StructuredText/v3 on TIA V18 (v4 on V19+), and scl_writer uses the active TIA version header instead of hardcoded V20.
- Auto-updater: reads latest.json directly from GitHub Releases CDN (no 60 req/hr API rate limit), shows non-modal startup prompt, and keeps the previous .exe in %LOCALAPPDATA%\TIAGenerator for rollback.

## v10.7.3 - 2026-12-17

- Fixed TIA Portal V18 import of V20 process unit XML templates (blk_filter, blk_filter_statistics, etc.): rewrites Engineering version and StructuredText/FlgNet schema versions to match the target TIA Portal version on fallback.

## v10.7.2 - 2026-12-17

- Fixed blank green chips in the HMI build confirmation dialog so the selected HMI page names are shown properly.

## v10.7.1 - 2026-12-17

- Fixed TIA Portal V18 compatibility: guarded V19+ Openness security types (PlcAccessControlConfiguration, PlcMasterSecretConfigurator, PlcAccessLevelProvider) in core/hw_builder.py and core/openness.py so builds on TIA V18 no longer fail.

## v10.7.0 - 2026-12-17

- GitHub Releases auto-updater with SHA-256 integrity verification, HTTPS-only enforcement, and in-place self-replace + restart.
- Standardized executable filename ("TIA Structure Builder.exe") so Desktop shortcuts stay clean across updates.
- Dark Windows 10/11 title bar support.
- Redesigned update dialogs to match the app's frameless card sheets and tightened About page spacing for 1366x768 screens.
- Compiled to native machine code (Nuitka) with AES-256-GCM encrypted block library (assets/res.bin).

## v10.6.8 - 2026-12-17

- Auto-update verification build (v10.6.7 -> v10.6.8).

## v10.6.7 - 2026-12-17

- Fixed PyInstaller relaunch DLL error by stripping _PYI_*, _MEI*, and temp PATH entries from the updater child environment.
- Standardized release asset name to "TIA Structure Builder.exe" and added automatic normalization of old versioned Desktop filenames on update.

## v10.6.6 - 2026-12-17

- Auto-update verification build (v10.6.5 -> v10.6.6).

## v10.6.5 - 2026-12-17

- Fixed self-update relaunch on Windows: removed invalid DETACHED_PROCESS + CREATE_NO_WINDOW combination, stripped onefile parent env vars, replaced timeout.exe with ping sleep, and added %LOCALAPPDATA%\TIAGenerator\update.log.

## v10.6.4 - 2026-12-17

- Fixed Msg.information() and Msg.warning() 3-argument call in ui_updater so "You are up to date" toast and update warnings render cleanly without crashing.

## v10.6.3 - 2026-12-17

- Fixed Nuitka onefile self-update: targets the real outer .exe path (NUITKA_ONEFILE_BINARY / sys.argv[0]) and retries file replacement until the bootstrapper releases its lock, so the updated app relaunches automatically in place.

## v10.6.2 - 2026-12-17

- Dark title bar fix for Windows 10 (DWM dark mode caption enabled).
- About page spacing tightened so "What it does" items never overlap on 1366x768 screens.
- Update dialogs ("Up to Date", "Update Available", "GitHub Settings") redesigned to match the app's frameless card sheets.

## v10.6.1 - 2026-12-17

Secured (Nuitka) release of the 10.6 trials b to d.

- HMI pane picks like PLC blocks: no master tick, nothing pre-ticked, greyed rows never look picked;
  Detect HMI and an 'HMI tools' menu (branding, NotoSC font, standard library) on the heading line.
- Process units rows match PLC blocks; what the PLC has is shown as a pill; no empty line before a read.
- Top menus regrouped into sub menus in plain words; a greyed item says what it waits for.
- Fixed: menu items that take an argument (Find the HMI, Sample files) did nothing.
- About: two balanced columns filling the page, What's new lists this version only.
- **v10.7.7** (2026-12-20) - Bundled V18 standard library (veolia_std.al18), V18 faceplate type fallback (pump/valveTrans/lowSwitch/highSwitch), and immediate UI unlock after Refresh standard library.
- **v10.7.6** (2026-12-20) - Remote PLC row hidden without remote PLCs, HMI alarms/tags regrouped, V18/V19 faceplate library guard, and Ed25519-signed latest.json.
