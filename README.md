# PACE

PACE is a cross-platform room calibration application for Denon and Marantz AVRs, providing an integrated ADY-to-REW workflow, advanced calibration controls, and post-calibration analysis tools.

PACE helps home theater users move from an Audyssey calibration file to a reviewed, generated ADY output with a guided workflow, REW integration, reusable configuration files, and post-calibration review tools.

## Key Features

- Guided workflow for `.ady` files exported from the Audyssey MultEQ Editor app or compatible MultEQ app.
- REW integration for measurement preparation, calibration, and workspace export.
- Automatic speaker layout detection and calibration readiness checks.
- Recent ADY recall and local ADY caching for faster repeat sessions.
- Save and reload calibration setups using `.pace-config.json`.
- Per-speaker-group target curves, PEQ management, and crossover controls.
- Pre-calibration crossover overrides.
- Post-calibration XO Override for crossover changes without rerunning a full calibration.
- Final ADY and Override ADY downloads.
- Calibration reports, logs, generated artifacts, and REW `.mdat` workspace export.

## Supported Platforms

PACE is distributed as ZIP packages for:

- macOS
- Windows
- Linux

Available downloads:

- `PACE-macOS.zip`
- `PACE-Windows.zip`
- `PACE-Linux.zip`

**[Download the latest release](https://github.com/Navid-Collaboration/PACE/releases/latest)**

## Before You Start

You need a supported Denon or Marantz AVR, a supported `.ady` file, Room EQ Wizard (REW) with its API server enabled, Node.js LTS, and a local browser. See the [Installation Guide](INSTALL.md) for setup details, including the REW settings PACE needs.

## Documentation

- **[Installation Guide](INSTALL.md)** — Installing PACE and configuring prerequisites.
- **[Getting Started](GETTING_STARTED.md)** — Your first calibration workflow.
- **[FAQ](FAQ.md)** — Common questions and troubleshooting.
- **[Changelog](CHANGELOG.md)** — Version history.
- **[License](EULA.md)** — End User License Agreement.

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

Use GitHub Issues on this repository for bug reports, questions, and feature requests.

Keep your original ADY files and generated outputs backed up before making AVR changes.
