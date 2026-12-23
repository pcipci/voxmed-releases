# VoxMed für Windows – Anleitung

**Deutsch** · [English](MANUAL-PC.md)

[Zurück zur Startseite](README.md) · [Anleitung für das Telefon](ANLEITUNG.md)

> **In Erprobung.** Das Installationspaket für Windows liegt noch nicht zum Herunterladen bereit.

Am PC bearbeiten Sie Diktate vom Telefon weiter oder diktieren direkt mit einem Mikrofon. Der Text entsteht auf dem PC,
ohne Cloud. Das Telefon arbeitet auch ohne PC wie gewohnt.

**Inhalt**

1. [Installieren und einrichten](#installieren-und-einrichten)
2. [Telefon verbinden](#telefon-verbinden)
3. [Diktieren und schneiden](#diktieren-und-schneiden)
4. [Text erkennen, prüfen und korrigieren](#text-erkennen-prüfen-und-korrigieren)
5. [Bausteine und Sprachbefehle](#bausteine-und-sprachbefehle)
6. [Kopieren, Word und E-Mail](#kopieren-word-und-e-mail)
7. [Weitere PCs und vorhandener Speicher](#weitere-pcs-und-vorhandener-speicher)
8. [Übersicht und Papierkorb](#übersicht-und-papierkorb)
9. [Tasten und Fußpedal](#tasten-und-fußpedal)
10. [Sicherheit und Sperre](#sicherheit-und-sperre)
11. [VoxMed vom PC entfernen](#voxmed-vom-pc-entfernen)
12. [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)

## Installieren und einrichten

1. `VoxMed-Setup.exe` öffnen. Das Paket ist nicht signiert, deshalb warnt Windows: *Weitere Informationen → Trotzdem ausführen*.
2. VoxMed öffnen und auf *Modell aussuchen* klicken. Ein Sprachmodell wird einmal geladen, danach läuft die Erkennung ohne Internet.
3. Unter *Einstellungen → Profil, Word, E-Mail* Name und Praxis eintragen und das Mikrofon wählen.

## Telefon verbinden

1. PC und Telefon ins selbe WLAN bringen.
2. Am PC: *Einstellungen → Geräte und Speicher → QR-Code anzeigen*. Fragt Windows, ob VoxMed im privaten Netzwerk erreichbar
   sein darf, bitte zulassen.
3. Am Telefon: *Einstellungen → Mit PC verbinden → QR-Code scannen*.

Der Code gilt 15 Minuten und für ein Telefon. Danach gleichen sich Diktate, Angaben, Texte, Korrekturen, Wörter, Bausteine und
Sprachbefehle in beide Richtungen ab. Ist der PC aus, holt das Telefon alles nach, sobald beide wieder im selben WLAN sind.

**Ist alles angekommen?** Der PC zeigt unten links den Stand, an jedem Diktat und unter *Verbundene Geräte* steht er je Gerät. Am
Telefon steht ein kleines PC-Zeichen in der Liste.

**Telefon als Mikrofon:** Sprechen Sie am Telefon, erscheint der Text währenddessen am PC. Das braucht am PC ein Parakeet-Modell und
lässt sich unter *Spracherkennung → Beim Sprechen mitlesen* ausschalten.

## Diktieren und schneiden

- **Neu diktieren** oder **F4** startet und beendet die Aufnahme. *Leer* legt ein Diktat an, um erst die Angaben einzutragen.
- **Aufnahmeart:** *Anhängen*, *Einfügen* an der aktuellen Stelle oder *Überschreiben*.
- **Schneiden:** in der Wellenform mit der Maus einen Bereich ziehen und *Ausschneiden* wählen. *Rückgängig* geht bis zu zehn Schritte zurück.
- **Merker** halten eine Stelle fest (F10).
- Stürzt der PC während der Aufnahme ab, trägt VoxMed das Gesprochene beim nächsten Start nach.

## Text erkennen, prüfen und korrigieren

Neue Aufnahmen werden im Hintergrund von selbst zu Text. Das lässt sich unter *Einstellungen → Spracherkennung* ausschalten.
**Erkannter Text kann Fehler enthalten, auch bei Medikamenten, Dosierungen und Verneinungen. Lesen Sie ihn gegen die Aufnahme.**

- **Ein Klick auf einen Satz** spielt ihn ab.
- **Ein Klick auf ein farbiges Wort** oder ein Doppelklick auf jedes andere öffnet die Karte mit Vorschlägen.
- **Prüfen** (F3) geht zur nächsten unsicheren Stelle. Dafür unter *Spracherkennung* einmal das Wörterbuch laden.
- **Satz ändern** (F2) öffnet den Satz zum Tippen.
- Nach einer Korrektur bietet VoxMed an, die Schreibweise für künftige Diktate zu merken.

Ein anderes Modell ergibt eine weitere Fassung. Zwischen den Fassungen wechseln Sie über den Modellnamen, dort stehen auch die
*Details der Erkennung*.

## Bausteine und Sprachbefehle

Beides gilt für PC und Telefon gemeinsam und wird in den Einstellungen gepflegt. Bausteine lassen sich am PC auch aus Word-Dateien
übernehmen. Wie Sie sie beim Diktieren verwenden, steht in der Telefon-Anleitung:
[Bausteine](ANLEITUNG.md#bausteine), [Sprachbefehle](ANLEITUNG.md#sprachbefehle).

## Kopieren, Word und E-Mail

- **Text kopieren** legt den fertigen Text in die Zwischenablage, zum Beispiel für das Praxisprogramm.
- **Word** speichert den Brief und öffnet ihn. Unter *Profil, Word, E-Mail* hinterlegen Sie eine eigene Vorlage mit Platzhaltern wie
  «Patient» und «Text».
- **E-Mail** verschickt die Word-Datei, geschützt mit einem Kennwort (mindestens 6 Zeichen). Teilen Sie es auf einem anderen Weg mit.

Für die E-Mail gibt es zwei Wege:

| | E-Mail-Programm (voreingestellt) | Direkt aus VoxMed (SMTP) |
| --- | --- | --- |
| Einrichtung | keine | Adresse und Passwort des E-Mail-Kontos, bei Gmail und Outlook ein App-Passwort |
| Senden | dort von Hand | sofort aus VoxMed |
| Kopie auf dem PC | im E-Mail-Programm | keine; manche Anbieter legen selbst eine unter „Gesendet“ ab |

Mit *Test-Mail an mich* prüfen Sie die Angaben. Manche Programme, etwa das neue Outlook, nehmen Anhänge nicht direkt an. Dann öffnet sich
eine leere E-Mail und daneben der Ordner, aus dem Sie die Datei hineinziehen.

## Weitere PCs und vorhandener Speicher

**Weiterer PC:** Am ersten PC unter *Geräte und Speicher → Weiterer PC* auf *Code anzeigen* klicken, am zweiten auf *Code eingeben*. Beide
müssen im selben Netz sein. Danach haben beide denselben Stand, und jeder arbeitet auch allein weiter.

**NAS oder Nextcloud:** Nur nötig, wenn sich PC und Telefon nicht im selben WLAN treffen. Abgelegt wird alles verschlüsselt, auf dem
Speicher ist nichts lesbar.

## Übersicht und Papierkorb

Die **Übersicht** (Diagramm unten links) zeigt Zahl, Minuten und Stand der Diktate, den Speicherplatz und das Tempo der Erkennung. Im
**Verlauf** suchen Sie nach Patient, Nummer oder einem Wort im Text und sehen die Schritte jedes Diktats.

**Löschen wirkt auf allen Geräten:** Was in den Papierkorb kommt, zurückgeholt oder endgültig gelöscht wird, ändert sich auch auf den
verbundenen Geräten. Nach 30 Tagen leert sich der Papierkorb von selbst. Geben Sie dagegen am Telefon nur Speicherplatz frei, bleibt die
Aufnahme am PC.

## Tasten und Fußpedal

| Taste | Wirkung |
| --- | --- |
| F9 | Abspielen / Pause |
| F7 · Umschalt + F7 | 3 Sekunden zurück · voriger Satz |
| F8 | Nächster Satz |
| F3 · Umschalt + F3 | Nächste · vorige Prüfstelle |
| F2 | Satz ändern |
| F4 | Aufnahme starten / beenden |
| F10 | Merker setzen / entfernen |
| Strg + N | Neues Diktat |
| Strg + L | Sperren (wenn eingerichtet) |
| Strg + Umschalt + C | Text kopieren |
| Strg + Umschalt + W | Word-Datei |
| Esc | Karte oder Bearbeitung schließen |

**Fußpedal (freiwillig):** Unter *Einstellungen → Fußpedal* legen Sie fest, welche Taste abspielt, zurück- oder vorspringt, aufnimmt oder
einen Merker setzt. Das Pedal muss sich wie eine Tastatur melden. Geeignet sind F1 bis F24, Pause oder eine Taste zusammen mit Strg oder Alt.
Es wirkt, solange VoxMed im Vordergrund ist.

## Sicherheit und Sperre

- Aufnahmen, Texte und Zugangsdaten liegen verschlüsselt auf dem PC und gehören zu Ihrem Windows-Konto. Schützen Sie es mit einem Kennwort.
- Die Verbindung zum Telefon ist verschlüsselt. Jedes Gerät hat eigene Zugangsdaten.
- Ins Internet geht VoxMed nur, um Sprachmodelle und Listen zu laden, und für das, was Sie selbst einrichten.

**Sperre (freiwillig):** Unter *Einstellungen → Sperre* legen Sie ein eigenes Kennwort fest. VoxMed verdeckt dann alles nach 5, 15 oder
30 Minuten Pause und nach jedem Start. Abgleich und eine laufende Aufnahme gehen weiter. **Schreiben Sie den Notfallcode auf**, er wird
nur einmal gezeigt. Ohne Kennwort und Notfallcode bleibt VoxMed auf diesem PC verdeckt. Die Sperre schützt vor neugierigen Blicken,
sie ersetzt nicht das Kennwort von Windows.

## VoxMed vom PC entfernen

Benutzen Sie *Einstellungen → VoxMed entfernen*. VoxMed meldet den PC bei den Geräten ab, warnt vor Diktaten, die nur hier liegen, und
löscht auf Wunsch alle Daten. Die Diktate auf den Telefonen bleiben erhalten.

Entfernen Sie VoxMed nur über Windows, bleiben die Diktate verschlüsselt auf dem PC. Nach einer neuen Installation unter demselben
Windows-Konto sind sie wieder da.

## Wenn etwas nicht klappt

| Problem | Abhilfe |
| --- | --- |
| Telefon findet den PC nicht | Beide im selben WLAN? Läuft VoxMed am PC? In der Windows-Firewall muss VoxMed im privaten Netzwerk erlaubt sein. Gast-WLANs trennen Geräte oft voneinander. |
| Kein Mikrofon gefunden | Windows-Einstellungen, *Datenschutz → Mikrofon*: Zugriff für Desktop-Apps erlauben. |
| Kein Text beim Mitlesen | Unter *Spracherkennung* ein Parakeet-Modell laden. |
| Test-Mail wird abgelehnt | Viele Anbieter verlangen für andere Programme ein eigenes App-Passwort. |
| Fußpedal reagiert nicht | Im Programm des Pedals eine Taste zuweisen, zum Beispiel F13, und sie in VoxMed festlegen. |
