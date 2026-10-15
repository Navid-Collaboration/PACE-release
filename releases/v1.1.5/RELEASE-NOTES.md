# PACE v1.1.5

PACE v1.1.5 improves the calibration workflow and macOS launch experience.

- On macOS, open `PACE.app` without keeping a Terminal window visible. The app is unsigned; follow the **Open Anyway** steps in [INSTALL.md](https://github.com/Navid-Collaboration/PACE/blob/main/INSTALL.md) if macOS blocks the first launch.
- Change PEQ filters and other supported settings after importing measurements, then revise and rerun calibration without importing the same measurements again.
- All Speakers (Except SW) filters and individual speaker filters are exclusive. If an imported file contains both, PACE asks which speaker-filter set to keep. Subwoofer filters are kept separately.
- Choose a descriptive filename for the final `.ady` download. The final ADY still downloads automatically; use **Download Complete Package** for the calibration report, REW workspace, and run log.
- Improved speaker-card spacing, completion layout, and live-log readability.
- The readiness view and report identify whether the REW measurements came from PACE's assisted import. Completion and report views show when a channel level reached the receiver's hardware limit, and the report lists individual subwoofer values.

## Downloads

- `PACE-macOS.zip`
- `PACE-Windows.zip`
- `PACE-Linux.zip`

The authoritative SHA-256 checksums are in [`releases/v1.1.5/SHA256SUMS.txt`](https://github.com/Navid-Collaboration/PACE/blob/main/releases/v1.1.5/SHA256SUMS.txt).
