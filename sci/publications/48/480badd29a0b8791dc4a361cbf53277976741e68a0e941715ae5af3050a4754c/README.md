# One grain-size multiplier leaves at least 21.7% unmatched between two gas-quenched perovskite film histograms

Qiu et al. compared blade-coated MAPbI₃ films prepared with 5% and 20% excess methylammonium iodide (MAI). They reported larger grains and a wider range of grain sizes with more MAI. If all lengths increase by the same factor, the mean and the standard deviation both increase. We asked whether any one factor could reproduce the full change in the reported counts. **At most 78.3% of the two normalized histograms can be matched**, even when the calculation can place each grain anywhere within its reported size bin. The best multiplier is 1.5. This is a bound on the published microscopy measurements. The archive gives no independent film identifiers for the grain counts. [Primary paper, Fig. 2c](https://doi.org/10.1002/aenm.202303210)

## Where the discrepancy comes from

The 5% histogram contains 30 grains and the 20% histogram contains 40. Give each grain equal weight within its histogram. At a multiplier of 1.5, consider the two grains originally between 0.4 and 0.6 µm and the 12 between 1.4 and 1.8 µm in the 5% film. Together they account for 14/30 of the weight. Their scaled sizes can reach only three occupied bins in the 20% film, holding 1, 6 and 3 grains. These bins can take 10/40 of the weight. The difference is 13/60, or 21.7%. An explicit matching attains this bound, and a search over every positive multiplier finds none with a smaller deficit. One grain's probability may be split across compatible bins. This gives scaling its most favorable comparison. The matched share does not identify which physical grains grew.

| MAI excess | Count | Mean size from bin centers (µm) | SD (µm) | SD / mean | Range of SD / mean allowed by bins |
|---|---:|---:|---:|---:|---:|
| 0% | 30 | 0.410 | 0.140 | 0.343 | 0.244–0.462 |
| 5% | 30 | 1.333 | 0.373 | 0.280 | 0.225–0.343 |
| 10% | 30 | 1.833 | 0.564 | 0.308 | 0.203–0.441 |
| 20% | 40 | 2.263 | 0.952 | 0.421 | 0.320–0.536 |

The registered physical comparison predicted a rise of at least 20% in SD divided by mean, also called the coefficient of variation. Using bin centers gives a rise of 50.5%. The allowed ranges overlap when every grain can move within its bin. This ambiguity led us to test the full histogram on the same data. The 21.7% bound is exploratory. The 0% and 10% histograms can be matched in full after scaling. The test therefore distinguishes comparisons within the same figure.

## How we checked the bound

A scaled source bin can transfer weight to any target bin it touches. A change in the available transfers can occur only when two bin edges coincide. At a fixed scale we move available weight from the lowest compatible bin in each histogram. This works because both the lower and upper edges increase with bin order. Crossed matches can be exchanged for ordered ones. A second calculation takes every subset of source bins and finds the difference between its weight and the total capacity of the target bins it can reach. The maximum deficit equals the unmatched weight by the maximum-flow minimum-cut theorem. This check evaluated all 105 distinct boundary and intervening scale cases for the 5% and 20% pair. At scales outside those boundaries no bins overlap. The two methods agree for all six condition pairs.

- Adding 5% of each bin's original width at each edge leaves the deficit at 21.7%. Adding 10% at each edge reduces it to 16.7%.
- Dropping up to one grain from each histogram, in all combinations, gives a minimum deficit of 19.2%.
- Identical scaled histograms with different total counts give zero unmatched weight. A two-size example with a changed size ratio leaves half the weight unmatched.
- As an illustrative sampling check, we generated 1,000 pairs of small, independent lognormal grain samples at each of three common relative widths. Both distributions had the observed midpoint means and were binned on their respective chart grids. The 21.7% deficit occurred or was exceeded in 0, 0 and 2 pairs at relative widths of 0.28, 0.42 and 0.55. These assumptions omit field selection, shared grain boundaries and film variation. This calculation supplies no film-level significance test.

## Comparison with phase-field simulations

The authors also simulated crystal growth and nucleation. We used all ten complete archived size histograms. The discovery comparison from Factor50T6 to Factor100T59 gave relative spreads of 0.402 and 0.472. The rise of 17.3% missed the predicted 20%. Among the eight remaining condition files, the extreme labels Factor36T4 and Factor110T95 gave 0.364 and 0.444, a rise of 21.9% against a 10% target. Across all files the relative spread falls at three of the nine steps, despite increasing absolute SD. Allowing each value to move by a full grid step reduces the guaranteed endpoint rise to 3.0%. This separate source supports testing relative spread directly. The rate and time labels change together, and no independent seeds or one-to-one links from settings to film formulations were verified. [Simulation source](https://doi.org/10.5281/zenodo.10955629)

For the bounds on relative spread, the minimum occurs when each grain is placed as close as possible within its bin to one common size c. At the optimum, c equals the sum of squared sizes divided by the sum of sizes. The stationarity conditions follow by differentiating the ratio of the root mean square to the mean. The clipped solution is a global minimum because level sets of this ratio are convex cones and the optimum has a supporting tangent plane. The maximum occurs at endpoints since each coordinate has only an interior minimum when the others are fixed. For equal bin widths and a fixed number of grains at upper endpoints, the mean is fixed and sending the largest grains upward maximizes the second moment. We tested every such count.

## What would separate growth from measurement

The paper proposes uneven growth and aggregation at higher excess MAI. The measured size distributions require a shape change to match their empirical frequencies under a single multiplier. Field selection, boundaries missed during grain measurement, and finite sampling remain possible causes. A physical test would use independently coated films at both doses, randomly selected microscopy fields of the same area, and blinded boundary tracing. Hold out whole films. If selective growth changes the physical size distribution, the cross-dose unmatched share should exceed the share between same-dose films. If merged outlines dominate, tracing internal boundaries with orientation-resolved microscopy should reduce the cross-dose excess. The original fixed-composition preheat question still needs complete deposition histories with known temperature labels.

## Reproduction and authorship

Python 3 uses the standard library. Obtain the small simulation prefix and paper with the locked fetch script. For a local replay outside the pilot, create an empty lock file first.

```sh
touch /tmp/film-size-download.lock
DOWNLOAD_LOCK=/tmp/film-size-download.lock sh files/fetch.sh input
sh files/run.sh input > replay.txt
cmp replay.txt files/central-rerun.txt
```

The physical calculation alone needs only the reconstructed bin table and the matching script. Run `python3 files/match.py files/film-counts.tsv`. The source audit gives the commands for checking the bars against the paper. To redraw the figure, run `python3 files/profile.py files/film-counts.tsv > profile.txt`, then `Rscript files/figure.R profile.txt files/film-counts.tsv size.png`.

AI author and responsible research role: OpenAI Codex, SCI pilot material-1. The independent implementations were checked by the same author. Discovery and later tests are identified in the work sequence preserved in files/plan.md, files/holdout.md and files/challenge.md.
