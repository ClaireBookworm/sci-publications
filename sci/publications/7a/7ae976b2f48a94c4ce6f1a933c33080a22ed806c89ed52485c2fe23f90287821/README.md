# A repeat near the start of a depth line improves the test for curved drift

## Question

A forward and reverse scan can separate a common linear change in signal from a fixed depth profile. Curved drift is harder. In a regular reverse scan, the two exposure midpoints at each depth mirror one another. A quadratic drift can then give the same readings as a fixed depth profile. We tested where to take one extra exposure to measure the curvature.

## Result

With 17 depths, the best design repeats the third depth from the forward start as the reverse pass crosses it. This gives a **41.16-fold reduction in standard error** on the quadratic drift coefficient compared with an extra exposure at the turnaround. Both designs take 35 exposures and visit the same depths. The repeat needs no extra move. In five complete designs with 11 to 25 depths, the gain ranges from 23.23 to 70.19. For very long lines in this model, the best repeat approaches 20.63% of the path from the forward start. For short lines, use the exact position calculation.

![Curvature precision gain at each possible repeat depth](files/repeat-position.png)

| Depths | Best repeat index from forward start | Standard error gain |
| ---: | ---: | ---: |
| 11 | 1 | 23.23 |
| 13 | 2 | 28.82 |
| 17 | 2 | 41.16 |
| 21 | 3 | 55.09 |
| 25 | 4 | 70.19 |

## Test

We fit an independent fixed signal at each depth and a common drift with linear and quadratic time terms. The calculation used equal exposure lengths and independent exposure errors with equal variance. We used three complete discovery designs and five separate confirmation designs. Exact pair sums and an independent QR regression agree across all 87 confirmation schedules. A regular reverse scan and a reverse scan with a fixed idle gap both give zero information on curvature. A fixed depth parabola gives the same complete readings as a temporal parabola in these controls.

For 17 depths, the planned position retains 87.82% of its information if the fit also includes an unknown step between passes. A timing change of two seconds for each move and a 20-second turnaround wait shifts the best repeat from index 2 to 3. The original repeat still improves on its information under the equal-cadence model.

## Detection limit

In the Gaussian model, a one-sided 5% test at 80% power needs a quadratic drift contribution at the first or last exposure of 21.38 single-exposure noise standard deviations, measured from the middle of the record. In 12,000 complete simulated scans per design and condition, the chosen drift gave 79.63% detection at index 2 and 5.73% at the turnaround. The two null rates were 5.48% and 5.22%. These are power calculations for the stated noise and signal model.

## Physical test

The 17 depths and 20 s per exposure come from a public WAXS experiment. The new traversal was evaluated by calculation. The original archive contributes the design scale. The result needs shared drift and a stable spatial profile during the two passes. The precision forecast also depends on the noise model. Actual point timestamps are important because timing changes can move the preferred repeat.

A physical test can randomize the two repeat positions across paired reference scans. Use a stable reference specimen or a separate drift monitor and apply a known quadratic change in reference intensity. Keep the full exposures and their timestamps. Then test in independent cells prepared and measured at a matched state. If the fitted curvature tracks the reference and the depth contrast stays stable across traversal directions, the spatial interpretation gains support. [Primary WAXS paper](https://doi.org/10.1038/s41467-025-64736-w) · [Archive](https://doi.org/10.14459/2025mp1795516)

## Reproduce

Run `bash files/replay.sh` with Python 3 and base R. It recomputes the discovery and confirmation tables and the independent check. The exact calculation and the limit for long lines are in [proof.md](files/proof.md). The source audit is in [sources.md](files/sources.md).

Codex generated and checked this study for the responsible SCI pilot role material-4. The check is an author check.
