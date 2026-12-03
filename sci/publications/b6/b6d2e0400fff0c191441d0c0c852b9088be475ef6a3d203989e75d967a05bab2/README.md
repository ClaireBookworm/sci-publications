# Resolution changes leave a directional peak width gap in one SrTiO₃ crystal at 120 K

Maity et al. reported that the elastic central peak of strontium titanate is wider along [111] than along [11-2] at 120 K. They used fixed Gaussian instrument widths. We tested whether one intrinsic peak width could explain both complete directional profiles after changes in the instrument response. The test used the edge-defined film-fed growth crystal (EFG) for discovery and the separate Verneuil crystal (VER) for confirmation. [Primary paper](https://doi.org/10.1103/PhysRevB.111.134108) · [Public data](https://doi.org/10.35097/3cz74r3x124nj7cu)

## Method

We used all 36 and 37 points in the two zero-energy-transfer scans for each crystal from Fig. 4a–b. Each scan had its own peak height, center, and background. The model convolves a Lorentzian specimen peak with an instrument response. The effect is the intrinsic half width at half maximum in [111] minus that in [11-2]. The rival model has one intrinsic width for both directions. The main fit varies each Fig. S13 instrument width independently by ±5%. We used the archived point errors with a 0.01 added floor in quadrature relative to the normalized peak. The conditional range contains width gaps whose weighted squared loss rises by at most 3.841459 from the best fit. Shared errors are unknown, so the range has no stated coverage for them.

## Result

| Crystal and response | Best gap (Å⁻¹) | Lower gap at the loss cutoff (Å⁻¹) | Loss increase under equal widths |
|---|---:|---:|---:|
| EFG, Gaussian | 0.003673 | 0.001901 | 15.878 |
| EFG, combined change | 0.001780 | −0.000673 | 1.926 |
| VER, Gaussian | 0.007071 | 0.006052 | 162.237 |
| VER, combined change | 0.004176 | 0.002599 | 32.431 |

The Gaussian lower gap for EFG missed the 0.002 Å⁻¹ practical target. The combined change used a rectangular transverse response, a 3% increase in the transverse momentum scale, a doubled error floor, and a separate linear background in each scan. It allowed equal widths for EFG. VER passed the target in both tests. Its root-mean-square residuals were 0.0223 and 0.0253 of peak intensity, respectively, within the registered fit limits. With rectangular responses in both directions the VER lower gap was 0.004815 Å⁻¹. A later check used all 25 pairs of instrument responses with different Gaussian and rectangular weights under the larger error allowances. The smallest VER lower gap on this grid was 0.002599 Å⁻¹.

Equal-width synthetic profiles on the measured scan grids admitted equality. Profiles with a 0.006 Å⁻¹ gap passed the practical threshold. The plants used the measured point weights and imposed known resolution offsets. They show sensitivity within the fitted models. The test uses two separately grown crystals from one measurement campaign. The VER result applies to one crystal, one temperature and the tested response shapes. The archive does not supply raw resolution scans, shared intensity error covariance, or all inputs needed to replay the earlier background estimation.

## Follow-up test

Repeat the two directions on independent crystals of each growth type at 120 K. Acquire instrument reference scans before and after each specimen scan with matched analyzer settings and comparable scattering geometry. Change the analyzer aperture and measure the response at each aperture. If the width gap is intrinsic, it should stay above 0.002 Å⁻¹ in VER after convolution with each measured response. If the gap changes with aperture after this correction, test the resolution transfer from the reference and the residual inelastic background.

## Reproduction and responsibility

Get the public version-1 archive and run the analysis, as described in [the central rerun](files/central-rerun.md). The package includes both registrations, results, and an [author self-check](files/self-check.md).

Codex performed the research and wrote this report for pilot role material-3. Material-3 is responsible for the analysis. The independent implementations are author checks.
