[English](README.md) | **Deutsch**

# Claw Launcher

Vollbild-Launcher für den **MSI Claw 8 AI+** unter Windows 11. Alle Spiele an einem Ort, komplett mit dem Controller bedienbar, dazu Leistung, Lüfter und FPS direkt im Spiel.

### [⬇ Neueste Version herunterladen](https://github.com/Pyresoul/claw-launcher-releases/releases/latest)

![Bibliothek](images/de/bibliothek.png)

## Funktionen

**Bibliothek**
- Spiele aus Steam, Epic, GOG, EA, Battle.net und Ubisoft, dazu eigene Einträge und Retro-Spiele mit einem Tab pro Konsole
- Cover und Hintergründe werden automatisch geladen
- Tabs für zuletzt gespielte Spiele und Favoriten, Spiele ausblenden, Suche mit Bildschirmtastatur
- Emulatoren installieren, aktualisieren und starten; ihre Spielstände werden automatisch gesichert

**Im Spiel: das Schnellmenü**
- Leistung von 8 bis 30 W, getrennt für Akku und Netzteil
- FPS-Limit, Bildwiederholrate und Lüfterstufe
- Auto-TDP: regelt die Watt so, dass das Spiel seine Ziel-FPS gerade erreicht
- Helligkeit, Lautstärke, WLAN und Bluetooth, hängendes Spiel beenden
- Leistung, FPS-Limit, Bildwiederholrate und Lüfterstufe werden pro Spiel gespeichert und nach dem Spielen zurückgesetzt

**Außerdem**
- Overlay mit FPS, CPU-Temperatur und Verbrauch
- Screenshots und Clips per Tastenkombination, mit eigenem Tab
- Ladegrenze (60 oder 80 %) und Akku-Zustand
- Updates direkt aus dem Launcher
- Deutsch und Englisch (Englisch ab Version 0.1.6)

| Schnellmenü | Spielseite |
|---|---|
| ![Schnellmenü](images/de/schnellmenue.png) | ![Spielseite](images/de/spielseite.png) |
| **Overlay** | **Einstellungen** |
| ![Overlay](images/de/overlay.png) | ![Einstellungen](images/de/einstellungen.png) |

## Installation

1. [Neueste Version](https://github.com/Pyresoul/claw-launcher-releases/releases/latest) herunterladen: die Datei `ClawLauncher_…_x64-setup.exe`.
2. Installer starten und die Windows-Abfrage bestätigen. Der Installer hat kein Microsoft-Zertifikat, deshalb kann Windows vor einer unbekannten App warnen.
3. Claw Launcher starten. Er startet danach mit Windows; das lässt sich in den Einstellungen abschalten.

Neue Versionen meldet der Launcher selbst. Die Menü-Taste in der Bibliothek installiert sie.

**Bitte nur 0.1.5 oder neuer verwenden.** Ältere Versionen haben eine Sicherheitslücke, über die andere Programme auf dem Gerät Adminrechte bekommen können.

## Steuerung

| Taste | Wirkung |
|---|---|
| Claw-Taste oder View + Menü (1 s halten) | Schnellmenü im Spiel, sonst Bibliothek |
| View + Y | Screenshot |
| View + X | Clip der letzten 30 Sekunden (Hintergrundaufnahme in den Einstellungen einschalten) |
| LB / RB | Tab wechseln |
| A / B | Auswählen / Zurück |
| Y | Suchen; auf der Spielseite: Favorit |
| X | Leistung (auf der Spielseite) |

Die ganze Liste steht im Launcher unter Einstellungen → Tastenkürzel.

## Gut zu wissen

- **Getestet nur auf einem MSI Claw 8 AI+.** Der Launcher ändert Lüfterkurve, Leistungsgrenze und Ladegrenze des Geräts. Ab 0.1.7 sind diese Funktionen auf jedem anderen Gerät abgeschaltet. Benutzung auf eigene Gefahr.
- Leistung und Auto-TDP brauchen die Hintergrunddienste von MSI Center M.
- Lüfter, Ladegrenze, FPS-Messung und die Reparatur des MSI-Dienstes laufen über kleine Hilfsaufgaben mit Adminrechten. Der Launcher selbst und die Spiele laufen ohne.
- Beim Start übernimmt der Launcher die Claw-Taste (`msi-mcm:`-Links).
- Es sind keine Spiele, ROMs, BIOS-Dateien oder Schlüssel enthalten.
- Der Launcher fragt im Internet nur Cover und Spielinfos (Steam, libretro, mit eigenem Schlüssel SteamGridDB), Emulator-Downloads und eigene Updates ab.

## Ist das sicher?

- Der [Quellcode](https://github.com/Pyresoul/claw-launcher) ist öffentlich.
- Ab 0.1.7 baut GitHub die Installer aus diesem Code, kein privater PC. Download prüfen: `gh attestation verify ClawLauncher_X.Y.Z_x64-setup.exe --repo Pyresoul/claw-launcher`
- [VirusTotal-Ergebnis für 0.1.7](https://www.virustotal.com/gui/file/7dbb5f89570150133e78b59c7551a4a86bc55737e7b54143e7476609f4fe524e): 3 von 69 Scannern schlugen am 6. Dezember 2026 an (CrowdStrike, MaxSecure, SecureAge). Die Meldungen sind allgemein und nennen keine bekannte Schadsoftware, es sind also wahrscheinlich Fehlalarme, wie sie bei neuen, unsignierten Installern häufig sind. Microsoft, Kaspersky, BitDefender und ESET fanden nichts.
- Was mit Adminrechten läuft und warum, steht in der [README des Quellcodes](https://github.com/Pyresoul/claw-launcher#what-it-does-to-your-device).

Die Screenshots zeigen eine Beispiel-Bibliothek. Spielgrafiken und Marken gehören ihren jeweiligen Inhabern. Dies ist ein privates Projekt und hat keine Verbindung zu MSI, Valve oder anderen genannten Firmen.
