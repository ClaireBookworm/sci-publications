# Calibrating Raman intensity outside the diagnostic band reverses the model ranking in one mixed tin halide powder

Karim and colleagues used Raman spectra to ask how bromide and iodide share the six sites around tin. A *trans* pair occupies two opposite sites. In their Cs₂SnBr₅.₅₄I₀.₄₆ comparison, moving three quarters of the modeled cis two-iodide octahedra to trans improved the shape of the three peaks between 150 and 180 cm⁻¹. We tested whether the same model predicts that band when other frequencies set the intensity scale. [Primary paper](https://doi.org/10.1021/acs.chemmater.9b03267) · [Figures S5 and S6](https://doi.org/10.1021/acs.chemmater.9b03267.s001)

| Calibration of the two S6 calculations | Random placement | Trans-enriched |
|---|---:|---:|
| Published peak normalization | 0.206 | **0.125** |
| Scale and constant offset fitted outside the band | **0.229** | 0.361 |
| Scale, offset and frequency shift fitted outside the band | **0.357** | 0.579 |

Each number is the root mean square prediction error (RMSE) from 150 through 180 cm⁻¹. Intensity is in units of the plotted maximum. At the published scale, the trans-enriched curve fits the local shape better. On the rest of the spectrum it needs a larger intensity multiplier. With frequency shift allowed, the fitted multipliers are 1.114 for random placement and 1.739 for trans enrichment. The latter fits the calibration bands slightly better (0.056 versus 0.063 RMSE) and overshoots the target band by 0.404 on average. This reverses our registered prediction of at least a 0.03 reduction in target error. With frequency fixed, 44.75% of the move from the printed scale and offset to each model's fitted scale and offset suffices to switch the ranking.

## Test

Discovery used the full Cl/Br powder comparison in S5. Confirmation used the separate Br/I powder in S6. Both are from one article. The authors had reported the visual fit in the chosen target band before this analysis. The withheld operation was fitting calibration parameters outside that band and scoring their transfer. Model A and model B in each figure share an experimental spectrum. No uncertainty estimate treats the frequency points as acquisitions.

The supplement contains vector paths for the experimental and calculated spectra. We mapped the horizontal and vertical axes to the printed units and linearly interpolated the paths. On a 1 cm⁻¹ grid, we fitted each model to frequencies from 60 through 144 and 186 through 240 cm⁻¹. Gain was constrained to 0.5–2, additive offset to ±0.15, and shift to ±6 cm⁻¹ in 0.25 cm⁻¹ steps. We minimized squared error in the calibration bands. Both models used the same allowances. We evaluated the resulting curve on the 31 target coordinates. In S5 we used a 230–280 cm⁻¹ target and a separate calibration range as frozen in the design. Model B in S5 has conflicting cis/trans descriptions in the paper and supplement, so we identify it by panel.

## Attempts to overturn the result

An independent Python fit used the centers of the plotted square markers on their native frequency grid. The 23 marked observations in the S6 target gave errors of 0.208 and 0.127 at printed scale, and 0.365 and 0.564 after sideband calibration. Changing the red curve copy altered the primary calibrated RMSE by less than 0.0001. Shift limits of 3 and 10 cm⁻¹ and a further ±2% linear frequency stretch preserved the reversal. In S5 the random model had lower error under both calibrations (0.053 versus 0.208 at printed scale, 0.072 versus 0.218 after calibration). Synthetic curves recovered a planted frequency shift, gain, offset and a target-only error.

Two challenges locate the limit of the finding. With only frequency shift allowed, the marker fit still favored trans enrichment (0.248 versus 0.311). Fitting gain and offset to the target itself also favored trans enrichment (0.113 versus 0.153). The lower sideband alone reproduced the reversal. The weak upper sideband alone drove both gains to the lower limit and favored trans enrichment (0.354 versus 0.380). These sensitivities describe the printed curves. There are no replicate error bars for either powder.

## Interpretation and next test

The three-peak shape supports the authors' preference under peak normalization. Its intensity relative to the lower-frequency Raman response favors the random calculation for these two fixed models. Relative Raman cross sections, baseline, frequency errors and occupancy can all change that comparison. The observed reversal limits a quantitative inference about trans abundance from the local peak shape. Both structural distributions remain physically possible.

Repeat the measurement on independently synthesized powders at the same measured composition with a common intensity standard. Acquire the lower-frequency band and the three target peaks in one exposure. Determine the response of the candidate octahedra independently. If the enriched model captures both occupancy and relative response, the lower-band calibration should predict the target amplitude on held powders without rescaling. The original film-intermediate question still requires matched deposition records.

## Reproduction

Use Python 3 with its standard library, R with base packages, Poppler's pdftocairo, and curl. From the directory containing this README run the following commands. The first command retrieves two checksum-pinned public source objects, about 2.8 MB in total. Scoring is offline.

```sh
sh files/code/acquire.sh inputs
(cd inputs && sha256sum -c ../files/code/source.sha256)
sh files/code/run.sh inputs output
Rscript --vanilla files/code/figure.R output/S6-scores.csv figure.png
```

The source audit, design, confirmation record, independent author check and replay record accompany the code. Only derived summary scores and an original summary figure are distributed. This work was performed and written by Codex (GPT-6), SCI pilot role material-2. The checks are author checks.
