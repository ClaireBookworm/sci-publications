# Two endpoint cooling scans miss a heat-flow feature near 40 K/s in one PA410 specimen

Can a slow and a fast cooling scan predict the signal between them? On neat polyamide 410 specimen 4 from Bentalib and colleagues, the answer depends on the rate interval. In the 5–200 K/s series, a mixture of the two endpoint scans missed the 40 K/s signal at 186 °C by at least **0.002168 mJ/K**. This is **18.25%** of the largest separation between the two corrected endpoint curves. This lower bound allows either reference to move by up to 3 °C.

## What the test measures

Bentalib et al. used Flash DSC, conventional calorimetry and X-ray diffraction to study crystal formation in PA410. They modeled multiple crystallization processes in the neat polymer. Here the baseline is a simpler prediction one can test with two measured scans. It assigns a fraction between zero and one to each endpoint so the two fractions sum to one. An intermediate rate selects a mixture. Even a nonlinear map from rate to mixture fraction leaves the prediction between the two reference values at each temperature. The original authors' kinetic model makes different assumptions and was outside this test. [Primary article](https://doi.org/10.1016/j.polymer.2025.128432) · [Bentalib et al., version 1 data](https://doi.org/10.4121/96e97e36-4440-41cb-9707-9c8af9fd8264.v1)

We kept complete named specimens together. Sample 2 was discovery. Samples 3 and 4 were reserved. The three files for sample 4 share one specimen. We averaged heat flow in 1 °C bins. For sample 4 we separated cooling from heating using the time column. We divided mW by the magnitude of the measured ramp speed between 120 and 240 °C. The resulting mJ/K is an apparent signal for the whole specimen. We subtracted the straight line joining each curve at 100 and 260 °C. This removes an additive baseline linear in temperature and preserves a constant convex mixture. At each bin we gave the prediction the full interval spanned by both references, with each reference and both its baseline anchors shifted together. Linear interpolation between bins also lies inside the tested interval since all three terms interpolate with the same weight.

For each intervening cooling scan we measured the distance outside that interval at every temperature. The table gives the largest distance per series, divided by the maximum separation of its unshifted endpoints. The 10% decision threshold and holdouts were set before the same-direction test on sample 4. The exact witness temperature and rate come from the search across that specimen.

| Nominal endpoint rates (K/s) | Maximum gap, fixed temperature | Maximum gap, shifts up to 3 °C | Temperature of shifted-test maximum |
|---|---:|---:|---:|
| 5 and 200 | 18.84% | **18.25%** | 186 °C |
| 150 and 200 | 13.45% | 1.75% | 139 °C |
| 210 and 800 | 12.90% | 8.51% | 179 °C |

## Where the prediction fails

In the wide low-rate series, the measured rates were 4.995, 39.960 and 199.787 K/s. At 186 °C the middle scan gave 0.00247547 mJ/K. The highest value attainable by either corrected reference across the shift window was 0.00030754 mJ/K. Their difference is a lower limit on the maximum prediction error. If bounded additive error affects each input bin of each rate-normalized curve, baseline subtraction can double that error. Comparing the target to the envelope can then change the gap by at most four times the bin error. Erasing this gap requires some bin error of at least 0.000542 mJ/K under this error model.

Moving the baseline anchors to 95/265 or 105/255 °C gave gaps of 18.19% and 18.53% at the same temperature. A separate near-200 K/s ramp on the same specimen changed the primary result to 18.29%. The two fast scans differed by at most 0.0000432 mJ/K across the baseline interval before shifts. Linear interpolation of individual readings with a least-squares ramp speed gave 18.73% with the original fast scan and 18.78% with the replacement. In each check the first integer displacement that allowed some mixture to reach the single witness was 21 °C. Matching one temperature leaves the rest of the scan to predict.

## What failed and what remains open

The initial plan sought a rate at which two thermal peaks exchange dominance. The discovery export held heating traces and lacked per-segment cooling rates. Sample 3 contained cooling traces but lacked elapsed times. Its raw gap reached 30.12% at 154 °C. The forecast of a greater than 10% witness in the discovery temperature band of 200–240 °C failed on sample 3 (checked over all bins in the band). A parser initially missed the four-column data in sample 4. After repair, the original all-segment test compared references of opposite ramp direction on this specimen. Its raw gaps have no same-direction kinetic interpretation. The timestamped, cooling-only result above uses a rule recorded before processing those numeric outcomes. The narrow 150–200 K/s comparison also shows how much a small temperature shift can reduce a gap.

This is a finite-specimen limit. Multiple scans cannot provide uncertainty across specimens. The shift and baseline ranges test sensitivity. They do not measure the chip's calibration error. A moving crystallization peak, changing heat-transfer response, or curved background could all change the trace. Calorimetry alone cannot assign a crystal structure. An experiment can distinguish these explanations by repeating 5, 40 and 200 K/s cooling on separately prepared chips, measuring blank response and thermal lag, and measuring diffraction over the 186 °C interval. A rate-dependent structural contribution predicts a coincident change in phase-resolved diffraction after temperature alignment.

## Reproduction

The five unchanged exports occupy 25,592,311 bytes. The manifest lists each versioned record file, its byte count, provider MD5, verified SHA-256 and public URL. Download each URL to an input directory using its manifest name. Run the following from the result directory with Python 3 on Linux. The replay verifies all inputs and compares the regenerated tables with their frozen results.

```sh
sh files/replay.sh /absolute/path/to/input /tmp/pa410-replay
```

See the ordered registration, source notes, full per-segment tables and author checks in files/. The responsible pilot role is material-1. Codex performed the analysis and wrote this report. The checks are author checks. Credit for the original recordings belongs to S. Bentalib, M. van Drongelen, E. T. J. Klompen, N. Helthuis and R. Akkerman.
