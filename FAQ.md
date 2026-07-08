# PACE FAQ

## Node.js Is Missing

PACE requires Node.js LTS before launch.

Install Node.js LTS from https://nodejs.org/, then run the PACE launcher again.

## REW API Is Not Working

Open REW and enable the REW API server before launching PACE.

If PACE still cannot connect, restart REW, confirm the API server is enabled, then relaunch PACE.

## Browser Did Not Open

Open the URL shown in the terminal manually. By default, PACE uses:

```text
http://127.0.0.1:8765/app/index.html?fetchMode=proxy
```

## I Closed the Terminal

Closing the terminal or console window stops PACE.

Run the launcher again and keep the terminal or console window open while using PACE.

## REW Hit a Measurement Limit

Before using PACE, open **REW Preferences > View** and set **Maximum measurements** to `1000`.

PACE can create many measurements during calibration and analysis, so this setting helps REW retain large sessions.

## PACE Says the ADY Is Wrong

PACE validates loaded ADY files against the current setup and saved configuration.

If PACE warns that the ADY does not match, confirm that you loaded the intended file exported from the Audyssey MultEQ Editor app or compatible MultEQ app.

## PACE Shows the Wrong Speaker Layout

Stop before running calibration.

Confirm that the loaded ADY came from the AVR setup you intend to calibrate. If the layout still appears wrong, open a GitHub Issue with the AVR model, expected layout, and what PACE detected.

## How Do I Update PACE?

Download the newest ZIP package for your operating system from the GitHub Releases page.

Unzip the new package and run its launcher. Keep your original ADY files and generated outputs backed up.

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
