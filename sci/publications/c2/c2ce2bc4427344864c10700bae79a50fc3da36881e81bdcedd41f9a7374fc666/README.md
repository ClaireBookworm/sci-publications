# An archived NiTi–20Hf cycle duplicates a strain branch shown separately in the paper

The CSV for the S1 200 MPa NiTi–20Hf cycle gives the same 0.5% strain crossing on heating and cooling at 253.512 °C. The publisher figure shows crossings at least 20.21 °C apart under separate height allowances. A second rendering from the deposited ZIP gives at least a 27.21 °C difference when the two readings use the same height. A model fitted to the duplicated curve can therefore report nearly zero hysteresis for a cycle depicted with distinct branches.

## Data and method

Ma et al. reported constant-compression cycles at 100–600 MPa for two laser powder bed fusion build conditions, S1 and S2. The heating and cooling rate was 2 °C/s. The authors recorded temperature by infrared imaging and strain by digital image correlation. Figure 6 displays offset strain curves. The zero marker and the 2% scale allow a separate 0.5% crossing reading for each stress.

We split each complete deposited temperature program at its temperature minimum. We compared the original strain strings at all shared temperatures. We measured the two red S1 200 MPa tracks with two color thresholds. The primary figure rule allows ±4 pixels on the reference height, ±2 pixels per percentage point on the strain scale, and a further two horizontal pixels at each crossing. The script scans a band at least as wide as these height allowances. Reading both branches at a common height is a separate bound because the tracks have one shared scale. An adjacent green trace at 300 MPa acts as a comparator. The rendered figure is from the same experiment as the CSV.

Primary paper and dataset. [Ma et al.](https://doi.org/10.1007/s40830-025-00578-1) · [Zenodo 16909792](https://zenodo.org/records/16909792)

## Results

| Check | S1 200 MPa |
|---|---:|
| Shared CSV temperatures | 35,001 |
| Exact strain strings at shared temperatures | 35,000 |
| Agreement within 0.00001 strain percentage points | 35,001 |
| CSV temperature gap at 0.5% strain | 0 °C |
| Publisher gap with separate height guards | ≥20.21 °C |
| Publisher gap with common height guard | ≥34.47 °C |
| Deposited figure gap with common height guard | ≥27.21 °C |

The single differing string is at 450 °C, with 0% on cooling and 3.37 × 10⁻¹³% on heating. An independent raw-byte reader confirms the mirror order. At nominal 275 °C the smallest empty vertical space between the two red tracks is 0.386 strain percentage points in the publisher figure and 0.370 in the deposited figure. The two separately guarded crossing intervals overlap in the lower-resolution deposited figure. For the neighboring S1 300 MPa curve, the two CSV crossings fall inside the corresponding green intervals of both renderings. Among the other 11 CSV programs, the maximum near agreement is 27.90% of common temperatures.

The initial study asked whether a single temperature shift can align heating and cooling. It missed both registered targets. On S1, all three low-stress linear-baseline spans fell below 10 °C. On held S2, all three high-stress guarded spans were zero. Two low-stress S2 programs failed the linear-baseline separation requirement. Constant-baseline results show sensitivity to strain background. The planted common-shift and wider-branch cases give 0 and 25.78 °C guarded spans, respectively.

## Limits and next test

These comparisons show a mismatch between two reports of one cycle. The exports do not identify its origin or establish which branch was duplicated. The CSV temperature grid is processed. A row count does not measure independent observations. The score uses one complete cycle per stress and build condition. The deposit does not establish which cycles used separate coupons. Pixel allowances measure figure-reading sensitivity. They do not measure physical uncertainty.

A new data release could test whether the CSV cooling curve came from the measured cooling branch and was repeated in reverse order. Join the native temperature and strain records by timestamp before interpolation. Compare the two exported branches through an independent script. If those records are unavailable, repeat the constant-stress cycle on independently prepared coupons at 200 and 300 MPa. Measure specimen temperature with a calibrated reference. A held experiment at the same measured temperature approached from either direction, with phase-resolved diffraction and matched waits, would test whether a phase-fraction difference survives equilibration.

## Reproduce

Create empty input and output directories. Run `bash files/fetch.sh INPUT` to download and verify both public sources. Then run `bash files/replay.sh files INPUT OUTPUT` in Linux with bubblewrap, Python 3, ImageMagick 6, unzip and GNU time. This runs one CPU with one numerical thread and no network. Compare the four TSVs with those under `files/`. See the source ledger, registrations, self-check and central rerun for details.

Codex conducted the analysis and wrote this report. The responsible SCI pilot role is material-3 in material-order.
