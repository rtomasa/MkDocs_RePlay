# Changelog

### v2.2.16

- **Updated cores:** Opera (3DO), Virtual Jaguar, ScummVM (new fork), GameMaker (new), Alpha Player, Dolphin (GC, Wii, Triforce), LRPS2 (PS2)
- **Created new `replay_bios_v18.zip` pack:**
    - Added some required Native Game files
- **Updated Alpha Player to v2.12.0**
    - Added support for same-name external `.ass` subtitles
    - Fixed external `.srt` subtitles being reported as loaded without displaying any cues
- Updated Credits (special thanks to Antonio Abad and Chris Skitch)
- **Added `REPLAY NATIVE GAMES`** using `roms/native_games` for Raspberry Pi 4/5, supporting:
    - PUBLIC: GameMaker games (`.zgm` ZIP archives)
    - PUBLIC: ScummVM games (`.scummvm`, `.svm`, and `.zsvm` files)
    - INSIDERS: Duke Nukem II
    - INSIDERS: Castle of Illusion
- Added `.zsvm` support in `roms/scummvm` and removed ScummVM M3U shortcuts; launch `.scummvm`, `.svm`, or `.zsvm` files directly
- **Direct ZIP loading for native games with supported packages.** Select an archive such as a ScummVM `.zsvm` file from your game list, and RePlay opens the files inside as the game needs them.
    - RePlay reads uncompressed files straight from the ZIP. Files compressed with Deflate are unpacked the first time the game opens them and kept in RAM for quick access when reopened.
    - RAM usage grows with the total unpacked size of the files cached during play. The cache has no size limit, and closing the game frees that memory.
    - Saves and changes to game files go into the game's save folder, keeping the original ZIP intact.
- Added an internal ScummVM naming database with 12,412 game IDs, displaying full game names for matching ScummVM filenames in `roms/scummvm` and `roms/native_games`, including Favorites and Recents; unknown or ambiguous IDs retain their filename-based names
- Added `VISIBILITY > SHOW NATIVE GAMES` to show or hide ScummVM and Native Games in the main menu.
- Added `QUICK RESUME` option enabled by default in `SYSTEM` settings.
    - Choose `POWER OFF` or tap a supported power button to enter standby and keep the running game in RAM.
    - Press any keyboard key, hold **Start** for one second, or tap a supported power button to wake.
    - Standby disables video output, closes the audio device, and uses the CPU's powersave governor.
    - The Raspberry Pi 5 uses its red LED to indicate standby.
- Added `DISPLAY OFF` under `VIDEO > SCREEN SAVER`. Active Link Play sessions use the `BLACK` screensaver so play can continue.
- **Added support for libretro asynchronous audio** required by some port game engines
- Fixed Nintendo Classic controllers
- Fixed empty setting value menus in `SYSTEM SETTINGS` for external and other cores that provide v2 options without categories
- Fixed D-pad Up/Left mappings to L2/R2 analog triggers not registering input across systems (#528)
- Fixed deinterlaced video in Alpha Player
- Fix Vulkan menu placement on dual displays
- Disabled SDL Nintendo Classic HIDAPI by default to avoid USB input stalls reported with the 8BitDo 64 controller in Switch mode

### v2.1.0

- Removed the Insider requirement for the experimental Vulkan renderer and Nintendo GameCube, Nintendo Wii, and Arcade Triforce (Dolphin) cores on Raspberry Pi 5; these cores still require Vulkan, and Sony PlayStation 2 remains Insider-only
- Added `ANALOG FILTER` with `RGB`, `S-VIDEO` and `COMPOSITE` modes, and dynamic `DITHER BLENDING` for pixel-pattern transparencies; supports NTSC/PAL content across systems, consistent colour levels, non-integer scaling and independent display effects without changing core options
- Improved `DISPLAY FILTER` (previously `SCANLINES`) with new effects (`SCANLINES LIGHT`, `SCANLINES MEDIUM`, `SCANLINES STRONG`, `SCANLINES MAXIMUM`, `CRT TV`, `LCD GRID DARK`, `LCD GRID LIGHT`, `LCD RGB`, `LCD BGR`, `LCD DMG`) with native-pixel alignment across output resolutions, non-integer scaling, brightness-adaptive scanlines, filtering to reduce moiré, and core-palette preservation in LCD modes
- **Added support for external libretro systems** (check the official website for detailed information)
- Added `VISIBILITY > SHOW EXTERNAL SYSTEMS` below `SHOW HANDHELDS` *(`ON` by default)*, with a distinct PICO-8 extended orange folder icon for external systems
- Added `type=folder` to the configuration REST API to read and update the active game's folder settings, matching the UI's folder scope
- Added `screen_type` to the REST API status response to report the active CRT/LCD mode, including when using automatic detection
- Added the `delete_config` REST API endpoint to delete system, folder, and game settings files without resetting running settings, with optional target guards against system/game changes
- Fixed failed game launches creating or reordering entries in Recents, including launches from Favorites and remote control
- Fixed core-loading failures to report missing dependencies or entry points and return to the menu, and ensured core save directories exist before use
- Fixed keyboard input crashes after switching from MAME to FBNeo or another core that does not register a keyboard callback

### v2.0.60

- **Added automatic gameplay screenshots when saving states**, so now `SAVE STATE`/`LOAD STATE` menus show the selected slot's screenshot above the list
- Added slot numbers alongside timestamps in `SAVE STATE`/`LOAD STATE` menus, including empty slots
- Changed live CRT horizontal size/shift to apply generated timings without rebuilding DRM/GBM/EGL, with confirmation after application and exact timing rollback
- Changed system settings, core options, and system input value lists to open with the cursor on the currently configured value and display its page
- Changed `TRACK PLAY TIME` moved from `SYSTEM` into `PLAY STATS` and renamed it `TRACK PLAY STATS` so tracking can be enabled or disabled alongside its statistics
- Fixed identical controllers without serial numbers claiming each other's saved player assignments; assignments now use their physical USB paths
- Fixed long system option values, including the `INFORMATION` page time server URL, to scroll when selected while keeping their labels readable
- Fixed `SAVE STATE`/`LOAD STATE` list navigation to return to the first page when moving down past the last slot

### v2.0.59

- Added `SCREENSHOT UI` in `SYSTEM` options to include or exclude the interface, notifications, and achievement overlays in screenshots *(`OFF` by default)*
- Added RePlay custom options inside a `REPLAY OPTIONS` submenu at the end of `SYSTEM` settings
- Added per-system multi-screen overrides to the `REPLAY OPTIONS` submenu
- Added an updated version of the Atari Jaguar CD core including support for CHD format
- Fixed the default background style to `SCROLLING`
- Removed the background animation toggle and replaced with a `STATIC` a new background style

### v2.0.58

*Used for internal development testing*

### v2.0.57

- Fixed Update package download messages to show completed OTA downloads, then `Rebooting...`, before restarting

### v2.0.56

- Fixed Update package download counts

### v2.0.55

- Added persistent `config.user.txt` for custom boot settings that survive system updates
- Added package download counts to the `UPDATES` page as `Downloading X/Y`
- Fixed duplicate recent game entries when launching the same game from Favorites and its directory

### v2.0.54

- Changed controller assignment to use the UI `OK`/`CANCEL` buttons and respect the UI A/B swap setting
- Changed CRT horizontal size and shift to apply live with confirmation and automatic rollback
- Fixed interactive input and confirmation prompts to remain visible while pending and display results immediately
- Fixed CRT video rebuilds to use the generated calibration timing instead of a matching EDID mode
- Fixed Alpha Player to use consistent NTSC/PAL timing profiles during loading, live changes, and hotplug recovery

### v2.0.53

- Added direction labels to X and Y stick axis mappings for both sticks
- Added shared game and Ambiscan shader effects between OpenGL ES and Vulkan
- Changed PSX default options to improve emulation accuracy
- Changed explicit OSD messages to replace the current message immediately
- Fixed the missing libchdr frontend dependency that prevented CHD images from working with RetroAchievements
- Fixed Raspberry Pi GPU frequency reporting to show the configured maximum instead of the startup clock
- Fixed explicit OSD messages to remain visible regardless of the log level

### v2.0.52

- **Completed a major overhaul of the RePlayOS base system:**
    - Rebuilt OS images with Raspberry Pi's `rpi-image-gen`
    - Made it possible to upgrade offline by reflashing an existing RePlayOS v2 SD card with a compatible image while preserving the exFAT `replay` data partition
    - Packaged RePlayOS components as coordinated, versioned Debian packages
    - Added a dedicated, signed Debian package repository for safer OTA updates
    - Made OTA updates transactional, with offline installation and automatic recovery
    - Replaced `wpa_supplicant` with IWD for simpler Wi-Fi setup and automatic WPA security detection
- **Added custom forked Flycast core including the following improvements:**
    - Enabled GLES 3.1 OIT (Order-independent transparency) AKA Alpha Sorting Per-Pixel
    - Optimized ARM64 framebuffer emulation paths (3.9x performance improvement)
- **Added an Experimental Raspberry Pi 5 Vulkan engine** for Vulkan and software-frame libretro cores:
    - Compiled Vulkan support into frontend binary while showing and enabling `PREFERRED RENDERER` only on Raspberry Pi 5
    - Retained OpenGL ES as the default and as the native path for OpenGL cores
    - Retained software-frame core rendering through the existing compositor
    - Preserved CRT modes, dual cloned displays, UI composition, and HDMI hotplug recovery
    - Preserved headless Vulkan core contexts across DRM/EGL monitor-topology rebuilds
    - Made native Vulkan-to-KMS composition implicit when Vulkan is selected
    - Added single- and dual-display LCD/CRT gameplay, direct atomic Switchres modesets, cloned/side-by-side/vertical/smart layouts, UI/overlay alpha composition, rotation, colour/gamma controls, video filters, lightgun flash, Ambiscan backgrounds, screenshots, and screen-saver rendering
    - Kept a Vulkan-to-GLES DMA-BUF bridge lazy and internal for genuine KMS/capability recovery, cached unchanged overlay uploads, and retained release-build CPU/GPU and presentation-latency profiling through `REPLAY_VULKAN_PROFILE=1`
- Added experimental Nintendo GameCube, Nintendo Wii, and Arcade Triforce (Dolphin) cores, available on Raspberry Pi 5 when Vulkan is enabled
- Added an experimental Sony PlayStation 2 (LRPS2) core, available only to Insiders on Raspberry Pi 5 when Vulkan is enabled
- Added Atari Jaguar CD system on Raspberry Pi5
- Added Nintendo Virtual Boy system as a standard console on all Raspberry Pi models
- **Created new `replay_bios_v11.zip` pack:**
    - Added PS2 required bios
    - Added Jaguar CD required bios
    - Added GC required system files
- **Added frontend integration for the new RePlayOS OTA updater:**
    - Added `REPLAY OPTIONS > UPDATES` with update status and last-check time
    - Added selectable `STABLE` and `TESTING` update channels
    - Added non-blocking update checks with live status refresh
    - Added background update preparation followed by automatic reboot into offline installation
    - Disabled update actions while an operation or scheduled transaction is active
- **Updated Alpha Player to v2.11.0:**
    - Smoother video playback without periodic pauses, freezes, or frame shaking
    - More reliable seeking, with video and audio resuming together at the selected time
    - Improved playback and seeking for older MPEG, DivX, and Xvid videos
    - Automatic support for AVI files that use packed B-frames
    - Better recovery from damaged or inaccurate audio and video timestamps
    - Reduced unnecessary decoding work and buffer growth while seeking or pausing
    - Reduced verbose FFmpeg logging overhead in debug builds, especially for H.264 videos
- Added custom PS3 DualShock/Sixaxis USB autopairing service
- **Added many UI/UX improvements and fixes:**
    - **Added a new UI font:**
        - Replaced the 5×5-pixel monospaced font with a custom, variable-width 4×5-pixel font
        - Improved readability
        - Allowed more text to fit on screen
        - Permanently enabled a 1-pixel black text shadow
    - **Improved the information area:**
        - Added marquee scrolling for long information text
        - Added libretro core option category and definition descriptions to core `SYSTEM SETTINGS`
        - Added system information in recents and favorites
        - Added prioritized notification queuing with live status/progress updates, repeated-message replacement and full libretro message handling
    - Improved the default RePlay skin to provide better contrast
    - Added several procedurally and animated generated background styles, selectable under `SYSTEM`
    - Added targeted asynchronous UI jobs for directory scanning and metadata collection, image decoding and preview preparation, network/update work, slow storage or external-operations probing, and SDL device hotplug; a dedicated monitor handles joystick updates and a low-priority worker handles gamepad open/close while frontend state and controller configuration stay on the main thread
    - Refreshed controller state continuously in the background, so games receive a recent, complete controller snapshot whenever they check input; this improves quick input reliability while keeping slow device updates out of gameplay.
    - Added core-aware asynchronous savestate saving: state files are written atomically on a low-priority worker, cores that opt in through `RETRO_ENVIRONMENT_SET_SAVE_STATE_IN_BACKGROUND` can serialize off the main thread, and pending saves are drained safely during loads and shutdown
    - Added hold-to-repeat volume adjustment using L2/R2 in the UI
    - Fixed occasional blank notifications
    - Fixed the frontend UI menu colors and transparency rendering black during PPSSPP movie playback
    - Moved the Pi 5 add-on setting from its own `ADD-ONS` group to `SYSTEM`
    - Option to show/hide files referenced by M3U playlists
- **Added new system options and features:**
    - **Redesigned controller assignment and input mapping:**
        - Added persistent `PLAYER 1`-`PLAYER 6` controller assignments that follow distinguishable controllers across restarts and USB port changes
        - Added per-player controller assignment, physical mapping, input testing and rumble testing; displaced controllers automatically move to the first free player slot
        - Added `RESET PLAYER ASSIGNMENTS` to restore automatic connection-order assignment
        - Added a default `AUTO` mode to `ALL USERS CONTROL UI`: P1 exclusively controls the UI while assigned, and the remaining players can control it when P1 is unavailable
        - Added live button/axis capture for game mappings and clearer `P1`–`P6` game-port forwarding, without changing UI controls
        - Added folder input profiles with `GAME > FOLDER > SYSTEM > DEFAULT` priority and a visible active-profile indicator
        - Added folder settings profiles with `GAME > FOLDER > SYSTEM > DEFAULT` priority and a visible active-profile indicator
        - Kept SDL database mappings separate from game profiles and fixed physical remapping names from changing player assignments
        - Fixed disconnected or remapped controllers resetting unrelated player mappings; each saved profile now keeps all six player ports together
        - *Existing input profile files are not migrated and must be recreated*
    - **Added live CPU and GPU usage to `REPLAY OPTIONS > INFORMATION`:**
        - CPU usage reports the RePlay process load, where 100% represents one fully occupied CPU core and multithreaded cores can exceed 100%
        - GPU usage reports the RePlay process V3D load using the greater of the bin and render engine utilization
        - Usage sampling runs in a background worker only while the `INFORMATION` screen is open
    - **Added `REPLAY OPTIONS > LINK PLAY`** for core-managed link-cable, wireless, serial, and LAN multiplayer
        - Supports menu-selectable host/client modes and LAN discovery, `replay.cfg`/REST configuration, compatibility checks, and disables time/state manipulation while connected
        - *As of 21 August 2026, only Atari Jaguar and Nintendo DS cores support this link protocol*
    - **Added new `REPLAY OPTIONS > PLAY STATS` option group:**
        - `CURRENT GAME TIME` = Time spent in the currently running game
        - `CURRENT SESSION TIME` = Total play time during the current RePlayOS session
        - `PLAY TIME THIS WEEK` = Total play time during the current week
        - `TOTAL PLAY TIME` = Lifetime play time across all games
        - `GAMES PLAYED` = Number of unique games launched
        - `TOTAL SESSIONS` = Number of RePlayOS sessions
        - `AVERAGE SESSION TIME` = Total play time ÷ sessions
        - `LONGEST SESSION` = Longest continuous RePlayOS session
    - **Added `REPLAY OPTIONS > SYSTEM > DATA LOCATION`:**
        - `STORAGE UNIT` preserves the existing per-unit locations for skins, core/game settings, input mappings, saves, save states, and captures
        - `LOCAL SD` keeps those files under `/media/sd`, allowing multiple users to share an NFS (or any other storage device) ROM library while retaining independent local data
        - ROMs, BIOS, favorites, and recents continue to use the selected storage unit
        - Playtime remains local to the SD card, independent of the selected data location
        - Changing the option never copies, merges, or deletes existing data
        - Changing storage or data location now provides a five-second cancel window; after it expires, a running game is closed and the RePlay menu core is reloaded before storage is reconfigured
    - Added live application of `VIDEO CONNECTOR`, `VIDEO MODE`, `MULTI SCREEN`, `LCD TYPE`, and `CRT TYPE` changes with a fixed three-second cancellation countdown before rebuilding the video stack
    - Added immediate live application of `AUDIO OUTPUT` changes, preserving the current output and configuration when the requested device is unavailable
    - Added `REPLAY OPTIONS > SYSTEM > WI-FI` to enable or disable Wi-Fi immediately and persist the choice across restarts
    - **Updated the Net Control REST API:**
        - Added all play statistics to the `/api/v1/get_playtime` response, including Most Played Game and Most Played System
        - Removed the obsolete `wifi_mode` managed configuration option after the IWD migration
    - Updated game menu button navigation when opening and closing the UI
- **Added fast-forward functionality** (**Select** + **R2**)
- **Added a manually maintained arcade database** for games missing from the generated MAME database:
    - Added Mushihime-Sama Matsuri Ver 1.5 (`matsuri15`)
    - Added DoDonPachi SaiDaiOuJou (`ddpsdoj`)
- Added audio processing and frontend rendering optimizations
- Updated `gamecontrollerdb.txt`
- Replaced frontend-managed EEPROM installation with a read-only minimum-version warning
- Changed the terminology from NRR (Native Refresh Rate) to GRR (Game Refresh Rate) to avoid confusion
- Changed `credits.json` file location to avoid issues on clean ISO installations
- **Changed the default OS setting `force_turbo=1` to `core_freq_fixed=1`:**
    - Fixed incorrect HDMI pixel-clock programming on Raspberry Pi 3
    - Fixed out-of-sync CRT and Game Refresh Rate (GRR) video modes
    - Fixes Pi4 USB3 power drops
    - Restored correct 60 FPS frame pacing on LCD displays
- Fixed stale DRM/GBM scanout buffer ownership after hot-plugging from a CRT DAC to an HDMI LCD, which caused a black screen and repeated CRTC `Device or resource busy` page-flip errors when launching a game
- Fixed some Flycast NAOMI games losing video and making the UI menu invisible after runtime AV geometry changes when threaded rendering was enabled
- Fixed PSX displaying the advanced options when `VISIBILITY > ADVANCED SYSTEM SETTINGS` is disabled
- Fixed PSX displaying BIOS information on boot when info logging is disabled
- Fixed Neo Geo Pocket missing the CRT ambiscan default
- Removed `xbox_drv_installer.sh` since it is not compatible with OTA updates and can break on kernel changes/updates

### v1.8.0


#### Patreon Poll Winner

*Selected by RePlayOS supporters through the Patreon feature poll and available to all users.*

- **Reworked UI skins:**
    - Replaced numeric skin slots with named skin folders and `skin.json` manifests
    - Added automatic custom skin discovery from the active SD, USB, NVMe or NFS unit
    - Added per-system `menu.png`, `selector.png` and `info.png` overrides
    - Added component-level fallback to the selected base skin and bundled RePlay skin
    - Added automatic skin folder creation and OTA cleanup of the obsolete numbered image layout

#### Other Changes

- Added contentless startup through any empty file with a valid system extension when the selected core supports it (Amstrad CPC, Commodore 64, Microsoft MSX and ZX Spectrum)
- Added new `SONY PLAYSTATION PORTABLE` system
- **Created new `replay_bios_v9.zip` pack:**
    - Added PSP required bios assets files
    - Added updated MAME plugin files
- Updated all cores (compiled on 31/07/2026)
- Updated internal arcade database up to MAME 0.289
- **Updated Alpha Player:**
    - Fixed MIDI content failing to load when frontend raw MIDI output is selected but no MIDI device is available
    - Added fallback from unavailable frontend raw MIDI output to the default SoundFont renderer
    - Fixed audio-only seek timeouts causing MP3 playback to rush toward EOF
    - Fixed forward seeks past the end of media stopping at the ended state and reporting `100%`
    - Changed media title OSD to display the file name instead of embedded metadata title
    - Added audio `PREFERRED LANGUAGE #2` fallback option
- **Updated RetroAchievements:**
    - Added CHD support
    - Added a 30-second network wait before launching autostart games giving Ethernet/Wi-Fi time to acquire an IP address
    - Fixed loading before delayed core memory maps were exposed, fixing Game Boy DMG/Color/Advance
    - Fixed PSX support
- **Updated AV Test Core:**
    - Fixed PAL/NTSC switching: 240p now reports NTSC 59.94 Hz, 288p reports PAL 50 Hz, with region and geometry updated consistently
- Added `REPLAY OPTIONS > CREDITS` with top supporters and special-thanks credits
- Added `SYSTEM > TRACK PLAY TIME` to track and display playtime per system, per game, per session and total playtime from `REPLAY OPTIONS > INFORMATION`
- Added the `/api/v1/get_playtime` REST API endpoint for retrieving tracked playtime data
- Added UI volume button bindings to L2/R2 *(works only while the UI is open)*
- Added controller mapping visual prompts on top of the UI
- Added `REPLAY OPTIONS > VISIBILITY` toggles for favorites, recents and extras
- Added Replay Control installation and uninstallation scripts to extras
- Changed CRT Ambiscan predefaults to disable it for regular CRT systems, use `FLAT` mode for handheld CRT systems, and remove the LCD Alpha Player override
- Increased `SCREEN POSITION X/Y` options to `-64` to `+64` in finer 2-unit steps
- Improved log information when mounting NVMe units
- **Refactored audio buffering and resampling across Pi 3/4/5:**
    - Reduced audio latency by up to half in some systems while eliminating the tested underruns, drops and backpressure pops
    - Added a portable queue policy based on the negotiated device period and core frame rate, with live adaptive safety margins that do not pause playback or overreact to isolated core stalls
    - Added proper `RETRO_ENVIRONMENT_SET_MINIMUM_AUDIO_LATENCY` support
    - Preserved all resampler input and bounded large audio submissions to prevent dropped samples, excessive queue growth and recovery gaps
- Fixed already-mounted USB and NVMe units being rejected as busy during storage reconfiguration
- Fixed storage mount status messages disappearing after refreshing storage-provided UI skins
- Added a RePlayOS sysctl I/O profile to reduce long writeback stalls on slow SD cards, USB storage, and network-backed workflows
- Fixed some small UI text typos
- Fixed some controller input labels bugs
- Fixed libretro joypad subclass input polling for controller types such as Flycast Arcade Stick
- Fixed game launch controller button presses leaking into the core's first frame, which could prevent sound from initializing in some FBNeo games
- Fixed categorized core option labels incorrectly using `desc_categorized` instead of `desc`
- Fixed `LOG LEVEL` = `ERROR` option preventing the system from booting properly

### v1.7.4

- **Updated Alpha Player:**
    - Added MIDI support, including software-based FluidSynth and the RePlay raw MIDI interface
    - Added EOF controls so media title and playback progress remain available after playback ends
    - Added rewind support from the ended state by reloading the current media and seeking back from the end
    - Fixed ended-state progress display to report the full duration and `100%`
    - Fixed video pause rendering so the cached frame remains visible instead of a black screen
    - Fixed repeated audio-only seeks leaving stale MP3 decoder/resampler timing state
- **Updated the Net Control REST API:**
    - Replaced `get_replay_config` and `set_replay_config` with typed `get_config` and `set_config` endpoints supporting atomic multi-option updates for RePlay, core, and game settings
    - Added restricted management of common RePlay-owned core and game options, including automatic creation of missing override files, immediate live application, and open-menu refreshes
    - Added independent `paused` and `halted` fields to status reporting
    - Added a `get_info` endpoint exposing system, resource, display, and active core/game resolution information
    - Allowed version discovery without net control token authentication
    - Fixed games launched through the REST API not being added to recent games
    - Changed REST API actions such as `set_msg`, `load_state`, `load_game`, and `set_cmd` to dismiss and reset the screen saver
- Added libretro MIDI output support with dynamic selection of external ALSA raw MIDI devices
- Added libretro input device capability reporting for joypad, analog, keyboard, mouse, light gun, and pointer devices
- Added libretro RTC memory persistence for cores that expose `RETRO_MEMORY_RTC`
- Added libretro audio buffer status callback support for cores that adapt to frontend audio queue occupancy
- Added libretro target sample rate reporting for cores that query `RETRO_ENVIRONMENT_GET_TARGET_SAMPLE_RATE`
- Added libretro JIT capability reporting for cores that query `RETRO_ENVIRONMENT_GET_JIT_CAPABLE`
- Added `SYSTEM > BOOT LAST MEDIA` to remember and restore the last selected media in multi-media games
- Improved libretro savestate compatibility by supporting serialization quirks and variable-size state files, fixing errors in cores like DOSBox Pure
- Improved legacy core option presentation by removing hardcoded category prefixes from labels
- Improved legacy advanced core option visibility by hiding `ADVANCED >` options unless advanced system settings are enabled
- Fixed empty core option categories appearing when no matching options are available for the loaded content
- Fixed OTA updates failing when Raspberry Pi kernel package scripts need to write to a read-only `/boot/firmware` partition
- Fixed disabled RetroAchievements challenge, progress, and leaderboard indicators appearing on non-overlapping layouts
- Fixed disabling RetroAchievements during gameplay not stopping the active session
- Fixed controller device type selections requiring two attempts in cores that refresh controller information

### v1.7.3

- Added a new `SYSTEM > NET_CONTROL` option. This enables a tiny custom HTTP server that exposes a REST API for sending commands to and retrieving information from RePlayOS. Please check the official website for full API documentation
- Added `VISIBILITY > ADVANCED SYSTEM SETTINGS` to switch between basic and advanced core option lists
- Replaced the STV core with a dedicated Mednafen STV build that properly supports arcade decryption chips and other STV-specific hardware
- Fixed RetroAchievements overlay panel sizing and indicator rendering across LCD, CRT, dual-screen, and ultrawide layouts
- Fixed stale N64 hardware-rendered frame borders after switching games at lower resolutions
- Fixed missing spacing between long system option values and their labels
- Fixed game options showing invalid configured values instead of falling back to their defaults
- Fixed filenames containing `@` displaying only the text after the symbol
- Fixed OTA updates failing due to third-party `xone` Xbox controller DKMS driver not able to rebuild
- Fixed failed USB, NVMe, or NFS storage mounts not persisting the SD card fallback in `replay.cfg`
- Removed `CAPS LOCK` keyboard real mode toggle to avoid key conflicts

### v1.7.2

- Updated `AMBISCAN` with a refactored algorithm for improved visual details and performance
- Changed UI text shadow color to black

### v1.7.1

- **Updated Alpha Player:**
    - **Added a new `SUBTITLES` option group:**
        - `SUBTITLE MODE` - `OFF`, `FORCED ONLY`, `PREFERRED LANGUAGE`, `ALWAYS SHOW PREFERRED LANGUAGE`
            - `OFF` starts playback with subtitles disabled; manual subtitle cycling is still available
            - `FORCED ONLY` selects a forced subtitle track, preferring the configured language when available
            - `PREFERRED LANGUAGE` shows the preferred subtitle language unless the active audio track already matches it, in which case it shows forced subtitles only
            - `ALWAYS SHOW PREFERRED LANGUAGE` shows the preferred subtitle language regardless of the active audio track
        - `PREFERRED LANGUAGE` - `DEFAULT`, `ENGLISH`, `SPANISH`, etc.
            - `DEFAULT` uses the file default subtitle track, a same-name external subtitle, or the first subtitle track
- Updated DOSBox Pure core now including multiple volume controls for different sound cards
- Updated SEGA Saturn core to the latest v1.32.1 stable version including many improvements, bug fixes and SEGA ST-V support
- Updated Atari Jaguar core from 2.1.0 to 2.3.1 including many improvements, bug fixes, and RetroAchievements support (Doom / Wolf3D / Skyhammer / Iron Soldier 2 still have known issues)
- Updated GBA core including almost 2 years of updates and improvements
- **Updated RetroAchievements:**
    - Renamed `ONLINE` menu to `ACHIEVEMENTS`
    - Added new visibility options to enable/disable long-lasting/permanent messages
    - The panel now dynamically adapts its size to the content
    - Fixed UI rotation source coords
    - Fixed panel placement in dual screen modes
- **Created new `replay_bios_v8.zip` pack:**
    - Added support for SEGA Titan (STV)
    - Fixed bad ZX CRC rom files
- **Added `AMBISCAN` 2.0 including several modes:**
    - `DISABLED` = off
    - `FLAT` = one averaged color for all borders
    - `RADIAL` = four edge colors blended from screen center outward
    - `SMART` = edge-aware multi-zone lighting with smoother corner/side blending
- Added new `ARCADE SEGA TITAN/ST-V` system
- Added new `SYSTEM > UI TEXT SHADOW` for improved readability
- Added new `INTEGER SCALE > VERTICAL OVERSCAN` mode
- Improved Wi-Fi network name and password setup support for WPA3 and WPA2/WPA3 transition networks
- Improved game list recovery when the current folder is deleted externally to avoid unmounting the external unit
- Fixed keyboard menu key priority so keys used for the menu no longer leak into emulated keyboard input
- Fixed single-entry M3U settings and input configs saving under the resolved disk image name instead of the M3U filename
- Fixed unnecessary empty SRAM files being created for cores and games that do not expose frontend-managed save RAM
- Fixed controller auto-mapper falsely launching during transient gamepad startup events
- Fixed alpha-player video timing generation for PAL content
- Fixed button test moving menu highlight
- Removed boot-time controller and audio device notifications

### v1.7.0

- **Updated Alpha Player:**
    - **Added perfromance improvements:**
        - Moved RGB conversion to GL shader
        - Subtitles now render into a separate RGBA overlay texture
        - Added ARM64 NEON compositing for the CPU subtitle overlay
    - Fixed EOF playback shutdown stalls that could leave the frontend UI unresponsive
    - Fixed libretro reset after EOF to restart the current video from the beginning
    - Fixed DVD/VobSub subtitle packet handling that could hang playback on a black screen
    - Fixed the startup video stall path
    - Removed frontend target refresh timing dependency; PAL-like video streams now use 50 Hz and all other content defaults to 60 Hz
- Updated Atari Jaguar core including RetroAchievements support
- Updated `gamecontrollerdb.txt` and `replaycontrollerdb.txt`
- Added RetroAchievements support *(hardcore mode is not supported)*
- Added signed `replay_insider_token` runtime unlock for future testing features
- Added marquee scrolling for long info popup messages
- Added wait message when pressing on `APPLY UPDATE`
- Added OTA update on screen logging info
- Added `NONE` option in `SYSTEM INPUT` mappings to allow users to unmap buttons
- Added proper `RETRO_HW_CONTEXT_OPENGLES_VERSION` handling *(not hardcoded anymore)*
- Added automatic raise of controller mapping when no mapping exists
- Changed arcade game browser info to show the ROM filename instead of the file type
- Changed `RECENT GAMES` system entry name to `RECENTS`
- Fixed Windows/Super keys not being passed correctly in keyboard real mode
- Fixed Nintendo DS always displaying OSD layout
- Fixed VFS update-existing opens incorrectly creating missing files instead of failing as expected
- Fixed Amiga and Amiga CD32 not properly loading content due to wrong kickstart default configuration
- Fixed N64 audio buffer underrun
- Fixed boot menu background in CRT dual screen mode
- Fixed autoboot crashing for some systems
- Fixed HDMI hotplug mode detection and EDID retry
- Fixed some minor UI ellipsis rendering issues
- Removed some FBNeo unwanted options

### v1.6.7

- **Updated Alpha Player:**
    - Added automatic `YADIF` deinterlacing for interlaced video
    - Added video `DEINTERLACE` option with `OFF`, `AUTO` and `ALWAYS`
    - Improved audio track switching to preserve video decode state and reduce sync jumps
    - Fixed loop mode playback stalls and restart timing near the end of media
    - Fixed seeking stalls and PTS resets after timeline jumps
- Updated Amiga core PUAE to v5.3.1
- Improved boot menu core performance
- Improved Raspberry Pi 3 performance by disabling unsupported OpenGL ES 3.X code running in background
- Improved audio stability on Raspberry Pi 3, reducing background crackles and pops in some games
- Improved audio/video sync more accurate for games with slightly unusual refresh rates
- **Improved NDS dual screen touch support.** Best results:
    - Use only one touch screen
    - Connect touch screen to the secondary HDMI port
    - Desired configuration must be set in `SCREEN LAYOUT #1` from the NDS core system settings
- Fixed touch pointer coordinate mapping to work with different viewport scaling and aspect-ratios
- Fixed core OSD messages being filtered by log level

### v1.6.6

### v1.6.5

*These are only version number upgrades to solve OTA date check issue*

### v1.6.4

- Added crop options in Amiga core
- Fixed RePlay boot core resolution in CRT mode

### v1.6.3

- **Created new `replay_bios_v7.zip` pack:**
    - Added support for ZX Spectrum Pentagon & Scorpion
- **Updated Alpha Player:**
    - Added new video `ZOOM` option. It preserves the video’s aspect and just scales/crops uniformly
    - Added new `AUTO RESUME` option *(when supported)*
    - Added new `FRAME BLENDING` with configurable strength: `OFF`, `LOW`, `MEDIUM`, `HIGH`, `FULL`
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
- Added touch screen support
- Added touch simulation using mouse devices
- Added M3U `DISK_FILE|DISK_LABEL` parsing support
- Added new `RETRO_ENVIRONMENT_GET_DISPLAY_INFO` libretro API interface
- Improved `LCD AUTO` and `LCD GRR` video mode selection
- Disabled `AMBISCAN` by default in alpha player
- Changed RPi3 default resolutions (LCD and CRT) for improved compatibility
- Changed disc/disk/tray references to media/drive for CD-ROM and floppy-based systems
- **Changed `KIOSK MODE`:**
    - Disabled `CONTROLLER MAPPER` execution
    - Hidden `EXTRAS` menu entry in `SYSTEMS` menu
    - Hidden `REPLAY OPTIONS` menu entry in `SYSTEMS` menu
- Fixed Ambiscan in dual monitor modes
- Fixed a DRM/KMS output selection bug that could cause no video on some HDMI displays and VGA DAC setups
- Fixed hidden metadata files being treated as valid entries

### v1.6.2

- Removed debug check in core load function preventing cores from loading after update via OTA

### v1.6.1

- Fixed OSD notification engine incorrectly logging debug information
- Fixed invalid texture sizing in `SET_GEOMETRY`

### v1.6.0 (Public Release)

- Added new OTA service to enable rolling release model
- **Added video latency improvements:**
    - Improved libretro frame pacing by sending frame-time callbacks before every `retro_run()`
    - Added `GET_THROTTLE_STATE` reporting (paused, vsync, unblocked) for better core timing behavior
    - Unified all frontend frame execution through the same timing path and clamped resume-after-pause timing spikes
    - Reordered EGL/DRM buffer swaps and tighten page-flip error handling
    - Implemented `GET_CURRENT_SOFTWARE_FRAMEBUFFER` for software-rendered libretro cores, enabling compatible cores like PSX to render
      directly into frontend-managed buffers
    - Implemented explicit GPU-to-display sync using atomic KMS fences
- Added new option to disable rumble
- **Changed aspect ratio and rotation behaviour:**
    - Replaced `ASPECT RATIO` option by `INTEGER SCALE` option with simplified options
    - Aspect ratio is now controlled by the native core provided aspect option *(when available)*
    - Removed all hardcoded game rotation configurations so CRT & `DUAL SMART` screen modes do not control games or UI rotations
    - Added two new `UI ROTATION` modes that rotates the UI automatically 90 or 270 degrees when detecting a vertical (TATE) game
- Changed SRAM and savestate file naming by removing the system extension. **IMPORTANT:** You must manually rename your existing saves for them to work (e.g., `Aladdin.sms.srm` → `Aladdin.srm`, `Aladdin.sms.sst1` → `Aladdin.sst1`).
- Fixed audio in Pi3 model
- Fixed black-screen rendering issue in the frontend OpenGL ES path
- Fixed pixel color format in screen captures
- Fixed arcade title lookups leaking into non-arcade same-named ROMs in favorites and recents
- Fixed `FULL OVERSCAN` mode validations
- Removed `LOW LATENCY MODE` option *(not needed anymore)*
- Removed ALSA debug information
- Removed duplicated audio option due to compatibility and audio latency issues
- Removed rumble effect on system boot potentially causing issues on controller initialization

### v1.5.0 (Public Release)

- **Created new `replay_bios_v6.zip` pack:**
    - Added support for Amiga IPF roms
- **Migrated from SDL2 to SDL3**
    - Improved audio latency
    - Added audio output support for `PRIMARY HDMI`, `SECONDARY HDMI` or both HDMI ports
    - Added multimouse support
- **Added some performance optimizations:**
    - Improved input reading performance by removing multiple heap buffer requests per frame
    - Improved video performance by caching render-state inputs to the shaders
    - Added ARM64 NEON optimizations to the audio resampler
    - Added UI dirty draw to avoid unnecesary proccessing when UI pixel data does not change
    - Added 0RGB1555 color conversion optimization
    - Removed old UI color conversion workarounds and built an stable conversion path
- Added captures functionality to games, favs and recents
- Added m3u support for Sega CD 32X inside the Sega 32X system
- Added new `UI ROTATION` `AUTO` mode that automatically rotate the UI and Arcade games
- Added two extra save states slots that were missing in the UI
- Added `AMBISCAN` option to `SYSTEM SETTINGS` to allow enable/disable it per core/game
- Updated script launcher and `xbox_drv_installer`
- **Changed the following UI button mapping layout:**
    - North button = add favorite
    - West button = show image *(when available)*
    - Select button = delete favorite/recent
- Changed `HIDE EMPTY FOLDERS` option from `SYSTEM` to `VISIBILITY` section
- Changed default Amiga CPU compatibility to `CYCLE-EXACT`
- Changed `CRT HORIZONTAL SIZE` values to fractional and capped to safer values
- **Changed `ADDONS`:**
    - Changed options to single mutually-exclusive option mode
    - Manually setting this option in `replay.cfg` will be applied on next boot but will require a manual reboot to take effect
- Fixed LGun coordinates caused by changes introduced in the mouse events in recent versions of SDL2/3
- Fixed search by letter functionality
- Fixed unmute when changing volume
- Fixed screen rotation issues for both UI and games
- Fixed system menu crash by adding safer history and title handling
- Fixed KBD non-real mode not honoring the selected menu button
- Removed `USE SELECT FOR FAV` option due to the changes in the UI button mapping layout

### v1.4.0 (Public Release)

- Linux base OS upgraded to Debian Trixie
- **Improved DynaRes hotplug engine:**
    - HDMI connector handling is now faster and more reliable
    - Supports switching between different LCD/CRT displays on the fly
- Improved USB mounting logic including a retry system
- Added a new option to select screensaver type (`RAINBOW` or `BLACK`)
- Added undervoltage check on boot and on every game load
- Added support for Sega CD 32X inside the Sega 32X system (can use cue, iso or chd)
- Added case-insensitive game list shorting
- Added `REBOOT/POWEROFF DELAY` system option
- Added key-repeat functionality to volume keys
- Added dynamic audio device selection option values
- Added support for Amiga ipf format
- Refactored Tilt and Retroflag GPIO code due to libgpiod-dev upgrade from v1 to v2
- **Created new `replay_bios_v5.zip` pack:**
    - Includes MAME & MAME2K3+ missing sound samples
    - Includes MAME cheats pack
- Updated Fuse (ZX Spectrum) core to split joy and cpu startup option messages
- Updated Alpha Player to support the updated libavutil API
- Updated internal arcade database up to MAME 0.285
- Updated `SuperX` handheld CRT aspect logic to use per-system `PHYSICAL AR` instead of hardcoded one
- Replaced linear volume-step scaling with a perceptual logarithmic (dB) curve
- Replaced `FOLDER REGENERATION` by `HIDE EMPTY FOLDERS` option
- **Changed TATE arcade game behavior:**
    - Games on LCD play rotated for horizontal screens
    - Games on LCD play on native aspect ratio for horizontal screens
    - Games on CRT play natively (unrotated to the left) for vertical screens
    - Games on LCD & CRT `DUAL SMART OUTPUT` play natively (unrotated to the left)
- **Changed `CAPS LOCK` keyboard real mode behavior:**
    - Now it changes global configuration properly
    - It is able to toggle the keyboard LED status
    - LED and status is updated when setting the configuration from `INPUT` menu option
- Changed coin-op text to make it shorter
- **Changed UI add/remove button behaviour:**
    - X = adds favorite from both game and recent list
    - Y = removes favorites and recents
- Changed NFSv3 to always use `nolock` option
- Changed screenshots to be saved including timestamp
- Changed NDS default screen layout configuration
- Changed RePlay Extras visible value, icon and added rgbpi2 new content
- **Fixed audio resampler** so that now it properly handle games that run > 60Hz
    - Fixes many arcade games like offroad
    - Fixes and allow playing IBM MS-DOS (DosBox) at native 70Hz
    - Improve audio quality in home systems like NES and SNES
- Fixed many refresh-rate inaccuracies in timing generation, display reporting, and audio pacing
- Fixed screenshots now saved in their corresponding folders
- Fixed dual screen mode in CRT
- Fixed audio regression issue causing buffer underrun
- Fixed images not updated while navigating and holding `Y` button
- Fixed images not displayed when games are in subfolders
- Fixed volume control when audio normalization is enabled
- Fixed mute status not honored when loading games
- Fixed several application crashes

### v1.3.0 (Public Release)

- Added support for mapping axis directions (+)/(-) to independent digital buttons (old mappings could stop working)
- Added support for WUXGA 1920x1200 (Pi4+)
- Added support for volume control via Keyboard (Keypad +/-, Volume Keys, and `M` for mute)
- Added ability to display images when presing `Y` if a matching `rom_name.png` exists inside the captures folder
- Added `CAPS LOCK` key binding for enabling/disabling keyboard real mode
- Added configurable timezone server via `replay.cfg`
- Added configurable nfs version via `replay.cfg`
- Added added/removed usb audio device notification
- **Updated Alpha Player core to v2.2.0:**
    - Added support for tracker music (s3m|it|xm|mod)
    - Added support for Game Music Emulators (ay|gbs|gym|hes|kss|nsf|nsfe|sap|spc|vgm|vgz)
    - Added external `.srt` file support
    - Added options to enable/disable subtitles and audio visualizer
    - Replaced audio visualizer
    - Improved performance
    - Fixed video buffer issues
- **Updated cores:**
    - Dreamcast/NAOMI
    - PlayStation
- Changed SNES and PCE cores in RPi3 for improved accuracy
- Changed default blue skin
- Changed audio reinitialization behavior for improved system/game load transitions
- Fixed initial input remap initialization so mappings work on first game/system load
- Fixed analog trigger support failing in some cores (fixes MAME)
- Fixed mirrored movement when X/Y axes are swapped on the same stick
- Fixed DynaRes loging information
- Fixed `AUDIO_VIDEO_TEST` not loading due to missing binary file
- Fixed gamma configuration not properly refreshed after loading games
- Fixed scanlines on 31KHz and 480p
- Fixed screensaver behavior to prevent it from rendering during controller mapping
- Fixed the ability to open the UI menu with all controllers when `ALL USERS CONTROL UI` is enabled
- Fixed several memory leaks throughout the codebase that could lead to increased memory usage, instability, or crashes
- Fixed handheld aspect ratio in CRT mode
- Fixed `USE SELECT FOR FAV` option so that when it is enabled only Select button can set favs
- Fixed `FULL SCRN NATIVE` aspect ratio option
- Fixed `DUAL SMART OUTPUT` option powering off non-active TV/monitor and facing shutter issues
- Removed `EMULATION QUALITY` profile options (not very useful and causes issues to users)

### v1.2.0 (Private Release)

- **Added libretro option categories to the following system cores:**
    - Amstrad CPC
    - Atari 2600
    - Atari 7800
    - NeoGeo Pocket
    - NeoGeo CD
    - Philips CD-i
    - Microsoft MSX
    - Panasonic 3DO
    - ZX Spectrum
- **Added embeded subtitle support in Alpha Player:**
    - Added new core option to select font type
    - Added new core option to select font size
- Added `RETRO_ENVIRONMENT_GET_VFS_INTERFACE` to allow file system core access (fixes DOSBox not reading soundfonts from bios directory)
- **Added new enhanced m3u handling**
    - Resolve single-entry playlists (relative paths supported) to the target content (allows creating ScummVM game launcher outside the game folder)
    - Hide referenced files/folders in the UI
    - Keep multi-disc playlists intact
- Added new `SYSTEM MENU > SYSTEM VIRTUAL DISC > OPEN TRAY` option
- Added new `SYSTEM MENU > RESET` option. This emulates original system reset button (useful on PSX to go into built-in Main Menu after opening the system tray)
- Added standard `HOME` button binding to `KEYBOARD MENU KEY` option
- Added NFS4 system option hint
- Added current time in `SYSTEM > INFORMATION` menu
- Added new `TAKE SCREENSHOT` option in `SYSTEM MENU`
- Added additional ScummVM and DOSBox BIOS check to ensure full Roland SC-55 (GM) and Roland MT32 support (requires new `bios_v3.zip` pack)
- Added `SYSTEM > LOG LEVEL` option (additional info available in the official website)
- Added DynaRes support for dynamically changing refresh rates in `LCD GRR` mode
- **Created new `bios_v3.zip` pack:**
    - Enables MAME mainline hiscore support *(please do note that MAME stores hiscores inside bios folder)*
    - Enables Roland SC-55 (GM) and Roland MT32 support in ScummVM
    - Enables Roland SC-55 (GM) and Roland MT32 support in DOSBox
- Updated FBNeo and MAME mainline arcade cores (0.284)
- Updated internal arcade database to MAME 0.284
- Updated internal `libretro.h` API interface
- Changed puae by puae2021 Amiga core on Pi3/4 for improved performance (less accurate)
- Changed default Amiga `ALLOW HZ CHANGE` from `LOCKED` to `ENABLED` for accurate PAL/NTSC refresh timing
- Changed `SCREEN_TEST` core by `AUDIO_VIDEO_TEST` now able to play stereo audio test sounds
- Changed default `EMULATION PROFILE` for N64 for improved graphics accuracy in Raspberry Pi 5
- Changed loging and messages code in Amstrad CPC core for improved user information
- Changed `SYSTEM > INFORMATION` menu to automatically refresh the information in realtime
- Changed Arcade (FBNeo) to use MVS bios and SNK NEO-GEO AES bios
- Changed custom controller physical mappings to remove commas from controller names, preventing the SDL DB from failing to read them properly
- Changed some UI font characters for improved readability
- Changed save/load behavior so reopening the UI starts at the root `SYSTEM MENU`
- Fixed analog left/right axis input to respect user-configured axis mappings (fixes NDS touch joystick mappings).
- Fixed RePlay `ASPECT RATIO` legacy core options v0 missing values
- Fixed proper identification of Raspberry Pi CM5 and 500/500+ models
- Fixed power button hijacking keyboard grab on Raspberry Pi 400/500 models

### v1.1.0 (Public Release)

- Added a new `KEYBOARD MENU KEY` option to fix computer core binding issues
- Added Nintendo DS BIOS check (required) to avoid content failing to load properly
- Fixed an updated version of `xbox_drv_installer`
- Changed DynaRes LCD custom CVT timing formula to standard libxcvt
- Removed crosshair for all SNES LGun Games in CRT mode
- Fixed cores not loading (NDS, Alpha Player) due to bad error handling
- Fixed input port redirect for all core LGun input type modes
- Fixed MSX not loading some MSX1 games by default
- Fixed issues with some gaming mouses causing erratic movements

### v1.0.0 (Public Release)

- Added controler type information to the internal arcade naming database
- Added new `ARCADE CONTROLLER` visibility option
- Added improved error handling when loading games
- Added improved error handling on save states
- Updated PSX core with fixed BIOS reverb sound bug
- Changed DynaRes interlaced mode generation to provide timings closer to standard broadcast signals
- Fixed crash when forcing dual screen on Pi3

### v0.64.0 (RC10)

- Added new `DUAL SMART OUTPUT` option to display TATE/YOKO games in different screens
- Added new `GCON2 FLASH` system options with two modes `PULSE` *(default)* and `HOLD`
- Added new `GCON2 OFFSCREEN` system option to enable/disable GunCon2 offscreen functionality
- Changed GunCon2 driver to report two independent devices for Mouse and Joystick (fixes SDL add/remove device events)
- Changed flash brightness to the minimum working level (reduced by 10%)
- Fixed DRM atomic modeset `EBUSY` issue that prevented video mode from being applied (fixes X68K core mode changes)
- Fixed game controller readiness functionality (fixes GunCon2 not responding on init)
- Fixed XBOX 3rd party driver installer in `REPLAY EXTRA`

### v0.63.0 (RC9)

- Added a new version of the GunCon2 driver with improved position tracking and native offscreen detection
- Added an enhanced SDL frontend GunCon2 engine that takes adjantage of the new driver
- Added `CSYNC` option hints for TV and PVM
- Fixed game input mapping options when buttons do not exists for the selected input type
- Fixed system hanging when saving system/game input configuration after selecting lgun controller type
- Fixed random issue with video probe on system boot
- Fixed an issue with uneven CRT vertical resolutions (fixes image issues in Amiga PAL games)

### v0.62.0 (RC8)

- Added `RGBPI2_RESET` to `EXTRA` folder for development and testing purposes
- Updated `SDL_GameControllerDB`
- Fixed crash when selecting skins that have missing image files
- Fixed Ambiscan in CRT mode
- Fixed audio buffer-underrun cuts in the Alpha Player

### v0.61.0 (RC7)

- Added Pi500 and CM5 support
- **Added new Pi4/5 EEPROM update on boot:**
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
- Added EEPROM version to the system `INFORMATION` screen
- Added a fully refactored Ambiscan engine for zero performance overhead and smoother, GPU-driven color averaging
- Improved audio latency by 12%, lowering all system cores to an average of 32ms
- Fixed legacy RGB-Pi (GPIO) partial support

### v0.60.0 (RC6)

- **Added limited support for legacy RGB-Pi (GPIO) model in Pi5** *(must be enabled from `ADDONS` option)*
    - Pi5 only
    - No audio support
    - Supports both LCD and CRT modes (defaults to CRT)
    - Supports stable interlaced mode in CRT 15KHz mode
    - **Provides its own EDID information:**

      ```text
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
      ```
- Added new `CRT HORIZONTAL SHIFT` for changing physical horizontal image position in CRT screens
- Added new `CRT HORIZONTAL SIZE` for changing physical horizontal image size in CRT screens
- Added bindings for multimedia keys `Play/Pause` and `Home Page` to open the UI menu
- Added a total of 26 extra slots for custom user skins
- Improved `AMBISCAN` by restricting color calculation to the game’s drawing area instead of the full texture (fixes NDS)
- Chanded `ADDONS` functionality to automatically disable conflicting GPIO add-ons
- Changed Sega Saturn default interlaced mode
- Changed DynaRes to transform 192p into 224p (fixes NDS aspect ratio in 15KHz TVs)
- Fixed audio latency reducing end-to-end from 80-110ms to 30-40ms
- Fixed bug in bitmask input engine preventing users from mapping X/Y axis to dpad
- Fixed RGB color range not properly set when value is set to `AUTO` and `CRT MANUAL` mode is also selected
- Fixed `ASPECT RATIO` option not being properly enabled/disabled across CRT modes

### v0.59.0 (RC5)

- Added support for mounting NFS shares using either DNS hostnames or IP addresses
- Added Wi-Fi WPA2/WPA3 support.
- Changed system label from `SNK NEO-GEO (AES/MVS)` to `SNK NEO-GEO` to clarify that it refers only to the console system
- Changed system root partition size from 3GB to 7GB to prevent issues during updates, driver installations, and package management
- Changed SD replay partition from FAT32 to exFAT
- Fixed keyboard events reaching games when the UI is open

### v0.58.0 (RC4)

- **Added support for new bitmask input engine for digital controllers** (`RETRO_ENVIRONMENT_GET_INPUT_BITMASKS`):
    - Lower CPU overhead: instead of cores asking input state 12-16 times per frame per port, they call it once and get all button states in a single call.
    - Consistent snapshot: all button states come from the same poll cycle, eliminating per-button timing skew, matching real hardware behaviour.
    - Less input latency: cores skip dozens of callback round-trips per frame. The improvement is small but measurable compared to traditional per-button polling.
- Added new `CRT STABILITY BOOST` option *(enabled by default)* for improved image stability
- Added new `FOLDER REGENERATION` option to enable/disable system rom folder regeneration of every boot
- Added support for DIY Tilt Input device addon to automatically rotate the UI and filter vertical games
- Added new XBOX driver installer in `REPLAY EXTRA`
- Changed generic DAC Color Range autodetection for known DAC models
- Changed black screensaver by ambiscan color cycle to prevent confusion with the Pi being powered off
- Fixed unwanted button press after resume, save/load state and extra cores
- Fixed `SWAP UI A/B BUTTONS` input option affecting keyboard

### v0.57.0 (RC3)

- Fixed generic video DAC autodetection
- Updated all system cores

### v0.56.0 (RC2)

- **Added DynaRes `LCD GRR` (Game Refresh Rate) option**
    - Standard LCD screens run at 55-61Hz
    - LCD VRR screens run at 48-75Hz
- Added Wi-Fi configuration to `replay.cfg`
- Removed MAME2K3+ from Pi5
- Removed CRT overscan reduction causing DAC image stability issues
- Improved Power Button detection
- Fixed system options text truncation
- Fixed `SET_SYSTEM_AV_INFO` not updating aspect ratio and refresh rate
- **Fixed Alpha Player:**
    - Fixed geometry and `av_info` calls
    - Fixed aspect ratio
    - Fixed image stability and timings

### v0.55.0 (RC1)

- **Fully refactored DRM init mode**
    - Added HDMI hotplug detection
    - Added HDMI CEC support
    - Added HDMI DPMS restart sequence
- Added a new graceful implementation for poweroff, reboot, and exit events
- Added `N64` and `DC` to `BOOT TO SYSTEM` option
- Added optional custom xone and xpad drivers installers to RePlay Extra section
- Updated custom GCon2 and TAITO drivers to update automatically on kernel updates (DKMS)
- Updated Alpha Player to use standard VESA video mode when connected to 31kHz monitors
- Updated screen test utility image to make easier to identify limited color range issues
- Fixed bug where Alpha Player advanced to the next playlist entry before current file ended
- Fixed crash in Alpha Player when encountering a missing file in M3U playlist
- Fixed crash on `BOOT TO SYSTEM` option when the system is not visible
- Fixed scanlines option not properly enabled in 31kHz mode
- Fixed a bug that caused mappings and input descriptors to load and refresh incorrectly after selecting different controller types
- Removed pre-installed custom xone and xpad drivers due to some regression and compatibility issues.

### v0.54.0 (Sixth Private Beta)

- Added new alpha-player media core
- Added frontend support for the new alpha-player media core
- Added a new RGB color range setting for TVs or DACs that do not support full-range RGB output
- Added support for RPi5 NVMe PCIe storage units (system cannot boot from NVMe)
- Added new custom xone and xpad drivers (thanks to Kev - forkymcforkface)
- Changed arcade rotation visibility option to filter any horizontal or vertical game of any rotation mode
- Fixed bug in system core options hiding one of the core options randomly
- Fixed screensaver displaying last color used by ambiscan
- Fixed scanline filter option not disabled on all unsupported modes
- Fixed Retroflag Reset button functionality
- Fixed poweroff and reboot not unloading game and core in all scenarios
- Fixed multiple audio DACs issues taking priority over hdmi one

### v0.53.0 (Fifth Private Beta)

- Refactored DynaRes to perform faster video mode switching using atomic or nonatomic operations based on the Pi model
- Added new AmbiScan color decoration effect *(enabled by default)*
- Added comfort noise generation (CNG) to the RePlay Menu Core to prevent smart speakers from entering standby mode during silence
- Added support for refreshing the RePlay Menu Core when rotating the UI
- Added per-system and per-game configuration support for scanlines filters
- Improved Raspberry Pi model detection used across various system features
- Improved shutdown functionality for safer and faster poweroff and reboot operations
- Changed Nintendo DS core to melonDS DS
- Changed Linux CLI locale to English for consistent system lang output
- Changed the sound normalizer engine (suggested test games: *Batsugun* for loud, *The Punisher* for quiet)
- Changed the `INITIAL REFRESH RATE` UI option to the new `CRT SCREEN MODE`
- Updated Flycast core to the latest available version
- Fixed screen test core not properly updating texture size on mode switch
- Fixed screen rotation and mirroring issues in hardware-accelerated 3D games
- Fixed a macroassembler bug in Flycast causing audio issues on ARM64 devices
- Fixed initialization and deinitialization bugs in the audio resampler that could lead to random crashes
- Fixed `usercontrollerdb.txt` not being refreshed when mounting different drives
- Fixed SRAM native save data not being properly written during reboot or power-off events
- Fixed audio resampler clipping that occurred in specific scenarios
- Fixed an issue where audio device selection could fail when booting with a USB audio DAC connected
- Fixed a bug where unplugging the controller during physical mapping caused the UI to become unresponsive
- Removed the general 20% volume reduction workaround for audio clipping, as it's no longer necessary

### v0.52.0 (Fourth Private Beta)

- Refactored UI file browser engine for better performance
- Added new `SYSTEM > UI PAUSES GAME` option to pause game while the UI is open (now defaults to `OFF`)
- **Added new game image rotation engine** so that now cores like FBNeo can rotate the screen via core option
    - Added proper aspect ratio calculation in games that are rotated 90 or 270 degrees
- Added experimental 2K and 4K *(Pi 5 only)* screen modes. Please be aware that enabling these modes may result in known video issues, increased heat, and higher power consumption, potentially reducing Pi performance and causing problems with external drives
- Added a `CROP MODE` option in PSX system settings, enabling users to set it to `ALL BORDERS` as a workaround for PSX PAL games displaying a black screen
- **Added new `REPLAY OPTIONS > VISIBILITY` menu group**
    - Moved here all previous `SYSTEM > UI SHOW *` options
    - **Added four new arcade specific option filters:**
        - `NUMBER OF PLAYERS`
        - `SCREEN ROTATION`
        - `NUMBER OF SCREENS`
        - `NUMBER OF BUTTONS`
- Added automatic initialization of all audio hardware mixers to 100% volume
- Added ability to mix analog and digital buttons in core virtual input mappings
- Added and updated internal arcade naming database based on MAME 0.276
- Added dead zone handling for analog sticks and threshold detection for trigger buttons
- Changed analog stick processing to radial dead zone for improved accuracy and full-range movement (fixes some cores)
- **Changed ScummVM core** for better Libretro integration and updated to latest version. Fixes issues with games like:
    - Leisure Suit Larry VII (CD Spanish)
    - Escape from Monkey Island (CD Spanish)
    - Cruise for a Corpse (DOS Spanish)
- Changed wrong default PSX default settings
- Changed Flycast core to latest stable realease due to an audio regression issue
- Changed M3U limit from 320 to 1024 files per folder (fixes X68K massive romset)
- Changed scanlines UI info message for clarity (Integer Scale V and Raspberry Pi4 or newer required)
- Changed `REBOOT` and `POWER OFF` functions to perform the actions in a graceful way, preventing potential data loss
- Changed save state folder structure to match rom folder structure
- Fixed several inaccuracies in X/Y position calculations for both games and UI
- Fixed video drop issues caused by system allowing default resolutions higher than 1920x1080 in `CRT/LCD AUTO` screen mode
- Fixed bug in UI file extension check exceeding max number of valid extensions
- Fixed NFS mount not persisting on reboot
- Fixed NFS UI corruption due to NFS v4 never guarantees `d_type`
- Fixed UI corruptions when reading UTF-8 filesystem chars
- Fixed autostart crashing when rom file does not exists
- Fixed DosBox-Pure core crashing in some games due to a bug with the disney sound system
- Fixed Caprice32 (CPC) core displaying the M3U file in the list of available disks
- Fixed video info displaying wrong Hz information for some cores/games
- Removed `CRT 640X480@GRR` video mode. The system is already able to properly manage the screen mode based on the `CRT TYPE` selected
- Removed Pi3/3+/Zero 2 default overclock due to instability issues (can be re‑enabled easily via `config.txt`)
- Removed unwanted and non-working PSX core options
- Removed unwanted and non-working N64 core options
- Removed `STORAGE SAFE MODE` due to poor performance and the potential to shorten the lifespan of SD cards and USB storage devices

### v0.51.0 (Third Private Beta)

- **Added new `ARCADE & PC 31KHZ` monitor mode.** This new mode enables the following features:
    - Play 15kHz content on 31kHz monitors
    - Play MS-DOS games at native 70Hz modes (requires disabling `FORCE 60FPS` in core settings)
    - Play hi-res interlaced games (DC, PSX, Saturn, etc.) in progressive
    - Enable or disable scanlines as desired
- Added new `LCD 1024X768@70HZ` video mode for native MS-DOS experience (requires disabling `FORCE 60FPS` in core settings)
- Added scanline options for `ARCADE & PC 31KHZ` CRT type mode
- Added new fully `BLACK` scanline option (perfect for 31kHz mode)
- Added missing Ctrl, Alt, Shift keyboard key support (now you can play MS-DOS properly)
- Added new PiBench core for CPU/GPU performance measurement
- Added ability to disable vsync internally at video engine level (used by PiBench)
- Added missing support for analog buttons in `ANALOG` mode causing also crashes in some cores (A2600, PSX, DC)
- Changed system boot sequence, reducing startup time a few seconds
- Changed (refactored) video engine for improved compatibility with different CRT monitor types
- Changed UI browser to show file type as info instead of extensions (cleaner look and easier identification)
- Changed M3U limit from 256 to 320 files per folder
- Changed Pi3 PSX core options for improved compatibility and performance
- Fixed HDMI LCD video init not properly selecting default 60Hz mode
- Fixed scanlines being displayed when vertical game resolution is equal to native screen resolution
- Fixed `ARCADE 15/25/31KHZ` CRT type mode
- Fixed crash caused by cores reporting more than 6 ports (PSX, DC)
- Fixed DynaRes prioritizing interlaced over progressive modes on PC/31 kHz monitors
- Fixed `LCD GRR` modes crashing
- Fixed `SYSTEM > INFORMATION > RESOLUTION` options not displaying native monitor refresh
- Fixed system image creation tool so that it can be now written using the official Raspberry Pi Imager

### v0.50.2

- Improved DC/NAOMI image scaling quality in LCD

### v0.50.1

- Added more available values to the `SCREEN POSITION X/Y` option

### v0.50.0 (Second Private Beta)

- Added internal core version verification
- Updated MAME core to v0.275
- Updated Flycast core to v2.4
- Changed UI file explorer to automatically hide folders with arcade rom names
- Fixed recents not properly handling favorites
- Fixed crash when core is not properly identified
- Fixed saves, bios, assets cache path issue and memory leak

### v0.49.23

- Fixed no sound when booting a game with audio normalization enabled and core starts with total silent

### v0.49.22

- Fixed scanline shader not applied when UI menu is opened

### v0.49.21

- Fixed handheld aspect ratio in CRT mode (also fixes Atari Lynx black screen)

### v0.49.20

- Added modern disk control API v1 to blueMSX core
- Fixed frontend support for old disk control API v0
- Fixed input descriptor infinite loop execution bug

### v0.49.19

- Added dual screen DB info to Soccer Superstars
- Fixed RePlay menu core booting with incorrect video mode after system crash
- Fixed RePlay menu core booting in infinite loop after system crash
- Fixed MAME random performance degradation
- Fixed games displaying black screen when its resolution is higher than the TV's native one

### v0.49.18

- **Changed RePlay menu core**
    - Fully refactored code to make standarized use of libretro API
    - Fully integrarted images (no more external SDL and PNG file dependencies)
    - Color mode is now 32bit XRGB8888
- Fixed flycast core not properly reseting static variables when dynamic library is unloaded. This caused the frontend to crash due to input descriptors never reloaded.

### v0.49.17

- Fixed a bug when UTF8 chars are used in the core system settings

### v0.49.16

- **Changed Screen Test core utility**
    - Fully refactored code to make standarized use of libretro API
    - Fully integrarted images (no more external SDL and PNG file dependencies)
    - Color mode is now 32bit XRGB8888
- Fixed chash for cores not having any system setting

### v0.49.15

- Added proper color conversion 0RGB1555 (fixes MAME Virtua Racing)
- Fixed bug in `SET_INPUT_DESCRIPTORS` and MAME 2K3+

### v0.49.14

- Changed the options info text to blue color for better differentiation

### v0.49.13

- Added new system functionality to write frontend events into /var/log/replay.log
- Changed shutdown functionality to properly handle system signals (like soft poweroff)
- Fixed gamepad initialization bug in Dreamcast system

### v0.49.12

- Added new input option to allow all users to control de UI
- Added help hint when hovering over `CONTROLLER MAPPING` menu option entry

### v0.49.11

- Added a new additional 8Bitdo M30 default SDL mapping
- Fixed bug in `CONTROLLER MAPPING` caused by some controllers having an axis and a buttom mapped to one single physical button

### v0.49.10

- **Removed timeout in `TEST PHYSICAL BUTTON` and `CONTROLLER MAPPING` options.**
    - Mapped buttons can now skip mappings when pressed
    - Keyboard space key now also skip mappings when pressed

### v0.49.9

- Fixed a bug in the keyboard controller preventing the `TEST PHYSICAL BUTTON` and `CONTROLLER MAPPING` options from working properly

### v0.49.8

- Fixed RGB-Pi 2 (prototype) autodetection and initialization

### v0.49.7

- Added `.jag` file extension support to Atari Jaguar system

### v0.49.6

- Fixed custom controller mappings not loading for several cores and crashing the system randomly

### v0.49.5

- Fixed and refactored the new RGB-Pi 2 DAC init system which was also preventing all RPi4 models from booting

### v0.49.4

- Fixed chash in forders having a big number of m3u files
- Fixed a bug where frontend crashes when trying to open a corrupted rom file

### v0.49.3

- Fixed Home button UI mapping

### v0.49.2

- Disabled `SCANLINE` option on Pi3 family due to lack of support for native OGL ES3

### v0.49.1

- Changed coinop countdown to work also when UI is opened.
- Fixed coinop chrashing the system on boot when enabled

### v0.49.0 (First Private Beta)

- **Major input manager engine refactor:**
    - Added new option to create SDL native physical mappings (XBOX based mappings)
    - Added new `DEVICE PORT` option to redirect controllers to other ports (e.g. P2 can also control P1)
    - Changed `TEST BUTTON` option to display SDL logical button name + SDL physical Id
    - Changed core input remap so that now it is based on the new SDL logical names
    - Changed core input remap so that now it is simplified to only display the current player buttons
    - Changed input remap indicator to simply display if a remap file is in use
    - Fixed UI so that remaps only apply to games
    - Fixed `DEVICE TYPE` option not properly applying the user selections
    - Fixed `REMAP BUTTON` options not properly applying the user selections
    - Fixed many bugs in `save_input_cfg` function
    - Fixed many bugs in `load_input_cfg` function
    - Removed `LEFT STICK TO DPAD` option since it was confusing and it is not required with the new physical mappings
    - Removed `BUTTONS TO TRIGGER` option since it was confusing and it is not required with the new physical mappings
- Changed vanilla ScummVM by RePlayOS fork

### v0.48.4

- Fixed input test button timeout

### v0.48.3

- Changed DRM default video mode detection before SDL initialization for improved HDMI audio handshake

### v0.48.2

- Added internal gamepad layout detection for future uses

### v0.48.1

- Fixed small bug on DAC init

### v0.48.0

- Added new refactored input engine to better support different input devices and fix some bugs
- Added new keyboard engine supporting poll, event, and text modes
- Added new keyboard option to set keyboard in `REAL` or `COMMAND` modes
- Added NDS in single screen mode
- Added NDS in CRT screen mode
- Changed native initialization interface for the RGB-Pi 2 Prototype
- Changed GB/GBC into two sepparated systems
- Changed Nintendo DS default screen option to `BOTTOM ONLY`
- Changed Amstrad CPC combo button to B to avoid frontend menu combo conflict
- Changed keyboard UI menu button to Windows Key for avoiding key conflicts
- Fixed Commodore 64 core to properly announce RetroPad default controller info
- Fixed Commodore 64 default file mapping buttons
- Fixed XRGB8888 video corruption in some cores
- Fixed game dual screen stacked filter not working properly
- Fixed Amstrad CPC audio (`core_audio_sample` was not implemented)
- Fixed aspect ratio not set automatically when selecting dual screen modes
- Fixed a small bug where the video engine was not checking if second screen was initialized
- Fixed core default input type not set when new controller device is connected
- Removed Esc (exit) command when frontend is compiled in release mode

### v0.47.0

- Refactored GL texture management to make use of native XRGB8888 and BGR color conversion for improved video quality and performance

### v0.46.4

- Fixed OpenGL pixel format warning due to incomplete texture deinit

### v0.46.3

- Improved performance when doing software based XRGB8888 to RGB565 color conversion

### v0.46.2

- Removed Alpha-Player core until new re-work is completed
- Changed `media_player` folder name to `alpha_player`

### v0.46.1

- Replaced color blind option by independent RGB color scale values

### v0.46.0

- Added new native initialization interface for the RGB-Pi 2 Prototype
- Added new option to set different `CSYNC` modes (`SEPARATED H/V`, `CSYNC (AND)`, `CSYNC (XOR)`)
- Added new gamma video option
- Added display name and vendor in system information
- Changed N64 Emulation profiles (now `QUALITY` in Pi5 enables `LLE UNFILTERED`)
- Fixed Xbox 360 Controller triggers
- Fixed missing package libgpiod-dev required by RetroFlag Pi5 Case

### v0.45.0

- Added new audio device options (`HDMI`, `GPIO DAC` (hifiberry), `USB DAC`)
- Added new set of aspect ratio and scalling modes
- Added new set of scan line modes
- Added support for additional Controllers
- Added support for Retroflag Pi5 cases
- Changed GPIO Joy overlay to `[Pi5]` section in `config.txt`
- Changed default N64 system options for improved performance
- Fixed bug where system needed two reboots to get sound when using the same SD in another Pi model

### v0.44.1

- Changed Default aspect ratio on 16/9 TVs to `4/3` instead of `NATIVE` to avoid games with anamorfic resolutions (e.g. 704x224) look streched

### v0.44.0

- Added new sound option to enable experimental volume normalization engine
- Changed UI navigation page limit to 999 items

### v0.43.1

- Fixed bug where system settings was missing one entry in all cores

### v0.43.0

- Added new gpio-joystick driver for Jamma arcade boards
- Added improved USB external drive mount engine
- Added new `LOW LATENCY MODE` option to both global and system/game settings
- Added new gamepads support
- Added CHD back to NGCD supported games and removed CCD
- Changed to NeoCD core for NeoGeo CD system
- Changed logic to disable some CRT-only options when using LCD
- Fixed driver support for TAITO Paddle & Trackball
- Fixed driver support for NAMCO GunCon 2 Lightgun
- Fixed game/system input config file not properly loaded on start or restart games

### v0.42.0

- Added proper video memory flush when loading/unloading games and/or resolution changes
- Added ZX Spectrum libretro core proper PAL & NTSC resolutions
- Added kernel parameter to avoid USB gamepad autosuspend
- Added ability to load custom SDL mapping DB file from `<unit>/config/input/sdlusermapsdb.txt` path
- Updated retro-bit Sega Saturn SDL mappings
- Updated 8bitdo NeoGeo SDL mappings
- Changed default DC BIOS from HLE to Real BIOS due to some game compatibility issues
- Changed default PSX BIOS from fast to normal BIOS due to some game compatibility issues
- Changed PSX core options to avoid interlacing artifacts when using LCD screens
- Changed 3DO Threaded DSP to disabled due to some game compatibility issues
- Fixed screensaver
- Fixed sound mono downmix not working
- Fixed scan line system and core options not working properly
- Fixed dual screen to avoid enabling the option until system reboot
- Fixed scan lines filter on pixel perfect aspect ratio
- Fixed video reinit speed regresion back again to 1-3 frames speed
- Removed NeoGeo CD listing CHD games since FBNeo does not support CHD format due to licensing conflict
- Removed temporary code for RGB-Pi 2 Prototype initialization from automatic video mode option (moved to manual)

### v0.41.0

- Added a newly fully refactored A/V sync engine, now based on the audio master clock
- Added temporary code for RGB-Pi 2 Prototype initialization
- Updated to new kernel 6.6.62 with support for RPi500
- Changed Dreamcast emulation profiles for improved performance
- Changed `EMULATION QUALITY` to `EMULATION PROFILE`
- Changed method used for calculating realtime FPS
- Removed audio resampler default volume reduction
- Fixed a regression bug with XRGB8888 color conversion

### v0.40.3

- Added black screen screen saver
- Refactored OpenGL code and performed some code clean up

### v0.40.2

- Changed DC RPi5 performance profile
- Fixed bug loading emulation quality profiles

### v0.40.1

- Updated to new kernel 6.6.51 containing many video improvements making interlaced modes much more stable
- Fixed some games and systems not displaying any image due to the use of odd resolutions

### v0.40.0

- Fixed core OpenGL video context reinit (fixes DC Full Framebuffer Emulation in CRT)
- Fixed DC interlaced drawing fields for improved image stability in some games
- Fixed non-working interlaced PAL resolutions
- Fixed silent boot

### v0.39.0

- Added new option to boot into `PAL 50` or `NTSC 60` mode (useful for some CRT only PAL TVs)
- Added `GPU FREQUENCY` in `SYSTEM INFORMATION` option menu
- Changed Default `VIDEO MODE` option to `CRT/LCD AUTO`
- Changed all predefault overclock settings for better stability
- **Changed `EMULATION QUALITY` options to `PERFORMANCE`, `BALANCED`, and `QUALITY`**
    - Automatically adjusts core options based on RPi model, and `EMULATION QUALITY` selected option
- Fixed bug making P1 controlling P2
- Fixed function for getting interlaced video modes in CRT mode
- Fixed A/V sync in GRR mode in systems running internally at different speed rates
- Fixed A/V reinit in OpenGL based cores when running in CRT in RPi5
- Fixed Screen Test core crashing due to bad compilation
- Fixed firstboot auto-configuration
- Fixed a bug hiding some input options in system menu
- Fixed OpenGL frontend texture sizing bug (fixes DC Full Framebuffer Emulation in LCD)
- Fixes PSX graphic glitches in Oddworld games

### v0.38.0

- Added support for new Raspberry Pi 5 2GB model
- Added ARM64 performance compilation flags
- Added new mono downmix audio option
- Added 60/50Hz Screen Test button toggle
- Added support for many new gamepads and joystics
- Added 5 connection retries with 2 seconds of retry interval for NFS mounting
- Added frontend autoreload functionality on crash
- Updated Amiga Core (2024-09-16). Fixes some game crashes and issues
- Changed Favorites, Recents and Autostart files from absolute to relative paths
- Changed default Linux kernel joystick polling rate to 1ms
- Fixed `RETRO_ENVIRONMENT_SET_SYSTEM_AV_INFO` refresh rate change detection
- Fixed initialization of some gamepad and joysticks (E.g. Astro City Mini)
- Removed login service for improved boot experience and speed

### v0.37.0

- Added HDMI LCD video mode check to make use of progressive resolutions only
- Added `POWER OFF` option *(its use is optional)*
- Added seven extra skin slots for user custom skins
- Added satellaview missing BIOS to new official pack
- Added fds missing BIOS to new official pack
- Added SD fallback functionality when USB is removed without umounting
- Added ability to set best built-in core settings based on Pi family (E.g. default DC alpha sorting on Pi4/Pi5)
- Updated all cores (2024-08-30)
- Changed boot and system mount points to secure write mode
- Changed default overclock from 2900 to 2800 because some Pi5 not booting
- Changed video mode text list for better readability
- Changed default NDS touch control to Joystick
- Changed predefault performance emu options for N64 and DC in Pi5
- Fixed Aero Blasters PCE crash
- Fixed crash loading Screen Test extra core after playing cores with multy CD support
- Fixed crash loading frontend UI after core not able to load content
- Fixed UI search index buffer overflow
- Fixed custom GCon2 screen flash in DC
- Removed Atari ST due to many emulation and performance issues

### v0.36.0

- Added RePlay script updater
- Refactored script launcher
- Refactored timezone functionality
- Refactored reboot functionality

### v0.35.0

- Added script to create user sd FAT partition on first boot
- Added option to show/hide arcade, consoles, computers, handhelds
- Added verbose system option only when frontend is compiled in DEBUG mode
- Fixed MSX BIOS check

### v0.34.0

- Added support for special RePlay Extra cores and scripts
- Added Screen Test extra core (color and geometry)
- Added BIOS script downloader
- Added USB disk I/O performance improvements
- Added `STORAGE SAFE MODE` (requires manual remount)
- Added custom GCon2 screen flash for improved precision
- Fixed system volume in RPi3 model

### v0.33.0

- Added DynRes interlaced video mode support for Raspberry Pi 3, 4 and 5
- Added Raspberry Pi 3 CRT support for PSX, X68K, IBM PC and SCUMMVM
- Added option to enable/disable overscan reduction in CRT screens
- Added CRT dual screen support
- Added new dual screen UI game filter (stacked and side-by-syde)
- Added UI game filter auto selection on dual screen mode selection
- Added NDS support in CRT mode (only in dual screen stacked mode)
- Added support for 6 players
- Added USB storage support (FAT/FAT32/exFAT)
- Added NFS storage support
- Added bios check when loading games
- Added new RePlay Extra folder
- Added option to autodetect and set time zone (useful for save state names)
- Added new driver support for TAITO Paddle & Trackball
- Added new driver support for NAMCO GunCon 2 Lightgun
- Added initial support for keyboard scancode core inputs (required for MAME TAB OSD)
- Fixed several UI zoom scaling issues
- Fixed RePlay core background tiling and zoom now based on screen resolution
- Fixed screen capture in CRT dual screen modes
- Fixed crash when there are no joysticks connected on loading games
- Fixed UI Game Filter not working with Favorites and Recent games
- Fixed incorrect port device type assigment
- Fixed Replay UI core zoom factor in hi-res modes
- Removed forced CRT 50/60Hz modes due to compatibility and stability issues

### v0.32.3

**IMPORTANT!!!** This is the last version containing development code for old RGB-Pi GPIO/DPI standard A/V

- Fixed bug in audio resampler dynamic audio pitch in single-thread cores

### v0.32.2

- Fixed Raspberry Pi 5 OpenGL core support
- Fixed audio resampler dynamic audio pitch
- Fixed audio not init when moving SD to another different Pi model

### v0.32.1

- Fixed aspect ratio in some systems due to OpenGL texture assigment error when setting game geometry
- Fixed random crash loading systems due to disk control interface not being properly freed

### v0.32.0

- **Added new DynaRes 2.0 engine**
    - Support for multiple LCD and CRT initialization modes
    - Ability to load system without any connected monitor
    - New `SCREEN MODE` option to set resolution
    - New `CRT TYPE` option to set monitor type
    - CRT support for all RPi 3, 4 and 5 models (RPi 3 support is limited)
    - RPi3 won't display/support systems running interlaced modes in CRT mode
    - Updated modeline calculator based on latest version of Calamity's SwitchRes
    - Added DRR (Dual Refresh Rate) 60/50Hz support for both CRT and LCD displays
    - Set default HDMI mode to 60hz (max FHD 1080)
    - Enhanced capability for ultra-fast on-the-fly timing adjustments within 1-3 frames Vs. 108-120 frames in DynaRes 1.0
    - Added handheld CRT lowres support
- **Added new scalling modes:**
    - `INTEGER SCALE OVERSCAN` (only works in FHD 1080! nearly the original overscan of a CRT)
    - `INTEGER SCALE UNDERSCAN` (useful for special DIY projects)
- **Added new functionlity to RePlay start menu core**
    - It now properly manage all diferent video modes at boot
    - Fixed background scaling in dual screen modes
    - Fixed background rendering when changing dual screen modes from UI
    - Improved performance
    - Background rotation
    - Uses its own native aspect ratio different from other cores
- Added current resolution in information option
- Added automatic roms folder creation functionality
- Added per system/game X/Y position
- Improved `X/Y POSITION` option to automatically scale based on current resolution
- Improved audio and video per frame speed accuracy and synchonization
- Fixed core speed when running multithread cores
- Fixed crash when changing a RePlay option from game menu
- Fixed bug loading custom paths from cfg file
- Fixed UI scaling in dual screen vertical mode
- Fixed game input remaps affecting UI button actions

### v0.31.0

- Added virtual disk engine
- Added filter to hide all files contained in a M3U file
- Added initial support for Egret II mini spinner/trackball controller **(NOT TESTED)**
- Added input option for checking button IDs when pressed
- **Changed option `SHOULDERS TO TRIGGERS` (digital to analog) to `BUTTONS TO TRIGGERS`** supporting 3 configurations:
    - `BUTTONS 1/2` - Useful in arcade/jamma
    - `BUTTONS 2/3` - Useful in arcade/jamma
    - `BUTTONS 9/10` (L/R) - Useful in arcade/jamma and SNES like gamepads
- Changed all `RESET ...` option labels to `REMOVE ...`
- Fixed save/load slot name not updated when overrided
- Fixed core crashes due to a bug in `RETRO_ENVIRONMENT_SET_MESSAGE`
- Fixed save/load crash getting label
- Fixed save/load name display lenght

### v0.30.0

- Added new system core remapping engine
- Added support for Raspberry Pi Zero 2
- Added `SHOULDERS TO TRIGGER` (digital to analog) to both system and game input option menu. (e.g. allows playing Outrun using digital controls)
- Added `LEFT STICK TO DPAD` (analog to digital) to both system and game input option menu
- Added option to hide Media Player
- **Changed some RePlay UI design patterns**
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
- Changed Kiosk hardcoded values to whitelist
- Fixed performance issue in `REPLAY OPTIONS > VIDEO` menu

### v0.29.0

- **Added global mouse support**
    - Only one mouse is currently supported
    - Mouse works no matter the player number or port
- Added start button emulation via middle mouse button (opens ScummVM menu)

### v0.28.0

- Added new Media Player system (alpha status)
- **Added new per system or game custom settings:**
    - `ASPECT RATIO`
    - `VOLUME`
    - `PERFORMANCE LEVEL`
- Added ability to downscale in `PIXEL PERFECT` aspect ratio mode when content has more resolution than the screen
- Added libretro `SET_MESSAGE` and `SET_MESSAGE_EXT` API implementation (OSD core messages)
- Added menu refresh after option command execution
- Fixed action command executed when option is disabled
- Fixed crash when `input.cfg` is missing
- Fixed OpenGL bug not properly clearing main FBO making content backgroung to draw garbage in some scenarios

### v0.27.0

- Added game system settings engine and menu options
- Added color highlight to option values for better readability
- Added core name and version to game settings menu
- Added linear interpolation to glcores with vertical resolution >= 480
- Added system options blacklist functionality
- Added system options default configurations for both LCD and CRT functionality
- Added company names to system view for better grouping and sorting
- Added default Roland GM sound font to ScummVM system
- Updated libretro API interface header file
- Changed Home btn so that it always returns to system menu
- Changed `RETRO_ENVIRONMENT_GET_TARGET_REFRESH_RATE` behaviour (fixes ScummVM)
- Changed favs and recent game display names (prettyfied)
- Fixed crash for cores not supporting savestates
- Fixed `gl_init` on `RETRO_ENVIRONMENT_SET_SYSTEM_AV_INFO` (fixes BLARGG filters)
- Fixed audio gpio dac output selection in audio options (developer purposes)
- Fixed incorrect FBO passed to gl-cores when requesting the same in `RETRO_ENVIRONMENT_SET_HW_RENDER`
- Fixed recents when same roms and different core exists
- Fixed some DC crashes by adding `drm_deinit` to `core_unload_game`
- Fixed crash on exit due to duplicated video deinit
- Fixed OpenGL inverted vertical coords after a gl-core game crashes on start
- Fixed name duplication issues in favs and recents (internal company prefix)
- Removed `.ipf` rom support due to copyright issues

### v0.26.0

- Added MAME 2K3+ system
- Fixed input info display lenght
- Removed SEGA ST from boot to folder option

### v0.25.0

- **Added new system menu screen**
    - Added new save/load UI system engine
    - Added resume/reset game functionality
- Added system version information in replay optons menu
- Added new default background and system logo
- Updated all cores (compiled on 2023-12-17)

### v0.24.0

- Added boot to system folder option
- Added Philips CD-i system (do not support FMV games)
- Added 3DO system
- Added Atari Lynx system
- Added Nintendo DS system (RPi5)
- Added single monitor option (less performance impact when two monitors are connected)
- Added ability to change audio output device without rebooting the system
- Added ability to remove recents
- Added ability to automatically filter out systems not supporting CRT mode
- Added ability to automatically set default aspect ratio when selecting dual/single monitor mode
- Added player/controller information
- Fixed resolution for cores not honoring `RETRO_ENVIRONMENT_SET_GEOMETRY`
- Fixed deemed extensions in favs and recents
- Fixed recents not working with arcade games
- Fixed libretro log levels
- Fixed crash unloading sound engine when bad rom is loaded
- Fixed UI scaling bug on dual monitor mode

### v0.23.0

- Added Raspberry Pi 3B/3B+/3A+ support
- Added new libretro based configuration engine for system and cores
- Added system info (eth IP, wlan IP and available space)
- Added gamepad test rumble support option
- Added `SCREEN POSITION X/Y` option for CRT mode
- Added autostart game functionality
- Added `KIOSK MODE` config parameter
- Added option to set Select button for setting favorites
- Added volume configuration to the audio resample engine + volume option
- Added MAME system
- Added self restart capability in case that loading a rom crashes
- Added system option to flter out by vertical and horizontal games
- Added performance level profile option
- Added firstboot time auto configuration based on RPi model
- Added option value info text support
- Added system information
- Changed Python utility to generate arcade title info from FBNeo + MAME full Arcade DAT
- Fixed incorrect `FULL NATIVE` and `INTEGER SCALED` aspect ratios on some games
- Fixed bug drawing dimmed files extensions
- Fixed several bugs when saving and displaying arcade games in favorites and recent
- Fixed crash and bug on letter navigation functionality on recents and system folders
- Fixed analog-to-digital option making dpad not working when disabled
- Fixed internal UI view Id state
- Changed default alsa volume levels to 80% (80-100% can cause saturation on some systems)

### v0.22.0

- **Added HDMI dual screen support with automatic detection**
    - Added duplicated display mode
    - Added side-by-side extended display mode
    - Added vertical stack extended display mode
- Added Raspberry Pi 4/5 model detection
- Fixed UI video corruption after pause

### v0.21.0

- Added pause functionality when UI menu is open
- Added system halt state (P key) for CRT user photos
- Fixed some UI memory leaks

### v0.20.0

- Added arcade naming database engine
- Added supported file extensions filter
- Added Sega Game Gear in extended view mode
- Added UI text scrolling effect
- Added Python utility to generate arcade title info from FBNeo full Arcade DAT
- Improved UI message engine performance
- Improved configuration engine performance when reading files
- Fixed Atari 2600 horizontal resolution (in replay)
- Fixed Amstrad CPC horizontal resolution (in core)
- Fixed a crash when core incorrectly reports a NULL configuration value
- Fixed UI dimmed font icon chars
- Fixed UI folder ellipsis position
- Removed ScummVM core Exit button (not needed)

### v0.19.0

- Changed core neocd by FBNeo (more accurate)
- Changed core `mednafen_supergrafx` by `mednafen_pce` (more accurate)
- Fixed UI in 32 bit XRGB8888 pixel format
- Updated all cores (compiled on 2023-09-17)

### v0.18.0

- Added option for selecting the menu hotkey (`HOME BUTTON`, `HOLD START`, and `SELECT + START` combo)
- Added logic to SDL to check if monitor is powered on
- Added video option for helping color blind people (`PROTANOPIA`, `DEUTERANOPIA` and `TRITANOPIA`)
- Added `DARK`/`LIGHT` scanline filters
- Added Recent played games folder
- Changed audio resampler engine to always output at 48000 kHz instead of dynamic native rates
- Fixed HDMI audio handshake in some monitors/TVs
- Fixed favorite foldes sorting

### v0.17.0

- Added Coin-op timer game mode
- Added favorites info message (add/remove)
- Added favorites game launcher functionality

### v0.16.0

- Added new functionality to set proper UI boot menu aspect ratio and resolution

### v0.15.0

- Improved UI performance
- Fixed UI memory leak (items index mismatch)
- Removed unused code (code clean up)

### v0.14.0

- Added new `video_show_info` option and info message
- Added controller info message
- Added fps counter info message

### v0.13.0

- Added initial information message engine
- Changed UI font to embeded hex compiled code
- Changed UI rotation and activation logic
- Fixed system filter list (read only supported systems)

### v0.12.0

- Added new audio gain engine to avoid clipping artifacts on high freqs
- Added new audio buffer/unpause engine on init
- Added new `FULL ASPECT RATIO` scaling mode
- Added system UI swap A/B buttons option
- Added logic to set the controller status to ready only when connected and not buttons are phisically pressed
- Added SN30 Gamepad mapping to game controllers DB
- Added new Favorites engine
- Added default Game Boy Player mode to GBA core (rumble support)
- Added wait state until a monitor is connected on program start
- Added improved debug system levels
- **Added basic UI/UX features**
    - List menus only loops when using (UP) and (DOWN)
    - Allow going back using both (B) button or (..) special entry
    - Allow back navigation full index history
    - Dimmed file extension color
    - Hide menu when launching game from UI
    - Hide menu when launching game from CLI
- Fixed crashes on several cores where log info introduces bad chars
- Fixed Keyboard fallback game controller
- Fixed menu not displayed with home button afer rotating
- Fixed DC crash when unloading core
- Fixed N64 crash when unloading core
- Fixed verbose DEBUG mode not working fine on non ssh session
- Fixed N64 game launcher crash
- Fixed DC game launcher crash
- Fixed SNES game launcher crash
- Fixed FBNEO game launcher crash
- Fixed N64 bad textures when launched from UI
- Fixed DC bad textures when launched from UI
- Fixed standalone game launcher
- Fixed save/load functions
- Fixed no HDMI sound when launching games from UI
- Fixed audio stuttering for some games on load
- Fixed gamepad not working on PSX games when launched from UI

### v0.11.0

- **Added new audio engine**
    - Based on Dynamyc Rate Control
    - Based on SINC resampling algorithm
    - Low latency and CPU ussage

### v0.10.0

- **Added initial UI engine**
    - Integer scale
    - Rotation +/-90
    - Auto scaling factor
- Added 4 players support
- **Added controller sorting engine**
    - Player number assigned by connection order
    - Connected controllers keep player number
    - New controllers take first free player number
- Added new input configuration file
- Added controller rumble implementation
- Added input descriptors implementation
- Added controller info implementation
- Added support for 0RGB1555, XRGB8888 and RGB565 pixel formats

### v0.9.0

- Added dynamic rate control for Atomis/Naomi/DC games running at 60/30 fps
- Added core assets directory implementation
- Added disk control interface version implementation
- Fixed cores that request OpenGL ES 3.0 context instead of 3.1

### v0.8.0

- Added a/v sync to content engine (i.e. run PAL games nicely)
- Added headphone/hdmi audio output selector
- Fixed crash when unloading games using core threading

### v0.7.0

- Added custom input poll for cores not honoring libretro input poll callback
- Added new option to display FPS
- Fixed PSX support
- Fixed all libretro-gl core performance issues
- Fixed crash when booting with monitor powered off
- Fixed crash when saving SRAM on some games
- Fixed screenshot crashes in some cores
- Fixed savestate crashes in some cores
- Fixed SRAM crashes in some cores

### v0.6.0

- Added video scalling configurations (`FULL 4:3`, `NATIVE 1:1`, `INTEGER SCALED HV`)
- Added user screenshot functionality (`F10`)
- Added system screenshot functionality (on savestates)
- Fixed several bugs in the configuration file engine

### v0.5.0

- Added system option to enable/disable verbosity
- Added load/save system and core configuration file support
- Added DragonRise controller mappings
- Added user savestates support (`F5/F9`)
- Added support for `.zip` files *(only supported cores)*
- Fixed crash when pressig keyboard arrows with a controller connected
- Fixed keyboard/controller priority when connected and/or disconnected

### v0.4.0

- Added support for native SRAM save files
- Added initial support for libretro-gl cores

### v0.3.0

- Added basic system configuration file engine
- Added automatic core identification
- Added new input engine with controller DB
- Added analog to digital input option

### v0.2.0

- Added automatic monitor EDID video selector (best mode)
- **Added new audio sync engine**
    - Low latency
    - Prevents buffer underrun and overrun
    - Adaptative speed to video refresh rate

### v0.1.0

- Added support for Raspberry Pi 4 using KMS/DRM, EGL, GBM and OpenGL ES 3.X
- Added basic support for audio and input via SDL2
- Added basic support for non-libretro-gl cores
