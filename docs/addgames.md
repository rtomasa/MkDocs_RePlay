# Adding Games

Before playing games, you must copy them to your MicroSD, USB, or NFS.

## Choose Storage Device

RePlayOS automatically creates the required folder structure once the desired storage device is selected from the system options. Follow these steps to select your storage device from `REPLAY OPTIONS > SYSTEM > STORAGE`:

* `INTERNAL SD CARD`: This is an exFAT partition created and expanded on the first boot, already prepared for use.
* `EXTERNAL USB DRIVE`: Select this option if you want to use a pendrive or USB unit. Avoid mechanical drives, especially non-powered ones, to prevent power and performance drops. The unit must be manually formatted in FAT32 or exFAT before plugging it into the Raspberry Pi.
* `INTERNAL NVME DRIVE`: This option makes use of the Raspberry Pi 5 PCIe NVMe M.2 interface for storage. The unit must be manually formatted in FAT32 or exFAT before using it with the Raspberry Pi.
* `NETWORK NFS SHARE`: Select this option to use your own server share. Ensure the unit has read/write rights for the system to create folders and files, and that **NFS v4** is supported.

Once you have selected the desired storage device and the folder structure is in place, you can proceed with transferring your games.

### Keep user data on the local SD card

If your ROM library is on an NFS share or another shared storage unit, open `REPLAY OPTIONS > SYSTEM > DATA LOCATION` and choose `LOCAL SD`. This keeps saves, save states, captures, input mappings, core/game settings, and skins on `/media/sd` while ROMs, BIOS files, favorites, and recents continue to use the selected storage unit.

Changing this option does not copy, merge, or delete existing files. Playtime statistics are always stored on the local SD card.

### A Note About NFS Share

The NFS share must be configured manually in the `replay.cfg` file located at `/media/sd/config/replay.cfg`.

The **NFS server** is the IP address of the machine exporting the share, and the **NFS share** is the exported directory path on that server **where ROM files will be stored**. This directory must exist and be writable by the system.

```python
nfs_server = "192.168.X.X"
nfs_share = "/export/share"
```

After restarting the system, you can verify the configuration under
`REPLAY OPTIONS > INFORMATION > NFS SERVER / NFS SHARE`.

## Transfer ROMs Over the Network via SFTP

SFTP (Secure File Transfer Protocol) is used to access and transfer files over the network.

Before connecting from your PC to RePlayOS, you need to know its IP address. If you have plugged in a network cable, you can find your IP from `REPLAY OPTIONS > INFORMATION > ETHERNET IP`.

You will need an SFTP client program to connect to RePlayOS. Popular tools for accessing via SFTP are:

* [Filezilla](https://filezilla-project.org/)
* [WinSCP](https://winscp.net/eng/download.php)

If your main host PC uses a Linux distribution, you don't need any specific client program (as shown in the screenshots below).

Use your RePlayOS IP address and port 22 to connect. The credentials are: `root / replayos`.

In the example below, we are copying a SEGA Master System game to the corresponding `/roms/sega_sms/` folder:

![sftp_01](img/sftp_01.png)
![sftp_02](img/sftp_02.png)

## Transfer ROMs to the MicroSD

You can turn off your Raspberry Pi, remove the MicroSD card, and plug it into your computer to transfer ROMs. An exFAT partition named `replay` will be available from your file browser.

## Supported File Formats

Please check the supported file formats for ROMs and CD images from the [Compatibility Matrix](systems.md#compatibility-matrix).

Note that to save RAM and improve boot times, RePlayOS only supports compressed `zip` files for a limited number of systems.

## Native Games and ScummVM

[RePlay Native Games](native_games.md) uses `roms/native_games` on Raspberry Pi 4/5. GameMaker ZIP archives use `.zgm` and require `bios/AnyGM.ini` from `replay_bios_v13.zip`.

[ScummVM](scummvm.md) uses `roms/native_games` or `roms/scummvm` on all supported Pi models. Launch `.scummvm`, `.svm`, or `.zsvm` files directly. Rename ZIP game archives to `.zsvm`.

For information about M3U multi-disc support please check [M3U Multi-Disc Management](m3u.md) from the advanced Wiki section.
