# Installing PACE

## Requirements

- A supported Denon or Marantz AVR
- A supported calibration file (`.ady`) exported from the Audyssey MultEQ Editor app or compatible MultEQ app
- Latest stable Room EQ Wizard (REW) installed
- REW API server enabled before launching PACE
- A local browser
- Node.js LTS installed before launching PACE. Install the current Node.js LTS release from https://nodejs.org/.
- The packaged PACE release for your operating system

## Download

Download the correct ZIP package from the latest GitHub Release:

- macOS: `PACE-macOS.zip`
- Windows: `PACE-Windows.zip`
- Linux: `PACE-Linux.zip`

Optionally verify the SHA256 checksum listed with the release.

## macOS

1. Install the current Node.js LTS release from https://nodejs.org/.
2. Download `PACE-macOS.zip`.
3. Unzip the file.
4. Open the extracted `PACE-macOS` folder.
5. Run `launch-pace.command`.
6. If macOS blocks the launcher:
   - Open **System Settings > Privacy & Security**.
   - Choose **Open Anyway** for `launch-pace.command`.
   - Relaunch PACE.
7. Open the URL shown in the terminal.

## Windows

1. Install the current Node.js LTS release from https://nodejs.org/.
2. Download `PACE-Windows.zip`.
3. Unzip the file.
4. Open the extracted `PACE-Windows` folder.
5. Run `launch-pace.cmd`.
6. Open the URL shown in the terminal.

## Linux

1. Install the current Node.js LTS release from https://nodejs.org/.
2. Download `PACE-Linux.zip`.
3. Unzip the file.
4. Open a terminal in the extracted `PACE-Linux` folder.
5. Run:

```bash
./launch-pace.sh
```

6. Open the URL shown in the terminal.

## REW Setup

Before launching PACE:

1. Open REW.
2. Enable the REW API server.
3. Open **Preferences > View** and set **Maximum measurements** to `1000`.
4. Confirm REW remains open and reachable locally.
5. Keep REW open while PACE is running.

PACE can create many measurements during calibration and analysis. Increasing the maximum measurement limit allows REW to retain large calibration sessions and prevents measurement limits from interrupting PACE workflows.

## Basic Workflow

1. Launch PACE.
2. Load an ADY file exported from the Audyssey MultEQ Editor app or compatible MultEQ app.
3. Review detected speaker layout.
4. Prepare/import measurements through REW.
5. Review calibration readiness.
6. Run calibration.
7. Download the Final ADY.
8. Optionally review the report, export the REW workspace, or use Post-calibration XO Override.

## Notes

Keep the terminal window open while PACE is active. Closing it stops the local helper process.

If the launcher says Node.js is missing, install the current Node.js LTS release from https://nodejs.org/ and run the launcher again.
