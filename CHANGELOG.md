# Changelog

## PACE v1.1.11

- Refined subwoofer timing and crossover selection. Crossovers and subwoofer delays may differ from v1.1.10 on the same measurements.
- Used finer smoothing when evaluating measured levels and alignment.
- Made **Load Configuration File** easier to find with the same gold styling as the PEQ controls once an ADY is loaded.

## PACE v1.1.10

- Refined crossover selection: PACE can consider lower crossovers where the subwoofer range permits and favors the lower option when a higher crossover improves the score only slightly.
- Updated directional subwoofer alignment to use the available subwoofer bandwidth.
- Clarified crossover decision explanations and the score threshold shown for each candidate.
- Added a Windows reminder that closing the browser tab leaves PACE running; use **Exit PACE** before moving or deleting its folder.
- Corrected the macOS first-run instruction to use the **Exit PACE** button label.

## PACE v1.1.9

- Clarified the run log for two-subwoofer systems: it now distinguishes the combined calibration channel from the physical subwoofer levels written to the receiver.
- Focused the subwoofer PEQ preview on 0–250 Hz, with a clearer enlarged view and a note when active filters above 250 Hz are outside the graph.
- Calibration calculations and ADY output are unchanged from v1.1.8.

## PACE v1.1.8

- Refined subwoofer level and timing decisions around the main listening position, including directional bass alignment and crossover selection.
- Clarified receiver trim-limit notices for combined and individual subwoofer levels in the completion screen, run log, and report.
- Renamed the Run controls to distinguish reviewing the setup from starting calibration.
- Prompts for a fresh REW import from the selected ADY when revising a completed run.
- Closed the Windows launcher console after startup and clarified REW setup order, including target-curve selection.
- Corrected final ADY and post-calibration XO Override output in affected configurations.

## PACE v1.1.7

- Fixed a misleading macOS startup error when opening a new PACE app while an older PACE session is running. The new app closes the previous session cleanly before opening. Calibration behavior and ADY output are unchanged.

## PACE v1.1.6

- Fixed a misleading macOS startup error when reopening v1.1.6 while a v1.1.6 session is already running. Calibration behavior and ADY output are unchanged.

## PACE v1.1.5

- Added a macOS app launcher that opens PACE without a persistent Terminal window, plus clearer first-run instructions for the unsigned app.
- Improved PEQ import and editing. All Speakers and individual speaker filters are exclusive; mixed imports ask which set to keep. Subwoofer filters remain independent.
- Allowed configuration changes after measurement import, with a revised run using the updated settings.
- Added a descriptive final ADY filename option and clarified where to download the complete calibration package and report.
- Improved layout in the speaker customization and completion views, including live-log readability at narrow widths.
- Added an import-source label and prominent receiver trim-limit notices. The report now shows individual subwoofer values.

## PACE v1.1.4

- Improved XO optimizer reporting with clearer score terminology and crossover decision explanations. Displayed scores are rounded for readability; selection still uses full precision. Calibration behavior and ADY output are unchanged.

## PACE v1.1.3

- Improved package integrity and release hardening. Calibration behavior and output are unchanged from v1.1.2.

## PACE v1.1.2

- Fixed XO Override export after calibration. Calibration calculations and normal Final ADY output are unchanged.

## PACE v1.1.1

### Crossover Reports

- Corrected on-screen and downloadable explanations of crossover selections. Candidate scores are now identified as recorded average summed SPL, with the best prior score and each candidate's evaluation band shown accurately.
- Clarified that an equal score leaves the earlier candidate selected and that score margins across different evaluation bands are not direct like-for-like comparisons.
- Show Custom XO selections as user overrides, without automatic-selection rationale.
- Removed outdated Response Error, threshold-tightening, and Selection Confidence wording from crossover explanations.

Calibration calculations and selected crossovers are unchanged.

## PACE v1.1

### Calibration and ADY Output

- Improved calibration and final ADY compatibility for supported Denon and Marantz receiver configurations, including combined-subwoofer setups.
- Improved microphone-calibration handling for supported receivers that require it.
- Corrected final distance and subwoofer target writeback in affected configurations.

### Workflow

- Verified that Custom XO preserves locked crossover groups while unlocked groups continue through automatic selection.
- REW Import continues to show the validated source-measurement count while calibration creates additional REW traces.

### Validation and Packaging

- Validated SR8015 and X3600H calibration workflows, including a run that mixes locked and unlocked Custom XO groups.
- Rebuilt macOS, Windows, and Linux ZIP packages.

## PACE v1.0

Initial release. Superseded by v1.1.
