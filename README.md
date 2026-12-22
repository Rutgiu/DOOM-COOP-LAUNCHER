# DOOM CO-OP LAUNCHER

**Zandronum CO-OP Launcher**

An independent launcher designed to make DOOM multiplayer easier and more convenient. Host or join CO-OP sessions, configure game files, manage modifications, and play with friends.

---

## Current Version

**v0.2.1.1 — Pre-Alpha**

DOOM CO-OP LAUNCHER is currently in active development. Features may change, and bugs or unexpected behavior may occur.

---

## Zandronum Engine Compatibility

DOOM CO-OP LAUNCHER is designed to support multiple Zandronum engine versions.

Three engine versions are planned for integration:

| Engine | Version | Intended Usage |
|---|---|---|
| Latest | `3.2.1` (Build `250804-2140`) | Vanilla DOOM and unmodded gameplay |
| Legacy | `2.1.2-r150718-1029M` | Legacy compatibility and alternative configurations |
| Recommended for Mods | `3.0-alpha-r1704164-710` | Modded gameplay and complex mod combinations |

### Recommended Engine for Modded Gameplay

`Zandronum 3.0-alpha-r1704164-710`

This build has been successfully tested with a modded DOOM configuration, including multiplayer gameplay.

In the tested configuration, it demonstrated good compatibility with modifications and correctly played music included in mods.

Some mod combinations may behave differently across Zandronum versions. Newer engine versions are not necessarily the best choice for every modded setup.

### Engine Selection System

**Planned Feature — Smart Engine Manager**

DOOM CO-OP LAUNCHER is planned to include automatic engine selection:

- **With modifications:** Automatically select Zandronum 3.0 Alpha.
- **Without modifications:** Automatically select Zandronum 3.2.1.
- **Legacy compatibility:** Allow manual selection of Zandronum 2.1.2.
- **Manual override:** Allow users to choose their preferred engine regardless of the automatic recommendation.

The launcher will also be designed to check engine availability and consider multiplayer server compatibility before launching.

*Note: Automatic engine selection is planned and is not yet confirmed as an implemented feature.*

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
- **Compatibility Assistant** — Help identify potential mod and engine compatibility problems.
- **Advanced Server Browser** — Discover and manage multiplayer sessions.
- **Quick Match** — Find other players and connect to multiplayer sessions.
- **Discord Rich Presence** — Display DOOM multiplayer activity.
- **Steam Integration** — Potential Steam presence and integration.
- **Advanced Server Configuration** — More control over CO-OP gameplay and server settings.

Planned features are subject to change and may not be available in the current release.

---

## Requirements

- Windows
- DOOM II IWAD (`DOOM2.WAD`)
- Compatible Zandronum engine version
- Radmin VPN (when using VPN multiplayer)
- Required game files and modifications

The engine versions listed above are intended for future multi-version integration. Actual support depends on the installed launcher release.

---

## Installation

1. Download the latest version from the [Releases](../../releases) page.
2. Extract the downloaded archive.
3. Configure the path to `zandronum.exe`.
4. Select your `DOOM2.WAD` file.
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
