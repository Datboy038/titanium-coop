# Titanium Co-op

Two-player co-op for **Prototype (2009)**. A second player joins the open world with his
own character, camera and HUD — on the same PC (second monitor or split screen) or online
through Steam Remote Play Together, where your friend only needs Steam and a controller.

Free roam and the story missions are playable together. **This is a beta.**

## Features

- Player 2 has his own camera, HUD, minimap, powers, disguises and vehicles
- His own window on a second monitor, or split screen
- Online through Steam Remote Play Together (only the host needs the game)
- Story missions playable together; player 2 follows the host through mission teleports
- Each player has his own pause menu, with a "go to the other player" option

## Requirements

- Prototype (Steam version), a clean game folder with no other gameplay mods
- PrototypeFix (install it and start the game once first)
- A controller for player 2
- For online play: one other Steam game you own that supports Remote Play Together

## Install

1. Install PrototypeFix and start the game once.
2. Download the latest release and copy everything from the zip into the Prototype game folder.
3. Run `Install_Coop.bat`.
4. Start the game, load a save, press **F9**. Player 2 plays on a controller.

Full steps, controls, online setup and known issues are in `README_Titanium_Coop.txt` inside the zip.

**Known issue (0.19.72):** a controller may not join while the online view (F5) is on. Hold Start / View
to give out the controllers *before* pressing F5, or press F5 to switch the view off for a moment, join, and press F5 again.

## A note on antivirus warnings

The mod changes the game's code in memory to add co-op, and the Remote Play starter launches
the game — both look unusual to automatic virus scanners, so a few may flag `titanium.asi` or
`TitaniumRemotePlay.exe`. Neither file contains any network code.

## Downloads

See the [Releases](../../releases) page.

## Credits

Titanium Co-op by **datboy**. Built on PrototypeFix and the Ultimate ASI Loader.
Prototype is © its respective owners. This mod contains no game data of its own.
