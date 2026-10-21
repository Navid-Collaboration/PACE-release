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
- Node.js LTS installed from https://nodejs.org/.
- The packaged PACE release for your operating system.

## Download PACE

Download the correct ZIP package from the latest GitHub Release:

- macOS: `PACE-macOS.zip`
- Windows: `PACE-Windows.zip`
- Linux: `PACE-Linux.zip`

Download the `PACE-<platform>.zip` file. The "Source code" archives that GitHub adds to every release contain only this documentation, not the application.

### Verify the Download (Optional)

Each release lists the authoritative SHA-256 checksum of its ZIPs in its release notes (and in `releases/<version>/SHA256SUMS.txt` in this repository). Run the command for your operating system on the downloaded ZIP and compare:

macOS:

```bash
shasum -a 256 PACE-macOS.zip
```

Linux:

```bash
sha256sum PACE-Linux.zip
```

Windows (Command Prompt or PowerShell):

```text
certutil -hashfile PACE-Windows.zip SHA256
```

Compare the printed value with the entry for that ZIP in `SHA256SUMS.txt`. If they differ, download the ZIP again.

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

1. Install Node.js LTS from https://nodejs.org/.
2. Download `PACE-macOS.zip`.
3. Unzip the file in Finder.
4. Open the extracted `PACE-macOS` folder.
5. Double-click `PACE.app`. PACE opens in your browser; no Terminal window needs to stay open.
6. If macOS blocks the unsigned app, click **Done**, then open **System Settings > Privacy & Security**. Choose **Open Anyway** for `PACE.app`, confirm the prompt, and open the app again.

When upgrading, finish any active calibration first. If an older version of PACE is running, opening the new app closes the older session. You can also use **Exit PACE** in the browser before opening the new app.

`launch-pace.command` is available in the same folder for diagnostics. It opens a Terminal window that must remain open while you use that launcher.

## Windows Installation

1. Install Node.js LTS from https://nodejs.org/.
2. Download `PACE-Windows.zip`.
3. Unzip the file.
4. Open the extracted `PACE-Windows` folder.
5. Open REW and enable its API server.
6. Load the desired target (house) curve in REW's **EQ** tab.
7. Double-click `launch-pace.cmd`. PACE opens in your browser and the startup window closes when it is ready.

Closing the browser tab leaves PACE running. Use **Exit PACE** to shut it down before moving or deleting the extracted folder.

## Linux Installation

1. Install Node.js LTS from https://nodejs.org/.
2. Download `PACE-Linux.zip`.
3. Unzip the file.
4. Open a terminal in the extracted `PACE-Linux` folder.
5. Run:

```bash
./launch-pace.sh
```

If needed, make the launcher executable first:

```bash
chmod +x launch-pace.sh
```

6. Open the URL shown in the terminal.

## Launching PACE

PACE runs locally and opens in your browser. On macOS, start `PACE.app` for normal use; its helper runs without a visible Terminal window. Use **Exit PACE** in the browser when finished.

The Windows launcher closes its startup window after PACE opens. Closing the browser tab leaves PACE running; use **Exit PACE** to shut it down before moving or deleting its folder. Keep the Linux and macOS diagnostic command-launcher windows open while PACE is active.

## Common Installation Problems

### Node.js Is Missing

Install Node.js LTS from https://nodejs.org/, then open PACE again.

### Browser Does Not Open

Open this local address manually:

```text
http://127.0.0.1:8765/app/index.html?fetchMode=proxy
```

### macOS Security Prompt

macOS may block the unsigned `PACE.app` after download. Follow the **Open Anyway** steps under macOS Installation.

If **Open Anyway** fails and macOS still blocks a PACE ZIP you trust as an unidentified developer, open Terminal, type `xattr -dr com.apple.quarantine`, press Space once, drag `PACE.app` from the unzipped folder into Terminal, and press Return. Then open `PACE.app` again. This removes the download quarantine flag only from that app. If macOS identifies the app as malware, stop and contact the distributor.

If the app does not start, check `~/Library/Logs/PACE/pace-launcher.log`. You can also run `launch-pace.command` to see startup errors in Terminal.

### Terminal Was Closed

If you used the Linux or macOS diagnostic command launcher, launch PACE again and keep its terminal window open. Normal use of `PACE.app` on macOS or `launch-pace.cmd` on Windows does not require a persistent terminal window.

### REW API Unavailable

Open REW, enable the REW API server, and keep REW open before launching PACE. If PACE still cannot connect, restart REW and relaunch PACE.
