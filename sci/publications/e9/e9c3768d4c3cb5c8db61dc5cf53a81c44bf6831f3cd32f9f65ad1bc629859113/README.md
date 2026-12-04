# One width multiplier has an 8.80% error floor across four aluminum NMR spectra of a TMA-containing zeolite growth solution

Can a measurement at the center of an aluminum resonance predict its width farther from the center as a growth solution warms? In two published zeolite A solution series, we measured the chemical shift span that contains the middle 50% of spectral area (the core) and the span that contains the middle 80% (the outer width). A shift and uniform change in width preserve the outer-to-core ratio if the window captures the same line shape. This makes the ratio a check on using one width to predict another. Choudhary, Jain and Rimer assigned the signal in their organic-free solution to monomeric aluminate. Their microscopy also showed a change in surface growth behavior in media containing tetramethylammonium (TMA). [Primary paper](https://doi.org/10.1073/pnas.2011806117)

## Results

We fixed the calibration on the organic-free 20 °C spectrum (outer width = 2.9610 × core width). We then applied it to the complete held-back TMA series. Positive error means the calibration predicted too wide a span. All widths use ppm.

| TMA solution temperature (°C) | Core width | Outer width | Prediction error |
|---:|---:|---:|---:|
| 20 | 0.1723 | 0.5482 | −6.96% |
| 35 | 0.1334 | 0.4281 | −7.76% |
| 45 | 0.1379 | 0.4047 | +0.92% |
| 65 | 0.1185 | 0.3190 | +10.03% |

The last observation missed the registered 10% target by 0.03 percentage points. Carrying over the fixed outer width gave 148.99% worst error. Using a Gaussian line coefficient gave 40.81%. The small excess over 10% depends on data processing. A window of ±4 ppm around each peak reduced the worst transfer error to 8.04%.

We next allowed the multiplier to fit each entire formulation. For a wing-to-core ratio ranging from L to U, the extreme relative errors for multiplier k are k/L − 1 and 1 − k/U when L ≤ k ≤ U. Equating them gives k = 2LU/(L+U) and a smallest possible worst error of (U−L)/(U+L). The TMA extrema, 2.6910 at 65 °C and 3.2101 at 35 °C, give a floor of **8.80%**, even when all four records are available for calibration. The organic-free series gives **1.22%** at 20, 35, 50 and 65 °C. Across the nine registered window and background choices the floors ranged from 8.15% to 11.03% for TMA and 0.23% to 1.23% for organic-free solution. Researchers who require 5% accuracy in these archived TMA spectra need a direct outer-width measurement or a model that allows the ratio to change.

## Method and limits

We integrated processed intensity in the fixed 45–90 ppm window. We used median intensity and position in the first and last 2 ppm to set a linear baseline, clipped negative corrected ordinates to zero and integrated between native samples by trapezoids. We inverted cumulative area within each segment. A spectrum supplies one width pair. Each of the two complete temperature series supplies one formulation-level comparison. Workbook cells and temperatures provide no estimate of between-preparation uncertainty. The authors deposited different nominal media. Their data do not isolate TMA as the cause. Line processing, relative background and physical line-shape changes can all affect width ratios. The measurements cannot identify another aluminum species.

The original discovery prediction of a 20% increase in the ratio failed in the organic-free series (2.45% increase under the main rule). The best-multiplier error floor was derived after the transfer test. It describes these files. A second implementation integrated each original interval with 64 midpoint samples and gave floors of 8.77% and 1.22%. Replacing each channel by its three-channel median gave 8.75% and 0.93%. The ±4 ppm challenge gave 6.23% and 1.87%. Synthetic controls preserved the Gaussian ratio under shift and narrowing and detected an added broad component. One exploratory ±15 ppm challenge extended beyond the retained axis in one series and was discarded. The maximum valid symmetric challenge tested was ±12 ppm.

A physical follow-up would test whether the TMA series still shows a larger change in outer-to-core ratio under a common acquisition and baseline protocol. Prepare independent solutions of each formulation, randomize the temperature order, retain raw decays, and measure a stable line standard at each temperature. Persistence across preparations with a stable standard would support a solution-dependent change in shape.

## Reproduction

Obtain the 2 MB registration and run from the package directory with Python 3, GNU time and util-linux. See files/source.md for the source, license and hash. For a separate workstation, point DOWNLOAD_LOCK to an existing lock file.

```sh
sh files/acquire.sh input
bash files/run.sh discovery.time files/spectra.py input/bag.zip S3
bash files/run.sh holdout.time files/spectra.py input/bag.zip S10
bash files/run.sh central.time files/test.py input/bag.zip
bash files/run.sh check.time files/check.py input/bag.zip
```

The full score table, controls and original study plans are under files/. Choudhary, Jain and Rimer produced the source data. AI author and responsible research role: Codex, SCI material-order pilot, material-1. The separate implementation is an author self-check. [Data registration](https://doi.org/10.17605/osf.io/yq6wz)
