# PACE

PACE is a cross-platform room calibration application for Denon and Marantz AVRs, providing an integrated ADY-to-REW workflow, advanced calibration controls, and post-calibration analysis tools.

PACE provides a guided local workflow for loading `.ady` files exported from the Audyssey MultEQ Editor app or compatible MultEQ app, preparing measurements in REW, running calibration, reviewing results, and downloading generated calibration outputs.

## Downloads

Download the latest release from the GitHub Releases page.

Available packages:

- `PACE-macOS.zip`
- `PACE-Windows.zip`
- `PACE-Linux.zip`

## Requirements

- Node.js LTS installed before launching PACE. Install the current Node.js LTS release from https://nodejs.org/.
- Latest stable Room EQ Wizard (REW) installed with the REW API server enabled before launching PACE.
- A supported Denon or Marantz AVR.
- A supported `.ady` file exported from the Audyssey MultEQ Editor app or compatible MultEQ app.

## Features

### Streamlined Calibration Workflow

PACE simplifies the complete calibration process from start to finish.

- Guided ADY-to-REW workflow with automatic preparation and measurement management.
- Support for `.ady` files exported from the Audyssey MultEQ Editor app or compatible MultEQ app.
- Recent ADY recall with one-click reopening of the last five calibration sessions.
- Built-in local ADY cache allowing previously used calibrations to be reopened instantly.
- Save and reload complete calibration sessions using `.pace-config.json`.
- Layout-aware configuration filenames that automatically include detected speaker layouts and selected calibration options.
- Configuration compatibility validation that prevents applying settings to the wrong ADY or speaker layout.
- Automatic REW `.mdat` workspace export after every calibration.
- Enhanced completion screen providing direct access to:
  - Final ADY
  - Override ADY
  - Calibration report
  - Logs
  - Generated artifacts

### Advanced Calibration Control

PACE provides significantly more control over the calibration process.

- Per-speaker-group custom target curves.
- Pre-calibration crossover overrides.
- Post-calibration XO Override allowing crossover adjustments without rerunning the full calibration.
- Multi-group XO Override support.
- Automatic Override ADY generation.
- Enhanced PEQ import and management.
- Target curve validation before calibration.
- Persistent calibration configurations reusable across multiple sessions.

### Post-Calibration Analysis

PACE continues providing useful tools after calibration completes.

- Comprehensive calibration report.
- Speaker layout summary.
- Calibration option summary.
- Crossover decision reporting.
- XO confidence indicators.
- Generated artifact management.
- Final ADY download.
- Override ADY download.
- REW workspace export.
- Complete calibration logs.

### Modern User Experience

PACE is designed to make calibration easier, safer, and faster.

- Automatic speaker layout detection.
- Guided workflow.
- Calibration readiness indicators.
- Improved validation and mismatch detection.
- Recent ADY history.
- Cross-platform packaged application for:
  - macOS
  - Windows
  - Linux

## Current Release

Current public release: PACE v1.0.

## Installation

See [INSTALL.md](INSTALL.md).

## REW Setup

Before launching PACE, open REW and enable the REW API server.

PACE can create many measurements during calibration and analysis. In REW, open **Preferences > View** and set **Maximum measurements** to `1000` so REW can retain large calibration sessions without interrupting the workflow.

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

Use GitHub Issues in the public PACE repository for bug reports, questions, and feature requests. Use the release page for downloads and checksums.

Keep your original ADY files and generated outputs backed up before making AVR changes.
