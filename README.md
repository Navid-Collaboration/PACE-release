# PACE

PACE is a guided room calibration application for Denon and Marantz AVRs that brings Audyssey, REW, and advanced calibration features together in a single workflow. It's built for enthusiasts who want a repeatable, REW-assisted calibration process with fine-grained control.

Import an Audyssey-generated `.ady` file, prepare REW measurements, select user-defined options, refine the calibration, and generate a ready-to-load ADY—all without juggling multiple tools.

**[Download the latest release](https://github.com/Navid-Collaboration/PACE/releases/latest)**: one file for macOS (Apple silicon or Intel), Windows, or Linux. Nothing else to install: double-click it and PACE opens in your browser.

## Key Features

### Guided Workflow
- Import and validate Audyssey `.ady` files
- Automatic speaker layout detection
- Calibration readiness checks
- Recent ADY recall and reusable calibration setups

### Calibration Controls
- Target curve and PEQ management
- Post-calibration XO Override

### REW Integration
- Measurement preparation
- REW workspace export

### Outputs
- Final ADY and XO Override ADY files
- Calibration reports and logs

## Before You Start

You need:

- A supported Denon or Marantz AVR
- The Audyssey MultEQ Editor app to export your `.ady` file and load the final ADY into the AVR
- Room EQ Wizard (REW) with its API server enabled
- A local browser

See the [Installation Guide](INSTALL.md) for setup details, including the REW settings PACE needs.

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
