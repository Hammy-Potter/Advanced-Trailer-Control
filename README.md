# Advanced Trailer Control

Independent trailer steering, axle-model control and shared suspension controls for ETS2. Designed for heavy haulage and modular trailer combinations.

**Current test build:** v1.0.4 · ETS2 1.62.4.2 · Windows x64 · DirectX 11

> **Standalone plugin.** Remote is optional. You only need `Advanced-Trailer-Control.dll` for local steering, suspension and work lights. No Remote DLL, EXE, room PIN or VPS is needed.

## v1.0.4 — ETS2 1.62.4.2 compatibility update

- Updated the executable compatibility guard, native pose getter, 12 PhysX D6 joint addresses and four work-light hooks for ETS2 1.62.4.2.
- Retains the existing pre-BBM/normal-JSON steering behaviour, modes, settings and keybinds.
- Static binary verification passed. **Live ETS2 and Convoy verification is pending.** Use a backed-up save and test while parked.
- The optional [Advanced Trailer Control Remote](https://github.com/Hammy-Potter/Advanced-Trailer-Control-Remote) plugin is now independently versioned as **v1.0.0**; its binaries and relay protocol have not changed.

Download the matching ATC build from [Releases](https://github.com/Hammy-Potter/Advanced-Trailer-Control/releases). Select the release matching your game version; do not load multiple copies of ATC.

## Features

- Independent manual steering for trailers 1–4.
- Adjustable steering and suspension movement times, from 2–10 seconds.
- Shared raise, lower and ride-height controls for attached trailers.
- Customisable keyboard and controller bindings.
- Compact remote-style interface with an optional transparent background.
- Remembers the selected steering mode and Multi-Module trailer pair between sessions.
- Optional geometry and movement capture for troubleshooting.

## Steering modes

**Multi-Module Mode:** Controls two modules connected with articulation-locked joint limits as one trailer.

**BBM Mode:** Supports compatible BBM ST3, ST4 and ST7 bogies, with up to 60° of bogie rotation. Movement-based wheel following controls the front axle on ST3, the front two on ST4 and all seven on ST7.

**Bridge Mode:** Controls the bridge and rear module together through one steering input. Supports compatible modular bridge combinations, including Sigouss’ Mega Wind Transport mod.

**Bridge Mode – Expert:** Supports the same bridge combinations with individual control of steerable sections.

**MWT Mode:** Supports the three-section front jeep, tower frame and seven-axle rear bogie combination from Sigouss’ Mega Wind Transport mod. Coordinates bogie tracking and individual axle steering, with manual control and powered-joint assistance when reversing.

Both bridge modes and MWT Mode support holding the rear module’s chosen angle after releasing manual input. Select Auto to resume automatic tracking. Select modes while stopped; compatibility checks must pass before specialised control activates.

## Installation

1. Close the game.
2. In **Releases**, download the appropriate main ATC DLL or ZIP for your exact ETS2 build and extract it. The source-code downloads are not needed to play.
3. Copy `Advanced-Trailer-Control.dll` into:
   `Euro Truck Simulator 2/bin/win_x64/plugins/`
4. Create the `plugins` folder if necessary. The DLL must be **inside** it.
5. Start the game. Press **Insert** to open the panel and **Home** to toggle the cursor.
6. Configure your bindings and select the appropriate steering mode in Settings.

When updating, replace the DLL and retain your existing JSON settings. The remote add-on is optional and is not required for local controls.

## Troubleshooting

Check that you are using the supported game build and DirectX 11, and that the DLL is in `win_x64/plugins`, not directly in `win_x64` or in `win_x86`.

For steering reports, open Settings → Diagnostics and use **Capture geometry / log details**, then reproduce the problem during the 20-second capture and provide `game.log.txt`. Routine correction logs are disabled outside requested captures.

This plugin is not supported on TruckersMP.

## Source and building

The existing source archive, `Advanced-Trailer-Control-repository.zip`, is a previous source snapshot. The v1.0.4 test build is a targeted compatibility patch to the supplied pre-BBM DLL, not a rebuild of that older snapshot. The v1.0.4 release package includes the reproducible Python patch and checksums. It requires the exact original DLL and game executable; it does not include the game executable. For building the older source snapshot, extract its archive before building. The CMake project requires a Windows C++17 compiler and Windows/DirectX libraries. MinHook is included under `vendor/minhook`; set `MINHOOK_SOURCE_DIR` to its absolute path when configuring CMake. The existing Visual Studio project is also included. Dependencies retain their own source notices.

## Disclaimer

© 2026 Potter Customs. Copyright applies to original contributions by Potter Customs.

Advanced Trailer Control is an unofficial community plugin and is not affiliated with or endorsed by SCS Software.

This plugin is distributed for personal and non-commercial use. No warranties are provided. Use at your own risk. It is advised against to make any changes to this plugin as it may lose some or most of its functionality.

## v1.0.2 compatibility update

Updated for ETS2 1.62.1.0, with revised trailer-chain/joint offsets, pose retrieval and bridge/MWT joint addresses, plus stricter executable/layout checks. Retains the v1.0.1 ST7 tracking fix. Confirmed working in-game by Potter Customs. Keep your existing JSON settings when updating.

For ETS2 1.61.1.9, use [v1.0.3](https://github.com/Hammy-Potter/Advanced-Trailer-Control/releases/tag/v1.0.3). For ETS2 1.62.3.3, use [v1.0.3b](https://github.com/Hammy-Potter/Advanced-Trailer-Control/releases/tag/v1.0.3b).
