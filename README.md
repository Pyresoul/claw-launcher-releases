**English** | [Deutsch](README.de.md)

# Claw Launcher

Full-screen game launcher for the **MSI Claw 8 AI+** on Windows 11. All your games in one place, fully usable with the controller, with power, fan and FPS controls right inside the game.

### [⬇ Download the latest version](https://github.com/Pyresoul/claw-launcher-releases/releases/latest)

[![Trailer](images/trailer.jpg)](https://cdn.jsdelivr.net/gh/Pyresoul/claw-launcher-releases@main/trailer.mp4)

*Trailer, 45 seconds, with sound. The RomM server, Xbox mode and Nintendo 64 are coming with the next version and are simulated in the video.*

![Start](images/start.jpg)

## Features

**Library**
- Games from Steam, Epic, GOG, EA, Battle.net and Ubisoft, plus your own entries and retro games with one tab per console
- Start page to continue where you left off, trailers on the game page, random pick from games you never started
- Steam achievements without signing in, RetroAchievements with your account
- Install and uninstall Steam games, see running downloads
- Own collections, favorites, play time statistics
- Current covers in high resolution; choose others from SteamGridDB (free key) or your own pictures
- Install, update and start emulators; their saves are backed up automatically

**In the game: the quick menu**
- Power from 8 to 30 W, separate for battery and charger, FPS limit, refresh rate and fan level, saved per game
- Auto TDP: adjusts the watts so the game just reaches its target FPS
- Battery goal: "last another 3 hours", the launcher adjusts power and FPS
- Brightness, volume, Wi-Fi and Bluetooth, end a game that hangs
- If you like, on the right MSI key

**Freeze a game:** switch to the library and the game stops exactly where it is, without using CPU or GPU. Never with anti-cheat, off by default for online games.

**Also**
- Overlay with FPS, CPU temperature and power draw
- Screenshots and clips with a button combination
- Charge limit (60 or 80 %) and battery health
- Six colour themes, your own background, stick light in the colour of the game
- Game profiles shared by other Claw owners
- English and German

| Library | Game page |
|---|---|
| ![Library](images/library.jpg) | ![Game page](images/game-page.jpg) |
| **Quick menu** | **Achievements** |
| ![Quick menu](images/quick-menu.jpg) | ![Achievements](images/achievements.jpg) |

## Installation

1. Download `ClawLauncher_…_x64-setup.exe` from the [latest version](https://github.com/Pyresoul/claw-launcher-releases/releases/latest).
2. Run the installer and confirm the Windows prompt. The installer has no Microsoft certificate, so Windows may warn about an unknown app.
3. Start Claw Launcher. From then on it starts with Windows; you can turn that off in the settings.

The launcher tells you about new versions. The Menu button opens the settings, where you install them.

**Please only use 0.1.5 or newer.** Older versions have a security hole that lets other programs on the device gain admin rights.

## Controls

| Button | What it does |
|---|---|
| Claw button | Quick menu in a game, otherwise the library. With the quick menu on the right key: switches between game and library |
| Right MSI key | MSI menu, or the Claw quick menu (choose in the settings) |
| View + Menu (hold 1 s) | Quick menu in a game, otherwise the library |
| View + Y / View + X | Screenshot / clip of the last 30 seconds (turn on background recording in the settings) |
| LB / RB | Switch tabs; RB on the game page: achievements |
| A / B | Select / back |
| Y | Search; on the game page: favorite |
| X | Power (on the game page) |
| Menu | Settings; on the game page: cover, collections, freezing, uninstall |

The full list is in the launcher under Settings → Shortcuts.

## Good to know

- **Only tested on one MSI Claw 8 AI+.** The launcher changes the device's fan curve, power limit and charge limit. From 0.1.7 these features are switched off on any other device. Use at your own risk.
- Power and Auto TDP need the background services of MSI Center M.
- Fan, charge limit, FPS measurement, the right MSI key and the MSI service repair run through small helper tasks with admin rights. The launcher itself and your games run without them.
- When it starts, the launcher takes over the Claw button (`msi-mcm:` links).
- No games, ROMs, BIOS files or keys are included.
- The launcher goes online for covers, trailers and game info (Steam, libretro, SteamGridDB with your own key), average play times (SteamSpy), RetroAchievements if you connect an account, shared profiles (GitHub), emulator downloads and its own updates. No telemetry.

## Is this safe?

- The [source code](https://github.com/Pyresoul/claw-launcher) is public.
- From 0.1.7, GitHub builds the installers from that code, not a private PC. Check your download: `gh attestation verify ClawLauncher_X.Y.Z_x64-setup.exe --repo Pyresoul/claw-launcher`
- [VirusTotal result for 0.1.8](https://www.virustotal.com/gui/file/3106180c648965ddf27ebe5ab3b9160d505731d50327a4643f27b68d59a68f2c): 3 of 69 scanners flagged it on 7 December 2026 (CrowdStrike, MaxSecure, SecureAge). Their labels are generic and name no known malware, so these are probably false alarms, which are common for new unsigned installers. Microsoft, Kaspersky, BitDefender and ESET found nothing.
- What runs with admin rights and why is listed in the [source README](https://github.com/Pyresoul/claw-launcher#what-it-does-to-your-device).

The screenshots were taken on an MSI Claw 8 AI+. Game artwork and trademarks belong to their respective owners. This is a private project and is not affiliated with MSI, Valve or any other company mentioned.
