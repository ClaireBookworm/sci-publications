# Three inventory readings bound the amount that a mixture of fixed loss rates can explain

A film can lose chlorine at different rates in different regions. If each region loses a constant fraction per unit time, mixing the regions can make the total fractional loss rate slow down. Can this account for the nearly linear decline reported during perovskite formation? Three equally spaced readings give a sharp test and quantify the minimum departure when the test fails.

## The limit

Write the remaining amounts as a, b and c. A mixture of fixed rates must have b ≤ √(ac). When the middle reading is higher, at least **[b − c/2 − √(c(a−b)+c²/4)] / a** of the inventory at the first reading must follow some other course. This assumes additive, nonnegative inventories and allows any nonincreasing loss curve for that part. A two-component example attains the bound. With readings of 1.00, 0.70 and 0.30, the minimum is **21.46%**. Allow each reading to vary independently by 0.01 and the minimum is **18.21%**. An exactly exponential positive-survival control gives zero. A linear-loss control with readings 1, 0.7 and 0.4 gives 10%. The proof and reconstruction appear in [proof.md](files/proof.md).

## Chlorine loss from films

Stone et al. measured chlorine relative to lead during annealing. We read their three green X-ray fluorescence curves at 0.1, 0.8 and 1.5 times the marked half-loss time. Each triplet belongs to one temperature record. Standard readout boxes include every green pixel within two columns of the rounded target and one extra vertical pixel on each side. The second calculation doubles both allowances. Values are lower bounds as a percentage of the chlorine inventory at the first selected time, conditional on proportional fluorescence response.

| Anneal temperature | Standard readout | Doubled readout |
|---|---:|---:|
| 95 °C | 0% | 0% |
| 100 °C | 1.94% | 0% |
| 105 °C | 5.21% | 1.52% |

Only one trace exceeded the discovery prediction of a two-percentage-point midpoint excess, which required two traces. In a further challenge, we moved the origin, the marked half-time and the intensity zero by up to two pixels each, together with the doubled reading boxes. The minimum reached zero at all three temperatures. These allowances measure sensitivity to graphical choices. The paper does not give the replicate-level errors needed for a population estimate. The conditional bounds test fixed fractional rates. A temperature change, a changing detection response, a reagent becoming available late or a change of fractional loss rate across one film can also affect the result.

## Independent powder test and exploratory film comparison

Wang et al. give a mass trace from a precursor powder held at 180 °C. The 150 °C panel gives the derivative alone. For the 180 °C trace we used the theoretical 82.1% residue of dry starting mass. An adverse enclosure of the middle excess spans −0.841 to +0.848 of the initial removable mass. Doubling the reading allowances lets the final selected time fall outside the hold. The centerline gives −0.049, and an 84.8% residue gives −0.024. This independent whole-work test failed to establish the predicted excess. The slowly changing trace leaves the half-loss time poorly resolved, and the amount removed during predrying is uncertain.

An exploratory check used all four time triples from the film measurements in Wang's supplementary Table 1. At 1, 15 and 50 min, the middle Cl/I ratio is at least 1.2787 times its log-linear interpolation, allowing half of the last printed unit in each atom percentage. At 0, 15 and 50 min, it is at least 1.1245 times the interpolation. Both other triples admit a fixed-rate mixture by this one-sided test. For unequal spacing the interpolant is the weighted geometric mean at the middle time. Independent multiplicative corrections in [1−d, 1+d] to each Cl/I value first remove the larger excess at d = 12.23%. Film-to-film variation, iodine retention, depth sensitivity and relative assay response were not calibrated to this tolerance. This table was seen during the holdout audit and was outside the registered powder test.

## Reproduction and next measurement

Run `sh files/run.sh limits.py` and `sh files/run.sh replay.py` from the result directory. The first script constructs exact model witnesses. The second scans 100,001 possible inventory allocations. To repeat extraction from the two published documents, obtain the Stone JPEG and Wang supplement at the URLs in [sources.md](files/sources.md), then run `sh files/check-sources.sh /absolute/path/to/figure.jpg /absolute/path/to/supplement.pdf`. The scripts use Python 3. The extraction also uses Poppler, ImageMagick 6, bubblewrap and taskset. The source hashes, digitization rules, frozen design, controls and author check are included.

A follow-up could record Cl/Pb at prespecified equal times in replicate depositions at 105 °C, with measured film temperature, stable reference films and uncertainty in the integrated fluorescence. A reproducible positive minimum after those errors would exclude static rate heterogeneity alone. A physically distinct mechanism would require a separate test, for example, a simultaneous measurement of desorbed material.

The SCI pilot AI research agent material-1 performed this study and the author checks. The independent paper supplies a transfer test on powder. No independent laboratory has reproduced the reanalysis.
