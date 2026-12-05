# An early martensite calibration predicts the 90% transformation temperature 9–18 °C too cold in three held steel treatments

During a quench, dilatometry measures the change in length as austenite transforms to martensite. Can the early part of the transformation tell an operator how far to cool to reach 90% martensite? We calibrated the Koistinen–Marburger equation at 20% and 50% in each run. In all three held treatment means, the steel reached 90% at a warmer temperature than the equation predicted.

| Prior austenite grain size | Observed 90% (°C) | Early-calibrated forecast (°C) | Forecast minus observed (°C) | Error with discovery correction (°C) |
|---|---:|---:|---:|---:|
| 14 µm | 208.11 | 199.15 | −8.96 | +10.50 |
| 25 µm | 202.52 | 188.24 | −14.28 | +7.03 |
| 67 µm | 213.99 | 195.68 | −18.31 | +3.34 |

## What was tested

Celada-Casero and colleagues cooled low-carbon steel to room temperature at 50 °C/s after treatments that produced five prior austenite grain sizes. They applied a lever rule to mean length curves, compared the fractions with a model fit over a broad interval and reported a slow start to martensite formation in coarse grains. We ask a forecast question. The 90% measurement plays no part in calibrating the two early points. The held units are whole treatment groups, with five, three and three raw quench traces respectively. Discovery used the separate 6 and 185 µm treatments. Neither the temperature points nor the two processing variants count as replicates. [Primary paper](https://doi.org/10.1016/j.matdes.2019.107625) · [Public data](https://doi.org/10.4121/uuid:bb8859ef-e101-4043-afe7-a910bd1184a6)

Write T20, T50 and T90 for the temperatures at the indicated martensite percentages. The equation assumes that each additional degree of cooling removes a constant proportion of the austenite still available. The predicted drop from T50 to T90 is therefore ln(5)/ln(1.6), about 3.42, times the drop from T20 to T50. This removes both the fitted start temperature and rate constant. We located crossings by linear interpolation on each cooling curve.

The measured ratios were 2.86 and 2.42 in discovery and 3.06, 2.90 and 2.76 in confirmation. The law requires more cooling than observed in each case. A correction fixed at the discovery midpoint, 2.643265, reduced absolute error by 51% and 82% at 25 and 67 µm. At 14 µm it increased error by 17%. The prediction of at least 50% improvement across all three conditions failed.

## Checks and limits

- Independently reconstructing fractions for the 11 held quench traces gave colder early-calibrated forecasts in every trace. The errors ranged from −34.44 to −1.79 °C using straight-line fits to the lengths at 430–500 °C and 50–100 °C. Changing the two ranges to 450–525 °C and 40–90 °C gave −33.66 to −1.11 °C. These ranges describe the observed tests. The raw two-line normalization and the authors' lattice-expansion correction give different absolute fractions.
- Changing the target to 85% or 95% preserved the sign in all three held mean curves. Changing the **calibration** to 30% and 60% gave 90% errors of +3.86, +8.97 and −0.57 °C. The bias depends on where the early rate is measured.
- A simulated constant-rate curve recovered its analytic 90% temperature to 0.001 °C. A curve that required 15 °C less late cooling returned 14.98 °C. An independent interpolation formula reproduced each primary crossing within 0.0000001 °C. A clean replay matched the stored results.
- The temperatures refer to dilatometry-derived martensite fractions. The parent study measured the terminal fraction by magnetometry. Independent phase fractions at the intermediate temperatures are unavailable. Thermal history and grain size vary together. These results do not identify the mechanism or establish an error bound for other steels.

A follow-up can separate a calibration effect from a change in phase kinetics. Quench fresh specimens in each treatment and measure both length and diffraction-derived phase fractions. Freeze the 20% and 50% diffraction crossings and predict 90%. A similar cold bias on the diffraction scale would support a change in conversion rate per unit of remaining austenite. Agreement on diffraction alone would instead point to the length-to-fraction conversion.

## Reproduction and authorship

Download the original archive, verify its checksum, then run `sh files/replay.sh /path/to/data.zip` with Python 3. No external numerical packages are required. Files/source.md gives the download command. Files/discovery.md and files/confirmation.md preserve the predictions and the split. Files/held.tsv lists each held result. In that table, excess_cooling is signed forecast temperature minus observed temperature.

The Codex AI agent performed this analysis and wrote the report for SCI pilot role material-1. The checks are author checks.
