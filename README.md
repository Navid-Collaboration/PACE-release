# PACE

PACE is a guided room calibration application for Denon and Marantz AVRs. It reads the `.ady` file from the Audyssey MultEQ Editor app, calibrates it on your computer, and gives you a new ADY to load back into your AVR, with control over target curves, PEQ, filtering and crossovers.

**[Download the latest release](https://github.com/Navid-Collaboration/PACE-release/releases/latest)** · macOS · Windows · Linux · [What changed in each version](CHANGELOG.md)

**Discussion and questions: [PACE on AVS Forum](https://www.avsforum.com/threads/pureeq-audyssey-calibration-engine-pace.3356515/)**

![Setup: the loaded ADY and the detected speaker layout](images/setup.png)

## Contents

- [What PACE does](#what-pace-does)
- [What you need](#what-you-need)
- [Install and start](#install-and-start)
- [Your first calibration](#your-first-calibration)
- [After the calibration](#after-the-calibration)
- [Using REW (optional)](#using-rew-optional)
- [FAQ and troubleshooting](#faq-and-troubleshooting)
- [Third-party compatibility](#third-party-compatibility)
- [License](#license)
- [Support](#support)

## What PACE does

- Loads an Audyssey `.ady` file and detects the speaker layout.
- Calibrates on its own built-in engine, on your computer. Nothing is uploaded and REW is not needed for a normal run.
- Starts calibrating as soon as the ADY is loaded. Speaker and subwoofer cards fill in channel by channel.
- Lets you change the result live, with no new run: target curves, PEQ, Dialogue Enhancer, Audyssey filtering, Avoid SW polarity inversion, speaker polarity and crossovers.
- Writes one final ADY, a calibration report with the run log, and a configuration file you can reuse.
- Optionally imports your own REW measurements in place of the ADY's, and exports the results to REW.

## What you need

- A supported Denon or Marantz AVR.
- The Audyssey MultEQ Editor app, to export your `.ady` file and to load the final ADY into your AVR. PACE does not connect to your AVR.
- A web browser.
- Optional: Room EQ Wizard (REW) with its API server enabled, only to import your own measurements or export results.

Nothing else needs installing: PACE is one program that includes everything it uses, and Node.js is not needed.

## Install and start

Download the file for your computer from the [latest release](https://github.com/Navid-Collaboration/PACE-release/releases/latest):

| Computer | File | Start it |
| --- | --- | --- |
| macOS, Apple silicon | `PACE-macOS-arm64.zip` | Unzip, then double-click `PACE.app` |
| macOS, Intel | `PACE-macOS-x64.zip` | Unzip, then double-click `PACE.app` |
| Windows | `PACE-Windows-x64.zip` | Unzip into a folder of its own, then double-click `PACE.exe` |
| Linux | `PACE-Linux-x64.tar.gz` | Unpack, then run `PACE-Linux-x64/PACE` |

Each release also lists a `.sha256` file for every download. To check a download, compare its checksum with that file:

- macOS: `shasum -a 256 PACE-macOS-arm64.zip`
- Linux: `sha256sum PACE-Linux-x64.tar.gz`
- Windows: `certutil -hashfile PACE-Windows-x64.zip SHA256`

How PACE runs:

- PACE opens in your browser, with no Terminal or console window. If it cannot start, it says why in a message box.
- PACE can be open in only one browser tab at a time. If it asks, choose **Use PACE here** to close the other one.
- PACE shuts itself down a few seconds after its last browser tab closes, even in the middle of a calibration. **Shut down PACE** (bottom of the sidebar) shuts it down at once. Shut it down before you move or delete the folder you unzipped it into.
- Starting PACE again always starts fresh: any PACE that is still running is shut down first. To update, download the new file and start it.
- PACE keeps its settings and results in `~/Library/Application Support/PACE` on macOS, and next to the program on Windows and Linux (so give the Windows program a folder it can write to, not Program Files). Set `PACE_HOME` to use another folder.

### macOS first launch

macOS may block `PACE.app` the first time, because it is not signed with an Apple Developer ID.

1. Open `PACE.app`. If macOS blocks it, click **Done**.
2. Open **System Settings > Privacy & Security** and choose **Open Anyway** for `PACE.app`.
3. Confirm the prompt and open the app again.

If **Open Anyway** fails and macOS still blocks a download you trust, open Terminal, type `xattr -dr com.apple.quarantine`, press Space once, drag `PACE.app` into Terminal, and press Return. Then open `PACE.app` again. This removes the download quarantine flag from that app only. If macOS says the app is malware, stop and ask for help in the support thread.

### Windows first launch

Windows SmartScreen may warn about the unsigned `PACE.exe`. Choose **More info**, then **Run anyway**.

## Your first calibration

PACE shows seven sections in the sidebar. They go in order, but after the first run you can return to any of them.

### 1. Setup: load your ADY

Export an `.ady` file from the Audyssey MultEQ Editor app, then load it in **Setup**. PACE reads it, shows the detected layout (for example 5.1.4 with 10 channels) and starts calibrating by itself.

Check that the detected layout is the AVR setup you mean to calibrate. If it is not, stop and make sure you loaded the right file.

**Advanced** (in Setup) holds **Import REW measurements**, **Import configuration**, **Reset setup to defaults** and **Export ADY measurements**. **Import configuration** also loads a PEQ filter file.

### 2. Global: target curve and options

![Global: the target curve, global PEQ and calibration settings](images/global.png)

- **Target curve.** Without a curve of your own PACE uses its Auto Target Curve. **Load curve** loads one from a file; **Edit curve** opens the editor (see below).
- **Global PEQ** applies to all speakers.
- **Audyssey filtering** leaves the room-correction filter to the receiver instead of PACE.
- **Dialogue Enhancer** adds the center-channel boost and advance used by Audyssey's feature of the same name.
- **Avoid SW polarity inversion** keeps PACE from inverting a subwoofer to improve its blend.

All changes take effect on the results live.

### 3. Speakers and 4. Subwoofers

![A speaker card after the run](images/speaker-card.png)

Each speaker gets a card with its trim, distance and crossover, and one chart: the equalized **After** response and the **Target**, with **Before** and the EQ **Filter** dimmed behind them. The yellow vertical line marks the transition frequency of the Auto Target Curve, and the shaded area is the part of the range that is not equalized.

A speaker whose polarity may be reversed shows a warning with an **Invert** button.

![A subwoofer card](images/subwoofer-card.png)

Subwoofer cards also draw the system slope and the bass fill between it and the subwoofer target. With several subwoofers, the combined sub has the chart and each sub has its own card with its trim and distance.

**Sync** on a speaker's card edits speakers together: a curve or PEQ change on one reaches the others. The front three, the other ear-level speakers and the heights start synced. Open **Sync** to add or remove a speaker.

**Load curve** gives a card its own target curve. **Edit curve and PEQ** opens the editor:

![The Edit curve dialog](images/edit-curve.png)

- Drag a dot to change the level or frequency, double-click the line to add a dot, double-click a dot to remove it, and right-click a dot to type exact values.
- The round grips at both ends of the chart raise or lower the bass or treble along a smooth curve.
- **Undo**, **Redo** and **Reset** step through your edits; **Export curve** saves the curve as a `.txt` file.
- The PEQ list below the chart has **Add filter** and **Clear**. A filter's **On** box switches it off without deleting it.
- The chart redraws from PACE's answer a moment after each edit.

### 5. Tactile Transducer

If your receiver has a free subwoofer output, you can **Add** a tactile transducer here, with its own trim and distance, which are written to the ADY. If no output is free, this step is grayed out.

### 6. Crossovers

![Crossover override](images/crossover-override.png)

PACE picks a crossover for each speaker. To change one, drag the crossover line or its round handle. Every crossover your receiver supports is ready from the run and applies at once, with no new calibration. The chart shows the speaker, the low-passed subwoofer and their combined response and phase, and marks PACE's own pick.

### 7. Downloads

![Downloads: summary and files](images/downloads.png)

- **Optimized ADY**: the final ADY, made when you download it, with all your live edits included. You can rename it first.
- **Calibration report and log**: an HTML report of the run (target curve, PEQ, speaker settings, crossover choices) that ends with the full run log.
- **Configuration**: your setup, including crossovers you changed and speakers you inverted, which you can bring back later with **Import configuration** after loading the same ADY.
- **Export to REW**: sends the results to REW (optional, see below).

## After the calibration

Open the final ADY in the Audyssey MultEQ Editor app and transfer it to your AVR from there. Keep your original ADY and the generated files backed up before you change anything on the AVR.

Things worth knowing:

- Your edits stay live. Change a curve, a PEQ filter or a crossover and download again: the files always match what you see.
- Dynamic EQ is always written as off in the ADY. If you want it, switch it on at the AVR or in the MultEQ app.
- Back up your original ADY, the final ADY and your configuration file.

## Using REW (optional)

PACE never contacts REW while it calibrates. REW is only used to bring in your own measurements or to take results out:

- **Import REW measurements** (Setup > Advanced) calibrates from your own measurements in place of the ADY's. Name each measurement in REW by its channel and end with the mic position: `C0` for the main seat, then `C1`, `C2`.
- **Export to REW** (Downloads) clears the measurements in REW, after asking you, and then sends the calibrated results for review. Save any REW measurements you want to keep first. The responses are shown with 1/6 octave smoothing; filters and target curves are not smoothed.

For either, open REW and enable its API server (PACE looks for it at `http://localhost:4735`). Target curves are set in PACE, not in REW: PACE ignores REW's house curve and leaves it cleared.

On macOS, App Nap slows REW down whenever its window is behind others, which makes an import take much longer. To turn it off for REW only, run this in Terminal, then quit and reopen REW:

```bash
defaults write roomeqwizard.launcher NSAppSleepDisabled -bool YES
```

To restore the macOS default, run the same command with `NO` at the end and restart REW.

## FAQ and troubleshooting

**PACE did not open in my browser.** Open `http://127.0.0.1:8765/prototype/pace-ui/index.html?fetchMode=proxy` yourself. If PACE could not start at all it shows a message box with the reason.

**It says PACE is open in another tab.** PACE can be open in one tab or window at a time. Choose **Use PACE here** to close the other one.

**macOS or Windows blocks the app.** See the first-launch steps above.

**PACE says it cannot start because it is in a zip or a folder it cannot write to.** Unzip it into a folder of your own (not inside the zip, and not Program Files) and start it from there.

**The detected speaker layout is wrong.** Stop before using the result. Confirm the ADY came from the AVR setup you want to calibrate. If the layout is still wrong, report it (see Support) with the AVR model, the layout you expected and what PACE detected.

**PACE says the ADY or a configuration does not match.** Make sure you loaded the intended file from the MultEQ Editor app. A configuration only applies to the speaker layout it was saved with.

**The REW import is very slow on macOS.** Turn off App Nap for REW (see [Using REW](#using-rew-optional)).

**PACE cannot reach REW.** Open REW, enable its API server, keep REW open and try again. This only matters for import and export.

**How do I update PACE?** Download the newest file for your computer from the [latest release](https://github.com/Navid-Collaboration/PACE-release/releases/latest) and start it. Any older PACE that is still running is shut down first. Finish an active calibration before you do.

**Where are the report and log?** On the **Downloads** section: the report ends with the full run log.

**What should I back up?** Your original ADY, the final ADY, your configuration file, and any report you want to keep.

## Third-Party Compatibility

PACE is independent software and is not affiliated with or endorsed by:

- Denon
- Marantz
- Audyssey
- Sound United
- Masimo Consumer
- Room EQ Wizard (REW)

PACE is designed to interoperate with publicly available calibration workflows and compatible AVR products.

All trademarks remain the property of their respective owners.

## License

PACE is proprietary software. Personal use is permitted under the terms of the [EULA](EULA.md).

Redistribution, resale, modification, reverse engineering, and derivative works are prohibited unless expressly authorized in writing.

## Support

Questions and discussion: the [PACE thread on AVS Forum](https://www.avsforum.com/threads/pureeq-audyssey-calibration-engine-pace.3356515/).

Use GitHub Issues on this repository for bug reports and feature requests.

Keep your original ADY files and generated outputs backed up before making AVR changes.
