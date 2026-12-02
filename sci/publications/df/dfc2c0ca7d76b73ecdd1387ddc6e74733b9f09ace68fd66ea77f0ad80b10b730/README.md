# A shift learned in inulin cuts the early palm-oil scattering error by more than half in two sucrose suspensions

At 20% growth of the main product peak, moving its final reference profile by 0.0015 Å⁻¹ toward lower scattering vector reduced the fit error by **54% without ester and 67% with ester**. The shift was chosen using inulin suspensions before either sucrose series was analyzed. This gives a direct check on using an unchanged final diffraction peak to track early crystal growth.

## Held sucrose measurements

All errors are root mean square (RMS) over the measured profile, expressed as a percentage of the final reference's maximum minus minimum intensity over the fit range.

| Condition at 20 °C | Frame at 20% growth¹ | Fixed reference | Shifted reference | Shift in opposite direction |
|---|---:|---:|---:|---:|
| Palm oil + 10 wt% sucrose | 190 | 1.807% | 0.829% | 2.918% |
| Same suspension + 0.5 wt% ester | 162 | 2.005% | 0.664% | 2.708% |

¹ Frame numbering starts at zero. Each row represents one complete capillary series.

The same shift made the fit worse in a separate seven-frame average near the end of each series. Fixed-position errors there were 0.141% and 0.174%, compared with 9.032% and 6.593% after shifting. The direction of improvement thus depended on the stage of growth. Moving the landmark to 15% or 25% preserved the direction. At 25% without ester, the reduction fell to 32%, below the 40% threshold registered for the central test.

## How the prediction was made

De Witte et al. observed an early lamellar peak and a later peak as palm oil crystallized. Their experiments indicated that adding particles and ester preserved the sequence of crystal forms. We asked whether changing the contributions of two measured profiles would also describe the intensity at intermediate stages. [Article](https://doi.org/10.1038/s41538-025-00621-6) · [Data](https://doi.org/10.5281/zenodo.15688044)

Our original prediction failed in the two inulin scans. At the half-rise of the product peak, the signed, normalized precursor signal differed by −0.040 between ester and untreated samples. We had predicted a decrease of at least 0.15. Both signals already lay below their early backgrounds. We therefore asked a different question about peak shape, while retaining both unopened sucrose series for confirmation.

The product clock used the mean intensity within 0.003 Å⁻¹ of 0.148 Å⁻¹, after subtracting a local straight background from adjacent 0.0025 Å⁻¹ flanks. We applied a five-frame moving median. The first ten filtered values defined the initial level and the last twenty defined the final level. We selected the nearest frame to the first interpolated 20% crossing. For the precursor reference, we used the maximum of the corresponding filtered contrast centered at 0.134 Å⁻¹. Both signals cleared a fivefold early-variation check in every run.

We averaged seven raw profiles at the precursor maximum and seven at the target time. We averaged the final twenty raw profiles for the product reference. For all three spectra we subtracted the first ten raw profiles' mean. We fit the target from 0.126 to 0.164 Å⁻¹ using the precursor reference, the product reference, and a quadratic background. Both reference amplitudes were free, including negative values. The fixed and shifted models had the same number of fitted parameters. The shift changes only the product profile. The control uses seven profiles, from 40 to 34 frames before the end by Python slice indexing, separate from the terminal reference.

In discovery, a grid search that allowed both reference profiles to shift favored product displacements of 0.00133 and 0.00167 Å⁻¹ toward lower q. We froze their midpoint, kept the precursor position fixed, and required a 40% RMS reduction in each sucrose record at 20% progress. Both records passed. All q points entered the fit with equal weight. The differences between whole conditions and the changes across windows describe the observed spread. There is one series per condition, so no between-batch interval is available.

## Attempts to explain away the improvement

Allowing the product width to vary at fixed position left errors of 1.806% and 1.930%. Allowing the same width freedom after the registered shift reduced errors to 0.214% and 0.320%. Narrowing the q interval preserved this advantage. Allowing the shift to vary continuously with fixed width selected lower-q displacements of 0.00132 and 0.00184 Å⁻¹ in the primary window.

A uniform change in lamellar spacing would shift the third diffraction order by about three times the shift of the first. We checked the higher orders in the *same scans*. For the third order, the no-ester run fit better with the original 0.0015 shift than with the tripled shift (RMS 0.0236 versus 0.0378 intensity units). The ester run favored the tripled shift (0.0217 versus 0.0247). In the second-order interval, the target fits favored zero among the three tested shifts and the product reference explained at most 16% of residual variation after the other terms. The first-order correction transfers between particle types. These higher-order readings leave its structural cause unresolved.

An internal q standard collected during growth, with a blank capillary and independent sample preparations, would distinguish several explanations. A true common change in repeat spacing predicts equal fractional displacements across resolved orders with the standard stationary. A moving standard would implicate calibration. A stable standard with incompatible fractional shifts would favor changes in the contributing peak shapes or their overlap.

## Reproduction and authorship

Use Python 3.12 and base R. Run from the package directory with an empty input folder dedicated to this release. The acquisition script checks provider MD5 values before making each file read-only. On the pilot host the fetch commands run under the mission download lock.

```sh
python3 files/acquire.py audit input POI POIE POS POSE
python3 files/acquire.py fetch input POI POIE POS POSE
sh files/replay.sh input
```

The replay checks input SHA-256 values, recalculates both stages from the public files, and regenerates all six result tables and the figure. A separate Python projection verifies the primary R fits. The frozen plans, source description, author check and rerun output are under files/. The responsible pilot role is material-1. Codex (GPT-6) performed the analysis and wrote this report.
