# Anivace 💜

[![Version](https://img.shields.io/badge/version-v1.6.0--beta-9b59e8)](https://github.com/Vace04/Anivace/releases/tag/v1.6.0)

**Bring Your Desktop to Life**

Anivace is a free Windows 10 and Windows 11 desktop GIF overlay application that lets you display animated GIFs on your screen. Place and resize GIF overlays, adjust transparency and playback speed, and use click-through mode to interact with windows behind them. Save layouts and automatically hide or pause animations while gaming.

Looking for a **GIF overlay for Windows**, a way to **display GIFs on your desktop**, or a lightweight **animated desktop overlay tool**? Anivace is built for movable, customizable GIF overlays rather than replacing your entire wallpaper.

[**Download Anivace v1.6 Free Beta on itch.io**](https://anivace0.itch.io/anivace-16)

## Features

- **Animated GIF overlays** — place animations on your screen.
- **Customization** — adjust size, opacity, rotation, and playback speed.
- **Click-through mode** — interact with windows behind overlays.
- **Saved layouts** — save and restore desktop animation arrangements.
- **Gaming Mode** — hide and pause overlays during fullscreen apps or selected games; resume afterward.
- **FPS limit** — choose an animation frame-rate cap.
- **System tray** — keep Anivace running without the main window open.
- **Start with Windows** — optional automatic startup.

## Screenshots

**Main interface**

![Anivace v1.6 main interface](anivace-interface.png)

**Animation preview and desktop overlay**

![Anivace v1.6 showing an AV animation overlay](anivace-overlays.png)

## Download & install

1. Visit the [Anivace itch.io page](https://anivace0.itch.io/anivace-16).
2. Download the latest Windows setup executable.
3. Run the installer and follow its instructions.
4. Launch Anivace from the Start Menu, then import an animated GIF.

> **Beta software:** Anivace v1.6 is in development. Bugs and compatibility issues are possible. The installer is not currently code-signed, so Windows may display a warning. Only run software from sources you trust.

## Verify your download

The Windows installer downloaded from itch.io was verified against the installer scanned on VirusTotal.

**File:** `Anivace_v1_6_Setup.exe`

**SHA-256:**
```text
c17d4899fce65721310c7d0f4ab8cd71888d13da2bdda01d2c586857963e89f1
```

**How to check your download on Windows**

1. Download `Anivace_v1_6_Setup.exe` and leave it in your **Downloads** folder.
2. Open **PowerShell** (no administrator permission needed).
3. Copy and paste this command, then press **Enter**:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Anivace_v1_6_Setup.exe" -Algorithm SHA256
```

4. Look for the long value under **Hash**. It should be **exactly**:

```text
c17d4899fce65721310c7d0f4ab8cd71888d13da2bdda01d2c586857963e89f1
```

**If PowerShell says the file cannot be found:** The installer may have a different filename or be saved elsewhere. In File Explorer, locate the downloaded installer, then hold **Shift**, right-click the file, and select **Copy as path**. Run `Get-FileHash`, paste that full path in quotation marks, and add `-Algorithm SHA256`. For example:

```powershell
Get-FileHash "D:\My Downloads\Anivace_v1_6_Setup.exe" -Algorithm SHA256
```

(The `D:\My Downloads\...` path above is an example, not a path to copy unchanged.)

**If the hash doesn't match:** Don't run the installer. Re-download it from the official itch.io page and check again. A matching hash confirms that the downloaded file matches the file we checked, but it does not guarantee that the software is secure.

[View the VirusTotal installer report](https://www.virustotal.com/gui/file/c17d4899fce65721310c7d0f4ab8cd71888d13da2bdda01d2c586857963e89f1).

At the time of the check, VirusTotal reported **0/44** engine detections for the installer. This is not a guarantee of safety; antivirus results can change. The installed application executable had **1/58** detections, from Bkav Pro, which has not yet been confirmed as a false positive.

## Requirements

- Windows 10 or Windows 11
- No separate Python installation required for the packaged app

## Feedback

Have a bug report or feature suggestion? Open an [issue](https://github.com/Vace04/Anivace/issues) or leave a comment on [itch.io](https://anivace0.itch.io/anivace-16).

## Project status

**v1.6 — Free Beta.** This repository currently serves as the project's information and feedback hub; application source code is not published here.

**License:** No open-source license has been granted for unpublished application code. Third-party components retain their respective licenses.

---

Anivace is independently developed and is not affiliated with AnimaEngine.
