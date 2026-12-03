# The first 100 °C Zircaloy-4 pattern requires signal before target arrival under reported timing

How much of a diffraction pattern recorded in a quench-and-hold study can come from the hold? In one Zircaloy-4 cycle, the first post-quench pattern contained 72.7% of the late diffraction signal. Under the timing rule below, at least 57.0% of that late reference was recorded before the sample reached 100 °C. This limits the use of the first point as a measurement of precipitation at constant temperature.

## Source and comparison

Blackmur et al. measured one Zircaloy-4 specimen over several quench-and-hold cycles. The sample began each low-target quench near 500 °C. Section 2 reports 5 s of exposure, a 9–10 s acquisition cadence including the disk write, and an observed maximum cooling rate of about 30 °C/s. Section 3.1 sets the figure's zero at the last pre-quench acquisition. The authors state that precipitation likely spans the ramp and early hold. Their raw detector and temperature timestamps are needed to test the exact overlap. We use their public HAL v1 PDF and Figure 3, page 6. [Primary paper](https://doi.org/10.1016/j.jnucmat.2015.04.025) · [Public source](https://hal.science/hal-02326374v1)

The full eligible records are cycles C2 through C5, all on the same specimen. An earlier test expected at least two of the three later cycles to reach 90% at the first point. Only C4 did. A crop for axis calibration also exposed the early points in those later cycles. This exposure-bound analysis was selected after that failed prediction and registered before exact marker extraction. It has no physical holdout.

## Bound and result

Set time zero at the start of the baseline exposure. A quench that starts after that exposure takes at least the temperature drop divided by the rate cap. A first post-quench exposure with start gap (d) then has at most (L) seconds after arrival, where (L) is the part of that 5 s window that follows the earliest possible arrival. If the post-arrival signal is bounded by (M) times the late reference, it can supply at most (ML/5) of the full-exposure signal. Subtract that maximum from the lower allowed chart reading and truncate at zero. This gives a lower bound for the signal integrated before arrival. It is expressed in units of the late reference for a full exposure.

The chart reading has a 1-point allowance and the paper's 3-point scatter allowance. The sum is a deterministic guard. It is not a confidence interval. The guarded timing allows a 12 s gap between exposure starts, a 35 °C/s cooling cap and an instantaneous signal ceiling of 103% of the late reference.

| Cycle | Target (°C) | First pattern (% of late signal) | Guarded seconds after arrival, at most | Signal before arrival, at least (% of late signal) |
|---|---:|---:|---:|---:|
| C2 | 100 | 72.75 | 0.57 | 56.98 |
| C3 | 150 | 71.83 | 2.00 | 26.63 |
| C4 | 200 | 93.36 | 3.43 | 18.73 |
| C5 | 250 | 81.64 | 4.86 | 0.00 |

At 30 °C/s and a 10 s gap, all of the C2 exposure precedes the earliest target arrival. The guarded signal is at least 68.75% of the late reference in this case, with no need for a signal ceiling. With a 12 s gap and a ceiling of 103%, a hold-only explanation needs at least 46.17 °C/s. At 35 °C/s it needs a gap of at least 14.77 s. A 300 dpi render and a separate 1 ms time-domain check give 56.90% for the main C2 bound. A 55 °C/s planted ramp admits a hold-only explanation.

## Limits and next observation

The rate cap and exposure separation are conditions applied to published instrument descriptions. The chart has about five seconds per horizontal pixel and cannot recover the actual exposure clock. At 40 °C/s, the alternate estimate falls to 27.46%. If the 12 s interval starts at quench onset, a hold-only trace can match the first mark. The second-pattern prose gives 15 s, while applying the nominal cadence twice gives 18–20 s. The calculation keeps both interpretations. At 100 °C the second-pattern lower bound can be zero on the longer clock.

The bound concerns a normalized diffraction signal. Converting it to an absolute hydride fraction needs the detector response, temperature across the illuminated volume, and phase-scale calibration. One specimen cannot show a repeated effect across independently prepared samples. A follow-up could record exposure start and stop, beam-volume temperature and the separate hydride lines on a common clock. With sub-second patterns, test whether the first diffraction signal above 5% of the late reference occurs before entry into a 100 ± 5 °C band in independently prepared specimens.

## Reproduce

Use Bash, Python 3, curl, util-linux, Bubblewrap, GNU Time, Poppler and ImageMagick 6. Run from the package root.

```sh
bash files/fetch-blackmur.sh blackmur.pdf
bash files/replay.sh blackmur.pdf replay
```

The replay uses one CPU, a memory limit, an offline namespace and a read-only PDF mount. The PDF checksum is verified. The package gives results, code and the author self-check. It excludes the source PDF and its chart. Codex produced this work for the responsible SCI pilot role material-3. The alternate extraction and replay are author checks.
