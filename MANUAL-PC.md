# VoxMed for Windows – manual

[Deutsch](ANLEITUNG-PC.md) · **English**

[Back to the start page](README.en.md) · [Manual for the phone](MANUAL.md)

> **Still being tested.** The Windows installer is not available for download yet. The Windows app is in German only, so this manual
> gives the German labels.

On the PC you continue working on dictations from the phone or dictate directly with a microphone. The text is created on the PC,
without a cloud. The phone keeps working without the PC as before.

**Contents**

1. [Install and set up](#install-and-set-up)
2. [Connect the phone](#connect-the-phone)
3. [Dictate and cut](#dictate-and-cut)
4. [Recognise, check and correct text](#recognise-check-and-correct-text)
5. [Text blocks and voice commands](#text-blocks-and-voice-commands)
6. [Copy, Word and email](#copy-word-and-email)
7. [More PCs and existing storage](#more-pcs-and-existing-storage)
8. [Overview and trash](#overview-and-trash)
9. [Keys and foot pedal](#keys-and-foot-pedal)
10. [Security and lock](#security-and-lock)
11. [Remove VoxMed from the PC](#remove-voxmed-from-the-pc)
12. [Troubleshooting](#troubleshooting)

## Install and set up

1. Open `VoxMed-Setup.exe`. The installer is not signed, so Windows shows a warning: *More info → Run anyway*.
2. Open VoxMed and click *Modell aussuchen* (choose a model). A speech model is downloaded once; after that, recognition works without
   internet.
3. Under *Einstellungen → Profil, Word, E-Mail* (settings → profile, Word, email) enter your name and practice and choose the microphone.

## Connect the phone

1. Put the PC and the phone on the same Wi-Fi.
2. On the PC: *Einstellungen → Geräte und Speicher → QR-Code anzeigen* (settings → devices and storage → show QR code). If Windows asks
   whether VoxMed may be reached on private networks, allow it.
3. On the phone: *Settings → Connect to PC → Scan QR code*.

The code is valid for 15 minutes and for one phone. After that, dictations, details, texts, corrections, words, text blocks and voice
commands are kept the same in both directions. If the PC is off, the phone catches up once both are on the same Wi-Fi again.

**Has everything arrived?** The PC shows the status at the bottom left, in each dictation, and per device under *Verbundene Geräte*
(connected devices). The phone shows a small PC symbol in the list.

**Phone as microphone:** speak into the phone and the text appears on the PC while you talk. This needs a Parakeet model on the PC and can
be turned off under *Spracherkennung → Beim Sprechen mitlesen*.

## Dictate and cut

- **Neu diktieren** (new dictation) or **F4** starts and stops recording. *Leer* creates an empty dictation so you can enter the details first.
- **Recording mode:** *Anhängen* (append), *Einfügen* (insert at the current position) or *Überschreiben* (overwrite).
- **Cut:** drag over a section of the waveform and choose *Ausschneiden*. Undo goes back up to ten steps.
- **Markers** hold a position (F10).
- If the PC crashes while recording, VoxMed adds what you said at the next start.

## Recognise, check and correct text

New recordings are turned into text in the background. You can turn this off under *Einstellungen → Spracherkennung* (speech recognition).
**Recognised text can contain mistakes, including medication, dosages and negations. Check it against the recording.**

- **Click a sentence** to play it.
- **Click a coloured word**, or double-click any other word, to open the card with suggestions.
- **Prüfen** (check, F3) jumps to the next uncertain spot. Download the dictionary once under *Spracherkennung* for this.
- **Satz ändern** (edit sentence, F2) opens the sentence for typing.
- After a correction VoxMed offers to remember the spelling for future dictations.

Another model creates another version. Switch between versions via the model name, where you also find *Details der Erkennung*
(recognition details).

## Text blocks and voice commands

Both are shared between PC and phone and are edited in the settings. On the PC, text blocks can also be taken over from Word files. How to
use them while dictating is described in the phone manual: [text blocks](MANUAL.md#text-blocks), [voice commands](MANUAL.md#voice-commands).

## Copy, Word and email

- **Text kopieren** puts the finished text on the clipboard, for example for your practice software.
- **Word** saves the letter and opens it. Under *Profil, Word, E-Mail* you can set your own template with placeholders such as «Patient»
  and «Text».
- **E-Mail** sends the Word file, protected with a password (at least 6 characters). Share the password in another way.

There are two ways to send email:

| | Email program (default) | Directly from VoxMed (SMTP) |
| --- | --- | --- |
| Setup | none | address and password of the email account, for Gmail and Outlook an app password |
| Sending | by hand in that program | right away from VoxMed |
| Copy on the PC | in the email program | none; some providers keep one under "Sent" themselves |

*Test-Mail an mich* (test mail to me) checks the details. Some programs, such as the new Outlook, do not accept attachments directly. An
empty email then opens next to the folder from which you drag in the file.

## More PCs and existing storage

**Another PC:** on the first PC, under *Geräte und Speicher → Weiterer PC*, click *Code anzeigen* (show code), and on the second click
*Code eingeben* (enter code). Both must be on the same network. After that both hold the same data, and each also works on its own.

**NAS or Nextcloud:** only needed if PC and phone never meet on the same Wi-Fi. Everything is stored encrypted; nothing can be read on the
storage itself.

## Overview and trash

The **overview** (chart symbol at the bottom left) shows the number, minutes and status of dictations, storage space and recognition speed.
In the **history** (*Verlauf*) you search for a patient, a number or a word in the text and see the steps of each dictation.

**Deleting applies to all devices:** moving to the trash, restoring and deleting permanently also happen on the connected devices. The trash
empties itself after 30 days. If you only free up storage on the phone, the recording stays on the PC.

## Keys and foot pedal

| Key | Effect |
| --- | --- |
| F9 | Play / pause |
| F7 · Shift + F7 | Back 3 seconds · previous sentence |
| F8 | Next sentence |
| F3 · Shift + F3 | Next · previous spot to check |
| F2 | Edit sentence |
| F4 | Start / stop recording |
| F10 | Set / remove marker |
| Ctrl + N | New dictation |
| Ctrl + L | Lock (if set up) |
| Ctrl + Shift + C | Copy text |
| Ctrl + Shift + W | Word file |
| Esc | Close card or editing |

**Foot pedal (optional):** under *Einstellungen → Fußpedal* you choose which key plays, jumps back or forward, records or sets a marker. The
pedal must act like a keyboard. F1 to F24, Pause, or a key together with Ctrl or Alt are suitable. It works while VoxMed is in the foreground.

## Security and lock

- Recordings, texts and login data are stored encrypted on the PC and belong to your Windows account. Protect it with a password.
- The connection to the phone is encrypted. Every device has its own credentials.
- VoxMed only goes online to download speech models and lists, and for what you set up yourself.

**Lock (optional):** under *Einstellungen → Sperre* you set a separate password. VoxMed then covers everything after a pause of 5, 15 or
30 minutes and after every start. Syncing and a running recording continue. **Write down the emergency code** (*Notfallcode*), it is shown
only once. Without the password and the emergency code, VoxMed stays covered on this PC. The lock keeps curious eyes out; it does not replace
the Windows password.

## Remove VoxMed from the PC

Use *Einstellungen → VoxMed entfernen*. VoxMed signs the PC off at your devices, warns about dictations that exist only here, and deletes
all data if you want. The dictations on the phones are kept.

If you only uninstall VoxMed through Windows, the dictations stay on the PC in encrypted form. They are back after a new installation under
the same Windows account.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Phone does not find the PC | Are both on the same Wi-Fi? Is VoxMed running on the PC? VoxMed must be allowed on private networks in the Windows firewall. Guest Wi-Fi often separates devices. |
| No microphone found | Windows settings, *Privacy → Microphone*: allow access for desktop apps. |
| No text while speaking into the phone | Download a Parakeet model under *Spracherkennung*. |
| Test mail is rejected | Many providers require a separate app password for other programs. |
| Foot pedal does not respond | Assign a key in the pedal's own software, for example F13, and set it in VoxMed. |
