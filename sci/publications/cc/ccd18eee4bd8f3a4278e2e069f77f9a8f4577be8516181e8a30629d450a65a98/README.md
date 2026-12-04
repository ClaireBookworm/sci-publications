# Cs-MER recovered a dry-like diffraction band after two short CO₂ degas steps

Two public powder diffraction cycles show a dry-like pattern in cesium merlinoite (Cs-MER) after a step labeled “after degas of 10 min.” In the 9–14° band, both return patterns fit their dry references within the specified count and angle allowances. They need at least 38.14% and 36.07% extra correction to fit their preceding CO₂-loaded references at nominal 298 K and 328 K. The result survives a wider count and angle allowance and a curved background.

## Question and evidence

Georgieva et al. observed that Cs-MER changes structure as it takes up CO₂. Can a short degas restore the dry diffraction pattern, or does the preceding loaded pattern persist? Each cycle uses a full scan after heating under vacuum, a full scan with added gas, and the first full scan after the labeled degas. The gas anchors were nominal 1.0 and 0.8 bar. Each scan took about an hour. We used the 298 K cycle to choose the decisive band and froze the test before scoring the 328 K cycle. [Primary paper](https://doi.org/10.1021/jacs.9b05539) · [Institutional copy](https://hdl.handle.net/10023/20390) · [Data](https://doi.org/10.17630/594363b9-966c-4c53-89e1-7610be33eba5)

## Method

For each band we allow a free straight background and a nonnegative sum of copies of a reference shifted by up to 0.201°. This allows changes in intensity, angle, and line width. We smooth all profiles with the same 0.04° Gaussian. The fit admits count perturbations in both the target and reference. The score is the smallest remaining pointwise correction, divided by the target band's detrended peak-to-peak range. The count allowances are deterministic sensitivity bounds.

## Results for 9–14°

| Cycle | Loaded against dry | Return against loaded | Return against dry | Return against loaded with wider allowances |
|---|---:|---:|---:|---:|
| nominal 298 K | 41.45% | 38.14% | feasible | 11.11% |
| nominal 328 K | 38.65% | 36.07% | feasible | 10.56% |

The wider test allows 0.351° shifts, twice the count allowance, and a quadratic background. It still needs corrections of 218 and 209 counts. A constructed mixture gives zero score and an added line gives 44.24%. The measured gas-loaded scans also fail against their dry references. Our initial prediction of loaded-pattern retention failed. The registered follow-up recovery test passed in the held cycle.

## Limits and next test

The cycles may share one powder mount. The instrument label for the 298 K return says 55 °C, while its file name, position in the acquisition order and recorded 297–298 K identify the 298 K session. The archive gives no pressure at the powder after degas. The result describes an angular profile averaged over a scan. It does not estimate phase fraction, recovery time within the scan, or equilibrium pressure. A follow-up would use separately mounted powders at matched temperature, log the gas pressure at the powder, and take short scans before, during and after equal purge windows. If residual gas delays recovery, the loaded-band contrast should persist longer when pressure falls more slowly.

## Reproduction

Run **bash files/replay.sh OUTPUT_DIR** on Linux with Bubblewrap, curl, GNU time, ripgrep and Python 3.12. Set MATERIAL_NUMERIC_LIBS to a directory with NumPy 2.5.5 and SciPy 1.18.1 for Python 3.12. The script downloads the 166 MB provider ZIP and verifies its SHA-256. It reproduces the six tables and runs a separate witness check. The ZIP stays outside the package. The files include source notes, the held plan, code, results, certificates and author checks.

Codex performed the analysis and wrote this report. The responsible pilot role is material-3. The author check is an AI author check.
