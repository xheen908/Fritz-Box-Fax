<p align="center"><img src="bilder/symbol.png" width="128" alt="Symbol der App"></p>
<h1 align="center">Fax für FRITZ!Box</h1>
<p align="center">Faxe vom Mac verschicken, direkt über die eigene FRITZ!Box.<br>Ohne Faxdienst, ohne Anmeldung bei einem Anbieter, ohne Cloud.</p>

<p align="center"><a href="https://github.com/xheen908/Fritz-Box-Fax/releases"><b>Download (DMG)</b></a></p>

![Hauptfenster mit zwei Dateien und der Vorschau aller Seiten](bilder/hauptfenster.png)

## Was die App kann

- **Mehrere PDFs und Fotos in einem Fax.** Dateien ins Fenster ziehen, die App setzt sie in die richtige Reihenfolge.
- **Vorschau aller Seiten**, genau so, wie sie beim Empfänger ankommen. Einzelne Seiten lassen sich abwählen.
- **Empfänger aus den Mac-Kontakten** oder von Hand. Bei Nummern, die nicht als Fax eingetragen sind, kommt ein Hinweis.
- **Alle Rufnummern der FRITZ!Box** stehen als Absender zur Auswahl.
- **Sendebericht als PDF** nach jedem Fax, mit Uhrzeit, Ergebnis und allen gesendeten Seiten.
- **Aus jedem Programm faxen:** Drucken > PDF > „Fax für FRITZ!Box“ (in den Einstellungen einschalten).
- **Schutz vor Versehen:** Rückfrage vor dem Senden, Warnung bei doppelten Faxen und fast schwarzen Seiten. Auslands- und teure Sondernummern sind gesperrt.

## Voraussetzungen

- Mac mit macOS 14 oder neuer, Apple Silicon oder Intel
- FRITZ!Box mit eingerichteter Faxfunktion (*Telefonie > Fax*), im selben Netz wie der Mac
- Das Passwort der FRITZ!Box

**Beta:** Entwickelt und geprüft wurde die App an einer FRITZ!Box 7412 mit FRITZ!OS 6.88. Andere Modelle und Versionen sind noch nicht getestet. Bitte zuerst ein unwichtiges Fax schicken. Rückmeldungen gern unter [Issues](https://github.com/xheen908/Fritz-Box-Fax/issues).

## Installation

1. DMG unter [Releases](https://github.com/xheen908/Fritz-Box-Fax/releases) herunterladen und öffnen.
2. „Fax für FRITZ!Box“ auf den Ordner „Applications“ (Programme) ziehen.
3. Die App öffnen. macOS meldet beim ersten Mal, dass es die App nicht überprüfen kann, denn sie ist noch nicht bei Apple beglaubigt.
4. *Systemeinstellungen > Datenschutz & Sicherheit* öffnen, nach unten scrollen und auf **Dennoch öffnen** klicken. Das ist nur einmal nötig.

Wer sichergehen will, vergleicht vorher die Prüfsumme mit der Angabe beim Release:

```bash
shasum -a 256 ~/Downloads/Fax-fuer-FRITZBox-*.dmg
```

Beim ersten Start führt ein Assistent durch die Einrichtung: FRITZ!Box suchen, anmelden, Absender festlegen.

## Bestätigung am Gerät

Die FRITZ!Box kann vor jedem Fax eine Bestätigung verlangen, zum Beispiel einen Tastendruck am Gerät. Das ist ein Schutz der FRITZ!Box gegen Missbrauch. Die App zeigt an, was zu tun ist, und wartet darauf.

## Datenschutz

- Die App spricht nur mit der FRITZ!Box im eigenen Netz. Adressen im Internet lehnt sie ab.
- Keine Werbung, keine Statistik, kein Konto.
- Das Passwort wird nur auf Wunsch gespeichert, und zwar im Schlüsselbund des Macs.
- Kontakte werden nur gelesen und bleiben auf dem Mac.
- Protokoll und Sendeberichte liegen in `~/Library/Application Support/Fax`. Die Sendeberichte enthalten die gesendeten Seiten.

## Deinstallieren

Die App in den Papierkorb legen. Wer auch Protokoll, Sendeberichte und Einstellungen löschen will, entfernt den Ordner `~/Library/Application Support/Fax`.

## Hinweis

Dies ist ein unabhängiges Projekt. Es stammt nicht vom Hersteller der FRITZ!Box und wird von ihm weder unterstützt noch geprüft. FRITZ!, FRITZ!Box und FRITZ!OS sind Marken ihres Inhabers und werden hier nur genannt, um zu beschreiben, womit die App funktioniert.

Dieses Repository enthält die fertige App, nicht den Quellcode.
