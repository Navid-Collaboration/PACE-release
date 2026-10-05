# Changelog

## PACE v1.1

### Calibration and ADY Output

- Improved calibration and final ADY compatibility for supported Denon and Marantz receiver configurations, including combined-subwoofer setups.
- Improved microphone-calibration handling for supported receivers that require it.
- Corrected final distance and subwoofer target writeback in affected configurations.

### Workflow

- Verified that Custom XO preserves locked crossover groups while unlocked groups continue through automatic selection.
- REW Import continues to show the validated source-measurement count while calibration creates additional REW traces.

### Validation and Packaging

- Validated SR8015 and X3600H calibration/ADY workflows and a mixed locked/unlocked Custom XO run.
- Rebuilt macOS, Windows, and Linux ZIP packages with packaged-runtime checks.

## PACE v1.0

### Highlights

- First public release of PACE.
- Provides a guided ADY-to-REW calibration workflow for Denon and Marantz AVRs.
- Includes advanced calibration controls, post-calibration reporting, and XO Override tools.

### Calibration Workflow

- Maintains the guided ADY-to-REW workflow.
- Preserves final ADY generation, calibration reporting, REW workspace export, and XO Override workflow.

### Packaging

- Provides rebuilt macOS, Windows, and Linux ZIP packages.
- Includes validation for packaged application startup and run-stage UI behavior.

### Distribution

- Distributed as proprietary binary packages with public documentation and checksums.
