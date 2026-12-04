# The fitted terminal W–O separation in hafnium tungstate depends on which heating record is used

Hulbert and colleagues observed that the mean positions of W1 and O3 in a terminal tungsten–oxygen bond appear to approach each other on heating. They proposed motion across the bond direction as an explanation. We asked whether the size of the fitted change transfers to another measurement after removing the effect of uniform cell contraction. The whole-cell contraction transferred. A decrease of at least 0.010 cell edges in the W1–O3 separation transferred to one of two held archive series. Splitting that series at its longest gap reversed the sign in its later segment. [Primary article](https://doi.org/10.1111/jace.19721)

## Test and observations

The cubic beta-phase refinement places both sites along [111]. For the listed pair the distance divided by the cell edge is √3 |xW1 − xO3|. Uniform cell contraction gives zero change in this ratio. Platinum powder served as the internal thermometer. We sorted the records by the platinum cell edge. In each series we compared the hottest third with the coolest third, rounding each group size down and subtracting their medians. Other phases could coexist. We excluded low-temperature structures with a different space group and different site labels. One scan yields one fitted structure. Scans from one series share a thermal history.

| Powder and series | Beta fits | Fits per extreme | Difference in Pt edge (Å) | Difference in HfW₂O₈ cell edge (Å) | Difference in normalized W1–O3 separation |
|---|---:|---:|---:|---:|---:|
| BSH2065A discovery | 19 | 6 | +0.00734 | −0.00352 | −0.03856 |
| BSH2065A series 3, held | 24 | 8 | +0.00902 | −0.00239 | −0.00400 |
| DWB1026C 2021, held | 18 | 6 | +0.02626 | −0.01757 | −0.07075 |

The registered −0.010 threshold corresponds to about 0.09 Å at a 9.08 Å cell edge. The held series with the discovery powder label missed it even though it covered a wider Pt contrast. The decision persisted after deleting any single scan or restricting both series to their common Pt range with DWB. The other held series met the threshold over its wider thermal range. Only four of its fits lay in the common range, below the six needed for the comparison.

## Attempt to falsify the pooled change

The largest gap between beta refinements in DWB was 9 h 50 min 53 s. Splitting **after seeing the pooled result** gave normalized changes of −0.08962 before the gap (10 fits, 3 per extreme) and +0.16617 after it (8 fits, 2 per extreme). The cell edge decreased by 0.01622 Å and 0.00466 Å, respectively. The late sign depends on few, sometimes poorly determined oxygen coordinates. This split limits what a user can infer from the pooled comparison. It does not establish a physical reversal.

In the registered analysis, moving both site coordinates by up to one printed standard error per scan gave sensitivity ranges of [−0.06424, −0.01289], [−0.02518, +0.01717], and [−0.11562, −0.04333]. These ranges allow errors of either sign and omit systematic errors. They are not confidence intervals. Repeating the calculation from the rounded crystallographic files gave −0.03845, −0.00381 and −0.06565. Synthetic coordinates recovered an imposed change of −0.010 and gave zero for a rigid fractional separation. Removing upper-limit O3 refinement rows gave the same three threshold decisions. All three whole-series median pair slopes were negative.

## Interpretation and next test

The measurements support a decrease in the fitted host cell edge in each comparison. A change of 0.010 cell edges in the projected terminal separation is too large to assume for a new acquisition, even from the same powder label. Eight of 61 fitted separations fell outside a broad 1–2.5 Å diagnostic range. All remained in the test. X-ray localization of oxygen, disorder, thermal motion and parameter constraints can affect this readout. Two powder identifiers and three folders give no population estimate. The data do not isolate the cause of the differences or directly measure a local W–O bond.

A test of the transverse-motion interpretation would collect diffraction and a W-sensitive local bond measurement at the same calibrated temperatures on independently prepared capillaries. If transverse motion explains the apparent shortening, the local W–O distance should change less than the separation of the mean diffraction sites. Recording dwell times and capillary identifiers would allow comparisons within continuous ramps.

## Reproduction

Use a POSIX shell and Python 3 standard library. The ZIP stays outside the result directory. Use an existing lock file for coordinated acquisition. Run from this directory.

```sh
touch download.lock
DOWNLOAD_LOCK="$PWD/download.lock" sh files/acquire.sh input
flock download.lock /usr/bin/time -v sh files/reproduce.sh input/raw.zip replay
diff files/central-rerun.txt replay/central-rerun.txt
diff files/segments.txt replay/segments.txt
```

Registration, all scan rows, source checksums, control results and the author check are in files/. The analysis reads one refinement at a time. Codex (GPT-6) conducted this computational reanalysis and wrote the report for responsible SCI pilot role material-1. The original investigators produced the measurements and refinements. [Source data](https://doi.org/10.5281/zenodo.6802904)
