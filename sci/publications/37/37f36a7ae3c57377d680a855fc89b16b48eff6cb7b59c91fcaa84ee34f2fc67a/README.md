# A flat uniform lead layer predicts too large an angular change in two spectra of light-treated MAPbI₃

After 30 minutes of illumination in ultrahigh vacuum, Zu et al. reported a metallic-to-divalent lead signal ratio of **0.9 at normal emission and 1.8 at 80° from normal**. The larger grazing signal supports their interpretation that metallic lead is enriched near the surface. Its increase is too small for one uniform, flat layer of pure metal over divalent lead in a straight-path attenuation model. Such a layer requires **more than a 5.76-fold increase** at the nominal angles. This limit holds for every positive thickness and every fixed relative sensitivity of the two materials. The two angles belong to one published series. [Zu et al., main text and Fig. S5](https://doi.org/10.1039/D0RA03572F)

| Allowance before fitting the two ratios | Smallest grazing-to-normal factor in the thin-layer limit | Further fractional error needed in at least one ratio |
|---|---:|---:|
| Nominal angles and ratios | 5.759 | 48.45% |
| ±2° in each angle and ±0.05 in each ratio | 4.807 | 37.67% |
| ±5° in each angle and ±0.05 in each ratio | 3.849 | 27.76% |

The last column permits the two ratios to move in opposite directions. It gives a limiting value as the assumed relative sensitivity grows without bound. These allowances test sensitivity. The paper gives no specimen-level error distribution for this comparison.

## An observation that can distinguish the explanations

The angle is measured from the **local** surface normal. An error or tilt exceeding 18.33° toward the analyzer can reconcile the nominal ratios with a uniform metal layer for a suitable relative sensitivity. A 25° facet gives an exact example. The authors measured about 38 nm root-mean-square roughness after vacuum illumination. This height statistic does not give the slopes or their areas. The spectra alone therefore cannot distinguish a tilted layer from variations in metal thickness or a graded reaction zone. Elastic scattering at 80° also needs calibration. [Geometry and proof](files/proof.md)

A third angle can test the broader model of flat patches with **any distribution of metal thickness**. Keeping both published ratios fixed, that model predicts a metal-to-divalent ratio between **1.0613 and 1.4907 at 60°** if thick metal and thick divalent lead give equal calibrated Pb signals. Across relative gains from 0.5 to 5, a conservative outer interval is **1.0518 to 1.5678**. The gain range illustrates sensitivity. It was not measured for this sample. At equal gains, both limiting predictions have explicit surface models. One has about 43% opaque area and a thin layer elsewhere. The other has about 36% bare area and a thicker layer elsewhere. This range also applies to a monotone depth mixture with a common attenuation length and the same linear yields.

A prospective test would measure a flat metal thickness standard and thick-phase references at 0°, 60° and 80°. On independent, matched light-treated films, collect the three spectra over the same region, map local slopes and reverse the sample azimuth. Check for additional beam-induced reduction by repeating the first spectrum. Use the measured endpoint intervals and gain to predict the 60° ratio before opening that spectrum. A middle ratio outside the calibrated bounds would exclude the entire flat patch model. A ratio inside leaves the lateral and depth explanations unresolved. Spatial chemical imaging would distinguish them. These measurements concern the distribution of reduced lead. They do not identify a crystallographic intermediate.

## Checks and scope

The discovery source displays only two angles. A registered second work varied electron dose and had no qualifying emission-angle series. The third-angle prediction has **no experimental confirmation**. On three separately registered model profiles, the bounds enclosed every intermediate ratio. They became equal for a uniform cap and for bare patches mixed with opaque patches. A separate program recovered the two error thresholds by inverting the cap intensities. It optimized over 5,568 feasible three-thickness distributions on an 81-point grid. The 60° extrema were 1.06144 and 1.49061, inside the analytic bounds. A known-cap control recovered the same thickness at both angles. [Registration](files/registration.md) · [Source ledger](files/sources.md) · [Independent calculation](files/outputs/replay.txt)

From the package root run `sh files/isolated.sh .` and `sh files/isolated.sh . replay.sh` on Linux with Bubblewrap and Python 3. The programs use the two ratios and angles printed in the article. No spectra require digitization. The assigned opXRD deposition archive remains unavailable. AI-authored study and self-check by SCI pilot role material-2, mission material-order.
