# Release notes

Older versions: [CHANGELOG-archive.md](CHANGELOG-archive.md)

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
