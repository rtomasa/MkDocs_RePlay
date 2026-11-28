# ScummVM

Place games in `roms/scummvm`. ScummVM is available on all supported Pi models. Enable `REPLAY OPTIONS > VISIBILITY > SHOW NATIVE GAMES` to show it in the main menu. This option is On by default.

On Raspberry Pi 4/5, you can also keep ScummVM games in `roms/native_games`. See [RePlay Native Games](native_games.md).

## Game launcher files

ScummVM supports `.svm` and `.scummvm` launcher files. Create an empty file with either extension inside the folder containing the game's data. ScummVM detects the game from that folder's contents.

For example:

```text
roms/scummvm/
└── tentacle/
    ├── scumm_tentacle.svm
    └── ...game data files...
```

The launcher filename can be anything. Using a recognized filename ID in `engine_gameid` format, such as `scumm_tentacle.svm`, also lets RePlay display the full game title. To specify the game inside the launcher, write the game ID or an engine-qualified ID such as `scumm:tentacle` on the first line.

## Compressed games (.zsvm)

You can launch a game directly from a ZIP archive by renaming its extension from `.zip` to `.zsvm`. For example, `scumm_monkey.zip` becomes `scumm_monkey.zsvm`. RePlay's file browser accepts `.zsvm` for ScummVM archives.

Keep one game's data at the archive root or inside a single containing folder, preserving its subdirectories. Archives containing several separate game folders are not searched recursively. ScummVM detects the game from the archive contents, so an empty launcher file is not required inside the archive.

RePlay mounts the ZIP and reads uncompressed files on demand. Files compressed with Deflate are decompressed the first time they are opened and stay in RAM until the game closes. Use ZIP **Store** mode to avoid this memory cost.

RePlay saves changes to mounted game data in a separate writable folder and keeps the original ZIP intact. Moving or renaming the ZIP gives it a new writable folder. ScummVM save slots from archive launches use the `scummvm` subfolder of the frontend's save directory. Unpacked games launched through `.svm` or `.scummvm` use ScummVM's normal save settings.

## Game names in the browser

RePlay matches `engine_gameid` filename IDs without their extension, ignoring case. For example, `scumm_monkey.zsvm` displays as **The Secret of Monkey Island**.

See the [full ScummVM Game ID and name mappings](scummvm_db.md) to find the name to use for your game. Search by game title or ID, then use the **Filename ID** before `.scummvm`, `.svm`, or `.zsvm`.

The engine prefix is required when a bare Game ID is shared by several engines. For example, `ags_abduction.svm` displays as **Abduction**, while `glk_abduction.svm` displays as **Of Masters and Mistresses - Ep. 1: Abduction**. Use an underscore between the engine and game ID.

Unambiguous bare Game IDs remain supported for compatibility, so `monkey.zsvm` also displays as **The Secret of Monkey Island**.

This applies to `.scummvm`, `.svm`, and `.zsvm` files in both ScummVM and Native Games, including their entries in Favorites and Recents. Unknown IDs and ambiguous bare IDs keep their filename-based names. RePlay does not inspect launcher or archive contents to choose the displayed title, and it does not rename files or change launch paths.

## Interface defaults

RePlay defaults ScummVM's interface to **175% scale**, **16:9**, and **HD / 720** on both CRT and LCD, in both ScummVM and Native Games. You can adjust these values under **ScummVM interface** in the core options. They control the native dialogs independently of the game's display.

## About General MIDI music

For games that use General MIDI, ScummVM can use `bios/scummvm/extra/Roland_SC-55.sf2` when present. The default **Music device** and **GM device** settings are **Automatic**. See the [BIOS file list](addbios.md#minimum-bios-system-files).

## About Roland MT-32 music

ScummVM can emulate Roland MT-32 for supported games when compatible ROMs are present in `bios/scummvm/extra`. The preferred device is configurable under **MIDI and MT-32** in the core options. See the [BIOS file list](addbios.md#minimum-bios-system-files).

## Changing the MIDI soundfont manually

For games that support only General MIDI (GM), you can select a different soundfont instead of the default (and recommended) Roland SC-55.

To change the MIDI soundfont used by games, follow these steps:

1. Open the `scummvm.ini` file located in your BIOS folder.
2. Search for the `soundfont` parameter.
3. If the parameter is commented out with `;`, remove the `;`.
4. Set one of the four MIDI soundfonts available in the BIOS folder:

   ```ini
   soundfont=/media/<unit>/bios/scummvm/soundfonts/Roland_SC-55.sf2
   soundfont=/media/<unit>/bios/scummvm/soundfonts/GM_Roland.sf2
   soundfont=/media/<unit>/bios/scummvm/soundfonts/FluidR3_GM.sf2
   soundfont=/media/<unit>/bios/scummvm/soundfonts/UHD3.sf2
   ```
5. Replace `<unit>` with `sd`, `usb`, `nfs`, or `nvme`, depending on the storage device in use.
6. Save the file and restart the game.

**NOTE**: You may copy additional soundfont files into the same directory if you wish to use them.
