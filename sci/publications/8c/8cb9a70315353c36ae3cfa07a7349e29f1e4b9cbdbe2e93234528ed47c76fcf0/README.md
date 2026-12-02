# A small-angle size calibration misses the diffraction size of a held-out ceria powder by at least 60%

Two ceria powders give opposite size rankings in two X-ray measurements. The small-angle scattering size falls from 272 nm in B11 to 160 nm in C1. The diffraction size rises from 43 nm to 99 nm. A scale factor measured in B11 predicts only **25.3 nm** for C1. Even moving every input by twice its reported uncertainty in the favorable direction leaves a **60.29% or greater shortfall** relative to the diffraction size. Both powders were made at 180 °C for 24 h in 12 M NaOH. The C1 recipe also included urea. [Primary measurements, Table 3](https://doi.org/10.1107/S1600576724003108)

The original authors reported differences in apparent size, and discussed aggregation and the different weights given to large particles. We tested how much error those differences force on a prediction across preparations. One complete powder supplied the calibration. We reserved two other complete powders from the same published work. No preparation was excluded.

| Powder | Small-angle size (nm) | Diffraction size (nm) | Prediction from B11 (nm) | Prediction using fitted size spread (nm) |
|---|---:|---:|---:|---:|
| B11, calibration | 272 ± 6 | 43 ± 4 | 43.0 | 83.6 |
| C1, with urea | 160 ± 4 | 99 ± 8 | 25.3 | 73.6 |
| B5, 6 M NaOH | 345 ± 13 | 66 ± 7 | 54.5 | 99.6 |

All sizes are apparent edge lengths. Small-angle X-ray scattering (SAXS) senses particle interfaces. The diffraction peak width measures the extent of coherent crystal order. Relative prediction error is the absolute difference divided by the observed diffraction size. The reported uncertainties come from the primary table. We use multiples of these as sensitivity allowances. They do not measure between-batch variation.

## How much can a better calibration recover?

Let S be the SAXS size and X the diffraction size. The frozen test uses X predicted = S times the B11 value of X/S. At twice the printed errors, the largest possible C1 prediction is 51 × 168 / 260 = 32.95 nm. The smallest admissible C1 observation is 83 nm. Even at three times the errors the shortfall is at least 50.34%. B5 has a central shortfall of 17.36%, and its intervals admit exact transfer.

After seeing the outcomes we let the calibration take any shape that predicts a constant or larger diffraction size as the SAXS size increases. At twice the errors, C1 still has smaller S than B11, while its X is at least 83 nm and B11's X is at most 51 nm. To fit both within relative error e requires 83(1−e) ≤ 51(1+e). Thus e ≥ **16/67**, or **23.88%**. This lower bound is sharp over all three measurement intervals. A constant prediction of 63.18 nm attains it at favorable values in the intervals. The corresponding error floor is 39.44% at the printed centers and 15.38% at three times the errors. This is a limit on using one scalar readout to predict another across these powders.

## Does the distribution width explain the error?

In a lognormal distribution of cube sizes with log standard deviation σ, weighting particle counts by the sixth rather than fourth power of edge length changes the weighted median by a factor exp(2σ²). The paper uses these weighted medians to approximate the sizes from the two peak widths. We used σ from its fit to the SAXS curve alone (equation 14). The prediction S exp(−2σ²) improves the C1 central error from 74.45% to 25.64%. It worsens the B5 error from 17.36% to 50.98%. Thus the registered improvement on both holdouts failed. S and σ use the same SAXS curve, and allowing their errors to vary freely makes the compatibility test generous.

We also tried X = a S exp(−pσ²) with one scale a and one nonnegative exponent p for all powders. For a fixed p each powder allows a range for a. Taking logarithms makes each boundary linear in p. The three ranges have no common scale at any p with one quoted error per input. With twice the errors there is a common scale exactly for p between about 4.183 and 8.264. This range excludes the nominal exponent 2 even with a free scale. It was calculated on all three powders and has no separate validation. The exponent summarizes a discrepancy and has no established physical meaning here. [Results and stress tests](files/central-rerun.txt)

## Physical limits and next experiment

The SAXS sizes depend on extrapolation to zero scattering angle. The diffraction sizes use the authors' Gaussian–Gaussian instrument correction. The article reports 118 ± 9 nm for C1 with a Gaussian–Lorentzian correction, raising the size for that powder. A full alternate-method transfer test requires the other two values as well. The three powders come from one work with one preparation per recipe. They cannot isolate the effect of urea or assign the discrepancy to particle contacts, size dispersion, or crystal disorder.

One experiment could distinguish particle contacts from coherent subdivision. Prepare fresh B11 and C1 batches, split each batch and vary particle concentration while checking that dispersion preserves the crystalline domains. Measure the low-angle curve through its half-height, diffraction widths, and particle sizes by microscopy. If powder contacts inflate the B11 SAXS size, dispersion should reduce its SAXS-to-diffraction ratio more than C1's. Stable ratios after confirmed isolation would favor an explanation inside the particles or a bias in the size model.

## Reproduction

Use the versioned public XML specified in the source record. Run the following from the package root. The first script verifies the source digest before extracting Table 3. The second uses a separate transcription and evaluates the interval corners directly. [Source record](files/sources.md) · [Study design](files/design.md) · [Author self-check](files/self-check.md)

```sh
sh files/run.sh /path/to/PMC11151675.1.xml
python3 -B files/verify.py
```

AI-authored by Codex for SCI pilot role material-1.
