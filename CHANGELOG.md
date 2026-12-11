# Release notes

Older versions: [CHANGELOG-archive.md](CHANGELOG-archive.md)

## v0.5.231 · Dec 11, 2026

**🚀 Fleet**
- Fleet > Reports now labels a xenoarchaeology dig battle "Xeno Dig Battle" instead of plain "Battle". Gains shows what the dig brought back, from its Xenoarchaeology report (FL-751)
- In a Reports battle's ▸ details, only your own losses are shown in red. The other side's losses use normal text (FL-755)
- Fleet > Reports has a tidier layout. Lost is wide enough for three-digit counts. Time drops "UTC" from each cell (the header now reads "Time (UTC)") and is narrower, as is Location. Mark read, Save and Delete are now icons (an open envelope, a bookmark and an x), and each shows its name on hover (FL-758)
- A battle's Your fleet no longer shows the opponent twice ("vs W3bis · vs W3bis") while its details are loading (FL-759)

**🔔 Badges**
- Clear unread now clears the Genesis count too. Genesis reports follow the game's own read state, so reading a single report or using Clear unread counts them as read (FL-757)

## v0.5.230 · Dec 11, 2026

**🚀 Fleet**
- Fleet > Reports Time now shows only the UTC time ("Dec 11 06:23:23 UTC"). It no longer adds your local time, which got cut off and looked like the time was shown twice. The hover still shows how long ago it was (FL-750)
- Steadier automated test for hiding spy reports (FL-749)

**🔬 Research**
- Clicking Resource packs on the Artifacts page now highlights Resource packs instead of jumping back to the Artifacts tab. The Unidentified section also shows one row per artifact being identified or waiting to be, each with a count of 1, instead of folding matching artifacts into one row (RE-073)

## v0.5.229 · Dec 11, 2026

**🚀 Fleet**
- Fleet > Reports now lists its columns as Type, Time, Location, Colony, Result, Your fleet, Lost, Rounds, Gains, so the time sits next to the report type. The columns, widths, sorting and hovers are unchanged (FL-748)

## v0.5.228 · Dec 11, 2026

**🔔 Badges**
- When a Xenoarchaeology dig site is ready, a "Dig site ready: <moon>, fades <time>" line now adds to the Fleet badge and the Xenoarchaeology tab. It clears as soon as you dig or abandon the chain, or when the site fades (FL-747)

## v0.5.227 · Dec 10, 2026

**🏗️ Buildings**
- The Buildings table has two new sections after Hidden, both collapsed by default. Complete holds buildings at max level. Unavailable holds buildings this planet can't have, plus one-per-empire buildings you've already built elsewhere (Molecular Assembler, Dyson Sphere, Quantum Nexus). A building that moves into either section is taken off your Hidden list. Sections you open stay open while you switch tabs on the same planet, and reset when you leave the page (BU-073)

**🌙 Moons**
- Moon Buildings get the same Complete and Unavailable sections, in the same order and collapsed by default (MO-087)

## v0.5.226 · Dec 10, 2026

**🔔 Badges**
- New Mining Complete reports, and Mining Raids where nothing was lost, are now marked read automatically, so they don't pile up as unread (FL-746)

**🐛 Fixes**
- Research > Artifacts table: better spacing between the controls and the headers, the Planet column shows the planet or "Global", the Duration column says "Transcended" for transcended artifacts, and artifacts the game shows under a newer name are no longer blank rows (RE-072)

## v0.5.225 · Dec 10, 2026

**📊 Fleet > Reports**
- The Fleet column in Reports Table View is now "Your fleet", and every row lists your ship types, largest first: Mining Complete, Mining Raid and battles. Battle rows also show who you fought ("vs <player>"). The Time column is a little wider so "UTC" no longer gets cut off (FL-742)

## v0.5.224 · Dec 10, 2026

**🚀 Badges**
- Every Fleet badge is now counted by the script from the game's own data: the report tabs, the "N unread" chip, the Fleet menu number, Debris, Genesis and Xenoarchaeology. Before, some badges copied the number the game drew. A game badge the script doesn't replace still shows as the game draws it. The Debris tab badge no longer counts piles you've hidden (GL-565)

## v0.5.223 · Dec 10, 2026

**🔬 Research**
- A new Resource packs tab sits last in the Research tabs, with a count of your packs. It shows the game's own packs panel, and packs no longer appear on the Artifacts tab (RE-071)

**🐛 Fixes**
- On the Artifacts table, an active transcended artifact now shows under Active, and an artifact being studied shows under Unidentified with its countdown, not as a blank row (RE-070)

## v0.5.222 · Dec 9, 2026

**🐛 Fixes**
- The Artifacts table now uses the full page width, and long names are cut short to fit. Unidentified artifacts come first, each with a green Study button and a countdown while it's being studied, which brings back the missing Study option (RE-069)

## v0.5.221 · Dec 9, 2026

**📊 Fleet > Reports**
- Reports Table View has a new Lost column right after Result. It shows your own ships lost in red (say "2 ships"), or "—" when you lost none, and you can sort by it. Losses in the expanded details row are red too, instead of gold (FL-741)

## v0.5.220 · Dec 9, 2026

**🔬 Research**
- The Artifacts tab is now a table, with each artifact's rarity shown as a coloured pill in the game's own colours. Clicking a row opens the game's artifact dialog. Research and Artifacts also get a Cards | Table switch at the right end of the tab bar, in place of the old Table View box. Table is the default, and your choice is remembered (RE-068)

**🧩 Other**
- Pages that offer both cards and a table now share one Cards | Table switch, which is set to Table by default (GL-562)
- Active Patrols and Patrol Reports show their group heading above the column headers, and the headers fold away with the group (GL-563)

## v0.5.219 · Dec 9, 2026

**🏗️ Buildings**
- The Queued pill on the Buildings table is now indigo, so queued buildings stand apart from the grey ones that can't be built yet (BU-072)

## v0.5.218 · Dec 9, 2026

**🚀 Genesis Core**
- A red Attack button now sits next to the Core card while a signal is open. It opens a send dialog with the perimeter choice (Hack or Force), what to do after the scan, the passage limit, the guard, the arrival deadline and a forecast. Leader is ticked by default, and there's a Genesis Core template group (FL-727)
- Genesis Core rows in Genesis Reports now show the real results: Stores, Carried home, Burnt, Fragments and Artifact, plus ships lost and damaged from the battles. Before, most of these showed "—" (FL-725)

**🐛 Fixes**
- The Genesis Attack dialog no longer shows an empty Mass label, and the mass value stays put (dimmed) while it updates instead of jumping (FL-726)

## v0.5.217 · Dec 8, 2026

**🚀 Fleet badge**
- An active Genesis Core signal now shows on the Fleet badge and the Genesis tab, as "Genesis Core: signal, arrive by <time>". It goes away once you send a fleet or the arrival time passes. Before this, the badge never counted the Core signal (FL-716)
- During a Genesis Core run, "Genesis Core: your decision by <time>" shows while the strike-or-pull-out window is open. It goes away once you decide or the window closes (FL-717)

**🛰️ Fleet > Debris**
- Clicking Collect no longer makes the row jump down and back. In normal mode the pile stays under To collect until the fleet actually launches; in One click mode it moves at once and comes back if you cancel (FL-719)
- Hide is now a red X that hides the pile in the script's own list, with no game confirm (FL-720)
- Hidden piles go in a collapsed Hidden (n) section, each with a blue Restore button, and they no longer count toward the Debris tab badge (FL-721)
- Distance now sits right after Total (FL-722), and an empty resource column totals "—" instead of "0" (FL-723)

## v0.5.215 · Dec 8, 2026

**🧑‍✈️ Leader**
- Keep on Leader Modules and Crew sends at most one automatic unmark per kept copy per minute, so a game that keeps re-marking a copy can't cause a stream of requests (GL-558)

**🧩 Other**
- The pre-publish check now fails if any part of the script has no owner on the team roster (GL-557)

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
