# PACE FAQ

## Installation and Launch Problems

For start-up, REW API, browser, and macOS or Windows security problems, see [Common Installation Problems](INSTALL.md#common-installation-problems).

For the REW measurement limit, see [REW Setup](INSTALL.md#rew-setup).

## Why Is the REW Import So Slow on macOS?

macOS App Nap slows REW down whenever its window isn't in front. Turn App Nap off for REW once (see [macOS: turn off App Nap for REW](INSTALL.md#macos-turn-off-app-nap-for-rew)), restart REW, and imports run at full speed even when REW is minimized.

## PACE Says the ADY Is Wrong

PACE validates loaded ADY files against the current setup and saved configuration.

If PACE warns that the ADY does not match, confirm that you loaded the intended file exported from the Audyssey MultEQ Editor app.

## PACE Shows the Wrong Speaker Layout

Stop before running calibration.

Confirm that the loaded ADY came from the AVR setup you intend to calibrate. If the layout still appears wrong, open a GitHub Issue with the AVR model, expected layout, and what PACE detected.

## How Do I Update PACE?

Download the newest file for your computer from the [latest release](https://github.com/Navid-Collaboration/PACE/releases/latest) and open it in place of the old one: on macOS, replace `PACE.app`; on Windows and Linux, put the new file where the old one was so it keeps your settings. Keep your original ADY files and generated outputs backed up.

## Where Are Reports Stored?

After calibration completes, the PACE completion screen provides access to the calibration report, run log, generated artifacts, Final ADY, and any generated Override ADY.

Use the download buttons on the completed-run screen to save the files you want to keep.

## What Is XO Override?

XO Override is a post-calibration tool for adjusting crossover choices without rerunning the full calibration.

After calibration completes, you can choose different crossover values, apply the override, generate an Override ADY, and download it.

## What Should I Back Up?

Keep backups of:

- Original ADY files
- Final ADY files
- Override ADY files
- `.pace-config.json` configuration files
- Calibration reports and REW workspace exports you want to retain
