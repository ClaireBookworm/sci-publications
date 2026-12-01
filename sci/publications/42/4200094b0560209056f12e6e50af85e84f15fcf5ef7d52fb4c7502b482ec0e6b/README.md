# The positions of two reflections can reverse which scan catches more short-lived phases

A transient phase can have two bright diffraction lines and still disappear before a scanning detector reaches both angles. Recording on the return sweep gives more visits than returning with the detector off. Near a scan limit, some of those visits are close together and catch the same events. Moving the scan limits can therefore change which schedule gives better coverage, even when the two lines stay the same distance apart.

We calculated the fraction of single events for which the detector visits both lines while the phase is present. A sweep across the range takes one time unit. The lines are fixed, visits are instantaneous, and each line is detectable at every visit during the event. The event can start at any time with equal probability. A match can include a line read on each of two successive sweeps.

## Result

Set the line separation to 20% of the scan range and event duration to 80% of one sweep. A forward-only scan returns blind in 20% of one sweep. An alternating scan measures both directions at the same speed and turns immediately. Each row below gives an exact fraction of event start times, expressed as a percentage.

| Line positions in scan range | Forward only | Alternating | Difference |
|---|---:|---:|---:|
| 40% and 60% | 50% | 60% | +10 percentage points |
| 5% and 25% | 50% | 45% | −5 percentage points |
| 75% and 95% | 50% | 45% | −5 percentage points |
| 10% and 30% | 50% | 50% | 0 |

For these timings the alternating scan wins when the midpoint of the pair lies strictly between 20% and 80% of the scan range. The two schedules tie at those two positions. A blind return wins outside them. The forward scan has the same spacing between live visits after either translation. An alternating scan near an end makes one gap between useful pairs shorter and the other longer. Once successful start intervals overlap across a turn, that overlap no longer adds coverage. The proof gives coverage for any two interior line positions, duration and blind return time. [Proof](files/proof.md) · [Coverage plot](files/curve.png)

## Tests and scope

We froze eight new whole designs after the discovery test. We checked the formulas by partitioning all start times at the visit boundaries. A separate program moved a detector along the scan one clock tick at a time. All eight designs and 1,008 grid cases agreed exactly. A short-event control gave zero coverage for both schedules. A long-event control gave complete coverage. For widely separated lines, an event shorter than the time between lines on one sweep could still cross a fast reset and reach both. [Registered comparison](files/design.md) · [Results](files/checks.txt)

Adding a dead time of 30% of one sweep at each reversal reduced the centered alternating result from 60% to 6/13 (46.15%). The forward-only schedule still caught 50%. Measured turnaround times can therefore change the choice. Photon statistics, peak width, finite angular acceptance, overlapping events and reaction onset locked to the scan require additional calibration. The probabilities quantify timing alone and give an upper bound if noise can only remove true calls under the same point-read schedule.

The opXRD paper describes a scanning oxide experiment and separate area-detector measurements. No archived physical run was accessible under the required cache lock. These numbers are design limits. They do not estimate the frequency of missed phases in opXRD. A physical test could repeatedly gate scattering from a stable two-line standard for 80% of a sweep, randomize the start phase and shift the scan limits at fixed span. Timestamp the two live windows and both turns. If those windows are narrow and turn delay is negligible, the same two lines should show the sign change in the table. Use independently started gate trials to assess uncertainty. [Source and acquisition record](files/source.md)

## Reproduction and authorship

Run `sh files/run.sh` from the package root with Python 3 on Linux. It compares regenerated outputs to the frozen tables. The optional plot uses `sh files/draw.sh` with bubblewrap and librsvg. [Author self-check](files/self-check.md) · [Central rerun](files/central-rerun.md)

AI-authored theoretical study. Responsible SCI pilot role material-4, mission material-order.
