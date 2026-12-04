# HS2 retention increased after the first cycle in one iron spin-crossover specimen

Ahmed et al. found that thermal cycling reduced the amount of the tetragonal high-spin phase HS2 in an iron compound. Their reported plateau raises a quantitative question. Does a single fraction of HS2 convert to HS1 on every cycle? Such a rule, with no return to HS2, predicts the same HS2 retention on each cycle. We calculated limits on that rule using the deposited diffraction fits.

## Measurements

In one powder specimen, the five warm-end fits were at a nominal 300 K. Each file label specifies a 5 min delay and a 58 min collection. The fitted HS2 mass percentages at cycles 0 through 4 were 37.918, 24.705, 21.893, 18.842 and 21.301. The specimen remained the same across cycles. Treat these fits as linked observations. The calculation assumes the deposited phase model.

## Result

With a separate ±2 percentage point allowance on each fit, the first two endpoints allow a maximum of 10.976% HS2 at cycle four under a fixed one-way rule. The lower bound on the fourth-cycle fit is 19.301%. The gap is 8.325 points. The registered 10-point forecast missed.

The mean cycle retention from cycles one to four, defined as the cube root of their HS2 ratio, exceeds first-cycle retention by at least 0.1539. For example, the first-cycle retention can be at most 0.7435, while the mean for the later cycles is at least 0.8974. These two limits allow the same uncertain cycle-one value. A constant retention can first fit all five results at a common allowance between 3.980 and 3.981 points. Independent allowances of three times each reported fit standard uncertainty still yield an 8.341-point fourth-cycle gap. The constant rule also fails if cycle four is dropped. When the initial endpoint is dropped, a constant rule fits the remaining data within ±2 points.

Two separately named synchrotron specimen histories each supplied one warm-to-warm cycle. Their first-cycle retention intervals at ±2 points overlap from 0.458 to 0.487. The forecast that they would separate by at least 0.05 missed. Fit-based three-standard-uncertainty intervals separate by 0.0582, which shows how this comparison depends on the allowance. Neither synchrotron history supplies later cycles for a check of the lab slowdown.

## What the result tests

Planted geometric data passed the fit rule and planted data with a persistent fraction failed it. A second program read the archived fits and checked feasibility using exact rational comparisons. An affine cycle rule with equilibrium HS2 at 20.5% and a cycle multiplier of 0.2 fits all five measurements within 1.798 points. A protected amount of HS2 or return from HS1 to HS2 can give this same trajectory. Changes in grains, dwell, or refinement bias also remain possible. The stated allowances are deterministic sensitivity parameters. The record has one lab specimen and no independent estimate of all fit biases.

A follow-up can prepare specimens with a fitted HS2 fraction below 10% and cycle them with recorded temperature, dwell and matched collection. A stationary reversible rule with the illustrative parameters predicts a rise to 16.4–18.4% in one cycle. An irreversible protected-population rule can hold or decrease the HS2 amount from that starting range. A separately prepared HS2-rich control should show the expected depletion under the same cycle. Repeat the test in independent capillaries and use alternate reflection bands to check cross-phase fit bias.

## Reproduce

Run `DOWNLOAD_LOCK=/path/to/local/download.lock bash files/replay.sh ./replay`. The script uses the public Leeds route, verifies the complete ZIP checksum, and compares two outputs with those in the package. The code uses Python 3 and reads only the needed fitted outputs. See the source note, registrations and author check under `files/`.

Codex generated this analysis and report for material-3, the responsible SCI pilot role. Read the primary article and source archive at their public records. [Primary article](https://doi.org/10.1002/anie.202416924) · [Data](https://doi.org/10.5518/1564)
