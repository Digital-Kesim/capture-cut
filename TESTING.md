# Testing Digital-Kesim Capture & Cut

**English** · [Deutsch](#deutsch)

Thank you for testing! This page is a short guide. You do not need to try everything – what you use anyway is the most useful test.

## Requirements

| System | Minimum |
|---|---|
| Windows | Windows 10 or 11, 64-bit, graphics with DirectX 12, Vulkan or OpenGL |
| macOS | macOS 10.15 or later, Apple chip or Intel (Metal graphics, roughly Macs from 2012 on) |
| Linux | 64-bit, X11 or Wayland, OpenGL (Mesa); FFmpeg for files other than DV |

For capturing: a FireWire port (newer Macs: Apple adapter Thunderbolt → FireWire) and a Canopus ADVC or a DV/HDV camcorder. On a Mac, capturing works only up to macOS 15 (Sequoia): Apple removed FireWire from macOS 26 on. Cutting and exporting files works without, also on newer systems.

DV plays smoothly on most computers from about 2012 on. HD and 4K files need much more power; on a very high screen resolution playback may stutter – a lower resolution helps.

## Install and first start

See *Download* and *First start* in the [README](README.md). In short: unpack, start; the first start asks once whether you trust the program, because it is not signed.

## What to try

1. **Start:** Does the window open, is the text readable?
2. **Capture** (if you have the hardware): connect the ADVC or camera, see the picture, record a few minutes, stop.
3. **Scenes:** let the program split a recording into scenes.
4. **Cut:** drag scenes or files onto the timeline, trim, play.
5. **Add files:** your own videos (phone, camera, old DV files).
6. **Export:** write a DV-AVI or an MP4 and play it in another player.
7. **Close and reopen:** is everything still there? Does undo still work?

Of special interest:
- Do you have an **ADVC-100 or ADVC-110**? Please tell us whether capturing works.
- Do you have **NTSC** equipment (America, Japan)? NTSC has only been checked with artificial data so far.

## When something goes wrong

1. In the program: **Settings → Create fault report …**, describe *what you did, what you expected, what happened instead*, click *Write report*. A text file opens – you see exactly what is in it; nothing is sent by itself. Your home folder appears only as `~`.
2. Send the file by e-mail to **support@digital-kesim.com** (private), or on GitHub: **Issues → New issue → Fault report**, attach the file (public – leave out names, places and pictures of people).

After a **crash**, start the program again and create the report then, with the tick *Include the log of the run before*.

Where the logs and reports are (the activity tile also has *Open log*):

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Digital-Kesim\Capture & Cut` |
| macOS | `~/Library/Application Support/Digital-Kesim/Capture & Cut` |
| Linux | `~/.config/Digital-Kesim/Capture & Cut` |

Logs: `advc-gui.log` (this run), `advc-gui.1.log` … `.5.log` (the runs before). Fault reports: subfolder `reports`.

**Window does not appear or text looks broken?** Start with simple graphics: Linux – right-click the menu entry → *Start with simple graphics*; all systems – start with `--safe-graphics`. Then change it permanently under *Settings → Graphics*.

Wishes and ideas are welcome as issues too.

---

## Deutsch

Danke fürs Testen! Diese Seite ist eine kurze Anleitung. Du musst nicht alles ausprobieren – was du sowieso machst, ist der nützlichste Test.

### Voraussetzungen

| System | Mindestens |
|---|---|
| Windows | Windows 10 oder 11, 64 Bit, Grafik mit DirectX 12, Vulkan oder OpenGL |
| macOS | macOS 10.15 oder neuer, Apple-Chip oder Intel (Metal-Grafik, etwa Macs ab 2012) |
| Linux | 64 Bit, X11 oder Wayland, OpenGL (Mesa); FFmpeg für Dateien außer DV |

Zum Einspielen: ein FireWire-Anschluss (neuere Macs: Apple-Adapter Thunderbolt → FireWire) und ein Canopus ADVC oder ein DV-/HDV-Camcorder. Am Mac geht das Einspielen nur bis macOS 15 (Sequoia): Ab macOS 26 hat Apple FireWire entfernt. Schneiden und Ausgeben von Dateien geht auch ohne, auch auf neueren Systemen.

DV läuft auf den meisten Rechnern ab etwa 2012 flüssig. HD- und 4K-Dateien brauchen deutlich mehr Leistung; bei sehr hoher Bildschirmauflösung kann die Wiedergabe ruckeln – eine kleinere Auflösung hilft.

### Installieren und erster Start

Siehe „Herunterladen“ und „Erster Start“ in der [README](README.md#deutsch). Kurz: entpacken, starten; beim ersten Start fragt das System einmal, ob du dem Programm vertraust, weil es nicht signiert ist.

### Was ausprobieren

1. **Start:** Öffnet sich das Fenster, ist die Schrift lesbar?
2. **Einspielen** (wenn die Geräte da sind): ADVC oder Kamera anschließen, Bild sehen, ein paar Minuten aufnehmen, anhalten.
3. **Szenen:** eine Aufnahme vom Programm in Szenen trennen lassen.
4. **Schneiden:** Szenen oder Dateien auf die Zeitleiste ziehen, kürzen, abspielen.
5. **Dateien hinzufügen:** eigene Videos (Handy, Kamera, alte DV-Dateien).
6. **Ausgeben:** ein DV-AVI oder MP4 schreiben und in einem anderen Player abspielen.
7. **Schließen und wieder öffnen:** Ist alles noch da? Geht Rückgängig noch?

Besonders interessant:
- Hast du einen **ADVC-100 oder ADVC-110**? Bitte melden, ob das Einspielen geht.
- Hast du **NTSC**-Geräte (Amerika, Japan)? NTSC ist bisher nur mit künstlichen Daten geprüft.

### Wenn etwas schiefgeht

1. Im Programm: **Einstellungen → Fehlerbericht erstellen …**, beschreiben, *was du getan hast, was du erwartet hast, was stattdessen passiert ist*, „Bericht schreiben“ klicken. Eine Textdatei öffnet sich – du siehst genau, was drinsteht; nichts wird von selbst verschickt. Dein Benutzerordner erscheint nur als `~`.
2. Die Datei per E-Mail an **support@digital-kesim.com** schicken (privat), oder auf GitHub: **Issues → New issue → Fault report**, die Datei anhängen (öffentlich – Namen, Orte und Bilder von Personen weglassen).

Nach einem **Absturz** das Programm neu starten und dann den Bericht schreiben, mit dem Haken „Protokoll des vorigen Laufs mitnehmen“.

Wo Protokolle und Berichte liegen (in der Kachel „Tätigkeit“ gibt es auch „Protokoll öffnen“): Tabelle oben unter „When something goes wrong“ – Windows `%APPDATA%\Digital-Kesim\Capture & Cut`, macOS `~/Library/Application Support/Digital-Kesim/Capture & Cut`, Linux `~/.config/Digital-Kesim/Capture & Cut`. Protokolle: `advc-gui.log` (dieser Lauf), `advc-gui.1.log` … `.5.log` (die Läufe davor). Fehlerberichte: Unterordner `reports`.

**Fenster erscheint nicht oder Schrift kaputt?** Mit einfacher Grafik starten: Linux – Rechtsklick auf den Eintrag im Startmenü → „Mit einfacher Grafik starten“; alle Systeme – mit `--safe-graphics` starten. Danach unter *Einstellungen → Grafik* dauerhaft umstellen.

Wünsche und Ideen sind als Issue ebenfalls willkommen.
