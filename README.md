# DOOM CO-OP LAUNCHER

**Zandronum CO-OP Launcher**

[🇬🇧 English](README.md) | [🇷🇺 Русский](README_RU.md)

An independent launcher designed to make multiplayer gaming across supported DOOM games easier and more convenient. Host or join CO-OP sessions, configure game files, manage modifications, and play with friends.

---

## Current Version

**v0.10.1 — Pre-Alpha**

DOOM CO-OP LAUNCHER is actively developed. This release introduces major improvements to game management, engine compatibility, multiplayer functionality, and user configuration.

Features may change, and bugs or unexpected behavior may occur.

---

## Supported Games

DOOM CO-OP LAUNCHER is designed to support games and IWAD files compatible with the Zandronum engine.

### Examples of Supported Games

- **DOOM / Ultimate DOOM** — `DOOM.WAD`
- **DOOM II: Hell on Earth** — `DOOM2.WAD`
- **Final DOOM: TNT — Evilution** — `TNT.WAD`
- **Final DOOM: The Plutonia Experiment** — `PLUTONIA.WAD`
- Other compatible IWAD-based games and projects.

Actual compatibility depends on the selected Zandronum version, game resources, and modifications.

**Note:** The launcher does not include copyrighted commercial game IWAD files. Users must provide their own legally obtained game files.

---

## Zandronum Engine Compatibility

DOOM CO-OP LAUNCHER includes three Zandronum engine versions to provide flexibility for different games and mod configurations.

| Engine | Version | Intended Usage |
|---|---|---|
| Latest | `3.2.1` Build `250804-2140` | Vanilla DOOM / Unmodded gameplay |
| Legacy | `2.1.2-r150718-1029M` | Legacy compatibility |
| Recommended for Mods | `3.0-alpha-r1704164-710` | Modded gameplay |

### Recommended Engine for Mods

**Zandronum 3.0-alpha-r1704164-710**

This particular build has been successfully tested with modded DOOM configurations.

It demonstrated good compatibility with the tested modifications, supported their loading behavior, and correctly played music included in mods.

Some mod combinations may behave differently across Zandronum versions. A newer engine version is not necessarily the best choice for every modded setup.

### Engine Management

The launcher supports multiple Zandronum versions and provides engine selection options.

- Select an available engine version.
- Use the recommended engine for modded gameplay.
- Choose a different version when compatibility requires it.
- Switch between installed engine versions.

---

## Features

### Game Management

- **Single Player** — Launch supported DOOM games.
- **Host CO-OP** — Create a multiplayer session.
- **Join CO-OP** — Connect to an existing multiplayer server.
- **Zandronum Integration** — Multiplayer functionality powered by Zandronum.
- **Multiple Engine Versions** — Use three included Zandronum versions.
- **Engine Selection** — Choose the appropriate engine for your game configuration.

### Mod & Configuration Management

- **CFG Import** — Import existing configuration files.
- **PULLIN Support** — Read mod entries from CFG files.
- **-file Support** — Recognize additional game resources specified in configurations.
- **Mod Loading Order** — Preserve the order of loaded modifications.
- **Missing File Detection** — Identify missing WAD and PK3 resources.
- **Manual File Location** — Locate missing resources on your computer.
- **Manual Mod Management** — Add and remove game modifications.
- **Configuration Import** — Import existing `zandronum*.ini` settings.
- **Game Menu Parsing** — Read supported menu definitions from PK3 and WAD files.

### Multiplayer & Networking

- **LAN Support** — Discover multiplayer sessions on local networks.
- **Radmin VPN Support** — Detect available network adapters and Radmin VPN addresses.
- **Server Discovery** — Search for available multiplayer sessions.
- **Quick Match** — Quickly access multiplayer session discovery.
- **Local Host Connection** — Automatically connect to your locally hosted session.

**Note:** Radmin VPN detection and network discovery are implemented, but complete connection verification and broader multiplayer testing are still in development.

### Player & Game Settings

- Player name configuration.
- Player color configuration.
- Mouse settings.
- Sound settings.
- Game settings menu.
- Launch history.

### Interface

- Russian and English interface.
- Dedicated game management and configuration sections.
- Interface options for managing gameplay and multiplayer settings.

---

## Planned Features

The following features are planned for future releases:

- **Advanced Server Browser** — More detailed server information and session management.
- **Radmin VPN Integration Improvements** — Better connection-state detection and network diagnostics.
- **Compatibility Assistant** — Identify potential engine and mod compatibility problems.
- **Discord Rich Presence** — Display DOOM multiplayer activity.
- **Steam Integration** — Potential Steam presence and integration.
- **Advanced Server Configuration** — More control over CO-OP gameplay and server settings.
- **Mod Compatibility Profiles** — Save and reuse known working engine and mod configurations.
- **Automatic Language Detection** — Select the interface language based on Windows display language.
- **Additional Languages** — Expand language support in future releases.

Planned features are subject to change and may not be available in the current release.

---

## Requirements

- Windows.
- A supported DOOM IWAD file (e.g. `DOOM.WAD`, `DOOM2.WAD`, `TNT.WAD`, or `PLUTONIA.WAD`).
- A compatible Zandronum engine version.
- Required game files and modifications.
- Radmin VPN (when using VPN multiplayer).

---

## Installation

1. Download the latest version from the [Releases](../../releases) page.
2. Download the `DOOM_NEXUS_v0_10_1.zip` archive.
3. Extract the archive into a folder.
4. Launch the application using the provided startup instructions.
5. Configure your game files and settings.
6. Select your preferred Zandronum engine.
7. Start playing!

---

## Multiplayer Guide

### Hosting a Game

1. Open DOOM CO-OP LAUNCHER.
2. Configure your game files and modifications.
3. Select **Host CO-OP**.
4. Configure your multiplayer session.
5. Start your server.
6. Share your connection details with your friends.

### Joining a Game

1. Connect to the host's network using Radmin VPN, if required.
2. Open DOOM CO-OP LAUNCHER.
3. Select **Join CO-OP**.
4. Find an available session or enter the server address and port.
5. Connect and enjoy the game!

**Important:** All players should use compatible game resources, modifications, and engine versions.

---

## Language Support

The launcher currently provides:

- English interface.
- Russian interface.

Additional language improvements and automatic language detection are planned for future releases.

---

## Development Status

DOOM CO-OP LAUNCHER is currently in the **Pre-Alpha** stage.

Version 0.10.1 represents a significant development milestone, introducing a broader set of features for game launching, modification management, engine selection, and multiplayer networking.

### Current Testing

- **14/14 automated tests passed.**
- Python compilation checks passed.
- Core application functionality has undergone automated testing.
- Multiplayer functionality was successfully tested between two separate computers in an earlier development build.

Further Windows testing and multiplayer verification are required, particularly for Radmin VPN integration and different network configurations.

Bug reports, suggestions, and contributions are welcome.

All proposed changes are subject to review and approval by the project owner.

---

## License & Copyright

Copyright (c) 2026 DOOM CO-OP LAUNCHER.

All Rights Reserved.

No permission is granted to redistribute, modify, or commercially exploit this software or its source code without prior written authorization from the copyright holder.

---

## Disclaimer

DOOM CO-OP LAUNCHER is an independent community project. It is not affiliated with, endorsed by, or officially associated with id Software, Zandronum, or Radmin.

DOOM is a trademark of its respective owners.

---

**Made for DOOM multiplayer. Built for CO-OP.**
