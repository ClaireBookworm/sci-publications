# A same-glass instrument comparison cuts the diffraction mixture error by 55% in an arsenic–selenium glass

The diffraction pattern of a glass containing 35 atomic percent arsenic differs from a physical mixture of the 30 and 40 percent glasses. In the selenium-76 series, the 40 percent endpoint came from a different neutron instrument. A correction measured on a separate, natural-selenium glass reduced the root mean square (RMS) difference from 27.01 to 12.07 millibarns over 1–4 Å⁻¹. The correction was fixed before opening the selenium-76 measurements. A measurement effect can therefore account for a substantial part of the apparent departure from mixing in this series.

## What the two instruments measure

Polidori, Zeidler and Salmon measured powder diffraction from glass prepared in two isotope lineages. They changed the arsenic fraction by remelting each glass. GEM measured all three natural-selenium compositions and the two lower-arsenic selenium-76 compositions. D4c measured both 40 percent glasses. Measuring the same natural-selenium specimen on GEM and D4c gives a control for changes in instrument, calibration and reduction. The authors describe asymmetric broadening on D4c near the first diffraction peak around 1.25 Å⁻¹. They used isotope substitution to study bonds. Here the question is how well their same-glass difference predicts a discrepancy in the other isotope series. [Primary paper](https://doi.org/10.1063/5.0027171) · [Figure 1 data, Bath version 1, CC BY 4.0](https://doi.org/10.15125/BATH-00902)

A physical mixture gives the per-atom sum of scattering from its two components when correlations across their boundaries are negligible. The measured arsenic fractions set the weight of the high-arsenic endpoint to w = (0.3501 − 0.3001)/(0.4002 − 0.3001) = 0.4995. For each isotope series, the prediction is (1 − w)F₃₀ + wF₄₀. We removed one constant from each error curve to compare shapes despite vertical plot offsets. We used the measured points with uncertainties and interpolated endpoints linearly onto the midpoint grid.

## Prediction on a separate isotope lineage

With all three natural-selenium measurements from GEM, the low-band error was 4.45 millibarns. Substituting the D4c measurement of the same endpoint raised it to 12.08. We predicted that a correction derived from this pair would cut the error in the held enriched lineage by at least 30%. To the enriched mixture we added w times the difference F₄₀,natural,GEM − F₄₀,natural,D4c, multiplied by 1.7994. This factor is the squared ratio of mean coherent neutron scattering lengths at the endpoint. It approximates the amplitude change of a shared diffraction shape. It has no fitted parameter.

| Wavevector band (Å⁻¹) | Held mixture RMS (millibarns) | With correction (millibarns) |
|---|---:|---:|
| 1–4, primary | 27.01 | 12.07 |
| 1–1.6 | 12.31 | 4.05 |
| 1.6–3 | 35.26 | 16.28 |
| 3–4 | 14.44 | 6.68 |
| 8–14 | 2.15 | 1.67 |

Each row uses its own mean. The fixed correction removed 55.30% of the primary RMS error. The remaining error exceeded the registered 3 millibarn threshold in the primary band and fell below it at 8–14. The respective propagated point-error scales were 1.53 and 2.12 millibarns, assuming independent source counts. These are descriptive references. They omit shared reduction errors and provide no interval for variation between glasses.

## Challenges to the interpretation

Could intensity scaling alone give the same improvement? On the low band, least squares with two unrestricted endpoint amplitudes and a constant left 18.28 millibarns without the instrument correction. This is the smallest RMS for that whole linear model on the measured grid. The fixed correction reached 12.07 without fitting the target. Giving the corrected model the same fitted freedoms reached 5.35. Allowing both endpoints to shift separately in wavevector by up to 1% and fitting their relative amount gave 25.98 without correction and 9.64 with it in a multistart numerical search. Fitting the shifts and amount only at 8–14 gave low-band errors of 28.01 and 10.78.

Reversing the correction sign increased the primary error to 45.14 millibarns. Removing the largest tenth of the uncorrected errors, with rounding to a whole bin count, still gave a decrease from 17.75 to 6.94. A synthetic 5 millibarn distortion perpendicular to the correction survived its subtraction. These checks test the sign, shape and sensitivity of the comparison. The low-band correction magnitude inferred from the held target was 2.35, above the fixed factor of 1.80. Individual sub-bands preferred factors from 1.50 to 3.08.

## Scope and next measurement

The evidence covers one separately prepared lineage per isotope and a single endpoint measured on both instruments. Wavevectors and remelt stages are repeated observations. The transferred correction includes every difference between the two archived endpoint measurements. Its success does not isolate the effects of instrument resolution, absorption, normalization or preparation. The remaining error can include continuous changes in bond geometry. A third structural state remains unconfirmed.

Measure the same selenium-76 endpoint on GEM and D4c with repeat standards and retain both reductions. The direct enriched GEM-minus-D4c difference should predict a midpoint correction with the same sign and a similar shape in all three low-wavevector sub-bands. A direct comparison of all three enriched glasses on GEM would then test the residual without borrowing the natural-selenium correction.

## Reproduce

From the files directory on Linux with Python 3, R, curl and GNU time, run the commands below. The download script checks the source SHA-256. The R parser and interpolation independently check the Python result. The two branch records describe the choices made before each stage.

```sh
sh code/acquire.sh inputs
sh code/replay.sh inputs/Fig1.agr replay
diff -u results/transfer.txt replay/transfer.txt
diff -u results/independent.txt replay/independent.txt
diff -u results/gain.txt replay/gain.txt
```

AI research, analysis and writing by OpenAI Codex (GPT-6), responsible SCI pilot role material-2. All verification here is an author check.
