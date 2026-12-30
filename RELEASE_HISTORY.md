# TIA Structure Builder - release history

The app updates to the newest version under Releases; v10.8.4 is kept there as well until v11 is proven. All 121 releases from v6.0 to date are listed below, newest first.

## v11.0.0

A new look for the whole program, and new pages for your HMI. v10.8.4 stays available if you want to go back.

**The program**
- New design on every page: a light menu at the left that folds, a search ("What do you want to do?", Ctrl+K) that opens every function, and a quiet header.
- New project and FAT are one way with clear steps: Start, Hardware, PLCs, I/O list, Add-ons, Review, Build, Done.
- Existing project asks "What do you want to do?" and leads you there. You see what will be made or overwritten before anything is built.
- The build page shows your real devices, where TIA is working, the percentage and in plain words what it does right now.
- A remote PLC with a program of its own: you can choose another PLC or erase it and go on. A copy of its blocks is kept first.
- New: SCADA License Estimator. It counts the tags from your lists or from an open project and writes a Word and PDF estimate.
- System check tells you step by step what to do when something is missing.

**In the PLC**
- PLC tags stand in one table per station: plc_digital_inputs, et_1_digital_inputs and so on, spares included.
- Free channels of a remote PLC are called spare, like in the main PLC.
- After a build only Program blocks is open in the project tree.
- Modbus: the PLC now tells whether the server is ready, a client reads, or a client has written.

**On the HMI**
- One calm look for every page, drawn like a real plant and enlarged as a whole on bigger screens. A button shows green when you press it.
- New Trends page: up to 8 instruments, live or any time in the past, zoom, lowest, highest and average, save to a file, print.
- Alarms and Events: kept for 1 year in a log. Buttons for Acknowledge, Acknowledge all, Active, History, Search time and Save (CSV file).
- I/O racks: all cards have one size and stand together, a rail for each station.
- Network page: one row for each station with its own cards, and a Modbus box.

- Equipment page: it has the same top bar as the other pages. An HMI with your own pages and header stays as it is.

**Corrected**
- Remote PLC: when a program turns up during the build and you answer "Choose another PLC", you go back to the choice (before, the window stayed locked). Build now waits until you have answered.
- The pop-up library did not open when the V18 and the V20 library stood in one folder (since v10.7): new projects got empty boxes in place of pumps and valves. Every TIA version has its own folder now, and empty boxes are filled by the next build.
- Valves were cut off and switches had too much space: every faceplate has its real size now. Ones placed before are put right by the next build.
- Building only one part of the HMI (Trends, Alarms, Login) keeps the tabs of the racks and remote PLCs and the RESET button on every page.
- Adding equipment to a PLC with diagnostics updates the diagnostics as well. Before, the PLC did not compile after it.
- When TIA cannot compile something, the program shows TIA's reasons.
- The result says how many faceplates TIA really accepted.

**Good to know**
- A new panel needs three things from you in TIA Portal, once. The program tells you each one: draw the HMI connection, type the password of Encrypted transfer, and set both main databases under Runtime settings, Storage system (then build the pages again).
- After the HMI pages are built, use Apply NotoSC font. Leave mouse and keyboard alone while it works.
- Panels up to 12 inch show 2 units at the same time in the trends, bigger ones 4. That is Siemens' limit.
- A Modbus client can still write outputs of the PLC, as before.
- After you update a remote PLC, build its HMI pages again: the names of the free channels have changed.
- After you add equipment to a PLC with diagnostics, build PLC I/O racks again: the channels have new names.

**Not tested yet**
- A real panel with a real PLC. The pages were tested in TIA Portal V20 and in the simulation on a PC.
- The Print button of the Trends page, two units at the same time in the trends, and a USB stick in the panel.
- S7-1200 and R/H with the new pages in TIA. They are covered by the program's own tests only.

## v10.8.4

- Fixed: the counters on Home could go back to 0 when several builder windows were open at once. They are now written by one window at a time, and the last good copy is kept.
- Fixed: closing the builder while it was still checking for updates or reading from TIA could crash it or leave a hidden copy running.
- Home: New project comes first, the page fits without scrolling and the counters are never cut. Both jobs show a small moving picture, and the boxes grow when the Activity list is hidden.
- New Log sheet page: builds per day, search and filter, and the steps and messages of each build. The Excel export is still there.
- The Activity list is on Home only and can be hidden, so the other pages have more room.
- Check for updates is now at the foot of the left menu on every page. It shows whether you are up to date and turns red when a new version is ready.
- New About page: one headline and six rows on every tab, with moving pictures, and GitHub in the header.
- Clearer look: only the main action is red, scroll bars are easier to hold, and the status bar is less crowded.
- Nothing changed in the PLC, HMI and hardware builds since v10.8.3.

## v10.8.3

- About page: What's new, Architecture and System & license now have the same card design as Capabilities, instead of rows of text in half-empty boxes.
- Every card has a short text, a few points and tags. A tall window shows more points, a small one fewer, so nothing is crowded or cut.
- New strips under the cards: the latest releases, the six build steps, and what the PC needs.
- Corrected texts: a build backs up the OBs and blocks an add-on may replace (not every DB), and a template can have a temporary copy that is removed when the app closes.
- Nothing changed in the PLC, HMI and hardware builds since v10.8.2.

## v10.8.2

- A hardware line can be split inside its own station (for example rio_1), not only to the CPU rack.
- Rack view: drag a card to any slot and its line splits by itself. Select several cards with Shift or Ctrl; Split / move is in the rack view and the hardware view too.
- Fixed: a card added from the catalog did not turn up on the station it was added for. It now gets its own line, below the selected line and on the same station.
- ET 200SP potential groups are set automatically on every card by Siemens' rules: the first 24 V card on a light BaseUnit, 10 A at most per group, separate groups for different supplies. "Light / dark" changes one by hand, "as on site" follows the BaseUnit column of your list.
- Check before a download: the setting must match the BaseUnit that is fitted, or the station goes to STOP. The new BaseUnit PDF lists every slot with its BaseUnit, order number, reason and what differs on site.
- The hardware window is never larger than the main window, and all tiles of a station have the same height.
- Fixed: Change followed by Cancel altered the hardware plan, and opening the catalog again put all lines of one article on one station.
- New About page: its cards open their page, contacts are copied by a click, and Copy diagnostics collects the version, TIA version, Windows and session for support.
- The name and version at the bottom of the sidebar are removed, the menu icon lines up with the icons below it, and the photo in the top bar has its proper distance to the name.

## v10.8.1

- Fixed: "WinCC Unified PC RT not found in the TIA hardware catalog" when the SCADA runtime was picked with a firmware version.
- New: Hardware only. Build the PLCs, cards, HMIs, SCADA and network without tags or wiring; the PLC program stays empty. Choose it in the hardware window or with "No tags - hardware only" in the Tags step.
- New hardware window: the hardware list, the racks and the names and IP addresses each have a full-size tab. Every line shows its slots and a check against the TIA catalog, the firmware is chosen from a list, and lines can be moved up or down.
- The mouse wheel scrolls the list and no longer changes a chooser under the pointer. Names and IP addresses you typed stay when the hardware changes.
- ET 200SP lists are read without questions: digital, analog, communication and technology cards, 1510SP / 1512SP / 1514SP CPUs and SIPLUS articles. The station column of a hardware list ("PLC Slots 1-3", "Extended ET Slot 15") decides where a card is mounted.
- ET 200SP stations are built with the right slots and their server module.
- The catalog has the complete SCADA PC as one part: PC systems > SCADA PC (complete).
- Every article is looked up in TIA Portal before the project is created, and all missing ones are named together.
- BaseUnit colours (potential groups) are not read from the list: set them in TIA Portal.

## v10.8.0

- New: SCADA. "Add SCADA PC" in the hardware window creates a SIMATIC PC station with WinCC Unified PC RT and its network card, named <project>_scada_system and <project>_scada_eth, on the PROFINET subnet.
- The SCADA gets the same pages, faceplates, tags, alarms and login as an HMI, at 1920 x 1080. The PLC is built first; then the builder waits until you have drawn the connection from the PC station to the CPU in TIA Portal.
- A project with an HMI and a SCADA gets both, the HMI first. In an existing project with a connected HMI and a SCADA that is not connected yet, the builder asks which one to build.
- The soda ash page is centred on a large screen. Pages on 1366 x 768 panels are unchanged.
- The wiring decides the valve type: a command without feedbacks is a solenoid (SOL), openedFB and closedFB make it a MOV, with one or two outputs. A type that differs in the list is corrected with a warning.
- A valve with only one of the two feedbacks is reported as a wrong entry when the tags list is read, before anything is built. The FAT page and Integrate remotes now show such errors at once too.
- TIA Portal does not let the builder rename the runtime: it stays HMI_RT_1 until you type a name.

## v10.7.15

- New rule: a VFD with a speed reference (AO) but no speed feedback (AI) now gets its scaling block too, with its aoCMD tag on the IN pin. The % on the HMI and the Modbus speed register show the requested speed instead of always 0. No AI tag or address is made.
- The network comment and the check before the build say that this % is the requested speed, not a measured one.
- VFDs with AI and AO, and FCV valves, are built as before.

## v10.7.14

- Fixed: a remote build on a classic S7-1200 with clock memory on stopped with 'An attempt was made to create an object that already exists'. TIA's own Clock_1Hz is now recognised and used, and no 1 Hz block is made.
- secondClock and clockMemory that are already in another tag table are used, not created again.
- Fixed: the rows of the notification list (the bell) had white text on a light background and could not be read.

## v10.7.13

- Fixed: when TIA would not let the main OB be read, its calls were taken as missing and could be added a second time. Now no call is added and the log says so. In v10.7.12 this affected Remote PLCs and Check main OB.
- Remote PLC builds add the equipment calls after the communication instance blocks, so the main OB compiles and can be read.
- A remote PLC without a tags list now asks before building: the main PLC gets the link only, no devices, blocks or calls.

## v10.7.12

- New "Plant reset" tick on an existing project. It writes FC reset over every device of the PLC, the ones from remote PLCs included, and calls it in the main OB. Build it once all the remote PLCs and your own blocks are in. Lines added by hand inside reset are lost when it is written again.
- Before reset is written, db_sequence.hmiReset is checked. A missing sequence block, db_sequence or hmiReset is added first; an existing sequence keeps its networks. This fixes: Tag "db_sequence".hmiReset not defined.
- Adding or updating a remote PLC no longer rewrites reset and no longer asks to rewrite the alarms. Use Plant reset and Alarms + Events afterwards.
- Adding or updating a remote PLC now calls the equipment blocks (motors, valves, switches, instruments ...) in the main OB when nothing calls them yet. Without the call the remote devices did not run on a main PLC that had no equipment of its own.
- New "Check main OB" button: adds the calls of equipment blocks that nothing calls yet and puts the output override back as the last network. Your networks and the calls already there are not changed.
- Remote PLC builds use the 1 Hz bit the PLC already has, also when its tag is not called Clock_1Hz. A 1 Hz block is still made only for a CPU without clock memory.

## v10.7.11

- Fixed the PLC hardware page of a redundant (R/H) station. On a CPU 1517H-3 PN the REDUNDANT LED reads 0 even in RUN-Redundant, so the backup CPU showed orange, RUN-REDUNDANT stayed grey and the changeover was always refused. The system now also counts as redundant when a primary is known, both CPUs are steadily in RUN and both MAINT LEDs are off. The LED check stays as a second way in. An open PROFINET ring lights MAINT, so the system then reads "not redundant" on purpose.
- Fixed the Ethernet port lamps of an R/H station. All 3 ports of both CPUs showed green with only 1 cable plugged, because the LED of a port is not a LINK LED. The CPU ports are now read like the ports of the IO devices (record 16#802A: a partner detected on the port), one port per job.
- A CPU that is not R/H keeps its previous port read.
- Please regenerate and download the diagnostics block of an existing R/H project to get both fixes.

## v10.7.10

- Fixed the Check for updates button on the About page. In v10.7.8 and v10.7.9 it called a function that does not exist and showed "Unexpected error ... has no attribute 'check_for_updates'", and the button stayed disabled. It now runs the real update check.
- The button is also given back if the update setup dialog is cancelled, so it can no longer stay disabled.
- A new test makes sure the About page only calls update functions that exist.

## v10.7.9

- About page tuned: larger text and icons so the boxes are filled, the tabs card now uses all the spare window height (no empty band under the page), and the copyright and trademark lines sit in a small centred footer at the bottom.
- About page: a github.com/mo-automates button (GitHub logo) next to Check for updates.
- About page: the What's new tab and the release lineage now describe this release instead of v10.7.5 to v10.7.7.

## v10.7.8

- About page redesigned: hero with the Check for updates button, four numbers, and four tabs (Capabilities, What's new, Architecture, System and licence). One spacing scale, red feature icons on neutral tiles, no scroll bar on a 1366x768 screen, light and dark themes.
- Dark theme: the logo's inner mark was near-black and disappeared on a dark card; it now draws in the theme text colour.
- After a build, the add-on ticks and the HMI card tick are cleared, and an HMI-only build returns to the Home page, as a full build already did.

## v10.7.7

- Bundled the TIA V18 standard library (veolia_std.al18) in assets/std/std_v18.zip so it extracts automatically to %APPDATA%\TIAGenerator\std on V18 machines.
- Fixed V18 faceplate type resolution in core/hmi_faceplates.py (sync_versions now maps pumpRight -> pump, valve -> valveTrans, and missing switch variants -> lowSwitch/highSwitch when using the V18 library).
- Fixed main.py refresh_std_library() so Equipment faceplates checkboxes unlock immediately after refreshing the standard library without re-reading the PLC.

## v10.7.6

- HMI pages: the Remote PLC pages row is shown only when the PLC that was read has remote PLCs. Before, it was offered for every PLC that had diagnostics. A hidden row is never built.
- HMI choices reorganised into clear groups: "Alarms without pages" (Alarm + event definitions only; ticking Alarms + Events pages already includes them) and "HMI tag handling" (Keep my existing HMI tags). The tag option now says it applies to everything built in that run: an existing HMI tag is left as it is and a missing one is added; untick it to also re-point existing tags to the PLC.
- TIA V18/V19 faceplate guard: standard library paths are now per TIA version (.al18/.al19/.al20/.al21), and Equipment faceplates are greyed out on V18/V19 with a clear note when no matching V18/V19 standard library exists yet.
- Auto-updater security: latest.json is now signed with the owner's Ed25519 private key and verified against the app's public key before any update is accepted.

## v10.7.5

- Fixed blank rows in the hardware catalog for articles that TIA gives no type name (about 7 % of the catalog: the V2.0 signal modules such as 6ES7 223-1BL32-0XB0, the S7-300 interface modules, media modules ...). v10.7.4 only covered a missing article number. The row now shows the start of the description, or the article number when there is none. The same name is used in the details panel, in "Added ..." and in My hardware.
- HMI choices renamed so each says what it does: "Alarm + event definitions only" (definitions and missing tags, no page) and "Keep my existing HMI tags" (pages are built, your HMI tags are never changed or removed, missing ones are added; untick to create and update all tags). Before: "Alarm + event definitions" and "Pages only - don't touch existing HMI tags".
- Reading a PLC now writes one line to the activity log saying whether its diagnostics were found, and why the PLC I/O racks, Network and Remote PLC pages are offered or greyed.

## v10.7.4

- Fixed blk_mixer_cycle call in sequence (lad_writer.py) to match the updated lucid_ interface (Cycle/On_Time as DInt, Time_Unit as Int, internal TIMER, no obsolete RT/TIMER pins).
- Fixed Add equipment blocking on spare channels (*_spare tags are no longer counted as used and are cleanly replaced when assigning new tags).
- Fixed blank rows in the hardware catalog when older V1.0 modules have empty article numbers.
- Fixed New project 5 Add-ons vertical spacing so bottom spinboxes are not clipped on 1366x768 screens.
- TIA V18 compatibility: lad_writer uses StructuredText/v3 on TIA V18 (v4 on V19+), and scl_writer uses the active TIA version header instead of hardcoded V20.
- Auto-updater: reads latest.json directly from GitHub Releases CDN (no 60 req/hr API rate limit), shows non-modal startup prompt, and keeps the previous .exe in %LOCALAPPDATA%\TIAGenerator for rollback.

## v10.7.3

- Fixed TIA Portal V18 import of V20 process unit XML templates (blk_filter, blk_filter_statistics, etc.): rewrites Engineering version and StructuredText/FlgNet schema versions to match the target TIA Portal version on fallback.

## v10.7.2

- Fixed blank green chips in the HMI build confirmation dialog so the selected HMI page names are shown properly.

## v10.7.1

- Fixed TIA Portal V18 compatibility: guarded V19+ Openness security types (PlcAccessControlConfiguration, PlcMasterSecretConfigurator, PlcAccessLevelProvider) in core/hw_builder.py and core/openness.py so builds on TIA V18 no longer fail.

## v10.7.0

- GitHub Releases auto-updater with SHA-256 integrity verification, HTTPS-only enforcement, and in-place self-replace + restart.
- Standardized executable filename ("TIA Structure Builder.exe") so Desktop shortcuts stay clean across updates.
- Dark Windows 10/11 title bar support.
- Redesigned update dialogs to match the app's frameless card sheets and tightened About page spacing for 1366x768 screens.
- Compiled to native machine code (Nuitka) with AES-256-GCM encrypted block library (assets/res.bin).

## v10.6.8

- Auto-update verification build (v10.6.7 -> v10.6.8).

## v10.6.7

- Fixed PyInstaller relaunch DLL error by stripping _PYI_*, _MEI*, and temp PATH entries from the updater child environment.
- Standardized release asset name to "TIA Structure Builder.exe" and added automatic normalization of old versioned Desktop filenames on update.

## v10.6.6

- Auto-update verification build (v10.6.5 -> v10.6.6).

## v10.6.5

- Fixed self-update relaunch on Windows: removed invalid DETACHED_PROCESS + CREATE_NO_WINDOW combination, stripped onefile parent env vars, replaced timeout.exe with ping sleep, and added %LOCALAPPDATA%\TIAGenerator\update.log.

## v10.6.4

- Fixed Msg.information() and Msg.warning() 3-argument call in ui_updater so "You are up to date" toast and update warnings render cleanly without crashing.

## v10.6.3

- Fixed Nuitka onefile self-update: targets the real outer .exe path (NUITKA_ONEFILE_BINARY / sys.argv[0]) and retries file replacement until the bootstrapper releases its lock, so the updated app relaunches automatically in place.

## v10.6.2

- Dark title bar fix for Windows 10 (DWM dark mode caption enabled).
- About page spacing tightened so "What it does" items never overlap on 1366x768 screens.
- Update dialogs ("Up to Date", "Update Available", "GitHub Settings") redesigned to match the app's frameless card sheets.

## v10.6.1

Secured (Nuitka) release of the 10.6 trials b to d.

- HMI pane picks like PLC blocks: no master tick, nothing pre-ticked, greyed rows never look picked;
  Detect HMI and an 'HMI tools' menu (branding, NotoSC font, standard library) on the heading line.
- Process units rows match PLC blocks; what the PLC has is shown as a pill; no empty line before a read.
- Top menus regrouped into sub menus in plain words; a greyed item says what it waits for.
- Fixed: menu items that take an argument (Find the HMI, Sample files) did nothing.
- About: two balanced columns filling the page, What's new lists this version only.

## v10.6.0

## FAT build - its own wizard
- Sidebar > FAT build: three steps of its own (Hardware, Tags, Check and build). It never sends you to New project.
- Hardware: pick from the TIA catalog or upload the hardware list (same dialog as New project). Every PLC is standalone.
- Tags: per PLC, "No tags list - use the PLC addresses as the tags" (the default, never a dead end) or "I have a tags list".
- PLC: the hardware, the network, a tag on every channel and the test-mode block (DO / AO override). With a tags list also
  the equipment blocks with their pins. No startup library, reset or alarms blocks on a PLC with no equipment.
- HMI: the login page and the PLC I/O pages (every DI, DO, AI, AO live; DO and AO overridable); with a tags list the
  equipment pages too. No alarm pages.
- Fixed: the HMI part never followed the PLC (New project's ticks switched it off); 'Tag "db_sequence".hmiReset not
  defined' on a PLC with no equipment.

## Existing project
- Process units and HMI are rows like PLC blocks: icon, name, one line, two columns.
- Process units: the number is how many NEW to add ("+ 0"), what the PLC has is shown beside it. A read never selects
  anything, so the count beside Process units stays 0.

## Hardware dialog
- Description and device names read from the left; short values stay centred.

## Removed
- Tag extraction from P&ID / wiring PDFs (the owner: not reliable enough offline).

## Not done yet
- Analog channels 4-20 mA: needs one read of the card parameters from a real TIA project first.

## v10.5.0

## Existing project
- Pump statistics, flow statistics (was 'Flow totalizers') and package statistics are three separate ticks. Only the ticked ones are built.
- Build order: process units, then the statistics, then Hubgrade and Modbus - so Hubgrade and Modbus carry the tags of every statistics block this build made.
- The side menu (PLC blocks, Process units, HMI, Options) runs the full height of the page.
- Diagnostics and test mode explained in plain words.
- Standard library refresh lists every type (it stopped at 12).
- After a read nothing is ticked any more - the pills say what is missing, you tick what to build.
- Process units card and the HMI section revamped: names wrap instead of '...', the PLC's units in plain text (not red), HMI tools under their own heading, 'Alarms and tags' as one even section.

## New: FAT build (sidebar)
- Three steps for factory acceptance tests: hardware (catalogue or sample list), tags (the tags document, or none - the PLC addresses), and the build.
- 'Open New project' sets New project up for FAT: diagnostics + test mode, the alarm Words, HMI login / alarms / I/O racks (DO and AO overridable). No Hubgrade, Modbus or statistics.

## Style
- User menu > Theme > Style: Classic or Veolia VDS (the Veolia Design System guide: red #ED1C24, page #F5F6F8, black secondary buttons, white header). Used from the next start.

## Block library (from the lucid_ main PLC, 16 Dec)
- blk_motor, blk_valve, blk_switch, blk_scalling, blk_changeover, udtMotor, udtValve, blk_mixer_cycle, blk_timer, blk_local_time updated to the PLC's versions (SIM guards, clamped scaling, valve reset order).
- blk_filter and blk_filter_statistics ship as the built-in filter units.
- Soda ash kept at v0.4 (the PLC has v0.3). The previous files are in docs/templates_before_v10.5.

## v10.4.10

## Modbus: the MB_SERVER version the project has
On lucid_ (1517H, MODBUS TCP V6.0 = MB_SERVER V5.3) the Modbus rebuild stopped: TIA refused db_mb_server with
"The 'MB_SERVER V5.1' data type is not supported on this CPU or by the current library version". The builder tried
versions oldest-known first and had drawn a V5.1 box before.
- The versions are tried newest first (6.1 ... 5.3 ... 1.0).
- When TIA refuses the source's db_mb_server, the instance is made from the MB_SERVER the project's Instructions
  card has selected, and the rest of the Modbus source is generated again without it.

## The project you pick is the one read
With two TIA Portals open, the first in the list (DailyAttendance) was read at once while lucid_ was wanted.
- The project chosen before stays chosen after Refresh.
- With several open and none chosen yet, nothing is read until you pick one.

Not yet run on real TIA. Tests: 577 passed.

## v10.4.9

## Filter statistics: the DBs you renamed are used
On lucid_ the Hubgrade build stopped with 176 compile errors in hubgrade_assingments. It mapped db_sf_1, db_sf_2,
db_cf_1 and db_cf_2, but the PLC has db_MF1500A, db_MF1500B, db_CF1500A and db_CF1500B.
- A unit's statistics DB is now db_<unit name> when the canonical db_sf_<n> / db_cf_<n> is not in the PLC.
  Package statistics uses the same name, so no second DB is made beside yours.

## Filter states: alarms, events, Hubgrade and Modbus
The filters are read from db_sequence as the PLC names them (the blk_filter statics), and only when blk_filter has
the 'status' and 'bw_seq' outputs. Status: 1 standby, 2 in service, 3 waiting for backwash, 4 in backwash,
5 out of service, 6 paused (low tank level).
- HMI alarms: <filter>_filter_out_of_service (status 5), one per filter, in Word(s) after every other alarm Word,
  so no existing alarm moves.
- Events: every state of every filter and its backwash steps (drain, air scour, backwash, rinse).
- Hubgrade: an alarm Word "filters out of service", one bit per filter.
- Hubgrade and Modbus: a filter's status register carries the number -> text legend in its label / comment.
Not yet run on real TIA.

Tests: 577 passed.

## v10.4.8

## Soda ash dosing pumps: the page matches the logic
The soda ash page drew DP01 / DP02 while the PLC had the dosing pumps as P1701 / P1702 (lucid_) - the faceplates
pointed at tags that do not exist.
- `soda_ash.dosing_pumps()` finds the PLC's own dosing pumps by their description `soda_ash_dosing_pump_<n>`;
  DP01 / DP02 only when no pump has that description.
- The soda ash page places those faceplates and labels them ("P1701 | P1702"); the log names the pumps used.
- The changeover Start (MultiFlo feed pump running, LT01 LL lockout) is now wired for those pumps too - before, it
  was only for pumps named DP01 / DP02.

## NotoSC font pass: faster, and Esc stops it
On lucid_ (227 pages) the pass took ~5 min per page and 11 min for a page that did not open; Esc did not stop it.
- Esc is watched every 0.1 s and stops the pass inside a page too; the pages not done are named.
- A screen that does not open is not tried again; the wait for an editor is at most 90 s in all.
- TIA's toolbar, tree and window switcher are remembered instead of searched again for every step.
- Each screen's editor is closed (Ctrl+F4) when its font is done - TIA slowed with every editor left open.
  Not yet measured on real TIA.
- Each page logs how long it took.

Tests: 570 passed.

## v10.4.7

## Soda ash: find the chemical PLC, confirm it, check before writing
On lucid_ (29 Nov), two soda ash runs failed. One ran on the main PLC without the chemical devices. The other ran
on the chemical PLC itself and added the startup library and db_localTime before it stopped, even though it said
"Nothing was changed".

**Now, when Process units includes soda ash:**
1. The builder reads the project and lists every PLC whose name has `soda_ash`, `sodaash` or `chemical` in it
   (ignoring case, `_`, `-` and spaces). This works for any OEM project, not only lucid_.
2. You pick the one that has the package. Nothing is picked for you: lucid_ has a gwtp and an iwwtp chemical PLC.
3. If the PLC you picked is not linked to the main PLC yet, Remote PLCs opens. Link it with its tags list, then run
   Process units again.
   If it is linked, the builder asks whether its tags are the same. "Update the tags" opens Remote PLCs: pick it,
   choose Tags… with the new list, integrate, then run Process units again.
4. If you started it on the chemical PLC itself, it stops and tells you to select the main PLC.
5. The link and device check is the first step after connecting, before the backup, the clock, the library, local
   time and the statistics. When it stops, the project is really unchanged.

The soda ash process unit still comes after Hubgrade, Modbus and diagnostics, before the HMI alarms (they need the
soda ash block). The HMI pages come after the PLC part. The override guard still runs last.

## OB1: diagnostics and the override are never added twice
On lucid_, the 16:53 Add-ons run added `plc_diagnostics` and `output_override` again: the owner's networks with the
same calls had other titles. OB1 then called `overrides` twice, and the 17:48 Remote PLCs run stopped at the guard.
- Add-ons now adds only the calls OB1 does not have yet.
- The guard: `overrides` called twice, each alone in its own network, gets one call kept as the last network. If any
  of those calls shares a network with other logic, the build stops and says so.

## Hubgrade: 36 compile errors in hubgrade_assingments (lucid_, 29 Nov)
- **P1701 / P1702 had no statistics.** Pump statistics looked for an existing DB whose name *ends with* the tag, so
  P1701 took `db_DP1701` (another pump's). Now the tag must be the whole last part of the name.
- **Hubgrade guessed `db_<TAG>`.** It now reads the statistics from the DB the build resolved, and on an existing
  PLC leaves out a device that has none, instead of naming a DB that is not there.
- **An older `blk_soda_ash` in the PLC.** The sequence call, the wiring and Hubgrade were written for the current
  block, so its 4 newer outputs were missing. With soda ash in the build, an older block is now updated to the
  current one, and its call is written again. The old block is in the backup of the run.
- **Unit pins come from the PLC.** Hubgrade, Modbus and the sequence calls read every unit block's pins from the
  PLC being built, so they never name a member the PLC does not have.

**Still open**
- The soda ash device list (M01..M05, DP01/DP02, SV01, LT01, LSLL01, PSH01, FSL01) and the link tag
  `Q1_1_lucid_gwtp_chemical_plc` are still fixed in `core/soda_ash.py`. Extra dosing pumps are not offered yet.
- Not yet run against a real TIA project.

- New tests in `tests/test_v1047_soda_target.py`.

## v10.4.6

## Safety: the output override is always the last network of OB1
On lucid_ a relay chattered and a breaker burnt while an output was taken over from the HMI.

**The cause.**
- In OB1 the `overrides` call sat in network 3 (together with `diagnostics`).
- `instances` (network 7) ran after it, and `blk_motor` wrote `AG1401_startCMD` (%Q72.6) back.
- So the override and the motor block took turns on the same output.

**Fixed on lucid_ by the owner.** `overrides` now has its own network at the end of OB1 (network 22).

**The builder now checks this on every build.** It runs on full builds, add-ons, adding equipment, remote PLCs,
Modbus and compile-only builds, before the compile.

| What it finds | What it does |
|---|---|
| `overrides` alone in the last network | Nothing. The log says so. |
| `overrides` alone, but networks with logic after it | Moves that network to the end. |
| `overrides` shares its network with `diagnostics` only (the lucid_ layout) | Puts the diagnostics call back where it was and the override in a network of its own at the end. |
| `overrides` shares its network with any other logic, or is called twice | Changes nothing in OB1. The build stops with a SAFETY message that says what to move. It is never reported done. |

Empty `//` networks after the override do not count.

- New tests in `tests/test_v1046_override_last.py`, including the lucid_ layout.
- Not yet run against a real TIA project.

## v10.4.5

## Fixed from the owner's run on lucid_ (Valves + Pages only, v10.4.4)
- **Only 1 of 31 valves was placed. Fixed.**
  - The faceplate reader cut the PLC's valves block after the first device: each device carries its own nested
    sections, and a shortcut in the reader stopped at the first one.
  - It now reads the block section by depth, the same way the alarm texts already do. All devices are found.
  - A test reads 31 valves.
- **The summary said what was checked, not what was done. Fixed.**
  - "HMI tags added" counts only the new tags; the line under it says how many were already there and untouched.
  - The alarms count includes the remote-link alarms.
  - "N valve faceplate(s) added (of 31; M already on the page)".
  - Parts the build did not touch are left out; there is no "Login: not built this time" any more.
- **Valves alone no longer reads what it does not need.**
  - The network, the remote PLCs and the R/H pair are read only when the racks, Network or Remote PLC pages are
    ticked.
  - Without those reads no remote-link alarm is touched.
  - With 'Pages only', a tag that is there is never changed. Only a tag the ticked items need is added, to its own
    table.
- **Faceplate label (SV141 refused 'set_Text'). Fixed.** The label is now written as formatted text, as every text
  box is; plain text was refused. If a type still refuses it, it is skipped without a note. The label's font comes
  from your library and is not touched.
- **The equipment page has no header at all (the owner's decision).**
  - No banner, logo, tab bar, power button, heading or footer.
  - One bar per kind ("Valves (31)") and the faceplates, from the top of the screen; you move them where you want.
  - An equipment-only build changes no other page.
  - Overflow goes on equipment_2, equipment_3 ... with small Back / Next page buttons at the bottom right.
  - **The tag under each faceplate stays** (you find and move them by it). It sits 4 px below the faceplate and
    never covers it. It is one of the app's own texts, so the NotoSC pass sets its font.- **NotoSC pass made sturdier.** The owner's run failed with error -2146233083: TIA was too busy to answer.
  - Every step is tried again while TIA is busy, and each screen gets a second go.
  - It waits up to 90 s for a big screen to open in the editor.
  - Faceplates are taken out of the selection, so their library font stays.
  - The check clicks one of the app's own texts and reads the font box. With a faceplate in the selection the box
    stays empty, so a whole-selection check could fail.
  - A failure is logged in words, for example "TIA Portal did not answer in time (it was busy) - press Apply NotoSC
    font to HMI pages again". The raw error code is no longer shown.
  - "Apply NotoSC font" is now "Apply NotoSC font to HMI pages".

## While the app drives the mouse and keyboard (the NotoSC pass)
- **A big banner across the top of the screen:** "The app is controlling the mouse and keyboard - don't touch
  them", the step ("Setting NotoSC on equipment - page 2 of 5") and "Press Esc to stop".
  - It is always on top and click-through: it never takes the focus and never catches a click meant for TIA.
  - It goes away when the pass ends, fails or is stopped.
- **The mouse cursor is a red ring while the app is in control.**
  - It is always given back: at the end of the pass, on an error, when the job process exits, and by the app when
    the job is over.
- **Esc stops the pass between two screens.** The screens not done are named in the log.

## About page
- 'What's new' shows 10.4.5, 10.4.4 and 10.4.3, newest first.

## Progress bar
- The bar stops at the end of the running step. It shows 100 % only when the job has really finished; before, it
  showed 100 % while the events were still being written.
- **Time left:** "Estimating the time left" until the bar has moved. Before, "About 24:13 left" showed at 0 % after
  1:14, taken from past jobs.

## Popups - nothing cut off (the owner: 'rectified all over the application popups')
- **Build card, NOW line:** wraps to two lines. A longer line ends at a whole word with "…"; Show details has all
  of it. Before, it was cut mid-word.
- **Build card, footer:** "Everything else is locked until the build ends." wraps beside Cancel and never runs
  under it.
- **Checked by a test:** the main popups are built at their default size, and no label may be cut. The popups:
  - the message sheet and the pick sheet (Detect HMI),
  - the build card,
  - Type them in, Branding, Activate, Owner login, Remote PLCs and Add role.

## Existing project page - polished (design critique)
- **One-line pane headings.** The heading and its short line sit side by side; before they took two lines.
- **The project card** has no 'TIA Portal project' title and less padding.
- **PLC blocks:** two columns when the pane is wide enough, one otherwise. Descriptions wrap instead of being cut.
- **Counts in the side list** use the app's own oval badge.
- **The selected section** is a quiet tint with its name in red. Before, it had a red bar down its left side.
- **Corners:** the pick rows and the side list have the 6 px corners of the app's other rows and cards.
- **HMI pane:**
  - The four actions are the app's normal buttons at their own size, in one left-aligned line that wraps only
    when the pane is too narrow.
  - 'Build with Add to the PLC' sits on the heading line.
  - Pages are three to a line and Equipment faceplates four to a line.
  - HMI alarms only and 'Pages only - don't touch existing HMI tags' sit side by side.
  - At 1360 x 880 the whole pane fits without scrolling.

## v10.4.4

## Existing project page - revamped (the owner: 'everything on this page is looking so clustered')
- **Project and PLC on one line.** Project, PLC, Refresh and Hardware share a line; the add-ons below get the room.
- **The add-ons as a side list with roomy panes.** On the left: PLC blocks, Process units, HMI, Options.
  - A red count beside each section says how many of its ticks are on.
  - The selected section has a red bar on its left.
  - Its options fill the pane on the right. The old small scroll box with everything squeezed into it is gone.
    In a very short window the pane scrolls as a whole.
- **One primary action.** "Add to the PLC" stands alone at the bottom right. On its left is one line saying what it
  will build.
- **Every action sits with what it acts on.** Before, seven buttons shared one row and their labels were cut off
  ("Apply NotoSC fo", "Refresh standard li", "Add to the PL").
  - **PLC blocks** pane: Add equipment…, Remote PLCs…
  - **HMI** pane, on their own lines under its heading, two by two: Detect HMI…, Apply NotoSC font, Branding…,
    Refresh standard library.
  - **Process units** pane: the Process units tick, and under it the quantities of each unit.
  - **Options** pane: Cyclic interrupt and Modbus analog factor. A line under each says what it does; that text was
    a tooltip before.
- **Pick rows instead of tick grids.** Every add-on and every HMI choice is a full-width row: click anywhere on it.
  - A ticked row turns the accent tint with an accent border.
  - Grey, square corners, a quiet hover.
  - The HMI groups (Pages, Equipment faceplates, HMI alarms only, Tags) are pick rows, three to a line, each group's
    line of what it does under it. They stay in view and are greyed until 'Build HMI pages with Add to the PLC' is
    ticked. Before, they appeared and disappeared.
- **No tooltips on the page.** What a control does is written next to it.
- Checked by rendering the page at 1360 and 1100 px wide: no label is cut off.
- Every option and action of v10.4.3 is still there. Only its place changed.

## dist folder tidied
- At the top of dist: the v10.4.4 trial, TIA Key Generator.exe and the Release history folder.
- The older v10.4.2 and v10.4.3 exes moved into Release history; nothing was deleted.
- v10.4.3 trial c was running when the folder was tidied, so it stays at the top of dist until it is closed.

## 'Screens only' made clear (the owner did not understand it)
- Now **'Pages only - don't touch existing HMI tags'**: an on/off row of its own, no TAGS heading, one line under it:
  'Missing tags are still added to their own table. Untick to create/update all tags too.'
- What it does is unchanged.

## v10.4.3

## HMI choices - redesigned (the owner: 'my page has become too crowded')
- **Three groups instead of one grid of ticks.** On the HMI pages card (Existing project) and on the Detect HMI sheet:
  - **Pages:** Login, Alarms + Events pages, PLC I/O racks, Network page, Remote PLC pages, Soda ash graphics page.
  - **Equipment faceplates:** Pumps, Valves, Instruments, Switches - a tick per kind.
  - **HMI alarms only:** Alarm + event definitions. No screen is written.
- Each group has a caption over its ticks and one line under them that says what a tick does.
- A greyed page says why in that line ('needs Diagnostics and test mode'). There are no tooltips any more.
- Every tick is built on its own. Tick only Valves, and only the valve faceplates and their missing tags are added.

## Add only what is missing
- **Equipment faceplates per kind, without a tags file.** The devices come from the PLC's instance FBs (motors /
  valves / instruments / switches), with their comments as the description.
  - A device with a `<TAG>_feedback_HMI` member is a VFD pump / FCV and gets the % box.
- **An existing equipment page is added to, never rebuilt.**
  - A device that already has a faceplate on any equipment page is not placed again. The app finds it by its name
    ('TAG - description' or 'TAG'), its tag label, its space, or its udt.
  - The new faceplates go under the lowest item of the last equipment page, a section per kind.
  - Nothing on the page is deleted or moved.
  - What does not fit goes on a new page `equipment_<n>`, with a **Next page / Back** button between the pages.
- **No equipment page yet:** it is made as before (v10.4.1), with its tab.
- **Add equipment** (a tags file, or the devices typed in) now uses the same rule when the page is already there.
- **HMI tags that exist are left alone.** A missing one goes into the same table as the rest of its kind:
  - motors / valves / instruments / switches,
  - remote_soda_ash,
  - alarms and events.
  Before, the soda ash, alarms and events tables were cleaned, and a tag that read a different PLC tag was made again.

## Soda ash graphics page
- If the HMI already has `soda_ash`, it is left exactly as it is: its items, its tab bar and its setpoints popup.
  The graphics go on a second page, `soda_ash_2` (tab 'Soda ash 2'), in panels_process.
- Both pages share the same tags. Only the missing ones are added to remote_soda_ash.
- A later build makes `soda_ash_2` again. As on every builder page, objects of your own on it stay.

## Black display boxes
- **Every dark display is RGB 28,28,31, with a border of the same colour, width 1.** That covers:
  - the VFD / FCV % box on the equipment page,
  - the soda ash values and setpoint / timer boxes,
  - the IO fields of the plc_ios and remote PLC pages,
  - the dark table cells on the plc_ios and remote PLC pages.
  Before, they were 51,51,51 with a 150,150,150 border.
- **Height 25** for string and number fields (the soda ash fields were 23).
- The text stays cyan (0,255,255), 15 pt bold.
- The '%' or unit box is 35 x 25 over the right end of the field, 15 pt bold. The soda ash units were 13 pt.
- The plc_ios and remote PLC pages keep their layout and sizes.

## Screens only
- **A fourth group, Tags: 'Screens only - keep the HMI tags'.** Unticked, a build does tags + screens as before.
- Ticked, the ticked screens are built (plc_ios, remote PLC, network, login, alarms / events, equipment, soda ash)
  and no HMI tag is changed or removed.
  - plc_ios: a tag that is there stays, even when it reads a different PLC tag. Before, it was made again.
  - The login tags that are there stay as they are.
  - A missing tag is added, to its own table.

## NotoSC font - through TIA's own editor
- **Openness cannot set NotoSC, so the builder does it the way the owner does by hand.** It selects every item of a
  screen in TIA's screen editor, types NotoSC into the toolbar's font box and presses Enter.
  - Why not Openness (measured on a scratch project):
    - The enum `HmiFontName` has only Arial, TimesNewRoman, SimSun and SiemensSans.
    - `Font.SetAttribute("Name", "NotoSC")` is refused.
    - Unified screens have no export / import, and `HmiScreen` is not `IShowable`.
    - NotoSC items read back as 'Arial'.
  - The app no longer writes Font.Name, so it can no longer force real Arial.
- **How a screen is reached:** through the project tree: the device, Screens, its folders, then a double click.
  The window switcher at the bottom must then name that screen.
- **When it runs:**
  - **Automatically after every HMI build**, on every screen and popup that build wrote, when TIA has a window.
    A TIA without a window logs: "font not applied - TIA has no window, press Apply NotoSC font".
  - **Apply NotoSC font** (Existing project page, next to Detect HMI). It covers the screens of the last HMI build
    of this session, else every screen that holds the builder's items.
- **Checked per screen.** Every item is selected again and the font box must read "NotoSC". The box shows a name
  only when all the items share it.
  - The log ends with "NotoSC applied on screens: ..., failed: ...", and names the reason for each failure.
- **Size and bold stay as the app set them.** Only the family is typed; the size box is a separate control.
- **Nothing is saved:** Ctrl+S is never sent. Save the project in TIA afterwards. The HMI build saved before the
  font pass, so the font change is the only unsaved part.
- Do not use the mouse or keyboard while the pass runs. It clicks in TIA.

### Proven on screen (scratch project in a visible TIA V20 started for the test, MTP1000 Unified)
- A screen with three texts and an IO field (9 pt normal, 15 pt bold, 12 pt normal, 15 pt bold).
  The font box went from "Siemens Sans" to "NotoSC", and the texts redraw in NotoSC.
  Openness afterwards: sizes and weights unchanged. The family reads 'Arial', as on the owner's own NotoSC items.
- The full job, run as the app runs it:
  - probe2 at the top of Screens: applied.
  - probe4 inside a folder (panels_test): applied, its 13 pt kept.
  - A screen that does not exist: logged as failed.
- A screen with a rectangle, a line, a text and a heading bar: applied.

### Not proven
- Faceplate containers. Their font box may stay empty with the rest selected; such a screen is then logged as
  failed, never passed silently.
- A large project tree that needs scrolling (lucid_ size), and two Unified HMIs in one project.
- A device inside a device group folder: it is not found, and is logged as failed.
- The whole pass from inside the built exe after a real HMI build. The pass is proven from the source tree.
## Kept from v10.4.2
- A builder page (login, alarms, events ...) that holds objects of your own is never replaced. It is left out of
  the build and named in the log.

## Not proven on real TIA yet
- The equipment pages are read through Openness: the item names, Top / Height, and the faceplate's
  `Interface.Find('udt').Value`. If TIA does not give the udt, the item names are used instead.
- The Next page / Back buttons on the equipment pages.
- A second soda ash page next to the owner's own `soda_ash` on lucid_. That needs a copy of lucid_; lucid_ itself is
  never saved.

## v10.4.2

## Hardware check
- **A card TIA placed at a different address no longer stops the build.**
  - Seen on a CPU 1215C DC/DC/DC with an SM 1232 AQ 4: the plan put the AQ card at %QW80, TIA put it at %QW84,
    and the build stopped with "HARDWARE OF ... NOT SUFFICIENT".
  - Now a signal whose planned channel is not on the PLC takes a free real channel of the same kind.
  - The log names every moved signal ("planned %QW80 is not on this PLC - moved to ...").
  - A real shortage still stops the build, as before.
- **Root cause fixed:** the planner put a 1215C's own AQ at %QW80. TIA puts it at %QW64.
- **The CPU's own 0-10 V AI and AQ (S7-1200) are never counted or used for a signal** (the owner: not a water-industry signal).
  They are still shown on the network page, plc_ios and the other pages. The log says 'not counted'.

## Hardware catalog (TIA Portal's 'Add new device' look)
- **Picture tiles left of the tree:** All, Controllers, HMI, PC systems, Distributed I/O, Network. A tile shows only that
  folder, opened.
- **Tree icons:** a folder icon on every folder, a device icon on every article.
- **Device picture:** the details pane shows a picture of the selected device, then Article no. and Version.
- The pictures are drawn by the app itself; no Siemens artwork is copied.
- Grey scale, square corners, no gradients (the owner: sharp, not soft).

## HMI faceplates - the owner's standard library (from lucid_)
- **The standard is lucid_'s project library.** It was read once from the open lucid_ (lucid_ was not saved or changed)
  and kept as the app's own global library: `%APPDATA%\TIAGenerator\std\veolia_std\veolia_std.al20`.
  It has 21 types: pumpRight / Left / Up / Down, valve, instrument, and lowlow / low / high / highhigh /
  presslow / presshigh / flow switch, plus the popup and udt folders. Only the default versions are kept.
- **Copied whole into the project before any faceplate is placed.** That includes all four pump directions, so a
  pump's direction is changed by drag and drop. Proven on a new project in a hidden TIA: 21 types, the same folders,
  and a second copy is harmless. The grey boxes came from types that were missing in the project.
- **Faceplates, the owner's way:**
  - Every pump is placed as **pumpRight**.
  - The switch type comes from the tag letters: LSLL lowlow, LSL low, LSH high, LSHH highhigh, PSL presslow,
    PSH presshigh, FS flow.
  - Name and label are `TAG - description`; a switch gets the tag alone.
  - Interface udt is the tag; an instrument also gets its Description.
  - The Activated script opens the popup whose version is read from the library.
- **VFD pumps and FCVs get the black % box:** the IO field 76 x 23 on `<TAG>_feedback_HMI`, with its HMI tag.
- **Add equipment:** the equipment page holds every device of the PLC. The new devices are added and the earlier
  faceplates stay. Before, the page was made from the new devices alone.
- **New project:** asks once whether to add the faceplates.
- **Refresh standard library** (Existing project page, beside Branding…): pick the open project (lucid_ is preselected)
  and its library becomes the standard again. That project is only read. The app shows the new versions, and every
  build after that uses them.
- **Add equipment without a tags file:** "Type them in" opens a table with Tag, Description and Type
  (DOL / VFD / MOV / SOL / FCV / Instrument / Switch; left empty, the tag prefix decides). Each device gets the
  standard signals of its type, and the same checks and the same IO-list fit as a tags document.
- A rebuild replaces only its own faceplates, found by name. A faceplate you placed yourself stays.

## HMI pages
- **Login:** the Username and Password labels stand above their boxes. In the runtime the typed name ran over the
  label (the owner's video).
- **Alarms and events:** the alarm control takes the owner's lucid_ look: 14 pt, rows of 28, padding 15, vertical white
  grid lines, alarm colours on whole rows, the toolbar shown.
- **% box:** 76 x 25, 15 pt bold NotoSC, format {F}, with a separate '%' text box 35 x 25 over its right end (lucid_ 01).
- The heartbeat moved into the footer, as a visible dot.
- A line is written twice and read back. If TIA keeps it elsewhere, the log says so.

## v10.4.1

Twelve bug hunters reviewed every feature, old and new, in four areas, three to an area. A picker merged their
reports and four fixers fixed the confirmed findings, each with tests. The full list, with rejected and
owner-only items, is in docs/arena_v10.4.1_verdict.md.

## Safer on an existing customer project
- **Remote PLC link:**
  - It deletes only its own connection DB, never the customer's other `*_Send_DB` / `*_Connection_DB` blocks.
  - Its OB1 backup is kept per project and is taken only while CONNECT is wired.
  - A failed link step puts OB1 and the connection DBs back on both PLCs.
  - It saves only after a clean compile.
- **Moving a block:** a block that cannot be moved goes back where it was instead of being lost.
- **OB1:** an unreadable `main_*` OB1 is never taken as the builder's own.
- **Add-ons:** a backup that fails stops the rewrite, and single instance DBs are backed up too.
- **Connection IDs:** taken from the IDs really in use, so two links cannot share one.
- **HMI rebuild:** only builder items (`io_`) are ever deleted. A page you moved to another folder is kept.
  Your own alarms and `events` tags are left alone.

## PLC code
- **VFD / FCV without instruments:** they no longer point at a db_instruments that is never made.
- **FCV:** the open / close command outputs get the command, not the position compare.
- **DB names:** the changeovers and the reset FC use the PLC's real DB names.
- **CSV import:** a cp1252 (European / Gulf Excel) CSV is read correctly. "switches" is understood as a kind, and
  bits .8 / .9 are refused.
- **Tag export import:** a mismatched address kind is warned and skipped, and a duplicate signal is warned.
- **Soda ash:** devices the PLC lacks are left open instead of breaking the compile.
- **MBR units:** they no longer pick up vMBR valves.

## HMI
- **Faceplate popups:** they work with any description, including ones that contain quotes.
- **Header RESET:** its tag is always made.
- **Equipment page:** it splits into equipment_2, ... with tabs, labels fit long tags, and it builds without
  Diagnostics.
- **Soda ash page:** it scales to panels smaller than 1366 px. Its sub-tabs show only screens that exist.
- **Pictures:** they ship as tiagen_arrow / tiagen_logout, so they cannot collide with TIA's automatic names.
- **Headings:** the broken '·' character is fixed.

## The app
- **Hardware catalog:** redesigned like TIA Portal's, chosen from three designs.
  - It is a tree with article counts, live search and a details pane.
  - Keyboard: arrows, Enter adds, typing goes to search, Ctrl+F, Esc, and + / - for the quantity.
  - It remembers what was open during the session.
- **Cancel:** a running compile finishes first. A second press offers Force stop.
- **Licence:**
  - The machine is read once, so jobs start faster.
  - The status is re-checked before every job.
  - The expiry message explains a clock that once ran ahead.
  - The key generator cannot save a stale key.
- **Settings:** saved safely, and a damaged settings file is kept as `.bad`.
- **Dialogs:** they fit a 1366x768 screen, and quantities go up to 999.
- **Faceplate question:** Esc cancels it, and it is asked only when the PLC has an HMI.
- **Time saved:** it now counts HMI and Remote PLC builds.
- **About page:** brought up to date, with a "What's new in 10.4" column.

## Left for the owner (not changed)
- **Owner library blocks:**
  - blk_scalling gives 0.0 over and under range.
  - udtMotor FTRTime / FTSTime have no start value.
  - blk_motor resets FTR with the FTS flag, and rewrites the raw interlock.
- **Released DO on set/reset coils:** it keeps its forced value until the next set or reset. Plain coils are fine.
  An automatic restore would drop plain-coil outputs for one cycle, so it needs your call.
- **Logout:** it does not log off. This is your choice; it is on the secured-build checklist.

## v10.4.0

The owner's list of 23 Nov, worked through by the builder with a graphics expert, a debugger and a tester
(docs/v10.4_owner_checklist.md has every point and its proof).

## Soda ash (blk_soda_ash v0.3)
- M01 vibrator: off-delay after LSLL01 clears (sp_m01_off_delay_sec, HMI, INT seconds).
- M05 agitator: batch done and level H / HH -> after sp_m05_idle_sec it enters a mixer cycle (pause
  sp_m05_off_sec / run sp_m05_on_sec, forever); a new batch or standby returns it to its original logic.
- Dosing pumps DP01 / DP02 stay outside the block: ordinary motors on the changeover block, Start =
  (P1301 OR P1302 running) AND NOT the LT01 LL lockout (set at LL, released only when L is gone - no hammering).
- Soda ash is never built on a PLC without a remote PLC (no remote_tags_* table -> nothing changed).
- Setpoints popup carries the new times.

## HMI - the lucid_ look (docs/lucid_style_guide.md)
- Header RESET button, nav tabs 11 pt / gap 9 / 4 px underline, Dosing / Polymer / Soda Ash sub-tab bar.
- Soda ash page rebuilt from the owner's 07_chemical_soda_ash: his faceplates (pump 1.0.22, valveTrans, instrument,
  switches) linked by udt, his popup script, Graphic_124 arrows, DP01 | DP02, M05 mixer cycle lamp and times,
  tag table remote_soda_ash.
- Device HMI tags made in motors / valves / instruments / switches the owner's way (his own tags left alone).
- Logout is his picture (Graphic_114) and only changes to the login page.

## HMI fixes
- plc_ios: a lamp dot is hidden unless its tag is 1 - no green on inactive / bad-quality signals (all IO kinds).
- DO popup green is the design-system success colour (#00613B).
- A released AO force gives the program's value back in the same cycle.
- No tooltips anywhere.
- Plant events come through again (read from the events FB, not the instance DB).
- Login: the label stands beside the field - typed text never lies over 'username' / 'password'.

## Faceplate questions (the owner)
- Soda ash page ticked: "Add the HMI faceplates for the soda ash devices too?" - yes (default) places his
  faceplates; Page only keeps a labelled space of each faceplate's size.
- Add equipment: "Add their HMI faceplates?" - yes (default) puts the new devices' faceplates in rows on the
  generated HMI page 'equipment' (panels_process), each linked to its device tag and opening its popup;
  Tags only makes their HMI tags in motors / valves / instruments / switches and no page.

## Known limits (release advisor)
- Faceplate types are lucid_'s library versions; a project without them gets a labelled space and a note.
- Switch-port link lamps: bindings correct; the port record read needs an online check (#prdStatus).

## v10.3.4

- Branding: the style package is accepted when its hmi\ folder itself is picked, when manifest.json has a BOM,
  and when manifest.json is missing but the two hmi pictures are there ('the manifest is missing', the owner).
- Build card: the 'time left' was 166 minutes on a 5-minute HMI run - it measured from the start of the whole job
  while the bar had started again for the pages run. It now measures from where the bar last started and shows a
  time only from 15 % on ('Estimating the time left' before).
- Build card: the second HMI run (the pages after the alarms) showed its later steps as already done; they wait
  again now.
- Build card: the NOW line says what is happening in plain words ('Drawing the HMI page plc_ios_qw86', 'Made 429
  HMI tags for the plc_ios page'); compile warnings no longer flash there. The full lines stay in Show details.

- HMI branding (the owner): no banner any more. Every HMI gets the same black bar (as on lucid) with the logo in a
  white capsule and the tabs; only the logo changes - the style package's or your own, else the TIA Structure
  Builder logo. A logo that is already a white capsule is not put in a second one. The banner and bar-colour
  choices are gone from HMI branding.

## v10.3.3

- The HMI alarm and event tags are always made 'Cyclic in operation' (TIA V20 refused 'Cyclic continuous' -
  15 HMI compile errors).
- 'Activate encrypted transfer' of a new WinCC Unified panel: TIA V20 switches it on with no password. Openness
  V20 does not offer this setting (checked 21 Nov on HmiSoftware, its RuntimeSettings and every device item), so
  the app cannot untick it - set a password or untick it once in Runtime settings > General.

## v10.3.2

- Fixed: the HMI step reported 'the job ended without a result (exit 3)' although its work was done and the
  project saved. The job process could end while letting go of TIA Portal, before it sent its result. The
  result is now sent first.
- Fixed: a new project with 'Alarms + Events' got the alarm words but no events block (events / db_events)
  and no call of it in the main OB - only an existing PLC did. The HMI then had no events to make.

- Fixed: the events FB wrote `#events7.%X1 := "db_sequence".ESD` - an ESD nested inside a block of the
  sequence was taken for a plant bit, and the compile stopped. Only db_sequence's own members are used now.

- HMI plc_ios: when every card fits on one DIN rail, they go on one rail in the middle of the page; the analog
  cards get a rail of their own only when the first is full (the owner).
- HMI: the ON value button is a full dark green with white text (was pale green).
- Branding: the style package is found next to the exe or up to three folders above it (the test exe in dist
  and the protected exe missed it and used the builder logo).

- Fixed: the HMI alarm and event tags were set to 'Cyclic continuous', which TIA V20 refuses on these tags (15
  compile errors) - they are 'Cyclic in operation' now.

## v10.3.1

﻿# TIA Structure Builder v10.3.1

- Fixed: in the protected exe, the HMI step after a build stopped with "[WinError 2] The system cannot find the
  file specified". The exe started its helper process with a Python path that does not exist in a Nuitka
  build; it now starts itself. The PLC part was not affected (it fell back to running in the window).

## v10.3.0

﻿# TIA Structure Builder v10.3.0 (secured)

- Notifications (bell): the menu opens under the bell and stays inside the window; each tick sits right next to its text.
- Licence: a TIA job process checks the licence like the window does (it was a way around it).
- New logo on the key generator (rebuilt from assets).
- Protected build: native code (Nuitka), templates encrypted.
- dist: the exe, style_package (the HMI company look) and samples (the Excel samples); the key generator stays with the owner.

## v10.2.0

﻿# TIA Structure Builder v10.2.0

PLC
- Events: the "Alarms + Events" add-on also builds FB events / db_events (blk_db): motor running, auto, remote,
  maintenance, interlock bypass, simulation; valve opened / closed, auto, remote; instrument low / high warnings;
  plant bits of db_sequence when it has them. Written again whole on every rewrite. Called from main.
- Modbus rewrite: db_mb_server moves to Program resources only after main calls MB_SERVER (fixes "Missing instance DB").
- Main OB networks wait for "Finishing the main OB" while main calls blocks a rewrite rebuilds later (v10.1.3).

HMI
- Ticking Alarms + Events pages also writes the HMI alarms (table alarms) and the events (table events, class Event).
- Login tags go in their own table "login", no longer in plc_ios.
- Soda ash tags only when the Soda ash page is ticked; a soda-only run no longer makes the plc_ios tags.
- panels_popups/panels_plc_ios is made only when an I/O popup is written.
- Banner sync: every builder page on the HMI gets the same tab bar on every build.

App
- After a successful add-on build the ticks are cleared.

## v10.1.3

﻿# TIA Structure Builder v10.1.3

- Rewriting add-ons no longer stops with "Inconsistent blocks ... cannot be exported" on the main OB.
  The rewrite removes every ticked add-on first, so main still called blocks that were rebuilt later in the run.
  The main OB networks (Modbus calls and the old ones to take out) are now held back and done in a new step,
  "Finishing the main OB", once every block is built again.

## v10.1.2

﻿# TIA Structure Builder v10.1.2

- The reading card showed "Ready: done in 00:00: done in 00:16": it took the end of the job before as its title. It now
  says "Reading from TIA Portal".
- The sidebar no longer cuts the version to "v10.1.": the line wraps.
- A run with every add-on stopped at Modbus: TIA would not export the main OB ('inconsistent blocks'). The builder now compiles that block and the software once more and tries again. If it still fails, the build goes on with a WARNING naming the network to check.
- The stop card shows TIA's message only; its technical stack stays in the log.

## v10.1.1

﻿# TIA Structure Builder v10.1.1

## Existing project: the PLC side and the HMI side apart
- The add-on "HMI alarms" is now **Alarms**: the alarm Words in the PLC, and a discrete alarm on the HMI for every
  fault.
- A new card on the add-ons list, **HMI pages**, works like Process units but with a tick per page group: Login,
  PLC I/O racks + card popups, Alarms + Events, Network, Remote PLC pages, and Soda ash (shown only when the PLC has
  the soda ash unit). The ticks are remembered.
- What "Add to the PLC" does depends on the ticks:
  - **only add-ons ticked:** the PLC side only. No HMI question afterwards.
  - **add-ons and HMI pages ticked:** the PLC first, then the ticked pages straight after, with no question in between.
  - **only HMI pages ticked:** no PLC build, the HMI pages only.
- The discrete alarms on the HMI are written with the Alarms + Events pages, first.
- Detect HMI still opens its popup with the same page ticks.
- Diagnostics and test mode names the remote PLCs whose data it carries, when the PLC has any.

## The build card appears at once
- The moment a build, Fetch or Detect HMI starts, the card shows "Starting the build process" or "Starting the TIA
  reader". It stays until the job's own steps arrive; the new process takes a few seconds to start.

## After the PLC side
- With the HMI pages card not ticked, the PLC side is built first. Then one question: build the HMI side now? Yes opens the HMI popup with the page ticks; No leaves it there.

## v10.1.0

﻿# TIA Structure Builder v10.1.0

## Plain names (the owner)
- PLC: the alarm Words FB is now `alarms` (was hmi_alarms). Its instance is `db_alarms` (was db_hmi_alarms), in
  blk_db itself with no folder of its own.
- HMI tag table: `alarms` (was plc_alarms), with tags alarms1, alarms2 ... (were hmi_alarms1 ...).
- HMI pages:
  - `login`, `alarms`, `events`, `plant_network`;
  - the racks: `plc_ios` when there is one page, `plc_ios_1`, `plc_ios_2` ... when there are more;
  - the remote PLCs: `remote_plc` when there is one page, `remote_plc_1`, `remote_plc_2` ... when there are more;
  - the tabs and links follow.
- Unchanged: popups, the soda ash page and its table, the plc_ios tag table.

## After the login
- The HMI opens the `alarms` page after the login. To open another page, use HMI > "After login, open...". The
  choice is used on the next HMI build; a page that is not on the HMI falls back to alarms.

## Existing projects: renamed in place on the next build
- HMI:
  - the old pages are renamed (plc_login -> login, plc_ios_page_2 -> plc_ios_2 ...);
  - the table plc_alarms becomes alarms, its tags hmi_alarmsN become alarmsN and read db_alarms;
  - the alarms keep their tags.
- PLC: hmi_alarms / db_hmi_alarms and their main OB network are removed, then alarms / db_alarms are built whole again
  (the block was always written whole from its source). An older 'alarms' FB of v9.4 is retired first. If something
  of yours still uses it, nothing is touched and the log says so.
- A name TIA does not let change: the old object is removed and made new under the new name. A page that holds
  objects of yours is never removed.

## v9.10.0

﻿# TIA Structure Builder v9.10.0

## The window never talks to TIA
- Every TIA job runs in a short process of its own, one after the other:
  - Fetch (reading the PLC), Refresh, Detect HMI, Remote PLCs, a block's source;
  - the PLC build of an existing project;
  - the HMI alarms;
  - the HMI pages.
- Why: on 19-20 Nov every step worked from a separate process. TIA hung on the first new HMI page only when the window's
  own process had built the PLC before it, and closing the window freed TIA at once.
- The window shows each job's log and progress, and Cancel still works: a job that does not answer within 30 s is ended.

## Quantity boxes
- The mouse wheel no longer changes a quantity. Click or type it.

## v9.9.11

﻿# TIA Structure Builder v9.9.11

## The HMI hang after a PLC build
- Measured on 20 Nov:
  - After a PLC build (Hubgrade), a separate script still wrote the alarms and made pages in 0.2 s.
  - The app's HMI part hung only when the same app had just built the PLC.
- Before the HMI part starts, the app now closes every TIA connection it holds, the PLC build's included. Only the
  separate HMI process talks to TIA.

## v9.9.10

﻿# TIA Structure Builder v9.9.10

## The HMI hang - the alarms and the pages are split
- Every hang came straight after the HMI alarms of the same run. The pages alone, run without the alarms, were made at
  0.4 s each (19-20 Nov).
- A run with both ticked now runs two separate processes, one after the other:
  - the alarms (written, then saved);
  - the pages, in a fresh TIA connection.

## v9.9.9

﻿# TIA Structure Builder v9.9.9

## The HMI hang - fixed at its cause
- Proven on 19 Nov:
  - TIA came back to life the moment the app was closed, so TIA was waiting on the app.
  - The same HMI build, run from a separate one-thread process, made 222 pages at 0.4 s each.
- The HMI build now runs in a process of its own. The app starts it, shows its log and progress live, and Cancel still
  works. The PLC part is unchanged.

## v9.9.8

﻿# TIA Structure Builder v9.9.8

## The HMI hang on Screens.Create - the cause, measured
- On 19 Nov a plain script, with one TIA connection, ran every step of the HMI build, alarms included. Every
  Screens.Create took 0.1 s.
- The app hung on the same call. The app leaves its own TIA connections open (Refresh, Fetch, Detect ...), and v9.8.6
  had already found that an open connection makes TIA hang on the first new screen. Only the catalog's was closed then.
- Every connection the app makes is now recorded, and all but the HMI build's own are closed when the HMI build starts.

## v9.9.7

## The HMI hang on Screens.Create (plc_login, 568 s and counting)
- Every missing page is now made empty at the start of the run, before any tag is written. TIA used to stay busy after
  a large tag write, and its first Screens.Create never came back.
- The ExclusiveAccess lock from v9.9.4 is gone. The run hung on Screens.Create while it was held.

## v9.9.6

## The owner's style on every page (he liked it on the soda ash page)
- No white field anywhere: every display and every input field - plc_ios racks, card tables, output popups, network,
  remote PLC pages, the soda ash page and its setpoint popup - is his display: background 51,51,51, border
  150,150,150 width 1, cyan bold digits centred.
- Every popup has his frame: a box 4 px inside the popup, border 51,51,51 width 5 over the page grey, the contents laid
  out inside it (the popup grows by the frame - 12 px each side - nothing of its layout moves relative to the rest).
- A taken-over output (FORCED, ARMED) is the force dot's orange (240,150,0) with white text; a light colour keeps dark
  text (chosen by the colour's brightness).

## The application
- The clock: day, date, 12-hour time with seconds (the milliseconds of v9.9.3 are gone - too distracting).
- About: the HMI line names what it builds now.

## v9.9.5

## Soda ash page (the owner's review, 19 Nov evening)
- The Siemens feeder / mixer / arrow pictures are out; the screws keep their drive head, the agitator its motor.
- Flow arrows his way: two filled dark triangles (►►, 85,80,85) on the pipes; a ▼ on the overflow drop.
- Pipes his line: colour 125,125,133, width 2.
- The tank level colour 128, 0, 128 (as the owner gave it).
- Displays his IO field: background 51,51,51, border 150,150,150 width 1, cyan bold digits centred, 23 high, the unit
  a cyan text box over its right end.
- The repeated parts are gone: Live Values, Equipment, the Sequence card, the Package card.
- In the heading bar instead: the step in words (cyan) and the package state (one lamp: running green, fault red,
  stopped grey, with its text).
- The Batch Sequence, elaborated: each step says what runs in it (Ready: M05 agitates, M01 on LSLL01; Starting:
  SV01 + M04, pre-wet; Dosing: M03 + M02 to H; Flushing: the screws stop, SV01 flushes) and shows its own timer or
  the level; the step the batch is in is white with dark text, the others grey with white text; his arrows between.
- Controls his way: Auto / Duty green when on, Standby grey when on, light when off; Fault reset red; Setpoints
  under them; then the alarms (kept where the owner liked them).

## The HMI question
Pages, popups and tags apart: the builder's pages (login, alarms, events, racks, network, remote PLCs, soda ash),
its popups (cards, outputs, setpoints) and its tags (plc_ios + plc_alarms + soda_ash). It said '217 PLC I/O pages'
- that counted every plc_ios popup and none of the other pages.

## v9.9.4

## Process units: no second call of a unit already in the sequence
The owner renamed his filters' networks (MF1500A_multimedia_filter_a ...). The merge compared network titles, so
adding soda ash called MF1500A/B and CF1500A/B a second time (networks 14-17). Now a unit whose instance the sequence
already calls - in any network, whatever its title - gets no second call; the log lists the ones kept.

## HMI: the tab bar hang (advice: Fable)
- A page whose tab bar is already the planned one is not touched at all ('tab bar already right').
- Otherwise the tab item names are read first as plain strings, then deleted one by one by name - no live
  ScreenItems enumerator while deleting.
- TIA's UI is locked (ExclusiveAccess) while the pages are written: no editor redraw, no click between two calls.
  It is released after the pages, and also after an error.
- After a hang: restart TIA Portal itself (not only this app) before the next HMI run, and keep the plc_ios
  editors closed.

## v9.9.3

## Soda ash page (the owner's review, 19 Nov)
- Siemens' own graphics from TIA's graphics library (Lib\Graphics\Graphics_All.zip): the screw feeders
  (GravimetricFeeder), the agitator (Mixer), the water drop, the double arrow on the pipes (WinCC grey Slow_forward) -
  imported into the project graphics by the HMI run when they are not there.
- The tank: the owner's concept - one rectangle whose Fill level follows LT01 (bottom to top), over the grey inside.
- The displays: his dark box with cyan bold digits, the unit in it.
- The headings: the black bar with the red strip (Sequence, Control, Alarms, Package, Batch Sequence, Live Values,
  Equipment); the page heading just 'Soda Ash Preparation'.
- Larger text: titles 18, subtitles 12, labels 11, the setpoint popup 11 / 12.
- Veolia button colours (design tokens): Fault reset primary red, Setpoints and the off states secondary, Auto /
  Duty on success green, Standby on warning yellow.
- More, and useful, animation and interaction in the free space over the tank: the batch sequence strip (the
  active step lit and blinking, arrows between the steps), the live values (level % and mm, the three timers), the
  equipment strip (M01..M05, SV01: green running, red fault); water drops into the tank while SV01 is open.
- Duty is the operator's: `soda_ash_1_seq_duty`, a Duty button beside Auto (no longer the chemical PLC's %I8.4).
- The setpoint popup in a folder of its own: panels_popups/panels_soda_ash (a popup category, its own folder).
- These colours are on the soda ash page only - the owner tries them here first.

## Rebuilding soda ash updates everything
- PLC: the soda_ash_1 network of the sequence is written again every time (the merge kept an older one).
- HMI: the soda_ash tag table is the page's own - a tag the page no longer uses is removed.

## The application
- The user menu stays inside the window.
- The clock: day, date, 12-hour time with AM / PM, seconds and milliseconds.
- The progress card: the HMI page step is 'HMI pages' (it said 'PLC I/O screens' for every page).

## v9.9.2

## Soda ash page - redrawn in the owner's style
From his own pages (Raw Water Tank TK1301, the contact tanks, the break water tank):
- flat on the page grey (no card behind the process); the tank with thick dark walls and a rim over a grey inside;
  the level a quiet blue-grey, no water blue
- thin grey pipes with » flow marks; bold black labels at their ends (Water Inlet ND20, Slurry Outlet ND20,
  Overflow + Drain ND50)
- the name under the equipment: title, subtitle, tags in white ("Soda Ash Preparation Tank", "Agitator M05 · V =
  500 L", "LT01 | LSH | LSHH"; "Big Bag Station")
- the agitator as his slanted shaft, its blades turning while M05 runs
- the faceplate spaces where his pages put them: M05 above the tank (nothing white under it - the level readout is
  in the tank's lower left now), LSH / LSHH inside the tank wall, LT01 at the tank's side, SV01 / FSL01 on the inlet

## Subtle colours
A state button that is on (Auto, Standby on the soda ash page; the override and 0 / 1 buttons of the plc_ios DO / AO
popups) is a light tint of its status colour with dark text - no more dark green / dark orange with white text.

## From v9.9.1
Soda ash as a process unit in the sequence (soda_ash_1, a variable per open pin), its alarms, Hubgrade / Modbus,
the page and its own tag table 'soda_ash', page-only HMI runs never remove tags, the progress card for Detect HMI /
Remote PLCs, the tab-bar watchdog.

## v9.9.1

## Soda ash - a process unit (Existing project > Add-ons > Process units: "Soda ash (lucid)" = 1)
Like the filters: `soda_ash_1` (blk_soda_ash) is an instance in the `sequence` block with its own network.
- `blk_soda_ash` v0.2 (the owner's block; `_ilck` TRUE = blocked, as blk_motor / blk_valve read it) -> blk_codes.
  Source: templates/units/blk_soda_ash.scl (a copy: tia-portal/blk_soda_ash_v0.2.txt).
- Wired as the block's comments say:
  - in: `db_motors.M01..M05.udt.run / fault / ready`, `db_valves.SV01.udt.Opened / Fault / Ready`,
    `db_instruments.LT01.udt.out / alarm_hh / alarm_h / alarm_l / alarm_ll`, `db_switches.LSLL01 / PSH01 / FSL01.udt.out`,
    `feedback_signal_from_plc` (chemical %I8.4) -> seq_duty, `db_sequence.hmiReset` -> fault_reset
  - out: `m0x_request -> db_motors.M0x.PCMD`, `m0x_ilck -> db_motors.M0x.interlock`, SV01 `pcmd / interlock`;
    run / stop / fault / big bag -> `run_cmd_signal_to_plc`, `stop_cmd_signal_to_plc`, `fault_cmd_signal_to_plc`,
    `Q1_1_lucid_gwtp_chemical_plc` (chemical %Q0.6, %Q0.7, %Q1.0, %Q1.1)
  - every other pin (the owner): a variable of its own type in the sequence, `soda_ash_1_<pin>` - the HMI, the alarms
    read those variables, never the block's pins. The setpoints keep the block's start values, retentive.
- The loop closed on both ends: the PCMD / interlock pins of M01..M05 in `motors` and SV01 in `valves` take
  `db_sequence.soda_ash_1.<output>`. M05's PCMD was the cycle timer - replaced (the owner). A pin fed by logic of
  yours is never cut open: the log says so.
- Checked first (after a compile, which updates an inconsistent block such as reset): nothing changes unless every
  device, tag and the plant reset are in the PLC.
- The first v9.9.1 build's call from the main OB and db_soda_ash are removed.
- Choosing it offers "PLC and HMI pages" with "Soda ash page" ticked: the page follows in the same run.

## Compile this PLC (Tools)
Compiles and saves the chosen PLC - an inconsistent block is updated so it can be exported again.

## Alarms, Hubgrade, Modbus
- HMI alarms: the 5 soda ash alarms in a Word of their own, after every device Word (no alarm moves).
- Hubgrade and Modbus: soda_ash_1 like every unit (its outputs).

## HMI: Soda ash page ('Soda ash page')
`soda_ash` in panels_process, drawn by the builder from Picture4, inside the banner, the tab bar, its heading and
the footer: the process, animated (screws, chute, agitator, water, tank fill with LT01), LT01 in % and mm with the
HH / H / L / LL marks, the sequence (duty green / standby grey / stop red, step in words, batch, timers), the package
(running / stopped / fault), the five alarms as red lamps, Auto / Standby / Fault reset, a Setpoints… popup. The
devices are not drawn: an empty, labelled space at each library faceplate's size (pump 66 x 67, valveTrans 52 x 40,
lowSwitch 47 x 24, instrument 93 x 52), none overlapping.

## Fixes
- A page-only HMI run (Network / remote / soda ash page) removed tags it did not make (the owner lost 327 plc_ios
  tags): it reads the Network and remote parts now, and only a full build (racks ticked) ever removes a tag.
- Detect HMI, Remote PLCs, Fetch: the progress card with its clock shows while TIA is read - no more guessing
  whether anything runs.

- The soda ash page's HMI tags are in a tag table of their own, `soda_ash` (the owner) - an older one in plc_ios is
  moved there.
- The process units summary says what is new and what the PLC keeps ('new: 1 x Soda ash; kept as they are:
  2 x Sand filters, 2 x Carbon filters').
- The watchdog also watches the tab bar rewrite of a page (a hang there said nothing, 19 Nov 13:48).

## From v9.8.8
Only the ticked pages are built; one remote PLC page; the remote CPU card overlap; the remote page headings.

## v9.8.8

﻿# TIA Structure Builder v9.8.8

- Only what is ticked is built. A page that is not ticked is never made; when the HMI has it, only its tab bar is written again. Ticked Login / Alarms + Events pages are built in full.
- After the login: the first page that is there when the run is done.
- The remote PLCs on ONE page again (plc_ios_remote_plcs), a rail each with LINK LOST and SAFE STATE in its CPU card. A page each only when they do not fit.
- (from v9.8.7) Every TIA connection the HMI steps open is closed again; tags saved before the pages; the watchdog sees the page being made.

- Remote PLC CPU card: the override count box no longer covers SAFE STATE, and the card is one row taller so the CYCLE row is clear of the IPs and the button.

## v9.8.7

﻿# TIA Structure Builder v9.8.7

## Main PLC: a folder per remote PLC (owner, Image 168)
- blk_db/remote_plc's/<remote PLC> - the link DBs, the mirror db_plc_status_<remote> and the link guard of each
  remote in a folder of their own (lucid_gwtp_chemical, lucid_gwtp_liftstation), not all in one.
- Takes effect when the remote is integrated again (Remote PLCs... or Update).

## The exe
- One file in dist: "TIA Structure Builder.exe" (was TIA_Structure_Builder.exe). Earlier versions in dist\Release history.

## Includes v9.8.6
- The PLC + HMI hang fix, the shared Remote PLCs page, the Network / remote-only HMI option, the About page.

## Second round (owner, Images 169-170)
- Network page: the main PLC's cards as one housing per kind (DI, DO, AI, AO), each card a row with its range and
  fault lamp - instead of a housing per card.
- Network page: each remote PLC's cards in one housing beside its card, with their fault lamps.
- S7-1200: the IO list fit gives the CPU's own AI (2 x 0-10 V) no signal - analog signals start on the AI modules.
  The channels stay everywhere else (tags, diagnostics, HMI card). A confirmed IO list may still put one there.
- Remote PLC pages: LINK LOST and SAFE STATE in the remote's CPU card (one row, under OVERRIDE), not in the heading.
- A page per remote PLC again (the v9.8.6 shared page is gone).
- The HMI choice is two: "Only the Network page" and "Only the remote PLC pages" - each on its own.

## Third round (19 Nov)
- An 'only' HMI run: the tab bar's heartbeat (io_beat) is removed with the tabs - it was made twice (ValueIsNotUnique).
- An 'only' HMI run: a page the tabs lead to but the HMI no longer has is made in full, not skipped.
- The error card is as wide as its buttons (Undo the HMI changes ran out of it).
- Remote PLCs integrated: reset (FC2) is built again over every device of the main PLC - its own and the remote
  ones (Hubgrade / Modbus were rewritten, reset kept only the main PLC's devices).
- The HMI choices are "Network page" and "Remote PLC pages" (no "Only"): with 'PLC I/O racks' ticked they are
  built with everything; ticked without it, only they are written and the other pages get their tab bar.

## Fourth round - the PLC + HMI hang

- Every TIA connection the HMI steps open (Detect HMI, the build) is closed again at the end. One left open while the next attached held TIA, and the first page never came back.
- The tags and alarms are saved before the first page.
- The watchdog now also sees the page being made and emptied: a hang there shows up in the log as 'WAITING on TIA'.

## v9.8.6

﻿# TIA Structure Builder v9.8.6

## HMI build hung on every rebuild (lucid_gwtp, yankeeSTP)
- **Seen:** the HMI part stopped right after "HMI tags: ... in 'plc_ios'", TIA showed Not Responding, Cancel did nothing.
  First builds ran; every rebuild with the Login page hung (14:22, 20:04, 20:57, 21:13 on 18 Nov).
- **Likely cause:** a rebuild deleted the builder's pages and made them again - including plc_login, the HMI's start screen.
- **Fix:** an existing page of the builder is emptied and refilled, never deleted.
- Each page now logs when it starts ("plc_ios: making 632 part(s) ..."), not only when it ends.

## Not proven on real TIA
- The rebuild on lucid_ with the pages already there.

## Update: the real blocker (same evening)
- Emptying instead of deleting was not enough: the next run hung creating plc_alarms.
- **Likely cause:** the header logo was imported again on every build, over the one the existing pages use;
  TIA then hung on the next screen made or deleted. Pictures are now imported only when missing.
- A watchdog names a screen part TIA does not answer for 20 s ("WAITING on TIA: ...").

## The cause (owner's test, same evening)
- The HMI part alone ran; only PLC build + HMI in one run hung. Each PLC job attached to TIA and never let go,
  and TIA hung on the first HMI screen it created. A PLC job now closes its own TIA connection when it ends.
- The logo and start-screen changes above stay (harmless) but were not the cause.

## HMI pages (owner, Images 164-167)
- Network page: a remote PLC's card is as tall as its lamps (STATION / MODULE FAULT hung out below the card).
- Remote PLC pages: the analog cards go on the same rail while it has room (they started a second rail).
- Two or more remote PLCs share one page "Remote PLCs" when they fit: a rail each, each under its own bar
  (its name, LINK LOST, SAFE STATE; the colour legend once). The old per-remote pages are removed.
- New HMI choice "Only the Network + remote PLC pages": rewrites those pages and their popups in minutes;
  the other pages of the builder keep everything but their tab bar (the tabs to the remote pages changed).
  Never ticked by itself; with 'PLC I/O racks' ticked too it wins.
- The hardware catalog's TIA connection is let go before the HMI pages too.

## About
- What it does: erase an existing PLC, only the Network and remote pages, remote devices in Hubgrade / Modbus.

## v9.8.5

What the owner hit on lucid_gwtp on 18 Nov, and why.

## Remote PLCs built with 34-44 compile errors (chemical, liftstation)
- **Cause:** the remote PLC's tags were named after their address (`%I0.0`, only the comment told the device).
  The remote's diagnostics and override blocks call the tags by name (`"P1306_autoFB"`), so the full
  diagnostics did not compile, the fallback dropped its CPU/port/card part, and `link_guard_main` then missed
  `db_plc_status.net.*` and `.cards.*`.
- **Fix:** every remote tag is named after its signal (`P1306_autoFB`; a spare channel `I0_7_<plc>_plc`), at the
  same address. The remote OB1 keeps using absolute addresses.

## "Inconsistent blocks and PLC data types (UDT) cannot be exported"
- A never-compiled OB1 (a new project's `Main`) or one a failed build left behind cannot be exported, so the
  "no program of its own" check stopped. The OB1 is compiled first now; the builder's own `main_<plc>` OB1 that
  still does not compile is replaced (it is the old link).

## The main PLC got 142 errors after one remote failed
- After "Continue with the next PLC" the main PLC was still linked to the remote that was never built. A remote
  that fails is now dropped from the main PLC's link job.

## Remote pumps not in Hubgrade / Modbus (mandatory)
- After remote PLCs are integrated, the Hubgrade and Modbus lists the main PLC already has are rewritten with the
  remote devices in them (with HMI alarms when chosen). Diagnostics needs no rewrite: the remote's diagnostics
  travel over the link.

## Erase this PLC's program (optional)
- Tools > Erase this PLC's program… deletes every block, UDT, tag table and watch table of the chosen PLC after a
  confirmation. Hardware and system blocks stay. The project is saved just before, not after.

## Dialogs
- A long error is no longer squeezed into four lines: the details are sized for the wrapped text and open by
  themselves when there is little else to read. An empty error says where to look (Activity > Errors).
- The build card is wide from the start when the live output is on (it was narrow until Hide / Show).

## Second round (same day)
- The remote OB1 wrote its channels as quoted symbols `"%I0.0"`; with the tags named after the signal that was
  50 'Tag not defined'. Both sides now map by the tag name (`"P1306_autoFB"`).
- Erase: the root 'Program blocks' folder and the Force table are left (TIA cannot delete them), no warning.
- IO list of a remote: 'The IO list is correct' works on the list shown - a download is only needed to change it.
- Remote PLCs…: the reading strip runs while the network is read (10-30 s); the button waits.
- Popups arrive visibly again (280 ms, from 94 %).

## Not proven on real TIA
- The erase on a real PLC (TIA may refuse to delete a protected or know-how protected block).
- Remote rebuild of chemical / liftstation with the new tag names, then Hubgrade / Modbus rewrite on the main.

## v9.8.4

﻿# v9.8.4 (18 Nov 2026)

## Usage counts from the real past, then live
- The first start of v9.8.4 estimates how much the builder was used before from what it wrote on this PC: the
  activity logs, the build history and the usage file. A pause over 30 min starts a new session, and each
  session counts its span + 10 min. On this PC that is about 60 openings and 60 h since 29 Oct. From then on the
  count is real.
- The user menu and the Home fact "times opened on this PC" show "about …" for the estimate and the time as
  "h min" (no more "0 h"). Both run live: the menu at every opening, the fact once a minute.

## Remote PLC tags -> IO list to check (mandatory)
- Picking a remote PLC's tags document (Remote PLCs… > Tags…) opens the IO list of that PLC: every signal on
  the remote's real channels, fitted exactly as the build fits them. The spare channels are listed too.
- Download the IO list and check it against the wiring diagram. If something is wired elsewhere, change the
  Address in the file and upload it again; the list is fitted again with your addresses.
- "The IO list is correct" works only after a download or an upload, and only when everything fits. The
  addresses are then fixed, and the build uses exactly them. Without that confirmation the tags document is not
  taken.
- A remote PLC without a tags document (default tags) needs no check.

## Wording
- Remote PLCs dialog: "Diagnostics of the remote PLCs", with the note "Their CPU, ports and cards in the main
  PLC and on the main HMI, with full control of their outputs." The text is no longer cut at the right edge.

## Not proven on real TIA
- The IO list of a real remote PLC (plan_remote_io reads its hardware the way the build does: same
  read_io + fit). Check it on lucid_gwtp_chemical.

## v9.8.3

﻿# TIA Structure Builder v9.8.3

The owner's feedback on v9.8.2, all in the application. Nothing changes in the PLC or HMI generation.

- **Header:**
  - Build / HMI / Tools / Help follow the design system's header navigation: full-height items, white semibold
    text, and the brand red as a bar under the item that is hovered or open.
  - Separators set off the hamburger and the clock.
  - The underlined letters under B and H are gone; Alt+B, Alt+H and Alt+T still open the menus.
- **Clock:** the time is in the top bar, behind a separator, instead of the status bar.
- **Notifications:**
  - The bell lists the last notifications: messages and build results, each with its time.
  - A click on one opens it again with everything it said.
  - The activity log is one click further in the same menu.
- **Popups never cut sideways:**
  - A sheet whose content needs more room is made wider, up to 760 px.
  - The "Build on the HMI" choices stand in one column when their labels are long; "… built, tick to rewrite"
    had cut the add-on question on the right.
  - Checked offscreen: the add-on question, a long error sheet, a result sheet with facts and the remote PLC
    dialog, none cut.
- **Folded sidebar:** the photo stays inside the 64 px sidebar.
- **TIA Portal pill:** the version pill in the status bar is back in shape (24 px, as wide as its text).

## v9.8.2

The owner's feedback on v9.8.1, built from `ROADMAP_v9.8.2.md`.
- **Advisors:** a design advisor (`DESIGN_v9.8.2.md`) and a software-test advisor (`TESTPLAN_v9.8.2.md`)
  checked the plan and the result.
- **Proven:** every PLC change was run on copies of the owner's own projects in TIA V20 (headless, never saved),
  logged in `probes_v982.log`.

## Fixed
- **New project on an old S7-1200 (yankeeSTP, CPU 1214C firmware V2.2):** the build stopped at OB1 with
  "Section 'Input' is not valid for this block". That firmware has no Initial_Call / Remanence on its OBs; OB1
  and OB30 are now imported without them.
  - **Retentive memory:** the compile then warned that the retentive memory was larger than the CPU has, so the
    download would fail. On an S7-1200, `db_hubgrade_assingments` is now NON_RETAIN: its values are written
    again every cycle.
  - **Power cycle:** the Hubgrade values start again from their initial values after a power cycle, until the
    next cycle writes them.
  - **Proven:** the full build (Hubgrade, HMI alarms, diagnostics, OB30 at 100 ms) compiles with 0 errors and no
    retentive warning. Three warnings remain, from before: parameters of fbMotorStatistics_ that might not be
    initialised.
- **Chemical missing on the main PLC and HMI:** the PLC was renamed after it was linked
  (lucid_chemical_gwtp -> lucid_gwtp_chemical). The main PLC still held `dbConnect_lucid_chemical_gwtp`, and the
  remote was dropped without a word.
  - The builder now finds a renamed remote. Remote PLCs… says "renamed - linked before as …".
  - Integrating it removes the old link: the OB1 networks first, then its tags and 8 blocks. The connection ID
    and %M area are kept.
  - The remote's own old OB1 is recognised as the builder's link.
  - **Proven** on the owner's current lucid: both PLCs compile with 0 errors, and both remotes are on the HMI.
- **Adding a third remote** counted the existing links without the System blocks. It would have reused
  connection ID 1 and the same %M bytes. Found by the test advisor; fixed.
- **Updating a remote from its tags list** (v9.8.1) could not have worked on a real project, for two reasons:
  - **Unreadable connection ID:** it could not read the link's connection ID. TIA writes attributes with text
    before the start value. Measured on lucid: chemical has ID 1 from M200, liftstation ID 2 from M228; now
    read right.
  - **Delete order:** it deleted the old tag table before the OB1 networks that use it, which left OB1
    inconsistent.

  Both are fixed.

## Remote PLCs
- **Folders on the remote PLC:**
  - `link_guard_main` in Program blocks;
  - `db_link_guard_main` in `blk_db/diagnostics`;
  - the link DBs in `blk_db/internal_communication`.

  The old `dataBlocks` folder is removed when it is empty.
- **Remote alarms in the main PLC:**
  - **Bits:** the devices of a remote come after every device of the main PLC, so a main alarm never moves to
    another bit.
  - **Names:** `remote_plc_<plc>_<device>_<fault>`, with the text starting with the remote's name.
  - **No tags list:** the builder says that no alarms are taken from that remote. Once its tags list is
    uploaded, its devices come in.

## HMI
- **Symbols:** the Reset symbol is the Siemens graphic from the TIA toolbox (Button icons > White > Acknowledge),
  imported into the project graphics. The logout stays the drawn "leave" arrow: Siemens' power symbol means
  "stop the runtime".
- **Footer:**
  - an 18 px band with a short red mark and a thin grey line;
  - "TIA Structure Builder · SIMATIC WinCC Unified" on the left;
  - the date and time in white on the right.

  It shows the PLC's clock on every page, an alarms-only build included; that build had shown no clock.
- **Housings:** every housing on a rail is as tall as the tallest one, so the cards are as long as the CPU or
  IM. plc_ai no longer hangs above its rail.
- **Network page:** the cards are the IM's size.
- **S7-1200:** no memory card part.
- **Card popups:** the table fills the popup, and spare texts are readable (200 grey).
- **Output popups:**
  - the description row is red;
  - FORCED is white on deep amber;
  - ON is white on dark green.

  The lamps keep the bright colours.
- **Proven** on the owner's lucid copy:
  - login, alarms, Rack 1, Network and both remote racks: 723 tags, 0 failed items;
  - the reset graphic and the footer fields read back;
  - 26 login animation scripts read back on their 500 ms trigger.

## Existing project
- **Pages already on the HMI:** when add-ons are built with "PLC and HMI pages", the builder first reads which
  pages the HMI already has. Those are offered unticked as "built, tick to rewrite".

## The application
- **Menus:**
  - a hamburger (Ctrl+B) folds the sidebar to its icons;
  - the menus Build / HMI / Tools / Help (Alt keys) hold only what the pages can really do, enabled when the page
    allows it.
- **Bell:** a dot on the bell when a warning or error arrives while the log is folded.
- **User menu:** first how often and how long the builder is used on this PC (usage.json, nothing leaves the PC).
- **Status bar:** the page shown, the clock, and "TIA Portal running / not running".
- **Moving background:** a quiet network drifts behind the pages. It pauses during a build and when the window
  is hidden, and can be switched off: user menu > Theme > Moving background.
- **Home facts:** the card is rebuilt as a register of 40 facts, each shown only when its data exists:
  - builds and the error rate (from the Log sheet, never the warnings);
  - work done and time saved against engineers working by hand;
  - day to day, the builder itself (development, releases, code), and security (licence).

  It has category chips, jumps to the newest build when one finishes, and sits right under the two jobs.

## To do on site
1. Compile the HMI in TIA before downloading.
2. Integrate chemical again with Remote PLCs… (it shows "renamed"), then build the HMI pages. Download both
   PLCs and the HMI.
3. Check on the panel: the footer clock runs, the login animation moves, and the reset symbol shows.
4. yankeeSTP: build the new project again and download it.
5. The first run on TIA V21.
6. Not yet proven on real TIA:
   - the "built, tick to rewrite" question live;
   - remote alarms with a real remote tags list (the bit order is proven by tests only).

## v9.8.1

The owner, on v9.8: the remote PLCs' I/O diagnostics and full control of their outputs belong in the main PLC
and on the main HMI, monitored like the main PLC's own. v9.8 carried only a summary: 64 status bits and the raw
channel values. Built from `ROADMAP_v9.8.1.md`, with the advisor's check after every step.

## In the main PLC
- **The link carries the remote's whole `db_plc_status`:**
  - CPU LEDs and cycle time, the clock and memory card;
  - every channel, with analog mA, OK, wire break and over range;
  - every card fault;
  - the override state.

  It is read from the remote PLC itself on both sides, so the two ends always have one layout. The layout check
  refuses a pair built from different layouts.
- **Mirror DB:** `db_plc_status_<remote>` holds the same structs and member names, refreshed every cycle. The
  remote's I/O is in the main PLC exactly like its own: use it in the program, in watch tables, and on the HMI.
- **Output control from the main PLC:** each remote output has a take-over bit and a value
  (`db_plc_status_<remote>.override.<output>_forceEn / _forceValue`). The remote's own override FB applies them,
  with the same logic as local outputs.
  - **Release all** and the time limit (`override.limit_s`) work in the main PLC. The main PLC alone ends
    overrides; the remote's own limit is switched off.
  - **Lost link:** if the link is lost or the layout differs, every override ends on both sides, and the remote's
    outputs go to 0 after the timeout.
- **Size check:** the build stops if one direction would need more than the 8192 bytes one S7-1200 TSEND_C
  sends. The liftstation needs 426 bytes up and 230 back.
- **Without diagnostics:** a remote built without diagnostics keeps the v9.8 link (status bits and the force
  arrays).

## On the main HMI
- **Remote racks:** building the PLC I/O pages now draws every linked remote as racks, with the same code as
  Rack 1:
  - the CPU with its LEDs, cycle time and OVERRIDE, and Release all outputs;
  - every card with its channel lamps, mA values and Details table (tag, description, mA, wire break, over range);
  - one popup per output to take it over.

  Tab: "Remote PLC - Liftstation" (a second page is "Liftstation 2").
- **LINK LOST and SAFE STATE** lamps sit in the heading of every remote rack page. When the link drops, the
  values shown are the last ones received, and the lamps say so. The `remote_link_lost_<plc>` alarm stays.
- Names: tags `rem_<remote>_<struct>_<member>`, pages `plc_ios_<remote>`, popups under
  `panels_popups/panels_plc_ios/remote_<remote>`.
- **Fixed on every rack:** a narrow onboard DI/DQ housing is as wide as its name. "plc_di" was cut to "plc_d"
  under the fault lamp.

## Proven on a headless V20 copy of lucid (not saved), with the final code
- The liftstation was built as a remote with diagnostics, and the link was added to gwtp main. Both compile with
  0 errors.
- The mirror reads back with cpu 16, net 10, signals 54, cards 3, analog 48 and override 33 members.
- The HMI got 22 screens (the remote rack, 6 card tables, 14 output popups and the Network page) and 206 tags,
  with none refused and 0 failed items.
- The final run's console output was cut off by the test command itself: a `Select-Object -First 30` filter
  stopped the script after its 30th line, the last screen. The LINK LOST alarm step was not reached in that run.
  The alarm code is unchanged, and the run before the last fixes made it and read it back (tag
  `rem_<remote>_lost`, bit 0, class Alarm).

## To do on site
1. Rebuild each remote PLC, then the main PLC ("Remote PLCs…"), then the HMI's PLC I/O pages. Download all of
   them: the link layout changed, and a half-updated pair stays in its safe state.
2. Compile the HMI in TIA before downloading. Openness V20 cannot compile a Unified HMI.
3. The first run on TIA V21: everything above was proven on V20 only.
4. Take a remote output over from the main HMI, give it back, and press Release all. Unplug the link: LINK LOST
   lights, the overrides end, and the remote's outputs go to 0 after the timeout.

## v9.8

v9.8 brings remote PLCs onto the main PLC's HMI and puts IP addresses and live port LEDs on every networked device.
It makes the HMI pages fit the real panel and tidies the app. It was built step by step from `ROADMAP_v9.8.md`.
After each step an advisor agent tested it and said "done" before the next one began. The hardware facts were
measured first on a copy of the owner's lucid project (`probes_v98.log`).

## The app
- **Header:** a thin line separates the window's title band from the app bar. The app bar is lower (40 px) and
  has no Pages menu. The sidebar already reaches every page.
- **User menu:** About, Theme, System check, Unlock codes (the owner's block-logic page, still behind its
  password), then Exit.
- **Hardware catalog:** the quantity boxes are complete, with their arrows inside the border. The Part and Kind
  headers line up with their contents.
- **New project:** with the activity log open, the page no longer scrolls and Back / Next stay in view. Only the
  step that is shown counts for the height.
- **Result sheets:** a plain header with the status colour on the icon only, and pill buttons.
- **About:** a sharp, larger logo drawn from its vector. The cards fit their contents, with a footer line under
  them.
- **Home card:** rebuilt with a facts advisor. It shows real figures from the builds on this PC:
  - hours saved this month against last month;
  - builds finished;
  - I/O channels on the HMIs;
  - the success rate and the most common failure;
  - the slowest step;
  - a typical new-project build time;
  - the add-on used most.

  The app trivia is gone.
- **Closing the app:** fixes the "failed to remove the temporary directory" message. A TIA Portal, Excel or
  browser that the builder opens no longer inherits the app's unpacked folder.

Proven on a headless V20 copy of lucid (not saved):
- The liftstation was built as a remote PLC with its diagnostics, and the link was added to gwtp main. Both compile
  with 0 errors, and the main's own OB1 networks were kept.
- On the HMI, `linked_remotes` found the link with its 10 status bits.
- The Network page, the remote page and the override popups were written with 0 failures. The array-element tags
  (`dbTRecieve_….status[0]`) were accepted as Bool.
- Two defects found by that run are fixed:
  - the guard FB is compiled before it is moved;
  - the connection DBs are looked for in System blocks.

## The HMI pages
- **Size:** made for the panel itself, read from its runtime settings (a 10" MTP1000 is 1280x800). Every page
  fits from 800x480 to 1920x1080.
- **Colours:** every page and popup is on 192,192,192. The housings and rows are neutral grey, with no lavender,
  and the table headers in the popups are red.
- **No project or PLC name** in the header or the headings.
- **Tabs:** 9 pt, and 15 pt bold for the page shown. Long labels are shortened before a tab is ever dropped.
  The tab of the page shown always stays.
- **Pages removed:** the Main, Network and Clock pages. A rebuild removes them, and moves the start screen to the
  login if it pointed at one of them. The date and time are now in a quiet footer on every page and on the login.
  After login the HMI opens on Alarms.
- **Login page:** an animated circuit of eight traces, with data packets and pulsing nodes beside the card. The
  scripts read only the panel clock, every 0.5 s, and touch no tag.
- **Output override popup:** in the same look as the other popups.
- **Card names:** the S7-1200's own channels are `plc_di`, `plc_do` and `plc_ai`. A DI16/DQ16 module becomes two
  housings, `<module>_di` and `<module>_do`, with the right kind for each half. A popup title never runs under the
  module lamp.
- **IP addresses on every networked device:** X1, X2, the R/H system IP, each IM and each switch. One live lamp
  per port shows the link:
  - **CPU ports:** read with `LED(…, 5)`.
  - **IM and switch ports:** read from record 16#802A (a partner detected on the port).
- **Network page:** its own rail layout.
  - Rail 1: the switch with all its ports, the HMI with its heartbeat, and the remote PLCs.
  - Rail 2: the main CPUs, the IMs, and the cards with their status only.

## Remote PLCs
- **Detection:** the builder finds the other PLCs on the main PLC's plant network. A neighbouring plant on its own
  subnet is left out.
- **Integration**, from New project or, for an existing project, the **Remote PLCs…** button. You choose:
  - which remote PLCs;
  - a tags document for each, or default tags `I2_0_<plc>_<card>` with the comment the same as the tag;
  - diagnostics in the remote PLCs;
  - the link timeout (default 60 s).
- **The link:** TSEND_C / TRCV_C with a programmed connection, built fully by the builder, with nothing to set by
  hand. Both directions carry a life counter and a layout check.
  - **Remote to main:** the remote sends its status (CPU LEDs, port, card faults, safe state).
  - **Main to remote:** the main sends the overrides.
  - **Lost link:** if the main PLC stops for the timeout, or the layouts differ, the remote sets every output to 0.
  - **Safety check:** a remote whose OB1 holds logic of its own stops the build before anything is changed.
- **Main HMI:** one page per remote ("Remote PLC - Liftstation"), with its CPU, IP, every card with its channels,
  and an Override popup per output card. The remote's status also shows on the Network page. Each link has a
  LINK LOST lamp and a discrete alarm, `remote_link_lost_<plc>`.
- **A tags document uploaded later** for a linked remote rebuilds that link. It keeps the link's connection ID and
  memory area, replaces the remote's tags in the main PLC, and puts its equipment into the main PLC's standard
  FBs (full control). The builder then offers HMI alarms for it.

## On site, still to prove
- Compile the HMI in TIA before the download. Openness V20 has no HMI compile, so the builder could only write
  and read everything back. On a copy of lucid that was 148 tags with none refused, 4 screens with 0 failed
  items, and the LINK LOST alarm on its Bool tag.
- The port LEDs: plug and unplug a cable on a CPU port, an IM port and a switch port. An IM or switch port shows a link
  only when the device on it announces itself the PROFINET way (LLDP). A laptop or another non-PROFINET device on
  that port stays grey.
- The first run on TIA V21: the logo import, the array-element tags and the link DBs were proven on V20 only.
- The login animation: check the panel's CPU load is under 5 %.
- The remote link with two running PLCs: unplug the cable, and the remote's outputs go to 0 after the timeout.
  LINK LOST and its alarm show.
- After a lost link, the main PLC keeps the remote's last input values. How the main program reacts to them stays
  the engineer's choice; the LINK LOST alarm makes it visible.

## v9.7

Release 9.7 follows the design system to the letter. Its colour, radius and spacing values were read from the
design system's own published style sheet. They are written down in `style_package\design_reference\tokens.md`,
and every colour of the app is one of those tokens. The release also fixes everything found in the v9.6 test.
v9.6 and v9.5 are kept in `dist\Release history`.

## The app
- **App bar.**
  - It is the header band (token: black) with the pages menu, the activity bell and the user on the right.
  - The logo capsule and the name are gone. The window's own title band, in the same black, already shows
    them right above.
  - The separator is gone.
- **User menu.** In v9.6 it opened empty: the name's white text colour also reached the menu, so the items
  were white on white. It now reads:
  - HMI branding…
  - Theme (Follow Windows / Light / Dark)
  - System check
  - About
- **Light and dark.** Both have always been in the exe; by default the app follows the Windows app mode.
  New: pick Light or Dark yourself in the user menu (Theme). The choice is used from the next start.
- **Colours: the design system's tokens only.**
  - Primary `#EB0000` (dark `#FF2929`); the page `#FCFCFC`; cards white with the subtle border `#E9E6F4`.
  - Text black, secondary text `#55555A`; inputs on `#F2F1F9` with the `#D5D3E3` border.
  - Status uses the feedback pairs:
    - success `#D9EDC0` / `#00613B`;
    - warning `#FFF5C5` / `#7A6200`;
    - error `#FFDBB3` / `#822904`;
    - information `#EBF4FF` / `#002D62`.
  - The green and amber of v9.6 were not from the design system; they are gone.
  - A feedback colour is no longer used as decoration (the design system forbids it). The Home card "On this PC"
    and the dots of the build counters use the primary red.
- **Shapes.**
  - Cards, inputs, lists and alerts: 6 px corners.
  - Buttons, badges and status labels: pills.
  - Check boxes: 2 px corners.
  - The main button on hover: white with a red border and red text. A secondary button on hover: a dark
    border.
- **About.** It fits the window, with no scroll bar. The product and its maker share one card, and the three
  lists are tighter.
- **Activity log.**
  - Folded, it drops to the bottom and the page above gets all the room. In v9.6 the space stayed empty.
  - Folded or open, it stays where it is.
- **Existing project.**
  - The summary ("7 motors, 8 valves …") has its own line. It used to run under the Detect HMI button.
  - The empty band under "connected." is gone: the reading strip is shown only while something is read.
- **Motion.**
  - Pages switch at once. In v9.6 the entrance pictures of one page stayed drawn over the next one when you
    went on quickly (the Pages menu showed System check under About), and they were the jitter.
  - The click ripple and the hover shadow on cards are off (the design system puts no shadows on cards).
  - Sheets open shorter, with no overshoot.
- **New logo.** The red braces around the dark H-K-K-H mark, on white. It is drawn from vector paths in
  `tools/make_icon.py`, and used for the app icon, the title band, About and the HMI pages without a company
  logo. The v9.6 logo is kept in `tia-portal\logo_v96`.

## The HMI pages
- **The background is 192, 192, 192 on every page,** the login included. The pages are drawn for it: a grey
  grid with faint red traces on the login, dark heading bars, lavender cards.
- **The pictures are imported by the builder.**
  - The logo, the banner and the device pictures go into Languages & resources > Project graphics through
    Openness.
  - This was measured on V20: a project graphic is a SimaticML file with one picture beside it.
  - The header pictures are imported on every build, so a logo changed in Branding… is the one the pages
    show, even when only the login or the alarm pages are built.
  - Only if an import fails are the files written to `hmi_graphics\` for dragging in by hand, as before.
- **Logout is a symbol:** the logout sign (an open frame with an arrow leaving it) on the right of the header.
  It is drawn with lines, with a borderless, see-through button over it.
- **Alarm and event pages.**
  - The page's own heading names the view, so the alarm control's caption bar (with maximise and close) is
    switched off (`WindowFlags = None`).
  - Its status bar (the connection state) is hidden.
  - Reset plant is a small reset symbol at the right end of the heading bar, and the alarm view gets the
    whole height below it.
- **The header bar is black** (the token), and the style package's `manifest.json` says so too.

Proven on a headless TIA Portal V20, on a copy of a test project (not saved):
- the logo imported;
- the header picture shown;
- the login and alarm pages written with 0 failures;
- the alarm control read back with `WindowFlags None` and `StatusBar.Visible False`.

## Not changed
- The HMI font stays Arial. Openness V20/V21 can set only four fonts.

## v9.6

The design-system look, in the app and in the HMI pages it builds. Everything in v9.5 is still here; v9.5 is kept with its
old look in `dist\Release history`.

The roadmap was planned with two advisors before any building started: a technical designer and an application
builder. The values were then checked against the design-system portal itself.

## The app
- **App bar.** It follows the design system's header: a dark `#1C1C1F` band, the app's own logo in a white
  capsule, TIA STRUCTURE BUILDER in capitals, and on the right:
  - the pages menu;
  - the activity bell, which opens and folds the log;
  - the licence holder with a menu (HMI branding, About, System check).
- **No company artwork is inside the application.** A test checks that no file in `assets` carries one.
- **Font.** Noto Sans SemiCondensed, the owner's face (OFL), packed with the app in four weights:
  - ExtraBold 800 for titles and the app name;
  - SemiBold 600 for buttons, tabs and labels;
  - Medium 500 and Regular 400 for text.

  IBM Plex Mono stays for data. Sizes follow the design system's title scale: 32 / 28 / 24 / 20 / 18 px,
  body 14 px, nothing under 12 px.
- **Colours** (measured from the portal's own specifications):
  - primary red `#EE0000`, hover `#A70000`;
  - neutrals with the lavender tint `#F2F1F9` / `#E9E6F4`;
  - page `#FAFAFA`, text `#1C1C1F`.
- **Status keeps its PLC LED colours** (green, red, amber). Red as a brand colour is used only for the one main
  action of a view, the selected tab and active marks.
- **Components:**
  - pill buttons: the main action red, the others on the `#D5D3E3` fill with black text;
  - underline tabs, the selected one red with a 3 px bar;
  - segmented controls on the lavender track, the active segment red;
  - red check boxes and progress bars.
- **Light and dark.** The app follows the Windows theme.
- **On short screens** (below 820 px) the activity log starts folded, so the page gets the room. The bell opens it.
- **Fixed:** an earlier edit had saved `main.py` with the wrong encoding, so "·" and "…" showed as "Â·" and "â€¦"
  (for example "Pumps 11 Â· Flows 6" on Home). The v9.5 in the release history was rebuilt with the fix.

## The HMI pages
- **Header.** The dark `#1C1C1F` bar holds the logo in its capsule and the plant name in capitals. The tabs are the
  header's navigation: white text, and the page shown is bold with a red bar under it. Logout uses the light
  secondary fill.
- **Headings.** The dark heading bars have a red strip on the left (they were maroon).
- **Page and cards.** The page is `#FAFAFA` and the module cards are lavender `#F2F1F9`.
- **Login.** The dark page and its grid, a white card with the logo above "User Login", and a red Sign In.
- **Alarms page.** Reset plant is a red action.
- **Font.** The HMI pages stay in Arial (bold for titles).
  - Measured on the owner's lucid_ project: a text box set to Noto Sans SemiCondensed ExtraBo in TIA is reported by
    Openness as `Arial`. `HmiFontName` in V20 and in V21 knows only Arial, Times New Roman, SimSun and Siemens
    Sans, so the builder cannot set Noto Sans.
  - To switch a page to Noto Sans by hand: open the page in TIA, select all (Ctrl+A), and pick the font in the
    toolbar.

## Where the header look comes from (asked once)
The first HMI build asks once. **Branding...** changes the answer at any time.
- **Style package:** the company look, kept in a folder outside the app. `style_package` is next to the exe:
  - `manifest.json`;
  - `hmi\tiagen_logo_style.png`, the logo capsule;
  - `hmi\tiagen_banner_style.png`;
  - `design_reference\`.

  Another folder can be picked. Whoever changes that folder is responsible for what is in it. If it is incomplete,
  the build says what is missing and uses the builder's logo.
- **My own files:** the banner, logo and bar colour of v9.5. A v9.5 setting is kept as this choice, and nobody is
  asked again.
- **No company logo:** the TIA Structure Builder logo in the capsule.

The pictures reach the HMI as project graphics, which TIA Openness V20 cannot add yet:
- The build writes the missing ones next to the project in `hmi_graphics\`, already named for their graphic.
- The result sheet lists them under "Pictures needed".
- Drag them into Languages & resources > Project graphics, then build the pages again.

## Not proven on TIA yet
- `HmiGraphicView` with a project graphic, and the Uniform stretch (since v9.5).
- A button with no border (`BorderWidth` 0) for the tabs.

## v9.5

Fixes from the owner's second lucid_ gwtp build. The roadmap was planned with the Fable advisor.

## One run, start to end
In v9.4, after the HMI pages the app showed "Build complete" and unlocked the window. It then started the
HMI alarms as a second job by itself, which looked like an accidental click. Cancelling that job undid the
alarms.

Now the HMI part is one run. It does one attach, sets one save point for Cancel, writes the discrete alarms
first and then the ticked pages, and saves once.
- **Add-ons (PLC and HMI):** the PLC, then the HMI alarms and pages. The window stays locked throughout and
  one sheet comes at the end.
- **New project:** one HMI run per PLC, right after the PLCs. Home and the TIA connection offer come once,
  at the very end.
- **Cancel or failure:** undoes the alarms and the pages together. The PLC part is kept.

## What you tick is what you get
- The log names every part: `Ticked: ... | not ticked: ... | HMI alarms: yes/no`.
- Tabs lead only to the pages ticked in this build. An older page that is not built again keeps its own tabs.

## Network page: a fixed grid
- Every device is a card of the same width, on four columns. The cards of one row are the same height.
- Upper row: this PLC's CPUs, with the R/H pair side by side and its SYNC link, then the HMI.
- One bus line under the upper row.
- Lower rows: the IO devices with every card's status (power supply first), then the switches, then the
  other devices.
- Every LED is 12 px.
- Lines run only in the empty band and in the corridors between columns, so no line crosses a card.
- The PRIMARY / BACKUP field no longer has a white box beside its lamp.
- Device pictures come from the Siemens library: S7-1500 R/H, S7-1500, S7-1200, ET 200MP and SCALANCE.
  They are shown when the project has them as project graphics (`tiagen_cpu_rh`, `tiagen_cpu`,
  `tiagen_cpu1200`, `tiagen_et200mp`, `tiagen_scalance`). Until then the card shows the device type.

## Top bar and branding
- Every page of the builder has a dark top bar. The tabs sit on the right and Logout at the far right.
- **Branding...** is on the Existing page and in the HMI row of a new project. It sets the banner, an
  optional logo and the bar colour. Nothing is set by default.
- The banner stands at its own size and is never stretched. On a panel narrower than the banner it is
  fitted, kept in proportion.
- The tabs start where the banner's picture ends. The rest of the banner is its plain background.
- TIA Openness V20 cannot add a project graphic yet (not proven). The build therefore writes the missing
  pictures next to the project in `hmi_graphics\`, already named for their graphic, and says so in the log.
  Drag them into Languages & resources > Project graphics, then build the pages again.
- On a plc_ios page that holds your own banner, the bar is left out so it does not cover it.

## The old 'alarms' FB is retired
- hmi_alarms (FB47) holds everything the old 'alarms' FB10 packed: trips, switches, HH / LL.
- **New projects with HMI alarms:** FB10 and db_alarms are no longer made.
- **Existing PLCs, HMI alarms add-on:** FB10, db_alarms and the main OB network that only calls FB10 are
  removed. This happens only when nothing else uses them: another block, a network that does more, or an
  HMI tag. In that case everything is kept and the log names the users. Both blocks are in the backup of
  the run.
- **Add equipment:** the old call is not brought back beside hmi_alarms.
- Hubgrade's alarm words read the devices directly and are not affected.

## Also
- Time saved now counts the ticked pages:
  - login 1.5 h;
  - main 1 h;
  - network 2 h;
  - clock 0.5 h;
  - alarm pages 1 h;
  - racks as before.
- The About page lists the HMI pages. The protection line now says what this build has (the Ed25519
  licence).
- Fixed: `hardware.read_network` read a device's version from the wrong value when the device had none on
  its CPU / IM.
- Fixed: going on after an interrupted HMI build called a list as a function. The function is now
  `item_count`.

## Not proven on TIA yet
- `HmiGraphicView.Graphic` with a project graphic name, and `GraphicStretchMode` Uniform.
- The alarm control filter property (from v9.4).

## v9.4

## Fixes from the owner's lucid_ gwtp build (planned with the Fable advisor)
- **IM / ET LEDs were missing.** The HMI asked db_plc_status for the device's name ("S7-1500/ET200MP
  station_1"). The PLC writes the IM's name: `lucid_gwtp_rio~Head` -> `stations.lucid_gwtp_rio_run`. Both now
  use the IM's name, and the IO device is titled lucid_gwtp_rio as in TIA's network view. The LEDs light with
  the PLC as it is now; no rebuild is needed for them.
- **Network page shows one plant only.** It shows the subnets this PLC shares with the HMI being built, the
  PLC's IO devices, and the devices on those subnets. iwwtp, on its own network, is left out.
  - CPUs: name, the IP of every interface, and RUN / ERROR / MAINT.
  - IO devices: their LEDs and every card's status, power supply first. No more "+ 8 more".
  - Switch and HMI: name and IP, plus what the PLC knows (switch LEDs, HMI LIVE).
  - Another PLC on the line: name and IP.
- **R/H CPU IPs** were missing: the interfaces are now credited to their CPU while the CPUs are walked.
- **PRIMARY / BACKUP** was two texts on one spot. It is one field from the PLC (`rh.cpu<n>_role`, a new
  member - rebuild "Diagnostics and test mode" once).
- **Rack page 2** no longer draws the IM again (it is not physically there). The heading says
  "lucid_gwtp_rio (continued)".
- **Power supply:** its own housing in slot 0, before the IM / CPU, with its fault lamp. "no diagnostics" is
  shown for a PM load supply.
- **You choose what is built on the HMI.** This works for new projects (step 5) and existing ones (Detect HMI
  and the add-ons sheet). The parts:
  - Login + admin user;
  - Main;
  - Network;
  - Clock;
  - PLC I/O racks + card popups;
  - Alarms + Events pages.

  The pages made from db_plc_status are greyed out while the PLC has no diagnostics. Tabs lead only to pages
  that are there. Pages that are not ticked are left as they are.
- **New login page:** a dark technical background with a grid and circuit lines, a light "User Login" card,
  Username / Password with the hint inside, Sign In, and the error line.
- **New pages plc_alarms and plc_events:** the Unified alarm control, filtered to class Alarm or to the event
  class. The alarms page has "Reset plant" (db_sequence.hmiReset) when the PLC has db_sequence.
- **HMI alarms, valves:** FTO, FTC and noPosition only. An older hmi_alarms block can no longer bring Fault,
  Trip or Interlock back.
- **Not proven on TIA yet:**
  - the alarm control's filter property (when it is refused, the build says to set the filter in TIA);
  - the hint inside the login fields (a script on Visible, as the heartbeat uses);
  - see-through colours on the login page.

## HMI alarms (new add-on, new and existing projects)
Every fault of every device becomes a discrete alarm of the WinCC Unified HMI.

| Device | Bit (UDT member) | Alarm text |
|---|---|---|
| Pump / motor | fault, FTR, FTS, trip | `<desc>_fault_alarm`, `_failed_to_run`, `_failed_to_stop`, `_breaker_tripped` |
| Pump / motor | interlock | `<desc>_interlocked_by_process` - an event |
| Valve | Fault, FTO, FTC, Trip, noPosition | `_fault_alarm`, `_failed_to_open`, `_failed_to_close`, `_breaker_tripped`, `_no_position_detected` |
| Valve | Interlock | `_interlocked_by_process` - an event |
| Switch | out | from the PLC tag comment: LSLL1001 "Equalization Tank Low Low" -> `equalization_tank_level_low_low_detected` |
| Instrument | alarm_ll, alarm_hh | `orp_low_low_alarm_detected`, `orp_high_high_alarm_detected` |

`<desc>` is the device's description in lower case with underscores (rawPump_a -> raw_pump_a); with no
description, the comment of its tags; with nothing at all, the tag.

### How it is built
- **PLC:** FB `hmi_alarms` (root of Program blocks, FB47) with instance `db_hmi_alarms`
  (blk_db/hmi_alarms, DB47). Words alarms1, alarms2 ..., 16 bits each, every kind of device starting a Word
  of its own. It is written `#alarms1.%X5 := "db_motors"."P1401".udt.FTR;`. It is called from the main OB
  (network hmi_alarms). On an existing PLC only the members its UDTs really have are used.
- **HMI:** one tag per Word in the tag table `plc_alarms` (hmi_alarms1 -> db_hmi_alarms.alarms1, read
  continuously). One discrete alarm per bit:
  - name `<TAG>_<member>` (P1401_FTR), origin = the tag;
  - class Alarm, trigger tag + trigger bit, on rising edge;
  - interlocks use the class Event (made when the HMI has none).
- **Alignment:** each Word's comment in the PLC lists its bits. The HMI build reads it back, so an alarm can
  never sit on another device's bit.
- **Re-run:** the builder's alarms are updated in place (their IDs stay), new ones are made, and gone ones are
  removed. An alarm you made yourself is never touched; when it has the same name, yours is kept.

### Why Words and not one HMI tag per bit
16 alarms per HMI tag instead of 1: about 120 tags instead of about 1,900 on a plant like lucid_. That keeps
it under the panel's tag limit and the PowerTags.

"Tied but not raised" alarms come from the byte order of a Siemens Word. When the bits are reached through
an absolute address or an Array of Bool overlay, HMI bit 0 is byte 1 bit 0, not the bit you expect.
`%Xk` is bit k of the value, so HMI trigger bit k is that bit, and the builder never uses arrays or overlays.

The tags are also read continuously: a trigger tag read only "on use" can miss an alarm while no screen
shows it.

### Where
- **New project:** step 5 has the row "HMI alarms" (only when the hardware has an HMI). After the PLCs,
  the alarms are built on the HMI that is connected to each one.
- **Existing project:** add-on "HMI alarms". It builds the PLC part, then the HMI alarms in the same run.
- **Add equipment:** it does not move the bits, so the HMI stays right. Run "HMI alarms" again to give the
  new devices their alarms.

## Not yet proven on real TIA (the next build is the test)
- The Openness names of the discrete alarm, from the V20 API: RaisedStateTag, RaisedStateTagBitNumber,
  AlarmClass, TriggerMode, Origin, EventText.
- Whether the alarm text takes the rich-text form (plain text is the fallback).
- Whether the Event class can be made, and the trigger-bit numbering on a running panel. Check: set only
  alarms1.%X0 and alarm 0 must come.

## v9.3

## Descriptions the owner's way
Every channel's PLC tag comment and HMI description follow PLCTags_comments_sample.xlsx: the description in
lower case with underscores, then what the signal is - raw_pump_a_auto_status, raw_pump_a_run_feedback,
raw_pump_a_trip_alarm, ..._start_command, ..._open_command / ..._close_command, ..._opened_feedback /
..._closed_feedback, ..._vfd_speed_feedback, ..._speed_reference. A switch or an instrument is its name
(..._low_level_switch, ..._level_transmitter). No relay number. A spare shows its name.
On an existing PLC, a comment that is only the bare description (rawPump_a, from builds before v9.3) gets
its signal when Diagnostics is rebuilt, in TIA as well (written only while the comment is still that old
text). Bare means: equal to the equipment's description, or - description unknown - the same text on every
one of its two or more signals. Any other comment was written by a person and is left alone.

## PLC names
- Standalone or main PLC: `<project>_plc`, any further one `<project>_plc_2` ...; one remote
  `<project>_remote_plc`; several `<project>_remote_plc_1`, `_2` ...
- R/H pair only: `<project>_primary_plc` and `<project>_standby_plc`. Existing projects are not renamed.

## Diagnostics (db_plc_status.net, compiled 0 errors on azWTP, 1517H V3.1)
- HMI heartbeat: the panel toggles a bit every second; `hmiLive` goes off after 5 s without a change.
- PLC clock as text (RD_LOC_T): `clockTime` hh:mm:ss, `clockDate` dd-mm-yyyy.
- Memory card of each CPU (GetSMCinfo, both CPUs of an R/H): present, size, used.
- R/H: both sync modules of each CPU (module and fibre), and a role per CPU: PRIMARY green; BACKUP green
  while paired, orange while not synchronised, red when it does not answer.
- Every CPU PROFINET port: no fault reported.
- Power supplies of the IO devices: a fault lamp.
- The diagnostics FB is compiled right after it is generated. When it does not compile, the ports, sync
  modules and memory card are each tried on their own on top of the heartbeat and clock, and every one that
  compiles is kept; if even the heartbeat and clock do not, the IM LEDs, then R/H, then the card LEDs fall
  away. The build says once which parts are missing.
- A card the CPU cannot ask has no fault lamp (it showed green before, though nothing read it).
- Changeover: gives up after 30 s when the backup does not take over (switchoverRefused).

## HMI
- A tab bar in the banner space of every page: Main | Network | Clock | Rack 1 | Rack 2 ... | Logout. The page
  shown is green with a white border. "more >" and "< back" are gone.
- Login page (the panel starts on it): user, password (hidden), Login; "Wrong user name or password". The tabs
  open a page only after a login (per client: the login tags have Session scope). User `admin` /
  `Ag654321++` with the HMI Administrator role is made once; users and passwords are changed in TIA:
  Security settings > Users and roles.
- A screen of yours named plc_login, plc_main, plc_network or plc_clock is never replaced: the build stops
  before writing anything and says so.
- The pages size themselves to the panel (tabs, tiles, buttons, network boxes); on a small panel the rack
  tabs become R1, R2 ... and devices that do not fit on the network page are listed at its foot.
- Network page: the CPU, its own rack cards and the IO devices of this PLC carry lamps; another PLC or HMI
  of the project shows name, type and addresses only.
- Main: PLC, stations, outputs and HMI state, a button to every page.
- Network: CPUs, HMI, switches and IO devices with article number, firmware and the IP of every interface;
  each device on the line of its network; R/H sync link; cards and power supply with their fault lamps.
- Clock: the PLC's time and date, large.
- Rack pages: R/H CPUs show the role lamp with PRIMARY / BACKUP, SYNC 1, SYNC 2 and MEMORY CARD.

## Cancel
Cancel during the HMI build returns the project to how it was when the HMI build started (it is saved
there); the PLC part of the run is kept. A failed HMI build offers the same undo.

## Limits
- WinCC Unified V20 has no runtime control to add or remove users on the panel.
- The network lines follow the networks (subnets). Port-to-port cabling is shown only when it is drawn in
  TIA's topology view (azWTP has none).
- The heartbeat runs while one of the builder's pages is shown.

## v9.2

Fixes from the owner's test of v9.1. Built with PyInstaller as dist\TIA_Structure_Builder.exe (not the
protected Nuitka build); the protected v9.1 is in dist\Release history.

## Start over clears step 5
"Start over" on the New project page cleared the hardware, roles, tags and check, but the add-ons step kept
its settings: the process-unit counts of the previous project (1 RO, 2 sand filters, 1 carbon filter) were
built into the next project. Start over now also resets step 5:
- every process-unit count goes back to 0 and the units card is hidden;
- the add-ons go back to their defaults (pump statistics and flow totalizers ticked);
- the HMI row is unticked, cyclic interrupt 100 ms, Modbus factor x 100, time zone Kuwait/Riyadh.

## Tags step: no sideways scroll, no empty box
- The table always fits the step: the tick box and the buttons keep their width, the text columns share
  the rest. A cut value shows in full when you hover over it.
- The tick-box column is called "Comms only". The tick box has no text of its own; before, the column
  title and the box text side by side made the table too wide.
- The table is only as tall as its rows. There is no large empty box under a single PLC.

## Add-ons step: the units card is not squeezed
The cyclic interrupt, Modbus factor and time zone settings are now inside the scrolling part, under the
HMI row. Before, they sat below it and the units card was cut to a thin strip. When you tick Process
units, the page scrolls to the card.

## R/H systems: both CPUs in the PLC program
The builder only found the CPU that carries the PLC software (azWTP_plc); the standby CPU
(azWTP_standby_plc) has none, so the diagnostics read one CPU ("Local1~Common") and the HMI drew one.
CPUs are now found by their classification, and the diagnostics FB of an R/H system:
- reads the LEDs of both CPUs (Local1~Common and Local2~Common): RUN, ERROR, MAINT, REDUNDANT;
- asks RH_GetPrimaryID which CPU is primary now (db_plc_status.rh.cpu1_primary / cpu2_primary);
- sets rh.redundant while the system is in RUN-Redundant;
- fills cpu.* (RUN, ERROR, MAINT, FORCE, LINK ...) from the CPU that is primary now. It read CPU 1 (Local1)
  always, so after a changeover cpu.* showed the backup, and CPU 1's LEDs were read twice.
Compiled on a copy of azWTP (CPU 1517H-3 PN V3.1): 0 errors, 0 warnings.

## Changeover from the HMI
The "R/H system" housing has "Changeover" (arm) and "Confirm". The PLC acts only in RUN-Redundant and
drops the arm after 10 s. It sends RH_CTRL mode 8 (the primary goes to STOP, the backup takes over without
a stop), waits 10 s, then RH_CTRL mode 7 (SYNCUP: the stopped CPU comes back as the new backup). The
CHANGEOVER lamp is on while it runs. Needs R/H firmware V2.9 or later. No RUN/STOP buttons: a CPU in STOP
cannot be started from its own program or from the panel.

## The IM of every IO device
db_plc_status.stations.<station>_run / _error / _maint, from GET_DIAG on the IM (MaintainanceState - Siemens
spells it that way). The IM housing on the HMI shows the three LEDs.

## HMI plc_ios page
- Rail 1: CPU 1 and CPU 2, each with its own LEDs and PRIMARY lamp, then the "R/H system" housing (RUN-
  REDUNDANT, station and module fault, CHANGEOVER, OVERRIDE, cycle time, changeover, release all).
- Every IO device starts its own rail with its IM (RUN, ERROR, MAINT), then its cards. When the cards go on
  on the next page, the IM heads that page again.
- "more >" sits at the end of the last rail, where the cards go on; "< back" is in the heading.
- Article number and firmware of every CPU and IM on its housing, the firmware on every card, the full
  article number in the card's Details heading.
- Single-CPU projects keep their CPU housing; the IO devices get the same rails and IM LEDs.

## Descriptions in the card tables
The Description column was empty on a new project: the diagnostics wrote "P1301 Multiflo feed pump" without
the PLC tag's comment. Every channel now carries its PLC tag comment, the owner's standard
(PLCTags_comments_sample.xlsx): P1301_runFB - multiflo_feed_pump_1_run_feedback, relay_r1_..._start_command.
A spare shows its name (di_1_I0_0_spare), in grey.

To get all of this on an existing project: rebuild "Diagnostics and test mode", then "HMI: PLC I/O pages".

## v9.1

**Protected production release** (Nuitka native build, encrypted block library, signed licence):
`dist\TIA_Structure_Builder.exe`. It gathers everything since v8.0 and was reviewed before release by six
independent checks - quality, testing, an automation (TIA) expert, a graphic designer, a Python developer and
a debugger - each re-checking the fixes until every one of them reported all good.

## PLC side

- **Modbus:** the MB_SERVER box sits straight in main [OB1] (network `modbus_tcp_server`), its instance
  `db_mb_server` in System blocks > Program resources; no `modbus_server` FB / `db_modbus_server`.
  The Modbus connection now has **ID 100** - it shared ID 1 with the first remote-PLC link, which compiles
  and then one of the two never connects.
- **Output override stays last:** networks added to OB1 later (an equipment build) go in *before*
  `output_override`, so a forced output can never be overwritten by the program while the HMI shows it forced.
- **A real output is never treated as a spare:** a channel whose PLC tag is of another type (an AO declared
  Word or Real) is no longer zeroed for one cycle when its override is released.
- **Diagnostics on a CPU with clock memory off:** the 1 Hz bit is checked for a Diagnostics-only build as
  well (it failed to compile), and the override uses the PLC's own clock bit name.
- **Block folders:** add-on FBs in the root, their DBs in `blk_db/<add-on>`; moving a block back to the root
  can no longer lose it (it is put back where it was if TIA refuses).
- **Online PLC:** a PLC TIA is online with is taken offline before reading or building.
- Log: "channels: N of M are used by the program" no longer counts `_spare` tags as used.

## Licence and security

- **Licence keeps working when Windows removes `wmic`** (Windows 11 24H2+): the board UUID is also read
  without it, and a key for either form of this PC's code is accepted. The machine code shown never changes.
- A `licence.key` next to the exe is found in the native build.
- **No decrypted block library left behind:** every temporary folder of a build (generated sources,
  exported OBs) is deleted when the app ends.
- Owner login no longer crashes on a non-ASCII user name.
- The protected build script stops at the first failed step, runs the tests first, and refuses to put an exe
  in `dist` unless its self-test reports the encrypted library and every module (.NET bridge, UI automation,
  Excel, crypto, the TIA modules) present.

## Stability (crashes found and fixed)

- Hardware dialog: CPU quantity 0 / CPU removed, and a hardware list with no CPU.
- After a new-project build: the TSEND_C / TRCV_C connection offer was never shown (the page reset first).
- A licence refused at build start left the window locked for good - and the following sheet offered
  "Undo all changes", which would have closed the project without saving. Now it simply unlocks.
- A damaged line in the build history (missing time, `"plcs": null`) stopped every build from starting.
- Closing the window while a read waits on TIA ended the process with an error: it now exits cleanly.
- The System check no longer talks to TIA while a read is running (could crash the .NET bridge).
- Undo of a new project could close another TIA project whose folder name starts the same.
- Saving a sample over a file open in Excel; worker errors now write their full traceback to crash.log;
  the crash dialog is only shown from the window's own thread.

## Interface

- **Short screens (1366x768):** Home, About, System check and New project scroll instead of squeezing;
  the log panel gives way first.
- **Fun facts:** 22 facts in three groups; above 8 facts the story bar is one calm track with "3 / 22";
  the text changes with a fade only (the moving labels stuttered at 41 ms per frame).
- Home: the title sits where every page's title sits, spacing groups the blocks, stat captions sit under
  their number, equal gutters.
- Log sheet: columns share the room in proportion (Job and PLC were cut to "Add-o..."), tooltips show a cut
  value, no stray box at the table corner.
- The sidebar pill no longer stretches over half the sidebar on the Block logic page.
- Build card: the project keeps its own case ("BUILDING · baseWTP"), the live output in the mono font.
- Sheets: no accent crescent on top. "switches", real plurals, real ellipses, no developer notes in tooltips,
  the System check points to the TIA Portal button (there is no Settings page), the idle "00:00" is hidden.
- The two shipped samples fit each other (one more AI card in the hardware sample).

## v8.5

Trial build (PyInstaller): `dist\TIA_Structure_Builder.exe`. Everything of v8.4 is in it.

## Modbus: the MB_SERVER box straight in the main OB

The owner's layout - as TIA makes it when MB_SERVER is dragged into OB1 by hand:

- **main [OB1], network `modbus_tcp_server`:** the MB_SERVER box itself (DISCONNECT = FALSE,
  MB_HOLD_REG = `db_wMB_data`.wMB_data, CONNECT = `db_wMB_comms`.connect).
- **`db_mb_server`** (its single instance) in **System blocks > Program resources**, next to `MB_SERVER_1`.
- **No `modbus_server` FB and no `db_modbus_server` any more** - one FB and one DB fewer.
- Unchanged: `mb_wMB_data_mapping [FB33]` at the root, `db_wMB_comms`, `db_wMB_data`,
  `db_wMB_data_mapping` in `blk_db/modbus_writing`.

The MB_SERVER version is found once per build with a throw-away block that is deleted again (V4.1 on TIA
V20). If a TIA takes no version as a ladder box, the server call goes into `mb_wMB_data_mapping` (SCL) as
before, and the log says why each version was refused.

## Fixed: "'NoneType' object has no attribute 'of'" after a new project

The build itself was fine (comssNEW: both PLCs 0 errors, saved). When the app went back to Home it cleared
the new-project page: the hardware plan first, then the check list - and clearing the list redrew the old
preliminary check without a plan. The list is now cleared quietly, and the check view does nothing without a
plan.

## A PLC built with v8.4 or older

A Modbus **rewrite** puts it right: the old `modbus_tcp_server` network (the call of `modbus_server`) is taken
out of the main OB first, then `modbus_server` and `db_modbus_server` are deleted, and the box goes in.
A full rebuild of a new project removes them too.

Tested on a copy of baseWTP as built by v8.4 (the owner's project was not touched): rewrite -> box in
network 9, `db_mb_server` in Program resources, whole PLC 0 errors; a second rewrite on top -> the same,
0 errors, 0 warnings.

Not tested yet: a complete new project with Modbus (the OB1 is generated whole there; covered by unit tests).

## v8.4

Trial build (PyInstaller): `dist\TIA_Structure_Builder.exe`.

## "13 blocks could not be read" - fixed

- The blocks compiled fine. TIA Portal was **online** with the PLC (PLCSIM), and while online it refuses every
  block export: *"This function is not supported in online mode."* The message blamed the compile.
- Reading a PLC, building on it and building HMI pages now take an online PLC **offline** first, and say so
  in the activity log. PLCSIM and the HMI runtime keep running; press *Go online* in TIA Portal again when
  you need it. Measured on baseWTP: 13 unreadable -> 0, all 85 blocks read.

## Block folders (your tree)

- `diagnostics [FB35]`, `overrides [FB37]`, `mb_wMB_data_mapping [FB33]` and `modbus_server` go in the
  **root of Program blocks**.
- Their DBs go in `blk_db/diagnostics` (`db_diagnostics`, `db_overrides`, `db_plc_status`) and
  `blk_db/modbus_writing` (`db_wMB_comms`, `db_wMB_data`, `db_wMB_data_mapping`, `db_modbus_server`).
- No `blk_diagnostics` folder any more. A PLC built before is put right on its next build: the FBs move back to
  the root, the DBs into `blk_db/...`, and an empty `blk_diagnostics` is removed.

## Modbus server as its own block again

- `modbus_server [FB36]` (the MB_SERVER box, ladder) with `db_modbus_server` had not been built since
  3 Nov: the log said "this TIA Portal would not take MB_SERVER as a ladder block" and the server call went
  into `mb_wMB_data_mapping` instead. That was wrong. TIA V20 takes MB_SERVER V4.1 fine. The builder had just
  re-imported `db_wMB_data` (for the register comments), and the compile of `modbus_server` then failed
  with *Block "db_wMB_data" that is accessed has not been compiled*. The DBs are now compiled first.
- Tested on a copy of baseWTP (Modbus rewrite): `modbus_server [FB36]` at the root, `db_modbus_server`,
  `db_mb_server`, `db_wMB_*` in `blk_db/modbus_writing`, 2 networks in OB1, whole PLC 0 errors.
- If a version is refused, the log now says why for each one (it was silent).

## Window

- The window cannot be made smaller than it opens (the pages squeezed into each other). Larger and
  maximised are fine.
- While a build runs the **X is greyed out** (and Alt+F4 does nothing): the way out is *Cancel* on the build
  card.
- The screen-fit check on opening never ran (a second `showEvent` replaced it) - it runs again.

## About page

- The *New in* line is gone.
- The gap above the three cards, with their bottom cut off: a card that rose in while a previous rise was
  still running ended 18 px too low. Fixed for every page and card that rises in.

## Smoother motion

- Pages, cards, sheets and the build card now move a **picture** of themselves (taken once) instead of the
  live widgets. Before, every frame re-drew every styled frame and label through an opacity effect. Measured
  page entrance: 16 ms median frame.
- Windows timer set to 1 ms while the app runs: the default 15.6 ms tick made 16 ms frames uneven.
- Counting numbers: tabular digits, held at their final width while counting (the text beside them no
  longer shifts), and a new count stops the one still running on the same number (two were writing in turn).
- Sheets grow in as one scaled picture instead of laying the sheet out again on every frame.

## Build card: Show details

- The live output follows the newest line again after *Show details* (opening it re-wrapped the text and the
  follow stopped). Scroll up to read: it stays; scroll to the bottom: it follows again.
- The card no longer pokes past the window edge for a moment when the details open: it is laid out at once.

## Fun facts

- 22 facts in three groups, taken in turn: **Last build**, **On this PC** (estimates, marked so) and
  **The builder** - what it can do, what it is built with, the security (Ed25519 licence keys, one PC per
  key, AES-256-GCM library, Nuitka native build), lines of code, versions, weeks of programming.
- Plain words: a number, what it is, where it comes from. Coffee breaks and "% of the run" are gone.
- The builder's numbers are checked by a test against the source tree, so they stay true.

## v8.3

Trial build (PyInstaller): `dist\TIA_Structure_Builder.exe`. 100 tests pass, exe self-test passes.

**To get the fixes on a PLC:** build *Diagnostics* again, then *PLC and HMI pages* (the override FB,
db_plc_status and the HMI pages all change).

## Output override (PLC: `overrides`, `db_plc_status.override`)

- **No master switch.** Each output is taken over on its own, from its own popup. Before, the CPU card's
  OUTPUT TEST switch applied every force bit that was set at once; it is gone.
- **The HMI shows what really goes out.** While an output is taken over, `signals` (and for an analog
  output `analog.*_mA` / `_ok`) carry the forced value. Before they carried the program's value, so a forced
  output looked off and a forced 13680 showed 0 / 4.00 mA.
- **Orange means forced.** The Forced lamp is the force bit, and there is no longer a second switch that
  had to be on as well.
- **Given back = 0.** When an output is released its force value goes to 0. A spare output (no program
  writes it) goes to 0 / FALSE as well; a program output is the program's again in the same cycle.
- **OVERRIDE lamp + Release all** on the CPU card: `override.active`, `override.count`, and
  `override.releaseAll` that gives every output back. `override.limit_s` > 0 releases everything after that
  many seconds.
- The CPU's own MAINT LED stays off: this override is program logic, not a CPU force (a force from a TIA
  force table lights MAINT on a real CPU and in PLCSIM). The OVERRIDE lamp is its equivalent.

## HMI pages

- **State buttons instead of toggle switches.** The Unified toggle switch drew its knob opposite to where
  it was expected and was read the wrong way round. Now the button says what is: grey *Program* / orange
  *FORCED*, grey *0 OFF* / green *1 ON*. Tap to change.
- **Several popups at once.** Every card table and every output popup opens in a window of its own, a
  little offset, so two or three can be open side by side.
- Steps in the output popup: *1 Take over*, *2 Value*.

## Spare channels

- A spare channel's PLC tag is named `<card>_<address>_spare` - `ao_1_QW76_spare`, `di_4_I7_4_spare` - with
  the same text as its comment, Int on an analog word (no more hex), Bool on a bit. TIA's own default tags
  (`Tag__639301661585128313`) on such channels are renamed; a spare with no tag gets one in the default tag
  table. A real tag is never touched.

## Application

- **Fun fact card redesigned:** one big number, a few words, one line of context - e.g. *35x faster than
  by hand*. A story bar fills while a fact is on screen; the number counts up, the words rise in, the badge
  blooms. Mouse on the card holds it, a click goes on.
- **Motion:** every button answers a click with a ripple; sheets grow in with a small spring; pages and
  cards rise in further and slower; Home cards lift under the mouse.

## v8.2

Trial build (PyInstaller): `dist\TIA_Structure_Builder.exe`. 98 tests pass.

## HMI counter on Home

The card counted HMIs (2), while the Log sheet had 3 HMI builds. It now shows the builds - "HMI builds
(PLC I/O pages)" - and the line under it says on how many HMIs and what the last build made.

## About page

Same content, more room, after `better-layout` and `apple-design`:

- 24 px between the blocks and inside every card, 18 px between the lines of a list - the gap between
  groups is larger than the gap inside one, so the page reads as three groups, not one dense block.
- A small tracked eyebrow over each card (WHAT IT DOES, BUILT WITH, RUNS ON, MADE BY); the item in
  semibold, its explanation in the muted body colour; slightly tighter tracking on the large name.
- What is new in this version as chips under the title instead of one long line.
- The three cards share their top edge and their height; the blocks rise in one after another.

## HMI connection (from v8.1, completed)

When the HMI has no connection to the PLC, the sheet shows how to draw it in TIA Portal and offers
**It is connected - check again**: the builder reads the HMI again and starts the pages as soon as the
connection is there, or says it is still missing. **Cancel** stops the HMI part only.

## v8.1

Fixes after the review of v8.0. Trial build (PyInstaller, not protected): `dist\TIA_Structure_Builder.exe`.
The protected v8.0 is in `dist\Release history`. 97 tests pass.

## About page

Back to the v7.6 layout - it fits the window, nothing to scroll: the product with what is new in this
version, the owner, and three cards of one-liners (what it does, built with, runs on). HMI and the next
step are in those lines. The numbers and the roadmap of v8.0 are gone from it.

## Dialogs and tooltips stay inside the window

- A confirm sheet is never taller than the window: the header and the buttons stay in sight, the body
  scrolls between them. (The HMI sheet ran out of the bottom of the window.)
- Every tooltip of the application is wrapped to a width that fits its window and placed so it stays in
  it - beside the pointer, above it when there is no room below, moved left when there is no room on the
  right.

## The window does not close during a build

The close button shows a sheet instead: wait, or press Cancel on the build card (it stops after the
running step and undoes the build). Before, the window could be closed with the build half done.

## Build card

- Like an installer: the steps on the left with their times, **Show details** at the bottom left opens
  the live output on the right (every line of the build, scrollable; it follows the newest line unless
  you scroll up). The card grows sideways for it and never past the window.
- The running step shows a small circuit with pulses running through it instead of a turning ring.

## Fun facts

The last build comes first - its time and the senior work it replaced, its longest step, how it compares
with the last builds of the same kind, its warnings - with a fact about all builds between them. The
eyebrow says which one it is (LAST BUILD / FUN FACT); the badge rises in with each new fact.

## PLC tag comments the owner's way

Learned from `PLCTags_comments_sample.xlsx` (`core/tag_comments.py`):

| tag | comment |
|---|---|
| `P1403_runFB` | `multiflo_sludge_extraction_pump_1_run_feedback` |
| `P1302_aiFB` | `multiflo_feed_pump_2_vfd_speed_feedback` |
| `AG1404_aoCMD` | `flocculation_tank_mixer_speed_reference` |
| `P1404_startCMD` | `relay_r14_multiflo_sludge_extraction_pump_2_start_command` |
| a free channel | `spare_di4_28` |

- **Existing project, diagnostics:** a PLC tag on a channel that has no comment gets one, written into
  the PLC tag table itself. The diagnostics, the watch tables and the HMI pages then carry it. Tags that
  have a comment are not touched.
- **New project:** a signal whose equipment has no description in the tags document gets the same.
- Free channels are named `spare_<card>_<channel>` instead of "spare channel - no signal on it yet".

## HMI

- **Screen folders:** `panels_general`, `panels_popups` and `panels_process` - the ones that are missing
  are made when the pages are built.
- **The HMI connection:** checked before the pages are built. If the HMI has none to the PLC, the sheet
  says so and how to draw it.

### Why the builder does not make the HMI connection itself

Measured on `baseWTP` with TIA Portal V20: `Connections.Create` makes a connection, but its partner
(`Partner`, `Station`) is read only, and an HMI tag cannot name a PLC tag without one. TIA Portal sets
the partner only when the connection is drawn in the network view. So the drag stays a hand step. The
next attempt is TIA Portal V21's connection objects, or driving the network view the way the TSEND_C
dialogs are driven.

## Not verified

The window was checked off screen (About, the sheet in a 1360 x 880 window, the build card with its
details). The tag comments written into a real PLC and the screen folders were not run against TIA
Portal in this version.

## v8.0

The PLC and its HMI pages built in one run, licence keys that can end, a new About page.
Protected build (Nuitka): `dist\TIA_Structure_Builder.exe`. Key generator: `dist\TIA_Key_Generator.exe`.
97 tests pass.

## 1. One run for the PLC and the HMI

**Existing project**

- When "Diagnostics and test mode" is among the add-ons, the confirm sheet has three buttons:
  **Cancel**, **PLC only**, **PLC and HMI pages**. One question, asked once, before anything starts.
- With *PLC and HMI pages* the build card stays up from the first PLC step to the last HMI screen. No
  sheet and no Home page in between; one result at the end names both parts.
- Compile errors in the PLC stop the run after the PLC part, so the HMI is not built on a broken block.
- *PLC only*: **Detect HMI** builds the pages any time later, from the diagnostics the PLC has then.

**New project**

- The Add-ons step has a new row, **HMI: PLC I/O pages**. It can be ticked when the hardware has an
  HMI and "Diagnostics and test mode" is ticked; otherwise the row says what is missing.
- The pages are built last, after the hardware and the program of every PLC are finished, because
  the names and descriptions come from the PLC.

**Said to the user**

- The confirm sheets and the activity log say: keep the `plc_ios` screens closed in TIA Portal while
  the HMI part runs - an open editor makes it many times slower.

## 2. HMI pages: two corrections

- **The switch on the CPU housing was unreadable.** A Unified switch gives half its width to the
  slider, which cut "OUTPUT TEST OFF". The switch now reads OFF / ON and "OUTPUT TEST" stands above it.
- **Folders.** All card tables of a kind stay together (`ao/plc_ios_ao_1`, `ao/plc_ios_ao_2` ...);
  the popups of each output card are in a folder of their own beside them (`ao/ao_1/plc_ios_qw6` ...).
  The same for `do`. Inputs have tables only (`di`, `ai`).

A project built with v7.6 has the switch and the folders of v7.6 until its pages are built again.

## 3. Licence keys can end

- The key generator has **Valid for**: Unlimited, or a number of Days, Months or Years. It shows the
  last day the key works before the key is issued.
- A key that ended is refused with its end date and the machine code to send for a new one. System
  check shows the days left.
- Keys issued before v8.0 carry no end and keep working.
- Setting the PC clock back does not revive a key: the application remembers the latest day it ran.

## 4. About page and counters

- **About** is a new page: the product, four numbers of this PC that count up when the page opens, a
  table of every capability and the job it is available in, the roadmap in three columns (shipped, in
  work, planned), what it is built with, and the owner.
- **Home** has a fourth counter: HMIs with PLC I/O pages.
- The HMI builds are in the Log sheet with a time-saved estimate.

## How long the HMI build takes, and what can make it faster

About 43 minutes for 18 cards (408 channels, 160 outputs, about 6000 screen objects).

- **Why:** TIA Openness for Unified takes one property of one object per call, about 0.05 s each. A
  lamp is two circles; a table row is five objects.
- **Tried and not usable in V20:** setting several attributes in one call ended the Openness session;
  a colour mapping on a tag dynamization closed TIA Portal.
- **What will make it many times faster (in work):** a faceplate library. One faceplate "channel
  lamp" with a tag as its interface is one object and two calls per channel instead of two objects and
  twelve calls; the same for a table row and for the output popup, which would become one faceplate
  opened with the output as its parameter - 160 screens less.
- **Today:** keep the screens closed during the build; a build that was interrupted can be run again.

## Not verified

- The in-app flows of this release (three-button sheet, the continuous run, the new-project row) were
  run off screen up to the point where TIA Portal is called; the HMI build itself was run for real
  on `lucid_` with v7.6. The first full run through the buttons is still to do.
- New project: the HMI needs an HMI connection to the PLC. The builder does not make it yet; without
  one it says so and the pages are built with Detect HMI after the connection is drawn.
- Nothing was seen on a running panel: the popup call (`OpenScreenInPopup`) and the card fault LEDs
  need one look in simulation.

## v7.6

The PLC I/O pages of the HMI, redone after the first review, and offered together with the diagnostics.
Trial build: `dist\TIA_Program_Generator.exe`. 92 tests pass.

## 1. The PLC I/O pages, new layout

**Screen `plc_ios` - the cabinet**

- A heading bar in the project's dark red with white text; the legend sits inside it.
- A DIN rail runs behind each row of modules.
- The CPU and every I/O card are housings on the rail. The cards stand in the order a cabinet is read:
  digital inputs, digital outputs, analog inputs, analog outputs, each by its number - `do_4` beside
  `do_3`, wherever it was plugged in later. Analog cards start a rail of their own.
- A digital channel is a lamp: grey = off or spare, green = on, amber = an output that is taken over.
  **An input is an indication only; nothing on it can be pressed.**
- An analog channel shows mA. Its dot is green on a healthy reading (4..20 mA, no wiring fault), red
  on a wire break or over range, amber while forced, grey otherwise.
- Every card has its own fault LED (green healthy, red fault or missing).
- One button per card: **Details**.

**Details - one card as a table** (popup `plc_ios_<card>`)

- Heading bar, then a real table: State | Address | Tag | Description, left aligned with padding,
  white on dark cells, dark red column heads.
- The three text columns are as wide as their longest entry, and one font size is used for the whole
  table: the size is stepped down (9, 8, 7) until the longest description fits. No text is centred,
  none gets a scroll bar.
- Outputs add **Forced** (lamp) and an **Override** button per row. Analog adds Raw and mA; analog
  inputs add Wire break and Over range.

**Override - one output in a popup of its own** (popup `plc_ios_q77_0`, `plc_ios_qw6` ...)

Read from the top: what the output does now, then three numbered steps.

1. **Output test** - on. One switch for the whole PLC (the same one as on the CPU housing).
2. **Force this output** - takes it away from the program.
3. **Value** - 0 / 1 for a digital output; a raw value 0..27648 for an analog one (0 = 4 mA,
   13824 = 12 mA, 27648 = 20 mA).

Force off, or output test off, and the program has the output again. This is PLC logic
(`db_plc_status.override`), not a CPU force - nothing stays forced in the CPU.

To force `%Q77.0`: Details on its card, the row `%Q77.0`, Override, then steps 1 to 3.

**Where the screens go**

- `plc_ios` in `panels_general` (when it exists, its banner is kept and the rest is filled; otherwise
  it is made and the top 48 px are left empty).
- Every popup in `panels_popups / panels_plc_ios`.

## 2. Asked together with the diagnostics

- **Existing project:** when "Diagnostics and test mode" is among the add-ons, the builder asks
  *Build the PLC I/O pages on the HMI as well?* - **Build them too** runs the HMI build right after
  the PLC build; **Later** leaves it.
- **Later:** *Detect HMI* on the Existing project page. It looks at the HMI for the PLC I/O pages and
  the `plc_ios` tag table only. If they are there they are removed and built fresh from the
  diagnostics the PLC has now; if not, everything is made from scratch. The other screens of the HMI
  are neither counted nor touched.
- **New project:** when the hardware has an HMI and a PLC was built with diagnostics, the same
  question is asked at the end of the build.
- The HMI build now saves the project when it is done.

## 3. Diagnostics

- `db_plc_status.analog.<channel>_ok` (Bool): the raw value is between 0 and 27648.
- The fault LED of a card is found by the module's name when the station is spelled differently in
  the hardware and in the system constant (it matched 0 of 18 cards before, 18 of 18 now).

## 4. The dialog that was cut off

The *Add the PLC I/O pages* sheet put the panel's article number into a number tile, which pushed the
third tile out of the sheet. Tiles now hold short numbers only; panel and version are a line of text.

## 5. One place for the application

- `dist\TIA_Program_Generator.exe` is the current version. `dist_v75` is gone.
- Older builds are in `dist\Release history`.

## Limits

- **Time.** Openness takes one property of one screen object per call. A plant of 18 cards
  (408 channels, 160 outputs) is about 6000 objects: roughly 50 minutes. Keep the `plc_ios` screens
  closed in TIA Portal while it runs - an open editor makes it many times slower. A build that was
  interrupted can be run again; it starts fresh.
- **Not seen on a running panel.** The pages were built into a real project and drawn from the same
  layout code as a preview (`tools/preview_hmi.py`), but the HMI was not compiled or started from
  here: Openness has no compile for Unified. The popup call (`OpenScreenInPopup`) and the card fault
  LEDs need one look in simulation.
- **New project:** the HMI needs an HMI connection to the PLC. When it has none the builder says so;
  it does not make the connection yet.
- WinCC Unified only.

## v7.5

The diagnostics name every channel of a finished PLC, and the first HMI feature: the PLC I/O pages.
Trial build (`dist\TIA_Program_Generator.exe`). 89 tests pass (12 new).

## 1. Diagnostics: a channel is no longer called "spare" when it has a tag

On a PLC that was read from TIA Portal (no tags document) every channel was written into
`db_plc_status` as `%I0.0  spare channel - no signal on it yet`. The names were taken from the tags
document only, and an existing project has none.

- The builder now reads the PLC tag tables (name, address, comment) and names each card channel by
  the tag on its address: `%I0.0  AG0301_autoFB - raw_water_tank_submersible_aerator_auto_status`.
  The member becomes `I0_0_AG0301_autoFB_hmi_monitoringFB`, and the code reads the tag by name.
- When several tags sit on one address the Bool / Int one wins (a Word laid over sixteen inputs is an
  overlay, not the signal).
- A tag of another data type on a channel (a Real, a struct) keeps its name in the comment and is read
  by its address.
- The log says how many channels carry a tag: `channels: 408 of 408 carry a PLC tag, 0 are spare`.

Build diagnostics last, when the tags of the plant are final: rebuild it ("Rewrite it") after tags
change, and the names follow.

## 2. Diagnostics: analog channels in mA, with their wiring faults

`db_plc_status` has a new part, `analog`:

| member | type | meaning |
|---|---|---|
| `<channel>_mA` | Real | raw 0 = 4 mA, raw 27648 = 20 mA (inputs and outputs) |
| `<channel>_wireBreak` | Bool | raw value -32768 (inputs) |
| `<channel>_overflow` | Bool | raw value 32767: over range, check the polarity (inputs) |

Worked out in the `diagnostics` FB, so the HMI, Modbus and OPC UA clients all read the same figure.

## 3. HMI: the PLC I/O pages (existing project)

New button on the Existing project page: **Detect HMI ...**

- It reads the WinCC Unified HMIs of the project: panel, version, screens, connections, tag tables.
- On an HMI that already has screens the builder says so and adds one thing only: the PLC I/O pages.
  Your screens, popups, tags, alarms and scripts are not touched.
- It needs "Diagnostics and test mode" in the PLC (the pages show what `db_plc_status` holds - read
  from the block itself, not guessed) and an HMI connection to that PLC, which it reuses.

What is made:

- **HMI tag table `plc_ios`**: one tag per member of `db_plc_status` (`db_plc_status_cpu_run` ->
  `db_plc_status.cpu.run`), plus the instance data of `db_diagnostics` and `db_overrides`, symbolic
  access, 1 s, as in the reference project. The table is the builder's own: on a rebuild the tags that
  are right stay, the ones the block no longer has go, the missing ones are made.
- **Screen `plc_ios` - the cabinet.** The CPU and every I/O card as its own rounded housing, side by
  side, wrapping to a second rail when the first is full.
  - CPU: RUN, ERR, MAINT, station fault, module fault as lamps, the cycle time, the test mode switch.
  - A digital card: one column of lamps per byte, eight rows, headed by the byte number. Grey = off or
    spare, green = signal on, amber = an output that is taken over.
  - An analog card: one row per channel with its value in mA; the dot is red on a wire break or over
    range, amber while forced; a channel without a tag says Spare.
  - **Every card has its own fault LED** (green = healthy, red = the module reports a fault or does
    not answer).
  - Hover a lamp for address, tag and description.
  - When the screen exists, what is on it (the banner) is kept and the builder fills the rest; when it
    does not, it is made in `panels_general` and the top 48 px are left empty for the banner.
- **One popup per card, `plc_ios_<card>`**, opened with the button under the card: every channel on
  a line with its address, tag and description.
  - **Inputs are indications only** - a lamp, never something that can be pressed.
  - Digital outputs: lamp, **Force**, **Value**.
  - Analog inputs: raw, mA, wire break, over range.
  - Analog outputs: raw, mA, **Force**, **Force value (raw)**.
  An output follows its force value only while **test mode** is on (the switch is in every output
  popup and on the CPU). It is PLC logic, not a CPU force.

`tools/preview_hmi.py` draws these pages as PNG files without TIA Portal.

## 4. Diagnostics: the LEDs as bits, and a fault LED per card

- `cpu.runOn`, `cpu.errorOn`, `cpu.maintOn` (Bool) beside the LED numbers, so a lamp can show them.
- New part `cards`: one Bool per I/O card, `<station>_<module>_fault`. The `diagnostics` FB asks each
  module with `GET_DIAG` on the module's own hardware identifier (`lucid_gwtp_rio~di_1`); a module
  that reports a fault or does not answer sets the bit. A card without such an identifier keeps its
  bit at 0. If a CPU cannot compile `GET_DIAG`, the diagnostics are built without it and the log says so.

The builder does not save the project after the HMI pages: check them, then compile and save in TIA
Portal. Closing without saving undoes them.

New: `core/hmi.py`, `tests/test_hmi.py`.

## Limits

- Building the pages takes about 15 minutes for a plant of 18 cards: Openness takes every property of
  every lamp one call at a time. Two faster calls were tried and are not used - a batch of attributes
  ended the Openness session, and the colour mapping table of a tag dynamization closed TIA Portal.
- The cabinet page of such a plant is about 1400 screen objects (a lamp is a grey dot with a coloured
  dot over it). Check on the real panel that it opens fast enough; if not, the next step is one
  cabinet page per rail.
- The card fault LEDs and the popups have been compiled, not yet seen on a running panel.

- WinCC Unified only (Unified Comfort panels, Unified PC). Comfort / Basic panels are not read.
- No login on the override: as asked for an existing project. Anyone at the panel can switch test
  mode on.
- A plant with more rack lines than fit one screen gets `plc_ios_page_2` ... with more / back buttons.
- New project HMI is the next phase.

## v7.4

Four reported faults answered, and two more found while reading the code. 77 tests pass (19 new).
Trial build only (`dist\TIA_Program_Generator.exe`) - not yet proven on a real TIA build, see the end.

## 1. Uploading the tags

- **Drop the file on the page.** New project, step 3: drop a file on the row of its PLC, or drop
  several at once (each goes to the PLC its file name mentions, the rest to the PLCs that have no
  document yet). Add equipment: a drop zone replaces the lone button. Choosing a file still works.
- **The PLC tags export of TIA Portal is read as it is** (PLC tags > Export, `.xlsx` or `.csv`:
  Name, Data Type, Logical Address, Comment). The equipment is put together from the tag names
  (`<TAG>_runFB`, `<TAG>_startCMD`, `<TAG>_aiFB`, `<TAG>_inFB` ...), the comment becomes the
  description, and every tag keeps the address it has in the PLC. Tags that are not equipment
  signals (clock bits, spares) are left out and listed.
- **CSV** is accepted for the tags document too (`;`, `,` or tab). One sheet for everything works
  with a `Kind` column (motor / valve / instrument / switch).
- **The header row may sit under a title**: it is the first `Tag` row in the first 10 rows.
  Before, a title row above the header was read as a motor.
- **A file that cannot be used says why** (not a workbook, open in Excel, no equipment found)
  instead of a raw Python error; warnings carry the sheet and the row number.
- **What was read is shown** on a sheet when there is something to check: counts per kind, what was
  left out, warnings, type errors.

New: `core/tags_import.py`, `ui_upload.py`. `model.load_tags()` is still the one entry.

## 2. The main OB on a PLC that already exists

- **Add equipment never called what it built.** The instance FBs, `pulse`, `reset`, `sequence`,
  `changeovers` and `alarms` were imported, but nothing put their calls into OB1 - on a PLC built
  for the communication alone, or one with no OB1, the program was there and never ran. A new step,
  *Calling the equipment from the main OB*, adds a call for every one of those blocks that is in the
  PLC and that no OB calls yet. Calls that exist are left alone.
- **A PLC with no OB1 gets one** (`main`). Before, Modbus and diagnostics only logged
  "no OB1 found - call it yourself", and adding a remote PLC stopped the build.
- **OB1 kept in a folder** is now updated in that folder. It was imported into the root, where TIA
  refuses it because the name is taken.
- An OB1 written in SCL or STL cannot take ladder networks: the log names the calls to add by hand.

## 3. Log sheet: "Done" rows without a saved time

The estimate only knew pump statistics, flow totalizers, Hubgrade and Modbus. A build of process
units or diagnostics alone stored 0 h, and *Equipment added* and *TSEND_C / TRCV_C* builds stored
nothing - all shown as an empty cell. Every build kind now has an estimate (basis in the tooltip of
the Home card). Rows already in the log sheet are repaired when shown: an empty or zero estimate
falls back to a typical value for that kind of build.

## 4. Process units not counted after a rename

- **A unit is recognised by the block it runs, not by its name.** `sf_1` renamed to `north_filter`
  was dropped from the count, from Found in PLC, and from the quantity minimums - so the next build
  would have added a second `sf_1`. A renamed instance now keeps its name, is counted, and gets a
  statistics number no other unit uses. Sand and carbon filters share `blk_filter`: a renamed one
  counts as carbon when its name says so (carbon, GAC, ACF, cf), otherwise as sand.
- **A renamed unit block is found by its interface**: an FB instantiated in a ladder block whose
  pins are at least 60 % those of a unit block is taken as that unit (logged). New units added later
  still use the builder's own block name.
- **The real fault behind "0 found": a block that does not compile cannot be exported.** The scan
  skipped it silently and everything it declares counted as 0. The page now names the blocks that
  could not be read and says what to do, instead of showing "No equipment".
- **A unit added later got no statistics network**: `package_statistics` was kept as it was when it
  already existed. The new unit's network is now appended.

## Not verified

Everything above is covered by unit tests and an offscreen run of the window. **None of it has been
run against TIA Portal in this session** - the main OB step, the scan of renamed blocks and the
`package_statistics` append talk to Openness and need one real build each before this becomes a
production release (`build_secure.bat`).

## v7.3

One fix only: the PLC scan lost the plant's devices after an add-on build.

## Found on PLC showed 0 motors, and Hubgrade / pump statistics went to "No equipment"

Two faults in `core/openness.py` `scan_program`, both triggered by building the process units
(filters) or any other add-on:

1. **A block waiting for a compile could not be exported.** The scan reads the devices out of the
   SimaticML of the LAD FB that declares them (`motor_1 : "blk_motor"` ...). After an add-on build
   that block is inconsistent until the software is compiled, `Export` threw, and the scan silently
   skipped it - so the device list came back empty. Every card that counts devices then read 0:
   pump statistics and Hubgrade showed "No equipment" and their checkboxes were disabled.
   The scan now compiles a block that is not consistent (and, once, the PLC software) and exports
   again; only a block that still cannot be exported is skipped.

2. **The unit blocks were competing to be the device block.** `blk_filter`, `blk_ro` and the
   generator's own statistics blocks have motor and valve members of their own. They were treated
   as candidates for "the block the plant's devices are declared in", and the `>=` comparison let a
   block with an equal count take over. Unit blocks and the generator's own add-on FBs are now
   excluded, and only a strictly larger device count replaces the chosen block.

Nothing else was changed.

## v7.2

The production release. v7.1 with the About page back to three sections.

## About: three sections again, with one line each

v6.26 read better with three columns, and the overlap in v7.0 came from the paragraphs in them, not from
the layout. The three sections are back, each a list of one-liners:

- **What it does** - New project, Existing project, Process units, Handover.
- **Built with** - interface, automation, code generation, documents.
- **Runs on** - Windows, TIA Portal (with the version this PC works with), protection, design.

Measured at 1360x880: the page needs 552 px of its 816, all three cards start on the same line and have the
same height, and no line is cut off.

Everything else is v7.1: the production folder holds the protected build alone, and the application is as
it was tested - S7-1200 new and existing, S7-1500 redundant new and existing, S7-1500 standalone new and
existing, S7-1500 and S7-1200 communication only.

## v7.1

The production release. v7.0 with the About page fixed.

## The About page

Three cards of paragraphs overlapped each other on the page and the last line of one was cut off (measured:
cards 560 px tall on an 816 px page, one of them 10 px out of line with the others).

It is two cards now, side by side, each a short list:

- **What it does** - New project, Existing project, Process units, Handover: one line each.
- **Built with** - interface, automation, code generation, protection: one line each.

Measured at 1360x880: the page needs 622 px of its 816, both cards start on the same line and nothing is
clipped.

## The folder that ships

`dist` holds the production build alone:

- `TIA_Structure_Builder.exe` - the protected build (native code, encrypted block library, licence per PC)
- `TIA_Key_Generator.exe` - the key generator (owner)

The PyInstaller trial build has been moved to `dist/Release history` as
`v6.26 trial - PyInstaller (not for production).exe`, so a trial exe cannot be handed out by mistake.

## Everything else is v7.0

Process units with their statistics in Modbus and Hubgrade, the block tree and the naming rules, builds that
finish and report instead of stopping, the add-ons that are not offered to a communication-only PLC, the
return to the Home page with the wizard cleared, and one copy of the application at a time.

Tested on: S7-1200 new and existing, S7-1500 redundant new and existing, S7-1500 standalone new and
existing, S7-1500 and S7-1200 communication only.

## v7.0

The first production release. Tested on real builds: S7-1200 (new and existing), S7-1500 redundant (new and
existing), S7-1500 standalone (new and existing), and S7-1500 / S7-1200 communication only.

---

## In this release

### A PLC built for the communication alone gets no add-ons

Pump statistics and flow totalizers were ticked by default on every build, including a PLC with no field
tags - there is no equipment for them to work on. When every PLC of a build is communication only, the
add-on rows are emptied, switched off and say why, and the options are cleared for that PLC whatever was
ticked before.

### A finished build ends on the Home page, with nothing left behind

- A **new project** build clears the wizard (hardware, roles, tags, check) and returns to Home, so the next
  project starts from the beginning instead of showing the last one.
- An **existing project** build also returns to Home, as the new project build already did.

### One copy at a time

Two builders open at once would talk to the same TIA Portal, the same licence and the same log. Starting a
second one now raises the window of the first and stops.

---

## Everything since v6.0, in short

**Process units.** RO, sand and carbon filters, UF, MBR, vMBR and Actiflo: a quantity each, an instance per
unit in the sequence block, valve pins wired from the tag list, a variable for every pin that is not,
statistics blocks with their own instance DBs, and every output published to Modbus and Hubgrade - the TMP
arrays of UF, MBR and vMBR included. The quantity is the total: units already in the PLC keep their names
(`ro1`, `vMBR_1`) and are never duplicated.

**Modbus and Hubgrade.** Segmented per equipment set - one block per pump, per flow meter, per unit - each
starting on its own boundary. Every register carries its name in the data block itself. `db_wMB_data` and
the Hubgrade block both grow with the plant; nothing is dropped. Adding units or equipment offers to rebuild
both, with a plain warning that the register numbers move.

**The block tree.** One arrangement on every plant, with every block in its folder after the final compile,
and no two blocks sharing a number.

**Names.** Lowercase snake_case for everything the generator invents, PLC tags as the specification
defines them, and the spelling an existing block already uses is kept (TIA compares names without case).

**When something goes wrong.** A compile error no longer looks like a failed build: everything is built and
saved, the handover files are written, and the errors are listed together - with their text, even when TIA
sends none. A large interface is added in pieces if TIA refuses it in one go. The S7-1200 cyclic time is
written in the unit that CPU accepts. TIA's access prompt is announced and its window brought forward
instead of timing out in silence.

**Interface.** Tiles for the process units beside the equipment, quantities pre-filled from the PLC, add-on
rows one line each, tables aligned to what they hold, pages that fit the window, and Block logic out of the
sidebar (Ctrl+Shift+B).

---

## Known limits

- The **Hubgrade block grows past 500 registers** when a plant needs it (800 for a 13-unit plant). The Ewon
  side has to be pointed at the longer block.
- **Retentive memory**: the Hubgrade block and the statistics DBs are `RETAIN` so counters survive a power
  cycle. On an S7-1200 TIA warns that the retentive area is nearly full. Nothing is dropped; the warning is
  TIA's own.
- A **classic S7-1200** has no clock memory byte in Openness, so the 1 Hz bit is generated as `blk_clock`.
  An S7-1200 **G2** and every S7-1500 use the CPU's own. Either way the bit is called `Clock_1Hz`.
- **V21** adds the TCP connection object (made during the build); on **V20** the partner is chosen once in
  the TSEND_C dialog.
- Removing a unit is done in TIA Portal: the builder adds and updates, it does not delete.

## v6.26

## New equipment also offers to update Modbus and Hubgrade

v6.25 asked that question when process units were added. Adding **equipment** has the same consequence and
did not ask at all: new motors and valves were in the instance blocks, in reset and alarms, and nowhere in
the register map or the portal list. The Add equipment flow now makes the same offer, with the same warning
that the register numbers move, and runs the two rebuilds in the same job.

## A unit count cannot be lowered

The quantity is the total the plant has, and a build never removes a unit. Lowering RO from 2 to 1 therefore
did nothing at all - it looked like an instruction that was ignored. The quantity of a unit the PLC already
has is now the **lowest** the box will go, and it says so on hover: *"2 already in this PLC - raise the
number to add more. Removing a unit is done in TIA Portal, not here."*

## The Home page cards were cut off

"Add-ons added to existing PLCs" listed all six add-ons with their zeros, which needed three lines in a card
two lines tall - the end was simply not drawn. Now only what has actually been built is listed, with short
names (`Pumps 7 - Flows 3 - Hubgrade 20 - Modbus 4 - Diag 2 - Units 3`), the full list with zeros is on
hover, and every card is as tall as its text. The "Existing PLCs extended" line lost its stray leading
"PLC(s)," as well.

## v6.25

## Adding units now offers to update Modbus and Hubgrade with them

Modbus and Hubgrade are only rebuilt when they are ticked. So adding 2 sand filters and 2 carbon filters to
a PLC that already publishes through them left both lists as they were: the new units were in the sequence
and in `package_statistics`, but nowhere in the register map or the portal.

When **Process units** is built on a PLC that already has Modbus or Hubgrade, the builder now asks whether
to update them too, and says what that costs:

- added to the lists: the units being built;
- **the register numbers move** - every value keeps its name, but a value can land on another register, so
  the client and the portal must read the new map. The handover files (register map, variable list) are
  written again with the build;
- nothing of yours is touched.

Answer "Update them" and both are rewritten with the plant as it is now; answer "Leave them as they are"
and the build does exactly what it did before.

The same is true for equipment added from the Existing project page: new motors and valves reach Modbus and
Hubgrade when those add-ons are built again - tick them in the same run.

## v6.24

## Fixed: "Security error. The operation has timed out." when starting TIA Portal

A new project starts its own TIA Portal, and TIA asks to allow the Openness access just as it does when the
generator attaches to a running one. On an attach the generator says so ("ACTION REQUIRED IN TIA PORTAL
..."); on a start it said only "Starting TIA Portal (this takes a minute)". The prompt sat behind the
generator window, nobody answered it, and after about five minutes TIA gave up - the build failed with a
message that explains nothing (`EngineeringSecurityException: Security error. The operation has timed out.`,
at `TiaPortal..ctor`). Your sapnaGWTP build died exactly there, 5 min 19 s after the start.

- The same **ACTION REQUIRED** banner is now shown while TIA starts: *"TIA Portal is starting. When it asks
  to allow the access, answer 'Yes' or 'Yes to all' - it waits about five minutes and then gives up."*
- The TIA window is **brought to the front** a few seconds in, so the question is where you can see it.
- If it does time out, the error says what to do instead of quoting .NET: *"TIA Portal asked to allow the
  access and nobody answered ... start the build again and answer its question with 'Yes' or 'Yes to all'
  (it can be behind this window, or on the task bar)."*

Nothing was wrong with the project: the hardware step never got as far as creating it, and the half-built
folder was removed as it should be.

## v6.23

## "Communication only" is off once a PLC has a tags document

The two contradict: a tags document says what equipment the PLC has, "communication only" says it has none.
Ticking it after choosing a file threw the file away without a word.

- The tick box is **disabled** for a PLC that has a tags document, and says why on hover.
- A **remove** button next to "Change file" takes the document off again, which is also the way back to
  communication only (and the way to undo a file chosen by mistake - until now only Start over could).

## What if DB45 is taken as well?

It is checked, every time. Before an instance DB is created with a fixed number, the PLC is asked whether a
block of that kind already has it; if it does, TIA is asked for the next free number and the log says
`db_package_statistics: DB45 is already used - TIA gives it the next free number`. The same guard has
always applied to the generated code blocks (`_set_number`), and a test now also refuses two generated
blocks that want the same number in the first place.

So DB45 is the preferred number, not a required one: in a PLC where it is taken - by your own block or by
anything else - the DB is still created, with a free number, and nothing is left ambiguous.

## v6.22

## Fixed: "objects with ambiguous addresses - db_package_statistics / db_clock [DB44]"

`db_package_statistics` was given **DB44**, which is `db_clock`'s number. `db_clock` is only created where
the CPU has no clock memory byte of its own - a classic S7-1200 - so the two never met on an S7-1500 and
the clash only appeared on your 1200 builds. The statistics DB is **DB45** now.

TIA accepts two blocks with the same number and only complains at the compile, so two guards were added:

- A test checks every number this generator hands out (code blocks, ladder blocks, instance DBs,
  diagnostics, Modbus, Hubgrade, clock) and fails if two blocks want the same one.
- Before an instance DB is created with a fixed number, that number is checked against the PLC. If another
  block has it, TIA is asked for the next free one and the log says so, instead of building a project that
  will not compile.

## Still to look at: the retentive memory warning

The same compile says "The required retentive memory area is larger than the retentive memory area
available". That is TIA's warning, not an error, and it comes from the retentive data a plant keeps - the
Hubgrade block and the statistics DBs are `RETAIN` so that run hours and totals survive a power cycle. An
S7-1200 has far less retentive memory than an S7-1500.

Nothing is changed about it in this build: making those blocks non-retentive would lose the counters on
every power cycle, which is a decision about the plant, not a bug to fix quietly. Tell me which way you
want it on small CPUs.

## v6.21

## Fixed: the cyclic interrupt time on an S7-1200

`The property 'CyclicTime' has an invalid value: '100000'. The value must be between 1 and 60000.`
An S7-1500 counts the cyclic time in **microseconds**, an S7-1200 in **milliseconds**. 100 ms was written
as 100000 to both, which the 1200 refuses - the OB kept TIA's default time and the build carried errors.
The time is now written in whichever unit the CPU accepts (100000 us, else 100 ms), and the log says when
it used milliseconds. Found on your S7-1214 DC/DC/DC build.

## A compile error with no text is no longer silent

`Compile PLC software: Error (errors 2)` was followed by warnings only: the reporting skipped any message
TIA sends without a description, which is exactly the one you need. Every error is listed now, with its
path, and "(no message)" where TIA gives none.

## A build that reports compile errors still finishes

- The **instrument start values** (the udtInstrument scaling from the tags document) and the folder tidy ran
  only when the compile was clean. They are part of the build and run now in either case.
- An **existing project** build with compile errors writes its **handover files** - the Hubgrade variable
  list and the Modbus register map - and shows the errors together, instead of being treated as a failure
  that produced nothing. (A new project build already did this since v6.10.)

## A large plant will not be stopped by the size of one import

Adding units to a programmed PLC can add a thousand variables to the sequence block in one import. If TIA
refuses an import that large, the merge is repeated in pieces of 150 members (and one network at a time),
measuring against the block as it stands after each piece, until everything is in. A small project still
goes in one import - the pieces are only used when the single import is refused, so nothing is slower than
it was, and a big project in production cannot hit a wall that a small one never saw.

## v6.20

## Fixed: "Element 'ro1_esd' is not unique or is a reserved keyword"

Adding units to deluluGWTP failed on the import of the sequence block. That block already has `ro1_ESD` and
`ro1_ESD_ORP`, written by an earlier version from the pin names as they are (`ESD`, `ESD_ORP`); v6.10 made
the generator write its variables in lowercase, so it offered `ro1_esd` - and **TIA compares names without
case**, so the block refused a second variable with the same name.

Both sides are fixed:

- A variable that the block already has, in any spelling, is used as it is spelled there. The call reads
  `ro1_ESD`, not a second `ro1_esd` beside it.
- The merge that adds variables to an existing block compares names without case as well, so nothing is
  offered twice.

Checked against the live project: of the 1004 variables the 13 units need, 670 are genuinely new (the UF,
MBR, vMBR and Actiflo pins an older build never wrote) and **none** clash with what is there.

## v6.19

Everything of v6.18, with the Hubgrade block no longer capped.

## The Hubgrade data block adapts to the plant

`db_hubgrade_assingments` was a fixed 500 `PROCESS_REAL` registers and anything past that was dropped with a
warning. It is now made as large as the plant needs - the last register used, rounded up to the next
hundred, and never smaller than 500:

| plant | registers used | block made with |
|---|---|---|
| a few pumps and meters | under 500 | 500 |
| deluluGWTP (13 units, pumps, meters, statistics) | 760 | **800** |

Nothing is dropped any more. The build says what it did ("this plant needs 760 process values - the data
block was made with 800 registers instead of 500. The Ewon side must read the longer block"), because the
portal has to be pointed at the longer block.

The Hubgrade variable list workbook is generated from the same registers, so it matches the block.

## v6.18

## The process units reach Modbus and Hubgrade even when only those are rebuilt

Rebuilding Modbus or Hubgrade on an existing PLC mapped the pumps and flow meters but none of the units:
the unit list came from the quantities on the Process units card, and those are empty unless that add-on is
ticked. A quantity is a **total**, so what the PLC already has is now merged into it - the units of the
plant are mapped whatever is being rebuilt.

Every unit is mapped, not only the ones that keep statistics: RO, the filters, **and** UF, MBR, vMBR and
Actiflo, each with all of its output pins.

## The TMP readings

`UF.TMP[0..10]`, `MBR.tmp[0..10]`, `vMBR.tmpLog_low[0..10]` and `tmpLog_high[0..10]` are published element
by element in both lists, read through the unit's instance in the sequence block.

## One set per pump, per flow meter, per unit

Both lists are segmented the same way now: `PC0101 - motor statistics`, `PC0102 - motor statistics`,
`FIT2001 - flow statistics`, `ro1 - RO stream 1`, `sf_1 - Sand filter 1`, `uf_1 - UF 1` ... Each set starts
on its own boundary (Modbus on a multiple of 10, Hubgrade on the next 10+1), and the register map workbook
and the Hubgrade variable list are generated from exactly that.

## Fixed: "Add to the PLC" stayed off when only a quantity changed

Ticking **Process units**, or raising a unit from 1 to 2, left the build button disabled until another
add-on was ticked - the handler for that row returned before refreshing the button. Both now count as a
change.

## A limit worth knowing

`db_wMB_data` grows by itself (the deluluGWTP plant comes to 710 registers). **The Hubgrade DB does not**:
it is a fixed 500 `PROCESS_REAL` registers, and that plant needs about 700 - the build warns and leaves the
last units unassigned ("more than 500 process values - 'uf_2 - UF 2' from uf_2 on were not assigned").
Raising it is a one-line change here, but the Ewon side has to accept the longer DB, so it is left at 500
until you say otherwise.

## v6.17

## The Process units tile counts units, like every other tile

It was showing the number of unit **blocks** (6) while the plant has 13 units. Motors counts motors, so
Process units counts units: **13**, with "6 blocks" underneath. Selecting it lists one row per unit, the
same shape as the tag list of the other tiles:

    ro1         RO stream  (blk_ro)
    cf_1        Carbon filter  (blk_filter)
    vMBR_1      vMBR  (blk_vmbr)
    -           Media filter  (blk_filter) - in the PLC, not called yet

A unit is named by what it is, not by its block: `sf_1` and `cf_1` both run `blk_filter`, and they are
listed as a sand filter and a carbon filter.

## vMBR_1 was being dropped from the list

`unit_of_instance` still matched the stem with case, so `vMBR_1` from a project built before v6.10 was not
recognised as a vMBR and never reached the list. It now matches the same way as the counting does.

## v6.16

## The unit count was wrong - it only saw the units that keep statistics

A unit is a static of the sequence block. Only RO and the filters also get a statistics DB, so counting
from the instance DBs found those and missed UF, MBR, vMBR and Actiflo entirely.

The PLC read now takes the units from the **statics of the sequence block**, which is where all of them
are. Read back from deluluGWTP: `ro1, ro2, sf_1, sf_2, cf_1, cf_2, uf_1, uf_2, mbr_1, vMBR_1, vMBR_2,
actiflo_1, actiflo_2` - 13 units, not the 6 the old count showed.

## Units built before v6.10 keep their names

That project calls them `ro1` and `vMBR_1`; v6.10 renamed the pattern to `ro_1` / `vmbr_1`. Generating
`ro_1` into a PLC that already has `ro1` would have added a **second** RO beside the first.

- The names a PLC already uses are kept, whatever they are. Asking for 3 ROs on a PLC with `ro1` and `ro2`
  keeps both and adds `ro_3` - numbered after the highest one in use.
- `vMBR_1` is recognised as a vMBR (the stem is matched without case and without the underscore), so it is
  counted and kept instead of being duplicated as `vmbr_1`.
- A statistics DB keeps its canonical name: the instance `ro1` uses `db_ro_1`, which is what is already in
  the PLC - no `db_ro1` beside it.

The quantities on the Existing project page are filled in from all of this, so what you see is what the PLC
really has.

## v6.15

## Fixed: reading a project stopped with "cannot access local variable '_pu'"

v6.14 used `_pu` (process units) in the read before the line that imports it, in the same method - Python
then treats it as a local that has no value yet, and the read stopped. Moved the import to the first use.

A test now runs **pyflakes** over `main.py`, `core/` and the `ui_*` modules and fails on an undefined name
or a name used before its import. That is the class of mistake behind this crash and it is now caught
before a build goes out (55 tests).

## Hubgrade and Modbus are segmented per equipment set

Both lists were one long run of registers. Each **equipment set** now has its own block:

**Modbus** - every set starts on a round register (a multiple of 10) and the registers between two sets are
left spare, so a set can grow later without moving everything after it:

    // ---------------- motors ----------------
    // PC0101 feed_pump_1
    "db_wMB_data".wMB_data[0] := BOOL_TO_INT("db_motors"."PC0101".udt."remote");
    ...
    // ---------------- valves ----------------
    "db_wMB_data".wMB_data[10] := ...

The sets are motors, valves, switches, instruments, then **one per process unit** (`ro_1 RO stream 1` ...)
with its statistics figures. The register map workbook has a new **Set** column, and a spare register says
"spare" in both the workbook and the Comment column of `db_wMB_data`.

**Hubgrade** - the same idea, each section starting on the next 10+1 as before:

    instruments 1, flow totalizers 11, pump statistics 21, pump running 31,
    motor statistics 41, flow statistics 61, ro_1 - RO stream 1 71, ro_2 - RO stream 2 121, ...

## Array sizes

`db_wMB_data` is sized from the register count, rounded up to the next 10, so it grows by itself as units
and statistics are added - including the spare registers of the new segmentation.

**The Hubgrade DB does not grow**: it is a fixed 500 `PROCESS_REAL` registers, and anything beyond that is
reported as a warning and left unassigned. With a few units that is still comfortable (a 2 RO + 1 sand
filter plant with statistics ends at register 219), but a plant with several UF or vMBR lines can reach it.
Say the word and the DB can be made larger.

## v6.14

## Fixed: "The block name 'sequence' is invalid" on an existing project

Adding process units to a programmed PLC failed at the moment the unit networks were added to the sequence
block. The folder of an existing block is read by walking up its parents - but a parent reached through
`.Parent` comes back as an `IEngineeringObject`, which has **no `.Name` at all**. Reading it that way threw,
the folder came out empty, and the block was imported into the root of Program blocks - where TIA refuses it,
because `sequence` already exists in `blk_sequence`.

The name is read with `GetAttribute("Name")` now (checked against the live project: `blk_sequence`). The
same fix applies everywhere a block is appended to - the cyclic OB, OB1 and the instance FBs.

This is the second half of a fix started in v6.7: that one stopped `Program blocks` from being put into the
path, but the path was empty for a different reason.

## The quantity is the total, not "how many to add"

On the Existing project page the quantities are now **filled in from the PLC**: a plant that already has
`ro_1` and `ro_2` shows RO = 2, and the card says so. Raising it to **3** is what adds `ro_3`; leaving it at
2 adds nothing and keeps what is there. The build log also names them:

    units already in this PLC: ro_1, ro_2
    units asked for: ro_1, ro_2, ro_3 - new: ro_3

A unit that has no statistics block (UF, MBR, vMBR, Actiflo) lives only inside the sequence block, so it
cannot be counted from outside and starts at 0 - raise it to what the plant really has and the units that
are already there are kept untouched.

## v6.13

Two fixes to the Process units tile of v6.12.

## The tiles are no longer squeezed

Six tiles in one row cut every name short ("Instrumer", "Flow meter", "Process un"). They are three to a
row now, equal width, so each one reads in full.

## Process units means the unit blocks, not their statistics

The tile counts the special process blocks this PLC has - `blk_ro`, `blk_filter`, `blk_uf`, `blk_mbr`,
`blk_vmbr`, `blk_actiflo` - exactly what the New project page offers as units. `blk_ro_statistics` and
`blk_filter_statistics` belong to those units and are not counted as units of their own.

Selecting the tile lists one row per unit block with what it is and which units of the sequence run it:

    blk_ro        Reverse osmosis (RO) - ro_1, ro_2
    blk_filter    Media filter - sf_1, sf_2
    blk_uf        Ultrafiltration (UF) - in the PLC, not called yet

The line under the card follows the same counting: "6 process units (4 in the sequence)".

## v6.12

## Process units are a tile, not a line of text

The Found in PLC card shows **Process units** beside Motors, Valves, Instruments, Flow meters and Switches:
the number of units the PLC has, with how many unit blocks are in it underneath. Selecting the tile lists
every unit and the block it runs (`sf_1 - blk_filter`, `ro_1 - blk_ro`), the same way selecting Motors lists
the motor tags. The summary line under the card is one short line again.

## A setting that worked was reported as refused

`set_attribute` compares what it wrote with what it reads back, as text. A TIA enum - the CPU's local time
zone - reads back as its number while the value written is the enum member, so a time zone that had just
been set was called "this CPU has no local time zone setting". The comparison now also matches numerically.

Found while measuring what Openness can do on each CPU family (see below), where the same bug made a
successful write on an S7-1200 G2 look like a refusal.

## What the CPU families can do (measured on this PC, TIA V21)

| CPU | Clock memory byte | System memory byte | Local time zone |
|---|---|---|---|
| S7-1200 G2 - CPU 1216 (6ES7 216-1ML50), CPU 1217 (6ES7 217-1MM50) | set, address MB0 | set, MB1 | set (reads back 36) |
| S7-1200 classic (6ES7 215-1AG40 and family, firmware up to V4.7) | not supported by Openness | not supported | not supported |

So a **1200 G2 gets the CPU's own 1 Hz bit** (%M0.5) like an S7-1500, and only the **classic 1200** still
needs the generated `blk_clock`. Nothing to choose: the builder tries the CPU first and falls back, and the
bit is called `Clock_1Hz` either way, so the generated blocks are identical on every CPU.

## v6.11

## Fixed: reading an existing project stopped with "list indices must be integers"

v6.10 put the list of process unit blocks into the add-on status dictionary, and the Existing project page
reads every entry of that dictionary as `{key: value["present"]}` - a list there stops the fetch. The list
is gone; the page counts the unit blocks from the PLC scan itself, where it already had them.

A test now asserts that every entry of `addons.status()` is a dict with `present` and `devices`, so this
cannot come back quietly (54 tests).

Everything else is v6.10: the snake_case names (`ro_1`, `sf_1`, `ro_1_hpp_ready`), the process units in the
Modbus and Hubgrade lists together with the motor, flow and package statistics, the return to the Home page
after a build, the hardware list that no longer jumps on a quantity change, and compile errors that are
reported at the end instead of looking like a failed build.

## v6.10

## Names follow the case specification

Everything the generator invents is lowercase snake_case now, as the CASE & TAGGING CONVENTIONS
SPECIFICATION asks: unit instances `ro_1`, `sf_1`, `cf_1`, `uf_1`, `mbr_1`, `vmbr_1`, `actiflo_1` (no more
`ro1`, `vMBR_1`), their per-pin variables `ro_1_hpp_ready`, `sf_1_bww_in_valve_fb` (from `hppREADY`,
`bwwInValveFB`), and the network titles in `package_statistics` are the instance names, not `RO1`.
PLC base tags are untouched - `PC1001_runFB` stays as the specification defines it.

## The process units reach Hubgrade and Modbus

Every output of every unit instance and of its statistics block is now a value in both lists:

- **Modbus**: one holding register per unit output (`ro_1`'s `ROStatus`, its valve commands and requests,
  the UF / MBR / vMBR TMP readings ...) and per statistics figure (`db_sf_1.lifetimeHours` ...), after the
  field devices. Every register carries its name in the Comment column of `db_wMB_data` and in the register
  map workbook.
- **Hubgrade**: the same values as process registers, plus - as asked - **motor statistics**
  (`blk_motor_statistics` per motor), **flow statistics** (`blk_flow_totalizer` per flow meter) and the
  **package statistics** of every unit. A Bool goes through `fc_Bool_to_Real`, an Int through `INT_TO_REAL`.

A plant of 2 RO + 3 sand filters with pump statistics and totalizers gives 240 Modbus registers and 264
Hubgrade process values, each one named.

## Fixed

- **Back to Home after a build.** The jump home was made from inside the dialog that announces the build,
  and the modal loop swallowed it. It now happens on a clean turn of the event loop, and the activity log
  says so.
- **The hardware list no longer jumps** when a quantity is changed. Only a CPU or an IM changes what racks
  exist; for every other part the table is left alone instead of being rebuilt and re-measured under the
  pointer, and a rebuild keeps the column widths.
- **Compile errors no longer look like a failed build.** Everything is built, saved and the handover files
  written; the errors are collected and shown together at the end ("built, with compile errors") with the
  log, instead of the project being offered for deletion.
- **The Existing project read counts the process blocks** too: how many unit blocks the PLC has, which ones,
  and the unit instances it can see from their statistics DBs.

## v6.9

Everything here was tested in TIA Portal V20 against the open nandoSTP project: each block was imported
under a temporary name, compiled, read back, and removed again.

## The RO statistics read the wrong tag

`package_statistics` looked for `"db_sequence".ro1.ro_status`, but the output of `blk_ro` is **`ROStatus`**.
The status member is no longer a name the generator remembers - it is read from the unit block itself, so
each unit uses what its own interface calls it: `status` (filter), `ROStatus` (RO), `Status` (UF),
`mbrStatus` (MBR), `mbr_status` (vMBR), `actiflo_status` (Actiflo).

## fbMotorStatistics_ stayed in Program blocks

A block is moved into its folder only while it is consistent, and one move can leave a block that uses it
inconsistent - so a block could miss its turn and stay at the root, as `fbMotorStatistics_` did while
`fbTotallizer_` and `fc_Bool_to_Real` went into `hubgrade/blk_hubgrade_codes`.

After the final compile the builder now checks **every** block it makes against the folder it belongs in and
moves whatever is still outside, naming what it moved in the log. The block tree is the one written down
from your own project.

## Every Modbus register says what it holds

The mapping block said `"db_wMB_data".wMB_data[1] := BOOL_TO_INT(...)` under a comment, but the data block
itself said nothing, so a register had to be counted out by hand. Each register now carries the same text in
the Comment column of `db_wMB_data`: `PC0101 feed pump: remote`, `: run`, `: trip`, `: feedback`,
`VA201 inlet valve: Opened` and so on.

SCL cannot comment the elements of an array, only the array itself, so the block is written as SimaticML
with a comment per element. Tested: imports, compiles with no errors, and TIA keeps every comment.

## Alignment

- A column whose cells carry an **icon** is left aligned now. Centring put the word in the middle of the
  cell and left the LED stranded at the edge - that is the Result column of the Log sheet, where the dot sat
  far from "done" / "failed" / "stopped". Header and cells follow each other again.
- The **catalog article list** (`Device`, `Article no.`) reads from the left under its headings; short device
  names were being centred while the article numbers next to them were not.

## v6.8

## Fixed: the build stopped at package_statistics

`Import of package_statistics failed ... The power rail (UId=80) contains an invalid connection to (UId=24)
at pin "out"`. Two comparators in parallel (filter status = 2 **or** = 3 is "duty") were written as one wire
with two sources. A SimaticML wire carries one source to many sinks, never the other way round: a parallel
rung is an **O** box. That is how it is written now.

Tested in TIA Portal V20 against the project that failed: both `package_statistics` and `sequence` import
cleanly where `package_statistics` was refused before. The test blocks were imported under temporary names
and removed again.

That failure is also why the project looked half-finished: the build stops there, so `db_sequence`,
`db_valves` and the other instance DBs were never created. The unit blocks and the `sequence` block were in
the PLC, but nothing was addressable yet.

## Every pin of a unit now has its variable in the sequence

As asked: a pin that no valve answers to gets its own variable in the sequence block, named
`<instance>_<pin>` (`sf_1_duty`, `ro1_hppREADY`, `uf_1_...`), declared with the pin's own data type and
wired to it. Only the pins the tag list matches go to the valve (`db_valves.<TAG>.pcmd` /
`.udt.Opened`); a pin of a timer, array or UDT type is left open, because its variable is a decision about
the sequence, not a name.

A plant of 2 RO + 3 sand + 3 carbon filters + UF + MBR + vMBR + Actiflo makes 12 unit networks and 785
variables in the sequence block.

## Interface

- **The second column is no longer cut off.** A plain QLabel refuses to be drawn narrower than its text,
  which pushed the right-hand card past the edge of the step. The one-line descriptions shorten themselves
  with an ellipsis now (the full text stays on hover), so the two columns always fit: the step needs 678 px
  of its 798.

## v6.7

Trial build (`build_exe.bat`, PyInstaller): `dist\TIA_Program_Generator.exe`.

## Fixed: the process units failed on an existing program

Two separate faults, both from the log of the rubyTSE build:

1. **`Interface: Data type "blkTon2"`.** The unit blocks declare startup-library timers, and each reference
   plant named them differently - `fbTimer`, `blkTimer`, `blkTimerRetentive`, `blkTon2` - while this
   generator ships one copy of each as `blk_timer`, `blk_timer_retentive`, `blk_ton2`. The interface is now
   written against the names that are actually in the PLC, and the add-on build adds the startup library
   before it generates the units (the full build already did). A member of a block or array type also no
   longer gets a start value (`drain_timer : "blk_timer" := True` is not valid SCL).
2. **`The block name 'sequence' is invalid. A program element with this fully qualified name already exists`.**
   The folder of an existing block was read by walking up the tree until the system group, which left
   `Program blocks` in the path; the import then made a *user* folder of that name and refused the block.
   Only user groups count now, so the unit networks are appended to `sequence` where it really is. The same
   fix applies to the other two places that append to an existing block.

## Block placement

The unit blocks now go into **`blk_codes`**, with `blk_motor`, `blk_valve` and the rest of the block library,
instead of a `blk_process` folder of their own - the tree stays exactly as you keep it. `package_statistics`
stays at the root with the other cyclic blocks, its instance DBs in `blk_db/package_statistics`. The whole
arrangement is written down now so it is not drifted from again.

## Interface

- **The New project add-ons step**: the six add-ons are in two columns, so the rows keep their full height
  and the units card has room to draw. Content 436 px in a 408 px step - it used to need 616.
- **"My hardware" alignment**: a column of cell widgets had no text to measure, counted as a short column and
  was centred - that is how `Part` ended up with a centred heading over left aligned content. A widget column
  now follows its widget (left for the part, centred for the quantity spin box), and a table can state it
  outright. `Part` and `Kind` are left aligned, `Quantity` centred.
- **Block logic is out of the sidebar again**, as in the older versions. **Ctrl+Shift+B** opens it; editing
  still asks for the owner password.

## v6.6

Trial build (`build_exe.bat`, PyInstaller): `dist\TIA_Program_Generator.exe`. The protected release stays
v6.3 until v7.0.

## Fixed: the New project add-ons step squeezed its own contents

The step was shorter than what it held (six add-on rows plus the units card), and Qt answers that by
compressing the widgets inside it: the rows read as cramped and the units card was flattened to an empty
box - which is why the process units showed nothing there while the same card worked on the Existing project
page, where the add-ons already scrolled inside their tab.

The rows and the units card of the New project step now scroll inside the step, exactly as they do for an
existing project. Measured at 1360x880 with the units card open: every row is its full 50 px, the card is
its full 256 px, and all seven unit tiles are drawn. Nothing on the page scrolls as a whole.

## RO statistics is complete

The `blk_ro_statistics` text you updated now carries its Static section as well, so **every unit of the
picker and both statistics blocks build from the generator's own copies**. The "Add a block export ..."
button and the warning line are gone - they appear again only if a block text is ever incomplete.

A plant of 2 RO streams, 3 sand filters and 3 carbon filters now produces the whole `package_statistics`
block: `RO1`, `RO2` on `blk_ro_statistics` with `db_ro_1` / `db_ro_2`, and `SF_1 ... CF_3` on
`blk_filter_statistics` with `db_sf_1 ... db_cf_3`.

## v6.5

Trial build again (`build_exe.bat`, PyInstaller): `dist\TIA_Program_Generator.exe`. The protected release
stays v6.3 until v7.0.

## The process units are in the generator - no export needed

The block texts you added (`blk_filter`, `blk_ro`, `blk_uf`, `blk_vMBR`, `blk_mbr`, `blk_actiflo`) are now
the generator's own copies in `templates/units`. All seven units of the picker build from them:

| Unit | Block | Pins read | State |
|---|---|---|---|
| RO stream | `blk_ro` | 45 | ready |
| Sand filter / Carbon filter | `blk_filter` | 55 | ready |
| UF | `blk_uf` | 187 | ready |
| MBR | `blk_mbr` | 25 | ready |
| vMBR | `blk_vmbr` | 110 | ready |
| Actiflo | `blk_actiflo` | 31 | ready |

**Actiflo is now one unit**, built from `blk_actiflo` - the SCADA version, as you said. (`blk_actiflo_local`
and `blk_actiflo_remote` stay readable on the Block logic page, they are no longer offered as units.)

**Still incomplete: `blk_ro_statistics`.** Its text holds the Input and Output tables but not the Static
section - 18 variables its code uses (`roDutySecondsDaily`, `lastDay_roDuty`, `rt_hr`, `second_clockOLD` ...)
are not declared, so it cannot compile. RO therefore gets its sequence block and instance, but no statistics
block yet. Everything else, filters included, gets both. The **Add a block export ...** button now appears
only for that one block, with a line on the card saying what is missing.

Verified on a sample tag list: `VA201 sandfilter_service_in` → the filter's inlet pins, `VA202/203/204/205`
→ backwash out / rinsing / outlet / backwash in, and the RO stream takes `VA302` feed, `VA303` damping,
`VA401` flushing, `VA402` reject. Each unit's network carries only its own valves.

## The cramped pages

- **The add-on rows were three and four lines of text each** (Diagnostics 106 px, Process units 148 px), and
  under a short step they were squeezed into each other. Every row is now one line - 50 px - with the full
  explanation on hover. The five rows together lost about 200 px.
- **The process units are tiles now**, not a row of boxes: one tile per unit with its own icon, its name,
  what it makes (`sf_1, sf_2 ... + statistics`) and the quantity. A tile lights up in the accent colour as
  soon as the plant has one of them, so the selection reads at a glance.

Measured at 1360x880: every page fits the 816 px content area, and the Add-ons step with the units card open
comes to about 600 px of the step's 619.

## Also

- A unit instance is now described in the singular in the sequence block (`sf_1` - "Sand filter 1", not
  "Sand filters 1").

## v6.4

A trial build on top of v6.3, made with the plain PyInstaller script (`build_exe.bat`) rather than the
protected Nuitka chain: `dist\TIA_Program_Generator.exe`. The protected release stays v6.3 until v7.0.

## Fixed: a PLC only gets the blocks of the equipment it has

A PLC built with the communication alone was still given a `motors` / `valves` / `switches` / `instruments`
call in OB1, and the instance DBs behind them, although it has no field tags at all. The whole plan now
follows the tag list:

- **OB1** calls an instance FB only for a kind the tag list has, `changeovers` only when there are motor
  groups, and `pulse`, `reset`, `sequence` and `alarms` only when the PLC has equipment at all. A
  communication-only PLC gets the clock network and the TSEND_C / TRCV_C networks and nothing else.
- **The instance FBs and their shared instance DBs** (`motors` / `db_motors`, `valves` / `db_valves`,
  `switches` / `db_switches`, `instruments` / `db_instruments`) are created only for the kinds that are
  there, and `changeovers` / `db_changeovers` only with motor groups.
- **The SCL library** follows too: no `blk_switch` without switches, no `blk_changeover` without groups, no
  `blk_motor` without motors. `blk_scalling` is kept for an analog valve as well, because an FCV scales its
  position feedback with it.
- A PLC with no field tags gets no statistics or totalizer instance DBs either.

## Changed

- **The process units card has room.** Two columns instead of three: with a quantity box, a unit name and an
  "export needed" tag in every cell, three columns left nothing readable. The spin boxes have a fixed width,
  the rows breathe, and the text above them is two lines instead of four.
- **The About page reads as one page.** "Built with" and "Runs on" now use the same shape as "What it does" -
  the icon beside a title with the sentence under it - instead of a heading with a table pressed against it.
  Measured at 1360x880: every page fits the 816 px content area without scrolling.

## Note on this build

`build_exe.bat` (PyInstaller) does not write the Windows version resource, so the trial exe shows no
`6.4.0.0` file version in its properties. The version in the app header, the sidebar and About comes from
`core/version.py` and does say 6.4.

## v6.3

## What this plant is made of

The process units are no longer a flat list of tick boxes. Both **New project** (step 5) and **Existing
project** (Add-ons) now ask *how many of each*: RO streams, sand filters, carbon filters, UF, MBR, vMBR and
Actiflo (the SCADA side, `blk_actiflo_remote`). The card stays hidden until the **Process units** row is
ticked - the page is quiet until it is wanted.

From that answer the builder makes:

- **One instance per unit in the sequence block**, as a static of its own FB type: `sf_1 … sf_n`,
  `cf_1 … cf_n`, `ro1 … ron`, `uf_1`, `mbr_1`, `vMBR_1`, `actiflo_1`, each with its own network calling it.
- **The valve pins wired from your tag list where they can be proven.** `VA201 sandfilter_service_in` lands
  on `inletValveFB` / `inlet_valve`, `… backwash water in` on `bwwInValveFB`, and so on. Command pins go to
  `db_valves.<TAG>.pcmd`, feedback pins to `db_valves.<TAG>.udt.Opened`. With several units of a kind the
  valves line up one per unit in tag order. A pin nothing matches is left open - the sequence stays your work.
- **`package_statistics` (FB41)** with one statistics instance DB per unit - `db_sf_1`, `db_cf_2`, `db_ro_1`
  in `blk_db/package_statistics` - driven by the status number the unit writes (filter 1 / 2+3 / 4 / 5, RO
  1 / 5 / 7+8 / 99), on `Clock_1Hz` with the `db_localTime` day and month flags. It is called from the cyclic
  interrupt next to the pump statistics and the flow totalizers.
- UF, MBR, vMBR and Actiflo get the sequence block and its statics only - no statistics block for now.

On an **existing project** the unit statics and networks are *appended* to the sequence block the PLC already
has: every network you wrote stays exactly as it is.

## Your own block exports

The unit texts shipped with the generator were pasted from the blocks' variable tables, and for most units
only the Input part came along - a block like that cannot compile, and inventing the rest would change how
the plant runs. So a unit can now be supplied as the block itself:

**Add a block export ...** on the Process units card takes the SimaticML export of a unit (right click the
block in TIA > Export > SimaticML) and keeps it in `%APPDATA%\TIAGenerator\units`. From then on that block is
imported into every project **exactly as you exported it** - interface, networks and start values - and its
pins are read from that file, so the sequence calls and the statistics calls fit it with nothing guessed.

Today only `blk_filter_statistics` is complete in the generator. Add `blk_filter.xml`, `blk_ro.xml` and
`blk_ro_statistics.xml` once and the whole chain runs for filters and RO.

## Fixed

- **A comms-only build on TIA V20 no longer fails.** The connection and TSEND_C / TRCV_C templates carry
  `<DBAccessibleFromOPCUA>` without the `ReadOnly` flag V20 demands ("Missing 'ReadOnly' XML attribute for the
  'DBAccessibleFromOPCUA' attribute ..."), which stopped `dbConnect_` from importing and failed the whole PLC.
  Those attributes only say how a DB is published to OPC UA, so the import is retried without them, and they
  are stripped on the template retry path as well.

## Changed

- **Block logic** shows only the blocks an engineer works with: pumps, valves, switches, instruments,
  changeovers, the statistics blocks, the totalizer and the process units. The plumbing of the generator
  (pulse, the UDTs, the Hubgrade converters, the startup library timers, the communication templates) is
  hidden - it is not something anyone edits.
- **About** is split into three shorter cards - What it does, Built with, Runs on - so the page is one
  screenful. Measured at 1360x880: every page fits the 816 px content area without scrolling.

## Not in this release

- No statistics blocks for UF, MBR, vMBR and Actiflo yet.
- The units whose block export is missing are disabled and say what they need; they produce nothing until
  that export is added.

## v6.2

All of this came from testing v6.1. Each point says what was wrong and what changed.

## Builds that failed

**`Tag "Local~Common" not defined` - 7 errors on `diagnostics` (FB35).** The LED instruction was written
with the identifier `"Local~Common"` hard-coded. That name exists on a plain CPU; a **redundant (R/H)
station names its CPUs differently**, so every LED line failed to compile. The builder now reads the real
`HW_SUBMODULE` constant from the PLC it is building (preferring `Local~Common`, otherwise the first
`...~Common` it finds) and writes that. If the CPU has none, the LED lines are left out with a note
instead of producing errors. Both CPUs of an R/H station already got their settings - that part was right.

**`notice() got multiple values for argument 'detail'`.** The dialog that was supposed to explain a failed
build crashed instead: both failure paths passed the body text positionally *and* `detail=` by name.
`detail` is the fourth positional argument. The technical lines are now folded into the body through one
helper, and both call sites bind cleanly.

**The Existing project page could hang on "Looking for TIA Portal".** If TIA never answered - busy,
waiting for an access confirmation, project closed underneath - the strip counted up for ever (2237 s in
your screenshot) with the controls locked. A 180-second watchdog now ends the step, unlocks the page and
says to check TIA Portal and press Refresh. `scan_plc()` also stops the strip when there is nothing to read.

## The window

**The app opens inside the desktop work area**, the part of the screen the taskbar leaves free, centred,
never taller than it. On this machine that is 1360 x 911 against a 1032 px work area. `showEvent` checks
again when the window appears on another screen or the taskbar changes, so the bottom row can no longer
end up behind the taskbar.

**Pages scroll inside the window** instead of pushing their own footer out of sight, so maximising and
restoring to "get the correct view" is no longer needed. A page that already brings its own scroll area
is left alone.

## Tables and layout

- The **Articles / catalog** table measures its columns once the rows are in - it was a narrow strip.
- The **hardware dialog** tables (parts, devices) use the same centred grid rule as the rest of the app.
- Long add-on descriptions wrap instead of forcing the page wider than the window.

## Process units

**New project:** process units had become both a row in the add-on list and their own card, and the row
looked empty. They are now in one place only - the card with the nine units.

## Smaller things

- "Blocks in the PLC" is gone from **Found in PLC**, as asked. The tab shows the equipment counts; the
  Add-ons tab says what is built.
- The superseded builds are in `dist\Release history\` with their names, v6.0 and v6.1 included.

## Still not proved in TIA

- Process units through the add-on route on an existing PLC.
- The remote S7-1200 `Clock_1Hz` fix from v6.1, against goldenWWTP.
- The LED constant fix on a real R/H station - it is read from the PLC now, but the compile has not been
  re-run here.

## v6.1

Everything in this release came from testing v6.0 against real projects. Each point says what was wrong,
what changed, and how far it has been proved.

## Builds that failed before

**A remote PLC on an S7-1200 did not compile.** Its `TSEND_C` used `Clock_1Hz` on REQ, but the tag was
never declared for that PLC. A CPU 1211C / 1212C / 1214C / 1215C does not offer the clock memory byte to
Openness at all, so the builder makes the 1 Hz bit itself and declares `Clock_1Hz` at `%M2.5` - and that
declaration was written only for main and standalone PLCs. `comms.remote_tag_tables()` now writes it for
remote PLCs too, and the **Add remote PLC** path (which had neither the clock check nor the clock block)
now runs both, before the tags are written.

Measured on this PC, over Openness: every one of the 16 catalog variants of the 1214C, firmware V2.0 to
V4.7, exposes no `ClockMemoryByte`, `SystemMemoryByte` or `TimeOfDayLocalTimeZone`. The same holds for the
1211C, 1212C and 1215C. The **1217C does** expose them. The builder switches the CPU's own clock byte on
wherever it is offered and generates the bit where it is not - no setting is needed from the engineer.
Older versions reported success here because the write was never read back; v6.0 began checking, which is
why the empty check boxes became visible.

**The diagnostics ignored spare channels.** `db_plc_status`, the mirror FB, the output override and the
watch tables covered only channels carrying a signal. They now cover every channel of every card, spare
ones included: a spare is mirrored under its address (`%I1.3`), and a spare output can be forced from the
HMI test mode - which is what commissioning a new device needs. On a three-card test station this took the
channel count from 3 to 44.

## Process units on a PLC that is already programmed

Filter, RO, MBR, UF, Actiflo and the statistics blocks could only be chosen in a new project. They are now
the sixth add-on on the **Existing project** page: tick *Process units*, tick the units this plant has, and
they are built with their instance DBs. A unit already in the PLC is kept exactly as it is, and the calls
stay the engineer's work - as in a new project.

## Tables, dialogs and sheets

- **Every table in the application is centred**, header over its own figures, through one shared rule
  (`center_table` / `center_tree`). The tree views (Devices, tags, blocks) were a different widget class
  and had been missed entirely, which is why tags still read `30GHA10...` after the first fix.
- **Columns size themselves to their content, at any window size.** Cell widgets (tick boxes, buttons,
  drop-downs) are measured too, a column is never narrower than its own header, and a narrow window takes
  the slack out of the text columns instead of pushing a button off the edge. Tables re-measure when the
  window is resized, so the layout no longer needs full screen to come right.
- **A tree no longer draws a second border inside its card** - that was the broken line at the top left.
- **A dialog can no longer push its OK button off the screen.** The body scrolls and the footer stays.
- **The exported workbooks line up.** One shared style (`core/xlsx_style.py`): petrol header that stays on
  screen, every column as wide as its content, text left, numbers and codes centred, a filter on the
  header. Applied to the IO list, the communication mapping, the preliminary check, the Hubgrade variable
  list, the Modbus register map and the log sheet export.
- **The licence row on System check** is built like the checks under it, with the same icon, title and
  status pill.
- **The lone dot** under "connected" is gone: the loading strip hides its pulse when nothing is running.

## Licence

- **Nothing opens until this PC is activated.** An unlicensed PC starts on System check, and only System
  check and About are reachable; every other page, the Samples menu and every other way in are shut, with
  one line saying why. The moment a key is accepted everything unlocks, without a restart.
- **A key generator with a window** (`tools/key_generator.py`, built by `build_keygen.bat`): paste the
  machine code a user sends, type their name, press Issue, copy or save the key. Every key issued is
  logged to `~/.tia_structure_builder_issued.log`. The signing key is never in the exe.

## Smaller things

- Block logic shows **all 32 shipped block sources**, not 12: the nine process units (as the SCL that
  reaches the PLC), the ladder and startup-library blocks and the communication templates. The non-SCL
  ones are read-only.
- Block logic is **read-only in earnest**: no selection, no context menu, no Ctrl+C, nothing on the
  clipboard - while still scrolling with the wheel, the bars and the arrow keys.
- The Modbus blocks (`mb_wMB_data_mapping`, `modbus_server`) sit in the Modbus folder with their data
  blocks instead of loose at the root of the tree.
- **Found in PLC** no longer repeats the Add-ons tab or the before/now comparison; the block list is
  behind one disclosure.
- The **fun fact** card changes slowly now: the old sentence sinks, the new one rises, the lamp blooms
  once, and a fact stays 14 to 30 seconds depending on its length.
- The About page's "Built with" section is seven short tiles instead of seven paragraphs.

## Still open

- The per-register comments in `db_wMB_data` cannot be written: the registers are one `Array of Int`, and
  TIA gives an array a single comment. The text is in the mapping FB and in the register-map workbook.
  Naming each register individually would mean giving up the array, which `MB_SERVER` requires.
- The process units on an existing PLC are **not yet proved against a real TIA project** - the generation
  path is the one the new-project build already uses, but the add-on route itself has not been run in TIA.
- Eight of the nine process unit blocks are still interface-only and need their block export before they
  can be built.

## v6.0

Answers "TIA Structure Builder - Actionable Feedback & Defect Backlog" (v5.1 review, 40 screenshots).
Every point below was checked against the code first; where the report and the code disagreed, the real
cause is named.

## Section 1 - interface

| Point | What changed |
|---|---|
| 1.0 About | "Built with" is now a card with seven lines: interface, automation engine, document reading, code generation, protection, runtime requirements, design system. |
| 1.1 Header vs. data | One table geometry for the whole app (`main.table` / `tidy_columns`): header and rows share one column grid, columns are measured once after filling, horizontal scrolling moves both together. |
| 1.2 Broken borders | The table header is transparent, so the rounded border of a card stays one unbroken line; corner button and section margins fixed. |
| 1.3 Truncated columns | Columns are sized from their content with a readable minimum (220 px for the main text column), dividers can be dragged, and a long tag keeps its full text in the tooltip. |
| 1.4 Catalog search | "All families" is the first entry of the family list. A search now looks through the whole catalog and the family list follows the result instead of contradicting it. Tooltips are wrapped, so a long catalog text cannot run off the screen. |
| 1.5 Fun fact | A fact stays 9-20 s depending on its length, the rotation stops while the mouse is on the card, and the dots below are clickable. |
| 1.6 Block logic | The block logic is now readable by anyone: syntax colours, line numbers, current-line marker - read only. "Unlock editing" asks for the owner password; "Lock again" puts it back. |

## Section 2 - hardware and racks

- **2.1** A hardware line can be split: `Split / move …` divides e.g. 6 DI cards over `plc_1 rack` and
  `plc_2 rack`, or moves the whole line. Power supplies are spread over the racks automatically (one per
  slot 0), which removes the "2 power supplies but only one slot 0" dead end.
- **2.2** The hardware dialog has **List** and **Rack view** tabs from the start; Siemens limits are shown
  live under the table. Undo/Redo (Ctrl+Z / Ctrl+Y) covers every hardware change - quantity, kind,
  location, add, remove, split and drag. A card can now be dropped anywhere on a station, including the
  rail (the inner scroll area used to swallow the drop). Tables scroll per pixel.

## Section 3 - existing projects

- **3.2** "devices" is "equipment" everywhere; the connection banner is `<project> connected.`; the
  equipment card shows field counts only - add-on state lives in the add-on card alone.
- **3.3** The loading strip keeps its height when idle, so the page no longer jumps while a project is read.
- **3.1** Not reproduced as a context bug: `read_project` and `scan_program` address each TIA instance by
  its project path, and both are serialised. It needs one check with two projects open - if the second
  project's instance FBs are genuinely empty, 0 is the right answer.

## Section 4 - build engine

- **4.1** The build card watches itself: after 60 s with nothing from TIA it says so and offers
  **Show TIA Portal** / **Keep waiting**. Nothing is ever killed.
- **4.2** One naming standard: `<project>_main_plc`, `<project>_remote_plc` (`…_1`, `…_2` for several),
  `<project>_plc` for a standalone PLC. Communication DB names follow.
- **4.3** The real cause: an S7-1200 CPU carries its own I/O (DI 14 / DQ 10 at %I0.0, AI 2 at %IW64), so
  the planned start addresses were refused by TIA and the confirmed IO list no longer matched the
  hardware - which is where `%IW68 is not an analog input channel of this PLC` came from. The planner now
  reserves the onboard I/O and lists it as channels. Verified in TIA: the modules land exactly on the
  planned addresses (`ai_1` → %IW68, `di_do_1` → %I2.0 / %Q2.0). Each PLC keeps its own address space.
- **4.4** "No field tags yet" per PLC: hardware, system settings and the communication backbone are built,
  with no equipment blocks and no dangling add-on hooks.
- **4.5** Attributes are now set with the right CLR type, on the item that really has them, and verified
  afterwards. **An S7-1200 does not expose system/clock memory to Openness at all** - there the builder
  generates `blk_clock` and a `Clock_1Hz` memory tag itself, so the communication and statistics blocks
  work unchanged on every CPU family.
- **4.6** Time-of-day settings are skipped cleanly on CPUs that do not have them.
- **4.7** The Modbus server is a ladder block (`modbus_server`: the MB_SERVER box with its holding
  registers, its connection data and its own instance DB); the value mapping stays SCL, as asked.
  `mb_wMB_data_mapping` sits in the root of Program blocks, the DBs stay in `blk_db/modbus_writing`.
  MB_SERVER exists in several library versions, so the builder tries them until TIA accepts one; if a TIA
  version refuses the ladder form altogether, the server call goes back into the SCL block and the build
  says so. Modbus always works - only the drawing changes.
- **4.8** Generated external sources are deleted once TIA has made the blocks - "External source files"
  stays empty. Every Hubgrade register carries the tag and what it holds as its comment.
- **4.9** A failed build is shown as a list of single problems (scrollable), with station, module and
  channel, plus "what to do" per kind of problem; the .NET stack is folded away under Details.

## Section 5 - adding to an existing project

- **5.1** **Add equipment …** is back on the Existing project page: choose a tags document, the builder
  reads the PLC's real channels and the tags it already uses, fits the new signals onto what is free and
  shows the IO list to download, correct and upload. Only new blocks, networks and tags are added; reset,
  alarms and (when present) the diagnostics and override blocks are rebuilt over **all** equipment, old
  and new.
- **5.2** The Modbus map of a main PLC already contains the mirrored remote data, because the remote
  devices are merged into the main project before the map is generated. With no add-ons selected, the
  baseline is clean - no empty hooks.

## Section 6 - new capability

- **6.1** Two handover workbooks are written into `<project>/handover` after a build:
  `…_hubgrade_var_lst_v6.0.xlsx` in the platform's own format (Id, Name, Description, ServerName,
  TopicName, Address `DB10F<byte>`, Coef …), built from the same register list as the assignment block, and
  `…_modbus_mapping_list_v6.0.xlsx` with register, holding register, tag, signal, type, factor and access.
- **6.2** Process units are opt-in: Actiflo (local and main-PLC side), UF, RO, MBR, vMBR, media filter, RO
  statistics, filter statistics. A ticked unit is generated as the real block from the reference plant -
  its interface and its sequence - with its own instance DB, ready to be called from your process
  sequence. Nothing is generated for a unit that is not ticked.
  **What the generator has today**: the `blk_*.txt` files in `tia-portal/` turned out to hold only the
  Input and Output part of each interface; the statics those sequences use (timers, step numbers,
  counters) are not in them, so eight of the nine units cannot compile and are marked
  *"Needs the block export"* in the wizard and cannot be ticked. Only **filter statistics** is complete.
  Export each block once from its reference project (right click > Export > SimaticML, or copy the whole
  variable table into the text file) and the unit builds exactly as it is - nothing in the generator has
  to change. The builder also compiles every unit it generates and removes it again if it does not, so a
  unit can never leave compile errors behind.
- **6.3** `db_plc_status` + `diagnostics` + `overrides`: CPU LEDs, station and module faults, cycle time,
  every physical channel mirrored as `%I0.0 → I0_0_<tag>_hmi_monitoringFB`, and a test mode in which the
  operator takes an output over from the HMI (`…_forceEn` / `…_forceValue`) - plain logic, not a CPU force,
  with an optional time limit. Watch tables come with it, one per kind: digital_inputs, digital_outputs,
  analog_inputs, analog_outputs, test_outputs and plc_diagnostics.

## Security

- The block logic is readable but not editable without the owner password (point 1.6).
- **Licence**: every PC shows a machine code (Windows machine GUID + system drive serial + board UUID,
  hashed). The owner signs that code with an Ed25519 private key that never leaves his machine; the
  application carries only the public key, so it can check a key but can never make one. A key that
  verifies is valid for ever - no expiry, no activation server, nothing sent anywhere. Reading projects
  and the preliminary check are free; building into TIA asks for a key.
  Issue one with `python tools/make_licence.py --machine <code> --to "<name>"`.
- Unchanged from v5: native build (Nuitka), templates and block library encrypted with AES-256-GCM.

## Known limits

- Adding equipment to a **remote** PLC does not re-generate the main PLC's `%M` mapping names.
- Process unit blocks are not called automatically.
- Watch tables are written by importing the whole table as SimaticML, because the rows cannot be created
  one by one over Openness. TIA also refuses a comment on a row, so the rows carry the address and the
  trigger only; what each one is stays in `db_plc_status`, where every member is commented.

## v5.1

- Time saved estimate on the Home card.

## v4.0

- Clean window, status in sidebar.

## v3.12

- Last build before Cancel and Undo.

## v3.6

- New dialogs and Found in PLC.

## v3.2

- First redesign (light and dark, motion).
