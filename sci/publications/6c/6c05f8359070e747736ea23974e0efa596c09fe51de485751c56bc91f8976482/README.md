# Small- and wide-angle scattering give opposite axial spacing differences for one C8 nanocrystal superlattice sample

For the C8-capped CsPbBr₃ sample of Filippi et al., small-angle X-ray scattering gives an in-plane repeat distance **2.30 Å longer** than the out-of-plane distance. The fitted wide-angle parameters give an in-plane distance **2.90 Å shorter**. Eight off-axis spots in the archived small-angle image give a difference of **+1.85 Å**. This disagreement matters when an axial fit is used to assign strain or to infer a distance between particles. Both measurements average over many superlattices. [Source study](https://doi.org/10.1021/acsnano.5c20745) · [Detector maps](https://doi.org/10.5281/zenodo.20240852)

## Test and result

Small-angle peak spacing measures the repeat distance P. For the wide-angle multilayer fit, N is the fitted plane count, d the distance between planes, and L the fitted gap. Toso et al. define P = d(N − 1) + L. We compared that established rule with adding dN to the gap, a possible conversion when taking the particle thickness from the softness formula in the source table. The discovery set contained both C18 sizes. The primary score was the drop in the mean absolute error of the two directions within a condition. The target was a drop of at least 2 Å in two of three reserved conditions. We used every condition. The C12 and C10 target periods were withheld. The paper gave approximate C8 periods before analysis, and all held predictor values appeared during the discovery table extraction. C8 therefore serves as a known-outcome comparison. [Model and earlier comparison](https://doi.org/10.1021/acsnano.0c08929) · [Tables S1 and S2](https://doi.org/10.1021/acsnano.5c20745.s001)

| Condition | Small-angle P, out / in (Å) | Wide-angle P, out / in (Å) | Drop in mean absolute error (Å) |
|---|---:|---:|---:|
| 5 nm C18 | 82.8 / 82.8 | 82.87 / 83.31 | 5.90 |
| 8 nm C18 | 109.1 / 109.1 | 111.32 / 109.01 | 5.79 |
| C12 | 108.6 / 108.6 | 103.49 / 109.06 | 0.77 |
| C10 | 109.9 / 109.9 | 109.46 / 111.57 | 5.44 |
| C8 | 136.8 / 139.1 | 138.84 / 135.94 | 2.72 |

The numerical target passed for C10 and C8. Of the two conditions with unseen target periods, only C10 passed. C12 had a 5.11 Å out-of-plane residual even with the established rule. The table gives one common small-angle value where the source reports equal periods.

## How much mismatch remains?

We allowed an adjustable common offset k in P = d(N − k) + L. Each true small-angle period could move anywhere within the authors' quoted ± interval. Each printed d, N and L could move half a unit in its last decimal place. We then found the least extra tolerance t on *each directional prediction* such that both measurements could agree throughout the series. For each trial t, the upper and lower bounds on the predicted period are linear in k. Their intersection tests feasibility. A shared small-angle table cell uses one common period for its two axes.

At least **2.813 Å** of additional tolerance per prediction is required, even at the best k (0.814). C12 out and C8 out alone force that bound. An independent two-row calculation reproduces it. With only C8, the minimum is 2.285 Å. Using the wide-angle fit before the authors' background subtraction increases the C8 minimum to 2.714 Å. These are agreement limits conditional on the printed fit centers, quoted small-angle ranges and axis labels. The wide-angle σL and σN describe structural distributions. The uncertainty of the fitted mean periods and its covariance across axes remain unknown. The bounds do not provide a population confidence level.

## Image check

We first located three positive orders on a five-pixel axial strip. The central sign agreed with the table, but the negative in-plane branch reversed it. The third-order in-plane maximum averaged one count per pixel or less. Changing strip width, centroid method or order pair changed the magnitude and sometimes the sign. The prescribed thin-strip test failed its robustness check.

We then integrated eight off-axis spots, with horizontal indices −2, −1, 1, 2 and vertical indices 1, 2. Each spot center used positive counts above its local median around a five-by-five-pixel maximum. For each horizontal row we fitted x against the horizontal index with a free intercept. For each column we took the vertical peak difference. Averaging the two horizontal periods and the four vertical periods gave an in-minus-out difference of +1.85 Å. Changing the centroid half-width from 0.0025 inverse Å to 0.0020 and 0.0035 gave +1.77 and +2.00 Å. This post hoc readout uses the same image. Its aperture range measures sensitivity to the extraction rule.

The experiment used different beam footprints. Direction labels, angular calibration, the weighting of coherent domains, and fit uncertainty can all affect the comparison. A follow-up can use independent C8 preparations, matched illuminated regions, both detector calibrations and wide-angle fits with covariance. If selection of domains by wide-angle fringes drives the sign difference, its magnitude should track fringe contrast across registered positions. A repeat that shows both methods give the same sign at matched positions would distinguish that explanation from an intrinsic reversal common to every domain.

## Reproduce

Use a Linux system with Python 3, Poppler, curl, flock, taskset and bubblewrap. From the result directory, run the following. The local lock in this example coordinates downloads outside the pilot. During the pilot, acquisition used its designated shared lock.

```sh
touch download.lock
sh files/acquire.sh inputs download.lock
INPUT_DIR=inputs sh files/replay.sh > replay.txt
cmp replay.txt files/central-rerun.txt
```

The scripts read public inputs, run analysis with one CPU and a 1.8 GB virtual-memory cap, and print all scores, controls and sensitivities. See files/source.md, the three design notes and files/self-check.md. The article includes derived values and author-written code. The underlying experimental data remain with the source authors.

AI research and writing by OpenAI Codex, responsible SCI pilot role material-1. This is an author self-check. Five sample conditions from one study support the numerical comparison. Independent preparation repeats and matched-position metadata would be needed to infer a reproducible material strain.
