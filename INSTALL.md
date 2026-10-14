# Installing PACE

This guide covers everything needed to install and launch PACE for the first time.

## Prerequisites

Before launching PACE, make sure you have:

- A supported Denon or Marantz AVR.
- The Audyssey MultEQ Editor app or compatible MultEQ app, used to export your `.ady` file and to load the final ADY into your AVR.
- A supported calibration file (`.ady`) exported from the Audyssey MultEQ Editor app or compatible MultEQ app.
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

The authoritative SHA-256 checksums for the v1.1.4 ZIPs are recorded in [`releases/v1.1.4/SHA256SUMS.txt`](releases/v1.1.4/SHA256SUMS.txt). Run the command for your operating system on the downloaded ZIP:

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
3. Open **Preferences > View**.
4. Set **Maximum measurements** to `1000`.
5. Keep REW open while PACE is running.

PACE can create many measurements during calibration and analysis. Increasing this limit allows REW to retain large calibration sessions and prevents measurement limits from interrupting PACE workflows.

## macOS Installation

1. Install Node.js LTS from https://nodejs.org/.
2. Download `PACE-macOS.zip`.
3. Unzip the file.
4. Open the extracted `PACE-macOS` folder.
5. Run `launch-pace.command`.
6. If macOS blocks the launcher:
   - Open **System Settings > Privacy & Security**.
   - Choose **Open Anyway** for `launch-pace.command`.
   - Relaunch PACE.
7. Open the URL shown in the terminal.

## Windows Installation

1. Install Node.js LTS from https://nodejs.org/.
2. Download `PACE-Windows.zip`.
3. Unzip the file.
4. Open the extracted `PACE-Windows` folder.
5. Run `launch-pace.cmd`.
6. Open the URL shown in the terminal.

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

PACE runs locally. When you start the launcher, it starts the local PACE process and prints a browser URL.

Keep the terminal or console window open while PACE is active. Closing it stops PACE.

## Common Installation Problems

### Node.js Is Missing

Install Node.js LTS from https://nodejs.org/, then run the launcher again.

### Browser Does Not Open

Open the URL shown in the terminal manually. By default, PACE uses:

```text
http://127.0.0.1:8765/app/index.html?fetchMode=proxy
```

### macOS Security Prompt

macOS may block `launch-pace.command` the first time you run it.

If that happens, open **System Settings > Privacy & Security**, choose **Open Anyway**, then relaunch PACE.

### Terminal Was Closed

Launch PACE again. The terminal or console window must stay open while PACE is running.

### REW API Unavailable

Open REW, enable the REW API server, and keep REW open before launching PACE. If PACE still cannot connect, restart REW and relaunch PACE.
