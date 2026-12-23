# VoxMed – user manual

[Deutsch](ANLEITUNG.md) · **English**

[Back to the start page and download](README.en.md)

**Contents**

1. [First steps](#first-steps)
2. [Dictating](#dictating)
3. [Dictation details](#dictation-details)
4. [The dictation list](#the-dictation-list)
5. [Setting up a destination](#setting-up-a-destination)
6. [Sending](#sending)
7. [Text recognition](#text-recognition)
8. [Checking and correcting text](#checking-and-correcting-text)
9. [Words and rules](#words-and-rules)
10. [Connect to the PC](#connect-to-the-pc)
11. [Second device and handover](#second-device-and-handover)
12. [Overview, history, log](#overview-history-log)
13. [Trash and storage](#trash-and-storage)
14. [Security and privacy](#security-and-privacy)
15. [Troubleshooting](#troubleshooting)

<sub>All names and data in the pictures are made up. Depending on the version and phone, the app may look slightly different.</sub>

## First steps

<img src="bilder/en/erste-schritte.png" width="240" align="right" alt="Home page with the First steps card">

After installation the home page shows the **First steps** card. You can dictate right away, the rest can wait:

1. **How would you like to dictate?** *Simple* (one large button) or *Pro* (waveform and editing).
2. **Fill in profile:** title, name and practice. The profile is part of every accompanying file, so it is clear who dictated.
3. **Set up a destination:** where the dictations go, see [Setting up a destination](#setting-up-a-destination).
4. **Text recognition (optional):** the app estimates how fast your phone is and recommends a suitable speech model.

On the first recording Android asks for microphone access. Without it the app cannot record.

**Changing the language:** the app follows the phone's language. You can choose German or English under
*Settings → Appearance & language*.

**Settings:** everything else is in the *Settings* tab, sorted into groups. Below each group you see what is currently set.

<br clear="all">

<img src="bilder/en/einstellungen.png" width="240" alt="Settings tab">

<br clear="all">

## Dictating

<img src="bilder/en/neues-diktat.png" width="240" align="right" alt="New dictation sheet with name and date of birth">

Tap the **red microphone button** (*New dictation*) in the list. The app first asks for name, date of birth and urgency. If you would
rather start talking right away and add the details later, turn off
*Settings → Recording & controls → Ask for details before recording*.

You can switch between the two views at any time in the dictation via **⋮ → Simple view**.

<br clear="all">

### Simple view

<img src="bilder/en/einfach.png" width="240" align="right" alt="Simple view">

- **Red button:** record, tap again to pause. New speech is always added at the end.
- **Blue button:** play. The arrows on the left and right jump 5 seconds back and forward.
- **Trash** at the bottom left, **Send** at the bottom right.

<br clear="all">

### Pro view

<img src="bilder/en/profi.png" width="240" align="right" alt="Pro view with waveform">

- **Waveform:** swipe to move, use two fingers to zoom, double-tap to zoom in and out.
- **Recording mode** (first button below the waveform):
  - *Append:* new speech goes to the end.
  - *Insert:* new speech goes to the current position, the rest moves along.
  - *Overwrite:* the old recording is replaced from the current position.
- **Scissors:** set start and end at the playback position, preview, cut.
- **Undo / redo:** up to five steps.
- **Previous / next sentence**, 5 seconds back / forward and **speed** (`1×`; press and hold for the list).
- **Sentence 7/23** at the top right opens the sentence list. Tap a sentence to jump to it. Your markers are there too.
- **Markers** note a spot to check later. Set one with the *Marker* button while recording, or press and hold on the waveform.

<br clear="all">

### Recording mode, cutting and sentence list

| Choosing the recording mode | Cutting out a section | Sentence list with markers |
| :---: | :---: | :---: |
| <img src="bilder/en/aufnahmeart.png" width="240" alt="Recording mode menu"> | <img src="bilder/en/schneiden.png" width="240" alt="Marked section in the waveform"> | <img src="bilder/en/satzliste.png" width="240" alt="Sentence list"> |

To cut out a section: tap the scissors. In the black bar, the first two buttons set the start and end at the current position, the
third marks everything to the end, and the ear plays the section. *Cut* removes it.
*Undo* brings the section back.

### Good to know

<img src="bilder/en/aufnahme-bedienung.png" width="240" align="right" alt="Recording and controls settings">

- Recording continues with the screen off. A phone call interrupts it, and what you have said so far is kept.
- The app warns you if you speak too loudly or very quietly.
- **Quick start:** the *New dictation* tile in Android's quick settings (also when the phone is locked) or the home screen widget.
- **Volume keys** in an open dictation: a short press on volume up starts and stops recording, volume down starts and stops playback.
- *Settings → Recording & controls* also offers: hold the button to record, pause automatically after silence, voice-activated
  recording, headset button, signal tone and vibration.

<br clear="all">

## Dictation details

<img src="bilder/en/angaben.png" width="240" align="right" alt="Details panel in the dictation">

Tap the **name** at the top of the dictation. The details unfold, and *Edit* changes them.

- You choose which fields appear under *Settings → Dictation details*. **Fields that are turned on must be filled in before
  sending.** The note to the typist is always optional.
- The app assigns the **number** consecutively (e.g. `26-0042`). You can also enter it by hand, for instance as a case number.
- **Doctor** is taken from the profile automatically.
- A dictation without a name is kept and marked "Name missing". It can only be sent once it has a name.

<br clear="all">

## The dictation list

<img src="bilder/en/liste.png" width="240" align="right" alt="Dictation list">

- **Tap** to open a dictation, **▶** plays it right in the list.
- **Swipe left:** move to trash. **Swipe right:** mark as done.
- **Press and hold** to select several dictations. The actions then appear at the bottom, e.g. *Send*, *Done*, *Trash*.
- Search by patient or number at the top. The filters show, for example, only open or delivered dictations.

<br clear="all">

## Setting up a destination

*Settings → Destinations → Add destination.* You can have several. The app then asks when sending.

### Practice server (SFTP, FTPS, FTP)

<img src="bilder/en/ziel.png" width="240" align="right" alt="Editing a destination">

1. Enter the connection type, server, folder, user name and password. Your IT department or typing service knows these.
2. **Test connection**, then *Save*.

Use **SFTP** or **FTPS** if you can. Plain FTP transmits the password and dictations unencrypted.

**WebDAV** suits Nextcloud, a NAS or web space. Enter the full address including the folder; the folder must already exist and
the address must start with `https://`. With two-factor sign-in you need an app password. If your NAS uses its own certificate,
the app shows its fingerprint during the test. Confirm it only if it matches the one shown on the NAS.

For each dictation, four files with the same name arrive on the server: the recording (MP3 or WAV), the details as a readable
`.txt` and as `.json` for software, and finally a checksum (`.sha256`). Once the checksum is there, the dictation is complete.
The accompanying files are always in German.

You put the file name together from building blocks for each destination. By default it contains **no patient data**. Anyone who can
see the folder can also see building blocks such as last name or date of birth.

<br clear="all">

### Email

<img src="bilder/en/ziel-email.png" width="240" align="right" alt="Editing an email destination">

1. Enter the recipient and choose what to send: *Text*, *Audio* or *Both*.
2. Choose how to send: **Mail app** (no setup, you tap send there yourself) or **Direct (SMTP)**. Gmail and Outlook need an app
   password for SMTP.
3. Set a **password for the files** (at least 6 characters).

Text is sent as a Word file, the recording as a ZIP, both encrypted with this password. The app never sends the password.
Tell the recipient another way, for example by phone.

**Your own Word template:** create a letter in Word, put placeholders in it and import the `.docx` in the destination. The placeholders
are German: «Text», «Patient», «Nachname» (last name), «Vorname» (first name), «Geburtsdatum» (date of birth), «Datum» (date),
«Uhrzeit» (time), «Dauer» (length), «Ärztin» (doctor), «Ärztin kurz» (title and last name), «Fachgebiet» (specialty), «Praxis»
(practice), «Nummer» (number) and «Bemerkung» (note). You can also write {Text} instead of «Text».

<br clear="all">

## Sending

<img src="bilder/en/senden.png" width="240" align="right" alt="Send sheet with checklist">

Tap the **send button** in the dictation or *Send* in the list. If something is missing, the app shows what.

- Without a connection the dictation waits and is sent later by itself. After an error the app retries automatically, for 24 hours
  by default.
- **Server:** a dictation only counts as *Delivered* once the app has checked the file size on the server.
- *Settings → Sending & notifications:* Wi-Fi only or mobile data too, how long to retry, which notifications to show.
  Urgent dictations can still be sent over mobile data right away.
- **Sending recognised text:** switch to the text in the dictation and tap *Send text* there. This needs an email destination.

<br clear="all">

## Text recognition

<img src="bilder/en/spracherkennung.png" width="240" align="right" alt="Speech recognition settings">

Text recognition runs entirely on the phone and is **still being tested**. Recognised text can contain errors, including in
medication names, dosages and negations. **Check it against the recording before you use it.**

**Turning it on:** *Settings → Speech recognition*, then download a model under *Models* (once, over Wi-Fi). The recommended one
is marked. Larger models are usually more accurate but take longer. Tap a downloaded model to make it the default.

**Dictating in English:** set *Dictation language* to *English* there. Models trained only for German and the German specialty packs
are paused meanwhile.

<br clear="all">

| Models | Recognised text in the dictation |
| :---: | :---: |
| <img src="bilder/en/modelle.png" width="240" alt="List of speech models"> | <img src="bilder/en/text.png" width="240" alt="Recognised text"> |

**Using it:**

1. Switch to the text lines at the top right of the dictation.
2. **✨** starts recognition. If you kept recording afterwards, ✨ adds the missing part.
3. The round badge at the top left shows which model recognised the text. Use it to change the model or bring back an earlier version.

Recognition continues in the background. *Stop* keeps what has been recognised so far.

## Checking and correcting text

<img src="bilder/en/pruefen.png" width="240" align="right" alt="Correction card with suggestions">

You can correct text in the **pro view**. In the simple view it is read-only.

- **Tap a word:** a card opens with suggestions from your words, the specialty packs and the dictionaries. Tap one to replace the word.
- **Listen** plays the spot, **Edit sentence** opens the sentence for typing, **Fine as is** confirms the word.
- **Check** (the "A" with a tick) goes through all suspicious spots. The first time, the app downloads dictionaries for this.
  Checking happens only on the phone.
- After a correction you can have the word **remembered for future dictations**.

Your corrections are kept as a version, even if you run recognition again with another model.

<br clear="all">

## Words and rules

<img src="bilder/en/woerter.png" width="240" align="right" alt="Words and rules">

Found under *Settings → Speech recognition → Words* or in the dictation via ⋮.

- **Word list:** medication, technical terms and names that are often recognised wrongly. It only helps the Whisper models
  (*Tiny* to *Turbo*), not the Parakeet models.
- **Replacements:** "spoken → written", for all models. Only whole words are replaced.
- **Specialties:** ready-made packs for general, neurology, pain medicine and internal medicine, for German dictations only. Tap an entry to exclude it.
- **Export / Import** for a second phone or a colleague, protected with a password.

<br clear="all">

### Text blocks

Save recurring text once under *Settings → Text blocks*, for example with the name “Epilepsie”. While dictating in German, say
**“Bitte Baustein Epilepsie einbauen.”** When you copy the text and in the Word file, the saved text appears at that spot.
The app fills placeholders such as «Patient» or «Geburtsdatum» from the details; your own, such as «Dosierung», stay visible for
you to complete. If the app does not know a name, the spoken sentence stays as it is.

### Voice commands

*From the next version on (after 0.2.154).*

*Settings → Voice commands* lists which spoken phrases trigger something. These are suggested (dictation is in German):

| You say | What happens |
| :--- | :--- |
| “Neuer Absatz”, “Neue Zeile” | A new paragraph or line starts |
| “Überschrift Befund.” | “Befund” becomes a bold line of its own |
| “Klammer auf”, “Klammer zu” | ( and ) |
| “Streich das.” | The sentence before it is dropped |
| “Stelle markieren” | «prüfen» appears there |

You can edit, switch off or remove every command. Your own commands can also insert a fixed text or a text block. Commands take
effect when copying and in the Word file. In the text view they are coloured, and dropped text is struck through. The recording
always stays complete.

## Connect to the PC

With VoxMed for Windows (still being tested), dictations, texts and corrections are the same on phone and PC. Text blocks, voice commands,
words and the profile then apply to both. Without a PC nothing changes on the phone.

1. Show the QR code on the PC, see the [Windows manual](MANUAL-PC.md#connect-the-phone).
2. On the phone, open *Settings → Connect to PC* and tap *Scan QR code*.

This works on the same Wi-Fi, encrypted and only with this PC. The phone also keeps working on its own and catches up later. A small PC symbol
in the list shows whether a dictation is up to date there. **The trash and permanent deletion apply to all connected devices.** If you only
free up storage, the recording stays on the PC.

*Disconnect* ends the syncing; both devices keep what they have.

## Second device and handover

<img src="bilder/en/zusatzfunktionen.png" width="240" align="right" alt="Extras">

Both are off at first and are turned on under *Settings → Extras*.

**Second device:** a faster phone recognises the text for an older one.

1. Put both Android phones next to each other and open *Pair device* on both.
2. The recognising device shows a code, the other one scans it. The numbers shown must match.
3. New dictations then go to the text device by themselves, and the text comes back. This works directly over Bluetooth and Wi-Fi,
   without internet. **Names and details stay on the recording device.**

**Hand over to colleagues**, e.g. to someone covering for you: select dictations in the list and tap *Hand over*. The other person
opens *Receive dictations* and scans the code. A password-protected file works too. A handover includes the patient details
unless you deselect them.

<br clear="all">

## Overview, history, log

<img src="bilder/en/uebersicht.png" width="240" align="right" alt="Overview">

- **Overview:** number of dictations and minutes, what is still open, how long delivery takes on average.
- **History** (at the bottom of the *Overview* page): a timeline for each dictation showing when it was dictated, sent, delivered and done.
- **Log:** every technical step of sending and recognition. *Problems* shows only errors. This helps when the typist says that
  nothing arrived.

<br clear="all">

## Trash and storage

Deleted dictations stay in the trash for **30 days** and can be restored. After that the app permanently deletes the recording and
patient data. Only date and length are kept for the statistics.

Under *Overview → Manage storage* you can see what takes up how much space and delete recordings of delivered dictations that are older
than 30 days. The details and proof of delivery are kept.

## Security and privacy

<img src="bilder/en/sicherheit.png" width="240" align="right" alt="Security and info settings">

- Recordings, details and login data are encrypted on the phone with AES-256.
- The app locks after 5 minutes in the background (adjustable). You unlock it like your phone, e.g. by fingerprint or PIN.
- Screenshots are blocked by default, and the preview in the app switcher stays empty.
- The app uses no analytics or cloud services and backs up nothing to the Google cloud. **If the phone is lost, dictations that were
  not sent are gone.** So send them soon.
- By itself the app only fetches small files to look for updates, speech models and dictionaries. None of your data is sent. You can
  set the update check to *Manually only*.
- If you have connected a PC, patient names and details are sent there too, encrypted.
- Please clarify for your practice whether and with whom you may share patient data, for example with an external typing service.

<br clear="all">

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Dictation stays on "waiting" | Is only Wi-Fi allowed and none available? *Settings → Sending & notifications* |
| Sending fails | Use *Test connection* in the destination. The exact message is in the *Log* under *Problems*. |
| Cannot send, "missing: …" | Fill in the detail named there, or turn the field off under *Dictation details*. |
| Recipient cannot open the Word or ZIP file | The password is in the email destination. On Windows the ZIP usually needs 7-Zip. |
| No switch for the text in the dictation | Turn on *Settings → Speech recognition*. |
| Text recognition is very slow | Choose a smaller or faster model, or use a [second device](#second-device-and-handover). |
| Dictations do not reach the PC | Are both on the same Wi-Fi, and is VoxMed open on the PC? *Settings → Connect to PC* shows the status. |
| Model does not download | Models only download over Wi-Fi. If it fails, a window explains why. |
| Text is missing at the end | You kept recording after recognition: add it with ✨. |
| Update cannot be installed | Allow "Install unknown apps" for VoxMed in the Android settings. |
