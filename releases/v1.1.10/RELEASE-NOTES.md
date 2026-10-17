# PACE v1.1.10

PACE v1.1.10 refines crossover selection and directional subwoofer handling. It also makes crossover decisions easier to interpret and clarifies how to shut down PACE on Windows.

## What's improved

- PACE can consider lower crossovers where the subwoofer range permits. When a higher crossover improves the score only slightly, selection favors the lower option.
- Directional subwoofer alignment now uses the available subwoofer bandwidth.
- Crossover decision views and reports show the score threshold each candidate needed to exceed and the threshold after an accepted candidate.
- On Windows, closing the browser tab leaves PACE running. Use **Exit PACE** before moving or deleting the extracted folder. The same reminder appears beside the Exit button and in the first-run guide.
- The macOS first-run guide now uses the correct **Exit PACE** button name.

## Downloads

- `PACE-macOS.zip`
- `PACE-Windows.zip`
- `PACE-Linux.zip`

The authoritative SHA-256 checksums are in [`releases/v1.1.10/SHA256SUMS.txt`](https://github.com/Navid-Collaboration/PACE/blob/main/releases/v1.1.10/SHA256SUMS.txt).
