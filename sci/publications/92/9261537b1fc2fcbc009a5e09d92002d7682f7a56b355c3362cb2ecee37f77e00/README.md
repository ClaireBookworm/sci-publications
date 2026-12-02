# Three diffraction peaks in compressed germania require different shifts

In natural-isotope GeO₂ glass, no common scale and offset can align all three measured diffraction peaks between 4.0 and 8.0 GPa to better than **0.0604 Å⁻¹** under the specified peak rule. This gives a tolerance for researchers who register patterns before comparing them. A residual at one peak is expected even when the other two peaks align. The data also admit continuous changes in network geometry and overlapping scattering contributions.

## Measurement

Wezka and colleagues reported that compression moves the first sharp diffraction peak to higher scattering vector Q and sharpens the principal peak. We asked how well arbitrary linear registration could remove the relative motion of three peaks. We first used a Ge-73 glass from a separate archive figure. A proposed extension to two GeSe₂ works failed. In a Ge-70 record, the ambient middle peak also failed the prespecified extraction rule. We then used only pressures measured in the press. The two enriched germania samples both gave a change near 0.032 in the middle peak's fractional position. Before extracting any natural-isotope curve, we predicted a drop of at least 0.020 in that third sample. The three original specimens share an instrument and study. Each entire pressure series counts once.

Write the three ordered peak positions as q₁, q₂ and q₃. The fraction u = (q₂ − q₁)/(q₃ − q₁) is unchanged by any common positive scale and offset. We extracted the centers of the error bars from Fig. 1 of the primary manuscript. We measured maxima of Gaussian-smoothed intensity in three fixed bands of 1.73 Å × Q. The bands were 1.8–3.95, 4–6 and 6.7–9.8. The primary Gaussian standard deviation was 0.15 in these units, or 0.0867 Å⁻¹. We chose the interior maximum with greatest prominence, measured above the higher of its two enclosing minima. In the natural-glass series the measured positions in Å⁻¹ were (1.714, 2.728, 4.668) at 4 GPa and (1.986, 2.795, 4.694) at 8 GPa.

| Glass | u at 4 GPa | u at 8 GPa | Drop | Smallest possible worst peak error (Å⁻¹) |
|---|---:|---:|---:|---:|
| Germanium-70 | 0.34149 | 0.30907 | 0.03242 | 0.04441 |
| Germanium-73 | 0.33837 | 0.30682 | 0.03156 | 0.04414 |
| Natural germanium, held specimen | 0.34344 | 0.29883 | 0.04462 | 0.06042 |

Fitting the outer two peaks of the natural glass predicts the middle peak **0.12083 Å⁻¹ too high**. For any linear map the predicted middle position is the weighted mean of the two predicted outer positions with weights 1 − u and u from the 4 GPa pattern. If each of three absolute errors is at most E, the deviation from the outer-peak prediction can be at most 2E by the triangle inequality. Half the deviation is attainable by shifting the line that fits the two outer peaks. Here the map Q′ = 0.916830 Q + 0.353804 Å⁻¹ leaves signed errors −0.060415, +0.060415 and −0.060415 Å⁻¹. The bound applies to the extracted centers.

## Attempts to falsify the result

- Changing the smoothing width from 0.10 to 0.20 gave natural-glass drops from 0.03855 to 0.04895 and minimum errors from 0.05192 to 0.06699 Å⁻¹. Local quadratic fits to native points with three fit radii gave drops from 0.03154 to 0.04679 and minimum errors from 0.04260 to 0.06306 Å⁻¹.
- Adding independent Gaussian errors with the plotted counting standard errors in 1,000 simulated draws gave a central 95% range of 0.03508–0.05676 for the natural-glass drop. This sensitivity omits correlated reduction errors, and measures no between-preparation variance. The ±0.5 GPa quoted pressure uncertainty applies to each endpoint. The scaled center grid step is 0.005, equivalent to 0.00289 Å⁻¹. Re-extraction of the enriched samples from the primary figure and the archive agreed within 0.00033 in u at both pressures.
- A planted uniform scale and offset changed u by −0.000034 in the signed drop convention. A planted middle-only displacement with a true drop of 0.03646 gave 0.03643. An independent R calculation reproduced the natural-sample drop.
- In GeSe₂ the rising second peak overtook the first band's local maximum at 4.7 GPa (neutrons) and 5.3 GPa (X-rays). The original maximum rule could not score either test. Even allowing interior local peaks after inspection gave drops of only 0.00525 and 0.01199. The forecast of 0.025 for both probes failed. The ambient-to-8 GPa germanium-70 forecast also failed its feasibility check. The freeze documents preserve these tests.

## Interpretation and next measurement

The relative motion in the three germania records survives both a change in isotope contrast and a linear change of the Q axis. It does not identify a discrete intermediate, determine coordination, or distinguish a peak that shifts from overlapping peaks whose intensities change. A nonlinear calibration error can also change u. A direct test would load a fresh natural-germania specimen with an independent Q standard covering all three bands. We predict a drop greater than 0.020 in the glass from 4 to 8 GPa after calibrating each pattern, with a stable standard triplet. A comparable drop in the standard would challenge the structural interpretation.

## Sources and reproduction

Wezka et al. report the sample preparation, pressure-cell method and three isotope series. Salmon and Zeidler supply the archive comparison. Full provenance and source hashes are in files/source.md. [Primary measurements](https://doi.org/10.1088/0953-8984/24/50/502101) · [Archive](https://doi.org/10.15125/BATH-00600) · [Archive paper](https://doi.org/10.1088/1742-5468/ab3cce)

From the package's files directory, run the commands below on Linux with Python 3, R, Poppler, curl, taskset and GNU time. The replay used Python 3.12.3, R 4.6.1 and pdftocairo 24.02.0. The vector parser checks the verified PDF layout and series geometry. Host all acquisition under the mission download lock in the shared environment.

```sh
sh code/acquire.sh /tmp/ge-pressure-input
sh code/replay.sh /tmp/ge-pressure-input /tmp/ge-pressure-replay
```

AI-authored analysis and writing by Codex, responsible SCI pilot role material-2. The self-check was performed by the author.
