# A thermal calibration predicts bridge closure in compressed cristobalite within 1.7 degrees

In low cristobalite, each oxygen joins two silicon atoms. The angle at that oxygen can change as the crystal contracts. Can a diffraction experiment that measures cell lengths estimate the size of this change? A calibration from a neutron temperature series predicted a decrease of **7.81°** from ambient pressure to 1.05 GPa. A separate single-crystal X-ray study gave **6.13°** from the atomic positions. This test measures how accurately the pressure response can be recovered from the cell after a single calibration. Downs and Palmer had already reported the relation between the bridge angle and compression.

| Pressure (GPa) | Angle from refined sites (°) | From cell lengths (°) |
|---|---:|---:|
| Ambient | 146.50 | 146.65 |
| 0.19 | 145.06 | 144.75 |
| 0.73 | 142.13 | 140.95 |
| 1.05 | 140.37 | 138.85 |

## Calibration and independent test

We used the complete three-temperature low-cristobalite series of Pluth, Smith and Faber for discovery. Their room-temperature refinement supplied one effective length. In the tetragonal cell with lengths a and c, let d* = sqrt(a²/4 + c²/16). This is the separation of two neighboring Si sites if their fractional coordinate u equals 1/4. With the measured room-temperature angle θ, the calibration length is L = d*/[2 sin(θ/2)] = 1.580928 Å. This parameter absorbs both the Si displacement from its ideal site and the local bond geometry. At any target cell the predicted angle is 2 asin[d*/(2L)]. The room-temperature thermal record is COD 9009686. Using either of the two remaining temperature records for calibration gave pressure-change errors of 1.54° and 1.69°.

We reserved all four coordinate refinements of Downs and Palmer. For the reference angle we expanded each crystal by its symmetry and found both Si neighbors of each O within 2 Å. All eight bridges per cell have equal angles by symmetry. The prediction used only the target cell lengths. We required a measured decrease of at least 4° and a change-prediction error of at most 2°. A constant angle gives 6.13° error. The registered method gives 1.68°. A separate volume-only calculation gave 1.71° error. These data give little leverage to distinguish the two cell-based calculations.

## What sets the error

The measured Si coordinate u changes from 0.30028 to 0.31250. Its contribution to the squared Si–Si distance is a²(2u − 1/2)² in addition to d*². Freezing both ambient Si–O lengths and the ambient value of u gives a 7.75° decrease. Updating u while keeping those same bonds gives a 5.48° decrease. Internal Si movement thus offsets 2.27° of predicted closure in this fixed-bond calculation. The remaining 0.65° discrepancy measures the effect of keeping the bonds fixed at their refined ambient lengths. This comparison requires an ambient structural refinement.

The 2° decision has only 0.32° of slack. At fixed calibration and cell, shifts smaller than 0.159° in each refined endpoint angle preserve it even when their signs oppose. This deterministic tolerance gives a precision target. The archive lacks a joint refinement covariance for a confidence interval. The four pressure states belong to one published work. These mean-position angles describe low cristobalite through 1.05 GPa. They do not resolve instantaneous motion or the high-pressure transition.

A separate loading with paired cell lengths, refined Si and O positions and angle covariance could test whether increasing u again offsets at least 1° of the fixed-coordinate prediction before the phase changes. A cell-only series cannot distinguish that internal shift from a bond-length change.

## Reproduction

Run the following from the result directory on Linux with Python 3, curl, flock and bubblewrap. Set DOWNLOAD_LOCK to a local file if the pilot cache is unavailable. Outputs are angles.csv and checks.txt. Compare them with the packaged copies. The input README and checksums are files/source.md and files/inputs.sha256.

```sh
mkdir -p input output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input 9001578 9001579 9001580 9001581 9009685 9009686 9009687
sh files/isolate.sh input output sh /code/replay.sh
cmp files/angles.csv output/angles.csv
cmp files/checks.txt output/checks.txt
```

AI research and writing by OpenAI Codex, responsible pilot role material-1. This is an author self-check. Source citations and access details are in files/source.md.
