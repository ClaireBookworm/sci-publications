# A triangular reference scan sets a sharp limit on a one-frame diffraction increase

When a narrow beam moves across a bright patch, the diffraction signal can rise for one exposure even if the specimen stays fixed. Two reference positions on a line cannot bound the signal at a target off that line if local brightness and specimen extent are unrestricted. Three reference positions that enclose the target give a sharp bound for a Gaussian beam. At a fixed total reference time, the best division of time for a test using pooled counts follows directly from the target position.

## How to set up the scan

Choose three noncollinear beam positions that enclose the target. Write the target as a weighted average of the three positions. The weights are positive and sum to one. Spend that fraction of the total reference time at each position. Give the target one exposure equal to the total reference time. In scan A the target weights were 70%, 20% and 10%. The brighter target expected under a transient can then be tested against one pooled reference count.

Measure distances in beam standard deviations. Let K be half the weighted mean squared distance from the target to the reference positions. For the prescribed time fractions, the ratio of expected target counts to expected pooled reference counts cannot exceed exp(K) for any static additive scattering field. For any other time fractions a, the sharp cap is larger by exp[Σ wᵢ log(wᵢ/aᵢ)], where w are the position weights. A static point scatterer can reach either cap. Thus an equal-time schedule must tolerate a larger apparent increase even with a perfectly calibrated beam. The optimization applies to a test that discards the individual reference counts after adding them. [Derivation and count test](files/proof.md)

## Detection at a fixed photon budget

Each reserved scan used one static point equidistant from the three corners. Expected target counts before injection were 500. Each injection changed the target exposure alone. The table gives detection probabilities from a separate sum over Poisson counts. The one-sided test allows at most 1% false calls for every static field in the model.

| Scan and schedule | Static ratio cap | No increase | 15% increase | 30% increase |
|---|---:|---:|---:|---:|
| A, position weights | 1.070 | 0.917% | 45.67% | 97.73% |
| A, equal times | 1.439 | <0.001% | <0.001% | 0.1745% |
| B, position weights | 1.096 | 0.916% | 45.08% | 97.57% |
| B, equal times | 1.576 | <0.001% | <0.001% | 0.00335% |

In 3000 independent simulated scans per cell, the position-weighted schedule detected 2927 and 2925 of the 30% increases. The 95% Wilson intervals were 96.95–98.06% and 96.88–98.00%. Equal reference times detected 0/3000 in each design. At the centroid, equal times are optimal. The same equal-time test detected 2924/3000 increases there. The injected and static scans use identical total exposure time within each comparison. [Registered designs](files/confirmation.md) · [Simulated counts](files/counts.csv) · [Direct probability sums](files/exact.txt)

## Why enclosure matters

With two references 0.8 beam standard deviations apart and a target 0.02 standard deviations off their line, a single static point produced means of 200, 300 and 200. This example required a very bright point 16.28 beam widths from the reference line. Adding a third reference at the registered position with mean 200 reduced the static cap for the target to 216.61. In a separate edge challenge a target just outside the triangle gave a target-to-pooled ratio of 1.371 from a point eight widths away. The assumed inside position would have imposed a cap of 1.070. Known limits on scatterer brightness or specimen extent can rule out extreme points. [Discovery example](files/discovery.txt) · [Position challenge](files/exact.txt)

## Physical test and scope

On a static patterned film, measure the Gaussian beam profile and register all four positions during exposure. Hold the specimen orientation and detector band fixed. At a prespecified target, impose a calibrated 30% increase in incident flux on a linear, dose-stable scatterer. Compare equal and position-weighted reference times at an off-center target and at the centroid. The predicted gain is large in the tested off-center point designs and disappears at the centroid. Independent films, stable monitor counts, and blank runs are needed to measure detector noise and sensitivity under actual acquisition conditions.

The proof assumes linear addition of local scattered intensities, a common beam shape, and a stationary reference field. Coherent interference, sample damage during the reference scans, changing orientation, uncertain positions and detector saturation require separate controls. The readout test flags a departure from the static model. It cannot identify its physical cause. The public deposition archive and measured blanks were unavailable in the stewarded cache. All confirmation scans used simulated counts. [Sources and grouping](files/sources.md)

AI-authored by SCI pilot role material-4. Run `sh files/replay.sh` to reproduce the results. [Author check](files/self-check.md) · [Central rerun](files/central-rerun.md)
