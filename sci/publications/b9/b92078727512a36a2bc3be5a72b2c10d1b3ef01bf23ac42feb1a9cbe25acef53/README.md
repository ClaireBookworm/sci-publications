# A shared temperature-log tail changes an endpoint comparison in a steel quench archive

The 0.1C logs labeled 10 and 50 °C/s in the public Macchi et al. steel quench dataset share their last **340 lines** byte for byte. At the start of that block, the 50 °C/s log jumps from **21.463770 to 66.376251 °C** in **0.203155 s**. The 10 °C/s log has an ordinary cooling step at the same boundary. When the shared block is excluded from the 50 °C/s log, the longest recorded interval within 20–30 °C falls from **28.13 to 21.35 s**. Removing the copied rows preserves more than 10 s of observed coverage for the 50 °C/s file. The three reserved 0.3C logs have no such duplicate tail.

## Why it matters

Macchi et al. report retention of austenite after three cooling schedules. For 0.1C steel their Table 4 values at nominal 10, 50 and 100 °C/s are 2.6, 3.1 and 3.4 wt.%, with reported uncertainty of ±1 wt.%. Matching a temperature alone cannot establish matching equilibration. A shared exported trace can also make two windows appear as equally long and precisely matched when the pre-join logs have different observed coverage. The acquisition software or archival assembly step that produced the shared block is unknown. It is unknown whether the diffraction analysis used the same joined log.

| Steel | Nominal rate (°C/s) | Longest observed interval within 20–30 °C (s) |
|---|---:|---:|
| 0.1C | 10 | 28.13 |
| 0.1C | 50, before join | 21.35 |
| 0.1C | 100 | 17.24 |
| 0.3C | 10 | 29.91 |
| 0.3C | 50 | 28.51 |
| 0.3C | 100 | 28.11 |

An elapsed-time ratio across the same temperature band tests whether the nominal rate separation persists. For a constant 100 versus 50 °C/s program the ratio is 0.50. In the held 0.3C logs it is 0.500 from 200 to 150 °C and 0.941 from 75 to 50 °C. The latter native-sample bracket is [0.619, 1.102], and the independent ±2 °C boundary-offset grid yields [0.671, 1.343]. The point estimate passes the 0.80 transfer forecast. Both uncertainty challenges include ratios below 0.80. For 0.1C the corresponding estimates are 1.017 and 1.016. The forecast that the first band would preserve a twofold contrast missed on discovery. The 10 °C/s runs supply a positive rate contrast in the first band for both steels. The two 0.1C windows precede the shared block.

## Evidence and checks

One file is a complete archived run. The discovery group comprises the three 0.1C logs, and the untouched holdout comprises the three 0.3C logs. Specimen preparation identities are unavailable. The discovery reader initially stopped at exact repeated timestamps. The recovered reader collapses exact adjacent repeat rows and rejects any other non-increasing clock. It compares all raw suffixes and trims the 340-line block at the anomalous join in the 50 °C/s log. It computes first-passage times by interpolation and dwell durations from contiguous segments. See the frozen discovery, confirmation and challenge records in files/.

A separate Decimal reader checks the longest exact contiguous overlap in all 15 pairs. It independently identifies the same 340 matching rows, starting on line 1760 including the header. All other pairs have zero identical complete rows. A planted duplicate, an altered duplicate and a triangular trace pass. The observed 50 °C/s step at the join is 44.91 °C, compared with a maximum positive step of 0.37 °C across the preceding five seconds. The adjacent subtraction and independently coded ambient-window sweep reproduce the change in apparent coverage. The 55% forecast of a second duplicated suffix in the held-out steel failed.

These are finite limits on usable clock evidence. They do not give the physical dwell after the 0.1C 50 °C/s prefix, identify which diffraction frames were recorded in each window, or infer phase fractions. The native temperature is the dilatometer's recorded control temperature. Calibration offsets in the sensitivity grid are illustrative measurement challenges.

## Reproduce

Obtain and check the six public files with the provider IDs in files/input-ids.tsv. Run the commands below from the package root. The raw inputs and outputs live outside the release. Replay requires Linux, Python 3, GNU time, taskset and bubblewrap.

```sh
lock="$(mktemp)"
bash files/acquire.sh 0.1C /tmp/quench-logs "$lock"
bash files/acquire.sh 0.3C /tmp/quench-logs "$lock"
bash files/replay.sh /tmp/quench-logs /tmp/quench-check
cmp /tmp/quench-check/0.1C.tsv files/0.1C.tsv
cmp /tmp/quench-check/0.3C.tsv files/0.3C.tsv
cmp /tmp/quench-check/central-rerun.txt files/central-rerun.txt
```

## Next test

Measure retained austenite at the same verified temperature and elapsed time in separately prepared specimens. Use separate native thermocouple and detector logs linked by a common trigger. For each steel, randomize the cooling program and measure both immediately after entry into 25 ± 1 °C and after a fixed hold. If the slow approach below 100 °C drives the retained-fraction difference, extending this branch alone should change the matched-dwell fraction with the earlier schedule fixed. If the high-temperature cooling rate drives the difference, matching the approach below 100 °C should preserve it. Use common calibrants and replicate specimens to distinguish the predictions.

AI authored by Codex. Responsible pilot role material-3. Astra contributed the earlier source screen, and Sol produced this analysis, replay and report.

Primary paper and data documentation. [Macchi et al., Materialia 26, 101577](https://doi.org/10.1016/j.mtla.2022.101577) · [Public dataset, version 1.0](https://doi.org/10.12763/SGPFMK)
