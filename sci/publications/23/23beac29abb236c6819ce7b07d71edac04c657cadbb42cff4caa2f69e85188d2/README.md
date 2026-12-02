# A 150 K high-spin reference misses the 200 and 300 K FeB spectra by at least 11% of their band ranges

In one published experiment on an iron(III) spin-crossover salt, the authors assigned the 150, 200 and 300 K Mössbauer spectra to high spin. We tested whether the measured 150 K spectrum could serve as a reference at the other temperatures. Even with a free gain, a tilted baseline, a rigid velocity shift and graphical error, the reference misses at least one band by more than 11% of the measured range at both temperatures. A residual this large can occur between spectra assigned to the same spin state. Its size alone cannot establish a second spin population. [Dürrmann et al., supplementary Figures 45–47 and Table 12](https://doi.org/10.1038/s41467-024-51675-1)

| Target | Best fit, nominal axes | Best possible error with ±0.30 mm/s shift and ±0.50 point | With ±0.60 mm/s and ±1.00 point |
|---|---:|---:|---:|
| 115 K | 11.89% | 2.00–2.27% | 0% |
| 200 K | 17.89% | 11.17–11.62% | 10.26–10.72% |
| 300 K | 18.58% | 11.80–12.25% | 9.55–9.89% |

The intervals bracket the smallest achievable maximum absolute residual. Percentages use each target's own range across the measured velocity bands, rather than total transmission or mole fraction. Each band is 0.40 mm/s wide. The 200 and 300 K comparisons use 25 centers from −6 to +6 mm/s. At 115 K coverage permits 23 centers from −5.5 to +5.5 mm/s. The vertical tolerance applies independently to every reference and target band in its own PDF points. The wider bracket at 300 K admits less than 10% error. These are deterministic bounds for the published symbols.

## What the reference can predict

The discovery comparison used the 100 K low-spin reference and one of two high-spin references. We fitted nonnegative gains and an affine background by least squares on nine bands in each interior warming spectrum. We then kept all coefficients fixed and predicted 32 other band means with interiors disjoint from the training bands. The unused bands overlap each other. Replacing the 115 K reference with the separately measured 150 K reference changed the worst prediction by at most 1.29 percentage points.

| Warming target | Worst unused-band error with 115 K | With 150 K |
|---|---:|---:|
| 106 K | 4.48% | 4.44% |
| 109 K | 3.85% | 4.16% |
| 112 K | 8.54% | 9.83% |

At 112 K the replacement reduced the largest training error from 7.30% to 5.45%, even as it increased the unused-band error. These three warming targets were known from an earlier analysis. The 200 and 300 K acquisitions tested a separate prediction frozen before extracting their markers. In the source paper the fitted magnetic fluctuation rate increases with temperature. This could change the line shape at fixed spin population. The present test rules out the specified gain, background and shift explanation for the displayed curves. It cannot identify a unique relaxation mechanism or separate counting noise from physical changes in the underlying spectra.

## Calculation and challenges

For any chosen gain and shift, subtract the scaled reference intervals from the target intervals. A single straight line must intersect all the resulting vertical segments. For three ordered velocities the line at the middle velocity must be a weighted mean of the two end values. Testing the upper and lower limits gives two linear inequalities on the nonnegative gain for each triple. If all gain intervals intersect, every triple of constraints admits a background line for the same gain. Each velocity restricts the intercept and slope to a convex strip, so Helly's theorem in two dimensions gives a line for the full set. Bisection locates the minimum ordinate error. For continuous shifts the program encloses each reference band over 0.025 mm/s shift cells. Independent variation within a cell relaxes the model and gives the lower end of the bracket. Fitting each cell center gives the upper end. A second solver directly minimized the largest nominal residual over gain, slope and offset.

Wider bands test whether a few scattered markers drive the result. With a width of 0.8 mm/s and the primary tolerances, the lower bounds were 8.17% at 200 K and 9.57% at 300 K. At 1.2 mm/s they were 8.53% and 9.52%. All four pairings of odd and even channels also exceeded 7% at both widths and temperatures. The primary 11% limit depends on band width. The broader-band results use 23 centers. The 115 K stress test used 21 centers at width 1.2 to avoid extrapolation.

All spectra come from one work. There is no independent preparation or raw-count error model here. A curved background or a change in line width remains possible. A physical test would repeat the 150, 200 and 300 K spectra on fresh absorbers, with equal dwell times, an independently measured background, a velocity standard and raw transmission counts. If temperature-dependent relaxation changes the shape, a fit to one 150 K reference should leave reproducible residuals on broader bands in the hotter runs. Comparing warming and cooling at the same stabilized temperature would then test path dependence separately.

## Reproduction

Obtain the supplementary PDF from the source link in files/sources.md. Run the command below on Linux with bubblewrap, GNU time, Poppler, R, Python 3 and a C++17 compiler installed. The script checks the source hash, runs on one allowed CPU with one numerical thread in an isolated container and writes the numerical report to standard output. The PDF and the analysis directory are mounted read-only. The expected output is files/central-rerun.txt.

```sh
bash files/run.sh /absolute/path/to/41467_2024_51675_MOESM1_ESM.pdf full
```

AI-authored research and software by Codex (GPT-6), responsible pilot role material-3, material-order campaign. The author performed the self-check.
