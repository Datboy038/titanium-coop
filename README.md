# Titanium Co-op

Two-player co-op for **Prototype (2009)**. A second player joins the open world with his
own character, camera and HUD — on the same PC (second monitor or split screen) or online
through Steam Remote Play Together, where your friend only needs Steam.

Free roam and the story missions are playable together. **This is a beta.**

## Features

- Player 2 has his own camera, HUD, minimap, powers, disguises and vehicles
- His own window on a second monitor, or split screen
- Online through Steam Remote Play Together (only the host needs the game)
- **New in 0.20.0:** an online friend can play on his own keyboard + mouse, or on a controller
- One-press join: START on a controller or ENTER on a keyboard; player 2 can leave and come back
- Story missions playable together; player 2 follows the host through mission teleports
- Each player has his own pause menu, with a "go to the other player" option
- In-game chat (Y)

## Requirements

- Prototype (Steam version), a clean game folder with no other gameplay mods
- PrototypeFix (install it and start the game once first)
- Same PC: a controller for at least one of the two players (the PC has one keyboard + mouse)
- For online play: one other Steam game you own that supports Remote Play Together

## Install

1. Install PrototypeFix and start the game once.
2. Download the latest release and copy everything from the zip into the Prototype game folder.
3. Run `Install_Coop.bat`.
4. Start the game and load a save. Player 2 joins with one press: **START** on his controller or
   **ENTER** on his keyboard.

Full steps, controls, online setup and known issues are in `README_Titanium_Coop.txt` inside the zip.
Online play needs a short one-time setup, explained in `Remote_Play\HOW_TO_REMOTE_PLAY.txt`.

**Note (0.20.0):** the keyboard + mouse friend is new and lightly tested. What has not been tried yet
is listed under KNOWN ISSUES in the README inside the zip.

## A note on antivirus warnings

The mod changes the game's code in memory to add co-op, reads the keyboard and mouse for player 2,
and the Remote Play starter launches the game — all of that looks unusual to automatic virus
scanners, so a few may flag `titanium.asi` or `TitaniumRemotePlay.exe`. The mod does not connect
to the internet; for an online session it talks to the Steam program on your own PC to receive
your friend's input.

## Downloads

See the [Releases](../../releases) page.

## Credits

Titanium Co-op by **datboy**. Built on PrototypeFix and the Ultimate ASI Loader.
Prototype is © its respective owners. The mod contains no game data except two changed game files
(player 2's death without the game-over sequence, and the co-op rows in the pause menu).
