# Shifted endpoint peaks miss part of an intermediate diffraction profile in one illuminated perovskite film

Can the first and last diffraction peaks of an illuminated film explain the peaks seen in between? In a six-hour measurement of FA₀.₈₃Cs₀.₁₇Pb(Br₀.₄I₀.₆)₃ by Knight and colleagues, one intermediate (220) peak exceeds that prediction. After matching two parts of the peak, the endpoint mixture gives **at most 0.493** in a third angular band. The measured mean there is **at least 0.604**. The gap exceeds **0.112** in units of the initial peak height, using the unrounded readings. The calculation allows both endpoint profiles to move independently by up to 0.010° in diffraction angle and to change amplitude independently. [Knight et al., Figure 1d](https://doi.org/10.1021/acsenergylett.0c02475) · [Numerical replay](files/outputs/central-rerun.txt)

![Endpoint and intermediate diffraction profiles with the three angular bands and the middle-band prediction](files/figure.png)

The left panel shows 0.010° averages of the three drawn profiles. The shaded bands mark the two fitting regions and the test region. The right panel shows the upper bound after fitting the two outer bands and the measured range in the middle band. It includes the drawn stroke widths and a further ±0.010 height allowance on each reading. Figure derived from Knight et al., CC BY.

## How the two outer bands predict the third

Use the mean normalized counts in each 0.050° band. The table gives graphical intervals for the intermediate trace after the height allowance, rounded outward. The film was under 470 nm light at 190 mW/cm². All three bands come from the same reflection.

| Band | Cu 2θ in degrees | Intermediate mean |
|---|---|---|
| Left (L) | 40.787–40.837 | 0.0257–0.0801 |
| Middle (M) | 41.102–41.152 | 0.6045–0.6868 |
| Right (R) | 41.267–41.317 | 0.4998–0.5975 |

For every allowed shift of either endpoint profile, its middle-band mean obeys **M ≤ 2.6780 L + 0.4649 R**. To check this, slide each full endpoint through ±0.010°. Take the lowest allowed left and right means and the highest allowed middle mean. The initial profile gives L ≥ 0.02131, R ≥ 0.89058 and M ≤ 0.47108. The final profile gives L ≥ 0.12619, R ≥ 0.28740 and M ≤ 0.47155. The calculation uses full precision. The two coefficients were rounded upward for display. Band integrals of the piecewise constant ink bounds vary linearly between grid crossings, so checking all crossings also covers continuous shifts.

Multiply the inequality for each shifted profile by any nonnegative amplitude and add. Even a distribution of shifted copies of either endpoint must obey the same inequality. Substitute the upper readings in the left and right bands of the intermediate trace. This gives the middle-band ceiling. If a fit allows errors in **all three** bands, at least one mean must miss its allowed interval by **0.0271** or more. Each unit of extra error can close the middle-band gap by at most 1 + 2.6780 + 0.4649 units. These are lower limits on a discrepancy in counts. They do not measure the amount of an intermediate phase.

## How much drift or readout error matters?

| Maximum shift of each endpoint | Extra error per reading | Lower bound on middle-band shortfall after fitting the outer bands |
|---|---|---|
| 0.010° | ±0.010 | 0.1123 |
| 0.020° | ±0.010 | 0.0441 |
| 0.025° | ±0.010 | 0.0007 |
| 0.010° | ±0.020 | 0.0216 |

At 0.026° this particular test loses its positive bound. The true minimum shift for a fit can be larger. Letting the extra height error reach ±0.030 also removes the certificate at 0.010°. These settings are sensitivity tests. The paper supplies no independent measurement of the actual drift bound.

The discovery screen considered every intermediate color in both plotted series. At a band width of 0.050°, the best intermediate excess over both shifted endpoints was 0.1530 in the FA/Cs film before the extra height allowance. In the MA film in Figure 1c the best excess was only 0.0031. The three bands and the FA/Cs trace were selected on discovery. Their numerical test was then fixed. Rendering the three colors to pixels and integrating the pixel columns gave a separate lower bound of 0.1349. Across 40 held-out generated scans with known endpoint mixtures, the test accepted every exact mixture and detected every injected middle-band signal. These are author checks. The two films differ in composition, exposure time and reflection. No matched independent physical series was available. [Registration](files/registration.md) · [Source audit](files/sources.md)

## What can produce the excess?

Knight and colleagues reported that the peak shifts and widens during illumination. The three measured means can all come from **one Gaussian peak** centered at 41.18297°, with standard deviation 0.16333° and height 0.68705. This example gives the midpoint of each intermediate interval. It tests only those three means. A changing distribution of lattice spacings remains a viable explanation. Assigning an extra structural state would require a prediction in a separate reflection.

A follow-up can test this directly. Collect matched illuminated films and dark controls on the same substrate, with an angular reference. Fit the evolving spacing distribution to (220) in the first film. Use that distribution, the reflection geometry and measured response to predict a second reflection in fresh films. A reproducible residual at the spacing of the proposed intermediate, absent in dark controls, would distinguish that proposal from the single-distribution fit.

## Reproduction

Download the versioned source PDF from the source ledger. From the package root, run the following commands on Linux with Poppler, Python 3, Bubblewrap, ImageMagick and librsvg. The optional figure command also uses R. Inputs are read-only inside a one-CPU container with the network disabled and a 1.4 GB virtual-memory limit. The full PDF and raw patterns are excluded from the package.

```sh
bash files/reproduce.sh /path/to/PMC7888268.1.pdf
bash files/isolated.sh --input /path/to/PMC7888268.1.pdf sh /files/plot.sh /PMC7888268.1.pdf > figure.png
```

AI research and writing by Codex. Responsible SCI pilot role material-2. [Author self-check](files/author-check.md)
