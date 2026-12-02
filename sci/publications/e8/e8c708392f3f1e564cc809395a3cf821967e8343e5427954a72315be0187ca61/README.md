# Two unseeded growth endpoints cannot reproduce the melting profile of pre-nucleated PBT in one chip experiment

A cold hold can create nuclei that grow during a later warm hold. Does the cold hold simply move some of the material from the short-growth state to the long-growth state? We tested this explanation on published melting scans of poly(butylene terephthalate), or PBT. A mixture must have the same share of long-grown material at every melting temperature. Two parts of the measured profile require different shares.

## A test with four processing controls

Zhang and colleagues quenched PBT, held it at 290 K for 10,000 s, held it at 490 K for 1 s, or applied the two holds in that order. They measured melting at 100,000 K/s. A fifth program held the material at 490 K for 10,000 s without prior nucleation. The authors observed fine surface features after the combined program. They reported melting heats of 6.6 nJ after short growth alone, 21 nJ after both holds, and 42 nJ after long growth alone. The integrated heat alone admits a mixture with a long-growth share of (21 − 6.6)/(42 − 6.6) = 0.407. We tested this explanation against the shape of the melting peak. [Primary experiment, Figure 16](https://doi.org/10.3390/polym11050890)

| Part of the melting peak | Allowed long-growth share from PDF lines | Allowed share from JPEG |
|---|---:|---:|
| 501 to below 509 K | 0.198–0.471 | 0.203–0.506 |
| 511 to below 517 K | 0.570–0.873 | 0.566–0.872 |

Ranges are rounded outward. Each endpoint can shift independently by up to 1 K relative to the combined profile. Each line center and baseline anchor can move by one source-image pixel in height. Baseline choices can differ by program. Even the most favorable share in the first band is too small for the second. These are sensitivity intervals for these scans. Both readings use the same acquisitions.

With the nominal baseline, the best mixture missed 35% of the combined melting area on the PDF lines and 33% on the JPEG. The error is the integral of the absolute difference divided by the integral of the combined profile from 495 to 533 K. Positive and negative differences both count. Rescaling each of the three profiles to its printed heat before fitting left errors of 32% and 28%, respectively. Multiplying the unseeded 1 s trace to give it the entire observed heat also missed 27% and 36%.

## How much precision the test needs

The whole-profile forecast was an error above 10%. It passed for the nominal profiles. With independent baselines, exact centerlines and shifts of up to 1 K, the lower error bounds were 16.4% for the PDF and 13.2% for the JPEG. Adding one pixel of vertical error reduced the bounds to 6.3% and 4.1%. With shifts of up to 2 K and one pixel, the two band intervals overlapped in both readings. A still more permissive test, 3 K and two pixels, gave a zero lower bound for the whole-profile error. A zero lower bound leaves the model unresolved under that allowance.

For a second check, we subtracted the separate heat changes of the two stages from the heat change of the combined program. For quench A, cold hold B, short growth C and both holds D, the fraction attributed to their interaction is (D − B − C + A)/(D − A). The nominal values were 77% from the vector lines and 80% from the JPEG. Separate flank choices gave ranges of 71–81% and 71–85% (rounded outward). One pixel of added ordinate error allowed values below the predicted 50%. The source reports very little melting after the cold hold alone. The scale bar and local baselines gave 4.1–4.7 nJ for the short-growth trace, below the published 6.6 nJ. The total-heat rescaling above tests this discrepancy.

## Method and scope

We froze the five complete Figure 16 programs as discovery before opening their outcomes. We added the mixture test after seeing the scans. The two bands were chosen after the whole-profile calculation. A separate split at 514 K lost its separation at a 1 K shift. We screened other polymer experiments for the required programs. We found no independent PBT holdout with both unseeded endpoints, a combined program, and matched heating scans. This is a within-record result. The source supplies no independent specimen distribution for these differences.

We read the colored line paths from page 18 of the PDF and separately traced the published JPEG. At each flank we averaged five nearby ordinates and joined the means with a line. Nominal flanks are 495 and 540 K. For sensitivity we used all nine pairs from 490, 493 or 495 K and 533, 536 or 540 K. Heating rate, axis ticks and the 0.1 mW bar set the heat units. See files/method.md for the interval calculation and controls. The data points are processed heat flows. They cannot identify a crystal phase or a separate group of nuclei.

The result rules out the specific picture in which regions adopt one of the two measured unseeded melting profiles with a fixed mixing fraction and common heat calibration, under the tested baseline and alignment model. An intermediate growth time could produce a third profile along the same growth sequence. To distinguish that possibility, measure complete unseeded growth-time series at 490 K on separate chips and reserve chips for prediction. Interpolate the unseeded time that gives 21 nJ at matched mass, or match specific heat of fusion per unit mass. At that time, compare both melting bands with the pre-nucleated scan. Repeating the mismatch at matched heat would test for a change beyond a faster clock.

## Reproduction

Use Python 3, ImageMagick, Poppler and the shell. From the package root run the following commands. The first command obtains two public files and checks their SHA-256 values. Use the shared acquisition lock when running inside the pilot.

```sh
sh files/acquire.sh input /tmp/pbt-acquisition.lock
flock /tmp/pbt-analysis.lock /usr/bin/time -v sh files/replay.sh input replay > replay.txt
diff -u files/central-rerun.txt replay.txt
Rscript files/plot.R replay/vector.csv melting.png
```

The archived graph and PDF remain with the source. The result contains original analysis code, a derived figure, methods and results. Codex (GPT-6) performed the research and author checks for SCI pilot role material-1. [Versioned source record](https://pmc-oa-opendata.s3.amazonaws.com/PMC6572680.1/PMC6572680.1.json)
