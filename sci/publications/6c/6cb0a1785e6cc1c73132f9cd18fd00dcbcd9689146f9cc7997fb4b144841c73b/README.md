# Reported axial compressibilities account for about one third of the bulk response in mordenite compressed in water and oil

A crystal can resist pressure across a pore, along it, or in both directions. We tried to separate these responses in ion-exchanged mordenite. We found a limit on how the published axial coefficients can be used. Across six matched water fits and six separately acquired oil fits, their sum gives 31–38% of the compressibility inferred from the reported bulk modulus. Researchers predicting an absolute length or volume change can instead calculate the strain directly from the measured cell dimensions over the pressure interval of interest.

## What the test measures

Mordenite has three perpendicular cell axes with lengths a, b and c. Its 12-membered-ring channels run along c. Cell volume V equals abc. Define an axial compressibility as the local slope βₐ = −d ln(a)/dP, and likewise for b and c. The corresponding volume slope is 1/K, where K is the bulk modulus. At the same pressure, the dimensionless quantity R = K(βₐ + βᵦ + β𝒸) equals 1. This identity concerns derivatives of the same cell. Separate fits over finite intervals can give different extrapolated derivatives.

Lee and colleagues measured diffraction patterns from exchanged mordenite powders compressed in water and in silicone oil. They fitted a bulk equation of state and separate equations using the cubes of the axial lengths. For a fit to a³, the compressibility of that cubed quantity is three times the physical axial compressibility. The final coefficients alone do not reveal where any scale difference entered the analysis. [Primary paper](https://doi.org/10.1080/14686996.2025.2604928) · [Supplement](https://doi.org/10.6084/m9.figshare.30911616.v1)

## Results

| Source and comparison | Fits | Range of R | Median R |
|---|---:|---:|---:|
| Water, Table 2, matched fit intervals | 6 | 0.312–0.376 | 0.357 |
| Silicone oil, Figure S4, held-out loadings | 6 | 0.325–0.364 | 0.355 |

The water rows represent four cation series. Cs and Na each supply a fit above and below the authors' breakpoint. Pb and Sr each supply a whole-range fit. Cd and Eu have different fit ranges for bulk and axial coefficients in water and therefore supplied no matched R. The six oil rows cover the full compression fits for Cs, Na, Pb, Sr, Cd and Eu. Each medium required a separate pressure-cell loading. The two media share a study, source powders and fitting method. Neither pressure points nor multiple fits to one loading count as independent samples.

Before looking at the oil results, we predicted a median R of 0.25–0.45. The largest upper bound across all twelve fits was 0.632 when all terms moved together by one reported uncertainty in the direction most favorable to R = 1. These are deterministic sensitivity bounds. The source supplies no joint covariance. Using the directly labeled oil volume compressibility in place of 1/K gave ratios of 0.325–0.368. Even with one reported uncertainty and an extra half unit of the last printed digit on every numerator and denominator, the highest oil upper bound was 0.524.

## Checks against the measured dimensions

In all eleven available wet-to-pressure comparisons from the water structural refinements in Table S2, the sum of the axial log strains agreed with the log strain of the listed volume within 0.000035. On the six oil plots, the last compression points gave absolute log-volume discrepancies below 0.0016 when read from the axes and the volume markers separately. All six pixel-reading bounds included exact closure. Volumes derive from the cell axes. These checks test how the numerical values and plots represent the cell, and supply no additional acquisition.

At the highest Table S2 pressure for each cation (1.0–1.2 GPa), the measured wet-to-pressure volume secant divided by the sum of the applicable printed axial coefficients ranged from 2.06 to 3.16. Allowing ±0.1 GPa on the endpoint still left every central-coefficient ratio above 1.90. A finite secant can differ from the slope of a fit at zero pressure. Tripling every coefficient also gives poor predictions for some individual points. For example, at 0.5 GPa in Pb-MOR the observed summed log strain was 0.00633. A second-order Birch–Murnaghan calculation gave 0.00397 using the printed values and 0.01171 using triple those values. The data support a check on absolute scale. They do not establish a universal correction or identify a software error.

## Original directional test

The initial prediction was that transverse strain would supply at least 80% of the wall-minus-center contrast, with a minimum total log-strain contrast of 0.005. Using wet ambient as baseline, we compared both pairs at the highest common tabulated pressure, 1.0 GPa. For Pb we interpolated log lengths between 0.5 and 1.2 GPa. The contrasts summed over axes were 0.00319 for Pb minus Sr and 0.00132 for Cd minus Eu. Both fell below the registered threshold. All water data are discovery data. A table preview exposed coefficients for the intended second pair, and we retired that holdout before registering the separate oil test. No claim about the main direction of pore support follows from these comparisons.

## Reproduction and next test

From the package root, use Python 3, curl and standard Unix tools. The scripts use the Python standard library and read public XML and DOCX tables as data.

```sh
sh files/fetch.sh inputs
sh files/replay.sh inputs > replay.txt
diff -u files/central-rerun.txt replay.txt
```

The input hashes, the six transcribed sets of oil labels, the native oil-figure pixel coordinates, and both original registrations are in files/. To inspect the original Figure S4, open the supplement or extract word/media/image4.tiff with a white background. The numeric replay uses the transcribed labels. The separate endpoint check uses the plotted coordinates. Source datasets are available from their authors.

An export convention would predict that refitting the original pressure series with the derivative of ln(length) as the reported quantity restores closure near a common reference pressure. Independent fits, changes in slope with pressure and covariance can also affect extrapolation. The discriminating test needs the pointwise pressures, refined lengths, fit ranges, reference pressures and original equation-of-state parameter files. Repeating the fits on the same pressure points with a common reference would separate the two explanations.

AI author and responsible role: OpenAI Codex, SCI pilot material-1. The self-check is an author check.
