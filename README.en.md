# VoxMed – dictation app for doctors

[Deutsch](README.md) · **English**

An Android app for dictating medical letters and findings: record, edit, and send to your typist with proof of delivery.
If you like, it turns dictations into text **right on the phone**. No cloud, no analytics, no ads.

**[⬇ Download VoxMed (APK)](https://github.com/pcipci/voxmed-releases/releases/download/neueste/VoxMed.apk)**
· **[User manual](MANUAL.md)** · [Windows manual](MANUAL-PC.md)

| Simple view | Pro view | Checking text | Overview |
| :---: | :---: | :---: | :---: |
| <img src="bilder/en/einfach.png" width="200" alt="Simple view with one large record button"> | <img src="bilder/en/profi.png" width="200" alt="Pro view with waveform"> | <img src="bilder/en/text.png" width="200" alt="Recognised text for checking"> | <img src="bilder/en/uebersicht.png" width="200" alt="Overview with tiles and chart"> |

<sub>All names and data in the pictures are made up.</sub>

## Install

1. Open the link above **on the phone** and download `VoxMed.apk`.
2. Tap the downloaded file. Android asks once whether apps from this source may be installed: allow it.
3. Tap *Install* and open VoxMed. The "First steps" card guides you through the setup.

**Requirements:** Android 8.0 or later. Text recognition needs a phone with a 64-bit processor and, depending on the
speech model, about 80 to 900 MB of free storage.

The app is available in German and English and follows the phone's language. You can change it in the settings.

## Update

The app checks for new versions by itself and tells you on the home page. *Update now* downloads the new version, and you confirm the
installation yourself. All dictations are kept.

## What the app can do

- **Dictate** with one large button, or in the pro view with waveform, insert, overwrite, cut and markers
- **Send** to the practice server (SFTP, FTPS, FTP, WebDAV) or by email, with a queue and automatic retries
- **Text recognition on the device**, German and English, with your own word list (still being tested)
- **Check the text** with dictionaries and suggestions, and send it as a password-protected Word file
- **Text blocks and voice commands** for German dictations, freely configurable (voice commands from the next version on)
- **Continue on the PC** with VoxMed for Windows, synced over your own Wi-Fi (still being tested, not available for download yet)
- Use a **second phone** for text recognition and **hand over** dictations to colleagues
- **Overview, history and log**: what was sent and delivered, and when

## Privacy in brief

- Recordings, patient details and login data are stored encrypted on the phone (AES-256).
- Data is only sent to destinations and devices you set up yourself.
- From this repository the app only downloads updates, speech models and dictionaries. No dictations or patient data are sent.

More in the [manual](MANUAL.md#security-and-privacy).

## What is in this repository

Only the finished app and what it needs to download, not the source code:
[latest version](https://github.com/pcipci/voxmed-releases/releases/tag/neueste) ·
[speech models](https://github.com/pcipci/voxmed-releases/releases/tag/modelle) ·
[dictionaries](https://github.com/pcipci/voxmed-releases/releases/tag/woerterbuecher).
The licences of the libraries are listed in the app under *Settings → Security & info*.
