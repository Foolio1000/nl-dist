# Release notes

Older versions: [CHANGELOG-archive.md](CHANGELOG-archive.md)

## v0.5.214 · Dec 8, 2026

**🧑‍✈️ Leader**
- Leader Modules and Crew have a Keep column. A kept copy can't be marked for recycling or sale, and if the game marks one anyway (say from its bulk buttons), the script unmarks it and shows a short note (GL-554)

**🐛 Fixes**
- The Research badge's Wandering Trader and Artifacts lines now have one on/off each: the Badges switches. The old Research badge boxes are gone, so a box saved off long ago can no longer hide the trader badge (GL-555)

**🧩 Other**
- Moons page notes brought up to date (MO-086)
- Code changes now reach the script through one checked landing step, so one change can't overwrite another (GL-556)

## v0.5.213 · Dec 6, 2026

**🧬 Genesis**
- Fleet > Genesis Active now opens with a Genesis Core row: a purple Core pill, how strong the signal is and the game's own "Arrive by" time, with a Core card button that scrolls to the game's card. Base rows get a teal pill, so the Core stands out at a glance (FL-705)

## v0.5.212 · Dec 5, 2026

**📊 Tables**
- The Command Center's Buildings, Research and Fleet sections now use the standard table, with section headings, planet headers and a grand Total. The Fleet section also shows Shipyard queues by ship class (EM-039)
- The Overview's Fire Sale dialog uses the standard table too, with the usual buttons column (OV-023)

**⛏️ Salvage Patrol**
- Patrol Reports are narrower: one Patrol column, no Hacker or Haul lost columns, and small bookmark and delete buttons. Bad outcomes show in red and Thinned in gold (FL-703)
- The Salvage Patrol dialog colours its Cargo, System Depletion and Escort Rating readouts green, gold or red, so a weak patrol stands out (FL-704)

**🐛 Fixes**
- The Expedition slot badge no longer shows a slot open right after you launch into your last one (GL-553)

**🧩 Other**
- System links in tables share one helper: a plain click jumps in place, and Ctrl or middle click still opens a new tab (GL-513)
- Moving to another page from our links goes through one shared helper (GL-511)
- Fleet sends build their ship list in one shared place, and damaged ships are sent the same way everywhere (GL-512)

## v0.5.211 · Dec 5, 2026

**🛰 Fleet tabs**
- What a feature adds to one Fleet tab now belongs to that tab. Switch tabs, leave the Fleet page, or let the game redraw the panel, and all of it is cleared: tables, timers, and an open inline dialog with its countdown. Nothing from Patrol shows up on Expeditions any more (GL-552, FL-699)

**⛏️ Salvage Patrol**
- The Table view is back, on by default, and while it's on it hides the Launch Patrol bar (FL-695)
- Patrol Reports are one sortable table: where the haul came from, what was found, what was lost, and a total. Save and Delete still work, and turning Table view off brings back the game's cards (FL-698)

**🧭 Expeditions**
- Expedition Reports are one table too, with a column for each resource, artifacts, losses in red and any Command Vessel reward. Mark read, Save and Delete still work (FL-701)

**🐛 Fixes**
- The Salvage Patrol dialog no longer shows empty Cargo, depletion and escort fields. It waits a moment for the game's numbers to settle before reading them (FL-696)
- The Debris table no longer squeezes Total to nothing when a pile holds many rare resources. The four base resources keep their own columns and the rest share one Rare column, as on Pirates (FL-697)
- The Patrol tab no longer keeps re-checking the game's form in a loop, which was the CPU and network load behind the v0.5.210 rollback (FL-700)
- A mining belt the game says is gone stays hidden, even while the game still lists it and after Refresh (FL-702)

## v0.5.210 · Dec 5, 2026

**↩️ Rollback**
- This release puts back v0.5.208's code. The v0.5.209 Patrol and Debris changes made the Patrol tab use far too much CPU and network, and showed the Patrol table on the Expeditions tab, so they're withdrawn until they're fixed (FL-695, FL-696, FL-697)

## v0.5.209 · Dec 5, 2026

**⛏️ Salvage Patrol**
- The Patrol tab's Table view is now on by default, and while it's on, it hides the Launch Patrol bar (FL-695)

**🐛 Fixes**
- The Salvage Patrol dialog no longer shows empty Cargo, depletion and escort fields. The game now works these out a second or two after a fuel check, so the dialog waits for them to settle before reading (FL-696)
- The Debris table no longer squeezes Total to nothing when a pile holds many rare resources. Ore, silicates, hydrogen and alloys keep their own columns, and every other resource shares one Rare column, as on Pirates (FL-697)

## v0.5.208 · Dec 5, 2026

**🚀 Fleet dialogs**
- Every fleet dialog now shows the Fleet Slots strip right under its title, so you can see free slots before you launch. Dialogs that had a "Fleet slots" line in their summary lose it in favour of the strip. Salvage Patrol, which doesn't use a slot, shows none (FL-693)

## v0.5.207 · Dec 4, 2026

**⛏️ Salvage Patrol**
- Fleet > Patrol gets a "Table view" checkbox at the right end of the Patrol Capacity bar. With it ticked, Salvage shows your capacity as plain numbers, Active Patrols as a sortable table with a countdown and end time, and the Salvage Patrol dialog right on the page. Unticked, the page is the game's own. The choice is remembered for each server (FL-692)

## v0.5.206 · Dec 4, 2026

**🐛 Fixes**
- Send Resources to an outpost now shows its estimate. Hydrogen Cost, Remainder, Travel Time, Total Time and Home By used to read "—" every time (FL-691)

## v0.5.205 · Dec 4, 2026

**🐛 Fixes**
- The Leader box in launch dialogs is now greyed out and unticked while your leader is away on a mission, with "<name> is busy" beside it. If the leader leaves while a dialog is open, the box clears, and the launch goes out without a leader (FL-689)
- Research's Time column now sorts by the time each row actually shows, including the Fragments pick, and rows showing "—" stay at the bottom (RE-067)

**🎨 Look and feel**
- In every table, rows with no value in the sorted column now stay at the bottom whichever way you sort. Only the rows with values change order (GL-550)

**🚀 Fleet dialogs**
- Templates gain a Copy button, and the template buttons now use the standard button styles (FL-690)

## v0.5.204 · Dec 4, 2026

**⚔️ PVP attack and raid dialog**
- Attack and Raid now have their own templates ("PVP Attack" and "PVP Raid"), and nothing is filled in for you any more. A "From spy report" row offers Scouts and Bulk Carriers from your latest report, and Use puts them on the launch. The dialog opens with Retreat at 70% and Cruiser as the scout priority, and Raid's priority resources sit in two rows inside the dialog and are remembered (FL-687)

**🚀 Fleet dialogs**
- Every launch dialog now uses the same row order: Source, then your choices, then the facts (zone, target, expiry), then Speed and Gateway. Leader is the first row under Ships, and Needs sits at the bottom just above the note line (FL-688)

## v0.5.203 · Dec 4, 2026

**🐛 Fixes**
- Send Resources no longer leaves Launch off after a page reload. It used to check your planet's resources before they had loaded, then never checked again (FL-681)

**⚔️ PVP**
- Opening a raid battle's ▸ row in Fleet Reports now shows how the raid went in phases: the orbital fight, the landing, the shuttles landed or lost, losses on the ground and the survivors (FL-686)

## v0.5.202 · Dec 4, 2026

**⚔️ PVP**
- Text in the Phalanx pop-up cells now wraps instead of being cut off (FL-682)
- The Military and Scouts filters are gone (FL-683)
- The remaining filter fields line up across sections and match the standard look (FL-684)
- While your Attack or Raid is still on its way, a red ✕ in Last hit lets you recall it after a confirm. The fleet turns around and flies home (FL-685)

## v0.5.201 · Dec 4, 2026

**🚀 Fleet dialogs**
- In dialogs with templates, the Template and Launch boxes now have joined − and + buttons, and the up and down arrow keys step them too. Fleet dialogs that show cargo also add each ship's hull after its speed, and so does the Genesis Attack dialog (FL-680)

## v0.5.200 · Dec 4, 2026

**🎨 Look and feel**
- The Moons, Outposts and Command Center banner buttons now get the same boxed look as Fire Sale, so all seven page banners match (GL-546)

**🐛 Fixes**
- PVE no longer reads your missions a second time a few seconds after each launch. It waits for the one read that already covers the launch (FL-679)

**🔧 Under the hood**
- After a launch or recall, every feature now refreshes your missions through one shared reader rather than each doing its own read. A new check stops new "read again right now" calls from coming back. Nothing changes on screen (GL-538)

## v0.5.199 · Dec 4, 2026

**🎨 Look and feel**
- Striped table rows now use one stripe colour everywhere, kept apart from the dimmed look of zero cells. An old, unused Mining/Surveys stripe is gone (GL-521)
- Table hover tips now share one rule for skipping a tip that only repeats what the row already shows (GL-522)
- Buttons in page banners are styled from one marker rather than a list of pages, so every banner button gets the same look. The Hide box, Gather Fleets and the Overview, Command Center, Moons and Outposts banner buttons all carry it (GL-523)

**🔧 Under the hood**
- The PVP page's Phalanx button and spy report pop-up move into their own files. Nothing changes on screen (FL-663)
- Fleet dialogs, the Fleet page, Transfers and spy launch drop their old switches and extra missions reads after a launch. They now read your missions only through the shared slots helper. Nothing changes on screen (GL-536)

## v0.5.198 · Dec 4, 2026

**🏗 Buildings**
- Building payback (ROI) now values every resource by this server's RSS weights only. The old trader-rate valuation is gone, so the page no longer reads the trader prices (SH-055)

**🔧 Under the hood**
- Data step 5 is finished: ten features drop their old switches and private reads and get game data only through the shared data helper. Nothing changes on screen (GL-535)
- Fleet Reports, the Espionage tab, Quick Spy, the opened spy report and the Galaxy table drop their old hand-built tables. They now always use the standard table, with the same columns (FL-662)

## v0.5.197 · Dec 4, 2026

**🐛 Fixes**
- Saved game data no longer hands back an older read as fresh when two reads overlap, so pages always show the latest answer (GL-545)
- On the Overview, a "Confirm recall" no longer carries over to another planet when you switch planets (OV-027)
- The attack banner keeps "Scouts to beat" even when the Overview's Scouts to beat row is turned off (OV-025)
- Command Center > Fleet: a planet or moon name in the matrix header opens its Overview even when the shared link isn't loaded (EM-053)

**🎨 Look and feel**
- Command Center > Fleet: the ship ratio editor's buttons use the standard colours: Add and Save blue, × red, Cancel neutral (EM-057)
- Command Center's Buildings and Research tabs: planet names use the shared planet link (EM-054)

**🔧 Under the hood**
- The Moons page and the Send Resources dialog move out of the task data file into their own files, with no change in behaviour (GL-537)
- 23 old Galaxy, Targets and Espionage switches are retired, with their features staying on, and their docs are updated (FL-664, FL-661)
- An old planet-page switch is retired (GL-445), and Overview and Command Center code is tidied: STYLE colours, dead code removed, notes matched to the code, a lighter Command Vessel check, the queue-rows switch retired (OV-026, EM-051, EM-052, EM-055, EM-056, EM-059)

## v0.5.196 · Dec 4, 2026

**🐛 Fixes**
- Spy dialogs no longer throw an error in the background when the game's missions list can't be read right after a launch or a recall (FL-659)

**🔧 Under the hood**
- Data step 4 is finished: the old fetch and XHR wrappers in the task data, Bio warning, Research and PVE code are gone. Everything now reads game data through one shared path, with no change on screen (GL-534)
- A shared game-store reader moves into the data file, so Shipyard and other pages can use it (GL-544)
- Shipyard code tidied: the Fleet on Planet table has its own file, the cancel warning file is renamed, and two old switches are retired. Nothing changes on screen (SH-108, SH-109, SH-110, SH-111)
- The Research page code is split into four smaller files, with dead styles removed and some small speed-ups. Nothing changes on screen (RE-061, RE-062, RE-063, RE-064, RE-065, RE-066)

## v0.5.195 · Dec 3, 2026

**🏗 Buildings, Research and Shipyard**
- The Hide box on the Buildings and Research banners now sits inside the banner, as it does on Shipyard, instead of being placed by hand. The shared header code has its own file. Nothing should look different (GL-540, GL-541)
- Buildings page clean-up from the 3 Dec review: old code removed and the build-time sizing shared, with no change on screen (BU-069, BU-070, GL-539)
- Seven old on/off switches are retired and their features stay on: five in the Buildings table, the build-time format, and the planet picker order (planets in the game's order, nearest one preselected) (BU-071)

**🛰 Stations**
- The Fleet > Stations tables are always on, and the old Stations table switches are retired (FL-674)
- When you delete a station route, its station no longer shows as routed until you reload (FL-669)
- Stations tab code tidied into clearer parts, with no change in behaviour (FL-670, FL-671, FL-672, FL-673, FL-675)

**🔧 Under the hood**
- Every file that types into the game's boxes or waits for the page now uses the shared helpers from v0.5.194 (GL-542, GL-543)
