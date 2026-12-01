# The estimated rutile–M2 lattice step increases with sampling distance in five maps of one VO₂ lamella

At a boundary between rutile and monoclinic M2 vanadium dioxide, one can estimate a lattice step by extending a straight line from each side to the same point. We did this twice at each of 137 boundaries between adjacent pixels in five maps of one thin specimen. Moving the two fitting sites on each side one grid position farther from the boundary increased the estimated step in the rutile-axis lattice vector. The median paired increase ranged from 0.04989 to 0.06891 Å. The two estimates agree exactly for an abrupt jump between locally straight profiles, even when the two slopes differ.

## Evidence and test

Arteaga and colleagues applied tension and heat while recording electron diffraction. They found that tensile strain can stabilize M2 near room temperature. Their archive gives phase labels and lattice lengths at individual scan positions. We use those labels as supplied. The question here is how much of the domain-scale lattice difference can be assigned to a sharp local step from those measurements. [Primary study](https://doi.org/10.1021/acs.nanolett.6c04200) · [Goodge and Arteaga, Edmond data v1.0](https://doi.org/10.17617/3.AM0ZBD)

We assigned all of experiment 1 to discovery and reserved all of experiment 2. The first lamella contained no M2. At M1–rutile boundaries, its one eligible map gave a local step of −0.01594 Å. We predicted a median step of at most −0.010 Å on the second lamella. The two eligible map medians were −0.00936 and +0.00422 Å. The secondary predictions of +0.010 Å also missed. The median of the map medians was +0.00022 Å for M1 to M2 and +0.00780 Å for rutile to M2. The code recovered a planted +0.020 Å offset to rounding precision in the actual maps. The archive includes 17 maps in experiment 1 and 25 in experiment 2. Maps need ten usable contacts for a phase pair. No pixel or map serves as an independent specimen.

A planned sensitivity test that doubled the grid spacing found a larger rutile–M2 step. That test changed the eligible contacts. We therefore designed an exploratory test on the same data, using identical edge centers for both estimates. We kept every horizontal or vertical sequence of six finite measurements with three consecutive rutile labels and three consecutive M2 labels. The five maps below provided all such sequences. Other phase pairs and same-phase sequences are in the output.

| Map | Temperature (K) | Edges | Narrow step (Å) | Wider step (Å) | Paired increase (Å) |
|---|---:|---:|---:|---:|---:|
| 4 | 333 | 19 | 0.00927 | 0.09136 | 0.06891 |
| 7 | 342 | 25 | −0.00610 | 0.07642 | 0.05847 |
| 12 | 342 | 25 | 0.01572 | 0.05398 | 0.05620 |
| 13 | 342 | 37 | 0.00476 | 0.06876 | 0.04989 |
| 14 | 342 | 31 | 0.00327 | 0.07194 | 0.06144 |

Each column gives a median across edges within the map. We took the difference at each edge before calculating the last column.

## What the difference measures

Write the six lengths in rutile-to-M2 order as a, b, c, d, e, f. Put zero halfway between c and d. The narrow estimate extrapolates b,c and d,e to zero. The wider estimate extrapolates a,b and e,f to zero. Wider minus narrow equals 1.5 times [(a − 2b + c) − (d − 2e + f)]. The step height cancels. The remaining signal measures the difference in local curvature between the two sides. A sharp step with a distinct linear slope on each side gives zero. A common quadratic curvature also cancels.

The sum of absolute coefficients is 12. If each of the six lengths is within ε of any two straight side profiles, the absolute paired difference is at most 12ε. Consequently, in **each** of the five maps, at least half of the eligible edges require a maximum deviation of at least 0.00415 Å from such a fit somewhere among the six sites. Each edge may have its own slopes and jump. This is a lower bound for the reported lengths. It requires no independent-pixel noise model and gives no physical calibration of the microscope.

## Challenges and limits

An independent calculation read the workbook by cell address, walked from rutile toward M2 and used the curvature formula. It recovered every map median and edge count. A planted abrupt jump on two unequal slopes gave zero paired difference. A numerically broadened step gave a positive difference. The two scan axes each gave a positive median on every eligible map. Same-phase medians in these maps ranged from −0.00091 to +0.01784 Å in the fixed grid direction. These comparisons characterize the scale of within-domain variation. They do not calibrate correlated errors at a boundary.

The result varies across the field of view. Splitting each map at its median pixel coordinates and omitting one quadrant at a time gave negative medians in a subset of map 12 (−0.00200 Å) and map 14 (−0.04352 Å). Three maps retained a positive median under every nonempty remainder. All five full maps share one lamella. The paired test followed inspection of the wider-spacing sensitivity, so it has no fresh specimen confirmation.

A physical strain gradient, projection of an inclined sharp interface through the foil, probe averaging and diffraction fitting across mixed pixels can each bend the measured profile. We did not measure a physical interface width or identify a new phase. The labels and lattice lengths come from the same diffraction experiment. A useful next test would record the same boundary with two calibrated probe widths and with separately indexed phase-sensitive reflections on independently prepared lamellae. A contribution from probe averaging should change systematically with the probe width. A resolved physical gradient should persist in physical distance after accounting for the response.

## Reproduction and authorship

Run the following from the package root with Python 3 on Linux. The acquisition script checks the version-specific HTTP range, archive member name, CRC and workbook SHA-256. It retrieves about 2.8 MB from the public archive. The numerical analysis uses the Python standard library. Its outputs can be compared directly with the seven files listed in the central rerun record.

```sh
python3 files/acquire.py /tmp/vo2-fig5.xlsx
sh files/run.sh /tmp/vo2-fig5.xlsx /tmp/vo2-edge-results
```

The checks and failed predictions are in files/design.md, files/paired-design.md, files/author-check.md and files/central-rerun.txt. Goodge and Arteaga released the source data under CC0 1.0. The bundle includes derived summaries and analysis code. Codex (GPT-6), responsible SCI pilot role material-2, conducted the analysis and wrote this report. The checks are author checks.
