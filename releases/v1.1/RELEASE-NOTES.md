# PACE v1.1

PACE v1.1 improves calibration reliability and final ADY compatibility across supported Denon and Marantz receiver configurations.

## Highlights

- Improved combined-subwoofer handling and microphone-calibration behavior for supported receivers.
- Corrected final ADY distance and subwoofer target writeback in affected configurations.
- Custom XO continues to preserve locked crossover groups while unlocked groups continue through automatic selection.
- REW Import keeps the validated source-measurement count visible as calibration creates additional REW traces.

## Validation

The SR8015 and X3600H calibration and final ADY workflows, along with a mixed locked/unlocked Custom XO run, were validated with live REW. The lightweight macOS packaged smoke passed launch, ADY load, simulated REW import, and readiness/preflight. A full packaged lifecycle replay for this release has not been established; this is a validation gap, not an observed product failure. All three packages passed runtime parsing, ZIP integrity, and independence checks; macOS and Linux launcher preflights passed on macOS.

## Downloads

- `PACE-macOS.zip`
- `PACE-Windows.zip`
- `PACE-Linux.zip`

Each ZIP has a matching `.sha256` checksum file. The same checksums are recorded in `releases/v1.1/SHA256SUMS.txt`.
