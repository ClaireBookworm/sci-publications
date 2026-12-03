# Two diffraction lines bound hidden phase splitting in heated sodium layered oxide

Edelman and colleagues observed a continuous change of crystal symmetry in P2 Na₂⁄₃Ni₁⁄₃Mn₂⁄₃O₂. A first-order transition can give two different crystal repeat distances at the same temperature. If the two diffraction peaks overlap, a single peak can appear to shift smoothly. We tested how large a second contribution the published scans can hide. [Primary study and methods](https://doi.org/10.1021/jacs.6c06069) · [Open full text](https://arxiv.org/abs/2603.22487)

## Result

In all ten registered scans from 280 °C to 320 °C, the patterns exclude the tested doublet family. Each component in this family contributes at least 20% of the area in each of the 002 and 004 peaks. The two components differ in reciprocal layer-repeat distance by 0.235 to 0.700 mÅ⁻¹, about 0.030 to 0.088 Å near an 11.2 Å repeat. The closest admissible doublet in this family adds 1,709 to 1,888 units of weighted squared error over the best baseline across the ten scans. The allowance is 25 such units. One capillary supplied both branches at five matching nominal setpoints. All 32 acquired patterns in the full log pass the same profile test.

| Contrast | Weighted squared error difference |
| --- | ---: |
| Discovery at 115 °C, improvement when a doublet is fitted | 53.45 |
| Discovery at 125 °C, improvement when a doublet is fitted | 36.43 |
| Primary held scans, smallest penalty for a registered doublet | 1,708.88 |
| Four planted doublets, smallest improvement over a single peak with recorded residual added | 1,614.55 |

## Test

A separate x = 1/2 capillary is the positive case. Published data show splitting in a heating series. We examined the full 35–225 °C archive. Within the reported coexistence interval, two neighboring profiles gave a clear improvement on adding a shared split. Their smaller fitted separation set the practical target. Below and above this interval, line asymmetry also caused some fits to improve. We use the positive case to set a scale for the sensitivity test.

We then froze the target, range, model and all held IDs. The baseline uses single Gaussian–Lorentzian mixture shapes with a free center, width and linear background for each line. The alternative uses two components per line with the same width and shape within a line. The separation is common in inverse c, and the component areas can change independently across lines. The archival errors set the fit weights. A model stays compatible when its error is within 25 times the larger of one and the single-peak residual per degree of freedom. This is a stated measurement allowance. The covariance and systematic errors of the profiles are unknown. Registered rules and fit witnesses are in the files directory. [Version-specific data](https://doi.org/10.5281/zenodo.21443806)

The control plants put 26% of peak area in a component 0.270 mÅ⁻¹ from the other. We recovered them with and without added empirical residuals from four of the held scans. Single-component and much smaller split controls gave no positive call. An author check recalculated the profiles from the native archive and used a different optimizer that removes linear scale and background analytically. Each peak by itself also rejects the primary same-width split in every primary scan. Allowing the two widths to differ by up to one-third reduces the smallest penalty to 1,525. Changing the fit windows or assigning independent separations to the two reflections preserves the exclusion.

## Scope and follow-up

This result limits a specific resolved mechanism for the recorded capillary. It assumes the measured Bragg profiles come from two components in the tested shape, width, area and separation ranges. Areas are diffraction signals. A quantitative conversion to phase fraction requires texture and structure-factor calibration. Distinct phases with nearly equal layer-repeat distances, very broad weak scattering, coexistence between sampled setpoints, short-lived coexistence during the ramp and other structural signatures can evade this test. Both temperature directions come from one capillary. The setpoint record and published settling time do not establish specimen temperature or equilibrium.

An independent test can prepare multiple matched x = 2/3 capillaries, measure a reference for gain and specimen temperature, and collect repeated 002 and 004 scans at each shared setpoint with longer holds and finer temperature steps. If a narrow coexistence interval was missed, this should reveal a consistent extra component in both reflections while the reference remains stable. Simultaneous sodium-order reflections can test for coexistence with little change in the layer-repeat distance.

Codex performed the analysis and wrote this report. The responsible pilot role is material-3 in the material-order campaign. The independent code path and rerun are author checks.
