<p align="center"><img src="bilder/symbol.png" width="128" alt="Symbol der App"></p>
<h1 align="center">Fax für FRITZ!Box</h1>
<p align="center">Faxe vom Mac, Windows-PC oder Android-Handy verschicken, direkt über die eigene FRITZ!Box.<br>Ohne Faxdienst, ohne Anmeldung bei einem Anbieter, ohne Cloud.</p>

<p align="center"><a href="https://github.com/xheen908/Fritz-Box-Fax/releases"><b>Download für Mac, Windows und Android</b></a></p>

![Hauptfenster mit zwei Dateien und der Vorschau aller Seiten](bilder/hauptfenster.png)

![Hauptfenster unter Windows](bilder/windows.png)

<p align="center"><img src="bilder/android.png" width="560" alt="Android-App: Dateien mit Vorschau und der Sendebericht"></p>

## Was die App kann

- **Mehrere PDFs und Fotos in einem Fax.** Dateien ins Fenster ziehen oder am Handy auswählen und mit der Kamera aufnehmen, die App setzt sie in die richtige Reihenfolge.
- **Vorschau aller Seiten**, genau so, wie sie beim Empfänger ankommen. Einzelne Seiten lassen sich abwählen.
- **Empfänger von Hand oder aus den eigenen Kontakten.** Am Mac und am Handy auch aus der Kontakte-App, am Mac mit Hinweis bei Nummern, die nicht als Fax eingetragen sind.
- **Alle Rufnummern der FRITZ!Box** stehen als Absender zur Auswahl.
- **Sendebericht als PDF** nach jedem Fax, mit Uhrzeit, Ergebnis und allen gesendeten Seiten.
- **Aus jedem Programm faxen (nur Mac):** Drucken > PDF > „Fax für FRITZ!Box“ (in den Einstellungen einschalten).
- **Schutz vor Versehen:** Rückfrage vor dem Senden, Warnung bei doppelten Faxen und fast schwarzen Seiten. Auslands- und teure Sondernummern sind gesperrt.

## Voraussetzungen

- Mac mit macOS 14 oder neuer (Apple Silicon oder Intel) oder PC mit Windows 10 (Version 2004) oder neuer (64 Bit, x64 oder ARM) oder Handy bzw. Tablet mit Android 9 oder neuer
- FRITZ!Box mit eingerichteter Faxfunktion (*Telefonie > Fax*), im selben Netz wie das Gerät (am Handy: im WLAN der FRITZ!Box)
- Das Passwort der FRITZ!Box

**Beta:** Entwickelt und geprüft wurde die App an einer FRITZ!Box 7412 mit FRITZ!OS 6.88. Andere Modelle und Versionen sind noch nicht getestet. Die Fassungen für Windows und Android wurden bisher nur an einer nachgebauten FRITZ!Box durchgespielt, die für Android nur im Emulator. Bitte zuerst ein unwichtiges Fax schicken. Rückmeldungen gern unter [Issues](https://github.com/xheen908/Fritz-Box-Fax/issues).

## Installation auf dem Mac

1. DMG unter [Releases](https://github.com/xheen908/Fritz-Box-Fax/releases) herunterladen und öffnen.
2. „Fax für FRITZ!Box“ auf den Ordner „Applications“ (Programme) ziehen.
3. Die App öffnen. macOS meldet beim ersten Mal, dass es die App nicht überprüfen kann, denn sie ist noch nicht bei Apple beglaubigt.
4. *Systemeinstellungen > Datenschutz & Sicherheit* öffnen, nach unten scrollen und auf **Dennoch öffnen** klicken. Das ist nur einmal nötig.

Wer sichergehen will, vergleicht vorher die Prüfsumme mit der Angabe beim Release:

```bash
shasum -a 256 ~/Downloads/Fax-fuer-FRITZBox-*.dmg
```

## Installation unter Windows

1. `Fax-fuer-FRITZBox-…-Setup.exe` unter [Releases](https://github.com/xheen908/Fritz-Box-Fax/releases) herunterladen und öffnen.
2. Windows zeigt „Der Computer wurde durch Windows geschützt“, denn das Programm ist noch nicht digital signiert. Auf **Weitere Informationen** und dann auf **Trotzdem ausführen** klicken.
3. Dem Installer folgen. Administratorrechte sind nicht nötig. Danach steht die App im Startmenü und auf dem Desktop.

Prüfsumme in der PowerShell anzeigen:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Fax-fuer-FRITZBox-1.7-Setup.exe"
```

## Installation unter Android

1. `Fax-fuer-FRITZBox-….apk` unter [Releases](https://github.com/xheen908/Fritz-Box-Fax/releases) auf das Handy laden und öffnen.
2. Android fragt, ob der Browser Apps installieren darf, denn die App kommt nicht aus dem Play Store. Erlauben und auf **Installieren** tippen. Die Erlaubnis lässt sich danach wieder ausschalten.
3. Falls Play Protect warnt, dass es die App nicht kennt: **Weitere Details** und dann **Trotzdem installieren**.

Die APK ist signiert. Der SHA-256-Fingerabdruck des Zertifikats lautet:

```
8ecdcdb71a324f1bea67f61c760417830e0aa77c5d1f7378219d04a50fca7e3c
```

## Einrichtung

Beim ersten Start führt ein Assistent durch die Einrichtung: FRITZ!Box suchen, anmelden, Absender festlegen.

## Bestätigung am Gerät

Die FRITZ!Box kann vor jedem Fax eine Bestätigung verlangen, zum Beispiel einen Tastendruck am Gerät. Das ist ein Schutz der FRITZ!Box gegen Missbrauch. Die App zeigt an, was zu tun ist, und wartet darauf.

## Datenschutz

- Die App spricht nur mit der FRITZ!Box im eigenen Netz. Adressen im Internet lehnt sie ab.
- Keine Werbung, keine Statistik, kein Konto.
- Das Passwort wird nur auf Wunsch gespeichert, und zwar im Schlüsselbund des Macs, unter Windows verschlüsselt für das eigene Benutzerkonto und unter Android verschlüsselt im geschützten Speicher der App.
- Kontakte bleiben auf dem Gerät. Die Kontakte-App wird nur gelesen.
- Protokoll und Sendeberichte liegen am Mac in `~/Library/Application Support/Fax`, unter Windows in `%LOCALAPPDATA%\Fax fuer FRITZBox`, unter Android im Speicher der App. Die Sendeberichte enthalten die gesendeten Seiten.

## Deinstallieren

**Mac:** Die App in den Papierkorb legen. Wer auch Protokoll, Sendeberichte und Einstellungen löschen will, entfernt den Ordner `~/Library/Application Support/Fax`.

**Windows:** *Einstellungen > Apps > Installierte Apps*. Auf Wunsch werden dabei auch Protokoll, Sendeberichte, Kontakte und das gespeicherte Passwort gelöscht.

**Android:** Die App wie gewohnt deinstallieren. Protokoll, Sendeberichte und Passwort werden dabei mit gelöscht, außer sie wurden selbst in einem Ordner gespeichert.

## Hinweis

Dies ist ein unabhängiges Projekt. Es stammt nicht vom Hersteller der FRITZ!Box und wird von ihm weder unterstützt noch geprüft. FRITZ!, FRITZ!Box und FRITZ!OS sind Marken ihres Inhabers und werden hier nur genannt, um zu beschreiben, womit die App funktioniert.

Dieses Repository enthält die fertige App, nicht den Quellcode.
