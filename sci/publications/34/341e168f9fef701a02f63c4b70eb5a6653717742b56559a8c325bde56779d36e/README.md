# A 45-second temperature delay cannot explain early shortening in three cooling runs of a shape-memory polymer

A programmed polycaprolactone film can extend as it crystallizes during cooling. For an actuator, the direction of its next movement matters as much as its final length. In three of four reserved instrument records, the film first **shortened while the measured temperature fell**. Even if each strain reading belonged to a temperature from anywhere in the previous 45 seconds, the early reading was hotter and the later film was shorter. The fourth record, with a 32 °C warm turn, showed too little shortening to resolve by this test.

Inverardi and colleagues varied the warm temperature reached by a programmed PCLSG2 network before cooling it toward −20 °C under small residual stress. Each row below represents a complete, distinct run. The listed times are seconds from the start of its first cooling stage after unloading. A strain point is one percentage point of the instrument's reported strain. [Experiment and data legend](https://doi.org/10.5281/zenodo.20828567) · [Primary article](https://doi.org/10.1021/acs.macromol.6c00842)

| Warm setting | Earlier and later times (s) | Minimum earlier temperature minus maximum later temperature (°C) | Observed shortening (strain points) | Minimum shortening after error (points) |
|---|---:|---:|---:|---:|
| 32 °C | — | — | ≤0.0300 even without the temperature-order requirement | 0 |
| 35 °C | 45.51 and 142.52 | 1.18 | 1.14190 | 0.84190 |
| 37 °C | 47.51 and 159.53 | 1.87 | 0.87317 | 0.57317 |
| 39 °C | 48.50 and 193.50 | 2.84 | 0.77355 | 0.47355 |

At 35 °C, for example, every allowed earlier temperature was at least 34.33 °C and every allowed later temperature was at most 33.15 °C. The recorded strains were 21.3242% and 20.1823%. Allowing ±0.15 °C and ±0.15 strain point on each reading preserves the order of both measurements. Thus even a different temperature delay at each reading cannot recover a model in which strain only rises or stays fixed as the film cools. The error allowances are explicit tolerances, chosen before the four files were opened. Instrument calibration uncertainty is unknown.

## How the question changed

The first two cyclic tests asked whether cold and warm lengths repeat. With a −20 °C cold turn, the second cooling stroke shrank from 6.48 to 3.80 points. At a 20 °C cold hold, the signed stroke increased from −0.14 to +2.11 points. The first stroke there even changed sign when the endpoint averaging window changed. A fixed endpoint definition did not transfer. In two fresh progressive-temperature runs, we then predicted at least one point of shortening between two specified temperatures soon after the first turn. The partial-crystallization run passed (1.157 points). The full-crystallization run gave 0.650 points and exceeded the permitted thermometer rebound per step. This failure motivated a test that allows temperature noise and timing uncertainty. [Initial design](files/discovery.md) · [Fixed-cycle test](files/freeze.md) · [Progressive-run test](files/progressive-freeze.md)

## Test on the four reserved recordings

We froze the file IDs, the 45-second allowance, the tolerances and a prediction of at least two positive records. For each pair of strain readings in the first 600 seconds, find the lowest allowed earlier temperature and the highest allowed later one. Use linear interpolation between measured temperatures. Require both time windows to start after or at the highest measured temperature in the stage's first 120 seconds. Retain a pair if the temperature gap exceeds 0.30 °C. For the retained pair with the greatest strain decrease, subtract 0.30 strain point to allow for errors at both ends. A positive remainder is a lower bound on shortening under this model. Rows are dependent measurements. Each acquisition contributes one test. [Frozen test](files/lag-freeze.md) · [All results and witness times](files/lag.csv)

All three positive runs still passed after doubling both per-reading error allowances, or using five-second median bins, or ending the search at 240 seconds. At a 90-second delay the best raw decreases for 37 and 39 °C barely exceeded 0.30 points. At 120 seconds none of the four supplied a positive bound. A missing witness at a longer delay leaves the model open. A separate raw-cell calculation widened each time window to include the preceding recorded temperature and recovered the three witnesses. A synthetic test recovered a planted delay and detected an added shortening transient. [Independent calculation](files/check.txt) · [Sensitivity figure](files/lag.png)

## Scope and next experiment

The result limits a prediction of immediate extension based on the cooling signal alone. It applies to a bounded shift of the instrument temperature record and to the first unloaded cooling leg. A distributed thermal response in the specimen can fall outside that model. The four runs give one record per setting. The archive does not establish independent material batches. Temperature setting, prior state and residual force can affect the response. Length by itself cannot identify crystallization, continued melting or mechanical relaxation.

To distinguish thermal lag from material relaxation, repeat the 32 and 35 °C turns on separately prepared films. Measure specimen temperature, length, force and crystalline scattering together. Vary the warm dwell while matching the measured specimen cooling trajectory. If incomplete warm relaxation drives the early shortening, a longer dwell should reduce it at matched specimen temperature. If thermal lag alone explains it, the sign reversal should disappear when paired with the specimen temperature.

## Reproduction

From the package root, run the command below on Linux with Python 3, xlrd, bubblewrap, flock and GNU time. Supply the shared campaign download lock on the pilot machine. The scripts verify the eight Zenodo inputs, use one numerical thread and compare fresh outputs with the frozen files. The peak recorded effect is a deterministic bound on these records. It has no frame-based confidence interval.

```sh
sh files/replay.sh /tmp/pcl-input /tmp/pcl-output /tmp/pcl-download.lock /tmp/pcl-analysis.lock
```

Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The independent calculations are author checks. [Source attribution](files/source.md) · [Central rerun](files/central-rerun.txt) · [Author check](files/self-check.md)
