# FtlAccess
Screen-reader accessibility for FTL: Faster Than Light – Advanced Edition.
FtlAccess makes major parts of FTL playable with NVDA by providing spoken game information, keyboard-friendly navigation, accessible combat and targeting, ship and crew management, stores, maps, events, and other gameplay systems.
The mod works with FTL's real game state and mechanics rather than replacing the game with a separate simplified interface.
## Supported Version
FtlAccess 1.0 currently supports:
* FTL: Advanced Edition 1.6.22
* Windows x86 GOG release
* The unmodified core game
* Advanced Edition content enabled or disabled
* NVDA
Currently unsupported:
* Hyperspace
* Multiverse
* Modified FTL executables
* Other major gameplay overhauls
* Unknown or modified game-data files
The installer checks the game before installation and refuses to modify unsupported copies.
## Main Features
FtlAccess provides screen-reader access to:
* Main menus and dialogs
* Event text and choices
* Ship status and active problems
* Crew
* Rooms and doors
* Systems and subsystems
* Weapons and Autofire
* Drones
* Enemy ship information
* Weapon targeting
* Teleporter, Mind Control, and Hacking targeting
* Combat events and damage
* Beacon and sector maps
* Stores
* Ship upgrades
* Equipment
* Crew management
* Jump controls
* Ship information
* Accessibility settings
## Installation
### Requirements
You need:
* FTL: Advanced Edition for Windows
* NVDA
* The FtlAccess installer
### Install
1. Start the FtlAccess installer.
2. Select the main FTL folder containing `FTLGame.exe` and `ftl.dat`.
3. Listen to the detected game version and installation summary.
4. Confirm the installation.
The installer verifies the game executable and data before modifying anything.
If the game is unsupported, modified, or conflicts with another loader, installation stops without changing the FTL folder.
### Start FTL
Start NVDA first, then launch FTL normally.
If FtlAccess loads successfully, the first menu announcement will begin with:
`FTL accessibility loaded.`
The currently focused menu item follows the startup message.
## Basic Controls
Most accessible screens use the same controls:
| Key            | Action                                            |
| -------------- | ------------------------------------------------- |
| `Up / Down`    | Move through items                                |
| `Left / Right` | Change tabs, views, values, or related selections |
| `Enter`        | Activate or perform the selected action           |
| `Space`        | Read complete details or the visible tooltip      |
| `Escape`       | Cancel or return                                  |
| `Home / End`   | First or last item where supported                |
| `Tab`          | Open Ship Review during gameplay                  |
| `F12`          | Open the FtlAccess accessibility menu             |
Instructions are spoken when many screens open.
FTL's normal configurable gameplay hotkeys continue to work.
## Ship Review
Press `Tab` during normal gameplay to open Ship Review.
FTL pauses while Ship Review is open.
From here you can access:
* Ship Status
* Active Problems
* Systems and subsystems
* Jump
* Crew
* Rooms and doors
* Weapons and Autofire
* Drones
* Enemy Ship
* Ship Info
Use `Up / Down` to browse and `Enter` to open a section.
`Space` reads complete information about the focused item.
## Crew, Rooms, and Doors
### Crew
The Crew section lets you:
* Browse every crew member
* Select one or multiple crew members
* Read health and skill information
* Prepare crew for movement
### Rooms
The Rooms section exposes the real rooms on your ship.
You can:
* Browse rooms
* Send selected crew to a room
* Check oxygen
* Check fires and breaches
* Review occupants
* Open connected doors
Movement feedback identifies which crew members moved and, when FTL provides the information, why another crew member could not move.
### Doors
Connected doors and external airlocks can be browsed and opened or closed directly.
## Weapons and Drones
The Weapons section exposes your real weapon slots and Autofire state.
You can:
* Browse weapons
* Power or depower weapons
* Begin targeting
* Toggle Autofire
* Read the game's complete weapon tooltip
The Drones section provides similar access to installed drone slots, including powering and deploying supported drones.
## Targeting
FtlAccess provides structured access to FTL's different targeting systems.
Supported targeting includes:
* Standard weapons
* Bombs
* Beam weapons
* Teleporter
* Mind Control
* Hacking
Standard weapons can target enemy rooms directly.
Beam targeting allows you to choose the beginning and ending points of the beam path, with spoken information about the projected path.
Other systems expose the appropriate ships, rooms, or crew required by the original FTL mechanic.
## Combat
Combat feedback can announce important events such as:
* Weapon launches
* Hits and misses
* Projectile interception
* Hull damage
* System damage
* Shield loss and recharge
* Fires
* Breaches
* Oxygen danger
* Vacuum paths
* Crew danger and recovery
* Healing
* Crew deaths
* Hostile boarding
* Drone state
* Visible resource changes
Busy combat messages are queued separately so unrelated events are less likely to collapse into a single screen-reader announcement.
### Active Problems
From Ship Status, open Active Problems to review current dangers such as:
* Fires
* Breaches
* Vacuum paths
* Disabled systems
* Crew members in danger
## Star Map
FtlAccess provides keyboard access to both the beacon map and sector map.
You can:
* Browse reachable destinations
* Browse other visible beacons
* Read beacon connections and details
* Travel to a selected destination
* Browse reachable sectors
* Select the next sector
The map uses the real FTL navigation state.
## Store
Stores can be explored without purchasing or selling items accidentally.
You can:
* Browse everything currently shown
* Switch between Buy and Sell
* Change Store pages
* Read complete item information
* Buy items
* Repair the ship
* Sell equipment
* Review current Store resources
Selling uses a confirmation step so simply exploring the list cannot immediately sell an item.
## Ship Info
Ship Info exposes FTL's normal:
* Upgrades
* Crew
* Equipment
You can review and interact with these systems using keyboard navigation and spoken details.
This includes upgrading systems, managing crew actions, and moving equipment between supported locations.
## Events and Dialogs
When an event appears, FtlAccess reads the visible event text and available choices.
Use:
* `Up / Down` to review choices
* `Space` to repeat the event
* `Enter` to choose
* `Escape` where the game allows cancellation
Visible requirements, disabled choices, rewards, and costs are included when FTL exposes them.
Text-entry dialogs also support accessible typing and character review.
## FtlAccess Menu
Press `F12` while FTL is running to open the accessibility menu.
Use:
* `Up / Down` to browse
* `Left / Right` or `Enter` to change supported options
* `Space` to read details
* `Escape` or `F12` to close
## Troubleshooting
### No Speech
Make sure NVDA is running before starting FTL.
If speech still does not start, run:
`FtlAccessCompatibility.exe`
from the main FTL folder and read the result.
### Unsupported or Modified Game
Do not force FtlAccess to load on an unsupported game build.
Use an official unmodified copy of the exact version supported by the current FtlAccess release.
### Existing Loader Conflict
FtlAccess 1.0 is not designed as a Hyperspace or Multiverse add-on.
The installer will refuse to overwrite conflicting loader files.
## Diagnostic Log
If you need to report a problem:
1. Press `F12`.
2. Enable Diagnostic speech log.
3. Reproduce the problem.
4. Quit FTL normally.
5. Find `FtlAccess.log` in the main game folder.
The log records requested accessibility announcements.
It may contain ship names, crew names, profile names, or other custom text, so review it before sharing.
For game-version detection problems, use `FtlAccess-Compatibility.txt`.
Please do not share `FTLGame.exe`, `ftl.dat`, save files, or other copyrighted FTL files.
## Uninstallation
1. Close FTL.
2. Open the `FtlAccess` folder inside the main FTL directory.
3. Run `Remove FtlAccess.exe`.
The remover only removes files installed by FtlAccess.
It does not modify the original FTL executable, game data, saves, or profiles.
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
