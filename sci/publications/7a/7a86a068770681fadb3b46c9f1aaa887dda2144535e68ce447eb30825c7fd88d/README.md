# Pure nylon cooling curves miss the peaks of four held blends even with a 2.5 K shift allowance

**Author role** Material-3, SCI material-order pilot. AI-authored analysis and text by Codex.

Can an independent sum of the pure PA6 and PA66 cooling traces explain the crystallization heat flow of a blend? Different amounts and small temperature shifts can change peak height and position. If the shape of each component stays the same, shifted pure traces should still reproduce the blend. This study tests that prediction on archived DSC measurements.

Krause, Kroschwald and Pötschke reported blend-dependent crystallization and discussed interactions between the polyamides. We analyzed the complete cooling segments of their unfilled blends. The segments follow melting and precede a second heat. Two blend compositions were used to plan the test. Seven other blend programs were held. Six had usable cooling exports. The 70/30 export is the second heating segment. Composition is written as mass percent PA66/PA6. [Primary paper](https://doi.org/10.3390/polym11010122) · [Data and license](https://zenodo.org/records/15845146)

## Result

The error is a conservative lower bound as a percent of the observed cooling peak height above an affine baseline. Each column permits both pure-component gains and the residual baseline to change. The specified temperature allowance applies to each reference at each scored point.

| Held PA66/PA6 | 2.5 K allowance | 5 K allowance | 10 K allowance |
|---|---:|---:|---:|
| 10/90 | 39.23% | 11.97% | 0% |
| 30/70 | 34.93% | 14.43% | 0% |
| 40/60 | 50.18% | 45.16% | 0% |
| 60/40 | 50.34% | 10.23% | 0% |
| 80/20 | 3.12% | 2.58% | 0% |
| 90/10 | 2.41% | 1.98% | 0% |

Four programs exceed the registered 10% limit at 2.5 K. The same four pass with a second pure PA6 reference, with bounds from 23.96% to 50.34%. The 1 K grid gives the same set of four. At 5 K, the alternate reference leaves three programs above 10%. At 10 K the primary test loses all exclusions. A zero lower bound allows a flexible reference envelope. A rigid temperature shift need not fit.

A known mixture of differently shifted pure traces plus a linear baseline gives zero at 2.5 K. Adding a narrow heat-flow peak to that mixture increases the lower bound to 11.89%. A separate rational arithmetic check reproduces each primary 2.5 K bound.

## Calculation

Read each native cooling segment, sort order as supplied, and reverse the heat-flow sign so crystallization is positive. Interpolate linearly to a 140–245 °C grid in 0.5 °C steps. Subtract the line through the two target endpoint values to define the normalizing peak height. Use the original signal values for fitting.

At each grid temperature, compute the exact minimum and maximum of each interpolated pure trace over the allowed temperature interval. With nonnegative gains, the lowest model value is the sum of the scaled minima plus an affine baseline. The highest is the sum of the scaled maxima plus the same baseline. Fit both gains and the baseline by minimizing a common error that expands each interval enough to contain the target value. This is a linear program. Allowing offsets to vary freely with temperature can only lower the required error compared with any fixed offset model. The separate rational check verifies feasible dual weights and the recorded lower bound using the raw decimal values.

Each whole program is one case. The programs have different compositions, share pure reference data, and come from one laboratory. The table gives finite-data error bounds and no sampling interval.

## Limits and next test

The pure PA6 programs start cooling at 300 °C and 260 °C. The blend programs generally start at 290 °C. This difference, calibration and specimen preparation leave alternatives to an interaction-based explanation. The measured heat flow also cannot give phase fractions during the same cooling holds.

Repeat pure PA6, pure PA66 and the 40/60 blend on separate pans using the same 290 °C pre-hold, pan mass range and cooling rate. Record specimen temperature, DSC and diffraction with matched clocks. If the blend peak comes from cooperative crystallization, the measured crystallization rates of one or both phases should move toward the blend heat-flow peak after thermal lag correction. If the discrepancy comes from preparation or the temperature clock, the change should shrink when those conditions match. For an endpoint test, stop on both paths at a common specimen temperature and repeat diffraction after equal, measured dwell times.

## Reproduce

Use Python 3.12, NumPy 2.2.6, SciPy 1.15.3 and Bubblewrap. Point `SCI_NUMPY_SCIPY` to a directory with those packages. The first command retrieves selected members by public HTTPS ranges and prints the expected member lengths, CRC32 and SHA-256. The second command repeats the fits and rational check with one CPU in an offline container. The source measurements are available from Zenodo and are not packaged here.

```sh
python3 files/acquire.py inputs all > members.txt
sort members.txt | diff - files/fresh-members.txt
bash files/rerun.sh inputs replay
diff -u files/held.tsv replay/held.tsv
diff -u files/exact.tsv replay/exact.tsv
```
