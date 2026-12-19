# Release notes

Older versions: [CHANGELOG-archive.md](CHANGELOG-archive.md)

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
