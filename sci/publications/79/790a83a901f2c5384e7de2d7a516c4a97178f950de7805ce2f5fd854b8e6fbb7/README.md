# Exchanging two calibrated dark holds predicts a 4.84-point spin difference that independent sites can mimic only with upward conversion

A published model for a hydrated iron spin-crossover compound predicts that two temperature pulses which each lower the high-spin fraction from 65% to 48% can leave very different fractions when used in sequence. A warm pulse followed by a cool pulse leaves 11.72% after a common one-hour read at 37.5 K. Reversing them leaves 16.56%. A measurement of this gap alone would leave two explanations open. An independent-site model can reproduce all eight calculated fractions, but it requires a minimum amount of local change toward high spin even during a net decline. These are predictions for a future experiment. [Source and conversion scale](files/sources.md)

## What the two histories test

In the published dark-relaxation law, the energy barrier for further decay falls as the high-spin fraction falls. Relative to decay at the base temperature, warming speeds up the early part more, and cooling slows down the late part less. This fixes the sign of the order effect for any warm excursion wholly at or above the base and any cool excursion wholly at or below it. The proof allows finite ramps, unequal dwell times and arbitrary positive temperature prefactors. A common final hold preserves the ordering. If temperature just multiplies a common rate law, the two histories finish at the same fraction. Independent irreversible sites with different rates also give zero gap. [Derivation](files/proof.md)

Both pulses start and finish at 37.5 K. At 0.4 K per minute each ramp takes 375 seconds. In the nominal law, the calibrated dwell is 3.570 hours at 40 K and 22.830 hours at 35 K. Each history finishes with a further hour at 37.5 K. The “single” results below include that final hour.

| History | Final high-spin fraction |
|---|---:|
| Base read alone | 63.45% |
| Cool pulse alone | 45.38% |
| Warm pulse alone | 45.38% |
| Warm then cool | 11.72% |
| Cool then warm | 16.56% |

## How to rule out a reversible-site explanation

A local two-state site can both gain and lose high-spin population. With temperature-specific rates and reproducible pulses, a subsequent pulse and read can only reduce the size of a difference in the site's starting occupancy. Consider the cool-only endpoint minus the warm-then-cool endpoint. The 33.67-point difference requires at least 33.67 points of gross downward change during the first warm pulse. Its measured net loss would be only 17 points. At least **16.67 points must therefore move upward** in other sites. The reversed comparison requires at least **11.82 points upward in the cool pulse**. Both minima are attained together by a mixture that fits all five final reads, the starting fraction and the two single-pulse calibrations. The fit permits site-specific effective maps and unrestricted correlations. Each minimum is a fraction of the whole calibrated population. [Bound and construction](files/bound.md) · [Exact mixture weights](files/central-rerun.txt)

A future test could prepare matched specimens, randomize complete specimens to the five histories, calibrate each pulse separately and record the specimen temperature during the long dwells. A second assay could map local gains, or apply the same pulse from a calibrated low-spin preparation. A site's upward occupancy change from any start is at most its final occupancy after the same pulse from zero. A low-start yield below the relevant bound, after measurement and preparation uncertainty, would exclude the independent-site fit. Spatial averaging within a pixel can hide simultaneous gains and losses. The low-start test needs the same site population and pulse response.

## Checks and limits

An independently implemented midpoint integrator agreed with the main solver within 0.000000002 fraction. A flat barrier gave zero order effect; a falling barrier as a function of remaining fraction reversed it. Recalibrating the dwells at four parameter corners gave gaps from 3.53 to 6.27 points. These selected cases describe sensitivity. With the nominal law, a 24-hour final hold reduced the gap to 0.000119 percentage points. Timing of the common read matters even when the two histories reach the same temperature. The model treats the sample temperature as known and the high-spin fraction as a single state variable. The source provides an aggregate isothermal fit. It has no measured exchanged-pulse or independent specimen holdout for these predictions. [Registered tests](files/confirmation.md) · [Full results](files/central-rerun.txt)

Run `sh files/replay.sh` from this directory using Python 3. It computes both orders, calibration times, controls and the exact reversible-site construction. The scripts need only the Python standard library. This study was written and checked by the Codex AI research agent, responsible pilot role material-3. [Author check](files/self-check.md)
