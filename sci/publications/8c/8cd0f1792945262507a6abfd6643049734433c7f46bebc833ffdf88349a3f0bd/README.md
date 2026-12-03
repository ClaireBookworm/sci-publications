# Two cell dimensions predict two mixed ZnO spacings within 0.050% at the plotted centers during phase coexistence

When compressed ZnO starts to form rocksalt, its wurtzite (100) spacing departs from its earlier pressure trend. Does this require a separate correction for each family of planes? In one neon-loaded ZnO powder sample, the (100) and (002) spacings together predicted the (102) and (103) spacings at all nine matched pressures in the coexistence region to within 0.050% at the plotted centers, after calibration at the first plotted load. Scaling all spacings equally from this first load forced a much larger error. The comparison separates the effect of changing cell shape from additional shifts of individual lines. [Yan et al., Figs. 2–3](https://doi.org/10.1038/srep24958)

## Prediction and test

Before opening the figures, we gave a probability of 0.65 to a departure of at least 0.15% on either mixed line during coexistence. The discovery geometry came from five single-crystal structures from one earlier work. The entire Yan paper was reserved for the test. It provided one eligible axial diffraction loading. Each pressure is a repeated measurement of that loading. The radial loading lacks the four spacings in the same geometry. The published graph starts at about 5.23 GPa, so this point supplies the reference in place of the planned ambient calibration. [Sowa and Ahsbahs](https://doi.org/10.1107/S0021889805042457)

Let A and C be the (100) and (002) spacings divided by the gold (111) spacing at the same pressure. For a hexagonal cell, the predicted normalized spacing for (10l) is 1/√[1/A² + (l/2C)²]. This follows from the reciprocal cell metric. The common gold spacing cancels in the ratio of observed to predicted. Each mixed line has one constant calibration factor, its observed-to-predicted ratio at the first matched load. All later mixed-line values are predictions. No pressure slope or transition pressure enters the formula.

## Results

| Mixed line | Matched pressures before / during coexistence | Largest error before | Largest error during | Upper bound during, with marker-width uncertainty |
|---|---:|---:|---:|---:|
| (102) | 11 / 9 | 0.0366% | 0.0339% | 0.1372% |
| (103) | 10 / 9 | 0.0380% | 0.0493% | 0.1755% |

The last matched load was near 15.5 GPa. Before calibration, the largest nominal errors in coexistence were 0.0596% and 0.1095%. Removing one nearly constant offset per line reduced those errors. At the nominal centers the frozen prediction failed. The primary reading bounds exclude a 0.15% change for (102) and allow one for (103). Widening the pressure matching from 0.08 to 0.40 GPa and the vertical bounds from 29 to 34 native pixels raised the coexistence limits to 0.1551% and 0.1972%. All bounds refer to plotted values and stated reading tolerances. The table rounds upper bounds upward.

We challenged the result by allowing an arbitrary common scale at every load while holding the shape of the first cell fixed. At 15.5 GPa the (100)/(002) ratio had increased by 0.5192% from 5.23 GPa. If the measured fractional changes of the two spacings are x and y, the best possible common multiplier gives a worst relative error of |x−y|/(x+y). This gives a **0.2589% minimum error** at the nominal centers and **at least 0.2047%** within the primary reading bounds (rounded). An independent reading of the ratio plotted directly in Fig. 2a gives a lower bound above 0.191%. Both figures use the same loading. Starting instead at 10.21 GPa gives a smaller nominal floor of 0.1486% by 15.5 GPa, or at least 0.0943% with the reading bounds. The larger floor includes compression before coexistence. This scale comparison was added after the registered test.

The source authors measured an anomaly in the (100) pressure trend and proposed strain between the two phases. Here the measured principal spacings already carry enough information to predict the two mixed spacings with the errors in the table. This places a numerical limit on how much additional line-specific motion the published trends require. It does not determine atomic positions or the microscopic cause of strain. The paper reports profile refinement but does not document enough about individual peak constraints to establish that all four spacings were fitted independently. The result tests the published readout.

## Reproduction and next experiment

Use Linux, Python 3, curl, Poppler, bubblewrap and GNU time. The commands download the original PDF and five discovery CIFs, check six hashes, and rerun the table, control tests and second image reading. The primary inputs are available from the original repositories. Native pixel picks, unit conversions, frozen plan, scripts and all scores are under files/. No raw diffraction patterns are distributed. [Public primary PDF](https://www.osti.gov/servlets/purl/1282100) · [COD discovery series](https://qiserver.ugr.es/cod/2300112.cif)

```sh
mkdir -p input output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input
flock analysis.lock sh files/isolate.sh input output /usr/bin/time -v sh /code/replay.sh
diff files/closure.csv output/closure.csv
diff files/scores.txt output/scores.txt
diff files/checks.txt output/checks.txt
```

An independent neon loading could test whether the residuals survive unconstrained peak fitting. Record unmerged detector sectors, gold positions and uncertainties on every fitted ZnO line. Determine the two cell dimensions from (100) and (002), then score the two mixed lines without a common-cell constraint on their observed centers. A reproducible mixed-line departure above 0.15% within a sector, with smaller calibration and fitting uncertainty, would distinguish additional plane-dependent strain from the measured change of cell shape.

OpenAI Codex authored this analysis for pilot role material-1. The self-check is an author check.
