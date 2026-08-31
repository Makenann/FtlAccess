# FtlAccess
Screen reader accessibility for FTL: Faster Than Light – Advanced Edition.
FtlAccess adds NVDA speech, keyboard-friendly navigation, accessible menus,
ship and crew review, combat feedback, targeting, stores, maps, and major
gameplay support to the real core game. Blind players receive the real game
state and use FTL's real controls, systems, and consequences.
## Supported Versions
FtlAccess 1.0 currently supports:
- the unmodified Windows x86 GOG release of FTL: Advanced Edition 1.6.22
- the core game, with or without its built-in Advanced Edition content enabled
- NVDA as the verified screen reader

Hyperspace, Multiverse, other gameplay overhauls, modified executables, and
unknown game-data files are not supported.
## Installation
### Requirements
- FTL: Advanced Edition for Windows
- NVDA
- The FtlAccess release installer
### Step 1: Run The Installer
1. Start the FtlAccess installer.
2. Select the main FTL folder—the folder containing FTLGame.exe and
   ftl.dat.
3. Listen to the detected version and installation summary, then confirm.
The installer verifies the game executable and data before changing anything.
If the copy is unsupported, modified, or conflicts with an existing loader,
installation stops without altering the game folder.
### Step 2: Start The Game
Start NVDA, then launch FTL normally.
If the mod loaded correctly, the first menu announcement will begin with:
FTL accessibility loaded.
The current menu item follows that message, such as New Game.
## Main Controls
Most accessible screens use the same small set of keys:
- Up / Down: move through the current list
- Left / Right: change a tab, view, layout, value, or related selection
- Enter: activate the focused control or begin its real game action
- Space: read the complete visible description, tooltip, or current details
- Escape: cancel the current action or return to the previous screen
- Home / End: move to the first or last item where supported
- Tab: open Ship Review during ordinary gameplay
- F12: open the FtlAccess menu
Instructions are spoken when a screen opens. FTL's configurable gameplay
hotkeys still work normally, and relevant configured hotkeys are included at
the end of system and control details.
## Menus And Dialogs
Use Up and Down to browse most menus and Enter to activate. Space
reads the focused item's complete visible description when one exists, and
Escape returns to the previous screen.
Event dialogs speak the complete visible event text and choices when they
appear. Afterward, use Up and Down to review choices, Space to repeat the
event, and Enter to choose. Requirements, disabled choices, and visible
rewards or costs are included when the game shows them.
Text fields use normal typing to edit, Left and Right to review letters,
Up or Down to repeat the complete text, Enter to accept, and Escape to
cancel.
## Ship Review
Press Tab during gameplay to open Ship Review. FTL pauses while it is open,
so the battle does not advance during review.
Ship Review includes Ship Status and Active Problems, every installed system
and subsystem, Jump, Crew, Rooms and Doors, Weapons and Autofire, Drones, the
Enemy Ship, and Ship Info.
- Up / Down: browse
- Enter: open the focused section or activate Jump
- Left / Right: adjust the focused system's power
- Space: read complete details and the real visible tooltip
- Escape: close Ship Review and return to the game
## Crew, Rooms, And Doors
### Crew
- Up / Down: browse crew members
- Enter: select only the focused crew member
- Right Arrow: add the focused member to the selection
- Left Arrow: remove the focused member from the selection
- Space: read complete details, including health and all six skills
- Escape: return to Ship Review
### Rooms
- Up / Down: browse every real room on your ship
- Enter: send selected crew to the focused room
- Right Arrow: review doors connected to the focused room
- Space: read system health, oxygen, fires, breaches, and occupants
- Escape: return to Ship Review
Movement results identify which crew moved, which did not, and the reason when
FTL exposes one.
### Doors
- Up / Down: browse connected doors and outer airlocks
- Enter: open or close the focused door
- Space: repeat its current state
- Escape: return to Rooms
## Weapons And Drones
### Weapons
- Up / Down: browse real weapon slots and Autofire
- Right Arrow: power the focused weapon
- Left Arrow: depower it
- Enter: begin targeting
- Space: read the complete game tooltip
- Escape: return to Ship Review
On Autofire, Enter toggles it, Right Arrow turns it on, and Left Arrow
turns it off. Crew in Weapons improve the system but do not choose targets or
fire weapons by themselves.
### Drones
- Up / Down: browse real drone slots
- Right Arrow: power or deploy the focused drone
- Left Arrow: depower it
- Enter: toggle its powered state
- Space: read the complete game tooltip
- Escape: return to Ship Review
## Targeting
FtlAccess provides structured access to FTL's real targeting modes:
- Standard weapons: use Up and Down to browse enemy rooms and Enter to
  select one.
- Bombs: choose the target ship first, then choose one of its rooms.
- Beams: choose a starting room and tile, use Left and Right to choose a
  point, then repeat for the ending point. Space reads the projected path.
- Teleporter: browse enemy rooms and press Enter to set the send or return
  target.
- Mind Control: browse visible rooms containing hostile crew and press Enter
  to target one.
- Hacking: browse enemy system rooms and press Enter to launch the real
  Hacking drone.
In targeting modes, Space repeats the current target details and Escape
returns one step or cancels.
## Combat And Survival
Combat speech includes weapon launches; hits, misses, and interception; hull
and system damage; shield loss and recharge; fires, breaches, oxygen danger,
and vacuum paths; crew danger, recovery, healing, and death; hostile boarding;
drone state; and visible resource changes.
Messages are queued as individual screen-reader requests so a busy fight does
not collapse unrelated events into one speech-log entry.
Press Enter on Ship Status to open Active Problems. Use Up and Down
to review current fires, breaches, vacuum paths, disabled systems, and
endangered crew. Space or Enter repeats the focused problem, and Escape
returns to Ship Review.
## Star Map
On the beacon map:
- Left / Right: browse reachable destinations
- Up / Down: browse every beacon and map control
- Space: read connections and complete details
- Enter: travel or activate
- Escape: close the map when FTL allows it
On the sector map, use Left and Right to browse reachable sectors, Up
and Down to include the Close button, Enter to choose or activate, and
Escape to return to the beacon map.
## Store
- Up / Down: browse everything shown
- Left / Right: switch Buy and Sell views or change Store pages
- Enter: buy, activate, repair, or begin a safe two-step sale
- Space: read complete visible details and tooltips
- Tab: read all current Store resources
- Escape: cancel a pending sale first, or close the Store
Selling requires a second Enter press so an item cannot be sold while the
player is only exploring the list.
## Ship Info
Ship Info exposes FTL's real Upgrades, Crew, and Equipment tabs.
- Left / Right: change tabs
- Up / Down: browse
- Space: read complete details
- Escape: cancel the current selection or close the screen
On Upgrades, Enter adds an upgrade and Backspace removes a pending upgrade.
On Crew, Enter opens available actions. On Equipment, Enter selects an
item and then its destination; valid moves take effect immediately.
## FtlAccess Menu
Press F12 while FTL is running to open the accessibility menu.
- Up / Down: browse
- Left / Right or Enter: change a toggle
- Space: read details
- Escape or F12: close the menu
## Troubleshooting
### No Speech At Startup
Start NVDA before FTL. If speech still does not start, run
FtlAccessCompatibility.exe from the main game folder and read its standard
Windows result.
### Unsupported Or Modified Build
Do not force FtlAccess to load. Use an official, unmodified game copy and an
installer that explicitly supports its exact build.
### Existing Loader Conflict
The installer refuses to overwrite an existing xinput1_4.dll or
Hyperspace.dll. FtlAccess 1.0 is not a Hyperspace or Multiverse add-on.
### Creating A Bug Log
1. Press F12 and turn on Diagnostic speech log.
2. Reproduce the problem.
3. Quit FTL normally.
4. Find FtlAccess.log in the main game folder.
The log stores each requested announcement on its own line. It may contain
spoken ship, crew, profile, or custom names, so review it before sharing.
For build-identification problems, share FtlAccess-Compatibility.txt
instead. Never share FTLGame.exe, ftl.dat, save files, or other copyrighted
game files.
## Uninstallation
1. Close FTL.
2. Open the FtlAccess folder inside the main game folder.
3. Run Remove FtlAccess.exe.
The remover verifies its manifest and removes only FtlAccess-owned files. It
does not modify FTLGame.exe, ftl.dat, saves, or profiles. Accessibility
preferences remain in %APPDATA%\FtlAccess unless removed manually.
## Tester Feedback
The most useful bug reports include:
- the exact spoken line
- the exact keys pressed
- which screen, menu, ship, or system was active
- what happened and what should have happened instead
- the FtlAccess version and game-store version
- FtlAccess.log when detailed speech timing matters
- FtlAccess-Compatibility.txt when the game build is not recognized
Feedback from blind players is especially valuable. Awkward speech, missing
state, excessive detail, unclear controls, and actions that cannot be completed
independently are all accessibility bugs worth reporting.
