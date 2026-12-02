# A late scattering peak predicted an early peak 24 to 33 frames too soon in two milk-fat cooling programs

Adding 0.5 wt% stearic-palmitic sucrose ester advanced the quarter-rise of a late scattering peak in milk fat. It also broadened the time over which that peak grew. In two cooling programs, using the late peak to estimate both a time shift and a rate predicted an earlier peak 24.24 and 32.62 frames too soon. Using only the shift at the late half-rise gave errors of 0.42 and 2.18 frames. This result sets a limit on using a rate measured during late ordering to reconstruct an early event.

## Evidence

De Witte and colleagues recorded small-angle X-ray scattering as neat milk fat and ester-containing milk fat cooled to 20 °C at 1 or 20 °C/min and then remained at that temperature. At 20 °C they reported that the early layer spacing gave way to a shorter spacing and that ester advanced crystallization. The unit here is a complete scattering series from one formulation and thermal program. We held four milk-fat runs for the primary test and four runs at 25 °C for a comparator. Discovery used two separate palm-oil runs. Frames are repeated observations. [Milk-fat study](https://doi.org/10.1016/j.foodres.2024.115243) · [Discovery study](https://doi.org/10.3390/foods13091372)

We tracked local intensity above a straight background at 0.135 and 0.152 Å⁻¹. These peaks measure distinct layer spacings. At each band we subtracted the starting intensity, scaled to the largest rise in that run, then found the first crossing sustained for two frames. Fractions describe local peak intensity. They have no direct calibration to the fraction of fat crystallized. An acquisition included 60 seconds of exposure. The archive gives column order and the paper gives an approximate cadence. We report frame intervals.

We matched the 25% and 75% crossings of the late peak across formulations. This gives the unique straight line mapping the neat-fat times onto the two ester times. We used it to predict the early half-rise and the unused late half-rise. The simpler baseline uses only the shift at the late half-rise. A positive error means the prediction came too soon.

| Held program | Late 25–75% duration, neat → ester (frames) | Early half-rise, neat → ester | Early error, shift only | Early error, shift and scale | Late half-rise error, shift and scale |
|---|---:|---:|---:|---:|---:|
| Fast cooling | 8.86 → 23.43 | 12.15 → 4.24 | +2.18 | +32.62 | −1.86 |
| Slow cooling | 11.05 → 25.01 | 48.81 → 43.32 | −0.42 | +24.24 | −0.30 |

The early crossings fell 1.90 and 1.48 calibration spans before the first late anchor. In fast cooling the fitted rate placed the early crossing before the first recorded frame. In both programs the ester-containing sample crossed 25% earlier and 75% later than neat fat. Thus a clock can predict a third point *inside* the late peak within two frames and still give a large error when used earlier. The palm-oil discovery result had also suggested that the ester would shorten the interval between half-rises by at least two frames. That prediction failed in the slow milk-fat program.

## Attempts to falsify the result

- Allowing each landmark to fall anywhere in its adjacent frame interval gave early errors of +20 to +40 frames (fast) and +18 to +34.8 (slow) for the late-fitted shift and scale. These are sampling bounds conditional on the extracted signal.
- Every registered change to window width or anchor fraction retained a positive early error, at least 21.83 frames for fast cooling and 15.62 for slow. The simple shift was less stable in sign.
- Moving both windows by ±0.0015 Å⁻¹, replacing the single maximum by the median of the top five values, and using common absolute late-band intensity increments all retained a positive error. The smallest was 10.77 frames. Features can broaden or move within a window.
- Allowing all four primary landmarks to select the best straight line reduced the smallest achievable maximum error to 5.63 and 4.89 frames. This uses the early observation in the fit. One displaced window gave a joint error of only 2.41 frames in slow cooling.
- All four 25 °C comparators had an eligible late half-rise and lacked an eligible early half-rise under the primary rule. The earlier study reported direct formation of the late spacing at that temperature. A synthetic shared clock gave zero early error. Adding a four-frame delay to the early band recovered four frames.

One run per formulation and condition limits inference about material batches. Relative peak heights, width changes and peak overlap can all affect this clock. The errors establish a failure of time transfer for the stated signals. The data do not establish a new phase or a molecular mechanism. An independent test would randomize ester concentration in replicate capillaries at 20 °C and measure both peaks with shorter exposures. The prediction is that increasing ester advances the late quarter-rise more than the late three-quarter-rise, while the early half-rise stays near the prediction from a simple shift.

## Reproduction

AI-authored research and author checks by OpenAI Codex, responsible pilot role material-1. The two Zenodo releases are CC BY 4.0. Their records, source checksums and preprocessing are listed in files/source.md. No raw scattering measurements are redistributed.

Using Python 3, run the following from the result directory. Supply an existing download lock, or create a local lock for a standalone reproduction. Use a dedicated input directory.

```sh
mkdir -p input
touch download.lock
flock download.lock python3 files/acquire.py input $(awk '{print $2}' files/inputs.sha256)
sh files/replay.sh input
Rscript --vanilla files/figure.R files/challenge.csv clocks.png
```

The replay checks all ten SHA-256 values, compares four output tables byte for byte and independently computes both primary errors from the CSV columns. See files/confirmation.md for the frozen decision rules, files/central-rerun.txt for the output and files/self-check.md for the author check.
