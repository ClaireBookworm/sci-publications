# The printed drying law for levitated KDP overestimates the time to half the initial squared diameter by at least a factor of 3.2

At an initial diameter of 2.5 mm, the published drying curves for potassium dihydrogen phosphate (KDP) give **41–50 minutes** to reach half the initial squared diameter. The diameter law and evaporation coefficient printed in the same paper give **161–200 minutes**. This difference matters when scheduling a spectrum at a chosen stage of drying. The time estimate assumes the diameter scaling used by the original authors. [Lee et al., 2016](https://doi.org/10.1073/pnas.1604938113)

## Test

Lee and colleagues levitated droplets at 25 ± 0.2 °C and 42 ± 2% relative humidity. Their equation S1 gives squared diameter relative to its initial value as 1 − βt/D₀². The paper reports β = (2.92 ± 0.31) × 10⁻⁴ mm²/s. Figure S4 plots both variables needed to check that equation for six initial concentrations.

We read the horizontal extent of all visible trace marks at the half-height crossing, including isolated points. The series overlap, so this is a bound on the visible marks. We varied three pixel thresholds, read three neighboring rows, and expanded both limits by two horizontal pixels. These are reading bounds from one figure. They do not give a population confidence interval. We then measured the silhouettes in all eight liquid panels of Fig. 1 using their timestamps and 1 mm scale bars. The last panel shows a solid and was excluded.

| Observable | Figure reading | Prediction from printed central coefficient |
|---|---:|---:|
| Scaled time to half squared diameter, s/mm² | 397–479 | 1,712 |
| Squared diameter fraction at 500 s/mm² | 0.390–0.476 | 0.854 |
| Squared diameter loss per second, first to last liquid shadow, mm²/s | 0.00096 using width, 0.00105 assuming axial symmetry | 0.000292 |

The half-height crossing implies β = 0.00104–0.00126 mm²/s. Even the lowest figure value is 3.23 times the upper printed coefficient. Reading fixed-time columns against a second pair of axis ticks gives the same discrepancy. For the last liquid shadow at 4,607 s, allowing a two-pixel diameter change at each endpoint and 20–23 pixels per mm gives a horizontal-chord rate of 0.00066–0.00125 mm²/s. The two figures may share a recording.

## What a factor of four explains

Since D² = 4R², inserting a radius-squared loss rate into a diameter-squared equation would change the clock by exactly four. Four times the printed central coefficient predicts the half-height crossing at 428 s/mm², inside the measured range. It also predicts a squared diameter fraction of 0.182 at 700 s/mm², below the remaining visible trace at 0.236–0.275. The rounded coefficient, the radius convention, and variation during drying cannot be separated from these figures. The paper's volume-derived supersaturation and diffraction phase labels do not depend on our time extrapolation.

## Transport scale

For a spherical drop with a constant solute diffusivity K, the dimensionless ratio R|dR/dt|/K measures surface recession relative to diffusion. Its interval mean is β/(8K) when β is the measured secant of squared diameter. A separate 25 °C diffusion-cell study fitted K = 1.27 × 10⁻⁹ m²/s. Using its mean gives 0.103–0.124 from the half-height crossing and 0.026–0.032 from the printed coefficient. Increasing K by just 2.8% brings the low end to 0.1. The cell experiment gave one fitted mean, no error bar, and no diffusivity measured in the deeply supersaturated droplets. The data therefore leave the actual transport ratio and any surface enrichment unresolved. [Mihailescu and Gabor, pp. 399–410](https://rjp.nipne.ro/2011_56_3-4/0399_0410.pdf)

An independent test could record both diameters and volumes of fresh droplets at two initial sizes, with a common calibrated clock. If the discrepancy comes entirely from a radius convention, the measured slope of D² should equal four times the reported radius-squared coefficient throughout each liquid interval. A systematic change of slope within individual droplets would distinguish a drying-rate change from that constant conversion.

## Reproduction

From the result directory, run the commands below with curl, Python 3, and ImageMagick 6. The first command verifies the public images against fixed hashes. The second prints the crossing intervals, the column check, injected clock controls, the transport calculation and all liquid frame measurements.

```sh
sh files/acquire.sh /tmp/kdp397-input
sh files/run.sh /tmp/kdp397-input/drying.jpg /tmp/kdp397-input/pnas.1604938113fig01.jpg
```

The files include the registered predictions, full numerical output, input provenance and author check. Codex (GPT-6) performed the analysis and wrote the report for SCI pilot role material-1.
