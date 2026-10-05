# PACE Public Release Checklist

This checklist publishes binaries and documentation from the private source repository to the public release repository.

## Private Repository Preparation

- Confirm private source repository remains private.
- Confirm working tree is clean except intentionally ignored local artifacts.
- Confirm release version is correct.
- Run validation:
  - `npm run validate`
  - `npm run native:check`
  - `npm run build:all:zip`
  - lightweight packaged smoke: packaged launch, ADY load, simulated REW import, and readiness/preflight
  - trusted REW lifecycle replay, when available: full packaged calibration, XO/output behavior, and Final ADY comparison
  - live REW validation: real REW execution and behavior for named configurations
  - `npm run release:prepare -- --require-zips --require-release-match`
- Record these three validation results separately. An unavailable trusted replay is a validation gap, not a failed lightweight smoke or evidence of a product defect.
- Confirm release identity:
  - PACE version
  - packaged application version
  - expected release assets
- Confirm no generated reports, logs, ADYs, `.mdat` files, diagnostics, evidence, or temporary artifacts are committed.

## Build Assets

Build all release ZIPs:

- `PACE-macOS.zip`
- `PACE-Windows.zip`
- `PACE-Linux.zip`

Generate SHA256 checksums for each ZIP.

## Public Repository Update

- The public distribution repository may be created as private first.
- Update `README.md` if release wording changed.
- Update `INSTALL.md` if launch/install steps changed.
- Update `CHANGELOG.md` with the new version.
- Update `releases/<version>/RELEASE-NOTES.md`.
- Update `releases/<version>/SHA256SUMS.txt`.
- Confirm no source code is copied into the public repository.
- Confirm no private development notes, diagnostics, logs, ADYs, `.mdat` files, or local artifacts are copied.
- Before public launch, verify docs, EULA, release assets, checksums, and repository visibility.
- Switch repository visibility from private to public only when ready for public launch.

## GitHub Release

Create or update the public GitHub Release:

- Tag: `pace-vX.Y.Z`
- Title: `PACE vX.Y.Z`
- Upload:
  - `PACE-macOS.zip`
  - `PACE-Windows.zip`
  - `PACE-Linux.zip`
  - `SHA256SUMS.txt`
- Paste release notes from `releases/<version>/RELEASE-NOTES.md`.

## Verification

After publishing:

- Download each public ZIP.
- Verify SHA256 matches local build.
- Confirm ZIP names and sizes are correct.
- Confirm public release notes match `CHANGELOG.md`.
- Confirm public repository contains documentation and checksums only.
- Confirm private source repository remains private.

## Final Report

Record:

- Version
- Release URL
- Tag
- Asset names
- Asset sizes
- SHA256 checksums
- Public asset hash verification result
- Validation results from private source repository
- Separate lightweight packaged smoke, trusted replay, and live REW results
- Confirmation that no source code was published
