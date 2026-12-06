**English** | [Deutsch](README.de.md)

# Claw Launcher

Full-screen game launcher for the **MSI Claw 8 AI+** on Windows 11. All your games in one place, fully usable with the controller, with power, fan and FPS controls right inside the game.

### [⬇ Download the latest version](https://github.com/Pyresoul/claw-launcher-releases/releases/latest)

![Library](images/en/library.png)

## Features

**Library**
- Games from Steam, Epic, GOG, EA, Battle.net and Ubisoft, plus your own entries and retro games with one tab per console
- Covers and backgrounds load automatically
- Tabs for recently played games and favorites, hide games, search with an on-screen keyboard
- Install, update and start emulators; their saves are backed up automatically

**In the game: the quick menu**
- Power from 8 to 30 W, separate for battery and charger
- FPS limit, refresh rate and fan level
- Auto TDP: adjusts the watts so the game just reaches its target FPS
- Brightness, volume, Wi-Fi and Bluetooth, end a game that hangs
- Power, FPS limit, refresh rate and fan level are saved per game and reset after playing

**Also**
- Overlay with FPS, CPU temperature and power draw
- Screenshots and clips with a button combination, shown in their own tab
- Charge limit (60 or 80 %) and battery health
- Updates from within the launcher
- English and German (English from version 0.1.6)

| Quick menu | Game page |
|---|---|
| ![Quick menu](images/en/quick-menu.png) | ![Game page](images/en/game-page.png) |
| **Overlay** | **Settings** |
| ![Overlay](images/en/overlay.png) | ![Settings](images/en/settings.png) |

## Installation

1. Download `ClawLauncher_…_x64-setup.exe` from the [latest version](https://github.com/Pyresoul/claw-launcher-releases/releases/latest).
2. Run the installer and confirm the Windows prompt. The installer has no Microsoft certificate, so Windows may warn about an unknown app.
3. Start Claw Launcher. From then on it starts with Windows; you can turn that off in the settings.

The launcher tells you about new versions. The Menu button in the library installs them.

**Please only use 0.1.5 or newer.** Older versions have a security hole that lets other programs on the device gain admin rights.

## Controls

| Button | What it does |
|---|---|
| Claw button or View + Menu (hold 1 s) | Quick menu in a game, otherwise the library |
| View + Y | Screenshot |
| View + X | Clip of the last 30 seconds (turn on background recording in the settings) |
| LB / RB | Switch tabs |
| A / B | Select / back |
| Y | Search; on the game page: favorite |
| X | Power (on the game page) |

The full list is in the launcher under Settings → Shortcuts.

## Good to know

- **Only tested on one MSI Claw 8 AI+.** The launcher changes the device's fan curve, power limit and charge limit. From 0.1.7 these features are switched off on any other device. Use at your own risk.
- Power and Auto TDP need the background services of MSI Center M.
- Fan, charge limit, FPS measurement and the MSI service repair run through small helper tasks with admin rights. The launcher itself and your games run without them.
- When it starts, the launcher takes over the Claw button (`msi-mcm:` links).
- No games, ROMs, BIOS files or keys are included.
- The launcher only goes online for covers and game info (Steam, libretro, and SteamGridDB with your own key), emulator downloads and its own updates.

## Is this safe?

- The [source code](https://github.com/Pyresoul/claw-launcher) is public.
- From 0.1.7, GitHub builds the installers from that code, not a private PC. Check your download: `gh attestation verify ClawLauncher_X.Y.Z_x64-setup.exe --repo Pyresoul/claw-launcher`
- [VirusTotal result for 0.1.7](https://www.virustotal.com/gui/file/7dbb5f89570150133e78b59c7551a4a86bc55737e7b54143e7476609f4fe524e): 3 of 69 scanners flagged it on 6 December 2026 (CrowdStrike, MaxSecure, SecureAge). Their labels are generic and name no known malware, so these are probably false alarms, which are common for new unsigned installers. Microsoft, Kaspersky, BitDefender and ESET found nothing.
- What runs with admin rights and why is listed in the [source README](https://github.com/Pyresoul/claw-launcher#what-it-does-to-your-device).

The screenshots show an example library. Game artwork and trademarks belong to their respective owners. This is a private project and is not affiliated with MSI, Valve or any other company mentioned.
