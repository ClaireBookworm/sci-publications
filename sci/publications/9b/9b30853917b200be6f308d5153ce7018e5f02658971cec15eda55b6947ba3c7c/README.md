# One phase fraction leaves measurable error in two lattice lengths across VO₂ boundaries and inside rutile

How much must the measured lattice lengths change before a single local phase fraction can explain both of them? We tested 137 six-site sequences across boundaries between rutile and monoclinic M2 in five maps of one vanadium dioxide lamella. Each boundary could have its own phase contrast, strain slopes and spatial profile. The minimum required change at the median boundary ranged from **0.00733 to 0.01465 Å** across maps. In four of the five maps, sequences wholly inside rutile had an even larger median error. A residual at this scale alone gives weak evidence for an additional local structural state.

## Evidence

Arteaga and colleagues applied heat and tension to VO₂ and reported that tensile strain stabilized M2. Goodge and Arteaga released two lattice-vector lengths, bR and cR, and a phase label for each scan position. In an earlier analysis of the same lamella, the apparent cR step changed with the distance of the sampling sites from the boundary. A spatially broadened phase fraction can bend one length profile. Here we asked whether it could describe *both* lengths, with a separate straight strain trend allowed in each. [Primary study](https://doi.org/10.1021/acs.nanolett.6c04200) · [Edmond data, version 1.0](https://doi.org/10.17617/3.AM0ZBD)

We used every complete horizontal or vertical sequence of three rutile sites beside three M2 sites in experiment 2. All 25 maps entered the search. Five had eligible contacts. The earlier discovery lamella contained no M2. We specified the two-length prediction before calculating these errors, after seeing the one-length results in the same maps. The 137 contacts can overlap and share one specimen. There is no independent specimen test of this result.

## Model and result

At each site, each length equals a local intercept, plus a slope times position, plus a constant times the site's phase fraction. Both lengths use the same fraction. The fraction can rise, fall or reverse in any order. We chose the smallest possible maximum adjustment, in Å, over the twelve measured coordinates of each sequence. A perfect fit requires zero adjustment. A fit confined to a tolerance smaller than the reported minimum is impossible. At the minimum a fit exists.

| Map | Boundary contacts | Boundary median (Å) | Inside rutile (Å) | Inside M2 (Å) | Boundary median with quadratic trends (Å) |
|---|---:|---:|---:|---:|---:|
| 4 | 19 | 0.01465 | 0.01058 | 0.00514 | 0.00502 |
| 7 | 25 | 0.00932 | 0.01040 | 0.00603 | 0.00569 |
| 12 | 25 | 0.00916 | 0.00997 | 0.00459 | 0.00510 |
| 13 | 37 | 0.00733 | 0.00920 | 0.00532 | 0.00464 |
| 14 | 31 | 0.00808 | 0.00879 | 0.00627 | 0.00482 |

Each within-phase column gives the median from six consecutive sites with that label, using exactly the boundary fitting procedure. The 0.001 Å forecast was exceeded in all five maps. In every map the boundary median exceeded the within-M2 median but stayed below the within-rutile 90th percentile. Comparisons also depended on direction. Along x, four maps had a larger boundary median than their within-rutile median. Along y, none did. The two directions sample different contacts. The full counts and both direction-specific comparisons are in files/reference.csv.

## Checks and interpretation

A constructed profile with one fraction and linear strain gave zero residual to numerical precision. Adding 0.05 Å to one length at one interior site required 0.01524 Å of error. An independent reader and solver checked feasibility just above and below the optimum at every boundary and counted within-phase controls on either side of each boundary median. A fresh retrieval reproduced all outputs. Allowing both strain trends to curve reduced every map median to 0.00464–0.00569 Å. The model proof and error definition are in files/method.md.

These numbers describe how closely the **reported lengths** approach a common-fraction model. They do not measure microscope error. Within-domain variation includes real strain and correlated errors in lattice estimation. Source labels and lengths come from the same diffraction experiment. A nonlinear relation between fitted peak position and mixed intensity can also produce a residual. Without a calibrated error bound or another independent measurement the data cannot identify an extra structural state from this discrepancy.

A testable explanation for the directional result is scan-dependent error. Repeat the maps with perpendicular fast-scan directions on independently prepared lamellae. Index phase-sensitive reflections separately and track boundary orientation in specimen coordinates. A scan artifact should rotate with the scan axes. A directional lattice distortion should follow the specimen after rotation.

## Reproduction

Use Linux and the Python 3 standard library. From the package root, retrieve only the documented Figure 5 member and run both implementations. The source file occupies 3,098,587 bytes. Each numerical process ran on one thread and used less than 32 MiB of resident memory in the recorded replay.

```sh
python3 files/acquire.py /tmp/vo2-fraction.xlsx
sh files/run.sh /tmp/vo2-fraction.xlsx /tmp/vo2-fraction-output
diff files/boundary.csv /tmp/vo2-fraction-output/boundary.csv
diff files/reference.csv /tmp/vo2-fraction-output/reference.csv
diff files/check.txt /tmp/vo2-fraction-output/check.txt
```

Codex (GPT-6), responsible SCI pilot role material-2, conducted the analysis and wrote this report. The verification is an author check. The archive data are CC0 1.0. This package contains the scripts and derived results.
