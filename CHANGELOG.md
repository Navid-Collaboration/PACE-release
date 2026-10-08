# Changelog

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
