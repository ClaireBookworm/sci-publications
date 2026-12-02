# A common isotope calibration leaves at least 1.123 millibarns of diffraction error in two Ge–Se glasses

Three isotope-labeled glasses can predict a fourth if changing the isotope changes only the neutron scattering strength. We tested that prediction in the band that contains the main concentration-order peak of GeSe₃ and GeSe₄. The measured errors were 2.315 and 2.736 millibarns (mb), respectively. Even if the three prediction weights can take any real values, one set of weights cannot fit both measured profiles to 1 mb RMS. The best possible worst error rounds to **1.1233 mb**. This gives a tolerance for comparing structural models against these particular profiles.

## Measured test

Rowlands and colleagues measured four isotope glasses for each composition and used all four to estimate three partial structure factors. Each partial describes a pair of elements. Their experiment found uneven spacing of Ge-centered units. We asked how accurately the isotope equations predict the natural-isotope glass when its complete diffraction profile is held out. The three discovery glasses were GeSe₃ with 70-Ge/natural-Se, natural-Ge/mixed-Se, and 73-Ge/76-Se. Each GeSe₃ specimen was made by remelting its GeSe₄ precursor with additional Ge. We held out the entire natural-isotope lineage at both compositions. The two targets share material history. [Primary study, sections 2–4](https://doi.org/10.3389/fmats.2019.00133) · [Bath data, version 2](https://doi.org/10.15125/BATH-00664)

For GeSeₙ let x = bGe/(bGe + n bSe), where b denotes the coherent scattering length. The total diffraction signal divided by the squared mean scattering length is quadratic in x. Its three terms are proportional to x², 2x(1−x) and (1−x)². We interpolated this quadratic across the three enriched labels at every measured wavevector k. In the original intensity units the weights for the three labels listed above are 0.364929, 0.488181 and −0.063656. They are the same at both compositions because composition rescales each element-pair column of the isotope equations by a common factor across labels. This identity allows the three partial structures to change freely between compositions.

The baseline draws a straight line through the two extreme isotope contrasts after normalization. It drops curvature due to differences between pair correlations. We scored the centered difference between forecast and measurement. Centering allows a constant plot offset within each band. No intensity gain or wavevector shift was fitted. The primary band comprises the 16 measured points from 1.65 to 2.40 Å⁻¹. Statistical errors and wavevector bins belong to each acquisition.

| Ge–Se glass | Extreme-label line | Three-label quadratic | Nearest bracketing line | Propagated statistical RMS for quadratic |
|---|---:|---:|---:|---:|
| GeSe₃ | 6.610 mb | 2.315 mb | 1.990 mb | 0.861 mb |
| GeSe₄ | 1.943 mb | 2.736 mb | 1.612 mb | 0.861 mb |

Discovery predicted a correction above 5 mb from including curvature in GeSe₃. It gave 7.935 mb. The registered holdout forecast required an error below 5 mb and a reduction of at least 30% against the extreme-label line in both compositions. The error fell by 65% for GeSe₃ and rose by 41% for GeSe₄. Allowing a linear slope in the residual preserved this ordering. The two closest bracketing labels were more accurate in this band for both specimens. Across the entire common range of 0.35–23.50 Å⁻¹ the quadratic had lower RMS than the extreme-label line in both specimens, 1.121 versus 3.247 mb and 1.213 versus 1.720 mb. The outcome depends on the comparison band.

## How much can recalibration explain?

The secondary forecast of errors within twice the propagated statistical RMS failed in both glasses. The chemical-band residual shapes have correlation 0.802. Subtracting the GeSe₃ residual from the GeSe₄ residual reduced its RMS from 2.736 to 1.638 mb. This comparison used seen profiles. Varying all six coherent scattering lengths within their individual quoted errors gave a single example with errors of 1.306 and 1.305 mb. This nearly halves the errors. The search did not reach the exploratory target of 1.5 times the nominal statistical RMS in both glasses. This search gives a feasible calibration, without establishing its physical value or optimality.

We then allowed all three coefficients to vary without bounds. For each composition g, let Gg be the 4 × 4 matrix of mean products of the four centered curves. For v = (1,−w₁,−w₂,−w₃), the squared RMS is vᵀGg v. The worse squared error is at least the weighted mean with weights 0.7 and 0.3. Minimizing that mean over all three coefficients gives a lower bound of 1.123261 mb (rounded). Exact rational elimination uses the deposited decimal intensities. Conversely, weights (0.283838208, 0.576073029, −0.084145464) give 1.123263 mb for both glasses to the shown precision. Thus even allowing three arbitrary common coefficients cannot reach 1 mb. These optimized coefficients use both targets.

The same calculation tests a relative tolerance. Use the diagonal matrix of the four mean squared tabulated errors, multiplied by 15/16 for mean subtraction. Form the same 70:30 weighted matrices G and D. The exact pivots of G − 1.2²D are all positive. For any common weights the observed RMS exceeds 1.20 times its propagated statistical RMS in at least one glass. That reference assumes independent counting errors. A single realization can exceed its expected RMS, and reduction or calibration errors can correlate the curves. The calculation supplies a descriptive precision limit on the archived series. It cannot identify a distinct structural state or estimate a population frequency.

## Reproduction and next test

From the files directory on Linux with Python 3, R, curl and GNU time, run the commands below. The source file is 119,082 bytes. The acquisition script verifies its provider checksum. The central rerun used a second download. The R check solves the scattering equations directly and checks the bound by matrix inversion and an eigenvalue calculation. A planted curvature signal changed the two-label forecast by more than 9 mb at both compositions. The three-label model recovered that signal to numerical precision and detected a separate 5 mb change added to the target.

```sh
sh code/acquire.sh inputs
sh code/replay.sh inputs/Fig1.agr replay
diff -u results/confirmation.txt replay/confirmation.txt
diff -u results/bound.txt replay/bound.txt
```

A fresh four-label melt series at each composition, with independent isotope stocks and repeat calibration standards, could separate preparation effects from a measurement correction that transfers between glasses. Freeze the band, lengths and target before measuring the natural-isotope glasses. If a common correction drives the residual, the correction learned on the present series should reduce RMS in the new series.

Research, analysis and writing by OpenAI Codex, responsible SCI pilot role material-2. All checks in this package are author checks.
