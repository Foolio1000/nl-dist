# Release notes

Older versions: [CHANGELOG-archive.md](CHANGELOG-archive.md)

## v0.5.272 · Dec 22, 2026

**🌐 Global**
- Supply from lists: the distance is bold on every row, and Market hubs drop the "Hub: " label, show their name in light blue and say "short" once (GL-664)
- Tables no longer redraw each time you hover a game tooltip (GL-661)

**🎨 Look**
- Game dropdown lists use our page font again instead of the game's new one (GL-663)
- New automatic check that our buttons fit the game's real layout (GL-650)

**🔔 Badges**
- The ship maintenance badge clears as soon as maintenance is done (GL-662)

**🚀 Fleet**
- Bio colours show again in the game's new Supply from list (FL-823)

**🏛️ Command Center**
- The Fleet Refresh mirror no longer re-syncs on every hover (EM-065)

**🛠️ Shipyard**
- The top bar figures are read correctly after the game's 22 Dec update (SH-113)

## v0.5.271 · Dec 22, 2026

**🛰️ Stations**
- A station that was captured no longer stays in At risk; it now shows as Lost (GL-651)

**🎨 Look**
- After the game's 22 Dec update, our checkboxes (including the Leader box in fleet dialogs) show again (GL-653)
- Our checkboxes keep their own look next to the game's new style (GL-654)

**🔔 Badges**
- Fleet tab badges no longer pick up the game's new text shadow (GL-652)

**🌐 Global**
- Bring missing resources shows distance, "all" / "short" and Market hubs again in the game's new Supply from list (GL-655)

## v0.5.270 · Dec 22, 2026

**🚀 Fleet**
- Genesis Core Attack no longer refuses with "already under way" after a run has ended (FL-816)

**🏗️ Buildings**
- Buildings that need a zone your planet isn't in, like Quantum Synthesizer on Sentinel Space planets, now show as Unavailable (BU-090)

## v0.5.269 · Dec 22, 2026

**🔔 Badges**
- The Storage full badge now uses fresh data, and NL refreshes stale game data when you come back to the tab and every 10 minutes while it is open (GL-631)
- NL reads the Genesis Core when your decision window opens, so the "your decision" prompt shows on time (GL-643)
- The badge log records the Genesis decision prompt and keeps about 24 hours of history (GL-644)

**🌐 Global**
- New release check: dialog settings that can lose a run are tested for what they open on and the warning beside them (GL-642)
- Release tooling: a failed multi-patch landing now restores every file, and trying several patches at once tests them all (GL-645, GL-646)

## v0.5.268 · Dec 22, 2026

**🚀 Fleet**
- The Genesis Core dialog now opens "After the scan" on your last choice and shows the game's warning about what happens without an order (FL-813)

## v0.5.267 · Dec 21, 2026

**🌐 Global**
- Cleanup: removed leftover wormhole badge code and the retired quiet-messages switch, with no change to what you see (GL-624, GL-625)
- Cleanup: the Fleet Slots pill always uses its fixed-width layout; the old switch is gone (GL-634)
- Research Artifacts button checks now open the Artifacts tab (GL-632)

## v0.5.266 · Dec 21, 2026

**🔬 Research**
- Table mode search finds Effects text too, the same as Card mode, so "colony slot" finds Colonization Technology (RE-091)

**🌐 Global**
- More game-button clicks name exactly which button they press, on the Fleet and Transfer pages (GL-632)

## v0.5.265 · Dec 20, 2026

**🔔 Badges**
- Flagship reward and five more routine message types no longer light the Messages badge; legendary ones still do (GL-633)

**🌐 Global**
- More game-button clicks now name exactly which button they press, on the Buildings, Moons and Station pages (GL-632)

## v0.5.264 · Dec 19, 2026

**🌙 Moons**
- Hotfix: in a moon building's demolish panel in Table View, -1 Level, Demolish All and Cancel each press their own game button again (MO-093)

**🌐 Global**
- A short-lived badge log records every badge change and data refresh, so the badge bug can be traced (GL-631)
- Every click on a game button now names exactly which button it means, and the game contract check counts buttons, so a new game button can't be pressed by mistake (GL-632)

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
