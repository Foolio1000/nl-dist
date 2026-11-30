# Release notes

Older versions: [CHANGELOG-archive.md](CHANGELOG-archive.md)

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
