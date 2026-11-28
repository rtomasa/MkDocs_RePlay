# RePlay Native Games

RePlay Native Games brings GameMaker, ScummVM, and native game ports into one library under `roms/native_games` on **Raspberry Pi 4 and 5**.

Enable `REPLAY OPTIONS > VISIBILITY > SHOW NATIVE GAMES` to display Native Games and ScummVM in the main menu. This option is On by default. The separate `roms/scummvm` system remains available on all supported Pi models.

GameMaker and ScummVM are available in public builds. The newly added **Duke Nukem II** and **Castle of Illusion** ports are exclusive to **Patreon Insiders** and require a valid RePlay Insider token. [RePlayOS on Patreon](https://patreon.com/RePlayOS)

## GameMaker games

1. Copy the required `AnyGM.ini` file from the RePlayOS BIOS pack into `bios/AnyGM.ini` on your selected storage unit. The BIOS pack for RePlayOS 2.2.15 is `replay_bios_v18.zip`.
2. Copy your compatible GameMaker game files into `roms/native_games`.
3. For a game packaged as a ZIP archive, rename the extension from `.zip` to `.zgm`, for example `My Game.zip` to `My Game.zgm`. Keep the ZIP contents intact; AnyGM loads the archive directly.
4. Open **RePlay Native Games** and select the game.

Supported GameMaker extensions are `.win`, `.droid`, `.unx`, `.ios`, `.port`, `.apk`, `.yyp`, `.yyz`, `.gmd`, `.gmk`, `.gm6`, `.gm81`, `.exe`, `.anygm`, and `.zgm`. These formats select the AnyGM core automatically. Compatibility depends on the game and its GameMaker version; a supported extension does not guarantee that every game runs.

RePlay uses CPU scene rendering by default. CRT adjustment is enabled for CRT output and disabled for LCD output, providing 4:3 CRT and 16:9 LCD defaults.

## ScummVM games

Copy `.scummvm` or `.svm` launchers with their game data, or `.zsvm` game archives, into `roms/native_games`. RePlay automatically selects the ScummVM core. See the [ScummVM guide](scummvm.md) for launcher placement, archive preparation, game names, and music configuration.

ScummVM games use the same interface defaults in Native Games and in the separate ScummVM system.

To display full game titles, use the **Filename ID** from the [ScummVM Game ID mappings](scummvm_db.md) before `.scummvm`, `.svm`, or `.zsvm`, for example `scumm_monkey.zsvm`. IDs use `engine_gameid` format; the engine prefix is required for ambiguous bare IDs, such as `ags_abduction.svm` and `glk_abduction.svm`. Unambiguous bare Game IDs remain supported.

## Duke Nukem II

Look for a prepackaged RePlayOS version of **Duke Nukem II** in a community game pack. Copy the `.zdkn` file into `roms/native_games`, then select the game in **RePlay Native Games**.

## Castle of Illusion

Look for a prepackaged RePlayOS version of **Castle of Illusion** in a community game pack. Copy the `.zcoi` file into `roms/native_games`, then select the game in **RePlay Native Games**.

All game ports use game assets customized for RePlayOS. Choose packages prepared specifically for these ports.

See [Native Game Features](native_game_ports.md) for details on display modes, controls, and saves.
