# Release notes archive

## v0.5.263 · Dec 19, 2026

**🚀 Fleet**
- Debris Refresh refreshes again instead of opening the game's Hide all dialog (FL-812)
- Debris Phase and Trip times use the nearest planet that has Bulk Carriers or Shuttles, and show "—" with the reason when none is in reach (FL-811)
- Rare deliver and Hub Pickup no longer pick ships that can't carry the cargo, such as the Tanker (FL-810)

**🔬 Research**
- The Research table shows missing prerequisites and Era locked buttons (RE-088)
- Rows whose lab is busy on the Arc, and the Ark row, show the right button (RE-089)
- Research Plan cleanup no longer tries to delete plan entries that are already gone (RE-090)

**🌐 Global**
- S0 has no Bio supply, so the Low Bio warning and Rare deliver's Bio checks are off there (GL-628)
- Internal: every staged change now says how the project wiki changes, so the wiki stays current (GL-630)

## v0.5.262 · Dec 19, 2026

**🚀 Fleet**
- Debris To collect rows show Phase time as the flight out only, matching Active and Fleets on the way (FL-809)
- Fleet launches now log our time estimate against the game's real times for every mission type, so gaps can be found and fixed (FL-808)
- A flaky Fleet check was made steady, with no change on screen (FL-807)

**🌐 Global**
- The Ask for help bar no longer makes an extra jobs read when a page opens with several build cards (GL-629)

## v0.5.261 · Dec 19, 2026

**🌐 Global**
- Internal clean-up: an old page-detection switch was retired and every planet check now states what happens on a fresh tab, with no change on screen (GL-619)

**🌙 Moons**
- The last moon switches were retired and old unused moon code removed, with no change on screen (MO-082)

## v0.5.260 · Dec 19, 2026

**🚀 Fleet**
- Cancel lines up with Launch again in fleet dialogs (FL-805)
- The simulator's "/N Max" box sits under the ship name, so Max shows in full (FL-806)

**🌐 Global**
- A build started on the same page gets its Ask for help bar without a refresh (GL-627)

**🌙 Moons**
- The Moons Select All switch was retired; the button always shows, as before (MO-082)

## v0.5.259 · Dec 19, 2026

**🚀 Fleet**
- The "Route(s) paused" badge opens Transfer with the Routes section open again (FL-802)
- Transfer's action buttons stay inside their column (FL-803)
- Spy and attack sims follow the game's sim rules, and Simulate notes the leader's bonuses (FL-775)
- Large Fleet files were split into smaller ones, with no change on screen (FL-728, FL-739, FL-583, FL-729)

**🌐 Global**
- One shared button and chip style for our own controls; toggles light up blue when on (GL-564, EM-003)
- The old hand-built tables in Market, Moons, Moon Scans, Station Defense, Stations, Mining and PVE, Research, the launch dialog ship list and Active fleet details were removed; every table is now the shared one (GL-433)
- One shared way to read the game's page data behind an element (GL-426)

## v0.5.258 · Dec 18, 2026

**🚀 Fleet**
- Fleet > Reports has a Cards | Table switch in place of the Table View checkbox, and your choice is remembered (FL-760)
- Home by's learned work times update again from your missions (FL-801)
- Genesis Attack and Genesis Core dialogs place Mass right under Ships through the shared dialog option (FL-730)
- The old PVE page, its switch and its Mine bar popup were removed; the Fleet tabs are unchanged (FL-800)
- Fleet and Transfer colours use the shared colour names, with the same look (FL-604)

**🌐 Global**
- Long tables scroll with less work per frame (GL-427, GL-600)
- The map uses the game's own map reply as the one saved copy (GL-611)
- Crew colours use a shared colour name (GL-577)

## v0.5.257 · Dec 18, 2026

Mostly clean-up. The one visible change is in Research's Artifacts.

**🔬 Research**
- Artifacts buttons use the shared table button colours, so disabled buttons show the standard grey (RE-081)
- Research notes updated (RE-083)

**🚀 Fleet**
- Mining and PVE ship names come from the shared ship-name source (FL-792)
- The old Fleet tables switches were retired (GL-622)
- The unused amber Wormholes badge and its watcher were removed (FL-577)
- Send paths in Fleet and Transfer use clearer names and plain statements (FL-736, FL-737)
- Stations tab shares one node lookup (FL-790)
- Comments and module notes brought up to date (FL-441, FL-579, FL-735, FL-779, FL-785, FL-791)

**🏗️ Buildings and Moons**
- Build-time code tidied and notes updated (BU-077, BU-079, BU-081)
- The moon card countdown hover moved into the moon table module, unchanged (MO-085)

**🎖️ Command Center and Global**
- One shared way to read a game element's list key, used by Crew, Leader and page routing (GL-572, GL-576, GL-578)
- Station Defense window times use the shared clock, same output (GL-599)

## v0.5.256 · Dec 18, 2026

A clean-up release. Nothing changes on screen.

**🚀 Fleet**
- Ship names come from one shared source, the game's own name where known (FL-786, FL-787, FL-792)
- Old fleet dialog, Mining, PVE and Fleet and Logistics on/off switches were retired, keeping today's behaviour (FL-731, FL-582, FL-740)

**🏗️ Buildings and Shipyard**
- Buildings pages share one way to find the current planet and a building by name; three unused switches were removed (BU-083, BU-084)
- Six Shipyard switches and the unused Fleet on Planet layout were removed (SH-112, SH-054)

**🔬 Research and Moons**
- Research works out what is running on a planet in one place (RE-078), and its old switches were retired (RE-084)
- Moons and Outposts read game data through the shared data layer and the shared clock (MO-084), and six moon table switches were retired (MO-082)

**🌐 Global**
- Leader Modules and Crew share one Keep helper (GL-571)
- Menu tab badges share one helper (GL-580), and old badge and message switches were retired (GL-581, GL-451)
- System links live in their own module, and the old table, gap and toast switches are gone (GL-559, GL-431)
- Four style switches were retired (GL-622)
- Task data no longer checks a retired switch (GL-444)

## v0.5.255 · Dec 18, 2026

**🔬 Research**
- An artifact on its way shows "Delivering" with the time left, and the hover gives where it's going and when it arrives, instead of "Inactive" (RE-087)

**🚀 Fleet**
- The Deliver dialog opens with the chosen ship at the top and the rest folded below (FL-799)
- Genesis Core results name every reason the game gives for how a run ended (FL-581)
- Fleet > Active Refresh uses the shared game store (FL-733)
- Wormholes and mining times read PVE's saved data through one shared path (FL-798)
- Old report-reading paths and stale time comments were removed (FL-797, FL-732)
- Market page checks were added to the live contract probe (FL-738)

**🛡️ Stations and Shipyard**
- Station Defense's old table path was removed, and its notes were brought up to date (GL-532, GL-530, GL-606)
- Gather Fleets uses the shared speed list (SH-053)

**🎖️ Command Center**
- The Command Core badge re-reads after your latest perk or leader change, so a spent perk no longer lingers (GL-618)
- The old crew layouts and their switches were removed (GL-573)
- Crew marks tell our own reads apart by the reply itself, not a one-second window (GL-575)

**🌐 Global**
- Map positions start the shared map read when there is no saved copy yet (GL-443)
- The last data on/off switches were retired (GL-568)
- Three Genesis quiet switches became one, with the same behaviour (GL-450)
- One shared text-escape helper replaces eleven copies (GL-560)
- Build checks: more badge count tests (GL-528, GL-548), and landing now refuses a patch that would drop another test (GL-621)

## v0.5.254 · Dec 18, 2026

**🏗️ Buildings**
- Where each one-per-empire building is built is now remembered per server, so it goes to the right section no matter which planets were read this session (BU-087)
- Diplomatic Embassy counts as one per empire and shows "Already built on <planet>" (BU-086)
- The cheapest-energy pick now happens with the table layout, which removes a second pass (BU-082)
- Unused rate code was removed from Buildings, Research, Wormholes and Moons (BU-080)

**🔬 Research**
- The Ask for help bar does less work on every repaint (RE-079)
- A stray dot was removed from the Ask for help setting's description (RE-080)
- The Deliver column works out each row's copies once instead of several times (RE-082)

**🚀 Fleet**
- Report lists and Debris read game data through the shared data layer (FL-744, FL-745)
- Recall and phalanx show the leader's short name (FL-783)
- Unused Stations tab code was removed (FL-789)
- Fleet Slots recognises the leader's vessel the way the game reports it now (GL-517)

**🌐 Global**
- Nearest-planet picks in Supply, Transfer, the fleet dialog and task data work again with the single saved map (GL-620)
- The old map and ranks switches and six unused saved keys are gone (GL-610)
- A Defend or Reinforce send the game refuses now says clearly that nothing launched (GL-531)
- Badge actions are no longer counted twice (GL-377)
- One shared time limit for game calls (GL-346)
- Build checks: badge entries (GL-547), feature storage rules (GL-566) and a Data model sign-off check on every patch (GL-567)

## v0.5.253 · Dec 18, 2026

**🚀 Fleet**
- Send Resources has a Gateway row for planet-to-planet sends, the same as the other fleet dialogs (FL-795)
- The Genesis badge updates when the 2-minute launch hold ends (FL-507)
- Fleet badges redraw less often (FL-506)
- Genesis Reports read each battle report directly, so a row no longer shows up empty (FL-773)
- Genesis and Xenoarchaeology gains fill in without a reload when a read was missing (FL-780)
- Table View reads only the newest 50 battle reports on first load, so a long list doesn't hit the game's rate limit (FL-781)
- Lost shows "—" when the battle doesn't say which side you were on (FL-782)
- The Recall message no longer says the game refused when nothing was sent because of a pause (FL-784)
- Clear Pirates no longer offers probes, and the new Courier Shuttle is handled like the game handles it (FL-796, GL-593)
- The Surveys tab does less work on every redraw (FL-578)
- The old Pre-position Salvage dialog is gone; Salvage always opens the shared fleet dialog (FL-667)
- Unused route-table code was removed from Transfer (FL-734)

**🏗️ Buildings**
- Trade Hub goes to Unavailable when the game says it needs the Leader or deputy role (BU-085)

**🔬 Research**
- Deliver turns green for a collection artifact with the same kind of effect as a Transcended artifact you own (RE-086)

**🌐 Global**
- The unread chip counts colonization reports (GL-616)
- Leader Modules tries again when its read of the marks fails (GL-617)
- The saved galaxy map takes less browser storage (GL-609)
- Marking reports read no longer makes the script re-read everything (GL-612)
- Badges read less when the page loads (GL-613)
- Ordinary game refusals no longer show up as script errors (GL-404)
- A shared way to read game data with a clear answer, used by badges and Genesis (GL-442)
- Badge tests wait on conditions instead of fixed delays (GL-549, FL-609)

## v0.5.252 · Dec 17, 2026

**🚀 Fleet**
- The game's Send dig button opens the dig dialog again instead of showing "No planet to launch from" (FL-793)

## v0.5.251 · Dec 17, 2026

**🌐 Global**
- The game's chat button and chat panel in the bottom right are hidden again after the game's latest update (GL-615)

**🚀 Fleet**
- The Expeditions tab badge no longer shows "1 open" after you launch two expeditions close together (GL-614)
- The Send dig dialog now shows hull capacity, enforces the tunnel's mass limit, lists only the zone's Excavators, and shows carrier hangars like the other fleet dialogs (FL-793)

**🔬 Research**
- Transcended artifacts now show "Transcended" in a teal pill in the Rarity column, and sort above Legendary (RE-085)

## v0.5.250 · Dec 17, 2026

**🏗️ Buildings**
- The lowest RSS per energy highlight now marks the cheapest energy building you can start on this planet. Dyson Sphere is left out of the comparison (BU-075)

## v0.5.249 · Dec 16, 2026

**🚀 Fleet**
- The Templates tab now lists its groups, and its feature filter, from A to Z (FL-794)

## v0.5.248 · Dec 16, 2026

**🌐 Everywhere**
- The shared galaxy map now loads once on its own after the page opens, so the old separate copies are cleared and the storage saving from the last release actually arrives. Nothing changes on screen (GL-468)
- The player rankings are now read once and saved once, and shared by Targets, spy launch and the 7-day rank change instead of each keeping its own copy. Nothing changes on screen (GL-607)

## v0.5.247 · Dec 16, 2026

**🚀 Shipyard**
- The Build on all planets dialog now uses the shared table, with Can build and Free crew right-aligned like other number columns (SH-059)

**🌐 Everywhere**
- The galaxy map is now read once a day and saved once, and shared by the Galaxy, Outposts, PVE, spy launch and Stations pages instead of each keeping its own copy. Nothing changes on screen (GL-468)

## v0.5.246 · Dec 16, 2026

**🚀 Fleet**
- Dig sites now have a fleet template per entrance type. The game's own Send dig button opens our dig dialog with the matching template, switching the entrance swaps the template, and the old Send dig button above the Ruins table is gone (FL-770)
- Phalanx searches on Moons, Stations and PVP now share one helper. Nothing changes on screen (GL-524)

**🔬 Research**
- Delivering an artifact reads your ships and refreshes the artifact list through the shared data layer, so it makes fewer requests. Nothing changes on screen (RE-077)

## v0.5.245 · Dec 16, 2026

**🤝 Alliance**
- The Ally Help bar says "Ask for help" again, sits just under the active building or research card with barely any gap, and the help details no longer show inside the card itself (GL-604)

**🔬 Research**
- Artifacts in your Collection that sit on a planet now have a blue Deliver button. It opens the normal fleet dialog with one probe and your last-used hub already picked, and sends the artifact to that hub (RE-077)

**👑 Leader**
- The Perks tab works again when you have an unspent perk point (GL-605)

**🌐 Everywhere**
- When the Nexus Legacy version bubble shows amber "new", its hover now ends with "Click to mark as seen" (GL-602)
- Fixed a rare case where a badge didn't clear after you acted on it, if the game reloaded its data at the same moment (GL-603)
- A slow badge test now runs in about 10 seconds instead of over a minute (GL-379)

## v0.5.244 · Dec 16, 2026

**🤝 Alliance**
- A blue Help bar now sits under your active building and active research. Click it once to ask your alliance for help; it then turns grey and reads "Requested", and once allies answer it shows how many are on site or en route and how much time they've cut. The bar only appears when the game lets you ask and you're in an alliance (GL-594, BU-076, RE-076)
- Alliance moved out of Other in the left menu and now sits between Messages and Market (GL-601)

**🌐 Everywhere**
- The two version bubbles in the bottom left are stacked, with ours labelled "Companion App" on top and the game's labelled "Nexus Legacy" underneath. Clicking the amber "new" bubble clears the highlight (GL-602)
- Sending ships to help an ally now updates the free fleet slot count straight away, and ships stationed as alliance help count as a used slot (GL-592)
- The style guide now points to the caching rules for game data (GL-463)

## v0.5.243 · Dec 15, 2026

**🚀 Fleet**
- The Active table's Mission pill shows readable names such as "Xeno Survey" and "Ally Help" instead of the game's raw keys (FL-774)

**🏗️ Buildings**
- The green highlight on the cheapest energy building now shows straight away, instead of a few seconds late or not at all (BU-075)

**🔬 Research**
- All artifacts waiting to be studied now share one Unidentified row, showing the real quantity and no planet (RE-075)

## v0.5.242 · Dec 14, 2026

**📅 One date and time format**
- Dates now show as DD-MM in numbers. Anything within 6 days shows the day name instead, such as "Sun 09:48". Times are still UTC, but the "UTC" label is gone. Hover a date to see it in full, for example "02-December-2026". The PVP table keeps its local time columns, and the DST pill is gone, since every time is UTC (GL-589)

**🎮 Game version**
- A new pill next to the NL pill, bottom left, shows the game's build name, such as "Game CUi8fGuT". After a game patch it turns amber and says "new" for 24 hours, and its hover shows when it changed and the previous build (GL-590)

**⛏️ Mining**
- The escort warning in the Mine dialog has a Dismiss button. Once you dismiss it, One click mining launches again until a newer bad raid comes in (FL-776)

**📜 Reports**
- A mining raid where no cargo was stolen now leaves the Gains column empty. The details still say "No cargo stolen" (FL-778)

## v0.5.241 · Dec 14, 2026

**🕒 Times in UTC**
- The Prepare delivery message now gives the arrival time in UTC, not your browser's local time (GL-519)
- The leader pill's hover shows when the leader is home or ready in UTC (GL-520)
- The Command Center's Research "Ends at" and the Fleet Slots tip use UTC too (GL-561)

**🚀 Fleet**
- Fleet slots update straight away after you send to a Genesis signal or attack or scout a rogue base (GL-588)
- Move out and the Transfer tab now count every healthy ship you have (FL-595)
- Prepare delivery from a hub says so in the dialog when it can't pick the source planet, instead of filling the wrong one (FL-596)
- Editing a route now tells you in red when the new route couldn't be found to pause, instead of only saying Saved (FL-597)
- Fleet hours such as "1,250 h" are read as 1250 hours (FL-598)
- Evacuate's Recall no longer disappears while the fleet is still out (FL-601)
- Make route no longer gets stuck on "Creating…" when a re-read fails (FL-602)
- Rare delivery says when the bio supply planet couldn't be read (GL-438)

**⛏️ Debris and PVE**
- Distances past the far band are gold rather than red, and mid distances are plain, so red now only means danger (FL-724)
- The Debris badge counts exactly the rows the Debris table shows as To collect (FL-752)
- The forced missions read now waits out the game's rate-limit pause (FL-743)

**🏛️ Command Center**
- A Keep untick that fails is retried by the automatic unmark instead of being skipped (GL-574)

**Other**
- Big tables keep the right scroll height and no longer leave listeners behind when they close (GL-428, GL-429)
- Saved game data is written at most 10 seconds after a change, even during a busy stretch (GL-569)
- The old leader-tracking switch is gone; the leader is always tracked the current way (GL-516)
- Failed re-reads after a launch are caught and logged (FL-603)

## v0.5.240 · Dec 14, 2026

**🏗️ Buildings**
- The Buildings Energy column now shows energy after your bonuses, matching the Energy badge. Values the script can only estimate from the planet's average bonus are in italics (BU-074)

## v0.5.239 · Dec 14, 2026

**🚀 Fleet**
- Genesis Reports rows for base attacks and Genesis Core battles now fill in as soon as the battle report exists, instead of staying blank for two minutes or more. If the first read fails, the script tries once more instead of leaving the row blank for good (FL-772)

## v0.5.238 · Dec 13, 2026

**🚀 Fleet**
- Genesis Reports now colours each "RSS lost / dmg" value: gold from 2.5% and red from 5%, so heavy losses stand out (FL-771)

## v0.5.237 · Dec 13, 2026

**🚀 Fleet**
- On the Genesis tab, the Core row's Next column now stays "—" while the signal is open, instead of repeating the Fades in time minus 70 minutes. Run stages still show their times in Next (FL-769)

## v0.5.236 · Dec 13, 2026

**🏛️ Command Center**
- Empire is now called Command Center throughout the script: its settings section, option names and descriptions. Your settings section stays open or closed as before (EM-064)

## v0.5.235 · Dec 13, 2026

**🚀 Fleet**
- Genesis Active rows now move on when their time comes, for example from En route to Your decision, or an expired Core signal leaving Active, without waiting for new game data (FL-707)
- Genesis "RSS lost" and the counter pill fill in as soon as ship costs load, instead of showing "—" for the whole visit (FL-708)
- The Salvage Patrol readout no longer stays dimmed when you make the same fleet change twice (FL-709)
- A Mine launch only hides an asteroid belt when the game says the field is gone, not on any other error (FL-713)
- Tidier code notes in the Genesis tab (FL-714)

## v0.5.234 · Dec 13, 2026

**🔬 Research**
- Artifact row details on Research > Artifacts are cleaner. The flavor text is gone, and Cost (in full numbers) and Transcend each get their own line, with any part you're short of in gold. The buttons now run Activate, Transfer, Discard, then Transcend: Transfer is blue, Transcend is purple, and a button the game disables is greyed out with the game's reason on hover (RE-074)

## v0.5.233 · Dec 12, 2026

**🚀 Fleet**
- A leadership vessel now shows as just its name, for example "Kalak" instead of "Kalak (Leadership Vessel) ×1", in Reports, Genesis, Patrol, Pirates, Wormholes and Expedition lists. That saves room (FL-766)
- A Genesis base attack with Heavy Drones in its garrison is no longer labelled a Genesis Core Guard in Reports, and its rewards now show in Gains (FL-767)
- Genesis Reports fills in a new attack's row right away when the attack is already old, instead of staying blank until you open the battle report (FL-765)
- Genesis Active now shows "Attack on the way" with a countdown to arrival while your fleet is flying to a base, then "Engaged" once it lands. Before, the game marked the base Engaged as soon as you sent the attack, so the arrival time was hidden for the whole flight (FL-768)
- On the Debris tab, a pile that turns out to be gone after a refused Collect drops off the list instead of staying listed (FL-764)

## v0.5.232 · Dec 11, 2026

**🔔 Badges**
- The Energy badge now counts energy buildings as soon as you queue them, so a planet stops showing an energy shortfall once a Fusion Reactor or similar is in its queue (GL-585)

**🚀 Fleet**
- Genesis Active tables have a new Next column with the countdown to whatever is due next (arrival, attack, decision or strike), and the exact time on hover. Status now shows just the state, such as "Scouts on the way" or "Ready to attack" (FL-761)
- Fleet > Reports now shows what a Genesis Core strike or Genesis base attack brought back in Gains (alloys, fragments and any artifact), taken from the Genesis run record (FL-762)
- Genesis Reports dates now read in UTC only, for example "Dec 11, 20:48 UTC", with no local time (FL-658)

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

## v0.5.194 · Dec 3, 2026

**🛰 Salvage Patrol**
- Salvage Patrol templates are now saved separately for each Coverage: Orbital, System and Route. Switching Coverage in the dialog switches the template list, and your existing Salvage Patrol templates move to System (FL-676, FL-677)

**🔧 Under the hood**
- Saved game data is looked up through an index by address, so pages read it faster. The PVE page also keeps its seen-list short and its debug notes off (GL-462)
- One shared way to fill in the game's input boxes and one shared way to wait for something to appear on the page, replacing copies in several files. Nothing changes on screen (GL-542, GL-543)

## v0.5.193 · Dec 3, 2026

**🔧 Under the hood**
- Fleet dialogs drop 30 old on/off switches that have been on since 22 Nov or earlier, along with the old code behind them. Nothing changes in how the dialogs work (FL-591, FL-668)

## v0.5.192 · Dec 2, 2026

**🌌 Galaxy**
- The Galaxy table, filters, tags and enemy marks now start switched off. Turn any of them on in settings. If you've already switched one on, it stays on. The PVP page's enemy list still works (GA-012)

**🔔 Badges**
- Every menu badge now records what clears it, and a new check makes sure each one still points at working code. Nothing changes on screen (GL-525)

**🐛 Fixes**
- A brand-new install now starts with off-by-default features actually off. Before, it was mistaken for an existing install and switched them on (GL-529)

## v0.5.191 · Dec 1, 2026

**🧭 Genesis**
- The Genesis Attack dialog takes Bulk Carriers and Transport Shuttles only from the Base type's template, with no auto-fill. When the template is short, a yellow line says how many you need and gives an "Add N Bulk Carriers" button for that launch (FL-665)
- A template that a launch dialog creates the first time you open it gets a proper name, like "Genesis Ambush 0" or "Wormholes C4", instead of "Template A" (FL-666)

**🌙 Moons**
- In moon Buildings Table View, a building the game doesn't allow on that moon type shows "Not available on … moons" as a grey bar, like Max Level, with no buttons (MO-081)

## v0.5.190 · Nov 30, 2026

**🚀 Fleet dialogs**
- The Carrier hangars box follows the ships you pick to launch. It only shows when you pick Carriers along with Fighters, Bombers or Assault Shuttles, and each wing row only appears for ships you picked (FL-656)

**🎨 Templates**
- In the template editor, each ship's box sits right beside its name, so you can't type into the wrong ship. The box you're typing in is highlighted, and filled boxes show their number in bold (FL-657)

## v0.5.189 · Nov 30, 2026

**🚀 Fleet templates**
- Templates round 2: more editing on the Fleet > Templates tab, with a red Cancel (FL-655)

**🛰 Salvage**
- The salvage dialog now uses the shared fleet dialog, with the same estimate and send as before (FL-594)

**🎨 Look and feel**
- Planet name links in dialogs use the text colour everywhere, never the browser's dark blue (GL-518)

**🔧 Under the hood**
- The shared fleet dialog code is split into two files, with no change in behaviour (FL-590)
- Block-images mode adds its stylesheet before the page can start loading game art (GL-505 follow-up)

## v0.5.188 · Nov 30, 2026

**🚀 Fleet templates**
- New Fleet > Templates tab: save fleets as named templates and manage them in one place. Your old templates carry over (FL-652, FL-653)
- PVE launch dialogs and the Mining dialog pick from the same named templates instead of Template A/B and Copy (FL-654)

**🐛 Fixes**
- The countdown bar on the game's spy and salvage dialogs only shows once the game names the target, so it never guesses from the dialog's text (FL-592)
- When the fuel room trims a collection's hydrogen cargo, the transports are fitted again to what's actually carried, so you no longer send one too many (FL-593)

**🎨 Look and feel**
- Fleet tab tables drop the alternating row stripes and highlight the row under your mouse instead (FL-650)

## v0.5.187 · Nov 30, 2026

**🐛 Fixes**
- The Salvage Patrol dialog has the Carrier hangars box, so carriers on patrol take their hangar ships with them (FL-651)

## v0.5.186 · Nov 30, 2026

**🚀 Gateway**
- The Gateway box shows only once you've researched Galactic Highway Network. Until then it stays hidden and sends go without it, in the send dialogs, the salvage dialog and Make route (FL-648)
- Shipyard Gather Fleets' Gate column also waits for Galactic Highway Network (SH-107)

**🎨 Look and feel**
- The salvage dialog's Send button turns grey when it can't send, like every other disabled button (FL-649)
- The Shipyard banner no longer shows a blue panel spreading over the art. The buttons sit at the right end of the header (GL-509)
- Banner buttons on Overview, Buildings, Research and Shipyard, and the Hide box, share the Fire Sale look: 32px tall, rounded corners, bold uppercase labels. The Hide box sits centred in the header (GL-510)

## v0.5.185 · Nov 30, 2026

**🐛 Fixes**
- Rows stay where they are when you click a button in them. A row that moves to another section, like a crew member you Unassign, no longer drags the page along with it (GL-503)
- The Shipyard header band is the same width as the rows, with its dividers and bottom border back (GL-504)
- Repair and Maintain on the Shipyard no longer flash a dialog when you can afford them (SH-106)
- The Dead Space shield icon in PVP's Enemy Colonies table is no longer clipped (FL-642)
- Command Center Resources no longer shows 0s (OV-029)
- Fleet > Active shows a trip time even when the game leaves it out (FL-640)

**🚀 Gateway and dialogs**
- The Gateway box always starts unticked and nothing remembers it, in every send dialog, Make route and Moon Recon. Sends with no Gateway box (Send Resources, PVE debris and station trips) go without it too (FL-645, FL-646, FL-647)
- The salvage dialog lists only transport ships, plus the Salvaged Freighter when you have one, and has a fixed green Send button (FL-643, FL-644)

**🎨 Look and feel**
- With the block-images option on, blocked pictures are gone completely, with no broken boxes or leftover text. A button that was only a picture shows its name as a word (GL-505)
- In our tables, a number that rounds to 0 shows as a dimmed dash (GL-506)
- The dark overlay over the Shipyard banner art is gone (GL-507)
- A hover that only repeats what the row already shows no longer pops up. The Phalanx pop-up's Fleet hover is just the ship list now (GL-508)
- Links in Fleet's To column have their own colour (FL-641)

**🏭 Pages**
- Command Center Fleet: a Crew row under Orbital (OV-028)
- Research Recycling cards list each stat that changes under "Replaces …", gains in green first, then losses in amber (RE-060)
- The Shipyard remembers your chip and search between visits (SH-105)

## v0.5.184 · Nov 29, 2026

**🐛 Fixes**
- Clicks right after a page opens no longer get lost. If the game redraws a button between your press and release, for example the planet switcher or PVE's Launch Expedition, the click still goes through (GL-499)
- The left menu's Outposts, Combat Simulator and Logout buttons no longer redraw after every page change, so pressing them works the first time (GL-500)
- Build times with an icon pad seconds correctly, for example "2m 07s", and their size reads no longer slow the page (GL-502)

**⏱ Times**
- Times follow one standard across the pages: "4d 23h" instead of "119h 26m", days and hours from 25 hours up (days alone past 10 days), two-digit minutes and seconds, a fixed width so nothing jumps, and the UTC finish time on hover:
  - Buildings Time column (BU-068)
  - Research: the Currently Researching card ticks every second, and the table's Status countdown has a fixed width (RE-058)
  - Research: Artifacts and Recycling tabs (RE-059)
  - Moon Buildings Time column, plus the moon banner and card countdowns (MO-080)
  - Shipyard queue headers and the running card's end time (SH-102)

**🚀 Shipyard**
- Fleet on Planet and the ship list each have their own Table View box, and the search bar sits on the Shipyard header line (SH-103)
- Column headers sit above the first group (GL-501)
- The page opens faster, with less work on start-up (SH-104)

**🎨 Look and feel**
- Our buttons, pills and dropdowns in the picture headers (Moons, Overview, Buildings, Shipyard, Research, Outposts, Command Center) sit on a solid layer, so they're easy to read over the art (GL-497)
- New option, off by default: block the game's images (Options > Look and feel) (GL-498)

**⚔ PVP and reports**
- Battle report details list attacker ships, defender ships and defender defenses lost as separate rows of tiles, biggest first with a total. Losses are gold, loot is green, and debris is shown as tiles too (FL-638)
- The Phalanx pop-up shows Arrives and Returns instead of Ships. Returns reads "Unknown" when the game gives no return time (FL-639)

## v0.5.183 · Nov 29, 2026

**🐛 Fixes**
- The Leader idle badge and the leader pill update as soon as you launch with the leader, without waiting for the next read (GL-412, GL-414)
- On Leader > Crew and Modules, the page keeps its scroll position after Assign, Unassign, Equip or Unequip (GL-496)

**🛰 Fleet tracking**
- One shared fleet store now tracks missions, fleet slots and the leader. After a launch or recall it re-reads once for everyone, so Gather Fleets, Attack, Salvage, spy launches, Station Operations, moons, outposts, PVE and the badges no longer read the game again on their own (GL-414, GL-418, GL-421)
- Fleet slot counts everywhere come from that store, including the moon list and PVE. Before its first answer they show a dash instead of a guess (GL-419, GL-420)
- After a launch or recall, the slot count ignores a missions list that was requested before the send (GL-495)

**🌙 Moons**
- The moon header shows its stats and bonuses on one row at the standard header size, without "Orbiting". Hover the bonuses for the full list (MO-079)

**⚔ PVP**
- A 📡 Phalanx button on each row scans the planet from your nearest moon whose Sensor Array is in range, and shows the fleets in a pop-up (FL-636)
- The spy report pop-up opens with the same summary rows as the full report (FL-635)
- Hovering a Last hit countdown shows the fleet you sent (FL-637)

## v0.5.182 · Nov 29, 2026

**🐛 Fixes**
- The stray "One click mode" box no longer shows on Fleet Active, Reports and Espionage (GL-492)
- Moon energy is back in its own column after the game added an icon to the energy line (MO-078)
- Phalanx finds a planet by its name, for example "Renitenz", using the game's own search by coordinates (MO-077)

**🎨 Look and feel**
- Page headers on Buildings, Shipyard, Research and moons are a uniform 72px, with the title in the Overview planet-name style (GL-494)

**👑 Leader**
- The Leader page has its own tab bar, so Modules no longer opens on Overview or a mixed view when you come back to the page. Overview is one column of Name, Scope and Bonus tables (GL-493)
- Badges, the HP pill and the header counts open the right Leader tab. The HP pill opens Overview, where Repair is (GL-493)

**🚀 Shipyard**
- The game's "Found: N" search counter is hidden (SH-101)

**⚔ PVP**
- The filters sit in each section's head bar, and typing in them no longer folds the section (FL-628)
- Last hit shows a live countdown when one of your attacks or raids is flying to that planet (FL-629)
- The Dead Space shield icon has its own column next to Planet (FL-631)

**🛰 Fleet**
- Fleet Active has a Refresh button (FL-632)
- Fleet Active's filters sit on the "Uses fleet slots" section head instead of a row above the table (FL-633)
- In Dispatch, fast speeds are green and bold, middle ones are plain, and slow ones are muted grey instead of red (FL-574)
- Opening a Fleet report marks it as read (FL-630)
- Patrol ratings are switched off, so the patrol dialog no longer shows the Capability Readout (FL-627)

## v0.5.181 · Nov 29, 2026

**🐛 Fixes**
- Salvage sends work again. The PVP Pre-position Salvage dialog and the Defense and Offense station Salvage were refused by the game with "Unable to establish a secure connection" (FL-617, GL-491)
- Phalanx finds a planet when you search by its name (MO-070)
- On PVP, you can select and copy a player or planet name without the page redrawing under your mouse (FL-623)

**🏗 Buildings**
- Demolish moves to a Show Demolish checkbox, and the detail page no longer has its own Demolish button (BU-066)
- The queue has no bordered window around it, and its cards span the full width like Transfers (BU-067)

**🔬 Research**
- In the Recycling shop compare, worse effects and "loses" lines are amber instead of red (RE-057)

**🚀 Shipyard**
- The size heads in the ship list have no icon before the yard level, and the game's "Found: N" box sits inside the Shipyard box (SH-097)
- The queue has no bordered window around it, matching Buildings (SH-098)
- A paused queue card shows the game's pause message under the ship name, like a timer, and is the same height as a running card. The full text shows on hover when the card is narrow (SH-099)
- After a cancel, resources and the Fleet on Planet count update without a refresh (SH-100)

**🌙 Moons**
- The moon page uses the shared page header, with the moon's type, size, slots and bonuses on one line under its name (MO-071)
- Show Demolish and Table View sit at the right end of the Buildings heading, and Show Demolish starts off on every visit (MO-072)
- The build banner is one plain row, with no yellow edge or large text (MO-073)
- A building's Hide box saves only when you click it (MO-074)
- Moon building columns have fixed widths, and when every building is hidden the table shows one line saying so (MO-075)
- A moon Dockyard cancel shows the refund and returned ships right away (MO-076)

**⚔ PVP and spy reports**
- The PVP page uses the standard tables: Priority, Enemy colonies and Hidden sections, each with its own filter row, in the standard colours, with full player and planet names on hover (FL-615)
- Clicking a Spy report age opens the report in a pop-up over the page instead of going to Fleet (FL-624)
- In Table View, Delta is the first section of a spy report (FL-614)
- Spy reports open with three summary rows: Scouts to beat, Bulks to collect debris and Bulks to collect resources. On an estimate they're in italic gold (FL-626)

**🛰 Fleet and PVE**
- The patrol Capability Readout shows Escort as its own row, like Cargo and System depletion (FL-613)
- When a patrol rating is unavailable, the readout says why (FL-616)
- The Attack dialog shows the Alcubierre row only once you've researched it (FL-618)
- The game's Pre-position Salvage window gets a green Send button and a white "before" time (FL-619)
- The Attack and Raid dialog no longer has a Speed row (FL-620)
- Debris Trip time includes the time spent collecting: 3 minutes with a Bulk Carrier, otherwise 1 minute (FL-621)
- The "Alliance members can join" hint shows only after you tick Combined Assault (FL-625)

**🧩 Other**
- A read-only check of the send routes, for QA after each release (FL-622)

## v0.5.180 · Nov 28, 2026

**👑 Leader**
- If the script can't tell which Leader tab is open, it now leaves the page as it is instead of switching views (GL-490)

**⚙ Behind the scenes**
- PVE now gets its copy of the game's replies from the shared listener instead of its own fetch and XHR wrappers. Nothing changes on screen (GL-457, second part)

## v0.5.179 · Nov 28, 2026

**🎨 Look and feel**
- Section head text is centred in its band, and the band no longer grows or shifts when you expand or collapse a section (GL-488)

**🚀 Shipyard**
- Queue cards are shorter, with the end time beside the timer (SH-095)
- A paused queue card has no hourglass (SH-096)

**🔬 Research**
- The Table View checkbox sits inside the Research tab's outline (RE-056)

**👑 Leader**
- The page is back to the game's width, and Overview is in two columns: Active Bonuses on the left, Vessel Status and Recent XP on the right (GL-489)
- Scope tags are colour-coded, effect pills wrap instead of being cut off, and module grades read like "Legendary (4)" (GL-489)
- Your first click on Modules no longer lands on Overview, on NF2 and S0 (GL-489)

**🛰 PVE**
- A Capability Readout that opens already filled no longer sticks on "Asking the game…" (FL-612)

## v0.5.178 · Nov 28, 2026

**🎨 Look and feel**
- Section heads in every table sit on a light blue band (GL-487)
- Buildings, Shipyard and Research share one page header: the same size, title font and layout (GL-484)
- Right-aligned columns keep a 12px gap before the next column (SH-093, GL-485)
- Resource headers like Hydrogen and Alloys keep their icon when a search hides every card that uses them (GL-486)
- The purple Inbound box has an even border all around, with no thick left edge or glow (GL-483)

**🏗 Buildings**
- The slots count is plain text under the title and no longer covers the button on the right (BU-065)

**🚀 Shipyard**
- Queue cards sit side by side, with the end time just right of the timer. Only repairs keep their icon, and waiting ships have no hourglass (SH-090)
- The ship list has a "Shipyard" header like Fleet on Planet, Search Ships under it, then a section for each ship size (SH-091)
- Stat icons line up in columns down the table (SH-092)
- Matchups use the S0 23 Nov Max research data (SH-094)

**🔬 Research**
- The header shows only the title and Lab level. The Research tab gets the same outline as Artifacts and Recycling when selected, and the Table View box sits on that tab (RE-053)
- The lab requirement turns gold when this planet's lab is too low (RE-054)
- The Currently Researching card sits above the filter row (RE-055)

## v0.5.177 · Nov 28, 2026

**🎨 Look and feel**
- Tables across the script share one look: 40px rows, no zebra striping, and blue section heads on a grey band. Shipyard keeps its alternating rows (GL-474, GL-482)

**🔬 Research**
- The Research page edits the game's reply through the shared request registry. Nothing changes on screen (GL-461, third part)

**⚙ Behind the scenes**
- Task data listens to game replies through the shared listener instead of its own fetch and XHR wrappers (GL-457, first part)
- The Low Bio warning asks through one shared request gate instead of wrapping fetch and XHR itself. It still asks before the same sends (GL-461, first and second parts)

## v0.5.176 · Nov 28, 2026

**🚀 Shipyard**
- The page title reads "<planet> Shipyard" in large white type (SH-084)
- Each yard's queue is its own section of cards, with the running card in gold. Time left is on the left and the end time on the right. Empty queues are hidden (SH-085)
- Fleet on Planet: Good / Bad against is plain text, Count is right-aligned, and section heads are blue with no ship total (SH-086)
- The game's "Available only" checkbox is gone. The search bar and filter buttons stay (SH-088)
- Repair and Maintain are one click when you can afford them. The script presses the game's own buttons and confirm. If you're short, the game's dialog stays open, and Shift-click always leaves it open (SH-087)
- Ship size heads are blue, and Owned and Crew are right-aligned. The hourglass is gone from Time, and messages like "Moon Dockyard required" sit in one pill across the cost columns (SH-089)

**🏗 Buildings and Research**
- The Buildings and Research titles read "<planet> Buildings" and "<planet> Research" (GL-479)

**👑 Leader**
- The Leader page is redesigned: full width, a slim header with your vessel, status and Perks / Crew / Modules counts, and the tabs on the left. Free-slot counts are gold, and Active Bonuses values are plain text (GL-477)
- The crew table is split into Assigned, Unassigned and Not owned. If an Assign fails, a short line says so on screen (GL-477)

**🌙 Moons**
- The moon Buildings Table View uses the same table as the planet Buildings page (MO-058)

**📋 Menu**
- The left menu reads Buildings, Shipyard, Research in that order (GL-480)

**⚙ Behind the scenes**
- The fleet slots line, the inbound strip, the delivery re-read, Station defense and PVE all read missions through the shared data helper (GL-471, owners 7 to 10)

## v0.5.175 · Nov 28, 2026

**🌌 Galaxy**
- The Galaxy map should feel much faster. The script no longer decodes the game's map replies, and it only looks at the ones it actually uses (GL-475)
- The Filters toolbar and Table view share one pass over the map instead of two each, and they skip work when nothing changed (GA-011)

**👑 Leader**
- The crew table's buttons show what you can do: green Assign, gold Unassign, and grey when the game won't allow a change. They update right away (GL-473)
- Changing one crew row no longer affects another row with the same name. With two or more copies, Assign goes to the exact copy you clicked, and the page reloads to show it (GL-473)
- The table title reads "Crew" and the banner shows only Crew slots. The Sell menu and "Sold only" are gone, and "Hide sold" now reads "Hide sell (N)" (GL-473)

**🏗 Buildings**
- The Resource building with the lowest ROI shows it in a pill (BU-062)

**🔬 Research**
- Short costs and Needs (n) are gold instead of red (RE-052)

**⚙ Behind the scenes**
- The missions check after an expedition launch goes through the shared data helper (GL-471, sixth part)

## v0.5.174 · Nov 28, 2026

**👑 Leader**
- The Crew tab's Table View is now one table with a row for each crew copy. Effects show as pills, and all the filters and a Sell menu sit in one row. The banner holds slots, marked and hiring points, plus Table View. The right panel is hidden, and the Sell box marks that exact copy for Transfer to the Guild (GL-473)

**🏗 Buildings**
- Every section header uses the Resource blue. Hidden stays grey (BU-060)
- Lines inside the table are lighter, and the last row of a section has no bottom line (BU-061)
- "Unhide all" shows only while the Hidden section is open (BU-063)

**⚙ Behind the scenes**
- Gather Fleets reads docked ships and missions through the shared data helper. It still waits its usual second between reads, so it's never faster than before (GL-471, fifth part)

## v0.5.173 · Nov 27, 2026

**⚙ Behind the scenes**
- After Call Ships, moon Evacuate and Outposts Collect, the script reads your fleets back through the shared data helper, so each send triggers only one refresh (GL-471, fourth part)

## v0.5.172 · Nov 27, 2026

**🏗 Buildings**
- The Buildings banner shows only the Slots chip. It turns gold when the slots are full, and "one slot left" shows as plain text with a faint gold border (BU-057, BU-058)
- Energy use and short costs are gold instead of red. Cancel, Demolish and ROI stay red (BU-057)
- The queue bar no longer shows its "Construction Queue" title or the "Queue n/n" badge (BU-059)

**⚙ Behind the scenes**
- Spy launches, Recall in Espionage and the Targets page read through the shared data helper, with the same number of reads as before (GL-471, third part)

## v0.5.171 · Nov 27, 2026

**🏗 Buildings**
- The Table View box sits in the Buildings tab bar, and the queue section's subtitle is gone, so the list starts higher on the page (BU-056)

**⚙ Behind the scenes**
- Evacuate, Recall and Transfer read your fleets back through the shared data helper after a send, so each send triggers only one refresh (GL-471, second part)

## v0.5.170 · Nov 27, 2026

**🏗 Buildings**
- The Max Level pill is grey, and a queued row's Time shows the game's build time for the next level. It reads "Waiting" only when that time isn't known (BU-054)
- The Shield Generator row's Effect shows how much shield HP and regen the upgrade adds (BU-055)

**⚙ Behind the scenes**
- A shared helper for reading game data, so features can share one read instead of each making their own (GL-459)
- The fleet dialog's attack check and the re-reads after a launch use that helper (GL-471, first part)

**🐞 Fixes**
- Command Center remembers your last tab again when you open it from the menu (EM-062)
- The hidden copy of the Patrol form no longer plays click sounds while you make selections (FL-611)
- The storage report no longer lists table settings as unknown keys (GL-472)

## v0.5.169 · Nov 27, 2026

**🏗 Buildings**
- Buildings rows have more room and separator lines. A queued row's Time reads "Waiting", resource numbers line up, and every status pill is full width (BU-053)

**🎨 Look**
- Warning buttons and highlights are gold instead of light orange everywhere: Bring missing resources, Pause, the attack bar, "Launch anyway" and the short ship box (GL-469)

**⚙ Behind the scenes**
- Browser storage now has one home and a list of every key the script saves (GL-441)
- The game-answer cache is no longer saved again in full on every change, which cuts storage writes (GL-460)

**🐞 Fixes**
- On NF2, building energy shows in the Energy column again instead of Effect, along with the RSS per energy hover and the cheapest-energy highlight (BU-052)

## v0.5.168 · Nov 27, 2026

**🏗 Buildings**
- The Buildings table has its own look: no stripes, no tint on rows that are building or queued, and the Building / Queued pill spans all five resource columns (BU-051)

**⚙ Behind the scenes**
- A new build check keeps every game read, timer and storage write going through one shared place, so new features can't add hidden background work (GL-467)
- The rules for what the script keeps in memory are written down in one place (GL-458), and the list of the script's timers is now generated from the code (GL-345)

**🐞 Fixes**
- The Buildings Energy column, its RSS per energy hover and the cheapest-energy highlight work again after the 26 Nov game update (BU-050)
- The memory clean-up's console message now says it removed our own sim results, not the game's (GL-466)

## v0.5.167 · Nov 27, 2026

**⚙ Speed and memory**
- The script keeps at most 300 saved game answers in memory, so a game tab left open all day no longer grows to gigabytes. Each planet's latest snapshot is always kept (GL-452)
- Once per version, the script clears the leftover results of our own combat-sim runs from browser storage, about 500 KB (GL-452)

**⛏ Mining and PVE**
- The hidden copy of the Patrol form behind the Salvage Patrol readout now closes within a second of the dialog closing. There's never more than one, and one left idle for 3 minutes closes itself (FL-610)

**🐞 Fixes**
- The Buildings table shows Building or Queued again instead of an empty pill, after the 26 Nov game update (BU-049)

## v0.5.166 · Nov 27, 2026

**⛏ Mining and PVE**
- The Salvage Patrol readout now uses the game's own ratings for Cargo and escort, worked out by a hidden copy of the game's Patrol form. If the game can't rate the fleet, the readout says "Rating unavailable" instead of guessing (FL-608)

## v0.5.165 · Nov 27, 2026

**🏠 Command Center**
- Command Center's own tabs (To Do, Resources, Buildings and Research) are back. They went missing when the 26 Nov game update added an icon to each tab (EM-061)

**🛒 Market**
- On a hub card that lists no resources, the game's Pickup button is hidden, since there is nothing to pick up (GL-449)

## v0.5.164 · Nov 26, 2026

**🏠 Command Center**
- In the Fleet Matrix, clicking a planet's Planetary or Orbital queue cell opens that planet's Shipyard (EM-060)

**🐞 Fixes**
- Fleet on Planet shows Maintain for Mining Vessels again. The game now labels that button "Repair", so we tell them apart by type instead (SH-083)

## v0.5.163 · Nov 26, 2026

**🎨 Left menu and images**
- The left menu shows its old line icons again on all 20 entries, in place of the new pictures from the 26 Nov game update. Badges are unchanged (GL-446)
- The game's new artifact pictures are hidden everywhere, and the cards close up to their text (GL-447)

**🛰 Fleet**
- The Spy dialog has a Gateway box, unticked each time it opens (FL-607)
- The old attack dialog is gone; Attack always opens the shared dialog (FL-440)

**🐞 Fixes after the 26 Nov game update**
- Shipyard: hiding ships and the in-queue chips, the fleet stat columns and the Buildings slots chip work again (SH-080)
- Shipyard Table View finds HP, Attack and Speed again, so Speed sorts. The Shield column is now HP, since the game no longer has a separate shield stat (SH-081)
- Fleet on Planet shows the Repair button again (SH-082)

## v0.5.162 · Nov 26, 2026

**🐞 Fixes**
- A moon's Overflow tooltip uses the moon's real storage for Ore, Silicates, Hydrogen and Alloys. Only rare resources use the rare cap (GL-440)
- Fleet > Mining on S0 no longer sticks on "Loading your planets and the map…". The map read gets 60 seconds and one retry, a failure shows an error, and Refresh tries again (FL-589)

**🧩 Other**
- Capitals are always left out of Defend and Reinforce, now that the game refuses capitals at stations (GL-341)

## v0.5.161 · Nov 25, 2026

**🐞 Fixes**
- S0 no longer shows "Browser storage full" when the Espionage colony index is too big to save. The index stays in memory instead, and other saved data is left alone (GL-437)
- Wandering Trader compares every module with what you have equipped, including modules whose card wording differs from the game's own label (RE-051)

## v0.5.160 · Nov 25, 2026

**✨ New**
- Wandering Trader > Modules has a roomier layout (RE-050)
- Mining resource pills use stronger colours (FL-588)

**🐞 Fixes**
- Browser storage no longer fills up on S0. When storage is nearly full at load, the script clears caches it can rebuild from the game, largest first (GL-436)
- Wandering Trader shows Equipped once instead of three times (RE-050)

## v0.5.159 · Nov 24, 2026

**✨ New**
- Market now sits right under Messages in the left menu (GL-417)
- Command Center > Fleet: a "Highlight under N h" box sets the warning threshold, the Command Vessel box is hidden, and a ★ marks the leader's planet (EM-048, EM-049, EM-050)
- Gather Fleets lists moons in their own collapsible Moons section (SH-079)
- Wandering Trader > Modules: a sticky Equipped column and a slot label on each card, with no hover popup (RE-047, RE-048)
- Mining resource pills each get their own colour, plus a 16x chip (FL-573, FL-575)
- Genesis Bases: Tunnels column widened, and sectors show short names such as G17, with the full name on hover (FL-568, GL-411)

**🐞 Fixes**
- Bring missing resources, then picking a hub, fills only the missing resources in Market's Pickup, never every resource (GL-435)

## v0.5.158 · Nov 24, 2026

**✨ New**
- Genesis Scout is one click: it sends 1 Probe, or 1 Spy Probe if you have no Probes (FL-566)
- Genesis tab drops Scouted rows and adds a Garrison counter pill and an "RSS lost / dmg" column (FL-567, FL-585, FL-587)
- The Mining table hides belts that an outpost is on or relocating to (FL-576)
- Moon Effect shows the next level's production gain, with the total on hover (MO-069)
- Command Center's Fleet matrix turns orange when a Planetary or Orbital queue has under 8 hours left (EM-047)
- Gather Fleets leaves damaged ships at home and adds a Gate checkbox (SH-078, SH-077)
- "Use Galactic Highway" now reads "Gateway" in the fleet dialogs, Salvage, Make route and Gather Fleets (GL-434)

**🐞 Fixes**
- Genesis system messages are quiet: no ding, no badge (GL-413)
- Genesis attacks show as PVE in Fleet > Active (FL-569)
- Research stays condensed on the Artifacts and Recycling tabs (RE-049)
- Bring Resources leaves enough hydrogen for fuel (FL-586)
- The Bulk Carriers need fills in on Resources while Evacuate refreshes (FL-571)

**🔧 Under the hood**
- One shared planet zone read for Moons, Fleet, Attack, Salvage and Targets (GL-381)

## v0.5.157 · Nov 24, 2026

**✨ Moons and Outposts**
- Phalanx results, Moon Thresholds and the Relocate belt list now use the standard sortable tables (MO-056, MO-057, OU-016)
- Moon Bring uses the same amber as the rest of the script (MO-064)

**🐞 Fixes**
- The moon pill now refreshes right after you Hide a moon (MO-065)

**🔧 Under the hood**
- Retired 14 old feature switches for badges and quiet messages; behaviour is unchanged (GL-378, GL-424)
- One shared list of finished mission statuses for badges (FL-509)
- One shared planet zone read, now used by Moons; other areas move over next (GL-381, in progress)
- Removed the old Research click watcher; the Research badge already clears on the action itself (RE-045)

## v0.5.156 · Nov 23, 2026

**🚀 Performance**
- Galaxy no longer stutters: very big tables draw only the rows on screen, and Galaxy remembers rows that haven't changed (GL-416, GA-010)

## v0.5.155 · Nov 22, 2026

**🚀 Performance**
- Big tables no longer freeze while they redraw: a 2,000-row table now redraws in a blink instead of about 27 seconds, and the Galaxy table finishes loading (GL-410)

**🪐 Planets**
- Recycling compare shows the cost difference with the right sign and colour (RE-046)

## v0.5.154 · Nov 22, 2026

**🪐 Planets**
- Buildings: hovering a short cost shows exactly what is missing (BU-048)

## v0.5.153 · Nov 22, 2026

**🛰 Fleet**
- The send dialog reads the source planet's fleet fresh, so it no longer says "0 of N needed" when ships are there (GL-408)

**⚙️ Other**
- The attack line counts only working ships; damaged ships in Repair or Maintain don't count (GL-409)

## v0.5.152 · Nov 22, 2026

**🛰 Fleet**
- Surveys: the "Oldest available anomaly" pill is hidden, and Delete is a red trash icon (FL-564, FL-565)
- Bulk need no longer misses a fleet read that finishes just as it checks (FL-563)

**🪐 Planets**
- Gather Fleets: a box frames the ship count cells (SH-076)

**⚙️ Other**
- The attack line ignores a leader vessel that is refitting or repairing (GL-405)
- The "Trader: summon ready" badge clears right after you summon, and artifact or research changes update their badges at once (GL-406, GL-407)

## v0.5.151 · Nov 22, 2026

**🛰 Fleet**
- Genesis tab tidied: the header sits on one row, with Active and Reports section heads (FL-551, FL-552)
- Genesis: Simulate works again, finished Core runs show in Reports, and a base's Scouted reports hide once it has a Victory (FL-554, FL-560, FL-555)
- Launch dialogs show an orange countdown bar when one of your attacks is heading to the same target (FL-561)
- Spy reports group ships by class and show a Resources total (FL-562)
- The PVP Spy button works again (FL-558)
- On S0, the Table View box shows even without a supply panel (FL-559)

**🪐 Planets**
- Weapon and armor types are plain text again, with no colours (GL-403)
- Fleet on Planet's weapon and armor fixed, and table chevrons stay quiet (SH-075)

**🌙 Moons**
- A phalanx scan that finds nothing now says so (MO-068)

## v0.5.150 · Nov 22, 2026

**🚑 Hotfix**
- Shipyard and other table pages no longer stutter: the weapon and armor pills stopped rewriting a shared stylesheet many times a second (GL-402)

**🛰 Fleet**
- PVP Attack: a Raid needs only Assault Shuttles, and opening Attack from a PVP row no longer fills cargo ships (FL-549, FL-550)
- PVP target table uses the standard fonts (FL-556)
- Genesis tab badge counts new reports, the same as the menu (FL-557)

**🪐 Planets**
- Bulk need retries a failed fuel estimate and explains on hover when it can't (FL-548)

## v0.5.149 · Nov 21, 2026

**🛰 Fleet**
- Stations: Make route checks the game first, so no more duplicate routes; default amounts are 24,000 with Options to change them; distance colours from green (near) to red (far) (FL-536, FL-541, FL-537)
- Genesis: Battle report on a deleted report shows a message instead of a dead page, and those buttons turn grey; new Damaged column; Mass line in the attack dialog (FL-539, FL-540, FL-543, FL-544)
- The game's hidden error box no longer shows a red bar on Fleet tabs (FL-538)
- Dispatch speed colours work again (FL-542)
- Launch dialogs show one focus highlight instead of two (FL-545)
- PVP targets: Player, Alliance, Military, Planet first; the Spy report link works while spies are in flight (FL-546, FL-547)

**⚙️ Other**
- Smaller caches, so browser storage stays well under the limit (GL-401)

## v0.5.148 · Nov 21, 2026

**🛰 Fleet**
- New Genesis tab: base tables, unread report count in the menu, an attack dialog, and Scout and Simulate buttons (FL-529, FL-530, FL-531, FL-532)
- "Genesis base taken" and "Genesis base found" messages are quiet (FL-533, FL-534)
- Debris To collect shows estimated Phase and Trip times (FL-535)

**🪐 Planets**
- Resources tab: numbers shown in full and right-aligned, with a Bulk need figure (EM-045, EM-046)
- Recycling compare popover (RE-044)
- Weapon and armor types show as coloured pills (GL-398)

**⚙️ Other**
- When browser storage is full, Nexus Legacy clears its own rebuildable caches and keeps saving, and shows a notice if it still can't (GL-399)
- Sorting a table keeps your earlier sorts as tiebreakers (GL-400)
- XP tip reads "Resets at 00:00 UTC" (GL-397)

## v0.5.147 · Nov 21, 2026

**🛡 Station Operations**
- Defense tables use the shared table: sections sort and remember their state, one text button per row plus Scan, Salvage and Remove as icons in fixed slots, and planet names link to the planet (GL-352, GL-392, GL-393, GL-396, FL-490)

**🪐 Planets**
- Overview: after an Evacuate, the button becomes a red "Recall" showing time flown; two clicks recall the fleet (OV-024)
- Fleet on Planet: the two row buttons are stacked (FL-526)
- Research cost cells are no longer cut off (RE-043)
- Resources tab: Total column and Bulk subtotals removed, overflow fixed (EM-044)

**🛰 Fleet**
- Fleets Available slot count updates the moment a fleet launches or lands (GL-394, GL-395)
- Debris Phase and Trip time fill straight away instead of showing "—" for 20 to 30 seconds (FL-524)
- Bio picklist rows are tinted (FL-525)
- Reports Time and Transfer Routes columns fit the page (FL-527, FL-528)

## v0.5.146 · Nov 21, 2026

**📊 Resources**
- Resources tab: Subtotal rows on a grey fill (EM-041), a Total column that adds each row's resources, rare included (EM-042), and a Bulk Carriers column with have / need per planet (EM-043)

**🛰 Fleet dialogs**
- No layout shift: while fuel and travel recalculate, the last values stay on screen dimmed, and lines keep their space so the Launch button doesn't move (FL-523)
- Carrier hangars hold 15 + Carrier Operations level fighters, not 16 + level (FL-522)

**🔧 Fixes**
- Fleet on Planet sections collapse again (SH-074)
- The Fleet Slots pill text is centred in its fixed width (GL-390)

## v0.5.145 · Nov 20, 2026

**🪐 Planets**
- Overview Evacuate lines show what you have against what you need ("Cargo 1.3M / 1.21M"), with exact values on hover (FL-521)
- Outpost detail header buttons have solid backgrounds, so the image behind them no longer shows through (OU-017)

**🛰 Fleet**
- Routes buttons on Transfer and Stations: Edit green, Pause blue, Resume orange, Delete red (FL-520)

## v0.5.144 · Nov 20, 2026

**🛰 Fleet dialogs**
- The short-ship Launch box no longer has a double outline: its own border turns light orange and the number bold orange (FL-519)

## v0.5.143 · Nov 20, 2026

**🔧 Hotfix**
- The Shipyard build list, Buildings and moon Buildings grids and Fleet on Planet now have the solid table background too, not a see-through one (GL-389)

## v0.5.142 · Nov 20, 2026

**🕒 Times**
- One time format everywhere: "45s" under a minute, "4m 32s", "24h 09m", "13d 16h" from 25 hours, and days only past 10 days ("13d"); "time since" reads "3h 12m ago" (GL-385)
- The Fleet Slots countdown in the top bar has a fixed width, so the pills beside it no longer shift every second; its hover shows UTC (GL-387)

**🎨 Look**
- Every table gets the same solid background as Fleet on Planet (GL-388)
- The HP pill in the top bar opens the Leader screen for repairs (GL-386)

**🛰 Fleet dialogs**
- A ship whose template asks for more than the planet has gets its Launch box outlined in light orange (FL-518)

## v0.5.141 · Nov 20, 2026

**🎨 Button colours**
- One outlined look for every coloured button: green for positive, red for negative, blue for neutral, light orange for a limit or warning, and purple for rare uses. Unavailable buttons are grey, like Research's "Lab busy" (GL-383, GL-384)
- Build buttons on Shipyard, Research and moons match the Buildings build button (GL-382)
- Shipyard: Queue Full is grey, Max and All blue, Repair green and Maintain blue (SH-072, SH-073); Reports and Espionage Save is blue (FL-512); Routes: Delete red, Edit blue, Pause orange (FL-513); Market: Deliver green, Pickup blue, Rare deliver purple (GL-384)
- Zone pills in the tables use the new colours (GL-380)

**🛰 Fleet dialogs**
- Launch sound and Trip Time in every launch dialog (FL-510, FL-511)
- Ships with template 0 fold under "N more ships" (FL-515)
- A launch that needs a confirm turns the button into an orange "Launch anyway" instead of opening a box (FL-516)
- Every Collect dialog (Debris and Send more, battle freight, station Collect) has the Transport type row and Fit transports to cargo (FL-517)

**⛏ Mining and PVE**
- Send dig from Ruins (FL-434)
- The old PVE and Mining dialogs are gone (FL-442)

**🪐 Planets**
- Buildings Effect column: one pill per effect with an icon, red when it uses a resource, blue when it adds (BU-047)
- With Show Demolish on, Demolish takes the far-right button column on Buildings and moon Buildings (BU-046, MO-067)
- Fleet > Transfer hides an outpost's hydrogen Supply row while it's relocating (FL-514)

## v0.5.140 · Nov 20, 2026

**🎨 Look**
- Amber Bring buttons toned down: a dark translucent amber instead of a bright fill (GL-376)

**⛏ Mining and PVE**
- Expedition and raid loss notes show ship names instead of ids like "#4" (FL-505)
- The Salvage Patrol bands read pauses and backs off when the game says "too many requests" (FL-458)

**🔧 Under the hood**
- One shared attribute helper replaces 9 copies, no visible change (GL-347)

## v0.5.139 · Nov 20, 2026

**🔊 Sound**
- One click sound per click: buttons that hand your click on to the game's own button no longer click twice (GL-375)

**🛰 Fleet dialogs**
- Launch summaries show Travel "time (arrival UTC)" and, for return trips, Trip Time "time (home UTC)", bold blue; estimates in italic (FL-504)
- Mining launch notes: no trip breakdown; Worst loss and Last raid on their own lines (FL-503)

**⛏ Mining and PVE**
- The 1x/2x/4x/8x multiplier is remembered per resource (FL-502)
- PVE pill digits are centred (FL-499)

**🎨 Tables**
- System cells show a zone pill across PVP, Galaxy, PVE and Stations tables (GL-373, FL-496, FL-497, FL-498)
- Unread reports use the standard unread row (GL-372, FL-494, FL-495)

**⚔️ PVP**
- PVP Targets: Player first, and a new Closest column (FL-500)
- Quick Spy: Spy and Stealth en route pills in yellow (FL-501)

## v0.5.138 · Nov 20, 2026

**⚡ Energy**
- Buildings and moon Buildings Table View: energy is green or red by sign, and the cheapest energy building gets a green pill with an "N RSS per energy" hover (BU-045, MO-063)

**🎨 Look**
- Bring (missing resources) buttons are amber on Buildings, Research, Shipyard and moon Buildings (GL-369, GL-370, MO-062)
- The banner Hide ▾ button is the standard small button and stays inside the banner (GL-371)

**🪐 Planets**
- Shipyard build list Time without the clock, at 14px (SH-069); ship names 14px bold white (SH-070); locked rows fixed (SH-071)
- Research Fragments column and picker smaller (RE-042)

## v0.5.137 · Nov 20, 2026

**🔧 Hotfix**
- Buildings table no longer jumps and redraws on load; the Table View checkbox stays put (BU-042)

**🎨 Look**
- Emphasis is colour and weight, never a bigger size: launch dialog Travel and Hydrogen, the Fleet Slots strip and the moon queue banner keep the text size around them, still bold; the PVE Fleet Slots line and Launch button too (FL-492, GL-364, GL-365, FL-493)
- Season colour presets: game default plus Navy, Crimson, Forest, Royal Purple and Amber; Custom still works (GL-366)

**🪐 Planets**
- Fleet on Planet Ship column drops "N dmg"; the count stays on the Repair / Maintain button (SH-067)
- Research table: branch square and Effects pills styled again, no background bleed under the last row (RE-039, RE-040, RE-041); ROI values keep the text size around them

**📊 Tables**
- Tables use 14px text and 12.8px headers, Fleet > Active details and the Shipyard and Buildings grids included (GL-367, SH-068)
- After a click the clicked row stays in place and the table doesn't jump for 2 seconds (GL-368); Buildings Building and Queued rows are highlighted again (BU-043)

## v0.5.136 · Nov 20, 2026

**🔗 Planet links**
- Your planet names open that planet's Overview, your moons open the moon's Overview, and another player's planet opens Galaxy at its system: in the Fleet tables, Transfer, Unsupplied, Stations, Mining and PVE lists, Reports, Espionage, Galaxy, the Combat Simulator note, Command Center, launch dialogs and attack targets (GL-358, FL-485, FL-486, FL-487, FL-488, FL-489, EM-040, GL-360)

**🎨 Look**
- Table sections get even spacing: 20px above, 10px below (GL-359)
- Richness pill is easier to read: lighter fills, dark bold text (FL-491)
- Hovers can show bold names (GL-362); shared table extras: an indigo pill, your own rows tinted, a little more room in action columns (GL-363)

**🪐 Planets**
- Fleet on Planet: Repair (N) / Maintain (N) and "N dmg" are back (SH-064); Good / Bad against show whole names that fit, then +N, full list on hover with bold names (SH-065); Built at moves to the end (SH-066)

## v0.5.135 · Nov 19, 2026

**🎨 Tables**
- Most tables now use our shared table look: Fleet Active, Stations, Transfer, Unsupplied, the PVP tabs, Pirates reports, Debris, Wormholes, Pirates/Surveys/Debris, Mining, Survey and Ruins, Galaxy, Research, Buildings, Command Center Resources, Moon Scans and Market Open Orders (FL-466, FL-467, FL-468, FL-469, FL-470, FL-471, FL-472, FL-473, FL-474, FL-475, FL-476, FL-477, FL-478, GA-009, RE-038, BU-040, EM-038, GL-354, GL-353)
- Style check for new tables (GL-351)

**🛰 Fleet dialogs**
- Fill cargo button on Fleet > Dispatch: fills by RSS weight, highest first, and Hydrogen keeps the trip's fuel (FL-482)
- One launch sound per launch, no double sound on moon deliveries (FL-483)
- Salvage Patrol Route target sits under Source and hides for Planet and System (FL-480, FL-484)

**🛡 Banner and Inbound**
- Leader HP bubble when the command vessel is damaged: yellow under 50%, red under 25% (GL-356)
- Inbound fleets shows a red Overflow row for anything that would go over storage (GL-357)

**🪐 Planets**
- Fleet on Planet Good / Bad against shows the top 3, the rest on hover (SH-062); Repair (n) and Maintain (n) (SH-060, SH-061); Crushes bold again (SH-063)
- Buildings Table View drops the "ROI " label (BU-041)
- One shipyard listener, no visible change (SH-052)

**🌙 Moons**
- Moon Buildings Table View: no clock in Time (MO-059); Effect energy shows the next level's change (MO-060)

**🔔 Badges**
- Badges clear the moment you act; the Patrol slot badge follows the game's capacity (GL-355, FL-479, FL-481)

## v0.5.134 · Nov 19, 2026

**🪐 Planets**
- Fleet on Planet is our own table: names white and bold, damaged ships "N dmg" in amber, Count blue, Built at bubbles, no column dividers; the new shared table renderer behind it (SH-057, GL-348, GL-349, SH-056); its extra cells only in Table View (SH-051)
- Research Table View column reads "Lab · Lv" (RE-037)
- Building ROI and energy cost read one shared RSS weight lookup, no visible change (BU-039)

**🛰 Fleet dialogs**
- Travel and Hydrogen cost stand out in bold blue in every launch summary (FL-459)
- The Galactic Highway box remembers your last launch for each dialog, Stations Make route included; Cancel saves nothing (FL-462)
- Active Table View: Send Defense is blue, only Recall stays red (FL-464)

**⛏ Mining and PVE**
- Salvage Patrol coverage matches the game: Planet ×1, System ×2, Route ×2 with a Route target (FL-463)
- Genesis bases are recorded (FL-465)

**🔔 Badges**
- An attacked Genesis base leaves the Fleet badge and Genesis tab badge (FL-460); the Expedition slot badge clears at launch (FL-461)

**📊 Market and Empire**
- Hub Inventory hides resources with 0 (GL-350)
- Empire Resources totals in neutral colours, Total set apart (EM-037)

## v0.5.133 · Nov 19, 2026

**🛰 Fleet dialogs**
- Galactic Highway checkbox (unchecked by default) on every launch that the game lets use it: deliveries, Evacuate, Move out / Supply, moon sends, Mining, station and debris collects, attacks (FL-457)
- Launch dialogs open at once with "Loading…", and closing while loading cancels (FL-456)
- PVP attack dialog runs on the shared launch dialog; the old one stays behind a switch for a week (FL-439)
- Every click shows something: Expeditions and Patrol Launch buttons keep working through refreshes, "Still loading planets…" instead of nothing (FL-456)

**🪐 Planets**
- Fleet on Planet columns, with ship-vs-ship matchups from Fleet Simulation and a flat Table View (SH-047, SH-048, SH-049, SH-050)

**⛏ Mining and PVE**
- Salvage Patrol capability readout (FL-455)
- Stations cleanup in Transfer, PVE and Stations, no visible change (FL-443, FL-444, FL-446, FL-447, FL-448)

**🌙 Moons**
- Moon Evacuate and Call Ships keep capitals out of Sentinel space, like the other launches (MO-055)

**🔔 Messages and under the hood**
- Unread badges on the Messages page Players and System sub-tabs (GL-343)
- S0: requests we cancel are no longer logged, slow reads log as "timeout" (GL-344)
- New style rule: buttons built inside HTML strings are flagged (FL-456)

## v0.5.132 · Nov 18, 2026

**🛰 Fleet dialogs**
- Patrol config dialog: template ships move up out of the folded list, no resizing or bouncing after Launch, template dialogs use the wide size (FL-436, FL-437)
- Cancel, × and Esc always close a launch dialog, and a second open no longer stacks a dialog (FL-452)
- Every dialog section folds, with a grey bar behind each heading (FL-453)
- Number boxes at the dialog text size, no sideways scroll (FL-454)

**⛏ Mining and PVE**
- A fleet slot failure no longer hides the belt (FL-438)
- Expedition dialog closes after the second launch (FL-451)

**🔔 Badges**
- Fleet menu badge adds the game's Genesis and Xenoarchaeology tab badges, with hover lines and tab clicks (FL-450)

**🛡 Station Operations**
- Defense2 notes match the Scouts needed math; unknown enemy ship types show Scouts needed in italics with a hover naming them; our defenders valued the same way (GL-337, GL-338, GL-339)
- One shared capitals list for Defense2, launch dialogs and the Fleet tables (GL-340)

**🚚 Transfer and Stations**
- Transfer pause state has one home, shared with Stations (FL-445, FL-449)

**🪐 Planets**
- All button shows only "n/m" while loading (SH-046)

**🔧 Under the hood**
- ESLint cleanup in Core's files (GL-335, part)

## v0.5.131 · Nov 18, 2026

**⛏ Mining and PVE**
- PVE launches (Investigate, Pirates, Wormholes, Collect, Survey Ruins, Expeditions, Salvage Patrol) and Mining now use the shared fleet dialog (FL-427, FL-428), with the human check on every PVE launch (FL-419)
- Salvage Patrol shows Escort, Cargo band and System Depletion for the chosen duration (FL-417)
- Survey Ruins times and cooldowns come from the game (2h / 24h) (FL-420); a "Dig sites:" line under Ruins (FL-421)
- Expeditions line shows an open Genesis signal or run (FL-422)
- Salvage Patrol and Ruin Survey outcomes are recorded (FL-432, FL-433)

**🛰 Fleet**
- Active table keeps its scroll position on Recall and refresh (FL-435)
- Gather Fleets Transfer checks you're still on the same planet before sending (SH-045)

**⚔️ PVP and Overview**
- Scouts to beat on Foreign Fleets rows and in the attack banner, matching each other (OV-022, GL-336)

**🛡 Station Operations and times**
- Station Operations times, idle-yard "Hidden until" and the banner "Resets at" are in UTC (GL-321, GL-322, GL-334)

**🎨 Look**
- Market Open Orders on the standard table look (GL-323); new shared input and section standard (GL-324, GL-325, GL-326, GL-327)
- Tables with a few clickable headers still sort their other columns (EM-036)
- Shared colour variables for the STYLE colours, and a style check that flags new raw colour codes (GL-093); table check at real screen widths (GL-179)

**🔧 Under the hood**
- Build runs an ESLint check, warnings only (GL-094); escaping audit found nothing unescaped (GL-092)
- Message quiet uses the shared game socket feed (GL-310)
- Tracker sweep (GL-083) and a test update (RE-035)

## v0.5.130 · Nov 18, 2026

**🛰 Fleet**
- Evacuate leaves capital ships home for Sentinel targets and warns you (FL-413); launch dialogs show a red line and keep Launch off when capitals are picked for a ruled target (FL-415)
- Every launch dialog (Transfer, Moons, Outposts, Evacuate, Defense2, Quick Spy, delivery) has the standard summary rows and a Launch button (FL-429)
- New Xenoarchaeology tab right of Ruins (FL-424) and Genesis tab after Expeditions, with tabs sized to their text (FL-425)
- Transfer routes have Pause / Resume (FL-426); Active looks right again after being away (FL-431)
- Shared cargo rule everywhere, so transport shuttles get their cargo bonus (GL-328)

**⛏ Mining and PVE**
- Expeditions line updates as soon as you launch; the dialog stays open while a slot is free (FL-423)
- Hacker Ships in the Salvage Patrol dialog (FL-416)

**⚔️ PVP and Intel**
- A sleep-shield refusal from any launch fills in the target's Shield end (FL-406)
- Attack line adds the planet's order reserves (GL-332); spy reports count order goods (FL-414)
- Combat Simulator: ships available, Max and Clear per side (OV-021)
- Cleanup: old switches and guesses removed, report helpers in their own module (FL-407, FL-408, FL-409, GL-329)

**🛡 Station Operations**
- From 24 Nov, Defend and Reinforce leave out Dreadnought, Titan and Arc Titan (GL-331)

**🌙 Moons and look**
- Moon Power box text in the normal font (MO-054); one shared "launched" signal for sounds and refreshes (GL-333)

## v0.5.129 · Nov 17, 2026

**🌙 Moons**
- Every moon send (Evacuate, Collect, Call Ships) takes exactly the fuel it needs, with no extra margin; "left behind" no longer counts the fuel (MO-053, FL-410)
- Overview shows how much Evacuate can carry (OV-020)

**🏛 Ruins**
- Fleet > Ruins lists colonized Ancient moons (FL-411)

**⛏ Mining**
- When the game asks for its verification puzzle on a Mine launch, our dialog opens the game's own puzzle; you solve it and the launch is sent (FL-412, GL-330)

## v0.5.128 · Nov 17, 2026

**⛏ Mining**
- Excavator mode on Fleet > Mining: send Excavators on their own at their own mining rate, left of One click mode (FL-404)
- A mining belt the game refuses is hidden for 10 minutes instead of failing again (FL-405)
- Refused launches now show the game's real reason instead of a bare 409 (GL-320)

**🏠 Command Center**
- The Fleet tab always lists every planet (EM-035); its input boxes follow the standard look

**🏆 Rankings**
- Inactive players are flagged (GL-319)

## v0.5.127 · Nov 16, 2026

**⚔️ PVP and Intel**
- A launch refused by a sleep shield fills in the target's Shield end on its own (FL-399)
- Spy report Hide works together with PVP Hide (FL-400); Transports show next to Bulks on spy reports (FL-401)
- Fleet Reports show a "Shielded" result (FL-402)
- Scouts counts use the new scout math: spy report defenses count, civil ships are left out of % destroyed, and saved counts refresh once (FL-403)

**🧮 Scout math**
- Scouts per ship now aim for the 5% loss line, with civil ships and defenses per level, and Interceptors capped at the loss plateau (GL-317)
- Defense2 and Offense2 Scouts needed come from the same shared math (GL-318)

**🛰 Fleet dialogs**
- Attack and salvage ship-count boxes are styled again after v0.5.126 (FL-398)

**📊 Look and feel**
- One standard look for every input box (GL-316)
- Table colours restored: Stations Capacity yellow and red, Command Center Total header (GL-315)

## v0.5.126 · Nov 15, 2026

**🛒 Market**
- New Open Orders tab right of Order Book: every player's open orders on every hub in one read, with Value %, sort, filters, your own orders highlighted, and Buy now into the Order Book (GL-308)
- Market Value and building ROI use the RSS weights from the shared sheet (GL-307, GL-309)

**🚀 Fleets Available**
- One shared fleet-slot count from the game's live feed, used by the top bar, the menu, Gather Fleets, PVE and Send (GL-304, GL-305, GL-306, FL-383)
- Fleet > Active shows a row right after your own launch (FL-396)

**⚔️ PVP and Intel**
- Spy report link opens the report (FL-387); Hide for 5 and 7 days (FL-388); "Enemy colonies" heading (FL-389); the game's inactive marker on every row (FL-397)
- Attack dialog fills in Scouts and Bulk Carriers from PVP (FL-392); spy reports show the Bulks needed to collect debris (FL-391); spy report rows follow the game's redrawn cards (FL-390)
- Per-resource report tops (FL-378); Pacific/local dates in hovers now UTC (GL-301)

**🛰 Fleet dialogs**
- Ship boxes start blank with commas as you type, ship rows show modified speed, Arrives shows the time only (FL-393, FL-394, FL-395)
- "No ships on this planet" line is red and shown in full (FL-384)
- Dispatch Mission Briefing panel (FL-379); no notice after a route delete (FL-385)

**🕒 Times in UTC**
- Clocks everywhere read "HH:MM UTC" (GL-300, GL-302, GL-303, FL-380, FL-381, FL-382, MO-049)

**🌙 Moons and Outposts**
- Moon tab no longer snaps back after you click (MO-048); Energy shown as its own cause (MO-046); best resource building to upgrade (MO-047)
- Jump Gate Select All in a single click (MO-051); outposts already relocating drop out of the list (OU-015)

**🪐 Planets and tables**
- Moon Power number box, Fleet on Planet outlines and Repair alignment, Shipyard Crew divider (MO-050, SH-041, SH-042, SH-043)
- Even section spacing on every page and a teal Combat Ships heading in Shipyard

**🌐 S0 server**
- Features work on S0 when the game's transport layer is off (GL-311, FL-386, GL-312)

## v0.5.125 · Nov 15, 2026

**⚔️ PVP**
- PVP has its own address (/fleet?nl=pvp): Back, Forward and reload work, Ctrl-click opens it in a new tab (GL-296)
- Badge clicks close PVP and go where the badge points (GL-297)
- Attack dialog follows the dialog standard (FL-376); fleet speeds listed 100% down to 10% (FL-377)

**🛰 Fleet**
- Pirates and Surveys: empty report boxes are hidden (FL-375)

**🪐 Planets**
- Shipyard ship list is a plain table with fixed columns; rare costs from 1,000 in short form (SH-040)
- Buildings: a building underway no longer shows its time twice (GL-298)

**📊 Tables**
- Resource cells line up the same way in every table (GL-299)
- Fleet on Planet rows and Shipyard row dividers fixed (SH-038, SH-039); Command Center table fix (EM-034)

## v0.5.124 · Nov 15, 2026

**📊 Tables**
- One table standard across our tables: same header and body sizes, sort on header click (ascending, descending, then the table's own order), remembered per table (GL-294)
- Fleet tabs and Active fleets follow the standard (FL-374)
- Buildings, moon Buildings and Shipyard grids get a header row, dividers and zebra rows (BU-038, MO-045, SH-037)
- Research table follows the standard (RE-034)
- Table View sits in each table's own control row

**🧩 Other**
- Behind the scenes: wormhole runs (FL-373) and the Stations section (FL-372) moved into their own files; no change in how they work
- Style checks cover the table standard (GL-295)

## v0.5.123 · Nov 15, 2026

**⚔️ PVP**
- Each section (Priority, the list, Hidden) has its own filters, remembered; they replace the Range filter (FL-368)
- Hide for 1, 2 or 3 days or indefinitely; a timed hide comes back by itself (FL-369)
- Resources of 1M or more in green (FL-370)
- Shield end UTC column muted grey, still editable (FL-371)

**🛰 Fleet**
- Active: Cargo amounts as short numbers (FL-367)

**🧩 Other**
- Leader crew table: crew count next to each role; the button now just says Unassign (GL-291)
- Rankings: top 3 as plain rows (GL-292); players inactive 2+ days in orange (GL-293)

## v0.5.122 · Nov 15, 2026

**⚔️ PVP**
- Shield end times in local AM/PM, no weekday (FL-353 to FL-355, FL-364)
- Player names open their rankings page (FL-365)
- New column right of Scouts: total resources on the planet, short number (FL-366)
- Shield and inactive icons match the galaxy card (FL-358 to FL-360)
- Star saves or unsaves the planet's newest spy report (FL-361)
- Salvage button opens our own Pre-position Salvage dialog; Send dispatches the game's debris collection (FL-362)
- Notes box height kept per row (FL-352); Spy report link works while the PVP page is open (FL-356); more polish and sorting (FL-357, FL-363)

**🛰 Fleet**
- Spy report banner: intel level pill (FL-346) and a Save toggle (FL-347)
- Delta compares only Ships, Resources and Defenses (FL-348)
- Quick Spy and Saved Spy Reports hide while a report is open (FL-349)
- Every report section folds; the long ones start collapsed (FL-350)
- Returning Raid and Attack rows are no longer red (FL-351)

## v0.5.121 · Nov 14, 2026

**⚔️ PVP**
- Our own Attack and Spy dialogs on the PVP page: nearest planet as the source, Attack or Raid with the game's options, fuel, travel and arrival in UTC (FL-330 to FL-343)
- The game's Send fleet shows a ticking UTC clock next to Arrives (FL-331)
- Military cell shows the player's 7-day change (FL-345)

**🛰 Fleet**
- Active fleets: Raid rows highlighted red with Trip time (FL-323), solid Type pills (FL-324), Collect Debris counted as Transport (FL-327)
- Spy reports: Fleets, Buildings, Combat Research and Technology Bonuses start collapsed (FL-326); Delta estimates in italic amber with an Estimate or Exact label (FL-325)
- Reports Table View: the other player's name (FL-328); times in UTC and your local time (FL-344)
- Expeditions: Launch Expedition shows right after a refresh (FL-329)

**🏛 Command Center**
- Resources tab: Market Hubs section (EM-031), subtotals, total and storage colors (EM-032), full numbers with commas, right-aligned (EM-033)

**🛡 Defense2**
- Salvage button in light orange, buttons ordered Defend, Scan, Salvage (GL-287)
- Headers and data aligned, with light grey column lines (GL-288)
- Salvage dialog fixes (GL-289)

**🧩 Other**
- Times follow each player's own time zone instead of Pacific (GL-286)
- 7-day ranking change tracked from a daily rankings snapshot (GL-290)

## v0.5.120 · Nov 14, 2026

**🛰 Fleet**
- Active fleets: new Type column (FL-321) and a filter for each section (FL-322)

**🌙 Moons**
- Jump Gate: Select All button picks every fleet (MO-043)
- Demolish buttons on moons work again (MO-044)

**🚀 Shipyard**
- Fleet on Planet: Planetary and Orbital shipyards shown as pills in different colors (SH-036)

**🏛 Command Center**
- New Resources tab (EM-029)
- Fleet matrix shows shipyard queue times (EM-030)

**🏠 Overview**
- Simulate button on incoming attack rows runs the attack against your defense (OV-019)

**🧩 Other**
- Build times of 25 hours or more show in days and hours, for example 13d 16h (GL-285)
- Building repairs badge now sits on Overview (GL-284)
- Leader crew table cleaned up, with a Guild picklist (GL-282)

## v0.5.119 · Nov 13, 2026

**⚔️ PVP**
- New PVP page in the left menu, right below Fleet: just the Player Targets table, no tabs (GL-283)
- Expanding a planet reads only that one system and lists its enemy moons under it (FL-315)
- Last read time and a Refresh button; old rows stay on screen while new results come in (FL-316)
- Spy report column shows the age of the newest report; a click opens that report on the Espionage tab (FL-317)
- The table no longer redraws while a dropdown or shield box is in use (FL-318)
- Alliances listed in the game's rank order (FL-319)
- Spy opens the fleet dialog; Attack goes to the planet in Galaxy and opens Send Fleet (FL-320)

**🛰 Fleet**
- Combat Simulator fills from level 2 spy reports and your own planet's ships (FL-310 to FL-313)
- Relocation Trip time now matches the Phase time (FL-314)
- Stations table columns no longer squash after Collect on a Routes row (FL-309)

**🚀 Shipyard**
- Gather Fleets: Exclude checkbox right of each planet name; an excluded row is greyed out, locked, and its Transfer can't be clicked; remembered between sessions (SH-035)

## v0.5.118 · Nov 12, 2026

**🛰 Fleet**
- Espionage: saving a report moves it into a new Saved Spy Reports section above Spy Reports (FL-306)
- Active tab: attack rows are highlighted in red (FL-307)
- An opened spy report gets a Table View with Delta, with Ships and Damaged Ships sections (Damaged hidden when empty) (FL-308)

**🧩 Other**
- Our buttons click reliably even when you press near the edge while the table redraws (Defense2 especially) (GL-281)

## v0.5.117 · Nov 12, 2026

**🛡 Attack line**
- When the attacked planet or moon is clear, the whole line turns green with a ✓; Ore, Silicates, Hydrogen and Alloys flag only over 2,000 (rare stays 1,000); after Fire Sale, Evacuate or any fleet send the line updates within about half a second (GL-280)

**🛰 Fleet**
- Stations tab: routes to lost stations show a LOST pill, Create route shows its row at once, and the badge has a line for paused station routes (FL-305)

**🧩 Other**
- Nothing else this time

## v0.5.116 · Nov 12, 2026

**🛡 Station Operations**
- Defense2 round 6: only station missions count, Recall buttons on fleet sub-rows, Recalled merged into Resolved, a Salvage button and dialog, exact battle times, and the Scan popup closes after a shared scan (GL-273 to GL-279)
- The Station attacks badge line opens Defense2, and a new Our attacks line opens Offense2 (GL-273 to GL-279)

**🛰 Fleet**
- Prepare delivery lists every resource type: normal ones always shown, rare ones in a collapsible section (GL-271)
- Ruins tab gets One click mode (FL-298)
- Debris: Collect then Cancel leaves the row in To collect (FL-299)
- Trip time hover shows seconds in "Home at" (FL-300)
- Fleet > Reports details show the debris field (FL-301)
- New Unsupplied ships panel (FL-302)
- New Player Targets raid tab (FL-303)
- Stations tab: Suppress is now Hide, with a collapsed Hidden section (FL-304)

**🔬 Research**
- Research table View: short costs turn red as soon as the planet's stock arrives (RE-032)
- Effects show what the next level gives in the game's wording; maxed rows show everything at full value (RE-033)

**🌙 Moons**
- Moon Thresholds list Ore, Silicates, Hydrogen, Alloys, Quantum Dust, Dark Matter (MO-042)

**🌌 Galaxy**
- System panel shows alliance tags (GA-007)
- The Enemies filter gets a *none* option for players without an alliance (GA-008)

**🧩 Other**
- Fire Sale can post all Bio (OV-018)
- Outposts Relocate lists belts in S0 again (OU-014)
- Hide ▾ Show no longer leaves an empty box on screen (GL-272)

## v0.5.115 · Nov 10, 2026

**🛰 Fleet**
- Mining Trip time no longer shows blank right after a launch (FL-289)
- Stations tab Routes: hovering Capacity shows the route's Last run (FL-293)
- Stations tab: stations you cannot withdraw from show Resource and Capacity with a hover note and sort after the ones you can collect; the Stations badge follows the table filter and alerts when a no-withdraw station is on the list

**🧩 Other**
- Nothing else this time

## v0.5.114 · Nov 10, 2026

**🛰 Fleet**
- Prepare delivery: Transport type is its own row, with Select all, Clear selection and Fit transports to cargo in one row beneath it (GL-270)
- Stations tab Routes table: new column layout, a Last run hover and narrower buttons (FL-291)
- The Route dialog's To list is fixed (FL-292)

**🧩 Other**
- Nothing else this time

## v0.5.113 · Nov 10, 2026

**🛰 Fleet**
- Active tab: columns reordered (Mission, Detail, From, To, Status, Ship, Phase time, Trip time, Cargo) (FL-287)
- Mining rows show accurate Phase time and Trip time, including fleets launched before this update (FL-289)
- Mining tab badges are removed (FL-268)
- Stations tab: stations with a route leave the top table, and Collect sits in Routes (FL-288)
- Active Spy Missions: Recall sits flush right and the Returning chip is gone (FL-286)

**🌙 Moons**
- Hovering a moon building shows its description from the building card (MO-039)
- Phalanx search by player name hides alliance stations, and a search for [TAG] lists that alliance's stations (MO-040, MO-041)

**🚀 Shipyard**
- The repair badge skips damaged ships while their yard is busy (SH-033)
- Gather Fleets lists planets first, then moons

**🏛 Empire**
- The Command Center fleet matrix fits on one screen, with shorter green figures

**🧩 Other**
- Logout is hidden in the left menu (GL-269)
- The Deliver bar's time sits at the far right (GL-268)

## v0.5.112 · Nov 9, 2026

**🛡 Station Operations**
- New Offense2 tab for our own station attacks, with its own badge (GL-237)
- Defense2 tweaks (GL-261 to GL-265)
<details><summary>Details</summary>

  - Held and Lost are pills (GL-261)
  - The zone shows as a pill in the System column (GL-262)
  - Last phalanx and Battle at are blank once the window has ended (GL-263)
  - Resolved rows stay for 12 hours (GL-264)
  - Every time column is right-aligned, and a row that is too late to reinforce gets no Defend button (GL-265)
</details>

**🧩 Other**
- The leader pill in the top banner turns green while the leader is Idle (GL-266)

## v0.5.111 · Nov 9, 2026

**🛡 Station defense (Defense2)**
- Defense2 is one page with sections instead of sub-tabs: At risk, Covered, Rescan, Recalled, Resolved and a folded Hidden list; each table sorts on its own (GL-253 to GL-256)
- A Phalanx threshold box (default 8 minutes) moves stale Covered rows to Rescan and turns Last phalanx yellow past it; Last phalanx shows whole minutes (GL-239)
- Defend fills 1x, 2x, 4x or 10x Scouts needed, rounded up to the next 100, with combat ships only; a row too late to reinforce gets Recall All instead (GL-257 to GL-259)
- The Defense2 badge counts stations under attack, with a hover by section (GL-260)
- Station list fixes and tidy-ups (GL-238, GL-241 to GL-248)
<details><summary>Details</summary>

  - One row per station even when the game repeats one (GL-238)
  - Each daily window starts fresh, and lost counts use only battles inside the window (GL-241, GL-242)
  - The Vulnerability window is in UTC (GL-243)
  - Delta turns yellow under 5 minutes (GL-244)
  - New zone column: D / O / S (GL-245)
  - "reading…" shows only while a click loads, and clicks never wait on the background pause (GL-246, GL-247)
  - Scout reinforce time is a dash whenever Delta is (GL-248)
</details>
- Battle planet is a planet-picker button in the game's planet order (GL-236)
- Scouts needed now comes from the shared Scouts-per-ship table (GL-252)

**🛰 Fleet**
- Fleet dialogs show each ship type's speed after research, next to its count (GL-249)
- Supply and deliver dialog for stations (GL-251), with a launch sound on every send (FL-284)
- Mining: Route from / to columns, a plain Detail, a re-read of idle fleets, a plain Last raid and a minimum richness setting (FL-271, FL-272, FL-280, FL-281, FL-285)
<details><summary>Details</summary>

  - Route from and Route to columns (FL-271)
  - Plain Mining Detail (FL-272)
  - Idle fleets re-read, plain Last raid (FL-280, FL-281)
  - Minimum richness for Mining targets (FL-285)
</details>
- Moon Collect routes get sensible defaults and the button reads Collect; no "Route saved" line after an Edit save (FL-274, FL-276)
- Deliver rows show "–" in Detail, since Route to names the moon (FL-275)
- Stations tab fixes (FL-277 to FL-279)
- Active pill text is centred (FL-282)
- Leaders show an XP line (FL-283)

**🌙 Moons**
- Moon Buildings table: Hide on the left and a Max Level pill (MO-037, MO-038)

**🔬 Research**
- Research table columns reordered (RE-031)

**🧩 Other**
- To Do list shows the newest items first (GL-250)
- "Stations under capture" messages are marked read quietly (GL-240)
- Overview sections can be hidden (OV-017)

## v0.5.110 · Nov 8, 2026

**🛰 Fleet**
- Active tab: mission types show as pills coloured by mission family (FL-270)
- Badges catch up on their own: Pirates re-reads camps in the background, and the Mining tab shows idle Miners and Gas Collectors (FL-266, FL-268)
<details><summary>Details</summary>

  - Pirates badge re-reads the camp list in the background, so new camps show (FL-266)
  - Mining tab badges for idle Miners and Gas Collectors (FL-268)
</details>
- Wormholes: the Attack button is green, and Hide, Attack and Unhide line up on the right; lost and damaged ships go on separate lines that wrap (FL-265, FL-267)
<details><summary>Details</summary>

  - Green Attack button, right-aligned row buttons on Detected (FL-265)
  - Lost and Damaged ships on their own wrapping lines (FL-267)
</details>
- The Salvage Patrol dialog stays open until every patrol is launched, with a toast after each launch (FL-269)
- In the fleet dialog, only the fleet slot count turns red or yellow, not the timer (GL-233)

**🛡 Station defense (Defense2)**
- The Vulnerability header drops the weekday, and Phalanx keeps the moon picker's order (GL-234, GL-235)
<details><summary>Details</summary>

  - Vulnerability window without the weekday (GL-234)
  - Phalanx popup keeps the moon picker's order (GL-235)
</details>

**🏗 Buildings**
- Table View: Build Next is gone and Hide sits left of the build button (BU-037)

**🧩 Other**
- Routine game messages (depleted fields, recovered artifacts and rewards, livery codes) are marked read quietly, with no sound or popup; anything legendary still shows (GL-232)

## v0.5.109 · Nov 8, 2026

**🛡 Station defense (Defense2)**
- Tidier page: one summary header, matching tabs, and green station names where you have planets nearby
<details><summary>Details</summary>

  - One header line: our stations, under attack, lost this window, and the vulnerability window with time left (GL-229)
  - Station Operations tabs all take our tab look while Defense2 is open (GL-230)
  - A station's name is green when its sector holds one of your planets; hover lists them (GL-231)
</details>

**🛰 Fleet**
- Wormholes: one red tab badge that refreshes when you open the Fleet page or the Wormholes tab, and Detected gets a Hidden bar (FL-257, FL-260, FL-264)
<details><summary>Details</summary>

  - Immediate check for new wormholes on the Fleet page and the Wormholes tab (FL-257)
  - Hidden bar on Wormholes Detected (FL-260)
  - One red Wormholes tab badge in the game's own style, covering wormholes to explore and runs waiting (FL-264)
</details>
- Surveys show the distance for systems more than 100 ly away (FL-256)
- Pirates shows an empty camps list instead of the placeholder box (FL-259)
- Supply hydrogen: you can edit the amount before sending (FL-261)
- Debris "Fleets on the way" gets Phase time and Trip time columns (FL-262)
- Transfer Routes: you can delete a route (FL-263)

**🚢 Shipyard**
- Planetary and orbital ships show as pills in different colours (SH-032)

**🧩 Other**
- Nothing else this time

## v0.5.108 · Nov 8, 2026

**🛡 Station defense (Defense2)**
- The station defense page gets a big round of improvements: clearer status, scout math and timing, and quieter alerts
<details><summary>Details</summary>

  - Phalanx popup opens at once from saved moon data (GL-211)
  - Scouts needed shows only what's still missing, with 2x and 4x views (GL-212, GL-216, GL-214)
  - Counts line shows stations under attack, landed and in-the-air fleets, and whether it's live (GL-213)
  - Delta column: battle time minus scout reinforce time, as a live countdown (GL-215)
  - Menu badge reads "Station attacks: N landed · M in the air" (GL-217)
  - "You" tag on stations where one of your fleets is or is heading (GL-218)
  - Hide a station until its attack ends; hidden rows fold into their own section (GL-219)
  - Recalled and Resolved rules tightened, and your own alliance's fleets never count as attackers (GL-220, GL-221)
  - Select Ships and Recall All on Recalled and Resolved rows (GL-222)
  - The game's capture banner stays collapsed once you collapse it (GL-223)
  - Status is the table's only colour, valued in Scouts against what's needed (GL-224)
  - A station's name turns red when its sector holds one of your planets (GL-225)
  - Background reads back off when the game asks, without ever blocking your clicks (GL-226)
  - Defend uses the Highway only when you have it researched (GL-228)
</details>

**🛰 Fleet**
- Quick Spy finds targets by planet name and shows Probe and Stealth travel times
<details><summary>Details</summary>

  - Type a planet name into Quick Spy to get spy targets (FL-249)
  - Probe time and Stealth time columns (FL-251)
</details>
- Stations: a Route button on each row, and the planet list picks up new colonies (FL-254, FL-250)
<details><summary>Details</summary>

  - Route button on the Stations table (FL-254)
  - The Station Filter's nearest-planet list includes newly colonized planets (FL-250)
</details>
- Mining: Total Trip retries a failed read, and the list shows 20 belts (FL-252, FL-255)
<details><summary>Details</summary>

  - Total Trip retries a failed read instead of staying blank (FL-252)
  - Mining lists 20 belts (FL-255)
</details>
- Supply hydrogen to a moon fills the right default amount (FL-253)

**🌙 Moons**
- Moon Scans: pick a sector beside each ready Scan and scan it in one click (MO-035)
- Phalanx search finds names that start with a number and a dash, like "7-azz" (MO-036)

**🏗 Buildings**
- An abandoned colony drops off the Energy badge (and the other badges) right away (BU-035)

**🧩 Other**
- Middle-click or Ctrl-click our left-menu items to open them in a new tab (GL-227)

## v0.5.107 · Nov 8, 2026

**🛰 Fleet**
- Spy missions show a landing countdown while en route (FL-246)
- Espionage and Moon Recon rows get a Recall button (FL-247)
- The Mining Total Trip column no longer gets stuck on "…" (FL-244)
- The Fleet badge keeps counting a wormhole run that is still waiting for your decision (FL-248)

**🌙 Moons**
- Fleet Phalanx results show as a nearest-first list under the search box; empty slots and your own planets and moons are hidden, out-of-range targets are greyed out, and a click on a row selects the target (MO-034)

**🏗 Buildings**
- In Table View, the Demolish panel opens as a full-width strip under its row (BU-036)

**🧩 Other**
- Nothing else this time

## v0.5.106 · Nov 7, 2026

**🛰 Fleet**
- You can edit rows in the Transfer Routes table (FL-245)

**🧩 Other**
- Nothing else this time

## v0.5.105 · Nov 7, 2026

**🛰 Fleet**
- The Next Tick countdown now shows the bio change next to it, e.g. "· −681.2 Bio" (FL-229)
- The Mining Richness number sits centred in its pill (FL-232)
- Surveys no longer shows a stale Investigate badge after an Investigate mission ends (FL-231)
- Paused logistics routes now count as one badge, "Routes paused: N". You can turn this badge off in Custom > Fleet Transfer (FL-233)
- Stations: the badge and table clear as soon as a collect launches, with no leftover rows (FL-237)
- Quick Spy and Stations Collect open in One click mode (FL-234, FL-235)
- The Survey table gains Wormhole and Pirate columns (FL-238)
- Mining's idle count updates as soon as you launch (FL-236)
- Wormholes open in One click mode. C4 wormholes are never launched automatically (FL-241)
- The Surveys tab badge also counts moon-scan rows (FL-242)
- The Pirates tab badge counts only camps you can attack now, and Dread camps get a clearer label (FL-239, FL-240)
- Fleet tab controls: Table View is always the last control, with One click mode just to its left (FL-243)

**🚢 Shipyard**
- The warning when you cancel an active build can no longer be turned off for good, for both ships and buildings (SH-031)

**🔬 Research**
- The fragment picker shows how many fragments you have: the hover ends with "N available" and the column reads "Fragments (N) · Action" (RE-030)

**🏷️ Badges**
- Custom > Badges has one on/off switch per badge type, grouped by menu, plus All on and All off. Turning a type off removes it from the menu count, the hover and its Fleet tab badge. Each server keeps its own switches (GL-208)

**🧹 Polish**
- Pop-up toasts are bigger and easier to read (GL-210)
- Custom is now its own button at the top right, next to Options (GL-207)
- The Crew table fits the page (GL-205)
- The leader pill shows the game's own status, so it no longer mixes up Refitting and Recovering (GL-209)
- Messages opens on the System tab (GL-206)

**🧩 Other**
- Steadier test for the rank pills (hgl48)

## v0.5.104 · Nov 6, 2026

**🛰 Fleet**
- Wormholes: a launched wormhole leaves Detected Wormholes at once and shows as "Launching" in Active Runs until the run arrives (FL-225)
- Ruins table cleaned up to match the other Fleet tables (FL-221)
- A badge when a logistics route is paused (FL-222)
- The Wormholes badge no longer counts a wormhole that already has a run (inside, returning or done) (FL-227)

**🔭 Surveys**
- An Investigate row leaves the table the moment you click (FL-226)

**🏴‍☠️ Pirates**
- New Pirate Camps column order, and Merchant Contracts claim colours
  <details><summary>Details</summary>

  - Pirate Camps columns in the new order (FL-224)
  - Merchant Contracts claim states in colour (FL-223)
  </details>
- Dread camps always open the fleet dialog in One click mode, and their tier shows as a coloured pill (FL-228)
- The Pirates badge stops counting a camp as soon as you launch at it (FL-230)

**🚢 Shipyard**
- Queue headers show the time left and the finish time (SH-030)

**🌙 Moons**
- Moon Scans rows stay in moon picker order and never move (MO-033)

**🧹 Polish**
- An 18px gap above the Hidden bar on Buildings, Moons and Fleet Pirates (GL-204)
- After NL Mute, Escape closes the game's Audio panel (GL-203)

**🧩 Other**
- Nothing else this time

## v0.5.103 · Nov 6, 2026

**🏴‍☠️ Pirates**
- Hide camps, a cleaner contracts line, and Battle Reports that fit the page
  <details><summary>Details</summary>

  - A Hide button on each camp and a Hidden section; the Pirates tab badge counts visible camps only, in the game's badge style, never on the Fleet menu (FL-212)
  - A camp you attacked stays out of the table until the fight (FL-213)
  - Battle Reports fit the page width, with the buttons on the right and rare resources in one column (FL-211)
  - Merchant Contracts line spaced out, no ✓, and "Claimed" in the same style as the other tags (FL-210)
  </details>

**♻️ Debris**
- Two sections: piles to collect, and piles with a fleet already on them
  <details><summary>Details</summary>

  - Split table, new column order, and a clicked Collect moves its row down right away (FL-214)
  - Send more is yellow (FL-219)
  - The Debris tab badge counts only piles still to collect (FL-220)
  </details>

**🔭 Surveys and Mining**
- Investigate rows leave the table as soon as you launch, and come back if the launch fails (FL-215)
- "Anomaly: Anomaly Detected" now reads "Anomaly Detected" (FL-216)
- Mining controls tidied: resource buttons top left, everything else top right, and the idle ships on one line (FL-217)

**🛰 Fleet**
- Fleet Active: no game icon before any mission name, Collect Debris included (FL-218)

**🔔 Badges and dialogs**
- Clicking the Messages badge opens the Messages window, like the menu item (GL-202)
- Bring missing resources: hub rows read like planet rows, "all" or "short <resource> <amount>" (GL-201)

**🔬 Research**
- A gap between the visible rows and the "Hidden (N)" bar (RE-029)

**🧩 Other**
- STYLE.md: rules for rare resources in one column and the Hidden-bar gap

## v0.5.102 · Nov 6, 2026

**🪐 Planet safety (the fix for data mixing between planets)**
- Every module now takes the planet from the game's planet switcher, never from the last planet it read
  <details><summary>Details</summary>

  - One shared "where am I" helper used by Shipyard, Fleet, Research, Buildings and Gather Fleets (GL-196)
  - Fire Sale, Scout First Strike "Copy to…" and Fleet Evacuate use the planet on screen (GL-195)
  - Sends and writes re-check the planet at the moment of the click and stop on a mismatch (GL-198)
  - Research "Lab busy" counts only research on this planet (RE-028)
  - The energy cost hover uses only the planet on screen (GL-196)
  - A build check fails on any "last planet read" pattern, and per-planet tests use two planets with different data (GL-197, GL-199)
  - Written rules for planet and server handling (GL-200)
  </details>

**🛰 Fleet tabs finished**
- PVE page retired: its tables and settings now live in Fleet
  <details><summary>Details</summary>

  - No PVE link or page; PVE settings move to Custom > Fleet > PVE with the same values (GL-186)
  </details>
- Debris tab rebuilt
  <details><summary>Details</summary>

  - New control row with Table View, One click mode and Refresh (FL-197)
  - A column per resource, Total, Expires, Nearest Planet, colour-coded Distance, Hide and Collect (FL-198)
  - Public pirate-camp piles marked * and listed first (FL-199)
  - Battle freight from survey reports shows here with Collect / Clear Pirates (FL-200)
  - Piles being collected move to the bottom with "Send more" (FL-201)
  </details>
- Mining and Surveys tables cleaned up
  <details><summary>Details</summary>

  - Mining: One click mode with a 1x / 2x / 4x / 8x multiplier (FL-192)
  - Mining: a Total Trip column (FL-193)
  - Mining: no inner scroll, fixed widths, sortable headers and an even control row (FL-194)
  - Surveys: nearest 20 plus Show more, an inline Range field, and Investigate above the Survey table (FL-195)
  - Table controls on one row, top right, on every Fleet tab (FL-196, GL-190)
  </details>
- Pirates tab tidied
  <details><summary>Details</summary>

  - Battle Reports as a Table View (FL-205)
  - Merchant Contracts condensed into one line (FL-206)
  - The game's Active Missions section hidden (Fleet > Active lists them) (FL-207)
  </details>
- Wormholes sorted by trip time
  <details><summary>Details</summary>

  - Active Runs: a Trip time column, shortest first, with runs waiting for your decision in their own table on top (FL-202)
  - Detected Wormholes: Hide + Attack only, already-sent wormholes left out, "n hidden · Show all" at the top right (FL-203)
  </details>
- Fleet Active shows outpost relocations, and the Active tab counts only fleets using a slot
  <details><summary>Details</summary>

  - Relocation rows show RELOCATION with the outpost name and no Recall (FL-189)
  - "Active (N)" matches "Uses fleet slots (N)" (FL-204)
  </details>

**🔕 Quieter badges**
- Silenced reports stay silent on the Fleet tabs and the unread chip too, and new targets badge only their own tab
  <details><summary>Details</summary>

  - Silenced reports are silent on tab badges and the "N unread" chip, Reports tab included (FL-187)
  - New Pirate Camps and unexplored Wormholes badge their own tab, cleared on attack or run (FL-188)
  - Open investigations badge the Surveys tab, cleared on Investigate / Collect (FL-190)
  - Expedition and Wormhole run reports never badge; runs waiting for Continue / Retreat still do (FL-191)
  </details>
- Messages badge hover groups unread messages by type, with click targets (GL-191)

**🌙 Moons**
- Moon Scans table modernized, ready scans first, with a "Sectors on cooldown" table (MO-032)
- An upgrading row's cancel reads "× Cancel" (MO-031)

**🏗 Buildings**
- Hide is protected: a bulk-write guard, a change log and Unhide all (BU-033)
- Times line up (no clock icon), and "No rare resource on this planet" shows only on the Rare Resource Extractor (BU-032, BU-034)

**🚢 Shipyard**
- Build on all planets: one dialog with a ship's build row for every planet (SH-028)

**💬 Hovers**
- Hovers appear at the cursor, only when the text is actually cut short, and no longer repeat button labels
  <details><summary>Details</summary>

  - A hover that only repeats the field's text is skipped unless the field is cut (GL-192)
  - The hover appears at the cursor and stays put; left-menu badge hovers stay on the badge (GL-193)
  - Button hovers that only reword the label are dropped (GL-194)
  </details>

**🐛 Fixes**
- Surveys no longer offers systems still on their 2-hour cooldown (FL-208)
- Transfer: paused routes no longer count as covering a pickup (FL-209)

**🧩 Other**
- Four flaky tests fixed (time of day, a badge redraw race, and two test inputs)

## v0.5.101 · Nov 6, 2026

**🧭 PVE moves into Fleet**
- Pirates, Surveys, Debris, Mining and Ruins are now Fleet tabs with Table View
  <details><summary>Details</summary>

  - New Fleet > Mining tab: the mining belt list as a table, with Mine opening the Mining dialog (FL-164)
  - New Fleet > Ruins tab: the Survey Ruins table (FL-165)
  - Pirates Table View with Nearest Planet, Distance and Attack (template dialog) (FL-166)
  - Detected Wormholes Table View with Nearest Planet, Distance, Hide and Attack (FL-167)
  - Surveys Table View with Investigate, Send Freighters / Clear Guards and an "Open only" filter (FL-168)
  - Debris Table View with Nearest Planet, Distance, Hide and Collect (FL-169)
  - PVE's background data keeps running without the PVE page (GL-185)
  </details>
- New **One click mode** launches with defaults (the dialog still opens if anything's off)
  <details><summary>Details</summary>

  - One click mode checkbox on the Surveys, Debris and Pirates tables (FL-185)
  </details>
- Ruins table now pages 10 at a time
  <details><summary>Details</summary>

  - < and > arrows page through the nearest Ancient moons, with a "11–20 of 465" count (FL-186)
  </details>

**🏗 Buildings**
- Clean status pills: Max Level, Building, Queued
  <details><summary>Details</summary>

  - One centred pill style for Max Level, Building, Queued and "No rare resource on this planet"; "Requires" rows without the lock icon (BU-028)
  </details>
- All tab grouped into sections; Defense split into Fleet and Ground
  <details><summary>Details</summary>

  - Section headings per building category on the All tab, with Fleet Defense and Ground Defense (BU-030)
  </details>
- Hover any energy gain to see **RSS per energy**, with the cheapest upgrade ringed green
  <details><summary>Details</summary>

  - RSS per point of energy on hover, using the energy after research bonuses (BU-031)
  </details>

**🔬 Research**
- Plan checkbox, every rare resource shown, and "Lab busy" while researching
  <details><summary>Details</summary>

  - A Plan checkbox column adds or removes a research from the game's Research Plan (RE-024)
  - The Cost "Other" column shows every rare resource, exact amounts on hover (RE-025)
  - While a research is underway, other rows show "Lab busy" instead of a Start that can't work (RE-026)
  </details>

**📊 Table cleanup**
- Consistent tables across Research, Shipyard, Fleet, Moons, Empire and Overview
  <details><summary>Details</summary>

  - Research: the Cost column is wide enough for the rare resource list (RE-027)
  - Buildings: more room for Effect (BU-029)
  - Shipyard and Command Center fleet matrix: long ship names show in full on hover (SH-027, EM-027)
  - Moons list: fixed column widths (MO-030)
  - Fire Sale dialog: even rows and one button width (OV-016)
  - Fleet Reports: the expand arrow is no longer clipped, Location fits wormhole names, and its hover never shows wormhole IDs (FL-170, FL-171)
  </details>
- Even row heights in Fleet Active, and the Wormholes run tables tidied up
  <details><summary>Details</summary>

  - Fleet Active: even 30px rows, "—" for empty times, and no icon in front of the mission name (FL-176, FL-160)
  - Wormholes run tables: one line per cell with the rest on hover, Finished as "Fri 17:58", equal Go Deeper and Retreat buttons, uppercase headers (FL-175)
  </details>

**🔕 Quieter badges**
- No badges for Mining Complete, Wormhole Battles, successful mining raids, or Survey and Pirate reports where no ships were lost
  <details><summary>Details</summary>

  - Mining Complete and Wormhole battle reports raise no Fleet badge (FL-182, FL-184)
  - Mining Raid reports raise a badge only when something went wrong (FL-183)
  - Survey and Pirate reports raise a badge only when ships were destroyed (FL-161, FL-162)
  - The quiet list is easy to extend with more report types (FL-163)
  </details>
- Hover a left-menu badge for a clickable menu of its lines
  <details><summary>Details</summary>

  - The hover lists each badge line and each line goes to its own place; the menu lines up with the top of the badge (GL-183, GL-184)
  </details>
- Leader badge now jumps to Fleet > Active (GL-188)

**🛰 Fleet**
- Fleet Active: a Detail column, a leader star, and two-click Recall
  <details><summary>Details</summary>

  - Detail column shows what each mission is doing (resource, wormhole class and stage, zone, camp, station) (FL-178)
  - A star marks the fleet carrying your leader (FL-181)
  - Every Recall needs a second click to confirm (FL-179)
  </details>
- Recalling a fleet that would end a station capture now gives a clear 24h warning (FL-180)
- Espionage and Transfer improvements
  <details><summary>Details</summary>

  - Spy tables use the full page width with the buttons on the right (FL-172)
  - Spy mission times in local time, and even rows (FL-173)
  - Quick Spy buttons are one width (FL-177)
  - Transfer: the full Covers text on hover, and data left-aligned (FL-174)
  </details>

**🚢 Shipyard**
- Fleet on Planet shows which facility builds each ship (SH-029)
- Cancelling the ship build in progress now asks first (no accidental cancel penalty) (SH-026)

**🐛 Fixes**
- Low Bio warning now fires on Shipyard builds (GL-189)
- Survey Ruins cooldown is 48 hours, and a refused send hides the moon for the time the game names (GL-181)
- Hover tooltips no longer flicker on tables that refresh every second (GL-182)
- The Research Plan cleanup no longer misses a research that is already underway (RE-019 fix)

**🧩 Other**
- More automated checks for table layout, and two flaky tests fixed (GL-187)

## v0.5.100 · Nov 6, 2026
- BU-027
- MO-029
- RE-023

## v0.5.99 · Nov 5, 2026
- BU-026
- FL-142
- FL-144
- FL-145
- FL-146
- FL-147
- FL-148
- FL-149
- FL-150
- FL-151
- FL-152
- FL-153
- FL-154
- FL-155
- FL-156
- FL-157
- FL-158
- FL-159
- GL-177
- GL-178
- GL-180
- MO-024
- MO-025
- MO-026
- MO-027
- MO-028
- RE-022
- SH-025

## v0.5.98 · Nov 5, 2026
- Fleet slots count right after Fleet
- Transfer improvements
- Transfer improvements
- Transfer improvements
- Readable labels over banner art
- Transfer Why column categories
- PVE tabs layout
- Defense2 uses shared phalanx and spy reports
- Season presets
- Command Center menu icon
- Station Ops in the main menu during an attack
- Options close on an outside click
- Storage full: any resource at 100%
- Moon storage rules
- Research hover text no longer names a player
- Fragments picker stays open
- Energy hover example text
- Buildings Table View
- Buildings Table View tidy-up
- Fire Sale greyed until Galactic Exchange

## v0.5.97 · Nov 5, 2026
- Buildings banner
- Buildings slots colour
- Cancel-upgrade warning
- Buildings table view
- Empire countdowns
- Reports: Gains cleanup
- Routes: Last run column
- Moon Collect amount in the Fleet badge hover
- Planet names in Fleet Active routes
- Moon supply target
- Bio upkeep in the Fleet banner
- Wormholes tab badge
- Wormholes tab badge
- Wormholes tab badge
- Wormholes tab badge
- Wormholes tab badge
- Collect badge opens Transfer
- Fleet badges on the badge registry
- PVE features in the Fleet menu
- PVE features in the Fleet menu
- PVE features in the Fleet menu
- PVE features in the Fleet menu
- PVE features in the Fleet menu
- Galaxy amber
- Galaxy names truncated
- Season colour picker
- Unmute guard
- Moon-scan finds on the Survey table at once
- UI review: hovers
- UI review: PVE fold
- UI review: shared countdowns
- UI review
- UI review
- Badge registry
- Fleet slots pill refresh
- Badge registry
- Badge registry
- Badge registry
- Badge registry
- Badge registry
- Badge registry
- Badge registry
- Moons list opens on badge click
- Moons table view
- Outposts badge on the registry
- Research Plan self-heal
- Ship maintenance badge
- Shipyard idle split

## v0.5.96 · Nov 5, 2026
- Internal cleanup: the Global module split into smaller files

## v0.5.95 · Nov 5, 2026
- Internal cleanup: page switching uses the shared route and page watchers

## v0.5.94 · Nov 5, 2026
- Shipyard: build boxes use projected stock
- Shipyard: costs update with quantity
- Research cards: no picture and Hide at top right
- Tasks tab removed
- Moons badge opens the right page
- Defense2 improvements
- Defense2 improvements
- Defense2 improvements
- Defense2 narrower columns
- Defense2 improvements
- Defense2 improvements
- Defense2 improvements
- Defense2 improvements
- Defense2 improvements
- Defense2 improvements
- Defense2 improvements
- Defense2 narrower columns
- Defense2 improvements
- Defense2 one Attackers column
- Crew: Table View
- Crew: Hide all-marked
- Crew: sort by grade
- Survey Ruins: dead-space list
- Fleet Transfer: fewer hover boxes

## v0.5.93 · Nov 4, 2026
- Internal cleanup: one shared copy of the game's transport code

## v0.5.92 · Nov 4, 2026
- Routes: resume tick right of PAUSED
- Fleet Reports: descriptive types and wormhole names
- Research table fits the page
- Recycling then Wandering Trader Modules
- Planet lists in the game's picker order
- Simpler crew cards with roles
- Survey Ruins: a stuck read gives up
- Fleet badges trimmed
- Espionage badge: mining activity only
- Wormholes badge: new runs
- Pirates badge: exceptions only
- Expeditions badge trimmed
- Open expedition slots on the badge
- Surveys badge: exceptions only
- Debris tab badge hidden
- Open patrol slots on the badge
- Badge data runs without the Tasks page
- Contracts badge
- Energy badge on Buildings
- Supply hydrogen rows for planets
- Supply hydrogen rows for outposts
- Outpost upgrade ready badge
- Send for upgrade on outposts
- Moons page with Moon Scans

## v0.5.91 · Nov 4, 2026
- Fleet Reports: Table View
- Fleet Reports: combat rounds
- Transfer tab after Espionage
- Routes: tick to resume a paused route
- Relocated outposts resume their routes
- Transfer: Covered by a route is now Routes
- Fleet Reports: Next and Back
- Transfer: Move out rows only flag the issue
- Fleet page: condensed banner
- Fleet badge: game's own count plus ours
- Ship maintenance badge on landing
- Shipyard: Gather Fleets
- Shipyard: Table View
- Survey Ruins fills in S0

## v0.5.90 · Nov 4, 2026
- Fire Sale: review dialog with a Post button per row
- Fire Sale: posted rows with Cancel; repeat sales
- Fire Sale button shows active order count
- Attack banner shows resources and ships at risk
- Defense2 tab for attacked stations
- Defense2: battle planet and Scout times
- Defense2: Scout counts and Defend button
- Defense2: Phalanx per row
- Defense2: Recalled attacks
- Survey Ruins: table under Stations
- Survey Ruins: source planet picker
- Survey Ruins: 10 nearest Ancient moons
- Survey Ruins: hide colonised moons
- Survey Ruins: 24h cooldown hide
- Survey Ruins: Spy Probes and Hackers only
- Survey Ruins: simpler columns
- Survey Ruins works in S0
- Daylight saving notice
- Mine: launched belt leaves the list at once
- Mine dialog: worst loss line
- Messages moves to the end of the menu
- Bring resources: planets that can fill it read all
- Transfer: To move column
- Transfer: Supply rows clear when delivered
- Fleet: game's own fleet slots chip back
- Transfer: Supply from the moon's planet with a warning
- Transfer tab after Espionage
- Hide buttons never disabled
- Relocate badge on Asteroid field depleted
- Research badge opens Artifacts

## v0.5.89 · Nov 4, 2026
- PVE: leader vessel never auto-selected
- Click a menu badge to open its planet
- Daylight saving time notice
- Leader pill shows the mission type
- PVE: station defense rows get Select Ships and Recall All
- Research badge for artifact study
- Shipyard: one Hide menu for four notices
- Fleet Active: Recall on station defense opens the game dialog
- Transfer: no full on Supply rows
- Transfer: Supply from the moon's own planet

## v0.5.88 · Nov 4, 2026
- Bring resources: hub pick opens the hub dialog
- Bring resources: which planets can fill the order
- Bring resources on a moon: its own planet first
- Deliver bar in violet
- Transfer: Why hover one resource per line
- Ship repairs badge skips full queues
- Command Core in the left menu
- Command Core badge
- Rare deliver button colours
- Badges clear instantly: Buildings
- Buildings badge for repairs
- Badges clear instantly: Shipyard
- Badges clear instantly: Fleet
- Badges clear instantly: Moons
- Badges clear instantly: Outposts
- Badges clear instantly: Dashboards
- Badge at 100% storage

## v0.5.87 · Nov 4, 2026
- Maintenance: error log on the Custom screen
- Maintenance: shared formatting helpers
- Maintenance: shared write helper

## v0.5.86 · Nov 4, 2026
- Transfer settings: clearer labels
- Moon Collect: a threshold per main resource
- Transfer: deliver to moons below their keeps
- Transfer: moon ships seen on load
- Research badge clears when research starts
- Research: ROI only where it applies
- Fire Sale: Cancel anyway
- Overview badge for open Fire Sale orders
- Fire Sale keeps travel hydrogen
- Fire Sale keeps 1 h of Bio
- Rare deliver: button polish
- Rare deliver: No cargo ships fix
- Wormholes: lost and damaged % on completed runs
- Fleet: bio tick countdown
- Recall hover: time home
- Spy reports: Previous and Next
- Evacuate always includes damaged ships

## v0.5.85 · Nov 3, 2026
- Make route: flat trigger and send amounts in settings

## v0.5.84 · Nov 3, 2026
- Command Center Research: lab upgrade end time
- Transfer: moon Collect opens on the Fleet page
- Call Ships: one extra cargo ship
- Transfer: moon Collect thresholds in settings
- Transfer: Make route on moon rows
- Market hubs: Rare deliver button
- To Do: Undo button
- Shipyard badge skips full repair queues
- Research: ROI on cards
- Research: hide researches
- Research badge: artifacts and trader summon

## v0.5.83 · Nov 3, 2026
- Fleet Active: own planet names in Route
- Transfer tab no longer jumps to Active
- Transfer: moon rows see ships on the moon
- Spy reports table: Alliance and Player columns
- Spy reports table: Intel level bullets
- Top bar pills: even spacing
- Deliver bar: no empty columns

## v0.5.82 · Nov 3, 2026
- Transfer: Hide checkbox column
- Command Center: edit the target ratio
- Command Center: short ship names in ratios
- Command Center: hide empty location columns
- Tasks: Modules & Crew table removed
- Espionage: Recall on each active mission
- Espionage: Table View for spy reports
- Espionage: collapsible sections

## v0.5.81 · Nov 3, 2026
- Transfer tab update
- Quick Spy distance column
- Fleet badge names each resource
- Moon Call Ships from Transfer
- Launched rows grey out at once
- Shipyard hover says ship repairs
- One format for badge hovers
- Release notes link in the update bar

## v0.5.80
- Tasks hydrogen settings
- Tasks moon supply settings
- Tasks outpost settings
- Tasks Bio uses Bio warning days
- Bio warning days setting
- Moon Collect keeps setting
- Collect outpost at % setting
- Bad run loss % setting
- Build Next list size setting
- PVE settings group
- PVE source not tied to one planet
- Fleet ratio targets start at 0
- Generic example names
- Published script has no comments
- Old dashboard planet links off for new players
- Relocate rows off Fleet Transfer

## v0.5.79
- Relocate back on the Outposts badge, off the Fleet badge

## v0.5.78
- XP pill greys categories at 0/5
- Bring missing resources names your planet or moon
- Supply from defaults to the moon's planet
- Shipyard badge counts planets needing repairs
- Ship repairs off the Tasks tab
- Shipyard Hide works while building
- Fleet badge hover trimmed
- Quick Spy alliance search sorted by rank
- Quick Spy clears list with the box

## v0.5.77
- Outpost collections on Fleet Transfer
- Outpost menu badges moved to Transfer
- Fleet Transfer update
- Fleet Transfer update
- Storage alerts off the Buildings badge

## v0.5.76
- Buildings Hide follows the planet on screen
- Transfer table has no Total row
- Banner Fleet Slots count launches at once
- Fragments slider sits under Level Up

## v0.5.75
- Transfer moon rows: over 10k (H 50k) collects above reserves
- Transfer moon routes with own defaults dialog
- Moon Supplies switched off

## v0.5.74
- Hide underway no longer amber
- Fleet Active table truncates instead of wrapping

## v0.5.73
- Quick Spy
- Fleet matrix planet order
- Hide underway research

## v0.5.72
- Hide Planetary and Orbital shipyards separately
- Shipyard Maintain fix
- Hide empty Wormholes placeholder
- Wider Trip time columns

## v0.5.71
- Loss note in wormhole and expedition dialogs
- Fleet Slots strip yellow at 1 slot left
- Rank gaps on hover
- Station times in local time
- Market value check
- What's new in the update bar
- Style checks in tests
- Rank pills use the NL tooltip
- Fleet Transfer tab
- Go Deeper fix

## v0.5.70
- GL-042
- GL-043
- GL-044
- GL-045
- FL-037
- FL-038
- FL-039
