# Release notes

Older versions: [CHANGELOG-archive.md](CHANGELOG-archive.md)

## v0.5.282 · Dec 24, 2026

**🏗️ Buildings**
- When you can't afford the next level, the line under a building or queued row shows the game's Bring button (BU-101)

**Behind the scenes**
- Tests can no longer point at a folder that only exists in the cloud (GL-698)
- The feature list flags a check whose test was deleted (GL-697)

## v0.5.281 · Dec 24, 2026

New controls for the game's 24 Dec update, plus tidy-ups.

**🏗️ Buildings**
- Table View shows the next level under a building or queued row, and you can queue it from there (BU-097)

**🌙 Moons**
- The moon Table View shows the next level under a building or queued row too, and its cost columns no longer cut off (MO-096)

**🛠️ Shipyard**
- Ready ships show as a bar under the running Shipyard card (SH-114)

**🚀 Fleet**
- Patrol Table View has a red Recall on each row that is still patrolling (FL-849)
- Our launches to mining use the retreat setting from the game's own window (FL-850)
- Transfer Routes show a "no ships" pill when the game won't run a route (FL-852)
- Active fleet filters and the pirate camp Reroll button match our other buttons (FL-814, FL-815)
- The attack dialog only shows Retreat when you have the AI Officer research, since the game ignores it otherwise (FL-846)
- Yellow warnings in launch dialogs no longer start with a ⚠ icon; red ones keep their ✖ (FL-847)

**👑 Command Center**
- Leader Overview shows the game's command vessel loadouts under Active Bonuses (GL-690)

**🔬 Research**
- The Research Plan no longer skips a refresh that arrives while it is busy (RE-096)

**🎨 Look**
- A few font sizes line up with our shared text sizes (GL-647)

**Behind the scenes**
- Retired old switches and shared the disabled-button colours, with nothing visible changing (GL-648, GL-649, FL-820, FL-832, FL-834, FL-835, FL-837, FL-839, FL-840)
- Fleet dialog notes brought up to date (FL-833)
- Removed the old Buildings card layout, which Table View replaced long ago (BU-100)
- Tests now fail if the script or a test still uses page parts the game has removed (GL-692), and Buildings tests are moved to the current markup (BU-099)
- The pre-release scan lists every new request that changes something in the game (GL-693)
- A Debris test built from the game's real markup (FL-819)

## v0.5.279 · Dec 23, 2026

Fixes for the game's 24 Dec "Player requests" update.

**🏗️ Buildings**
- Table View shows building and queued rows again, with their countdown and Cancel (BU-094)
- Cancelling a running upgrade warns about the 10% loss again, on the card, in the queue panel and on moons (BU-095)

**🌙 Moons**
- The moon Buildings Table View works again (MO-095)
- A moon that is building is no longer shown as idle now that moons have more than one build place (GL-688)

**🚀 Fleet**
- After an early patrol recall, its home time shows the game's 10 minutes (GL-689)
- Editing a route's target or resource keeps its cargo ship choice (FL-848)

## v0.5.278 · Dec 23, 2026

**🚀 Fleet**
- Transfer: editing a route that keeps its target and resource updates it in place, keeping its history; Make route fills one cargo row for each full resource with no route yet, fullest first, up to your free route slots (FL-830)
- Transfer: moon and outpost Supply rows get Make route too (FL-842)
- Transfers, Prepare delivery and moon Collect: if full storage would lose cargo, the dialog lists the loss and the button becomes Launch anyway; every other send launches at once (FL-844)
- Attack: with Combined Assault ticked, the Retreat row says it fights to the end, and no retreat setting is sent (FL-843)
- Mining and PvE: finished Merchant Contracts show the time left to collect before Claim (FL-845)

**🌐 Global**
- Contracts to claim badge: a finished contract stays until its new claim deadline (GL-684)

**⚙️ Other**
- Behind the scenes: the game-update layout check no longer flags our own Research table picker (GL-682)

## v0.5.277 · Dec 23, 2026

**🚀 Fleet**
- Transfer: Make route fills the game's rebuilt Logistics form again, with the right resource, Trigger and Amount (FL-831)

**🌐 Global**
- Menu: the game's new War Games link shows under Other with an icon like the others (GL-679)

## v0.5.276 · Dec 23, 2026

**🔬 Research**
- On a narrower window the Research table scrolls sideways instead of squeezing the Effects column (RE-094)
- Artifacts: the planet filter now changes the game's own planet list (RE-095)

**🏗️ Buildings**
- Overview: the Energy and Workforce Management rows hide the game's pictures so names have room (BU-092)

**⚙️ Other**
- Behind the scenes: checks that warn us when a game update changes the lists and controls the script relies on (GL-676, GL-668)

## v0.5.275 · Dec 23, 2026

**🌐 Global**
- Market: on the Order Book, a long amount and its Value stay on one line; the Open Orders Value hover names the fee (GL-670)
- Tables: no stray "…" after boxes in a table cell, and the Moon Thresholds boxes fit their columns (GL-675)
- Tables: a column that can't be sorted no longer keeps an old sort arrow (GL-677)

**🛰️ Stations**
- The headline no longer says "lost lost", and the column headers fit (full names on hover) (GL-671)

**🏛️ Command Center**
- Matrix View: the Total column is no longer cut off with many planets (EM-067)
- Research: hovering an Ends at time shows the full date (e.g. 30-December-2026 06:03) (EM-068)

**🔬 Research**
- The Research and Artifacts tables use the full page width (RE-092, RE-093)

**🏗️ Buildings**
- The Shield Generator's effect pill is no longer cut at the cell edge (BU-093)

**🚀 Fleet**
- Ruins: the blank column can't be sorted any more (FL-829)
- Reports: Genesis rows show their full Location (FL-828)

## v0.5.274 · Dec 23, 2026

**🌐 Global**
- Market Value % on the Order Book and Open Orders now takes the market fee off first, so a trade no longer looks 1 to 5 points better than it is. The hover names the fee (GL-658)

**🎨 Look**
- Supply from lists keep every row on one line: names never break, the text is a little smaller, and the list widens to fit a long row instead of wrapping (GL-667)

**🏗️ Buildings**
- Overview's Energy and Workforce Management names show in full again; the building pictures stay in place (BU-091)

## v0.5.273 · Dec 22, 2026

**🌐 Global**
- Supply from: the selected value now looks like the other rows. The details follow the name instead of sitting at the far right, they stay normal weight, and only hubs show a blue name (GL-666)

**🚀 Fleet**
- Transfer lists hubs like Supply from does: no "Hub: " label, and the hub name in light blue (FL-824)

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
