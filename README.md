# FtlAccess
Screen-reader accessibility for FTL: Faster Than Light – Advanced Edition.
FtlAccess adds NVDA speech and keyboard-first access to the real Windows core
game. It exposes FTL's real menus, choices, ship state, crew, systems, combat,
maps, stores, targeting, consequences, and other gameplay information instead
of replacing the game with a simplified parallel interface.
* [Download the latest release](https://github.com/Makenann/FtlAccess/releases/latest)
* [Read the changelog](CHANGELOG.md)
## What Is FTL?
FTL is a space strategy roguelike by Subset Games. You command a ship and
crew, distribute limited power, fight enemy ships, respond to emergencies,
make decisions during randomized events, improve your ship, and try to reach
the Federation fleet before the pursuing Rebels catch you.
The game can be purchased from:
* [Steam](https://store.steampowered.com/app/212680/FTL_Faster_Than_Light/)
* [GOG](https://www.gog.com/en/game/faster_than_light)
## What Does FtlAccess Include?
Version 1.2.0 provides broad keyboard and screen-reader access to:
* Startup, main menus, dialogs, Options, controls, Statistics, and Credits
* Ship selection, ship configuration, crew customization, and achievements
* The complete core-game Tutorial with keyboard guidance
* Event text, choices, requirements, visible rewards, and consequences
* Ship status, resources, installed systems, and active problems
* Crew members, health, skills, selection, movement, and room assignments
* Rooms, oxygen, fires, breaches, occupants, doors, and outer airlocks
* Weapons, Autofire, drones, system power, and configured gameplay hotkeys
* Standard, bomb, beam, Teleporter, Mind Control, and Hacking targeting
* Enemy ship information revealed by the player's real Sensors level
* Combat, damage, shields, crew danger, survival, and resource feedback
* A 256-message history for reviewing important incoming game announcements
* Beacon and sector maps, Store and quest markers, and Rebel-fleet danger
* Store buying, repair, resources, safe two-step selling, and Store reopening
* Ship upgrades, crew management, and equipment movement
* In-game menus, Game Over, the Flagship victory path, and Credits
* Persistent FtlAccess settings opened with `F12`
FtlAccess is built for real independent play, but FTL contains many randomized
and rare combinations. Community testing of unusual ships, events, equipment,
and late-game states remains valuable.
## Requirements And Compatibility
You need:
* Windows
* NVDA
* An exact supported unmodified Windows x86 core build of FTL
* `FtlAccess-1.2.0.exe` from the GitHub release
FtlAccess 1.2.0 supports:
* One exact GOG FTL 1.6.22 build
* Steam FTL 1.6.14, build 4710954
* The core game with Advanced Edition content either enabled or disabled
* English play as the currently verified language experience
The installer identifies support from both `FTLGame.exe` and `ftl.dat`. A
storefront name or visible version number alone is not enough because different
releases can contain different game code.
The repeatedly reported GOG 1.6.13 file set is recognized but not supported
yet. Hyperspace, Multiverse, other gameplay overhauls, modified executables,
unknown game-data files, and non-Windows releases are not supported.
## Installation
1. Close FTL.
2. Download and run `FtlAccess-1.2.0.exe`.
3. The installer searches official Windows installation records for an exact
   supported FTL copy. If one is found, listen to its build and folder, then
   choose Yes to use it.
4. If both supported copies are installed, choose No to hear the next one. If
   nothing is found or you choose another location, select the main FTL folder
   containing `FTLGame.exe` and `ftl.dat` manually.
5. Listen to the final build and folder summary, then confirm installation.
6. Start NVDA.
7. Open the Windows Start Menu and run `FtlAccess * Faster Than Light`.
Use that Start Menu entry for both supported storefronts. It starts the GOG
profile directly and launches the Steam profile through Steam so Steam
achievements, statistics, Cloud synchronization, and the overlay remain
available.
If FtlAccess loaded correctly, the first announcement begins with:
`FTL accessibility loaded.`
The installer is self-contained. Players do not need to install Hyperspace,
Tolk, a mod manager, Docker, WSL, Ubuntu, Python, PowerShell, a compiler, or any
other development component. The installer never replaces `FTLGame.exe`,
`ftl.dat`, saves, or profiles.
If the selected copy is unsupported, modified, or conflicts with another
loader, installation stops without changing the game folder.
## Main Controls
Most accessible screens use the same small set of keys:
* `Up` and `Down`: move through the current list
* `Left` and `Right`: change a tab, view, layout, value, or related selection
* `Enter`: activate the focused control or begin its real game action
* `Space`: read the complete visible description, tooltip, or current details
* `Escape`: cancel the current action or return to the previous screen
* `Home` and `End`: move to the first or last item where supported
* `Tab`: open Ship Review during ordinary gameplay
* `F12`: open the FtlAccess menu
Instructions are spoken when a screen opens. Relevant configured gameplay
hotkeys are also included at the end of system and control details. Direct
system power and depower hotkeys announce the real resulting power while Ship
Review is closed.
`Enter`, `F12`, and the two message-history key positions are reserved by
FtlAccess and cannot be assigned as FTL gameplay hotkeys. Other configurable
gameplay hotkeys continue to work normally.
### Message History
The two physical keys immediately to the right of `P` review important
incoming game messages. Their printed characters depend on the active Windows
keyboard layout.
* Press either history key for the first time to read the newest message.
* Use the first key to move toward older messages.
* Use the second key to move toward newer messages.
* Hold `Shift` with the first key to jump to the oldest retained message.
* Hold `Shift` with the second key to jump to the newest retained message.
The keys remain silent when no message exists and do not wrap or repeat beyond
the first or last message. They continue to type normally in accessible text
fields. History belongs to the current campaign: starting or restarting a
campaign clears it, while Continue preserves it for the campaign being
resumed.
## Menus, Events, And Text Fields
Use `Up` and `Down` to browse most menus and `Enter` to activate. `Space` reads
the focused item's complete visible description when one exists. `Escape`
returns to the previous screen.
Event dialogs announce the complete visible event text and choices when they
appear. Afterward, use `Up` and `Down` to review choices, `Space` to repeat the
event, and `Enter` to choose. Requirements, disabled choices, and visible
rewards or costs are included when the game displays them.
Text fields use normal typing to edit, `Left` and `Right` to review letters,
`Up` or `Down` to repeat the complete text, `Enter` to accept, and `Escape` to
cancel.
## Ship Review
Press `Tab` during gameplay to open Ship Review. FTL pauses while it is open,
so combat does not advance during review.
Ship Review contains Ship Status and Active Problems, every installed system
and subsystem, Jump, Crew, Rooms and Doors, Weapons and Autofire, Drones, Enemy
Ship, and Ship Info.
* `Up` and `Down`: browse
* `Enter`: open the focused section or activate Jump
* `Left` and `Right`: adjust the focused system's power
* `Space`: read complete details and the real visible tooltip
* `Escape`: close Ship Review and return to the game
Open Enemy Ship during combat to review the enemy overview, visible weapons,
deployed drones, and everything currently revealed by Sensors. Sensors tier 2
adds enemy rooms and visible crew, tier 3 adds system power, and tier 4 adds
weapon charge.
## Crew, Rooms, And Doors
### Crew
* `Up` and `Down`: browse crew members
* `Enter`: select only the focused crew member
* `Right`: add the focused member to the selection
* `Left`: remove the focused member from the selection
* `Space`: read complete details, including health and all six skills
* `Escape`: return to Ship Review
### Rooms
* `Up` and `Down`: browse every real room on the ship
* `Enter`: send selected crew to the focused room
* `Right`: review doors connected to the focused room
* `Space`: read system health, oxygen, fires, breaches, and occupants
* `Escape`: return to Ship Review
Movement results identify which crew members moved, which did not, and the
reason when FTL exposes one.
### Doors
* `Up` and `Down`: browse connected doors and outer airlocks
* `Enter`: open or close the focused door
* `Space`: repeat its current state
* `Escape`: return to Rooms
## Weapons, Drones, And Targeting
### Weapons
* `Up` and `Down`: browse real weapon slots and Autofire
* `Right`: power the focused weapon
* `Left`: depower it
* `Enter`: begin targeting
* `Space`: read the complete game tooltip
* `Escape`: return to Ship Review
On Autofire, `Enter` toggles it, `Right` turns it on, and `Left` turns it off.
Crew in Weapons improve the system but do not choose targets or fire weapons by
themselves.
### Drones
* `Up` and `Down`: browse real drone slots
* `Right`: power or deploy the focused drone
* `Left`: depower it
* `Enter`: toggle its powered state
* `Space`: read the complete game tooltip
* `Escape`: return to Ship Review
### Targeting
FtlAccess provides structured keyboard access to FTL's real targeting modes:
* Standard weapons: browse enemy rooms with `Up` and `Down`, then press
  `Enter`.
* Bombs: choose the target ship, then choose one of its rooms.
* Beams: choose a starting room and tile, use `Left` and `Right` to choose a
  point, then repeat for the ending point. `Space` reads the projected path.
* Teleporter: browse enemy rooms and press `Enter` to set the send or return
  target.
* Mind Control: browse visible rooms containing hostile crew and press `Enter`
  to target one.
* Hacking: browse enemy system rooms and press `Enter` to launch the real
  Hacking drone.
In targeting modes, `Space` repeats the current target details and `Escape`
returns one step or cancels.
## Combat And Survival
Combat speech covers weapon launches; hits, misses, and interception; hull and
system damage; shield loss and recharge; fires, breaches, oxygen danger, and
vacuum paths; crew danger, recovery, healing, and death; hostile boarding;
drone state; and visible resource changes.
Messages are queued as individual screen-reader requests so a busy fight does
not collapse unrelated events into one speech-log entry. Important incoming
messages are also retained in message history for later review.
Press `Enter` on Ship Status to open Active Problems. Use `Up` and `Down` to
review current fires, breaches, vacuum paths, disabled systems, and endangered
crew. `Space` or `Enter` repeats the focused problem. `Escape` returns to Ship
Review.
## Star Map
On the beacon map:
* `Left` and `Right`: browse reachable destinations
* `Up` and `Down`: browse every beacon and map control
* `Control` with any Arrow: browse visible Store, quest, and exit beacons
* `Space`: read the focused beacon's connections, or a map control's real
  tooltip when one exists
* `Enter`: travel or activate
* `Escape`: close the map when FTL allows it
On the sector map, use `Left` and `Right` to browse reachable sectors. `Up` and
`Down` include the Close button. Press `Enter` to choose or activate, and
`Escape` to return to the beacon map.
Beacon details identify the real visible Store, quest, and exit markers. They
also distinguish locations already controlled by the Rebel fleet from
locations the projected fleet display says will be overtaken after the next
jump.
## Store
* `Up` and `Down`: browse everything shown
* `Left` and `Right`: switch Buy and Sell or change Store pages
* `Enter`: buy, activate, repair, or begin a safe two-step sale
* `Space`: read complete visible details and tooltips
* `Tab`: read all current Store resources
* `Escape`: cancel a pending sale first, or close the Store
Selling requires a second `Enter` press so an item cannot be sold while the
player is only exploring the list. After closing the Store, press `Enter`
during unobscured gameplay to reopen the same real Store at that beacon. This
works only while FTL's own Store button is available.
## Ship Info
Ship Info exposes FTL's real Upgrades, Crew, and Equipment tabs.
* `Left` and `Right`: change tabs
* `Up` and `Down`: browse
* `Space`: read complete details
* `Escape`: cancel the current selection or close the screen
On Upgrades, `Enter` adds an upgrade and `Backspace` removes a pending upgrade.
On Crew, `Enter` opens available actions. On Equipment, `Enter` selects an item
and then its destination; valid moves take effect immediately.
## FtlAccess Menu
Press `F12` while FTL is running to open the accessibility menu.
* `Up` and `Down`: browse
* `Left`, `Right`, or `Enter`: change a toggle
* `Space`: read details
* `Escape` or `F12`: close the menu
The menu includes Menu position announcements, Navigation instructions,
Diagnostic speech log, Repeat last announcement, Accessibility help, and
Close. Settings persist between launches in
`%APPDATA%\FtlAccess\settings.ini`.
## Troubleshooting
### No Speech At Startup
Start NVDA, then use `FtlAccess * Faster Than Light` from the Windows Start
Menu. If speech still does not start, run `FtlAccessCompatibility.exe` from the
main game folder and read its standard Windows result.
### Unexpected Non-English Game Text
FtlAccess's own controls are English, but visible FTL labels, descriptions,
tooltips, events, and Tutorial instructions follow FTL's selected language.
Version 1.2.0 is tested for English play. Open Options, choose Change Language,
and select English for the verified experience.
### Unsupported Or Modified Build
Do not force FtlAccess to load. When the installer offers to create a
compatibility report, choose Yes. It saves `FtlAccess-Compatibility.txt` on the
Desktop without installing mod files. Share only that report so the exact build
can be investigated.
### Existing Loader Conflict
The installer refuses to overwrite an existing `xinput1_4.dll` or
`Hyperspace.dll`. FtlAccess 1.2.0 is not a Hyperspace or Multiverse add-on.
## Reporting A Bug
The most useful report includes:
* The exact spoken line
* The keys pressed
* The active screen, ship, system, or situation
* What happened and what was expected
* The FtlAccess version and game storefront
For a detailed speech log:
1. Press `F12` and turn on Diagnostic speech log.
2. Reproduce the problem.
3. Quit FTL normally.
4. Find `FtlAccess.log` in the main game folder.
The log stores each requested announcement on its own line. It may contain
spoken ship, crew, profile, or custom names, so review it before sharing.
For build-identification problems, share `FtlAccess-Compatibility.txt` instead.
Never share `FTLGame.exe`, `ftl.dat`, saves, installers, or other copyrighted
game files.
Feedback from blind players is especially valuable. Missing information,
unclear controls, excessive speech, awkward wording, silent actions, and any
task that cannot be completed independently are accessibility bugs worth
reporting.
## Uninstallation
1. Close FTL.
2. Open the `FtlAccess` folder inside the selected game folder.
3. Run `Remove FtlAccess.exe`.
The remover verifies its manifest and removes only unchanged FtlAccess-owned
files and its recorded Start Menu shortcut. It does not modify `FTLGame.exe`,
`ftl.dat`, saves, or profiles. Accessibility preferences remain in
`%APPDATA%\FtlAccess` unless removed manually.
## Reporting Accessibility Problems
Feedback from blind players is especially useful.
Things worth reporting include:
* Missing or unclear speech
* Too much unnecessary speech
* Information that cannot be reviewed
* Controls that are difficult to understand
* Game state that is only available visually
* Actions that cannot be completed independently
* Incorrect or confusing targeting information
For a useful bug report, include:
* What you were trying to do
* The keys you pressed
* What FtlAccess spoke
* What happened
* What you expected instead
* Your FtlAccess version
* Your FTL store/version
* A diagnostic log when relevant
## Developer
FtlAccess is developed by Makenann, a blind developer from Türkiye focused on accessible software and nonvisual access to mainstream applications and games.
Other projects:
https://github.com/Makenann/
