# Native Game Features

Duke Nukem II and Castle of Illusion are available to Patreon Insiders. See [Native Games Setup](native_games.md) for package formats and installation.

## ScummVM

- Loads `.zsvm` games from archives mounted by RePlayOS. RePlay persists changes to game files and caches opened Deflate-compressed files in RAM until the game closes. See [ScummVM Setup](scummvm.md#compressed-games-zsvm).
- Supports `.scummvm` and `.svm` launchers. Empty launchers automatically detect the game in their folder.
- Keeps ScummVM’s native **Save**, **Load**, and game-specific **Options** dialogs. RePlay handles game selection and reports startup errors.
- Adds a built-in **Classic** theme with antialiased rendering and adjustable interface scale, aspect ratio, and resolution. Closing a dialog restores the game’s display geometry.
- Adds a **Game language** option based on the installed game files. Language changes apply after restarting the game.
- Adds separate live controls for **music**, **sound effects**, and **speech** volume, plus frontend settings for subtitles, MIDI, and MT-32.
- Adds a configurable **native autosave interval**, set to **5 minutes** by default for games whose engines support autosave. Games launched from mounted directories keep their save slots under the frontend’s save directory.
- Fixes an ARM64 coroutine register preservation issue.

## Duke Nukem II

- Runs at **60 FPS** with the original gameplay timing. Uses **640 × 480 (4:3)** and supports **854 × 480 (16:9)** in Enhanced mode. RePlay enables widescreen by default on LCD and disables it on CRT.
- Offers **Classic** and **Enhanced** gameplay, with optional motion smoothing and widescreen HUD layouts in Enhanced mode.
- Supports gamepad navigation, frontend button remapping, and keyboard controls. Includes an in-game gamepad Help page and controller input for high-score names.
- Plays the original animated intro with gamepad skip controls and a **Skip intro** core option.
- Adds independent **Screen shake**, **Screen flashes**, and **Controller rumble** settings. Earthquakes, heavy landings, and major explosions trigger full-strength rumble, including the shootable doors in the first level.
- Provides separate **music** and **sound effects** volume controls, plus **Sound Blaster**, **AdLib**, and **Combined** sound effect modes.
- Supports native save slots, in-game quick saves, and frontend checkpoints that can be loaded after reopening the game. Frontend checkpoints resume at the start of the saved level.

## Castle of Illusion

- Replaced mobile touch prompts with gamepad hints.
- Defaults to **60 FPS** and offers the original **30 FPS** mode. Restart the game after changing the frame rate.
- Supports **16:9** and **4:3** at **360p, 540p, and 720p**. RePlay defaults to **16:9 at 720p** on LCD and **4:3 at 540p** on CRT.
- Added support for reading game files directly from a mounted `.zcoi` archive.
- Added a **Loading…** screen before the game engine starts.
- Improved audio pacing during level transitions by yielding between loading operations and requesting extra audio buffering on supported frontends.
- Sped up compressed texture uploads on Raspberry Pi.
- Removed mobile publisher and web support text and links from the title menu.
- Shortened core shutdown by giving game workers a shared deadline.
- Saves progress automatically during normal shutdown. Experimental frontend save slots reload the level at its last in-game checkpoint, or at its normal starting point if there is no checkpoint.
