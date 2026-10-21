# Getting Started

This guide walks a new PACE user through their first calibration workflow after installation.

## Typical Workflow

```text
Launch PACE
->
Load ADY
->
Review speaker layout
->
Prepare/import REW measurements
->
Review readiness
->
Run calibration
->
Download Final ADY
->
Load the ADY into your AVR with the MultEQ app
->
Optional: review report, export REW workspace, apply Post-calibration XO Override, download Override ADY
```

## 1. Launch PACE

Start PACE using the launcher for your platform. The macOS app and Windows launcher do not need a persistent Terminal or console window. Keep a Linux or macOS diagnostic command-launcher window open while using that launcher.

PACE opens in your browser at a local address.

## 2. Load ADY

Load a supported `.ady` file exported from the Audyssey MultEQ Editor app.

PACE reads the file, detects the speaker layout, and prepares the calibration workflow.

## 3. Review Speaker Layout

After loading the ADY, confirm that PACE detected the expected speaker layout and channel count.

Do not continue if the detected layout does not match the AVR setup you intend to calibrate.

## 4. Prepare and Import REW Measurements

PACE guides the ADY-to-REW workflow and imports the measurements needed for calibration.

If REW already contains exactly the measurements for this ADY, PACE recognizes them as soon as the ADY loads and skips the import.

Keep REW open while this runs. On macOS, turn off App Nap for REW first ([how](INSTALL.md#macos-turn-off-app-nap-for-rew)); otherwise the import slows down a lot whenever REW isn't the front window.

## 5. Customize (Optional)

The **Customize** step holds the global calibration settings (Audyssey filtering, Dialogue Enhancer, Avoid SW Polarity), per-speaker custom target curves, and the PEQ editor.

Use **Load configuration** to restore a saved setup, and **Save configuration** to keep the current one. Save becomes available once something differs from the defaults.

## 6. Review Readiness

PACE shows readiness indicators before calibration begins. Review warnings or missing items before starting the run.

This step helps prevent using the wrong ADY, wrong speaker layout, missing measurements, or incomplete configuration.

## 7. Run Calibration

When PACE reports that the setup is ready, select **Review & Start…**. Check the pre-flight review, then select **Start Calibration** to begin.

The live status and log show progress during long-running stages.

If you choose **Revise and rerun** after a completed run, PACE returns to REW Import and explains that the source measurements need to be reloaded. Select **Prepare and import REW measurements** to import them from the selected ADY before starting again.

## 8. Download Final ADY

When calibration completes, download the Final ADY and review the completed-run screen.

Keep the original ADY and generated ADY backed up before applying any file to your AVR.

## 9. Load the ADY into Your AVR

PACE does not connect to your AVR. Open the Final ADY in the Audyssey MultEQ Editor app and transfer it to your AVR from there.

If you generate an Override ADY later, load it the same way.

## Optional Post-Calibration Tools

### Calibration Report

PACE generates a report summarizing the run, speaker layout, selected options, crossover decisions, confidence indicators, generated outputs, and available downloads.

### REW Workspace Export

After calibration, PACE can export the REW workspace as an `.mdat` file for later review.

### Post-Calibration XO Override

XO Override lets you adjust crossover choices after calibration without rerunning the full calibration. It is the one place to choose crossovers, and it offers the crossover values your receiver supports.

You can apply one or more crossover changes, generate an Override ADY, and download it from the completed-run screen.

## Recent ADY Recall and ADY Cache

PACE remembers recently used ADY files for faster reopening.

PACE also keeps a local cache of ADY data so previously used calibrations can reopen quickly.

## Configuration Files

PACE can save and reload calibration setups using `.pace-config.json` files, from the **Customize** step.

Configuration files are layout-aware. PACE validates that a configuration matches the loaded ADY and speaker layout before applying it.

## Target Curves

PACE supports per-speaker-group custom target curves.

Target curve files are validated before calibration so invalid or mismatched files can be corrected before the run starts.

## PEQ Management

PACE supports PEQ import and management as part of the calibration workflow.

Review imported PEQ data before running calibration.

## Reports and Artifacts

After calibration, PACE provides access to:

- Final ADY
- Override ADY, if generated
- Calibration report
- Run log
- Generated artifacts
- REW workspace export
