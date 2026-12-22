# DOOM CO-OP LAUNCHER

**Zandronum CO-OP Launcher**

[🇬🇧 English](README.md) | [🇷🇺 Русский](README_RU.md)

An independent launcher designed to make multiplayer gaming across supported DOOM games easier and more convenient. Host or join CO-OP sessions, configure game files, manage modifications, and play with friends.

---

## Current Version

**v0.2.1.1 — Pre-Alpha**

DOOM CO-OP LAUNCHER is currently in active development. Features may change, and bugs or unexpected behavior may occur.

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

**Note:** The launcher does not include copyrighted game files. Users must provide their own legally obtained IWAD files.

---

## Zandronum Engine Compatibility

DOOM CO-OP LAUNCHER is designed to support multiple Zandronum engine versions.

### Planned Engine Versions

| Engine | Version | Intended Usage |
|---|---|---|
| Latest | `3.2.1` Build `250804-2140` | Vanilla DOOM / Unmodded gameplay |
| Legacy | `2.1.2-r150718-1029M` | Legacy compatibility |
| Recommended for Mods | `3.0-alpha-r1704164-710` | Modded gameplay |

### Recommended Engine for Mods

**Zandronum 3.0-alpha-r1704164-710**

This particular build has been successfully tested with a modded DOOM configuration and multiplayer gameplay.

It demonstrated good compatibility with the tested modifications and correctly played music included in mods.

Some mod combinations may behave differently across Zandronum versions. A newer engine version is not necessarily the best choice for every modded setup.

### Smart Engine Manager

**Planned Feature**

The launcher is planned to include automatic engine selection:

- **With modifications:** Automatically select Zandronum 3.0 Alpha.
- **Without modifications:** Automatically select Zandronum 3.2.1.
- **Legacy compatibility:** Allow manual selection of Zandronum 2.1.2.
- **Manual override:** Allow users to select any available engine.
- **Server compatibility:** Consider server engine compatibility when joining multiplayer sessions.

**Note:** Automatic engine selection is planned and is not yet confirmed as an implemented feature.

---

## Features

- **Host CO-OP** — Create your own multiplayer server.
- **Join CO-OP** — Connect to an existing multiplayer server.
- **Zandronum Integration** — Multiplayer functionality powered by Zandronum.
- **Radmin VPN Support** — Network connectivity for playing with friends.
- **WAD / PK3 Validation** — Check required game files and modifications.
- **Mod Configuration** — Manage game files and loading order.
- **Custom Settings** — Configure your multiplayer experience.

---

## Planned Features

- **Smart Engine Manager** — Automatically select the most suitable Zandronum version.
- **Multi-Version Engine Support** — Manage three Zandronum versions.
- **Compatibility Assistant** — Identify potential engine and mod compatibility problems.
- **Advanced Server Browser** — Discover and manage multiplayer sessions.
- **Quick Match** — Find other players and connect to multiplayer sessions.
- **Discord Rich Presence** — Display DOOM multiplayer activity.
- **Steam Integration** — Potential Steam presence and integration.
- **Advanced Server Configuration** — More control over CO-OP gameplay and server settings.
- **Mod Compatibility Profiles** — Save and reuse known working engine and mod configurations.

Planned features are subject to change and may not be available in the current release.

---

## Requirements

- Windows
- A supported DOOM IWAD file (e.g. `DOOM.WAD`, `DOOM2.WAD`, `TNT.WAD`, or `PLUTONIA.WAD`)
- A compatible Zandronum engine version
- Radmin VPN (when using VPN multiplayer)
- Required game files and modifications

---

## Installation

1. Download the latest version from the [Releases](../../releases) page.
2. Extract the downloaded archive.
3. Configure the path to `zandronum.exe`.
4. Select your supported IWAD file.
5. Configure your mods and network settings.
6. Launch DOOM CO-OP LAUNCHER.

---

## Multiplayer Guide

### Hosting a Game

1. Open DOOM CO-OP LAUNCHER.
2. Configure your game files.
3. Select **Host CO-OP**.
4. Start your server.
5. Share your connection details with your friends.

### Joining a Game

1. Connect to the host's network using Radmin VPN, if required.
2. Open DOOM CO-OP LAUNCHER.
3. Select **Join CO-OP**.
4. Enter the server address and port.
5. Connect and enjoy the game!

---

## Language Support

The project aims to provide a multilingual interface with automatic language detection.

Planned language behavior:

- Automatically detect the Windows display language.
- Use Russian when Windows is configured in Russian.
- Use English when Windows is configured in English.
- Provide a manual language selector.
- Remember the user's language preference.
- Allow additional languages in future releases.

**Note:** Automatic language detection and multilingual interface support are planned features unless explicitly implemented in the current release.

---

## Development Status

DOOM CO-OP LAUNCHER is currently in the **Pre-Alpha** stage.

The project is actively developed. New features, improvements, compatibility updates, and bug fixes are planned.

Multiplayer functionality has been successfully tested between two separate computers.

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
