# Installing PACE

This guide covers everything needed to install and launch PACE for the first time.

## Prerequisites

Before launching PACE, make sure you have:

- A supported Denon or Marantz AVR.
- The Audyssey MultEQ Editor app, used to export your `.ady` file and to load the final ADY into your AVR.
- A supported calibration file (`.ady`) exported from the Audyssey MultEQ Editor app.
- The latest stable Room EQ Wizard (REW) installed.
- The REW API server enabled before launching PACE.
- A local browser.

Nothing else needs installing: everything PACE needs is inside its download.

## Download PACE

Download the file for your computer from the [latest release](https://github.com/Navid-Collaboration/PACE/releases/latest):

| Computer | Download |
| --- | --- |
| Mac with Apple silicon (M1 or later) | `PACE-macOS-arm64.zip` |
| Mac with an Intel processor | `PACE-macOS-x64.zip` |
| Windows (64-bit) | `PACE-Windows-x64.exe` |
| Linux (64-bit) | `PACE-Linux-x64.tar.gz` |

Not sure which Mac you have? Open the Apple menu > **About This Mac**: "Chip: Apple M…" means Apple silicon; "Processor: Intel" means Intel.

The "Source code" archives that GitHub adds to every release contain only this documentation, not the application.

### Verify the Download (Optional)

Next to each download the release has a `.sha256` file holding its SHA-256 checksum. Run the command for your operating system on the downloaded file and compare:

macOS:

```bash
shasum -a 256 PACE-macOS-arm64.zip
```

Linux:

```bash
sha256sum PACE-Linux-x64.tar.gz
```

Windows (Command Prompt or PowerShell):

```text
certutil -hashfile PACE-Windows-x64.exe SHA256
```

If the printed value differs from the one in the `.sha256` file, download the file again.

## REW Setup

Before launching PACE:

1. Open REW.
2. Enable the REW API server.
3. Load the desired target (house) curve in REW's **EQ** tab.
4. Open **Preferences > View**.
5. Set **Maximum measurements** to `1000`.
6. Keep REW open while PACE is running.

PACE can create many measurements during calibration and analysis. Increasing this limit allows REW to retain large calibration sessions and prevents measurement limits from interrupting PACE workflows.

### macOS: turn off App Nap for REW

macOS "App Nap" slows down apps whose windows aren't in front. REW is badly affected: PACE's measurement import can take many times longer while REW is minimized or behind other windows.

To turn App Nap off for REW only:

1. Open **Terminal** (Applications → Utilities).
2. Paste this command and press Return:
   ```
   defaults write roomeqwizard.launcher NSAppSleepDisabled -bool YES
   ```
3. Quit REW completely (**REW → Quit**) and open it again. The change takes effect when REW restarts.

This affects REW only. To restore the macOS default later, run the same command with `NO` at the end, then restart REW:

```
defaults write roomeqwizard.launcher NSAppSleepDisabled -bool NO
```

## macOS Installation

1. Download `PACE-macOS-arm64.zip` (Apple silicon) or `PACE-macOS-x64.zip` (Intel).
2. Unzip it in Finder, and move `PACE.app` to your Applications folder if you like.
3. Double-click `PACE.app`. PACE opens in your browser; no Terminal window opens.
4. If macOS blocks the app, click **Done**, then open **System Settings > Privacy & Security**. Choose **Open Anyway** for `PACE.app`, confirm the prompt, and open the app again.

PACE keeps its settings, logs and working files in `~/Library/Application Support/PACE`.

## Windows Installation

1. Download `PACE-Windows-x64.exe`.
2. Move it into a folder of its own (for example `Documents\PACE`). PACE keeps its settings, logs and working files next to it.
3. Double-click `PACE-Windows-x64.exe`. PACE opens in your browser; no console window opens.
4. If Windows SmartScreen warns that it doesn't recognize the app, choose **More info**, then **Run anyway**.

## Linux Installation

1. Download `PACE-Linux-x64.tar.gz`.
2. Unpack it (in your file manager, or with `tar -xzf PACE-Linux-x64.tar.gz`). This gives a `PACE-Linux-x64` folder holding `PACE`.
3. To add PACE to your applications menu, run this once in a terminal:

```bash
./PACE-Linux-x64/PACE --install-desktop
```

4. Start PACE from the applications menu, or run `./PACE-Linux-x64/PACE`. PACE opens in your browser.

PACE keeps its settings, logs and working files in the `PACE-Linux-x64` folder.

## Launching and Closing PACE

PACE runs locally and opens in your browser. It shuts itself down a few seconds after its last browser tab closes, or at once when you choose **Exit PACE**.

Opening PACE again always starts fresh: a PACE that is still running is closed first. When upgrading, finish any active calibration, then open the new version.

## Common Installation Problems

### PACE Does Not Start

If PACE cannot start, it shows a message saying why. Its log, `pace.log`, is in `~/Library/Application Support/PACE` on macOS and next to PACE on Windows and Linux. Attach it to a GitHub Issue if you need help.

### Browser Does Not Open

Open this local address manually:

```text
http://127.0.0.1:8765/app/index.html?fetchMode=proxy
```

### macOS Security Prompt

macOS may block `PACE.app` after download because it is not signed with an Apple Developer ID. Follow the **Open Anyway** steps under macOS Installation.

If **Open Anyway** fails and macOS still blocks a PACE download you trust as an unidentified developer, open Terminal, type `xattr -dr com.apple.quarantine`, press Space once, drag `PACE.app` into Terminal, and press Return. Then open `PACE.app` again. You can quit Terminal afterwards. This removes the download quarantine flag only from that app. If macOS identifies the app as malware, stop and contact the distributor.

### Windows SmartScreen Warning

Windows may warn about `PACE-Windows-x64.exe` because it is not signed. Choose **More info**, then **Run anyway**.

### REW API Unavailable

Open REW, enable the REW API server, and keep REW open before launching PACE. If PACE still cannot connect, restart REW and relaunch PACE.
