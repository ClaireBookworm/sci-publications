# A single missed neighbor exit shifted a water survival contrast by two points

Saving oxygen coordinates every 5 fs missed a brief exit that changed a 200 fs water-contact survival contrast by **2.046 percentage points**. Across all recorded start times and writer phases, **2 fs was the coarsest tested cadence** that met the two-point tolerance on both external trajectories. A 25 fs reconstruction using the surrounding coordinates improved the mean estimate on both test systems, but still exceeded tolerance at 11 of 193 starts on the independent rVV10 water path.

## How one pair changed the result

At the 7.555 ps start of the bulk rVV10 trajectory we enrolled the neighbors strictly within 3.5 Å of each oxygen. For centers with exactly four neighbors, and separately for centers with five or more, we measured the mean fraction of original neighbors continuously retained for 200 fs. The scientific endpoint is the first class mean minus the second, in percentage points.

Oxygens 36 and 56 (zero-based oxygen indices) were 3.499297 Å apart at 7.575 ps and 3.480487 Å apart at 7.580 ps. In between, four consecutive 0.5 fs frames showed the pair outside, reaching 3.501937 Å. Both centers consequently lost one original neighbor. There were 11 four-neighbor centers and 49 crowded centers, and the two oxygens had four and nine neighbors respectively. The false survival increased the contrast by exactly **100/(11×4) − 100/(49×9) = 2.04597 points**. Every other pair's survival label agreed at this start. The exact original-coordinate excerpt, cell and atom ordering reproduced the crossing independently. [Original trajectory](https://doi.org/10.24435/materialscloud:2019.0030/v1)

## Choosing a recording cadence

Every start below has a full 200 fs window. For a given cadence the observer reads the start and each successive scheduled frame, including the endpoint. Enumerating all possible start ticks includes every writer phase. A real writer with fixed phase supports its own subset. The 64-water rVV10 path records every 0.5 fs integration step. The 128-water Cassone path deposits every 1 fs from a 0.5 fs integrator. Each comparison shares the same physical path, enrollment, weights and cutoff across observers. [Cassone and Martelli trajectory](https://doi.org/10.5281/zenodo.10029720)

| Cadence | Cassone starts exceeding tolerance / 17,801 | Largest absolute error, points | rVV10 starts exceeding tolerance / 19,501 | Largest absolute error, points |
|---|---:|---:|---:|---:|
| 10 fs | 7 | 2.54 | 176 | 4.73 |
| 5 fs | 0 | 1.70 | 20 | 2.05 |
| 2 fs | 0 | 0.72 | 0 | 1.11 |
| 1 fs | 0 | 0.00 | 0 | 0.00 |

An earlier evaluation found 10 fs sufficient at 1,800 selected origin–phase combinations. The full aligned-start census uncovered exceptions even with a zero-phase writer on rVV10. Three of 1,951 zero-phase starts exceeded tolerance at 5 fs. At 1 fs, every rVV10 survival label is exact for aligned starts and ends on this record. A 1 fs writer skips just one interior tick at a time, and across all 2,016 oxygen pairs there were zero isolated one-tick absences bounded by two inside ticks. This also explains the 1 fs result without relying on cancellation between classes.

## Can a user repair an archive they already have?

Linear interpolation of squared separation between two inside frames cannot produce an exit. We froze a local cubic Hermite interpolation using the two adjacent frames to estimate slopes. It can produce an interior maximum. We classified a pair as having exited whenever that maximum reached 12.25 Å². Independent derivative-root and Bernstein subdivision calculations agreed on the interpolated crossing decisions. We sealed predictions before scoring against dense first exits.

On three starts in each of 29 independent SPC/E boxes (87 starts total), the 25 fs cubic reconstruction lowered mean absolute contrast error from 0.347 to 0.237 points. Both methods met tolerance on those starts. On the held rVV10 path it lowered mean absolute error from 0.629 to 0.518 points and recovered 41 genuinely missed pair-origin exits at the price of one spurious exit among 30,339 enrolled pair-origins. It still missed 122 exits, with a maximum contrast error of 2.539 points. At 50 fs the same approach left 34 of 193 rVV10 starts outside tolerance. Neither interpolated cadence met the frozen every-start requirement. The separate follow-up froze the finer cadence census after 10 fs missed twice on these 193 starts.

For retrospective analyses of these two specific records, 2 fs met the two-point tolerance at all tested aligned starts. For a mandatory decision on a new trajectory with known origins, record first exits at the integration step. The 37,302 overlapping windows constitute an exhaustive check of two finite segments. They do not estimate a new preparation's reliability. The results address the water observer. Testing historical ACEMD incidence still requires the frozen matched producer cohort. [Earlier preparation-level test](https://sciscape.io/p/585de77bc6d06721eb2291bbc6899ad3fbae619c0f463eba815b961cc5237eac) · [ACEMD paper](https://arxiv.org/abs/2612.15283) · [Physical validation methods](https://doi.org/10.1371/journal.pone.0202764)

Run `bash files/replay.sh` from the extracted result directory on Linux with Python 3.10+, Bash, gzip and util-linux. The reconstruction uses 2, 3 and 4 ps SPC/E origins and 193 rVV10 origins from 0.10 through 9.70 ps on a 50 fs grid. The cadence census uses 22–40 ps of Cassone and 0–9.95 ps of rVV10. All trials retained every scheduled origin. [Reconstruction freeze](files/plan.md) · [Cadence freeze](files/cadence-plan.md) · [Origin and phase counts](files/cadences.csv) · [Pair and endpoint results](files/summary.txt)

[Source credits and reuse](files/attribution.md)
