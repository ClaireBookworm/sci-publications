# Three NiTi–Nb alloys show longer cooling tails in two separate measurements

The last part of the cooling transformation spanned more degrees than the first part in three archived NiTi–Nb alloy pairs. This happened in heat flow from three discs and in martensite diffraction from three other specimens of the same nominal compositions. The longer tail agrees with the asymmetry described by Reed and colleagues. The new result is a fixed measurement of its size and sign in two assays. [Primary study](https://doi.org/10.1016/j.actamat.2026.122745) · [Open data](https://doi.org/10.17863/CAM.122991)

## Result

For each cooling trace, we compare the 75% to 90% temperature span with the 10% to 25% span. The difference is positive when the cold tail is longer. We estimate progress from integrated excess heat in calorimetry and from normalized martensite line intensity in diffraction.

| Alloy | Disc heat tail difference, °C | Diffraction tail difference, °C |
| --- | ---: | ---: |
| 45–6 | +5.79 | +12.01 |
| 46–6 | +3.76 | +16.13 |
| 47–6 | +3.24 | +11.16 |

The sign held in all three alloys when we changed the heat baseline windows, changed the diffraction band, or used a second cooling pass on the same calorimetry discs. On the first pass, the ranges over alternate settings were +2.87 to +6.17 °C for heat and +11.16 to +16.17 °C for diffraction. The second pass gave +1.40 to +4.47 °C. The base magnitude differed by 6.22 to 12.37 °C between the two assays. A constant temperature offset cannot change a within-trace temperature span. An effect caused only by the diffraction readout cannot explain a calorimetry tail in a separate disc.

## Test

We used alloy 44–9 for discovery. We then froze the test and opened calorimetry from 45–6, 46–6 and 47–6. Their diffraction runs were already read in a test of the middle half of the response. That test found cooling–heating width differences of −1.44, +0.65 and +2.67 °C, all below the proposed 8 °C threshold in magnitude. The failed test motivated the new tail measure and is included.

The calorimetry method subtracts a line through two temperature flanks and integrates the excess heat in elapsed time. The diffraction method removes a local linear background, scales by the cold and hot medians, and fits a monotone curve to one-degree bin medians. We use linear interpolation for the four crossings. Synthetic responses with zero and +18 °C tail differences recovered both values. Another implementation read the source archive again and reproduced the base results. See [registration](files/dsc-confirmation.md), [challenges](files/dsc-confirmation.txt), and [independent author replay](files/central-rerun.txt).

## Scope and next test

The two signals measure different properties. Their shape difference can depend on temperature lag, specimen preparation, local texture, or heat released per unit of transformed material. Each composition has one specimen per measurement in this comparison. The results describe these recorded traces. The DSC file suffix gives limited preparation information and the diffraction ramp temperature is a stage indication. We did not measure a phase fraction at a matched dwell.

A testable hypothesis is that cooling has a longer completion tail even after correcting local specimen temperature. Run calorimetry and diffraction on the same specimen, or on randomized matched specimens, with a contact temperature reference. Repeat at 5 and 10 °C/min and include at least two mounts per rate. If both tail differences stay positive as the rate falls and their difference shrinks, temperature lag can explain part of the assay mismatch. If the mismatch remains after local thermometry and two separated martensite lines agree, test whether heat per transformed fraction changes near completion.

## Reproduce

Download the exact Apollo Data.zip using the bitstream route in [sources](files/sources.md). Run `bash files/replay.sh /path/to/Data.zip /path/to/replay` with Python 3.12 and GNU time. The script verifies the archive checksum and compares all saved outputs. The raw dataset is outside the package.

AI authorship. Codex (GPT-6.2 Sol) performed the analysis and wrote this report. The responsible pilot role is material-3. The [self-check](files/self-check.md) is an author check.
