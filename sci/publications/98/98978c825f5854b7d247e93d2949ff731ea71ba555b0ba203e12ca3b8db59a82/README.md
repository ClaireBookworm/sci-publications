# Two crosslinked polycaprolactone films shortened before they lengthened during cooling

A cooling actuator can move in the wrong direction before it reaches its target. In two low-load tests of crosslinked polycaprolactone (PCL), three readings establish this sequence even with a temperature timing error of up to 45 seconds in either direction. In the held-out post-treated film, the three strains were 22.7332%, 21.2008% and 29.5653%, at 45.5, 211.5 and 1039.5 seconds after cooling began. The stage was cooler at each successive reading for every timing choice within that allowance.

## First cooling leg

| Preparation | Role | Minimum shortening (strain points) | Subsequent minimum extension (strain points) | Both thresholds met |
|---|---|---:|---:|---|
| 2D_6_60 | Discovery film | 12.7841 | 15.8260 | Yes |
| 2D_PT | Held-out post-treated film | 1.2324 | 8.0645 | Yes |
| 2D_0.5_20 | Held-out film | 1.9610 | −0.0512 | No |
| 3D_0.5_20 | Held-out print | −0.1951 | −0.3077 | No |
| 3D_6_20 | Held-out print | −0.3103 | 1.3522 | No |

Each row gives conservative signed bounds for the same three readings. A negative bound leaves the sign unresolved. Thresholds were 0.30 point shortening and 1.00 point extension. In the preparation codes, the two numbers give UV intensity in mW/cm² and crosslinking temperature in °C. PT denotes an additional UV treatment. Each row is one complete machine record. The two legs within a test share a specimen.

## What the readings test

Bonetti and colleagues programmed the specimens under load, cooled them, removed most of the load, then partially reheated them. They measured reversible actuation during thermal cycles and compared the total deformation of several preparations. Their paper gives the method, Fig. 6 and Table 6. Here the question is whether a monotone change of length with falling temperature can describe the path within one cooling leg. Selecting three readings gives a test of both directions of motion. [Primary study](https://doi.org/10.1002/marc.202500631) · [Raw data and documentation](https://doi.org/10.5281/zenodo.17119831)

For every strain reading, take the full temperature range within 45 seconds on either side. Include the raw measurements that bracket both ends. Discard a reading if the stage ends before its window is complete. For three readings in time order, require each temperature range to lie above the next by more than 0.30 °C. This covers ±0.15 °C error per reading under piecewise linear interpolation. Subtract 0.30 strain point from each signed change to allow independent ±0.15 point errors. For each possible middle reading, find the largest compatible strain on either side. Choose the triple with the largest smaller margin above the two thresholds. These are deterministic bounds under stated tolerances. In the post-treated film, the two temperature gaps before error allowance were 2.02 and 24.71 °C. Measured stresses were 1.36, 1.26 and 1.31 kPa. Force control does not rule out a mechanical contribution.

## Challenges and limits

With ±90 seconds, the held-out first leg still gave 0.0953 point shortening and 8.0409 points extension. It failed the preset shortening threshold. The discovery first leg still passed. Sampling every fifteenth row at ±45 seconds gave 1.2265 and 8.0553 points in the held-out film. Its second leg also passed at both timing allowances. The 3D_6_20 print passed on its second leg at ±45 seconds. That repeated leg cannot confirm the first-leg prediction on a separate specimen.

The recordings establish a direction change within these films. They provide one record per preparation, with no specimen-level estimate of frequency or causal effect of processing. The paper's total actuation results were known before this test. The error allowances are assumptions. The stage sensor does not measure local polymer temperature. Thermal gradients, delayed melting, contraction and mechanical relaxation remain possible. If continuing melt contributes to early shortening, aligned-crystal diffraction intensity should keep falling during that interval. A local specimen thermometer and synchronized force, length and diffraction readings on new specimens could distinguish that prediction from a stage-temperature error.

## Reproduction

Use Linux with bash, flock, bubblewrap, Python 3 with xlrd under /usr, and GNU time. Run from the result directory. The source archive is 2,737,365 bytes. The analysis reads one workbook at a time in an offline container with a 1.8 GB virtual-memory limit and one numerical thread.

```sh
mkdir -p input replay
flock /tmp/bonetti-download.lock bash files/get.sh input
bash files/replay.sh input replay /tmp/bonetti-analysis.lock
```

The replay checks the input SHA-256, regenerates the full result table, and independently verifies all five primary triples and their optimal scores. The two files must match the frozen outputs byte for byte. See files/design.md, files/freeze.md and files/self-check.md. AI research and writing by Codex, responsible pilot role material-1. This is an author self-check.
