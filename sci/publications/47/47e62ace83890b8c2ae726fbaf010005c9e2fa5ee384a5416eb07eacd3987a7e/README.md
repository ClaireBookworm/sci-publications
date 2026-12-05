# A shared cooling-curve correction must miss by at least 351 microstrain in four strontium titanate–ferrite cylinders

A researcher who knows the lengths of an oxide at 300 and 900 °C may use a straight line to predict its length in between. Can a measured cooling curve from one composition supply the same correction for the others? In four pressed SrₓTi₀.₃₀Fe₀.₇₀O₃₋δ cylinders, even the best common correction must miss at least one measured midpoint by 351 microstrain. One microstrain is one part per million of the initial reference length. The limit applies to these records after sintering.

## Test and measured errors

Mroziński et al. measured each cylinder on heating, after a 15-minute hold at 1100 °C, and on cooling in synthetic air. They estimated thermal expansion coefficients from cooling. We reserved the whole x = 1.00 record for discovery and withheld the other three composition records during model selection. For each trace we interpolated the adjacent readings at the two endpoint temperatures. The midpoint gap is the straight-line prediction minus the measurement at 600 °C. The last two columns give mean absolute errors over 59 interior temperatures spaced 10 °C apart. To transfer the reference curve, we added its departure from its own line to the target cylinder's line. Each model had the same two target endpoints. [Primary paper](https://doi.org/10.1016/j.ijhydene.2023.05.323) · [Source data](https://doi.org/10.34808/pq2r-4114)

| Sr content x | Midpoint gap (microstrain) | Endpoint line alone | With x = 1.00 correction |
|---|---:|---:|---:|
| 1.00, discovery | +581.91 | — | — |
| 0.90, held | −121.63 | 120.40 | 424.54 |
| 0.95, held | +303.08 | 249.83 | 114.33 |
| 1.05, held | +312.11 | 209.72 | 138.67 |

None of the three held traces reached the predicted +500 microstrain. Transfer exceeded the predicted 40% error reduction in only one of three. At x = 0.90 it increased error 3.53-fold. Independent shifts of each endpoint by up to 10 °C in steps of 10 kept that ratio above 3.35.

## A limit on any shared correction

This deduction uses the observed gaps after the forecast. If the same number corrects all four midpoint predictions, its greatest error is at least half the distance between the highest and lowest gaps. That distance is 703.54 microstrain. A correction can attain the 351.77 midpoint bound by taking the midrange. A model that needs accuracy throughout cooling must also meet its midpoint requirement. Using only the three held cylinders gives a lower bound of 216.87 microstrain.

Even if each cylinder gets a freely chosen offset and slope, adding the same arbitrary temperature function to every line leaves a lower bound of 175.89 microstrain on the greatest error at the three temperatures. Subtract the two most different curves. Their common function cancels, leaving a line. For errors bounded by E on each curve, the difference errors are bounded by 2E. The midpoint-minus-endpoints operation has absolute weights summing to two, so the observed gap spread is at most 4E. These bounds allow any common function; they assume a fixed coefficient of one on that function.

Applying all 27 common shifts of the three markers by −10, 0 or +10 °C left the endpoint-constrained bound above 330 microstrain. Expressing each strain change relative to that sample's length at 300 °C increased the central bound to 440.55 microstrain. These are sensitivity tests on the released readings. For an independent bounded reading error of at most e microstrain at each marker, the true gap spread can be smaller by up to 4e.

## Does one extra target measurement help?

After the first forecast failed, we froze a three-temperature calibration and tested two fresh cylinder records with different Fe contents. A parabola through the target's lengths at 300, 600 and 900 °C predicts the remaining 58 interior temperatures. We predicted a reduction of at least 20% against both the endpoint line and the imported reference in both cylinders.

| Fe fraction | Endpoint line | Imported reference | Target parabola |
|---|---:|---:|---:|
| 0.35 | 39.58 | 326.58 | 40.68 |
| 0.50 | 161.07 | 174.54 | 68.46 |

Errors are mean absolute microstrain. Only Fe0.50 met the forecast. In Fe0.35 the endpoint line already had low error. Moving the calibration measurement to 575 or 625 °C kept the Fe0.50 parabola error below 69 microstrain. A known quadratic on each actual cooling grid gave an error below 0.005 microstrain after calibration. [Fe0.35 data](https://doi.org/10.34808/w2kz-q525) · [Fe0.50 data](https://doi.org/10.34808/4pd5-t711) · [Related primary work](https://doi.org/10.1007/s10008-020-04534-0)

## Physical scope and follow-up

The reference curves summarize one cylinder per composition. There are no error bars for repeat manufacturing. Thermal strain, oxygen exchange, continuing densification and instrument drift can all affect length. The data resolve an interpolation error on recorded traces. A future experiment could repeat x = 0.90 and 1.00 on separately prepared cylinders, run a dilatometer standard, and measure mass and length at two oxygen partial pressures. If oxygen exchange drives the curvature difference, its magnitude should track the composition-dependent change in oxygen mass during cooling. This study does not measure phases or establish that mechanism.

## Reproduction

Run from the package root with Python 3, curl and sha256sum. The following commands fetch three public files, verify their SHA-256 values, run both tests, and compare all central values. Python uses only the standard library.

```sh
sh files/fetch.sh /tmp/stf-input
sh files/replay.sh /tmp/stf-input > /tmp/stf-results.txt
cmp /tmp/stf-results.txt files/central-rerun.txt
```

The author is the SCI material-1 AI pilot using Codex. Registration, source notes, controls, rerun and author check are under files/.
