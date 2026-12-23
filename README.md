# VoxMed – Diktier-App für Ärztinnen und Ärzte

**Deutsch** · [English](README.en.md)

Android-App zum Diktieren von Arztbriefen und Befunden: aufnehmen, bearbeiten und nachweisbar an die Schreibkraft
senden. Auf Wunsch wandelt sie das Diktat **direkt auf dem Telefon** in Text um. Keine Cloud, keine Analyse-Dienste,
keine Werbung.

**[⬇ VoxMed herunterladen (APK)](https://github.com/pcipci/voxmed-releases/releases/download/neueste/VoxMed.apk)**
· **[Bedienungsanleitung](ANLEITUNG.md)** · [Anleitung für Windows](ANLEITUNG-PC.md)

| Einfache Ansicht | Profi-Ansicht | Text prüfen | Übersicht |
| :---: | :---: | :---: | :---: |
| <img src="bilder/de/einfach.png" width="200" alt="Einfache Ansicht mit großem Aufnahmeknopf"> | <img src="bilder/de/profi.png" width="200" alt="Profi-Ansicht mit Wellenform"> | <img src="bilder/de/text.png" width="200" alt="Erkannter Text zum Prüfen"> | <img src="bilder/de/uebersicht.png" width="200" alt="Übersicht mit Kacheln und Diagramm"> |

<sub>Alle Namen und Daten in den Bildern sind erfunden.</sub>

## Installieren

1. Den Link oben **auf dem Telefon** öffnen und die Datei `VoxMed.apk` laden.
2. Die geladene Datei antippen. Android fragt einmalig, ob Apps aus dieser Quelle installiert werden dürfen: erlauben.
3. *Installieren* antippen und VoxMed öffnen. Die Karte „Erste Schritte“ führt durch die Einrichtung.

**Voraussetzungen:** Android 8.0 oder neuer. Die Texterkennung braucht ein Telefon mit 64-Bit-Prozessor und je nach
Sprachmodell etwa 80 bis 900 MB freien Speicher.

Die App gibt es auf Deutsch und Englisch. Sie richtet sich nach der Sprache des Telefons, umstellen geht in den Einstellungen.

## Aktualisieren

Die App sieht selbst nach, ob es eine neue Version gibt, und meldet sie auf der Startseite. *Jetzt aktualisieren* lädt sie,
die Installation bestätigen Sie selbst. Alle Diktate bleiben erhalten. Von Hand geht es unter
*Einstellungen → Sicherheit & Info → Nach Updates suchen*.

## Was die App kann

- **Diktieren** mit einem großen Knopf oder in der Profi-Ansicht mit Wellenform, Einfügen, Überschreiben, Schneiden und Merkern
- **Senden** an den Praxis-Server (SFTP, FTPS, FTP, WebDAV) oder per E-Mail, mit Warteschlange und automatischer Wiederholung
- **Texterkennung auf dem Gerät**, Deutsch und Englisch, mit eigener Wortliste und Fachgebieten (in Erprobung)
- **Text prüfen** mit Wörterbüchern und Vorschlägen, Versand als Word-Datei mit Kennwort
- **Bausteine und Sprachbefehle**: „Bitte Baustein Epilepsie einbauen“, „Neuer Absatz“, frei einstellbar (Sprachbefehle ab der nächsten Version)
- **Am PC weiterarbeiten** mit VoxMed für Windows, im eigenen WLAN abgeglichen (in Erprobung, noch nicht zum Herunterladen)
- **Zweites Telefon** für die Texterkennung und **Übergabe** an Kolleginnen und Kollegen
- **Übersicht, Verlauf und Protokoll**: was wurde wann gesendet und zugestellt

## Datenschutz in Kürze

- Aufnahmen, Angaben und Zugangsdaten liegen verschlüsselt auf dem Telefon (AES-256).
- Übertragen wird nur an Ziele und Geräte, die Sie selbst einrichten.
- Aus diesem Repo lädt die App nur Updates, Sprachmodelle und Wörterbücher. Diktate oder Patientendaten werden dabei nicht gesendet.

Mehr dazu in der [Anleitung](ANLEITUNG.md#sicherheit-und-datenschutz).

## Was in diesem Repo liegt

Hier liegen nur die fertige App und was sie zum Laden braucht, nicht der Quellcode:
[neueste Version](https://github.com/pcipci/voxmed-releases/releases/tag/neueste) ·
[Sprachmodelle](https://github.com/pcipci/voxmed-releases/releases/tag/modelle) ·
[Wörterbücher](https://github.com/pcipci/voxmed-releases/releases/tag/woerterbuecher).
Lizenzen der verwendeten Bibliotheken: in der App unter *Einstellungen → Sicherheit & Info → Über die App*.
