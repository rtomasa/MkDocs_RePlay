# ScummVM

Place games in `roms/scummvm`. ScummVM is available on all supported Pi models. Enable `REPLAY OPTIONS > VISIBILITY > SHOW PORTS` to show it in the main menu; this option is On by default.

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

The launcher filename can be anything. Using a recognized filename ID in `engine_gameid` format, such as `scumm_tentacle.svm`, also lets RePlay display the full game title.

## Compressed games (.zsvm)

You can launch a game directly from a ZIP archive by renaming its extension from `.zip` to `.zsvm`. For example, `scumm_monkey.zip` becomes `scumm_monkey.zsvm`. RePlay's file browser accepts `.zsvm` for ScummVM archives.

Keep one game's data at the archive root or inside a single containing folder, preserving its subdirectories. Archives containing several separate game folders are not searched recursively. ScummVM detects the game from the archive contents, so an empty launcher file is not required inside the archive.

The core reads the archive without extracting it to disk. Large archived data files can require substantial RAM. If a game needs writable data or does not work from an archive, use an unpacked game folder with a `.svm` or `.scummvm` launcher instead. Saves use the configured save directory.

## Game names in the browser

RePlay's internal naming database contains 12,640 ScummVM mappings using `engine_gameid` filename IDs. It matches the filename without its extension, ignoring case: `scumm_monkey.zsvm` displays as **The Secret of Monkey Island**.

See the [full ScummVM Game ID and name mappings](scummvm_db.md) to find the name to use for your game. Search by game title or ID, then use the **Filename ID** before `.scummvm`, `.svm`, or `.zsvm`.

The engine prefix is required when a bare Game ID is shared by several engines. For example, `ags_abduction.svm` displays as **Abduction**, while `glk_abduction.svm` displays as **Of Masters and Mistresses - Ep. 1: Abduction**. Use an underscore between the engine and game ID.

The 12,412 unambiguous bare Game IDs remain supported for compatibility, so `monkey.zsvm` also displays as **The Secret of Monkey Island**.

This applies to `.scummvm`, `.svm`, and `.zsvm` files in both ScummVM and Native Games, including their entries in Favorites and Recents. Unknown IDs and ambiguous bare IDs keep their filename-based names. RePlay does not inspect launcher or archive contents to choose the displayed title, and it does not rename files or change launch paths.

## Interface defaults

RePlay defaults ScummVM's interface to **16:9** and **HD / 720** on LCD, and **4:3** and **SD / 480** on CRT in both ScummVM and Native Games. These settings control ScummVM dialogs and its launcher, independently of the game's own display.

## About General MIDI music

By using the above configuration, the system will automatically use Roland SC-55 music when the [additional required BIOS files](addbios.md#minimum-bios-system-files) are present and the game supports it. No additional configuration is required.

## About Roland MT-32 music

By using the above configuration, the system will automatically use Roland MT-32 music when the [additional required BIOS files](addbios.md#minimum-bios-system-files) are present and the game supports it. No additional configuration is required.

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
