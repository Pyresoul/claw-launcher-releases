[English](README.md) | **Deutsch**

# Claw Launcher

Vollbild-Launcher für den **MSI Claw 8 AI+** unter Windows 11. Alle Spiele an einem Ort, komplett mit dem Controller bedienbar, dazu Leistung, Lüfter und FPS direkt im Spiel.

### [⬇ Neueste Version herunterladen](https://github.com/Pyresoul/claw-launcher-releases/releases/latest)

[![Trailer](images/trailer.jpg)](https://cdn.jsdelivr.net/gh/Pyresoul/claw-launcher-releases@main/trailer.mp4)

*Trailer, 45 Sekunden, mit Ton. RomM-Server, Xbox-Modus und Nintendo 64 kommen mit der nächsten Version und sind im Video nachgestellt.*

![Start](images/start.jpg)

## Funktionen

**Bibliothek**
- Spiele aus Steam, Epic, GOG, EA, Battle.net und Ubisoft, dazu eigene Einträge und Retro-Spiele mit einem Tab pro Konsole
- Startseite zum Weiterspielen, Trailer auf der Spielseite, Zufallsvorschlag aus nie gestarteten Spielen
- Steam-Erfolge ohne Anmeldung, RetroAchievements mit deinem Konto
- Steam-Spiele installieren und löschen, laufende Downloads sehen
- Eigene Sammlungen, Favoriten, Spielzeit-Statistik
- Aktuelle Cover in hoher Auflösung; andere von SteamGridDB (kostenloser Schlüssel) oder aus eigenen Bildern wählen
- Emulatoren installieren, aktualisieren und starten; ihre Spielstände werden automatisch gesichert

**Im Spiel: das Schnellmenü**
- Leistung von 8 bis 30 W, getrennt für Akku und Netzteil, FPS-Limit, Bildwiederholrate und Lüfterstufe, pro Spiel gespeichert
- Auto-TDP: regelt die Watt so, dass das Spiel seine Ziel-FPS gerade erreicht
- Akku-Ziel: „noch 3 Stunden“, der Launcher regelt Leistung und FPS
- Helligkeit, Lautstärke, WLAN und Bluetooth, hängende Spiele beenden
- Auf Wunsch auf der rechten MSI-Taste

**Spiel einfrieren:** Wechsle in die Bibliothek, und das Spiel bleibt genau dort stehen, ohne CPU oder GPU zu nutzen. Nie mit Anti-Cheat, bei Online-Spielen von Haus aus aus.

**Außerdem**
- Overlay mit FPS, CPU-Temperatur und Verbrauch
- Screenshots und Clips per Tastenkombination
- Ladegrenze (60 oder 80 %) und Akku-Zustand
- Sechs Farbthemen, eigener Hintergrund, Stick-Licht in der Farbe des Spiels
- Spielprofile von anderen Claw-Besitzern
- Deutsch und Englisch

| Bibliothek | Spielseite |
|---|---|
| ![Bibliothek](images/library.jpg) | ![Spielseite](images/game-page.jpg) |
| **Schnellmenü** | **Erfolge** |
| ![Schnellmenü](images/quick-menu.jpg) | ![Erfolge](images/achievements.jpg) |

## Installation

1. [Neueste Version](https://github.com/Pyresoul/claw-launcher-releases/releases/latest) herunterladen: die Datei `ClawLauncher_…_x64-setup.exe`.
2. Installer starten und die Windows-Abfrage bestätigen. Der Installer hat kein Microsoft-Zertifikat, deshalb kann Windows vor einer unbekannten App warnen.
3. Claw Launcher starten. Er startet danach mit Windows; das lässt sich in den Einstellungen abschalten.

Neue Versionen meldet der Launcher selbst. Die Menü-Taste öffnet die Einstellungen, dort installierst du sie.

**Bitte nur 0.1.5 oder neuer verwenden.** Ältere Versionen haben eine Sicherheitslücke, über die andere Programme auf dem Gerät Adminrechte bekommen können.

## Steuerung

| Taste | Funktion |
|---|---|
| Claw-Taste | Im Spiel Schnellmenü, sonst Bibliothek. Liegt das Schnellmenü auf der rechten Taste: wechselt zwischen Spiel und Bibliothek |
| Rechte MSI-Taste | MSI-Menü oder Claw-Schnellmenü (in den Einstellungen wählbar) |
| View + Menü (1 s halten) | Im Spiel Schnellmenü, sonst Bibliothek |
| View + Y / View + X | Screenshot / Clip der letzten 30 Sekunden (Hintergrundaufnahme in den Einstellungen einschalten) |
| LB / RB | Tab wechseln; RB auf der Spielseite: Erfolge |
| A / B | Auswählen / zurück |
| Y | Suchen; auf der Spielseite: Favorit |
| X | Leistung (auf der Spielseite) |
| Menü | Einstellungen; auf der Spielseite: Cover, Sammlungen, Einfrieren, Deinstallieren |

Die ganze Liste steht im Launcher unter Einstellungen → Tastenkürzel.

## Gut zu wissen

- **Getestet nur auf einem MSI Claw 8 AI+.** Der Launcher ändert Lüfterkurve, Leistungsgrenze und Ladegrenze des Geräts. Ab 0.1.7 sind diese Funktionen auf jedem anderen Gerät abgeschaltet. Benutzung auf eigene Gefahr.
- Leistung und Auto-TDP brauchen die Hintergrunddienste von MSI Center M.
- Lüfter, Ladegrenze, FPS-Messung, die rechte MSI-Taste und die Reparatur des MSI-Dienstes laufen über kleine Hilfsaufgaben mit Adminrechten. Der Launcher selbst und die Spiele laufen ohne.
- Beim Start übernimmt der Launcher die Claw-Taste (`msi-mcm:`-Links).
- Es sind keine Spiele, ROMs, BIOS-Dateien oder Schlüssel enthalten.
- Der Launcher geht ins Internet für Cover, Trailer und Spielinfos (Steam, libretro, mit eigenem Schlüssel SteamGridDB), mittlere Spielzeiten (SteamSpy), RetroAchievements mit verbundenem Konto, geteilte Profile (GitHub), Emulator-Downloads und eigene Updates. Keine Telemetrie.

## Ist das sicher?

- Der [Quellcode](https://github.com/Pyresoul/claw-launcher) ist öffentlich.
- Ab 0.1.7 baut GitHub die Installer aus diesem Code, kein privater PC. Download prüfen: `gh attestation verify ClawLauncher_X.Y.Z_x64-setup.exe --repo Pyresoul/claw-launcher`
- [VirusTotal-Ergebnis für 0.1.8](https://www.virustotal.com/gui/file/3106180c648965ddf27ebe5ab3b9160d505731d50327a4643f27b68d59a68f2c): 3 von 69 Scannern schlugen am 7. Dezember 2026 an (CrowdStrike, MaxSecure, SecureAge). Die Meldungen sind allgemein und nennen keine bekannte Schadsoftware, es sind also wahrscheinlich Fehlalarme, wie sie bei neuen, unsignierten Installern häufig sind. Microsoft, Kaspersky, BitDefender und ESET fanden nichts.
- Was mit Adminrechten läuft und warum, steht in der [README des Quellcodes](https://github.com/Pyresoul/claw-launcher#what-it-does-to-your-device).

Die Screenshots sind auf einem MSI Claw 8 AI+ entstanden, mit englischer Oberfläche. Spielgrafiken und Marken gehören ihren jeweiligen Inhabern. Dies ist ein privates Projekt und hat keine Verbindung zu MSI, Valve oder anderen genannten Firmen.
