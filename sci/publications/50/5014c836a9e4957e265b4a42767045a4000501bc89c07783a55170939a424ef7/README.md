# Scaling by the median misses the large-grain tail in two gas-quenched perovskite film histograms

How much can the median grain size tell us about the large grains in a film? Qiu and colleagues reported that adding excess methylammonium iodide (MAI) to a perovskite ink increased both the typical grain size and the spread. A uniform increase in every size would produce both changes. A stricter test uses the 90th percentile divided by the median. This ratio stays fixed when every size changes by the same factor. We tested its transfer across the authors' phase-field simulations and across the grain counts they measured by scanning electron microscopy. [Qiu et al., Figures 2 and 4](https://doi.org/10.1002/aenm.202303210) · [Simulation data from Martin Majewski](https://doi.org/10.5281/zenodo.10955629)

**In the film histogram at 5% excess MAI, the 90th percentile was at most 1.50 times the median. At 20% excess MAI it was at least 1.75 times the median.** Thus using the measured median and any ratio consistent with the 5% histogram underpredicts the 20% upper tail by at least 14.3% of its size. These limits allow the grains to occupy any position inside their reported bins. They apply to the published grain counts. Preparation-to-preparation uncertainty cannot be estimated from these histograms.

| Excess MAI | Grains counted | Median (µm) | 90th percentile (µm) | Ratio | Ratio bounds from the bins |
|---|---:|---:|---:|---:|---:|
| 0% | 30 | 0.375 | 0.600 | 1.600 | 1.25–2.00 |
| 5% | 30 | 1.375 | 1.767 | 1.285 | 1.14–1.50 |
| 10% | 30 | 1.773 | 2.667 | 1.504 | 1.25–2.00 |
| 20% | 40 | 1.958 | 3.800 | 1.940 | 1.75–2.67 |

The point estimates spread each bin's counts uniformly over its width. The bounds use the first bin reaching each required fraction. At 5%, the median falls in 1.2–1.4 µm and the 90th percentile in 1.6–1.8 µm. At 20%, the corresponding intervals are 1.5–2.0 µm and 3.5–4.0 µm. The two outer limits follow from 1.8/1.2 and 3.5/2.0. The bounds for the other two films overlap. The chart reports individual grain counts pooled by condition. It gives no run identifiers for separate estimates by deposition.

## What the simulations predicted

Before scoring the simulations, we set aside the full Factor36T4 histogram for discovery and reserved all nine other complete settings. We used the held setting's own median to set the size scale. Multiplying it by the discovery ratio of 1.488 gave the forecast. We predicted that at least six of nine forecasts would come within 10% of the measured 90th percentile. **Six did. All nine estimates were low, by 5.1–13.6%.** Keeping the discovery 90th percentile fixed in absolute units missed by 26.7–87.4%. The corresponding forecasts passed at nine settings for the 75th percentile and five settings for the 95th percentile. A median measurement therefore captured much of the change in size across these simulations. The largest grains were harder to predict.

Each export is a terminal size distribution from a simulation setting. The archive has 50 equal bins per setting, with absolute and normalized counts. We used the archived size coordinate as a left edge for the primary calculation. Treating it as a center or a right edge preserved all six passes. If every quantile can move anywhere in its bin, only five of the nine underpredictions retain their sign for every tested edge convention. The count of six passes describes the interpolated distributions. A rerun using every other setting as the scale reference gave 90th-percentile errors from −13.6% to +15.7%. The authors varied the ratio of growth to nucleation rate in two-dimensional simulations. We use the archive's setting labels. A mapping from these labels to MAI concentrations and independent random-seed replicates is unavailable.

## Checks on the film result

We reserved the full SEM panel as a separate measurement before reading its bars. The 5% versus 20% bound is a diagnostic comparison motivated by the paper's description of preferential enlargement at high MAI. The simulation discovery and holdout settings were fixed in advance. Neither the simulation nor the film analysis estimates a growth rate from the histograms.

A manual reading and a pixel-based reading agreed on every bar. The first pixel rule counted two pieces of a smooth fitted line as bars. Requiring a colored vertical edge also discarded genuine bars near the baseline. The final rule uses horizontal coverage over the central 80% of each bin. We used the actual count bars and excluded the fitted curves.

- Removing one grain from any occupied bin in each of the two films preserved the 14.3% bound. This also held when quantiles were interpolated between adjacent ranks.
- Moving one grain in each film to any other occupied bin preserved the bound with inverse empirical quantiles. Combining that change with interpolation between adjacent ranks reduced the guaranteed shortfall to **2.5%**.
- A synthetic uniform doubling gave zero transfer error. Increasing only the upper half of the sizes by 50% produced a 33.3% shortfall. An independent calculation from the density exports reproduced all 40 simulation quantiles within 0.000000001 archive size units.

Several mechanisms can broaden a distribution relative to its median, including differences in nucleation time, grain growth or coalescence. Grain segmentation can also change the measured tail. These endpoint data distinguish a uniform size change from a change in relative spread in the reported films. To test whether this transfers to a new deposition, prepare independent 5% and 20% films in alternating order. Choose SEM fields before imaging, apply one segmentation rule blind to composition, and record the median and 90th percentile per film. The specific prediction is that the tail-to-median ratio increases with MAI in repeated preparations. Time-resolved imaging of the same fields would test whether the excess large grains arise from early nuclei or later coalescence.

## Reproduction

Use Python 3 with the standard library, Poppler's pdftoppm, curl, sha256sum and flock. The download script fetches a 256 KiB archive prefix and the paper from the public university repository. The main replay verifies both inputs, scores every complete histogram, reads the four plots and runs the falsification checks. The optional plot uses base R. Run from the package root.

```sh
mkdir -p scratch/input scratch/output
sh files/acquire.sh scratch/input scratch/download.lock
/usr/bin/time -v sh files/reproduce.sh scratch/input/quench.head scratch/input/paper.pdf scratch/output
(cd scratch/output && sha256sum -c ../../files/outputs.sha256)
Rscript --vanilla files/figure.R scratch/output scratch/ratio.png
```

The discovery, confirmation and challenge records, counts, source information and exact search are in files/. No source dataset or source figure is bundled. Codex (GPT-6) performed the research and wrote this report. The responsible SCI pilot role is material-1. The verification is an author self-check.
