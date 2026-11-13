# RetroTV

**RetroTV** is a libretro core that brings a classic cable TV experience to RePlayOS. Load your own IPTV playlist, switch channels with your gamepad, and browse a TV guide, complete with retro tuning effects and CRT-friendly video output.

!!! info "Project author"
    RetroTV was created by [chris-skitch](https://github.com/chris-skitch){ target=_blank rel="noopener" }. It is independently developed and maintained.

!!! note "Requirements"
    RetroTV requires **RePlayOS 2.1.0 or newer on a Raspberry Pi 5**, internet access, and your own IPTV playlist.

<div class="companion-showcase">
  <div class="video">
    <iframe
      src="https://www.youtube.com/embed/OCvExU21ayg"
      title="RetroTV showcase"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      loading="lazy"
      allowfullscreen>
    </iframe>
  </div>
</div>

<div class="companion-actions" markdown>
  [Visit the RetroTV project](https://github.com/chris-skitch/retrotv-libretro){ .md-button .md-button--primary target=_blank rel="noopener" }
  [View releases](https://github.com/chris-skitch/retrotv-libretro/releases){ .md-button target=_blank rel="noopener" }
</div>

## What you can do

- Watch channels from an M3U playlist, including Dispatcharr and Tunarr sources.
- Browse current and upcoming programmes using an XMLTV guide.
- Use CRT-friendly 4:3 output, with an optional 240p mode.
- Pause live playback and resume, or return to the live broadcast.
- Adjust picture zoom, audio tracks, volume levelling, and a sleep timer.
- Change channels from a phone or through Zaparoo integration.

## Installation

Connect to your Raspberry Pi through SSH and run the official RetroTV installer:

``` sh
ssh root@replay.local
curl -fsSL https://raw.githubusercontent.com/chris-skitch/retrotv-libretro/main/install.sh | bash
```

If `replay.local` cannot be resolved, use your Raspberry Pi's IP address instead.

Alternatively, copy the project's [retrotv_update.sh script](https://github.com/chris-skitch/retrotv-libretro/blob/main/replayos/retrotv_update.sh){ target=_blank rel="noopener" } into `roms/_extra/` on your RePlayOS storage, then run it from **EXTRAS**.

The installer registers **RetroTV** as an external system, creates its initial playlist configuration, adds update and uninstall scripts to **EXTRAS**, and restarts RePlayOS.

## First setup

1. Open `retrotv/playlist.txt` on your RePlayOS storage.
2. Add your M3U playlist URL or the full path to a local `.m3u` file on the first non-comment line.
3. If your playlist does not include a guide URL, optionally add an `epg=` line pointing to an XMLTV guide.
4. On the TV, open the **RetroTV** system, then select **RetroTV** inside it.

For example:

``` text
https://example.org/channels.m3u
epg=https://example.org/guide.xml.gz
```

Replace these example addresses with your own playlist and guide. If RetroTV does not appear, enable **Show external systems** under **Visibility** in RePlayOS.

## Basic controls

Button names follow an Xbox-style gamepad.

| Button | Action |
| --- | --- |
| Up / Down or R / L | Next / previous channel |
| A | Show the programme banner |
| B | Return to the previous channel |
| Start | Open the TV guide |
| Select | Open the channel list |
| X | Open the quick settings menu |
| Y | Toggle picture zoom |
| R2 | Pause or resume playback |
| L2 | Return to live playback |

## Updates and further information

Use **EXTRAS > retrotv_update.sh** to update, or **EXTRAS > retrotv_uninstall.sh** to remove RetroTV. Updates are also available from RetroTV's **X > Update > Install** menu when a newer version is detected.

For full settings, dual-screen setup, phone remote control, and troubleshooting, see the [official RetroTV documentation](https://github.com/chris-skitch/retrotv-libretro#readme){ target=_blank rel="noopener" }.
