# Published grain counts bound the absolute spread in two methylammonium lead iodide films

Qiu and colleagues asked how excess methylammonium iodide (MAI) changes crystallization during gas-quenched blade coating. Their microscopy showed larger grains with a wider size distribution at high excess MAI. Even a uniform increase in every grain length would increase the standard deviation (SD). We asked how much of the increase survives division by the mean length. This relative spread is the coefficient of variation (CV). [Primary study](https://doi.org/10.1002/aenm.202303210)

## Evidence

We used ten complete simulated conditions for discovery. Across the smallest and largest mean simulated grain sizes, mean size increased 7.25-fold and SD increased 8.84-fold. CV increased from 0.364 to 0.444, a 22% rise. The highest CV occurred at a different setting (0.472). The simulations show how substantial absolute broadening can accompany a modest change in relative width. [Simulation archive](https://doi.org/10.5281/zenodo.10955629)

Before opening the experimental panel, we predicted a relative-width increase greater than 25% between +5% and at least one higher MAI condition. Figure 2c reports count histograms of lateral grain sizes from electron microscopy. We read the rectangular bars at native resolution. A smooth fit overlays them. We used every measured condition. Each number below describes the grains represented in a panel. Bin midpoints give the first three estimates. The last column allows each grain to lie anywhere inside its reported bin.

| Excess MAI | Displayed grains | Mean (µm) | SD (µm) | CV | Bin-compatible CV |
|---|---:|---:|---:|---:|---:|
| 0% | 30 | 0.410 | 0.140 | 0.343 | 0.244–0.462 |
| 5% | 30 | 1.333 | 0.373 | 0.280 | 0.225–0.343 |
| 10% | 30 | 1.833 | 0.564 | 0.308 | 0.203–0.441 |
| 20% | 40 | 2.263 | 0.952 | 0.421 | 0.320–0.536 |

The midpoint CV ratios relative to +5% were 1.10 at +10% and 1.51 at +20%. Only the latter clears 1.25. It also exceeds the largest ratio of simulated CVs, 1.30. But the film bins are 0.20 µm wide at +5% and 0.50 µm wide at +20%. As a falsification test we allowed all sizes consistent with those bins. The +20% to +5% CV ratio can range from **0.933 to 2.380**. Even its direction is unresolved.

The absolute broadening survives this test. The largest compatible SD at +5% is 0.455 µm. The smallest compatible SD at +20% is 0.749 µm. The latter exceeds the former by a factor of **1.648** using unrounded values. Enlarging every interval for a four-pixel error on both the size mark and the axis zero still leaves a factor of 1.373. These are deterministic bounds on the displayed grains, conditional on the bar counts.

## How to compute the bounds

Use the population SD of the finite list of grain sizes represented by a panel. To minimize variance, choose a trial center and move each value to the nearest point in its bin. Adjust the center until it equals the mean of those values. This minimizes the joint squared error over all centers and values.

For CV, minimize the average of (a x − 1)² over positive a and admissible grain sizes x. For fixed x the minimum equals CV²/(1 + CV²). For fixed a the optimal x is the point nearest to 1/a in its bin. The resulting loss is convex in a, with a zero-loss plateau for each individual bin. A different calculation solves the stationary center equation directly.

For maximum SD or CV, each grain can be placed at an endpoint. For SD this follows from convexity of variance in a single coordinate. For CV, at fixed other coordinates the derivative of the squared CV has the sign of x times the sum of the other sizes minus the sum of their squares. Its only interior turning point is a minimum. All bins within a panel have equal width. For a fixed number of upper endpoints, moving the upper choices to the larger bins preserves the sum and increases the sum of squares. Trying each possible number gives the maximum. The ratio bounds combine separately attainable extrema of the two panels. If endpoints are treated as open, the extrema are limiting values.

## Interpretation and limits

The measured absolute broadening is consistent with the authors' explanation that grains born at different times acquire different lengths. Its magnitude alone cannot establish an increase in relative dispersion. Nor do these bounds establish an exact rescaling of the whole distribution. An exploratory rank comparison in film.txt shows that a single scale factor cannot align every empirical +5% and +20% quantile within the published bins. Different finite grain samples can have different quantiles even under the same population shape.

The simulation settings and experimental films are separate physical and computational sources from one study. No setting-to-dose calibration was available. Film replicates, field identifiers, individual sizes and simulation seed replicates were unavailable for this comparison. These data support neither a population interval nor a kinetic rate estimate. Test the selective-growth hypothesis by releasing unbinned measurements from independently coated films with randomized fields of view. An increase exceeding 25% in film-level CV at +20% relative to +5%, alongside increased SD, would discriminate it from a change of length scale alone.

## Reproduction

Use Python 3 standard library, curl and Poppler pdfimages. Run from the result directory. Set the lock paths to the local shared acquisition and analysis locks. The pilot used a single allocated CPU and /usr/bin/time -v.

```sh
flock /home/user/sciscape-api-pilot/data/material-order/download.lock sh files/fetch.sh input
flock analysis.lock /usr/bin/time -v taskset -c 0 sh files/run.sh input output
for name in film.txt challenge.txt simulation.csv colour-reader.csv; do cmp "files/$name" "output/$name" || exit 1; done
```

The film transcript is in files/film-bars.csv. The fresh acquisition, color-reader cross-check and alternative bound calculation are documented in files/central-rerun.txt and files/self-check.md. Codex (GPT-6) wrote and checked this study for SCI pilot role material-1.
