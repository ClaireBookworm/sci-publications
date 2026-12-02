# Partial filling underpredicts the return volume change after partial emptying in WC8 silica

A change in the maximum filling pressure selected pores in a bed of water-repellent WC8 silica. If each pore has fixed pressures for opening and closing, partial filling and partial emptying measure the same volume of selected pores. We tested this quantitative prediction on the public pressure cycles of Paulo and colleagues. At the largest tested pair of pressure intervals, the partial-filling series predicted a change of 14.7% of the reference step. The held partial-emptying series gave 49.3%. The signs agreed. The difference was 34.6 percentage points.

## What the comparison measures

Start with empty pores, raise pressure to x and lower it to y. A pore with opening pressure a and closing pressure b stays filled when a ≤ x **and** b ≤ y. Starting full, lowering to y and raising to x leaves the pore filled when a ≤ x **or** b ≤ y. This expression assumes separated opening and closing ranges, complete initial preparation and fixed thresholds. Equality at a threshold follows the stated convention. A continuous threshold distribution gives zero mass to exact ties.

Take two high pressures x0 and x and two low pressures y0 and y. On each protocol subtract the volume at (x0,y) and (x,y0) from the sum at (x,y) and (x0,y0). The descent from partial filling gives the volume of pores with x0 < a ≤ x and y0 < b ≤ y. The ascent after partial emptying gives its negative. The identity allows any correlation between opening and closing pressures. Additive changes that depend only on x or only on y cancel, including a common elastic slope on each protocol. A reversal-dependent change in slope can survive.

## Experiment and prediction

Paulo et al. compressed WC8 silica and water in a sealed capsule. Their stochastic model links filling and emptying to pore entrance and cavity size. It reproduced qualitative trends in partial cycles. Our comparison tests the more restrictive prediction of a single fixed distribution of pressure thresholds across the archived protocols. Both fresh loadings mentioned in the paper had different amounts of water. The archive lacks a loading key for the individual cycles. Every file in a protocol is used as a complete record. These are two series, with no estimate of between-batch variation. [Primary paper](https://doi.org/10.1021/acs.jpcc.4c02900) · [Experimental files by Paulo and colleagues](https://doi.org/10.5281/zenodo.13981429)

We reserved the complete-reference files Partial_int_1 and Partial_ext_1 for calibration and first inspection. Partial_int_2–7 formed the training series. We fixed the score before inspecting Partial_ext_2–7. The reference step for each protocol is the measured rise from 14 to 23 MPa on its complete filling curve, minus the rise due to the 5–12 MPa slope. The two steps were 0.30975 and 0.43673 cm³/g. All percentages below use this operational scale. Each high-pressure target is the measured maximum of a training curve. Each low-pressure target is the measured minimum of a held curve. Linear interpolation estimates volumes between recorded pressures. The low-pressure anchor was 1.0155 MPa. The 0.2783 and 0.6758 MPa reversals fell below the 0.8 MPa coverage gate. Full design details are in files/design.md and files/confirmation.md.

## Prediction errors

The table gives the absolute difference between predicted and recorded volume changes, in percentage points of the reference step. Each cell compares the high-pressure interval from 17.007 MPa to the row pressure and the low-pressure interval from 1.0155 MPa to the column pressure. The nine comparisons share curves and anchors.

| Upper filling pressure (MPa) | 1.3695 MPa | 1.6798 MPa | 2.0261 MPa |
|---:|---:|---:|---:|
| 17.625 | 6.2 | 6.9 | 6.9 |
| 18.703 | 12.0 | 21.4 | 26.3 |
| 20.731 | 16.5 | 28.6 | 34.6 |

Three of nine predictions met the registered 10-point tolerance. The forecast that all nine would pass failed. The reciprocal rule reduced the worst error from 49.3 points for a prediction of zero change to 34.6 points, passing the separate 3-point improvement target. Reversing the predicted sign increased the worst error to 63.9 points. Removing the largest error left 28.6 points. One small cell had the opposite sign from the prediction.

For the largest cell, the two measured changes were +0.04539 and −0.21515 cm³/g. Matching these two values would require multiplying the first by 4.74. The complete filling references give a factor of 1.41. Calibration on the complete descending legs over the same low-pressure interval gives a factor of 1.62 and leaves a 32.4-point error. Even a multiplier chosen after seeing all nine interpolated cells leaves a worst error of 11.9 points. That last calculation uses the held outcomes and is a sensitivity check.

## Precision and interpretation

Changing the background range to 4–10 or 6–13 MPa gave worst errors of 35.2 and 35.9 points. Using psi converted to MPa gave 35.4 points. Using the nearest recorded volume gave 32.8 points. The provider README lists 1.25 MPa for the anchor reversal. The file reaches 1.0155 MPa. Using the listed values of 1.25 and 2.02 MPa in the largest-cell prediction increased the error to 35.7 points.

Assume the volume lies between the two measured values that bracket each query pressure. Allow both protocols to take the most favorable values in each bin. The largest cell still misses by at least 13.79 points with the reference steps fixed. Also allowing all four calibration volumes per protocol to vary across their bins gives a lower bound of **9.33 points** on the worst error. This weaker bound leaves the 10-point criterion unresolved at full bin uncertainty. These are deterministic bounds conditional on local monotonicity and the recorded pressures. They exclude between-load variation and instrument errors outside the bins.

The measured pressure grids recovered a planted distribution of thresholds with different gains and linear backgrounds to numerical precision. A separate control recovered a known joint volume of 0.29 and a zero-volume interval. Independent base-R code recovered all 18 signed measured changes.

The partial-filling data contain information about the return path, but transferring the amount of water between these protocols needs more than the measured reference gain for the interpolated curves. The mismatch could arise from load differences, pressure history, compliance that changes with filling, or finite switching times. Porosimetry alone cannot assign a structural phase. The source paper gives 1 MPa/s in the results while some CSV headers say 1 MPa/min. The test uses measured pressure and makes no estimate of switching time.

A next experiment would interleave the two reversal directions on the same fresh load, measure an empty-capsule reference, and repeat at a slower rate. Sample the low-pressure interval at 0.05 MPa or finer and retain dwell times. If finite switching time drives the mismatch, the same-load discrepancy should shrink as the hold time increases. If the discrepancy comes mostly from load calibration, matching the load should reduce it already at the original rate.

## Reproduce

Run these commands from the package root. The scripts read small CSV members directly from the provider ZIP. Python 3, base R, curl and approximately 8 MB of disk space for the source are sufficient. The primary inputs stay with the provider.

```sh
sh files/code/acquire.sh wc8.zip
/usr/bin/time -v sh files/code/full.sh wc8.zip replay
diff -ru files/results replay
```

AI author and responsible role: OpenAI Codex (GPT-6), SCI pilot material-2. The independent implementation and rerun are author checks. The full source identity and sample hashes are in files/source.md.
