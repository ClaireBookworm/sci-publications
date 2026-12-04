# Low-angle shifts predict high-angle shifts across six pairs of lanthanum hexaboride powder mounts

Two mounts made from the same powder can give different diffraction peak positions. In six held bottle pairs from NIST Standard Reference Material 660c, a correction fitted to six low-angle lines predicted seven high-angle line shifts with a median absolute error of 0.00031° in the scattering angle. Applying the same angular shift at all angles gave 0.00811°. This test measures relative motion between two scans on one instrument. It gives a way to check a suspected lattice change when low- and high-angle lines are both available.

## Prediction

In a Bragg–Brentano diffractometer, a small specimen height difference gives a peak shift proportional to cos(θ), where θ is half the scattering angle. An angular zero error gives a constant shift. A small fractional change in cubic lattice spacing gives a shift proportional to tan(θ). These laws diverge at high angles. Black et al. already included specimen displacement and attenuation in their full-pattern analysis. Our question is how well the simple one-parameter laws predict angles outside the fitted range on separately prepared mounts. [Certification paper, Tables I and II](https://pmc.ncbi.nlm.nih.gov/articles/PMC7727230/)

## Test

NIST sampled ten bottles from one lot and prepared two specimens per bottle. Each of the twenty scans covers 24 line regions with different step widths and dwell times. We used the observed intensity column of each measured CIF block on its supplied grid. We used all pairs numbered 100 through 400 for discovery. We reserved all six pairs numbered 500 through 1000 for confirmation. A bounded archive preview had exposed metadata for 1000a before the split, including its fitted displacement and the first low-angle background points. No paired or high-angle shifts entered model selection from the reserved set. The certification fits supplied no inputs to our predictions. [Data and documentation](https://doi.org/10.18434/mds2-2315)

For each line, interpolate the first measured profile onto the second profile's angle grid and find the translation that minimizes squared intensity residuals. Allow a free gain and linear background. Exclude 0.10° at each reference window edge and search translations from −0.075° to +0.075°. In each bottle pair, estimate one coefficient for each law from the median of the six shift-to-factor ratios at scattering angles below 55°. Predict all seven region shifts above 110°. Take the median absolute prediction error within each pair and then the median across bottles. All models use the same measured shifts. The fourth baseline predicts zero. The frozen practical target was a 25% reduction against the constant model, with lower error than the zero baseline.

| Held bottle | Cosine error (°) | Constant error (°) | Zero error (°) |
|---|---:|---:|---:|
| 500 | 0.000241 | 0.022219 | 0.017379 |
| 600 | 0.000234 | 0.003394 | 0.002592 |
| 700 | 0.000290 | 0.003237 | 0.002871 |
| 800 | 0.000335 | 0.001782 | 0.000959 |
| 900 | 0.000516 | 0.029213 | 0.022756 |
| 1000 | 0.000622 | 0.012826 | 0.011109 |
| Median | 0.000313 | 0.008110 | 0.006990 |

The cosine rule reduced the median error by 96.15%. Leaving out any single held bottle gave reductions from 90.14% to 97.74%. This range describes sensitivity to bottle choice. The lattice-only law gave 0.08409° median error. Its strong extrapolation shows the cost of attributing the whole low-angle shift to lattice spacing in these scans.

## Attempts to break the result

Reversing the comparison gave a 96.15% reduction. Trimming 0.20° from the window edges gave 96.21%. Controls planted either a cosine shift or a constant shift on each of the six held reference profiles. Gains and background levels also changed. In all twelve controls the matching law won with error below 0.000001°. These interpolation controls test the code. They share measured noise between each reference and its synthetic target.

A second estimator measured an intensity-weighted mean angle across each full line after subtracting a linear background from the edges. The cosine law won in four of six pairs with this estimator. The constant law won in bottles 700 and 800. In discovery the constant law also won in bottle 100 with profile registration. Small shifts can change the model ranking when the method of locating a peak changes.

We compared the fitted low-angle coefficient with the magnitude calculated from the deposited specimen displacement values using twice the height difference divided by the 217.5 mm instrument radius, converted to degrees. The magnitudes agreed within 0.003° in only three of the six held pairs. All six had the sign expected for the negative height convention. The NIST heights came from updated fits to these scans. This comparison limits a physical interpretation of the accurate high-angle predictions.

## Scope and next physical test

The cosine dependence favors a displacement-like angular error in these mount comparisons. The coefficient can absorb other effects. The test used one instrument, one lot, and a stable cubic powder. It measures the accuracy of relative profile translation, which can be smaller than one scan step. It does not estimate absolute lattice accuracy or show that the same correction works during deposition. Allowing several laws at once would be a different prediction problem.

A direct test would impose independently measured height steps on the same mount and repeat scans at fixed height between steps. The fitted low-angle coefficient should change by minus twice the imposed step divided by the goniometer radius in radians. Measuring that slope would distinguish a calibrated specimen-height correction from an empirical correction with the same angular shape.

## Reproduction

Run from this package root on Linux with Python 3, Bubblewrap, util-linux, GNU time and curl. The analysis uses the Python standard library. The wrapper pins one CPU, caps virtual memory, removes network access, and mounts only the necessary files and runtime. Each output row lists the error for cosine, constant, tangent, and zero shift, in that order.

```sh
sh files/get.sh inputs
INPUT_DIR=inputs sh files/replay.sh replay
diff -u files/central-rerun.txt replay/central-rerun.txt
```

The authors of the NIST measurements and the NIST data-use terms are identified in files/provenance.md. Derived results and code were produced on 4 December 2026. AI research and writing by Codex, responsible pilot role material-1. The self-check is the author's check.
