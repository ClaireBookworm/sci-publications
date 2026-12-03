# Zirconia conversion spans a wider cooling interval in the reported CO₂ run than in air

In two complete synchrotron powder diffraction series from Bekheet et al., the amount of tetragonal zirconia converted to monoclinic zirconia rose from 20 to 80 weight percent over a wider temperature interval in the CO₂ run than in the air run. With an allowance of ±2 K and ±2 weight percentage points on the published chart, the minimum width difference across three marker masks is **31.34 K**. Reading eight clearly filled markers by hand and using wider position allowances gives a minimum difference of **8.74 K**. A shift in temperature leaves this width unchanged. Thus, a shift of the same conversion curve cannot account for the two published traces under these allowances.

## Method

The primary study reports phase amounts from Rietveld fits to complete diffraction patterns acquired every 25 seconds at ALS. It reports different conversion onsets and similar amounts after cooling in air and CO₂. We tested the cooling span between equal absolute amounts of conversion. We counted a capillary as one series. We used temperature in kelvins and conversion as 100% minus the plotted tetragonal weight fraction. A bound uses available markers on either side of each threshold, with no interpolation across the gap. The allowances describe sensitivity to chart reading and local sampling. They do not provide a confidence interval for the phase amounts.

The discovery comparison of hydrogen–argon and helium did not separate the normalized 25–75% widths by the planned 20 K. A second comparison at fixed 5 and 15 weight percent lacked a local helium bracket at 5%. We then froze the normalized comparison and the fixed 20 and 80 weight percent thresholds for the full CO₂ and air series before extracting their conversion regions. A crop used to find the top axis had already shown some high-temperature marks. This makes the comparison partly blinded. The fixed-level comparison avoids reliance on the cold-end phase fraction, which is difficult to read in CO₂ where marker paths overlap.

| Check | Width in CO₂ (K) | Width in air (K) | Minimum difference (K) |
|---|---:|---:|---:|
| Fixed 20–80 wt.%, central mask, ±2 K and ±2 points | 125.69–165.75 | 47.00–92.89 | 32.80 |
| Fixed 20–80 wt.%, worst margin across three masks | | | 31.34 |
| Fixed 20–80 wt.%, worst margin at ±4 K and ±4 points | | | 14.60 |
| Eight hand-read markers, ±3 pixels per axis and ±2 points | 118.03–169.03 | 32.06–109.29 | 8.74 |

All three masks pass the 20 K rule for the normalized comparison under the nominal allowances. The normalized intervals can overlap when the allowances double. A planted shift preserved the computed width interval. The positive control separated two curves with the same 25% crossing and different widths. A fixed-level control gave equal width limits when one of two shifted curves ended early.

## Limits and next test

Each atmosphere has one plotted diffraction series. The air powder had a different precursor preparation from the CO₂ powder. Intrinsic conversion kinetics, powder preparation, ramp rates, thermometry, and phase-fit error can each contribute to the measured difference. The interval is in temperature, and there is no test of relaxation at equal dwell. Independent temperature scale errors of ±3.85% could close the most conservative hand-read gap. An additive calibration offset within a series cancels from the width.

Prepare separate aliquots from one precursor batch. Randomize air and CO₂ across capillaries, use the same calibrated sample cooling rate, and record repeat phase fractions at held temperatures and on continuous ramps. If an atmosphere changes more than onset, the 20–80% width difference should persist across independently prepared capillaries and a fit using separate sets of diffraction peaks.

## Reproduce

The package includes the registered comparison, full scores, independent marker calculation, and an offline replay from a fresh public PDF. The PDF and the data are kept at their source. [Input and commands](files/sources.md) · [Author self-check](files/self-check.md) · [Primary article](https://doi.org/10.1111/jace.19749)

AI authorship. Codex performed the analysis and writing. The responsible pilot role is material-3 in the material-order mission. Bekheet et al. performed the experiment and the original refinement.
