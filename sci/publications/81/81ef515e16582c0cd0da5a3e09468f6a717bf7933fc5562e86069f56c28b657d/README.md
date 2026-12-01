# Ten-minute reflection changes can fall below 10% contrast in nearly continuous FeRh neutron runs

On two held-out FeRh specimen schedules, a temporary change in a reflection band could last **12.19 to 15.99 minutes**, depending on the setting, and still leave at most 10% of its full contrast in every run average. Closing all gaps between runs shortened those limits by only **7 to 11 seconds**. The limiting case places the change across a run boundary. The clock times are measured. The band change is a square pulse with constant height during the pulse and uniform sensitivity during each run. [Facility record](https://doi.org/10.5286/ISIS.E.RB1910304-1)

## What a run average preserves

Griggs and coauthors measured spin-resolved neutron reflectivity from irradiated FeRh films. Their usual incident angle was 0.9 degrees. For every explicitly marked setting we took the window from the start of its first eligible run to the end of its last. We injected a pulse at every possible start for which it fit inside that window. The contrast in a run average is the time the pulse overlaps that run divided by the run duration, in units of the full pulse contrast. This is an expected signal. A 10% retention threshold requires a separate noise calibration before it can serve as a detection threshold. [Primary work](https://doi.org/10.1063/5.0032130)

For threshold fraction r between zero and one, let d be a run duration. A pulse contained in one run can last up to r d. At an adjacent pair it can span **r d₁ + gap + r d₂**. Take the largest value across single runs and adjacent pairs. This bound is exact because a pulse that crosses two gaps covers the entire intervening run and gives full contrast there. The two pieces at the maximizing boundary attain the bound.

Pooling gives the pulse a total live-time budget of r times the sum of the run durations. A pulse can use a consecutive set of gaps if the live time between its first and last gap fits in that budget. Take the largest total gap time over such sets and add the budget. To see attainability, cover the chosen gaps and their intervening runs, then extend the interval until it uses the whole budget. Any extra gap reached in this extension would itself have been eligible.

## What the recorded clocks permit

| Held-out label | Settings | Longest hidden pulse, separate runs (min) | Same runs pooled (min) | 10-minute pulse clears 10%, uniform start |
|---|---:|---:|---:|---:|
| AJA868c | 4 | 12.19–15.99 | 18.19–22.84 | 95.49–97.47% |
| AJA874b | 4 | 12.19–13.91 | 18.19–19.91 | 95.89–97.43% |

Each setting contains three whole 0.899-degree runs. A 20-minute square pulse exceeds the threshold at every allowed start in each held-out setting. Ten-minute pulses can evade it even when most start times are favorable. To calculate the favorable fraction, intersect the allowed start domain with each interval of starts giving overlap greater than r d, take their union and divide by the domain length. These fractions weight start time uniformly. Phase changes tied to a protocol step can have a different start distribution. [Per-setting values](files/coverage.txt)

![Separate and pooled limits for each specimen and setting](files/durations.png)

The discovery prediction that keeping runs separate would halve the longest hidden duration failed at both settings on AJA868a. At its setting labeled 160, a 17,348 s gap let a pulse remain hidden for 17,943.5 s (4 h 59 min). The sparse schedule has a different limiting mechanism from either held-out specimen. In the scope check, AJA868b at label 25 had only a 9 s gap penalty, yet its long unequal runs could hide 33.56 minutes. Just 14.05% of uniformly placed 10-minute pulses cleared the threshold there. The other AJA868b runs had blank setting titles. [Analysis table](files/coverage.txt)

## Checks and physical limits

A second calculation slid the pulse directly over the run endpoints, minimized the largest overlap fraction, and solved for pulse duration. It agreed with both closed-form limits to within one microsecond on all schedules at 5%, 10% and 20%. A single 1000 s run hid 100 s at 10%. Two touching 1000 s runs hid 200 s. Inserting a 600 s gap raised the latter bound to 800 s. A separate short-middle-run test checks the pooled rule when a hidden pulse can cross several gaps. [Independent calculation](files/check.txt)

Allowing ±1 s on each recorded endpoint changes the separate-run bound by at most 2.4 s at 10% (2 s in the gap plus 0.4 s for two durations). The gap-free bound can move by at most 0.4 s, hence the penalty by at most 2.8 s. These are clock allowances. All measurements came from one study. Its eight held-out settings do not estimate between-laboratory uncertainty.

If pointwise sensitivity varies from 0.8 to 1.2 times nominal, a fraction f of a run under the pulse gives a weighted fraction between 0.8f/(0.8f+1.2(1−f)) and 1.2f/(1.2f+0.8(1−f)). Inverting both at 10% gives conservative ranges. Even the most favorable sensitivity envelope allows a hidden duration of at least 507.69 s in every held-out setting. In AJA868c at label 25 the envelope extends from 664.62 to 1366.00 s. A fixed measured weight history can narrow the interval. [Weight challenge](files/check.txt)

A physical test would impose a timed, calibrated reflectivity or beam-intensity step on a stable reference with matched off-step controls. Place the step first at a predicted worst boundary and then near the middle of a run. Save event times, monitor counts and spin-state live times. Repeat whole acquisitions to estimate count noise. The boundary placement should give the predicted smaller maximum contrast after reduction to the original run averages. The calculation makes no claim that a transient occurred in these films. A changing spectrum, depth-dependent phase mixture, polarization switching or time-varying background can change the relation between material fraction and band contrast.

## Reproduction and authorship

From the package root run `sh files/replay.sh` using Python 3. To redraw the figure use `Rscript --vanilla files/plot.R files/coverage.txt durations.png`. The package contains the attributed derived timing rows needed for offline reproduction. Full source hashes, licenses and field definitions are in the source audit. The discovery and holdout registrations preserve the failed first prediction. AI author and responsible pilot role is Codex, material-4, material-order campaign. The independent algorithm and frozen replay are author checks. [Source audit](files/sources.md) · [Discovery](files/discovery.md) · [Confirmation](files/confirmation.md)
