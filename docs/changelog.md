# Changelog

# v2.2.5
- [X] Created new replay_bios_v13.zip pack:
    - Added the required GameMaker `AnyGM.ini` file
- [X] Updated Credits (special thanks to Antonio Abad and Chris Skitch)
- [X] Added Insider-only `RePlay Native Games` using `roms/native_games` for Raspberry Pi 4/5, supporting:
    - GameMaker games (`.zgm` ZIP archives, with 4:3 CRT and 16:9 LCD defaults)
    - ScummVM games (`.scummvm`, `.svm`, and `.zsvm` files)
- [X] Added `.zsvm` support in `roms/scummvm` and removed ScummVM M3U shortcuts; launch `.scummvm`, `.svm`, or `.zsvm` files directly
- [X] Added an internal ScummVM naming database with 12,640 `engine_gameid` mappings, displaying full game names for matching ScummVM filenames in `roms/scummvm` and `roms/native_games`, including Favorites and Recents; engine prefixes resolve ambiguous game IDs, and 12,412 unambiguous bare IDs remain supported. See the [full filename ID mappings](scummvm_db.md)
- [X] Added a Ports category for ScummVM and Native Games in `Visibility > Show ports`
- [X] Added support for libretro asynchronous audio required by some port game engines
- [X] Fixed empty setting value menus in System settings for external and other cores that provide v2 options without categories

# v2.1.0
- [X] Removed the Insider requirement for the experimental Vulkan renderer and Nintendo GameCube, Nintendo Wii, and Arcade Triforce (Dolphin) cores on Raspberry Pi 5; these cores still require Vulkan, and Sony PlayStation 2 remains Insider-only
- [X] Added `ANALOG FILTER` with RGB, S-Video and Composite modes, and dynamic Dither Blending for pixel-pattern transparencies; supports NTSC/PAL content across systems, consistent colour levels, non-integer scaling and independent display effects without changing core options
- [X] Improved `DISPLAY FILTER` (previously `SCANLINES`) with new effects (Scanlines Light/Medium/Strong/Maximum, CRT TV, LCD Grid Dark/Light, LCD RGB/BGR, LCD DMG) with native-pixel alignment across output resolutions, non-integer scaling, brightness-adaptive scanlines, filtering to reduce moiré, and core-palette preservation in LCD modes
- [X] Added support for external libretro systems (check the official website for detailed information)
- [X] Added `Visibility > Show external systems` below `Show handhelds` (On by default), with a distinct PICO-8 extended orange folder icon for external systems
- [X] Added `type=folder` to the configuration REST API to read and update the active game's folder settings, matching the UI's folder scope
- [X] Added `screen_type` to the REST API status response to report the active CRT/LCD mode, including when using automatic detection
- [X] Added the `delete_config` REST API endpoint to delete system, folder, and game settings files without resetting running settings, with optional target guards against system/game changes
- [X] Fixed failed game launches creating or reordering entries in Recents, including launches from Favorites and remote control
- [X] Fixed core-loading failures to report missing dependencies or entry points and return to the menu, and ensured core save directories exist before use
- [X] Fixed keyboard input crashes after switching from MAME to FBNeo or another core that does not register a keyboard callback

# v2.0.60
- [X] Added automatic gameplay screenshots when saving states, so now Save/Load state menus show the selected slot's screenshot above the list
- [X] Added slot numbers alongside timestamps in Save/Load state menus, including empty slots
- [X] Changed live CRT horizontal size/shift to apply generated timings without rebuilding DRM/GBM/EGL, with confirmation after application and exact timing rollback
- [X] Changed system settings, core options, and system input value lists to open with the cursor on the currently configured value and display its page
- [X] Changed `TRACK PLAY TIME` moved from `SYSTEM` into `PLAY STATS` and renamed it `TRACK PLAY STATS` so tracking can be enabled or disabled alongside its statistics
- [X] Fixed identical controllers without serial numbers claiming each other's saved player assignments; assignments now use their physical USB paths
- [X] Fixed long system option values, including the Information page time server URL, to scroll when selected while keeping their labels readable
- [X] Fixed Save/Load state list navigation to return to the first page when moving down past the last slot

# v2.0.59
- [X] Added `Screenshot UI` in System options to include or exclude the interface, notifications, and achievement overlays in screenshots (Off by default)
- [X] Added RePlay custom options inside a `RePlay options` submenu at the end of System settings
- [X] Added per-system multi-screen overrides to the RePlay options submenu
- [X] Added an updated version of the Atari Jaguar CD core including support for CHD format
- [X] Fixed the default background style to `Scrolling`
- [X] Removed the background animation toggle and replaced with a `Static` a new background style

# v2.0.58
*Used for internal development testing*

# v2.0.57
- [X] Fixed Update package download messages to show completed OTA downloads, then `Rebooting...`, before restarting

# v2.0.56
- [X] Fixed Update package download counts

# v2.0.55
- [X] Added persistent `config.user.txt` for custom boot settings that survive system updates
- [X] Added package download counts to the Updates page as `Downloading X/Y`
- [X] Fixed duplicate recent game entries when launching the same game from Favorites and its directory

# v2.0.54
- [X] Changed controller assignment to use the UI OK/Cancel buttons and respect the UI A/B swap setting
- [X] Changed CRT horizontal size and shift to apply live with confirmation and automatic rollback
- [X] Fixed interactive input and confirmation prompts to remain visible while pending and display results immediately
- [X] Fixed CRT video rebuilds to use the generated calibration timing instead of a matching EDID mode
- [X] Fixed Alpha Player to use consistent NTSC/PAL timing profiles during loading, live changes, and hotplug recovery

# v2.0.53
- [X] Added direction labels to X and Y stick axis mappings for both sticks
- [X] Added shared game and Ambiscan shader effects between OpenGL ES and Vulkan
- [X] Changed PSX default options to improve emulation accuracy
- [X] Changed explicit OSD messages to replace the current message immediately
- [X] Fixed the missing libchdr frontend dependency that prevented CHD images from working with RetroAchievements
- [X] Fixed Raspberry Pi GPU frequency reporting to show the configured maximum instead of the startup clock
- [X] Fixed explicit OSD messages to remain visible regardless of the log level

# v2.0.52
- [X] Completed a major overhaul of the RePlayOS base system:
    - Rebuilt OS images with Raspberry Pi's rpi-image-gen
    - Made it possible to upgrade offline by reflashing an existing RePlayOS v2 SD card with a compatible image while preserving the exFAT `replay` data partition
    - Packaged RePlayOS components as coordinated, versioned Debian packages
    - Added a dedicated, signed Debian package repository for safer OTA updates
    - Made OTA updates transactional, with offline installation and automatic recovery
    - Replaced wpa_supplicant with IWD for simpler Wi-Fi setup and automatic WPA security detection
- [X] Added custom forked Flycast core including the following improvements:
    - Enabled GLES 3.1 OIT (Order-independent transparency) AKA Alpha Sorting Per-Pixel
    - Optimized ARM64 framebuffer emulation paths (3.9x performance improvement)
- [X] Added an **Experimental Raspberry Pi 5** Vulkan engine for Vulkan and software-frame libretro cores:
    - Compiled Vulkan support into frontend binary while showing and enabling `Preferred renderer` only on Raspberry Pi 5
    - Retained OpenGL ES as the default and as the native path for OpenGL cores
    - Retained software-frame core rendering through the existing compositor
    - Preserved CRT modes, dual cloned displays, UI composition, and HDMI hotplug recovery
    - Preserved headless Vulkan core contexts across DRM/EGL monitor-topology rebuilds
    - Made native Vulkan-to-KMS composition implicit when Vulkan is selected
    - Added single- and dual-display LCD/CRT gameplay, direct atomic Switchres modesets, cloned/side-by-side/vertical/smart layouts, UI/overlay alpha composition, rotation, colour/gamma controls, video filters, lightgun flash, Ambiscan backgrounds, screenshots, and screen-saver rendering
    - Kept a Vulkan-to-GLES DMA-BUF bridge lazy and internal for genuine KMS/capability recovery, cached unchanged overlay uploads, and retained release-build CPU/GPU and presentation-latency profiling through `REPLAY_VULKAN_PROFILE=1`
- [X] Added experimental Nintendo GameCube, Nintendo Wii, and Arcade Triforce (Dolphin) cores, available on Raspberry Pi 5 when Vulkan is enabled
- [X] Added an experimental Sony PlayStation 2 (LRPS2) core, available only to Insiders on Raspberry Pi 5 when Vulkan is enabled
- [X] Added Atari Jaguar CD system on Raspberry Pi5
- [X] Added Nintendo Virtual Boy system as a standard console on all Raspberry Pi models
- [X] Created new replay_bios_v11.zip pack:
    - Added PS2 required bios
    - Added Jaguar CD required bios
    - Added GC required system files
- [X] Added frontend integration for the new RePlayOS OTA updater:
    - Added `REPLAY OPTIONS > UPDATES` with update status and last-check time
    - Added selectable `STABLE` and `TESTING` update channels
    - Added non-blocking update checks with live status refresh
    - Added background update preparation followed by automatic reboot into offline installation
    - Disabled update actions while an operation or scheduled transaction is active
- [X] Updated Alpha Player to v2.11.0:
    - Smoother video playback without periodic pauses, freezes, or frame shaking
    - More reliable seeking, with video and audio resuming together at the selected time
    - Improved playback and seeking for older MPEG, DivX, and Xvid videos
    - Automatic support for AVI files that use packed B-frames
    - Better recovery from damaged or inaccurate audio and video timestamps
    - Reduced unnecessary decoding work and buffer growth while seeking or pausing
    - Reduced verbose FFmpeg logging overhead in debug builds, especially for H.264 videos
- [X] Added custom PS3 DualShock/Sixaxis USB autopairing service
- [X] Added many UI/UX improvements and fixes:
    - [X] Added a new UI font:
        - Replaced the 5×5-pixel monospaced font with a custom, variable-width 4×5-pixel font
        - Improved readability
        - Allowed more text to fit on screen
        - Permanently enabled a 1-pixel black text shadow
    - [X] Improved the information area:
        - Added marquee scrolling for long information text
        - Added libretro core option category and definition descriptions to core System settings
        - Added system information in recents and favorites
        - Added prioritized notification queuing with live status/progress updates, repeated-message replacement and full libretro message handling
    - [X] Improved the default RePlay skin to provide better contrast
    - [X] Added several procedurally and animated generated background styles, selectable under `SYSTEM`
    - [X] Added targeted asynchronous UI jobs for directory scanning and metadata collection, image decoding and preview preparation, network/update work, slow storage or external-operations probing, and SDL device hotplug; a dedicated monitor handles joystick updates and a low-priority worker handles gamepad open/close while frontend state and controller configuration stay on the main thread
    - [X] Refreshed controller state continuously in the background, so games receive a recent, complete controller snapshot whenever they check input; this improves quick input reliability while keeping slow device updates out of gameplay.
    - [X] Added core-aware asynchronous savestate saving: state files are written atomically on a low-priority worker, cores that opt in through `RETRO_ENVIRONMENT_SET_SAVE_STATE_IN_BACKGROUND` can serialize off the main thread, and pending saves are drained safely during loads and shutdown
    - [X] Added hold-to-repeat volume adjustment using L2/R2 in the UI
    - [X] Fixed occasional blank notifications
    - [X] Fixed the frontend UI menu colors and transparency rendering black during PPSSPP movie playback
    - [X] Moved the Pi 5 add-on setting from its own `ADD-ONS` group to `SYSTEM`
    - [X] Option to show/hide files referenced by M3U playlists
- [X] Added new system options and features:
    - [X] Redesigned controller assignment and input mapping:
        - Added persistent `PLAYER 1`-`PLAYER 6` controller assignments that follow distinguishable controllers across restarts and USB port changes
        - Added per-player controller assignment, physical mapping, input testing and rumble testing; displaced controllers automatically move to the first free player slot
        - Added `RESET PLAYER ASSIGNMENTS` to restore automatic connection-order assignment
        - Added a default `AUTO` mode to `ALL USERS CONTROL UI`: P1 exclusively controls the UI while assigned, and the remaining players can control it when P1 is unavailable
        - Added live button/axis capture for game mappings and clearer `P1`–`P6` game-port forwarding, without changing UI controls
        - Added folder input profiles with `GAME > FOLDER > SYSTEM > DEFAULT` priority and a visible active-profile indicator
        - Added folder settings profiles with `GAME > FOLDER > SYSTEM > DEFAULT` priority and a visible active-profile indicator
        - Kept SDL database mappings separate from game profiles and fixed physical remapping names from changing player assignments
        - Fixed disconnected or remapped controllers resetting unrelated player mappings; each saved profile now keeps all six player ports together
        - Existing input profile files are not migrated and must be recreated
    - [X] Added live CPU and GPU usage to `REPLAY OPTIONS > INFORMATION`:
        - CPU usage reports the RePlay process load, where 100% represents one fully occupied CPU core and multithreaded cores can exceed 100%
        - GPU usage reports the RePlay process V3D load using the greater of the bin and render engine utilization
        - Usage sampling runs in a background worker only while the Information screen is open
    - [X] Added `REPLAY OPTIONS > LINK PLAY` for core-managed link-cable, wireless, serial, and LAN multiplayer
        - Supports menu-selectable host/client modes and LAN discovery, `replay.cfg`/REST configuration, compatibility checks, and disables time/state manipulation while connected
        - As of 21 August 2026, only Atari Jaguar and Nintendo DS cores support this link protocol
    - [X] Added new `REPLAY OPTIONS > PLAY STATS` option group:
        - Current Game Time = Time spent in the currently running game
        - Current Session Time = Total play time during the current RePlayOS session
        - Play Time This Week = Total play time during the current week
        - Total Play Time = Lifetime play time across all games
        - Games Played = Number of unique games launched
        - Total Sessions = Number of RePlayOS sessions
        - Average Session Time = Total play time ÷ sessions
        - Longest Session = Longest continuous RePlayOS session
    - [X] Added `REPLAY OPTIONS > SYSTEM > DATA LOCATION`:
        - `STORAGE UNIT` preserves the existing per-unit locations for skins, core/game settings, input mappings, saves, save states, and captures
        - `LOCAL SD` keeps those files under `/media/sd`, allowing multiple users to share an NFS (or any other storage device) ROM library while retaining independent local data
        - ROMs, BIOS, favorites, and recents continue to use the selected storage unit
        - Playtime remains local to the SD card, independent of the selected data location
        - Changing the option never copies, merges, or deletes existing data
        - Changing storage or data location now provides a five-second cancel window; after it expires, a running game is closed and the RePlay menu core is reloaded before storage is reconfigured
    - [X] Added live application of `VIDEO CONNECTOR`, `VIDEO MODE`, `MULTI SCREEN`, `LCD TYPE`, and `CRT TYPE` changes with a fixed three-second cancellation countdown before rebuilding the video stack
    - [X] Added immediate live application of `AUDIO OUTPUT` changes, preserving the current output and configuration when the requested device is unavailable
    - [X] Added `REPLAY OPTIONS > SYSTEM > WI-FI` to enable or disable Wi-Fi immediately and persist the choice across restarts
    - [X] Updated the Net Control REST API:
        - Added all play statistics to the `/api/v1/get_playtime` response, including Most Played Game and Most Played System
        - Removed the obsolete `wifi_mode` managed configuration option after the IWD migration
    - [X] Updated game menu button navigation when opening and closing the UI
- [X] Added fast-forward functionality (Select + R2)
- [X] Added a manually maintained arcade database for games missing from the generated MAME database:
    - Added Mushihime-Sama Matsuri Ver 1.5 (`matsuri15`)
    - Added DoDonPachi SaiDaiOuJou (`ddpsdoj`)
- [X] Added audio processing and frontend rendering optimizations
- [X] Updated gamecontrollerdb.txt
- [X] Replaced frontend-managed EEPROM installation with a read-only minimum-version warning
- [X] Changed the terminology from NRR (Native Refresh Rate) to GRR (Game Refresh Rate) to avoid confusion
- [X] Changed credits.json file location to avoid issues on clean ISO installations
- [X] Changed the default OS setting `force_turbo=1` to `core_freq_fixed=1`:
    - Fixed incorrect HDMI pixel-clock programming on Raspberry Pi 3
    - Fixed out-of-sync CRT and Game Refresh Rate (GRR) video modes
    - Fixes Pi4 USB3 power drops
    - Restored correct 60 FPS frame pacing on LCD displays
- [X] Fixed stale DRM/GBM scanout buffer ownership after hot-plugging from a CRT DAC to an HDMI LCD, which caused a black screen and repeated CRTC `Device or resource busy` page-flip errors when launching a game
- [X] Fixed some Flycast NAOMI games losing video and making the UI menu invisible after runtime AV geometry changes when threaded rendering was enabled
- [X] Fixed PSX displaying the advanced options when `VISIBILITY > ADVANCED SYSTEM SETTINGS` is disabled
- [X] Fixed PSX displaying BIOS information on boot when info logging is disabled
- [X] Fixed Neo Geo Pocket missing the CRT ambiscan default
- [X] Removed xbox_drv_installer.sh since it is not compatible with OTA updates and can break on kernel changes/updates

# v1.8.0

## Patreon Poll Winner

Selected by RePlayOS supporters through the Patreon feature poll and available to all users.

- [X] Reworked UI skins:
    - Replaced numeric skin slots with named skin folders and `skin.json` manifests
    - Added automatic custom skin discovery from the active SD, USB, NVMe or NFS unit
    - Added per-system `menu.png`, `selector.png` and `info.png` overrides
    - Added component-level fallback to the selected base skin and bundled RePlay skin
    - Added automatic skin folder creation and OTA cleanup of the obsolete numbered image layout

## Other Changes

- [X] Added contentless startup through any empty file with a valid system extension when the selected core supports it (Amstrad CPC, Commodore 64, Microsoft MSX and ZX Spectrum)
- [X] Added new `SONY PlayStation Portable` system
- [X] Created new replay_bios_v9.zip pack:
    - Added PSP required bios assets files
    - Added updated MAME plugin files
- [X] Updated all cores (compiled on 31/07/2026)
- [X] Updated internal arcade database up to MAME 0.289
- [X] Updated Alpha Player:
    - Fixed MIDI content failing to load when frontend raw MIDI output is selected but no MIDI device is available
    - Added fallback from unavailable frontend raw MIDI output to the default SoundFont renderer
    - Fixed audio-only seek timeouts causing MP3 playback to rush toward EOF
    - Fixed forward seeks past the end of media stopping at the ended state and reporting `100%`
    - Changed media title OSD to display the file name instead of embedded metadata title
    - Added audio `PREFERRED LANGUAGE #2` fallback option
- [X] Updated RetroAchievements:
    - Added CHD support
    - Added a 30-second network wait before launching autostart games giving Ethernet/Wi-Fi time to acquire an IP address
    - Fixed loading before delayed core memory maps were exposed, fixing Game Boy DMG/Color/Advance
    - Fixed PSX support
- [X] Updated AV Test Core:
    - Fixed PAL/NTSC switching: 240p now reports NTSC 59.94 Hz, 288p reports PAL 50 Hz, with region and geometry updated consistently
- [X] Added `REPLAY OPTIONS > CREDITS` with top supporters and special-thanks credits
- [X] Added `SYSTEM > TRACK PLAY TIME` to track and display playtime per system, per game, per session and total playtime from `REPLAY OPTIONS > INFORMATION`
- [X] Added the `/api/v1/get_playtime` REST API endpoint for retrieving tracked playtime data
- [X] Added UI volume button bindings to L2/R2 (works only while the UI is open)
- [X] Added controller mapping visual prompts on top of the UI
- [X] Added `REPLAY OPTIONS > VISIBILITY` toggles for favorites, recents and extras
- [X] Added Replay Control installation and uninstallation scripts to extras
- [X] Changed CRT Ambiscan predefaults to disable it for regular CRT systems, use flat mode for handheld CRT systems, and remove the LCD Alpha Player override
- [X] Increased Screen Position X/Y options to `-64` to `+64` in finer 2-unit steps
- [X] Improved log information when mounting NVMe units
- [X] Refactored audio buffering and resampling across Pi 3/4/5:
    - Reduced audio latency by up to half in some systems while eliminating the tested underruns, drops and backpressure pops
    - Added a portable queue policy based on the negotiated device period and core frame rate, with live adaptive safety margins that do not pause playback or overreact to isolated core stalls
    - Added proper `RETRO_ENVIRONMENT_SET_MINIMUM_AUDIO_LATENCY` support
    - Preserved all resampler input and bounded large audio submissions to prevent dropped samples, excessive queue growth and recovery gaps
- [X] Fixed already-mounted USB and NVMe units being rejected as busy during storage reconfiguration
- [X] Fixed storage mount status messages disappearing after refreshing storage-provided UI skins
- [X] Added a RePlayOS sysctl I/O profile to reduce long writeback stalls on slow SD cards, USB storage, and network-backed workflows
- [X] Fixed some small UI text typos
- [X] Fixed some controller input labels bugs
- [X] Fixed libretro joypad subclass input polling for controller types such as Flycast Arcade Stick
- [X] Fixed game launch controller button presses leaking into the core's first frame, which could prevent sound from initializing in some FBNeo games
- [X] Fixed categorized core option labels incorrectly using `desc_categorized` instead of `desc`
- [X] Fixed `LOG LEVEL = ERROR` option preventing the system from booting properly

# v1.7.4
- [X] Updated Alpha Player:
    - Added MIDI support, including software-based FluidSynth and the RePlay raw MIDI interface
    - Added EOF controls so media title and playback progress remain available after playback ends
    - Added rewind support from the ended state by reloading the current media and seeking back from the end
    - Fixed ended-state progress display to report the full duration and `100%`
    - Fixed video pause rendering so the cached frame remains visible instead of a black screen
    - Fixed repeated audio-only seeks leaving stale MP3 decoder/resampler timing state
- [X] Updated the Net Control REST API:
    - Replaced `get_replay_config` and `set_replay_config` with typed `get_config` and `set_config` endpoints supporting atomic multi-option updates for RePlay, core, and game settings
    - Added restricted management of common RePlay-owned core and game options, including automatic creation of missing override files, immediate live application, and open-menu refreshes
    - Added independent `paused` and `halted` fields to status reporting
    - Added a `get_info` endpoint exposing system, resource, display, and active core/game resolution information
    - Allowed version discovery without net control token authentication
    - Fixed games launched through the REST API not being added to recent games
    - Changed REST API actions such as `set_msg`, `load_state`, `load_game`, and `set_cmd` to dismiss and reset the screen saver
- [X] Added libretro MIDI output support with dynamic selection of external ALSA raw MIDI devices
- [X] Added libretro input device capability reporting for joypad, analog, keyboard, mouse, light gun, and pointer devices
- [X] Added libretro RTC memory persistence for cores that expose `RETRO_MEMORY_RTC`
- [X] Added libretro audio buffer status callback support for cores that adapt to frontend audio queue occupancy
- [X] Added libretro target sample rate reporting for cores that query `RETRO_ENVIRONMENT_GET_TARGET_SAMPLE_RATE`
- [X] Added libretro JIT capability reporting for cores that query `RETRO_ENVIRONMENT_GET_JIT_CAPABLE`
- [X] Added `SYSTEM > BOOT LAST MEDIA` to remember and restore the last selected media in multi-media games
- [X] Improved libretro savestate compatibility by supporting serialization quirks and variable-size state files, fixing errors in cores like DOSBox Pure
- [X] Improved legacy core option presentation by removing hardcoded category prefixes from labels
- [X] Improved legacy advanced core option visibility by hiding `Advanced >` options unless advanced system settings are enabled
- [X] Fixed empty core option categories appearing when no matching options are available for the loaded content
- [X] Fixed OTA updates failing when Raspberry Pi kernel package scripts need to write to a read-only `/boot/firmware` partition
- [X] Fixed disabled RetroAchievements challenge, progress, and leaderboard indicators appearing on non-overlapping layouts
- [X] Fixed disabling RetroAchievements during gameplay not stopping the active session
- [X] Fixed controller device type selections requiring two attempts in cores that refresh controller information

# v1.7.3
- [X] Added a new `SYSTEM > NET_CONTROL` option. This enables a tiny custom HTTP server that exposes a REST API for sending commands to and retrieving information from RePlayOS. Please check the official website for full API documentation
- [X] Added `VISIBILITY > ADVANCED SYSTEM SETTINGS` to switch between basic and advanced core option lists
- [X] Replaced the STV core with a dedicated Mednafen STV build that properly supports arcade decryption chips and other STV-specific hardware
- [X] Fixed RetroAchievements overlay panel sizing and indicator rendering across LCD, CRT, dual-screen, and ultrawide layouts
- [X] Fixed stale N64 hardware-rendered frame borders after switching games at lower resolutions
- [X] Fixed missing spacing between long system option values and their labels
- [X] Fixed game options showing invalid configured values instead of falling back to their defaults
- [X] Fixed filenames containing `@` displaying only the text after the symbol
- [X] Fixed OTA updates failing due to third-party `xone` Xbox controller DKMS driver not able to rebuild
- [X] Fixed failed USB, NVMe, or NFS storage mounts not persisting the SD card fallback in `replay.cfg`
- [X] Removed `CAPS LOCK` keyboard real mode toggle to avoid key conflicts

# v1.7.2
- [X] Updated `AMBISCAN` with a refactored algorithm for improved visual details and performance
- [X] Changed UI text shadow color to black

# v1.7.1
- [X] Updated Alpha Player:
    - Added a new `Subtitles` option group:
        - Subtitle Mode - `Off`, `Forced only`, `Preferred language`, `Always show preferred language`
            - `Off` starts playback with subtitles disabled; manual subtitle cycling is still available
            - `Forced only` selects a forced subtitle track, preferring the configured language when available
            - `Preferred language` shows the preferred subtitle language unless the active audio track already matches it, in which case it shows forced subtitles only
            - `Always show preferred language` shows the preferred subtitle language regardless of the active audio track
        - Preferred Language - `Default`, `English`, `Spanish`, etc.
            - `Default` uses the file default subtitle track, a same-name external subtitle, or the first subtitle track
- [X] Updated DOSBox Pure core now including multiple volume controls for different sound cards
- [X] Updated SEGA Saturn core to the latest v1.32.1 stable version including many improvements, bug fixes and SEGA ST-V support
- [X] Updated Atari Jaguar core from 2.1.0 to 2.3.1 including many improvements, bug fixes, and RetroAchievements support (Doom / Wolf3D / Skyhammer / Iron Soldier 2 still have known issues)
- [X] Updated GBA core including almost 2 years of updates and improvements
- [X] Updated RetroAchievements:
    - Renamed `ONLINE` menu to `ACHIEVEMENTS`
    - Added new visibility options to enable/disable long-lasting/permanent messages
    - The panel now dynamically adapts its size to the content
    - Fixed UI rotation source coords
    - Fixed panel placement in dual screen modes
- [X] Created new replay_bios_v8.zip pack:
    - Added support for SEGA Titan (STV)
    - Fixed bad ZX CRC rom files
- [X] Added `AMBISCAN` 2.0 including several modes:
    - `DISABLED` = off
    - `FLAT` = one averaged color for all borders
    - `RADIAL` = four edge colors blended from screen center outward
    - `SMART` = edge-aware multi-zone lighting with smoother corner/side blending
- [X] Added new `ARCADE SEGA TITAN/ST-V` system
- [X] Added new `SYSTEM > UI TEXT SHADOW` for improved readability
- [X] Added new `INTEGER SCALE > VERTICAL OVERSCAN` mode 
- [X] Improved Wi-Fi network name and password setup support for WPA3 and WPA2/WPA3 transition networks
- [X] Improved game list recovery when the current folder is deleted externally to avoid unmounting the external unit
- [X] Fixed keyboard menu key priority so keys used for the menu no longer leak into emulated keyboard input
- [X] Fixed single-entry M3U settings and input configs saving under the resolved disk image name instead of the M3U filename
- [X] Fixed unnecessary empty SRAM files being created for cores and games that do not expose frontend-managed save RAM
- [X] Fixed controller auto-mapper falsely launching during transient gamepad startup events
- [X] Fixed alpha-player video timing generation for PAL content
- [X] Fixed button test moving menu highlight
- [X] Removed boot-time controller and audio device notifications

# v1.7.0
- [X] Updated Alpha Player:
    - Added perfromance improvements:
        - Moved RGB conversion to GL shader
        - Subtitles now render into a separate RGBA overlay texture
        - Added ARM64 NEON compositing for the CPU subtitle overlay
    - Fixed EOF playback shutdown stalls that could leave the frontend UI unresponsive
    - Fixed libretro reset after EOF to restart the current video from the beginning
    - Fixed DVD/VobSub subtitle packet handling that could hang playback on a black screen
    - Fixed the startup video stall path
    - Removed frontend target refresh timing dependency; PAL-like video streams now use 50 Hz and all other content defaults to 60 Hz
- [X] Updated Atari Jaguar core including RetroAchievements support
- [X] Updated gamecontrollerdb.txt and replaycontrollerdb.txt
- [X] Added RetroAchievements support **(hardcore mode is not supported)**
- [X] Added signed `replay_insider_token` runtime unlock for future testing features
- [X] Added marquee scrolling for long info popup messages
- [X] Added wait message when pressing on `APPLY UPDATE`
- [X] Added OTA update on screen logging info
- [X] Added `NONE` option in `SYSTEM INPUT` mappings to allow users to unmap buttons
- [X] Added proper RETRO_HW_CONTEXT_OPENGLES_VERSION handling (not hardcoded anymore)
- [X] Added automatic raise of controller mapping when no mapping exists
- [X] Changed arcade game browser info to show the ROM filename instead of the file type
- [X] Changed `RECENT GAMES` system entry name to `RECENTS` 
- [X] Fixed Windows/Super keys not being passed correctly in keyboard real mode
- [X] Fixed Nintendo DS always displaying OSD layout
- [X] Fixed VFS update-existing opens incorrectly creating missing files instead of failing as expected
- [X] Fixed Amiga and Amiga CD32 not properly loading content due to wrong kickstart default configuration
- [X] Fixed N64 audio buffer underrun
- [X] Fixed boot menu background in CRT dual screen mode
- [X] Fixed autoboot crashing for some systems
- [X] Fixed HDMI hotplug mode detection and EDID retry
- [X] Fixed some minor UI ellipsis rendering issues
- [X] Removed some FBNeo unwanted options

# v1.6.7
- [X] Updated Alpha Player:
    - Added automatic `YADIF` deinterlacing for interlaced video
    - Added video `DEINTERLACE` option with `Off`, `Auto` and `Always`
    - Improved audio track switching to preserve video decode state and reduce sync jumps
    - Fixed loop mode playback stalls and restart timing near the end of media
    - Fixed seeking stalls and PTS resets after timeline jumps
- [X] Updated Amiga core PUAE to v5.3.1
- [X] Improved boot menu core performance
- [X] Improved Raspberry Pi 3 performance by disabling unsupported OpenGL ES 3.X code running in background
- [X] Improved audio stability on Raspberry Pi 3, reducing background crackles and pops in some games
- [X] Improved audio/video sync more accurate for games with slightly unusual refresh rates
- [X] Improved NDS dual screen touch support. Best results:
    - Use only one touch screen
    - Connect touch screen to the secondary HDMI port
    - Desired configuration must be set in `Screen Layout #1` from the NDS core system settings
- [X] Fixed touch pointer coordinate mapping to work with different viewport scaling and aspect-ratios
- [X] Fixed core OSD messages being filtered by log level

# v1.6.6
# v1.6.5
These are only version number upgrades to solve OTA date check issue

# v1.6.4
- [X] Added crop options in Amiga core
- [X] Fixed RePlay boot core resolution in CRT mode

# v1.6.3
- [X] Created new replay_bios_v7.zip pack:
    - Added support for ZX Spectrum Pentagon & Scorpion
- [X] Updated Alpha Player:
    - Added new video `ZOOM` option. It preserves the video’s aspect and just scales/crops uniformly
    - Added new `AUTO RESUME` option (when supported)
    - Added new `FRAME BLENDING` with configurable strength: Off, Low, Medium, High, Full
    - Added new `PREFERRED LANGUAGE` option to select the prefferred audio track
    - Added check for videos with no alternate audio tracks
    - Added fallback to display the file name when no metadata exists
    - Added `DISABLED SUBTITLES` virtual track cycling state
    - Added support for embedded VobSub/DVD subtitles
    - Improved support for SSA subtitles
    - Changed Alpha Player’s timing base from hardcoded 60.0 to the frontend target refresh when available
    - Fixed controller port initialization so input works correctly on direct boot
    - Removed video thread decoder cores option
    - Removed subtitle enable/disable core option
    - Removed subtitle size option (breaks subs compatibility)
    - Removed subtitle font option and now honoring font metadata (fallback to `sans-serif`)
- [X] Added touch screen support
- [X] Added touch simulation using mouse devices
- [X] Added M3U `DISK_FILE|DISK_LABEL` parsing support
- [X] Added new `RETRO_ENVIRONMENT_GET_DISPLAY_INFO` libretro API interface
- [X] Improved LCD Auto and LCD GRR video mode selection
- [X] Disabled Ambiscan by default in alpha player
- [X] Changed RPi3 default resolutions (LCD and CRT) for improved compatibility
- [X] Changed disc/disk/tray references to media/drive for CD-ROM and floppy-based systems
- [X] Changed Kiosk mode:
    - Disabled `CONTROLLER MAPPER` execution
    - Hidden `EXTRAS` menu entry in `SYSTEMS` menu
    - Hidden `REPLAY OPTIONS` menu entry in `SYSTEMS` menu
- [X] Fixed Ambiscan in dual monitor modes
- [X] Fixed a DRM/KMS output selection bug that could cause no video on some HDMI displays and VGA DAC setups
- [X] Fixed hidden metadata files being treated as valid entries

# v1.6.2
- [X] Removed debug check in core load function preventing cores from loading after update via OTA

# v1.6.1
- [X] Fixed OSD notification engine incorrectly logging debug information
- [X] Fixed invalid texture sizing in `SET_GEOMETRY`

# v1.6.0 (Public Release)
- [X] Added new OTA service to enable rolling release model
- [X] Added video latency improvements:
    - Improved libretro frame pacing by sending frame-time callbacks before every retro_run()
    - Added GET_THROTTLE_STATE reporting (paused, vsync, unblocked) for better core timing behavior
    - Unified all frontend frame execution through the same timing path and clamped resume-after-pause timing spikes
    - Reordered EGL/DRM buffer swaps and tighten page-flip error handling
    - Implemented GET_CURRENT_SOFTWARE_FRAMEBUFFER for software-rendered libretro cores, enabling compatible cores like PSX to render
    directly into frontend-managed buffers
    - Implemented explicit GPU-to-display sync using atomic KMS fences
- [X] Added new option to disable rumble
- [X] Changed aspect ratio and rotation behaviour:
    - Replaced `ASPECT RATIO` option by `INTEGER SCALE` option with simplified options
    - Aspect ratio is now controlled by the native core provided aspect option (when available)
    - Removed all hardcoded game rotation configurations so CRT & `DUAL SMART` screen modes do not control games or UI rotations
    - Added two new `UI ROTATION` modes that rotates the UI automatically 90 or 270 degrees when detecting a vertical (TATE) game
- [X] Changed SRAM and savestate file naming by removing the system extension. **IMPORTANT:** You must manually rename your existing saves for them to work (e.g., `Aladdin.sms.srm` → `Aladdin.srm`, `Aladdin.sms.sst1` → `Aladdin.sst1`).
- [X] Fixed audio in Pi3 model
- [X] Fixed black-screen rendering issue in the frontend OpenGL ES path
- [X] Fixed pixel color format in screen captures
- [X] Fixed arcade title lookups leaking into non-arcade same-named ROMs in favorites and recents
- [X] Fixed `FULL OVERSCAN` mode validations
- [X] Removed `LOW LATENCY MODE` option (not needed anymore)
- [X] Removed ALSA debug information
- [X] Removed duplicated audio option due to compatibility and audio latency issues
- [X] Removed rumble effect on system boot potentially causing issues on controller initialization 

# v1.5.0 (Public Release)
- [X] Created new replay_bios_v6.zip pack:
    - Added support for Amiga IPF roms
- [X] Migrated from SDL2 to SDL3
    - Improved audio latency
    - Added audio output support for primary HDMI, secondary HDMI or both HDMI ports
    - Added multimouse support
- [X] Added some performance optimizations:
    - Improved input reading performance by removing multiple heap buffer requests per frame
    - Improved video performance by caching render-state inputs to the shaders
    - Added ARM64 NEON optimizations to the audio resampler
    - Added UI dirty draw to avoid unnecesary proccessing when UI pixel data does not change
    - Added 0RGB1555 color conversion optimization
    - Removed old UI color conversion workarounds and built an stable conversion path
- [X] Added captures functionality to games, favs and recents
- [X] Added m3u support for Sega CD 32X inside the Sega 32X system
- [X] Added new `UI ROTATION` `AUTO` mode that automatically rotate the UI and Arcade games
- [X] Added two extra save states slots that were missing in the UI
- [X] Added ambiscan option to `SYSTEM SETTINGS` to allow enable/disable it per core/game
- [X] Updated script launcher and xbox_drv_installer
- [X] Changed the following UI button mapping layout:
    - North button = add favorite
    - West button = show image (when available)
    - Select button = delete favorite/recent
- [X] Changed `HIDE EMPTY FOLDERS` option from `SYSTEM` to `VISIBILITY` section
- [X] Changed default Amiga CPU compatibility to `CYCLE-EXACT`
- [X] Changed `CRT HORIZONTAL SIZE` values to fractional and capped to safer values
- [X] Changed `ADDONS`:
    - Changed options to single mutually-exclusive option mode
    - Manually setting this option in replay.cfg will be applied on next boot but will require a manual reboot to take effect
- [X] Fixed LGun coordinates caused by changes introduced in the mouse events in recent versions of SDL2/3
- [X] Fixed search by letter functionality
- [X] Fixed unmute when changing volume
- [X] Fixed screen rotation issues for both UI and games
- [X] Fixed system menu crash by adding safer history and title handling
- [X] Fixed KBD non-real mode not honoring the selected menu button
- [X] Removed `USE SELECT FOR FAV` option due to the changes in the UI button mapping layout

# v1.4.0 (Public Release)
- [X] Linux base OS upgraded to Debian Trixie
- [X] Improved DynaRes hotplug engine:
    - HDMI connector handling is now faster and more reliable
    - Supports switching between different LCD/CRT displays on the fly
- [X] Improved USB mounting logic including a retry system
- [X] Added a new option to select screensaver type (rainbow or black)
- [X] Added undervoltage check on boot and on every game load
- [X] Added support for Sega CD 32X inside the Sega 32X system (can use cue, iso or chd)
- [X] Added case-insensitive game list shorting
- [X] Added reboot/poweroff delay system option
- [X] Added key-repeat functionality to volume keys
- [X] Added dynamic audio device selection option values
- [X] Added support for Amiga ipf format
- [X] Refactored Tilt and Retroflag GPIO code due to libgpiod-dev upgrade from v1 to v2
- [X] Created new replay_bios_v5.zip pack:
    - Includes MAME & MAME2K3+ missing sound samples
    - Includes MAME cheats pack
- [X] Updated Fuse (ZX Spectrum) core to split joy and cpu startup option messages
- [X] Updated Alpha Player to support the updated libavutil API
- [X] Updated internal arcade database up to MAME 0.285
- [X] Updated `SuperX` handheld CRT aspect logic to use per-system Physical AR instead of hardcoded one
- [X] Replaced linear volume-step scaling with a perceptual logarithmic (dB) curve
- [X] Replaced `FOLDER REGENERATION` by `HIDE EMPTY FOLDERS` option
- [X] Changed TATE arcade game behavior:
    - Games on LCD play rotated for horizontal screens
    - Games on LCD play on native aspect ratio for horizontal screens
    - Games on CRT play natively (unrotated to the left) for vertical screens
    - Games on LCD & CRT `DUAL SMART OUTPUT` play natively (unrotated to the left)
- [X] Changed `CAPS LOCK` keyboard real mode behavior:
    - Now it changes global configuration properly
    - It is able to toggle the keyboard LED status
    - LED and status is updated when setting the configuration from `INPUT` menu option
- [X] Changed coin-op text to make it shorter
- [X] Changed UI add/remove button behaviour:
    - X = adds favorite from both game and recent list
    - Y = removes favorites and recents
- [X] Changed NFSv3 to always use nolock option
- [X] Changed screenshots to be saved including timestamp
- [X] Changed NDS default screen layout configuration
- [X] Changed RePlay Extras visible value, icon and added rgbpi2 new content
- [X] Fixed audio resampler so that now it properly handle games that run > 60Hz
    - Fixes many arcade games like offroad
    - Fixes and allow playing IBM MS-DOS (DosBox) at native 70Hz
    - Improve audio quality in home systems like NES and SNES
- [X] Fixed many refresh-rate inaccuracies in timing generation, display reporting, and audio pacing
- [X] Fixed screenshots now saved in their corresponding folders
- [X] Fixed dual screen mode in CRT
- [X] Fixed audio regression issue causing buffer underrun
- [X] Fixed images not updated while navigating and holding `Y` button
- [X] Fixed images not displayed when games are in subfolders
- [X] Fixed volume control when audio normalization is enabled
- [X] Fixed mute status not honored when loading games
- [X] Fixed several application crashes

# v1.3.0 (Public Release)
- [X] Added support for mapping axis directions (+)/(-) to independent digital buttons (old mappings could stop working)
- [X] Added support for WUXGA 1920x1200 (Pi4+)
- [X] Added support for volume control via Keyboard (Keypad +/-, Volume Keys, and `M` for mute)
- [X] Added ability to display images when presing `Y` if a matching `rom_name.png` exists inside the captures folder
- [X] Added `CAPS LOCK` key binding for enabling/disabling keyboard real mode
- [X] Added configurable timezone server via `replay.cfg`
- [X] Added configurable nfs version via `replay.cfg`
- [X] Added added/removed usb audio device notification
- [X] Updated Alpha Player core to v2.2.0:
    - Added support for tracker music (s3m|it|xm|mod)
    - Added support for Game Music Emulators (ay|gbs|gym|hes|kss|nsf|nsfe|sap|spc|vgm|vgz)
    - Added external .srt file support
    - Added options to enable/disable subtitles and audio visualizer
    - Replaced audio visualizer
    - Improved performance
    - Fixed video buffer issues
- [X] Updated cores:
    - Dreamcast/NAOMI
    - PlayStation
- [X] Changed SNES and PCE cores in RPi3 for improved accuracy
- [X] Changed default blue skin
- [X] Changed audio reinitialization behavior for improved system/game load transitions
- [X] Fixed initial input remap initialization so mappings work on first game/system load
- [X] Fixed analog trigger support failing in some cores (fixes MAME)
- [X] Fixed mirrored movement when X/Y axes are swapped on the same stick
- [X] Fixed DynaRes loging information
- [X] Fixed `AUDIO_VIDEO_TEST` not loading due to missing binary file
- [X] Fixed gamma configuration not properly refreshed after loading games
- [X] Fixed scanlines on 31KHz and 480p
- [X] Fixed screensaver behavior to prevent it from rendering during controller mapping
- [X] Fixed the ability to open the UI menu with all controllers when `ALL USERS CONTROL UI` is enabled
- [X] Fixed several memory leaks throughout the codebase that could lead to increased memory usage, instability, or crashes
- [X] Fixed handheld aspect ratio in CRT mode
- [X] Fixed `USE SELECT FOR FAV` option so that when it is enabled only Select button can set favs
- [X] Fixed `FULL SCRN NATIVE` aspect ratio option
- [X] Fixed `DUAL SMART OUTPUT` option powering off non-active TV/monitor and facing shutter issues
- [X] Removed Emulation Quality profile options (not very useful and causes issues to users)

# v1.2.0 (Private Release)
- [X] Added libretro option categories to the following system cores:
    - Amstrad CPC
    - Atari 2600
    - Atari 7800
    - NeoGeo Pocket
    - NeoGeo CD
    - Philips CD-i
    - Microsoft MSX
    - Panasonic 3DO
    - ZX Spectrum
- [X] Added embeded subtitle support in Alpha Player:
    - Added new core option to select font type
    - Added new core option to select font size
- [X] Added `RETRO_ENVIRONMENT_GET_VFS_INTERFACE` to allow file system core access (fixes DOSBox not reading soundfonts from bios directory)
- [X] Added new enhanced m3u handling
    - Resolve single-entry playlists (relative paths supported) to the target content (allows creating ScummVM game launcher outside the game folder)
    - Hide referenced files/folders in the UI
    - Keep multi-disc playlists intact
- [X] Added new `SYSTEM MENU > SYSTEM VIRTUAL DISC > OPEN TRAY` option
- [X] Added new `SYSTEM MENU > RESET` option. This emulates original system reset button (useful on PSX to go into built-in Main Menu after opening the system tray) 
- [X] Added standard `HOME` button binding to `KEYBOARD MENU KEY` option
- [X] Added NFS4 system option hint
- [X] Added current time in `SYSTEM > INFORMATION` menu
- [X] Added new `TAKE SCREENSHOT` option in `SYSTEM MENU`
- [X] Added additional ScummVM and DOSBox BIOS check to ensure full Roland SC-55 (GM) and Roland MT32 support (requires new bios_v3.zip pack)
- [X] Added `SYSTEM > LOG LEVEL` option (additional info available in the official website)
- [X] Added DynaRes support for dynamically changing refresh rates in LCD GRR mode
- [X] Created new bios_v3.zip pack:
    - Enables MAME mainline hiscore support (please do note that MAME stores hiscores inside bios folder)
    - Enables Roland SC-55 (GM) and Roland MT32 support in ScummVM
    - Enables Roland SC-55 (GM) and Roland MT32 support in DOSBox
- [X] Updated FBNeo and MAME mainline arcade cores (0.284)
- [X] Updated internal arcade database to MAME 0.284
- [X] Updated internal libretro.h API interface
- [X] Changed puae by puae2021 Amiga core on Pi3/4 for improved performance (less accurate)
- [X] Changed default Amiga `ALLOW HZ CHANGE` from Locked to Enabled for accurate PAL/NTSC refresh timing
- [X] Changed `SCREEN_TEST` core by `AUDIO_VIDEO_TEST` now able to play stereo audio test sounds
- [X] Changed default `EMULATION PROFILE` for N64 for improved graphics accuracy in Raspberry Pi 5
- [X] Changed loging and messages code in Amstrad CPC core for improved user information
- [X] Changed `SYSTEM > INFORMATION` menu to automatically refresh the information in realtime
- [X] Changed Arcade (FBNeo) to use MVS bios and SNK NEO-GEO AES bios
- [X] Changed custom controller physical mappings to remove commas from controller names, preventing the SDL DB from failing to read them properly
- [X] Changed some UI font characters for improved readability
- [X] Changed save/load behavior so reopening the UI starts at the root `SYSTEM MENU`
- [X] Fixed analog left/right axis input to respect user-configured axis mappings (fixes NDS touch joystick mappings).
- [X] Fixed RePlay Aspect Ratio legacy core options v0 missing values
- [X] Fixed proper identification of Raspberry Pi CM5 and 500/500+ models
- [X] Fixed power button hijacking keyboard grab on Raspberry Pi 400/500 models

# v1.1.0 (Public Release)
- [X] Added a new `KEYBOARD MENU KEY` option to fix computer core binding issues
- [X] Added Nintendo DS BIOS check (required) to avoid content failing to load properly
- [X] Fixed an updated version of xbox_drv_installer
- [X] Changed DynaRes LCD custom CVT timing formula to standard libxcvt
- [X] Removed crosshair for all SNES LGun Games in CRT mode
- [X] Fixed cores not loading (NDS, Alpha Player) due to bad error handling
- [X] Fixed input port redirect for all core LGun input type modes
- [X] Fixed MSX not loading some MSX1 games by default
- [X] Fixed issues with some gaming mouses causing erratic movements

# v1.0.0 (Public Release)
- [X] Added controler type information to the internal arcade naming database
- [X] Added new `ARCADE CONTROLLER` visibility option
- [X] Added improved error handling when loading games
- [X] Added improved error handling on save states
- [X] Updated PSX core with fixed BIOS reverb sound bug
- [X] Changed DynaRes interlaced mode generation to provide timings closer to standard broadcast signals
- [X] Fixed crash when forcing dual screen on Pi3

# v0.64.0 (RC10)
- [X] Added new `DUAL SMART OUTPUT` option to display TATE/YOKO games in different screens
- [X] Added new `GCON2 FLASH` system options with two modes `PULSE` (default) and `HOLD`
- [X] Added new `GCON2 OFFSCREEN` system option to enable/disable GunCon2 offscreen functionality
- [X] Changed GunCon2 driver to report two independent devices for Mouse and Joystick (fixes SDL add/remove device events)
- [X] Changed flash brightness to the minimum working level (reduced by 10%)
- [X] Fixed DRM atomic modeset EBUSY issue that prevented video mode from being applied (fixes X68K core mode changes)
- [X] Fixed game controller readiness functionality (fixes GunCon2 not responding on init)
- [X] Fixed XBOX 3rd party driver installer in `REPLAY EXTRA`

# v0.63.0 (RC9)
- [X] Added a new version of the GunCon2 driver with improved position tracking and native offscreen detection
- [X] Added an enhanced SDL frontend GunCon2 engine that takes adjantage of the new driver
- [X] Added CSYNC option hints for TV and PVM
- [X] Fixed game input mapping options when buttons do not exists for the selected input type
- [X] Fixed system hanging when saving system/game input configuration after selecting lgun controller type
- [X] Fixed random issue with video probe on system boot
- [X] Fixed an issue with uneven CRT vertical resolutions (fixes image issues in Amiga PAL games)

# v0.62.0 (RC8)
- [X] Added `RGBPI2_RESET` to `EXTRA` folder for development and testing purposes
- [X] Updated SDL_GameControllerDB
- [X] Fixed crash when selecting skins that have missing image files
- [X] Fixed Ambiscan in CRT mode
- [X] Fixed audio buffer-underrun cuts in the Alpha Player

# v0.61.0 (RC7)
- [X] Added Pi500 and CM5 support
- [X] Added new Pi4/5 EEPROM update on boot:
    - It is offline (no network required)
    - It checks if the device has an EEPROM version < 2025-11-05
    - It installs a custom EEPROM version with the following modifications:
        ```sh
        POWER_OFF_ON_HALT=1
        NET_INSTALL_ENABLED=0
        NET_INSTALL_AT_POWER_ON=0
        ```
    - Fixes GPIO DPI interlaced stability issues
    - Fixes performance issues
- [X] Added EEPROM version to the system `INFORMATION` screen
- [X] Added a fully refactored Ambiscan engine for zero performance overhead and smoother, GPU-driven color averaging
- [X] Improved audio latency by 12%, lowering all system cores to an average of 32ms
- [X] Fixed legacy RGB-Pi (GPIO) partial support

# v0.60.0 (RC6)
- [X] Added limited support for legacy RGB-Pi (GPIO) model in Pi5 (must be enabled from `ADDONS` option)
    - Pi5 only
    - No audio support
    - Supports both LCD and CRT modes (defaults to CRT)
    - Supports stable interlaced mode in CRT 15KHz mode
    - Provides its own EDID information:
        Monitor name: RPI-DPI-VGA
        Vendor: RTA
        Supported VGA modes:
            Mode 0: 1920x1080@60 
            Mode 1: 1920x1080@50 
            Mode 2: 1280x720@60 
            Mode 3: 1280x720@50 
            Mode 4: 1024x768@75 
            Mode 5: 1024x768@70 
            Mode 6: 1024x768@60 (*)
            Mode 7: 800x600@75 
            Mode 8: 800x600@60 
            Mode 9: 640x480@75 
            Mode 10: 640x480@60 
            Mode 11: 640x480@60 
            Mode 12: 720x400@70 
- [X] Added new `CRT HORIZONTAL SHIFT` for changing physical horizontal image position in CRT screens
- [X] Added new `CRT HORIZONTAL SIZE` for changing physical horizontal image size in CRT screens
- [X] Added bindings for multimedia keys `Play/Pause` and `Home Page` to open the UI menu
- [X] Added a total of 26 extra slots for custom user skins
- [X] Improved `AMBISCAN` by restricting color calculation to the game’s drawing area instead of the full texture (fixes NDS)
- [X] Chanded `ADDONS` functionality to automatically disable conflicting GPIO add-ons
- [X] Changed Sega Saturn default interlaced mode
- [X] Changed DynaRes to transform 192p into 224p (fixes NDS aspect ratio in 15KHz TVs)
- [X] Fixed audio latency reducing end-to-end from 80-110ms to 30-40ms
- [X] Fixed bug in bitmask input engine preventing users from mapping X/Y axis to dpad
- [X] Fixed RGB color range not properly set when value is set to auto and CRT manual mode is also selected
- [X] Fixed `ASPECT RATIO` option not being properly enabled/disabled across CRT modes

# v0.59.0 (RC5)
- [X] Added support for mounting NFS shares using either DNS hostnames or IP addresses
- [X] Added Wi-Fi WPA2/WPA3 support.
- [X] Changed system label from `SNK NEO-GEO (AES/MVS)` to `SNK NEO-GEO` to clarify that it refers only to the console system
- [X] Changed system root partition size from 3GB to 7GB to prevent issues during updates, driver installations, and package management
- [X] Changed SD replay partition from FAT32 to exFAT
- [X] Fixed keyboard events reaching games when the UI is open

# v0.58.0 (RC4)
- [X] Added support for new bitmask input engine for digital controllers (`RETRO_ENVIRONMENT_GET_INPUT_BITMASKS`):
    - Lower CPU overhead: instead of cores asking input state 12-16 times per frame per port, they call it once and get all button states in a single call.
    - Consistent snapshot: all button states come from the same poll cycle, eliminating per-button timing skew, matching real hardware behaviour.
    - Less input latency: cores skip dozens of callback round-trips per frame. The improvement is small but measurable compared to traditional per-button polling.
- [X] Added new `CRT STABILITY BOOST` option (enabled by default) for improved image stability
- [X] Added new `FOLDER REGENERATION` option to enable/disable system rom folder regeneration of every boot
- [X] Added support for DIY Tilt Input device addon to automatically rotate the UI and filter vertical games
- [X] Added new XBOX driver installer in `REPLAY EXTRA`
- [X] Changed generic DAC Color Range autodetection for known DAC models
- [X] Changed black screensaver by ambiscan color cycle to prevent confusion with the Pi being powered off
- [X] Fixed unwanted button press after resume, save/load state and extra cores
- [X] Fixed `SWAP UI A/B BUTTONS` input option affecting keyboard

# v0.57.0 (RC3)
- [X] Fixed generic video DAC autodetection
- [X] Updated all system cores

# v0.56.0 (RC2)
- [X] Added DynaRes LCD GRR (Game Refresh Rate) option
    - Standard LCD screens run at 55-61Hz
    - LCD VRR screens run at 48-75Hz
- [X] Added Wi-Fi configuration to replay.cfg
- [X] Removed MAME2K3+ from Pi5
- [X] Removed CRT overscan reduction causing DAC image stability issues
- [X] Improved Power Button detection
- [X] Fixed system options text truncation
- [X] Fixed `SET_SYSTEM_AV_INFO` not updating aspect ratio and refresh rate
- [X] Fixed Alpha Player:
    - Fixed geometry and av_info calls
    - Fixed aspect ratio
    - Fixed image stability and timings

# v0.55.0 (RC1)
- [X] Fully refactored DRM init mode
    - Added HDMI hotplug detection
    - Added HDMI CEC support
    - Added HDMI DPMS restart sequence
- [X] Added a new graceful implementation for poweroff, reboot, and exit events
- [X] Added N64 and DC to `BOOT TO SYSTEM` option
- [X] Added optional custom xone and xpad drivers installers to RePlay Extra section
- [X] Updated custom GCon2 and TAITO drivers to update automatically on kernel updates (DKMS)
- [X] Updated Alpha Player to use standard VESA video mode when connected to 31kHz monitors
- [X] Updated screen test utility image to make easier to identify limited color range issues
- [X] Fixed bug where Alpha Player advanced to the next playlist entry before current file ended
- [X] Fixed crash in Alpha Player when encountering a missing file in M3U playlist
- [X] Fixed crash on `BOOT TO SYSTEM` option when the system is not visible
- [X] Fixed scanlines option not properly enabled in 31kHz mode
- [X] Fixed a bug that caused mappings and input descriptors to load and refresh incorrectly after selecting different controller types
- [X] Removed pre-installed custom xone and xpad drivers due to some regression and compatibility issues.

# v0.54.0 (Sixth Private BETA)
- [X] Added new alpha-player media core
- [X] Added frontend support for the new alpha-player media core
- [X] Added a new RGB color range setting for TVs or DACs that do not support full-range RGB output
- [X] Added support for RPi5 NVMe PCIe storage units (system cannot boot from NVMe)
- [X] Added new custom xone and xpad drivers (thanks to Kev - forkymcforkface)
- [X] Changed arcade rotation visibility option to filter any horizontal or vertical game of any rotation mode
- [X] Fixed bug in system core options hiding one of the core options randomly
- [X] Fixed screensaver displaying last color used by ambiscan
- [X] Fixed scanline filter option not disabled on all unsupported modes
- [X] Fixed Retroflag Reset button functionality
- [X] Fixed poweroff and reboot not unloading game and core in all scenarios
- [X] Fixed multiple audio DACs issues taking priority over hdmi one

# v0.53.0 (Fifth Private BETA)
- [X] Refactored DynaRes to perform faster video mode switching using atomic or nonatomic operations based on the Pi model
- [X] Added new AmbiScan color decoration effect (enabled by default)
- [X] Added comfort noise generation (CNG) to the RePlay Menu Core to prevent smart speakers from entering standby mode during silence
- [X] Added support for refreshing the RePlay Menu Core when rotating the UI
- [X] Added per-system and per-game configuration support for scanlines filters
- [X] Improved Raspberry Pi model detection used across various system features
- [X] Improved shutdown functionality for safer and faster poweroff and reboot operations
- [X] Changed Nintendo DS core to melonDS DS
- [X] Changed Linux CLI locale to English for consistent system lang output
- [X] Changed the sound normalizer engine (suggested test games: *Batsugun* for loud, *The Punisher* for quiet)
- [X] Changed the `INITIAL REFRESH RATE` UI option to the new `CRT SCREEN MODE`
- [X] Updated Flycast core to the latest available version
- [X] Fixed screen test core not properly updating texture size on mode switch
- [X] Fixed screen rotation and mirroring issues in hardware-accelerated 3D games
- [X] Fixed a macroassembler bug in Flycast causing audio issues on ARM64 devices
- [X] Fixed initialization and deinitialization bugs in the audio resampler that could lead to random crashes
- [X] Fixed `usercontrollerdb.txt` not being refreshed when mounting different drives
- [X] Fixed SRAM native save data not being properly written during reboot or power-off events
- [X] Fixed audio resampler clipping that occurred in specific scenarios
- [X] Fixed an issue where audio device selection could fail when booting with a USB audio DAC connected
- [X] Fixed a bug where unplugging the controller during physical mapping caused the UI to become unresponsive
- [X] Removed the general 20% volume reduction workaround for audio clipping, as it's no longer necessary

# v0.52.0 (Fourth Private BETA)
- [X] Refactored UI file browser engine for better performance
- [X] Added new `SYSTEM > UI PAUSES GAME` option to pause game while the UI is open (now defaults to OFF)
- [X] Added new game image rotation engine so that now cores like FBNeo can rotate the screen via core option
    - Added proper aspect ratio calculation in games that are rotated 90 or 270 degrees
- [X] Added experimental 2K and 4K (Pi 5 only) screen modes. Please be aware that enabling these modes may result in known video issues, increased heat, and higher power consumption, potentially reducing Pi performance and causing problems with external drives
- [X] Added a "Crop Mode" option in PSX system settings, enabling users to set it to "All Borders" as a workaround for PSX PAL games displaying a black screen
- [X] Added new `REPLAY OPTIONS > VISIBILITY` menu group
    - Moved here all previous `SYSTEM > UI SHOW *` options
    - Added four new arcade specific option filters:
        - Number of Players
        - Screen Rotation
        - Number of Screens
        - Number of Buttons
- [X] Added automatic initialization of all audio hardware mixers to 100% volume
- [X] Added ability to mix analog and digital buttons in core virtual input mappings
- [X] Added and updated internal arcade naming database based on MAME 0.276
- [X] Added dead zone handling for analog sticks and threshold detection for trigger buttons
- [X] Changed analog stick processing to radial dead zone for improved accuracy and full-range movement (fixes some cores)
- [X] Changed ScummVM core for better Libretro integration and updated to latest version. Fixes issues with games like:
    - Leisure Suit Larry VII (CD Spanish)
    - Escape from Monkey Island (CD Spanish)
    - Cruise for a Corpse (DOS Spanish)
- [X] Changed wrong default PSX default settings
- [X] Changed Flycast core to latest stable realease due to an audio regression issue
- [X] Changed M3U limit from 320 to 1024 files per folder (fixes X68K massive romset)
- [X] Changed scanlines UI info message for clarity (Integer Scale V and Raspberry Pi4 or newer required)
- [X] Changed `REBOOT` and `POWER OFF` functions to perform the actions in a graceful way, preventing potential data loss
- [X] Changed save state folder structure to match rom folder structure
- [X] Fixed several inaccuracies in X/Y position calculations for both games and UI
- [X] Fixed video drop issues caused by system allowing default resolutions higher than 1920x1080 in `CRT/LCD AUTO` screen mode
- [X] Fixed bug in UI file extension check exceeding max number of valid extensions
- [X] Fixed NFS mount not persisting on reboot
- [X] Fixed NFS UI corruption due to NFS v4 never guarantees d_type
- [X] Fixed UI corruptions when reading UTF-8 filesystem chars
- [X] Fixed autostart crashing when rom file does not exists
- [X] Fixed DosBox-Pure core crashing in some games due to a bug with the disney sound system
- [X] Fixed Caprice32 (CPC) core displaying the M3U file in the list of available disks
- [X] Fixed video info displaying wrong Hz information for some cores/games
- [X] Removed `CRT 640X480@GRR` video mode. The system is already able to properly manage the screen mode based on the CRT Type selected
- [X] Removed Pi3/3+/Zero 2 default overclock due to instability issues (can be re‑enabled easily via config.txt)
- [X] Removed unwanted and non-working PSX core options
- [X] Removed unwanted and non-working N64 core options
- [X] Removed `STORAGE SAFE MODE` due to poor performance and the potential to shorten the lifespan of SD cards and USB storage devices

# v0.51.0 (Third Private BETA)
- [X] Added new "Arcade & PC 31kHz" monitor mode. This new mode enables the following features:
    - Play 15kHz content on 31kHz monitors
    - Play MS-DOS games at native 70Hz modes (requires disabling force 60fps in core settings)
    - Play hi-res interlaced games (DC, PSX, Saturn, etc.) in progressive
    - Enable or disable scanlines as desired
- [X] Added new `LCD 1024x768@70Hz` video mode for native MS-DOS experience (requires disabling force 60fps in core settings)
- [X] Added scanline options for "Arcade & PC 31kHz" CRT type mode
- [X] Added new fully BLACK scanline option (perfect for 31kHz mode)
- [X] Added missing Ctrl, Alt, Shift keyboard key support (now you can play MS-DOS properly)
- [X] Added new PiBench core for CPU/GPU performance measurement
- [X] Added ability to disable vsync internally at video engine level (used by PiBench)
- [X] Added missing support for analog buttons in ANALOG mode causing also crashes in some cores (A2600, PSX, DC)
- [X] Changed system boot sequence, reducing startup time a few seconds
- [X] Changed (refactored) video engine for improved compatibility with different CRT monitor types
- [X] Changed UI browser to show file type as info instead of extensions (cleaner look and easier identification)
- [X] Changed M3U limit from 256 to 320 files per folder
- [X] Changed Pi3 PSX core options for improved compatibility and performance
- [X] Fixed HDMI LCD video init not properly selecting default 60Hz mode
- [X] Fixed scanlines being displayed when vertical game resolution is equal to native screen resolution
- [X] Fixed `ARCADE 15/25/31KHZ` CRT type mode
- [X] Fixed crash caused by cores reporting more than 6 ports (PSX, DC)
- [X] Fixed DynaRes prioritizing interlaced over progressive modes on PC/31 kHz monitors
- [X] Fixed LCD GRR modes crashing
- [X] Fixed System > Information > Resolution options not displaying native monitor refresh
- [X] Fixed system image creation tool so that it can be now written using the official Raspberry Pi Imager

# v0.50.2
- [X] Improved DC/NAOMI image scaling quality in LCD

# v0.50.1
- [X] Added more available values to the Screen Position X/Y option

# v0.50.0 (Second Private BETA)
- [X] Added internal core version verification
- [X] Updated MAME core to v0.275
- [X] Updated Flycast core to v2.4
- [X] Changed UI file explorer to automatically hide folders with arcade rom names
- [X] Fixed recents not properly handling favorites
- [X] Fixed crash when core is not properly identified
- [X] Fixed saves, bios, assets cache path issue and memory leak

# v0.49.23
- [X] Fixed no sound when booting a game with audio normalization enabled and core starts with total silent

# v0.49.22
- [X] Fixed scanline shader not applied when UI menu is opened

# v0.49.21
- [X] Fixed handheld aspect ratio in CRT mode (also fixes Atari Lynx black screen)

# v0.49.20
- [X] Added modern disk control API v1 to blueMSX core
- [X] Fixed frontend support for old disk control API v0
- [X] Fixed input descriptor infinite loop execution bug

# v0.49.19
- [X] Added dual screen DB info to Soccer Superstars
- [X] Fixed RePlay menu core booting with incorrect video mode after system crash
- [X] Fixed RePlay menu core booting in infinite loop after system crash
- [X] Fixed MAME random performance degradation
- [X] Fixed games displaying black screen when its resolution is higher than the TV's native one

# v0.49.18
- [X] Changed RePlay menu core
    - Fully refactored code to make standarized use of libretro API
    - Fully integrarted images (no more external SDL and PNG file dependencies)
    - Color mode is now 32bit XRGB8888
- [X] Fixed flycast core not properly reseting static variables when dynamic library is unloaded. This caused the frontend to crash due to input descriptors never reloaded.

# v0.49.17
- [X] Fixed a bug when UTF8 chars are used in the core system settings

# v0.49.16
- [X] Changed Screen Test core utility
    - Fully refactored code to make standarized use of libretro API
    - Fully integrarted images (no more external SDL and PNG file dependencies)
    - Color mode is now 32bit XRGB8888
- [X] Fixed chash for cores not having any system setting

# v0.49.15
- [X] Added proper color conversion 0RGB1555 (fixes MAME Virtua Racing)
- [X] Fixed bug in `SET_INPUT_DESCRIPTORS` and MAME 2K3+

# v0.49.14
- [X] Changed the options info text to blue color for better differentiation

# v0.49.13
- [X] Added new system functionality to write frontend events into /var/log/replay.log
- [X] Changed shutdown functionality to properly handle system signals (like soft poweroff)
- [X] Fixed gamepad initialization bug in Dreamcast system

# v0.49.12
- [X] Added new input option to allow all users to control de UI
- [X] Added help hint when hovering over Controller Mapping menu option entry

# v0.49.11
- [X] Added a new additional 8Bitdo M30 default SDL mapping
- [X] Fixed bug in Controller Mapping caused by some controllers having an axis and a buttom mapped to one single physical button

# v0.49.10
- [X] Removed timeout in Test Physical Button and Controller Mapping options.
    - Mapped buttons can now skip mappings when pressed
    - Keyboard space key now also skip mappings when pressed

# v0.49.9
- [X] Fixed a bug in the keyboard controller preventing the Test Physical Button and Controller Mapping options from working properly

# v0.49.8
- [X] Fixed RGB-Pi 2 (prototype) autodetection and initialization

# v0.49.7
- [X] Added .jag file extension support to Atari Jaguar system

# v0.49.6
- [X] Fixed custom controller mappings not loading for several cores and crashing the system randomly

# v0.49.5
- [X] Fixed and refactored the new RGB-Pi 2 DAC init system which was also preventing all RPi4 models from booting

# v0.49.4
- [X] Fixed chash in forders having a big number of m3u files
- [X] Fixed a bug where frontend crashes when trying to open a corrupted rom file

# v0.49.3
- [X] Fixed Home button UI mapping

# v0.49.2
- [X] Disabled Scanline option on Pi3 family due to lack of support for native OGL ES3

# v0.49.1
- [X] Changed coinop countdown to work also when UI is opened.
- [X] Fixed coinop chrashing the system on boot when enabled

# v0.49.0 (First Private BETA)
- [X] Major input manager engine refactor:
    - Added new option to create SDL native physical mappings (XBOX based mappings)
    - Added new Device Port option to redirect controllers to other ports (e.g. P2 can also control P1)
    - Changed Test Button option to display SDL logical button name + SDL physical Id
    - Changed core input remap so that now it is based on the new SDL logical names
    - Changed core input remap so that now it is simplified to only display the current player buttons
    - Changed input remap indicator to simply display if a remap file is in use
    - Fixed UI so that remaps only apply to games
    - Fixed Device Type option not properly applying the user selections
    - Fixed Remap Button options not properly applying the user selections
    - Fixed many bugs in save_input_cfg function
    - Fixed many bugs in load_input_cfg function
    - Removed `LEFT STICK TO DPAD` option since it was confusing and it is not required with the new physical mappings
    - Removed `BUTTONS TO TRIGGER` option since it was confusing and it is not required with the new physical mappings
- [X] Changed vanilla ScummVM by RePlayOS fork

## v0.48.4
- [X] Fixed input test button timeout

## v0.48.3
- [X] Changed DRM default video mode detection before SDL initialization for improved HDMI audio handshake 

## v0.48.2
- [X] Added internal gamepad layout detection for future uses

## v0.48.1
- [X] Fixed small bug on DAC init 

## v0.48.0
- [X] Added new refactored input engine to better support different input devices and fix some bugs
- [X] Added new keyboard engine supporting poll, event, and text modes
- [X] Added new keyboard option to set keyboard in real or command modes
- [X] Added NDS in single screen mode
- [X] Added NDS in CRT screen mode
- [X] Changed native initialization interface for the RGB-Pi 2 Prototype
- [X] Changed GB/GBC into two sepparated systems
- [X] Changed Nintendo DS default screen option to "Bottom Only"
- [X] Changed Amstrad CPC combo button to B to avoid frontend menu combo conflict
- [X] Changed keyboard UI menu button to Windows Key for avoiding key conflicts
- [X] Fixed Commodore 64 core to properly announce RetroPad default controller info
- [X] Fixed Commodore 64 default file mapping buttons
- [X] Fixed XRGB8888 video corruption in some cores
- [X] Fixed game dual screen stacked filter not working properly
- [X] Fixed Amstrad CPC audio (core_audio_sample was not implemented)
- [X] Fixed aspect ratio not set automatically when selecting dual screen modes
- [X] Fixed a small bug where the video engine was not checking if second screen was initialized
- [X] Fixed core default input type not set when new controller device is connected
- [X] Removed Esc (exit) command when frontend is compiled in release mode

## v0.47.0
- [X] Refactored GL texture management to make use of native XRGB8888 and BGR color conversion for improved video quality and performance

## v0.46.4
- [X] Fixed OpenGL pixel format warning due to incomplete texture deinit

## v0.46.3
- [X] Improved performance when doing software based XRGB8888 to RGB565 color conversion

## v0.46.2
- [X] Removed Alpha-Player core until new re-work is completed
- [X] Changed media_player folder name to alpha_player

## v0.46.1
- [X] Replaced color blind option by independent RGB color scale values

## v0.46.0
- [X] Added new native initialization interface for the RGB-Pi 2 Prototype
- [X] Added new option to set different CSYNC modes (Separated H/V, Csync (AND), Csync (XOR))
- [X] Added new gamma video option
- [X] Added display name and vendor in system information
- [X] Changed N64 Emulation profiles (now Quality in Pi5 enables LLE Unfiltered)
- [X] Fixed Xbox 360 Controller triggers
- [X] Fixed missing package libgpiod-dev required by RetroFlag Pi5 Case

## v0.45.0
- [X] Added new audio device options (hdmi, gpio dac (hifiberry), usb dac)
- [X] Added new set of aspect ratio and scalling modes
- [X] Added new set of scan line modes
- [X] Added support for additional Controllers
- [X] Added support for Retroflag Pi5 cases
- [X] Changed GPIO Joy overlay to [Pi5] section in config.txt
- [X] Changed default N64 system options for improved performance
- [X] Fixed bug where system needed two reboots to get sound when using the same SD in another Pi model

## v0.44.1
- [X] Changed Default aspect ratio on 16/9 TVs to 4/3 instead of Native to avoid games with anamorfic resolutions (e.g. 704x224) look streched

## v0.44.0
- [X] Added new sound option to enable experimental volume normalization engine
- [X] Changed UI navigation page limit to 999 items

## v0.43.1
- [X] Fixed bug where system settings was missing one entry in all cores

## v0.43.0
- [X] Added new gpio-joystick driver for Jamma arcade boards
- [X] Added improved USB external drive mount engine
- [X] Added new `LOW LATENCY MODE` option to both global and system/game settings
- [X] Added new gamepads support
- [X] Added CHD back to NGCD supported games and removed CCD
- [X] Changed to NeoCD core for NeoGeo CD system
- [X] Changed logic to disable some CRT-only options when using LCD
- [X] Fixed driver support for TAITO Paddle & Trackball
- [X] Fixed driver support for NAMCO GunCon 2 Lightgun
- [X] Fixed game/system input config file not properly loaded on start or restart games

## v0.42.0
- [X] Added proper video memory flush when loading/unloading games and/or resolution changes
- [X] Added ZX Spectrum libretro core proper PAL & NTSC resolutions
- [X] Added kernel parameter to avoid USB gamepad autosuspend
- [X] Added ability to load custom SDL mapping DB file from <unit>/config/input/sdlusermapsdb.txt path
- [X] Updated retro-bit Sega Saturn SDL mappings
- [X] Updated 8bitdo NeoGeo SDL mappings
- [X] Changed default DC BIOS from HLE to Real BIOS due to some game compatibility issues
- [X] Changed default PSX BIOS from fast to normal BIOS due to some game compatibility issues
- [X] Changed PSX core options to avoid interlacing artifacts when using LCD screens
- [X] Changed 3DO Threaded DSP to disabled due to some game compatibility issues
- [X] Fixed screensaver
- [X] Fixed sound mono downmix not working
- [X] Fixed scan line system and core options not working properly
- [X] Fixed dual screen to avoid enabling the option until system reboot
- [X] Fixed scan lines filter on pixel perfect aspect ratio
- [X] Fixed video reinit speed regresion back again to 1-3 frames speed
- [X] Removed NeoGeo CD listing CHD games since FBNeo does not support CHD format due to licensing conflict
- [X] Removed temporary code for RGB-Pi 2 Prototype initialization from automatic video mode option (moved to manual)

## v0.41.0
- [X] Added a newly fully refactored A/V sync engine, now based on the audio master clock
- [X] Added temporary code for RGB-Pi 2 Prototype initialization
- [X] Updated to new kernel 6.6.62 with support for RPi500
- [X] Changed Dreamcast emulation profiles for improved performance
- [X] Changed "Emulation Quality" to "Emulation Profile"
- [X] Changed method used for calculating realtime FPS
- [X] Removed audio resampler default volume reduction
- [X] Fixed a regression bug with XRGB8888 color conversion

## v0.40.3
- [X] Added black screen screen saver
- [X] Refactored OpenGL code and performed some code clean up

## v0.40.2
- [X] Changed DC RPi5 performance profile
- [X] Fixed bug loading emulation quality profiles

## v0.40.1
- [X] Updated to new kernel 6.6.51 containing many video improvements making interlaced modes much more stable
- [X] Fixed some games and systems not displaying any image due to the use of odd resolutions

## v0.40.0
- [X] Fixed core OpenGL video context reinit (fixes DC Full Framebuffer Emulation in CRT)
- [X] Fixed DC interlaced drawing fields for improved image stability in some games
- [X] Fixed non-working interlaced PAL resolutions
- [X] Fixed silent boot

## v0.39.0
- [X] Added new option to boot into PAL 50 or NTSC 60 mode (useful for some CRT only PAL TVs)
- [X] Added GPU Frequency in System Information option menu
- [X] Changed Default video mode option to CRT/LCD Auto
- [X] Changed all predefault overclock settings for better stability
- [X] Changed Emulation Quality options to Performance, Balanced, and Quality
    - Automatically adjusts core options based on RPi model, and Emulation Quality selected option
- [X] Fixed bug making P1 controlling P2
- [X] Fixed function for getting interlaced video modes in CRT mode 
- [X] Fixed A/V sync in GRR mode in systems running internally at different speed rates
- [X] Fixed A/V reinit in OpenGL based cores when running in CRT in RPi5
- [X] Fixed Screen Test core crashing due to bad compilation
- [X] Fixed firstboot auto-configuration
- [X] Fixed a bug hiding some input options in system menu
- [X] Fixed OpenGL frontend texture sizing bug (fixes DC Full Framebuffer Emulation in LCD)
- [X] Fixes PSX graphic glitches in Oddworld games

## v0.38.0
- [X] Added support for new Raspberry Pi 5 2GB model
- [X] Added ARM64 performance compilation flags
- [X] Added new mono downmix audio option
- [X] Added 60/50Hz Screen Test button toggle
- [X] Added support for many new gamepads and joystics
- [X] Added 5 connection retries with 2 seconds of retry interval for NFS mounting
- [X] Added frontend autoreload functionality on crash
- [X] Updated Amiga Core (2024-09-16). Fixes some game crashes and issues
- [X] Changed Favorites, Recents and Autostart files from absolute to relative paths
- [X] Changed default Linux kernel joystick polling rate to 1ms
- [X] Fixed `RETRO_ENVIRONMENT_SET_SYSTEM_AV_INFO` refresh rate change detection
- [X] Fixed initialization of some gamepad and joysticks (E.g. Astro City Mini)
- [X] Removed login service for improved boot experience and speed

## v0.37.0
- [X] Added HDMI LCD video mode check to make use of progressive resolutions only
- [X] Added power off option (its use is optional)
- [X] Added seven extra skin slots for user custom skins
- [X] Added satellaview missing BIOS to new official pack
- [X] Added fds missing BIOS to new official pack
- [X] Added SD fallback functionality when USB is removed without umounting
- [X] Added ability to set best built-in core settings based on Pi family (E.g. default DC alpha sorting on Pi4/Pi5)
- [X] Updated all cores (2024-08-30)
- [X] Changed boot and system mount points to secure write mode
- [X] Changed default overclock from 2900 to 2800 because some Pi5 not booting
- [X] Changed video mode text list for better readability
- [X] Changed default NDS touch control to Joystick
- [X] Changed predefault performance emu options for N64 and DC in Pi5
- [X] Fixed Aero Blasters PCE crash
- [X] Fixed crash loading Screen Test extra core after playing cores with multy CD support
- [X] Fixed crash loading frontend UI after core not able to load content
- [X] Fixed UI search index buffer overflow
- [X] Fixed custom GCon2 screen flash in DC
- [X] Removed Atari ST due to many emulation and performance issues
 
## v0.36.0
- [X] Added RePlay script updater
- [X] Refactored script launcher
- [X] Refactored timezone functionality
- [X] Refactored reboot functionality

## v0.35.0
- [X] Added script to create user sd FAT partition on first boot
- [X] Added option to show/hide arcade, consoles, computers, handhelds
- [X] Added verbose system option only when frontend is compiled in DEBUG mode
- [X] Fixed MSX BIOS check

## v0.34.0
- [X] Added support for special RePlay Extra cores and scripts
- [X] Added Screen Test extra core (color and geometry)
- [X] Added BIOS script downloader
- [X] Added USB disk I/O performance improvements
- [X] Added storage safe mode (requires manual remount)
- [X] Added custom GCon2 screen flash for improved precision
- [X] Fixed system volume in RPi3 model

## v0.33.0
- [X] Added DynRes interlaced video mode support for Raspberry Pi 3, 4 and 5
- [X] Added Raspberry Pi 3 CRT support for PSX, X68K, IBM PC and SCUMMVM
- [X] Added option to enable/disable overscan reduction in CRT screens
- [X] Added CRT dual screen support
- [X] Added new dual screen UI game filter (stacked and side-by-syde)
- [X] Added UI game filter auto selection on dual screen mode selection
- [X] Added NDS support in CRT mode (only in dual screen stacked mode)
- [X] Added support for 6 players
- [X] Added USB storage support (FAT/FAT32/exFAT)
- [X] Added NFS storage support
- [X] Added bios check when loading games
- [X] Added new RePlay Extra folder
- [X] Added option to autodetect and set time zone (useful for save state names)
- [X] Added new driver support for TAITO Paddle & Trackball
- [X] Added new driver support for NAMCO GunCon 2 Lightgun
- [X] Added initial support for keyboard scancode core inputs (required for MAME TAB OSD)
- [X] Fixed several UI zoom scaling issues
- [X] Fixed RePlay core background tiling and zoom now based on screen resolution
- [X] Fixed screen capture in CRT dual screen modes
- [X] Fixed crash when there are no joysticks connected on loading games
- [X] Fixed UI Game Filter not working with Favorites and Recent games
- [X] Fixed incorrect port device type assigment
- [X] Fixed Replay UI core zoom factor in hi-res modes
- [X] Removed forced CRT 50/60Hz modes due to compatibility and stability issues

## v0.32.3
**IMPORTANT!!! This is the last version containing development code for old RGB-Pi GPIO/DPI standard A/V**
- [X] Fixed bug in audio resampler dynamic audio pitch in single-thread cores

## v0.32.2
- [X] Fixed Raspberry Pi 5 OpenGL core support
- [X] Fixed audio resampler dynamic audio pitch
- [X] Fixed audio not init when moving SD to another different Pi model

## v0.32.1
- [X] Fixed aspect ratio in some systems due to OpenGL texture assigment error when setting game geometry
- [X] Fixed random crash loading systems due to disk control interface not being properly freed

## v0.32.0
- [X] Added new DynaRes 2.0 engine
    - Support for multiple LCD and CRT initialization modes
    - Ability to load system without any connected monitor
    - New screen mode option to set resolution
    - New CRT type option to set monitor type
    - CRT support for all RPi 3, 4 and 5 models (RPi 3 support is limited)
    - RPi3 won't display/support systems running interlaced modes in CRT mode
    - Updated modeline calculator based on latest version of Calamity's SwitchRes
    - Added DRR (Dual Refresh Rate) 60/50Hz support for both CRT and LCD displays
    - Set default HDMI mode to 60hz (max FHD 1080)
    - Enhanced capability for ultra-fast on-the-fly timing adjustments within 1-3 frames Vs. 108-120 frames in DynaRes 1.0
    - Added handheld CRT lowres support
- [X] Added new scalling modes:
    - Integer Scale Overscan (only works in FHD 1080! nearly the original overscan of a CRT)
    - Integer Scale Underscan (useful for special DIY projects)
- [X] Added new functionlity to RePlay start menu core
    - It now properly manage all diferent video modes at boot
    - Fixed background scaling in dual screen modes
    - Fixed background rendering when changing dual screen modes from UI
    - Improved performance
    - Background rotation
    - Uses its own native aspect ratio different from other cores
- [X] Added current resolution in information option
- [X] Added automatic roms folder creation functionality
- [X] Added per system/game X/Y position
- [X] Improved X/Y position option to automatically scale based on current resolution
- [X] Improved audio and video per frame speed accuracy and synchonization
- [X] Fixed core speed when running multithread cores
- [X] Fixed crash when changing a RePlay option from game menu
- [X] Fixed bug loading custom paths from cfg file
- [X] Fixed UI scaling in dual screen vertical mode
- [X] Fixed game input remaps affecting UI button actions

## v0.31.0
- [X] Added virtual disk engine
- [X] Added filter to hide all files contained in a M3U file
- [X] Added initial support for Egret II mini spinner/trackball controller (NOT TESTED)
- [X] Added input option for checking button IDs when pressed
- [X] Changed option Shoulders to Triggers (digital to analog) to Buttons to Triggers supporting 3 configurations:
    - Buttons 1/2 - Useful in arcade/jamma
    - Buttons 2/3 - Useful in arcade/jamma
    - Buttons 9/10 (L/R) - Useful in arcade/jamma and SNES like gamepads
- [X] Changed all "Reset ..." option labels to "Remove ..."
- [X] Fixed save/load slot name not updated when overrided
- [X] Fixed core crashes due to a bug in `RETRO_ENVIRONMENT_SET_MESSAGE`
- [X] Fixed save/load crash getting label 
- [X] Fixed save/load name display lenght

## v0.30.0
- [X] Added new system core remapping engine
- [X] Added support for Raspberry Pi Zero 2
- [X] Added Shoulders to Trigger (digital to analog) to both system and game input option menu. (e.g. allows playing Outrun using digital controls)
- [X] Added Left Stick to DPAD (analog to digital) to both system and game input option menu
- [X] Added option to hide Media Player
- [X] Changed some RePlay UI design patterns
    - Added .. entry in systems if not in menu core
    - Added replay options entry in systems if in menu core
    - Added replay options entry in system menu
    - Added .. entry in replay options (same action cmd as start btn)
    - Changed input and settings labels in system menu
    - Changed home btn as quick direct access back to system menu if not in menu core
    - Removed thread titles to improve readability and performance
    - Removed start action cmd
    - Removed start ui labels
    - Removed core name info inside all system settings
- [X] Changed Kiosk hardcoded values to whitelist
- [X] Fixed performance issue in Replay options > video menu

## v0.29.0
- [X] Added global mouse support
    - Only one mouse is currently supported
    - Mouse works no matter the player number or port
- [X] Added start button emulation via middle mouse button (opens ScummVM menu)

## v0.28.0
- [X] Added new Media Player system (alpha status)
- [X] Added new per system or game custom settings:
    - Aspect Ratio
    - Volume
    - Performance Level
- [X] Added ability to downscale in Pixel Perfect aspect ratio mode when content has more resolution than the screen
- [X] Added libretro SET_MESSAGE and SET_MESSAGE_EXT API implementation (OSD core messages)
- [X] Added menu refresh after option command execution
- [X] Fixed action command executed when option is disabled
- [X] Fixed crash when input.cfg is missing
- [X] Fixed OpenGL bug not properly clearing main FBO making content backgroung to draw garbage in some scenarios

## v0.27.0
- [X] Added game system settings engine and menu options
- [X] Added color highlight to option values for better readability
- [X] Added core name and version to game settings menu
- [X] Added linear interpolation to glcores with vertical resolution >= 480
- [X] Added system options blacklist functionality
- [X] Added system options default configurations for both LCD and CRT functionality
- [X] Added company names to system view for better grouping and sorting
- [X] Added default Roland GM sound font to ScummVM system
- [X] Updated libretro API interface header file
- [X] Changed Home btn so that it always returns to system menu
- [X] Changed `RETRO_ENVIRONMENT_GET_TARGET_REFRESH_RATE` behaviour (fixes ScummVM)
- [X] Changed favs and recent game display names (prettyfied)
- [X] Fixed crash for cores not supporting savestates
- [X] Fixed gl_init on `RETRO_ENVIRONMENT_SET_SYSTEM_AV_INFO` (fixes BLARGG filters)
- [X] Fixed audio gpio dac output selection in audio options (developer purposes)
- [X] Fixed incorrect FBO passed to gl-cores when requesting the same in `RETRO_ENVIRONMENT_SET_HW_RENDER`
- [X] Fixed recents when same roms and different core exists
- [X] Fixed some DC crashes by adding drm_deinit to core_unload_game
- [X] Fixed crash on exit due to duplicated video deinit
- [X] Fixed OpenGL inverted vertical coords after a gl-core game crashes on start
- [X] Fixed name duplication issues in favs and recents (internal company prefix)
- [X] Removed .ipf rom support due to copyright issues

## v0.26.0
- [X] Added MAME 2K3+ system
- [X] Fixed input info display lenght
- [X] Removed SEGA ST from boot to folder option

## v0.25.0
- [X] Added new system menu screen
    - Added new save/load UI system engine
    - Added resume/reset game functionality
- [X] Added system version information in replay optons menu
- [X] Added new default background and system logo
- [X] Updated all cores (compiled on 2023-12-17)

## v0.24.0
- [X] Added boot to system folder option
- [X] Added Philips CD-i system (do not support FMV games)
- [X] Added 3DO system
- [X] Added Atari Lynx system
- [X] Added Nintendo DS system (RPi5)
- [X] Added single monitor option (less performance impact when two monitors are connected)
- [X] Added ability to change audio output device without rebooting the system
- [X] Added ability to remove recents
- [X] Added ability to automatically filter out systems not supporting CRT mode
- [X] Added ability to automatically set default aspect ratio when selecting dual/single monitor mode
- [X] Added player/controller information
- [X] Fixed resolution for cores not honoring `RETRO_ENVIRONMENT_SET_GEOMETRY`
- [X] Fixed deemed extensions in favs and recents
- [X] Fixed recents not working with arcade games
- [X] Fixed libretro log levels
- [X] Fixed crash unloading sound engine when bad rom is loaded
- [X] Fixed UI scaling bug on dual monitor mode

## v0.23.0
- [X] Added Raspberry Pi 3B/3B+/3A+ support
- [X] Added new libretro based configuration engine for system and cores
- [X] Added system info (eth IP, wlan IP and available space)
- [X] Added gamepad test rumble support option
- [X] Added screen position X/Y option for CRT mode
- [X] Added autostart game functionality
- [X] Added Kiosk mode config parameter
- [X] Added option to set Select button for setting favorites
- [X] Added volume configuration to the audio resample engine + volume option
- [X] Added MAME system
- [X] Added self restart capability in case that loading a rom crashes
- [X] Added system option to flter out by vertical and horizontal games
- [X] Added performance level profile option
- [X] Added firstboot time auto configuration based on RPi model
- [X] Added option value info text support
- [X] Added system information
- [X] Changed Python utility to generate arcade title info from FBNeo + MAME full Arcade DAT
- [X] Fixed incorrect Full Native and Integer Scaled aspect ratios on some games
- [X] Fixed bug drawing dimmed files extensions
- [X] Fixed several bugs when saving and displaying arcade games in favorites and recent
- [X] Fixed crash and bug on letter navigation functionality on recents and system folders
- [X] Fixed analog-to-digital option making dpad not working when disabled
- [X] Fixed internal UI view Id state
- [X] Changed default alsa volume levels to 80% (80-100% can cause saturation on some systems)

## v0.22.0
- [X] Added HDMI dual screen support with automatic detection
    - Added duplicated display mode
    - Added side-by-side extended display mode
    - Added vertical stack extended display mode
- [X] Added Raspberry Pi 4/5 model detection
- [X] Fixed UI video corruption after pause

## v0.21.0
- [X] Added pause functionality when UI menu is open
- [X] Added system halt state (P key) for CRT user photos 
- [X] Fixed some UI memory leaks

## v0.20.0
- [X] Added arcade naming database engine
- [X] Added supported file extensions filter
- [X] Added Sega Game Gear in extended view mode
- [X] Added UI text scrolling effect
- [X] Added Python utility to generate arcade title info from FBNeo full Arcade DAT
- [X] Improved UI message engine performance
- [X] Improved configuration engine performance when reading files
- [X] Fixed Atari 2600 horizontal resolution (in replay)
- [X] Fixed Amstrad CPC horizontal resolution (in core)
- [X] Fixed a crash when core incorrectly reports a NULL configuration value
- [X] Fixed UI dimmed font icon chars
- [X] Fixed UI folder ellipsis position
- [X] Removed ScummVM core Exit button (not needed)

## v0.19.0
- [X] Changed core neocd by FBNeo (more accurate)
- [X] Changed core mednafen_supergrafx by mednafen_pce (more accurate)
- [X] Fixed UI in 32 bit XRGB8888 pixel format
- [X] Updated all cores (compiled on 2023-09-17)

## v0.18.0
- [X] Added option for selecting the menu hotkey (Home button, Hold Start, and Select + Start combo)
- [X] Added logic to SDL to check if monitor is powered on
- [X] Added video option for helping color blind people (Protanopia, Deuteranopia and Tritanopia)
- [X] Added Dark/Light scanline filters
- [X] Added Recent played games folder
- [X] Changed audio resampler engine to always output at 48000 kHz instead of dynamic native rates
- [X] Fixed HDMI audio handshake in some monitors/TVs
- [X] Fixed favorite foldes sorting

## v0.17.0
- [X] Added Coin-op timer game mode
- [X] Added favorites info message (add/remove)
- [X] Added favorites game launcher functionality

## v0.16.0
- [X] Added new functionality to set proper UI boot menu aspect ratio and resolution

## v0.15.0
- [X] Improved UI performance
- [X] Fixed UI memory leak (items index mismatch)
- [X] Removed unused code (code clean up)

## v0.14.0
- [X] Added new video_show_info option and info message
- [X] Added controller info message
- [X] Added fps counter info message

## v0.13.0
- [X] Added initial information message engine
- [X] Changed UI font to embeded hex compiled code
- [X] Changed UI rotation and activation logic
- [X] Fixed system filter list (read only supported systems)

## v0.12.0
- [X] Added new audio gain engine to avoid clipping artifacts on high freqs
- [X] Added new audio buffer/unpause engine on init
- [X] Added new Full Aspect Ratio scaling mode
- [X] Added system UI swap A/B buttons option
- [X] Added logic to set the controller status to ready only when connected and not buttons are phisically pressed
- [X] Added SN30 Gamepad mapping to game controllers DB
- [X] Added new Favorites engine
- [X] Added default Game Boy Player mode to GBA core (rumble support)
- [X] Added wait state until a monitor is connected on program start
- [X] Added improved debug system levels
- [X] Added basic UI/UX features
    - List menus only loops when using (UP) and (DOWN)
    - Allow going back using both (B) button or (..) special entry
    - Allow back navigation full index history
    - Dimmed file extension color
    - Hide menu when launching game from UI
    - Hide menu when launching game from CLI
- [X] Fixed crashes on several cores where log info introduces bad chars
- [X] Fixed Keyboard fallback game controller
- [X] Fixed menu not displayed with home button afer rotating
- [X] Fixed DC crash when unloading core
- [X] Fixed N64 crash when unloading core
- [X] Fixed verbose DEBUG mode not working fine on non ssh session
- [X] Fixed N64 game launcher crash
- [X] Fixed DC game launcher crash
- [X] Fixed SNES game launcher crash
- [X] Fixed FBNEO game launcher crash
- [X] Fixed N64 bad textures when launched from UI
- [X] Fixed DC bad textures when launched from UI
- [X] Fixed standalone game launcher
- [X] Fixed save/load functions
- [X] Fixed no HDMI sound when launching games from UI
- [X] Fixed audio stuttering for some games on load
- [X] Fixed gamepad not working on PSX games when launched from UI

## v0.11.0
- [X] Added new audio engine
    - Based on Dynamyc Rate Control
    - Based on SINC resampling algorithm
    - Low latency and CPU ussage

## v0.10.0
- [X] Added initial UI engine
    - Integer scale
    - Rotation +/-90
    - Auto scaling factor
- [X] Added 4 players support
- [X] Added controller sorting engine
    - Player number assigned by connection order
    - Connected controllers keep player number
    - New controllers take first free player number
- [X] Added new input configuration file
- [X] Added controller rumble implementation
- [X] Added input descriptors implementation
- [X] Added controller info implementation
- [X] Added support for 0RGB1555, XRGB8888 and RGB565 pixel formats

## v0.9.0
- [X] Added dynamic rate control for Atomis/Naomi/DC games running at 60/30 fps
- [X] Added core assets directory implementation
- [X] Added disk control interface version implementation
- [X] Fixed cores that request OpenGL ES 3.0 context instead of 3.1

## v0.8.0
- [X] Added a/v sync to content engine (i.e. run PAL games nicely)
- [X] Added headphone/hdmi audio output selector
- [X] Fixed crash when unloading games using core threading

## v0.7.0
- [X] Added custom input poll for cores not honoring libretro input poll callback
- [X] Added new option to display FPS
- [X] Fixed PSX support
- [X] Fixed all libretro-gl core performance issues
- [X] Fixed crash when booting with monitor powered off
- [X] Fixed crash when saving SRAM on some games
- [X] Fixed screenshot crashes in some cores
- [X] Fixed savestate crashes in some cores
- [X] Fixed SRAM crashes in some cores

## v0.6.0
- [X] Added video scalling configurations (Full 4:3, Native 1:1, Integer Scaled HV)
- [X] Added user screenshot functionality (F10)
- [X] Added system screenshot functionality (on savestates)
- [X] Fixed several bugs in the configuration file engine

## v0.5.0
- [X] Added system option to enable/disable verbosity
- [X] Added load/save system and core configuration file support
- [X] Added DragonRise controller mappings
- [X] Added user savestates support (F5/F9)
- [X] Added support for .zip files (only supported cores)
- [X] Fixed crash when pressig keyboard arrows with a controller connected
- [X] Fixed keyboard/controller priority when connected and/or disconnected

## v0.4.0
- [X] Added support for native SRAM save files
- [X] Added initial support for libretro-gl cores

## v0.3.0
- [X] Added basic system configuration file engine
- [X] Added automatic core identification
- [X] Added new input engine with controller DB
- [X] Added analog to digital input option

## v0.2.0
- [X] Added automatic monitor EDID video selector (best mode)
- [X] Added new audio sync engine
    - Low latency
    - Prevents buffer underrun and overrun
    - Adaptative speed to video refresh rate

## v0.1.0
- [X] Added support for Raspberry Pi 4 using KMS/DRM, EGL, GBM and OpenGL ES 3.X
- [X] Added basic support for audio and input via SDL2
- [X] Added basic support for non-libretro-gl cores
