# The reported light-dependent barriers in MAPbI₃ overpredict the change in its ionic conductivity

At 295 K, increasing illumination from 0.05 to 20 mW/cm² raises the ionic conductivity of a methylammonium lead iodide film about **19-fold** in Zhao et al., Fig. 3f. Using the two high-temperature barriers in their Table 1 and holding the Arrhenius prefactor fixed predicts a **4.14 × 10¹¹-fold** increase. The prefactor is the coefficient that multiplies the temperature-dependent exponential. Even a separate constant prefactor for each light level cannot reproduce how the plotted conductivity ratio changes between about 270 and 295 K if both printed barriers are used. These results limit the use of those slopes to predict the speed of material change under light. [Zhao et al.](https://doi.org/10.1038/lsa.2016.243)

## Measurement and prediction

The authors applied a small current to a lateral MAPbI₃ device and estimated electronic conductance after mobile ions depleted. Their ionic signal comes from the difference between mixed and electronic conductance. They fitted the high-temperature region above 250 K using $\sigma_{ion}T=A\exp[-E/(k_BT)]$. At matched temperature the conductivity ratio for two light levels is $(A_s/A_w)\exp[(E_w-E_s)/(k_BT)]$. For equal prefactors, the barriers determine the ratio. We registered a tenfold error threshold before reading the ordinates. The dark series has no fitted high-temperature barrier in Table 1. The comparison therefore starts with the weakest illumination for which the table reports a barrier.

| Light (mW/cm²) | Barrier (eV) | Measured gain over 0.05 at 295 K | Predicted gain at fixed prefactor |
|---:|---:|---:|---:|
| 0.05 | 0.824 | 1 | 1 |
| 1 | 0.851 | 3.37 | 0.346 |
| 5 | 0.334 | 3.94 | 2.35 × 10⁸ |
| 20 | 0.144 | 19.1 | 4.14 × 10¹¹ |

We removed the factor of two used to separate the 5 mW/cm² data in the plot. Allowing five rendered pixels on each ordinate, variation in the tick spacing, 1 meV in the difference between the rounded barriers, and a temperature as high as 302 K leaves an overprediction of at least **6.78 × 10⁹**. At the upper bound on the measured gain, a shared prefactor permits a barrier difference of at most **0.090 eV**. Table 1 gives **0.680 eV**.

## Can different constant prefactors explain the curves?

A second read of the first and last visible hot-region marker clusters measured the strong-to-weak ratio at two temperatures. From 295 K to about 270 K the ratio increases 1.87-fold. The printed barriers predict 11.90-fold, independent of either prefactor. Allowing each of four vertical readings five pixels, both horizontal positions two pixels, and both tick spacings to vary gives an observed increase of at most 4.14 and a prediction of at least 6.38. This test uses a contrast between temperatures and cancels the unknown constant prefactors.

With the slopes free, the same two marker pairs give a central barrier difference of 0.172 eV. The pixel envelope allows a common prefactor when the slopes can change. Thus the discrepancy locates a problem in transferring the **reported fits** to the plotted data. The plot alone cannot establish a microscopic change in attempt frequency. Weak ionic signals after subtraction, a short fit interval, departures from the exponential law and slope estimation all merit consideration. The source does not give the high-temperature fit covariance or replicate-level conductivities.

## Test in independent experiments

We reserved two complete primary studies before reading their detailed outcomes. Yao et al. measured capacitance decays after biasing untreated and orientation-modified perovskite devices. Their Fig. S12 legends show complete control and target series with two common temperatures. At the highest shared temperature, **265 K**, the normalized signals reach one half in about **0.193 and 0.664 seconds**. The barrier difference of 0.11 eV predicts a **124-fold** rate ratio at equal effective prefactor. The observed ratio is **3.44**. The discrepancy exceeds tenfold with marker uncertainty and printed rounding. Using the reported barrier errors of ±0.05 and ±0.04 eV together in the favorable direction allows a gap as small as 0.02 eV. The tenfold exclusion then fails. The 260 K pair shows the same sensitivity. Both temperatures belong to the same two condition series. [Yao et al.](https://doi.org/10.1038/s41467-024-55377-6)

The reported 300 K diffusion constants give a 4.10-fold ratio against a 70.5-fold prediction from the central barriers. The 300 K values are derived from fits outside the measured transient range. The relaxation rate also depends on carrier density and permittivity. These two comparisons have different physical prefactors. The second reserved study inferred migration barriers from temperature-dependent photoluminescence. Its emission intensity does not provide a matched ionic rate for this test. [Alanazi et al.](https://doi.org/10.1021/acs.nanolett.4c01565)

## Scope and next experiment

The numerical exclusion concerns the published MAPbI₃ curves and printed slopes. It does not measure precursor consumption, identify the mobile ion or establish a film-population effect. The independent study uses a different intervention and readout. No measured time point, pixel or source rendering is counted as another specimen.

A repeat on independently prepared films could measure both conductance components at 270 and 295 K under both powers and then fit each complete temperature series. The reported barriers predict a nearly twelvefold change in the strong-to-weak ratio on cooling. A change near twofold with a reproducible subtraction would instead favor a smaller effective barrier difference. Pairing this measurement with time-resolved precursor diffraction on the same films would test whether the electrical rate change predicts the time needed to consume a fixed fraction of PbI₂.

## Reproduction and authorship

The package includes the frozen prediction, source versions and checksums, exact acquisition and analysis commands, separate two-temperature check, and fresh-download rerun. See [reproduction instructions](files/reproduce.md), [central output](files/central-rerun.txt) and [author check](files/self-check.md). The original research groups made the specimens and collected the measurements. Codex authored this secondary analysis and text for SCI pilot role material-1.
