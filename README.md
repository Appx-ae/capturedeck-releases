<div align="center">

# CaptureDeck

**Screenshots and screen recording for Mac and Windows. Mark up, hide private details, record, share. Your recordings stay on your computer.**

[![Latest Release](https://img.shields.io/github/v/release/Appx-ae/capturedeck-releases?label=download&color=7c3aed)](https://github.com/Appx-ae/capturedeck-releases/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary%20%C2%B7%20All%20Rights%20Reserved-334155)](./LICENSE)
[![macOS](https://img.shields.io/badge/Mac-Apple%20Silicon%20%26%20Intel-111827?logo=apple&logoColor=white)](https://github.com/Appx-ae/capturedeck-releases/releases/latest)
[![Windows](https://img.shields.io/badge/PC-Windows%2010%2F11%2064--bit-2563eb)](https://github.com/Appx-ae/capturedeck-releases/releases/latest)
[![Appx](https://img.shields.io/badge/store-appx.ae-0284c7)](https://www.appx.ae/apps/capturedeck)

[**Download**](#download) · [**First-Time Install**](#first-time-install) · [**Features**](#features) · [**Free vs Pro**](#free-vs-pro) · [**Verify Checksum**](#verify-your-download) · [**Security**](./SECURITY.md) · [**Official Site**](https://www.appx.ae/apps/capturedeck)

</div>

---

## Download

| Platform | File to download |
|---|---|
| **macOS · Apple Silicon (M1 or newer)** | `CaptureDeck-<version>-arm64.dmg` |
| **macOS · Intel** | `CaptureDeck-<version>.dmg` |
| **Windows · 64-bit (Windows 10 / 11)** | `CaptureDeck-Setup-<version>.exe` |

Get them from the **[latest release](https://github.com/Appx-ae/capturedeck-releases/releases/latest)**. Ignore the `.zip`, `.blockmap` and `.yml` files: the app uses them to update itself.

## First-Time Install

- **macOS 13 or newer:** Open the `.dmg` and drag **CaptureDeck** into **Applications**. macOS asks once for permission to record the screen.
- **Windows:** Run the `.exe`. If Windows SmartScreen appears, click **More info**, then **Run anyway**. This is needed only once.

## Features

- **Screenshots:** an area, a window, the full screen or a whole scrolling page.
- **Screen recording:** up to 4K, with computer sound and your microphone. Draw, pause and read private notes that are never in the video.
- **Private details:** finds card numbers, emails and passwords and covers them for good.
- **Copy text** out of anything on the screen, and **send to your phone** over your own Wi-Fi.
- **One take, two languages (Pro):** record in Arabic and get a second video with an English voice, or the other way round. Ten voices are built in, or connect your own ElevenLabs account and use its voices. Then only the sentences to speak are sent to ElevenLabs, never your video.
- **Make it disappear (Pro):** remove a pop-up from a screenshot, with the background filled in.

The second language needs a Mac with Apple Silicon or a Windows PC, and fetches its speech files (976 MB) once, after you agree.

## Free vs Pro

- **Free:** every kind of screenshot, the editor, hiding private details, copying text, and recordings up to 5 minutes.
- **Pro:** recordings without a limit, 60 frames a second, camera, trimming, GIF, backgrounds, translation and the second language. Comes with the Appx Desktop Pass: **[appx.ae/pricing](https://www.appx.ae/pricing)**.

## Verify Your Download

Compare your file with `SHA256SUMS.txt` in the same release:

```bash
# macOS
shasum -a 256 CaptureDeck-<version>-arm64.dmg

# Windows (PowerShell)
Get-FileHash .\CaptureDeck-Setup-<version>.exe -Algorithm SHA256
```

---

Copyright (c) 2026 **walidriachy**. All Rights Reserved. Official CaptureDeck builds come only from **[appx.ae](https://www.appx.ae)** and this repository. Open-source parts are listed in [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).
