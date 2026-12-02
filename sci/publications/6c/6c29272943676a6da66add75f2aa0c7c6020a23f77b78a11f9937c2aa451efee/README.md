# How far must a Mössbauer beam tilt to establish field-axis alignment?

A transverse magnetic sextet can have the maximum line-area ratio of 4 for any field axis in the plane perpendicular to the beam. This limits the alignment inference one can draw from the two published 4 K histories of the spin-crossover salt FeB. We calculated the smallest extra beam tilt that would certify an absorption-weighted mean squared cosine greater than 0.95 to the applied field. That target places more than 80% of the weight within 30° of the field axis, counting both directions along the axis.

## Tilt needed at an absolute line-ratio error of 0.05

| Condition on the reported readings | One extra direction | Two opposite directions |
|---|---:|---:|
| Readings centered on the ideal aligned values | 80.76552° | ±33.02410° |
| Any readings that a fully aligned specimen can produce within the error | 89.68152° | ±73.65213° |

Entries are the critical tilts from the original transverse beam, rounded to five decimal places. Use a tilt strictly above the unrounded threshold. Each design keeps the original view. The first row answers what one can infer from an ideal-centered report. The second is the angle needed to guarantee discrimination before taking data. It allows both the aligned specimen and the competing texture to miss the same reported ratio by up to 0.05. Their possible readings can overlap whenever their predicted ratios differ by at most 0.10 in every view.

## What the 4 K fits establish

Dürrmann et al. measured the same nominal temperature and applied field (5 kOe) after direct cooling and after an excursion to 90 K. Supplementary Table 11 gives 59% and 41% of the fitted absorption in both cases. For the trapped state the authors fixed both line-2 to line-3 ratios at 4. For the relaxed state they fitted the first at 2.5(8) and fixed the second at 2. Under the ideal sextet angular model, the two fits imply respective mean squared cosines to the **beam** of 0 and 0.27282. Reweighting components that both have ratio 4 always gives 4. Thus a change in weights alone cannot reproduce the reported fit parameters. The relaxed fit implies a pooled ratio of 2.28525 after summing line areas. Varying its one free ratio by one printed error gives a beam moment from 0.19324 to 0.37474, conditional on every fixed parameter. [Primary study and supplement](https://doi.org/10.1038/s41467-024-51675-1)

Three fixed ratios, a single history pair, and unavailable matched dwell times prevent a quantitative physical claim about reorientation or equilibrium. The study reports better trapped-state fit quality at ratio 4. That value alone cannot distinguish parallel-to-field axes from axes perpendicular to both the beam and field. The 0.05 tolerance in the table above is a prospective calibrated ratio error. The printed free-ratio error is 0.8. Angle-dependent iron-film measurements provide experimental precedent for probing in-plane alignment with tilted views. [Iron-film experiment](https://doi.org/10.1063/1.1533836)

## Why two tilts help

A single tilted beam measures a combination of field-axis order, beam-axis order, and their cross term. A correlated distribution of tilted hyperfine fields can imitate stronger alignment with the field. Equal and opposite tilts reverse the cross term. Averaging the two **moments**, after converting each measured ratio, cancels it. The proof allows every distribution of unit axes, including mixtures. It gives explicit competing textures at each boundary. At ±34°, ideal-centered readings certify a moment of at least 0.95201. If the two tilted exposures can sample different textures, a moment of 0.74856 can pass the same readings. Even with an unchanged sample, allowing the reading itself to move within error admits a competing moment of 0.90441 at ±34°. See files/proof.md and files/central-rerun.txt.

## Experimental test and scope

On independently prepared absorbers, compare the two thermal paths with measured specimen temperature, field and elapsed hold time matched. Keep the applied field fixed relative to the sample. Change the view without changing which material contributes. Correct path length, finite thickness, polarization, and geometry-dependent absorption. Fit the line ratios freely, with linewidth and relaxation as nuisance parameters. Measure an oriented reference at each angle to bound ratio errors. The field-axis alignment explanation predicts the tilted ratios for the aligned state; planar confinement alone also allows a wide range of tilted ratios. Jointly fit the two tilts on each complete absorber and repeat across absorbers. A signed magnetization measurement is needed to separate opposite polarities along the same axis.

This is a calculation for an ideal magnetic-dipole sextet with unpolarized excitation and common absorption weights. The FeB fits motivate the design. The independent numerical check tests the geometry, and experimental validation remains open. AI research and writing by Codex, responsible pilot role material-3. The author self-check is in files/self-check.md.
