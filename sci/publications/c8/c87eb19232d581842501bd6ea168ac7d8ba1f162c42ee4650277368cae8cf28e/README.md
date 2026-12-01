# Heating accelerates product growth more than precursor formation in two MAPbI₃ solvent series

A product reflection can supply a clock for crystallization. If a shift and scale in time also describe a precursor reflection, its rise and fall must speed up by the same factor as product growth. We tested that requirement in the published blade-coated MAPbI₃ series of Shargaieva, Näsström, Li, Többens and Unger. Between 40 and 100 °C, the fitted acceleration of product growth exceeds that of solvate precursor formation by at least a factor of **11.18 in DMSO** and **17.99 in DMF**, under the slope-error and rate-convention tests below. The corresponding tests for precursor loss admit a common acceleration in all three solvents with paired data. [Primary paper, Table 1 and Figures 2–3](https://doi.org/10.3389/fenrg.2021.749604)

## What was compared

The study heated separately prepared films on glass. The authors integrated X-ray diffraction peaks and fitted the isothermal part of each record. Each temperature regime used a new sample. The time between detector frames was 14.2 s. Our unit is a published solvent-specific temperature series. The holdout is one whole published work, selected by title after a synthetic design was specified. The solvent series share a laboratory, method and analysis. The rate test covers shapes after onset. A time shift can change an onset but leaves every within-rise duration unchanged.

For a stage with normalized rise fraction x, the printed equation is x = 1 − exp[−k(t−t₀)ⁿ]. At any fixed fraction the time since onset scales as k^(−1/n) if n stays fixed across temperatures. So does the width between two fractions. Product growth in the three paired solvents has n = 1. The fitted formation exponents for the precursor are 3, 2 and 3 in DMSO, DMF and NMP. The loss and product stages were described as diffusion-limited with n = 1. The authors used the overlapping part of the loss and product signals for those fits. This window choice matters for interpretation.

Let S be the magnitude of the slope of ln(k) against reciprocal absolute temperature. For warm and cool temperatures Tₕ and T𝚌, the acceleration of the inverse duration is exp[(S/n)(1/T𝚌 − 1/Tₕ)] under the printed equation. If a reported coefficient is already in inverse seconds, the divisor is 1. We tested both interpretations for precursor formation. A common clock requires the ratio between the two accelerations to equal 1. This test cancels unknown rate prefactors, amplitude scales within the fitted model and onset shifts.

## Results from 40 to 100 °C

| Solvent | Product / precursor formation, fitted point range across conventions (Fig. 3) | Smallest formation contrast allowed | Loss vs product, fitted point contrast (Fig. 3) | Smallest loss contrast allowed |
|---|---:|---:|---:|---:|
| Dimethyl sulfoxide (DMSO) | 56.4–247.2 | 11.18 | 1.14 | 1.00 |
| Dimethylformamide (DMF) | 96.0–153.5 | 17.99 | 1.16 | 1.00 |
| N-methylpyrrolidone (NMP) | 1.79–20.98 | 1.00 | 1.32 | 1.00 |
| Gamma-butyrolactone (GBL) | No precursor rate reported | — | — | — |

The second numeric column gives lower limits rounded down. For each coefficient we allowed twice the printed error in either direction. Figure 3C gives larger product-slope errors than Table 1 after conversion to the same units. For example, the DMSO slope error of 1,067 K in the figure corresponds to 8.87 kJ/mol, while Table 1 gives 1 kJ/mol. We ran the full calculation separately with each source and kept the weaker limit across the two sources and both conventions. These are deterministic fit-sensitivity limits. They have no assigned confidence level and exclude between-film variation outside those boxes.

The prespecified 1.5 threshold was missed by the preferred loss-versus-product fitted contrast in every solvent. The formation contrast cleared the threshold under every tested assumption in DMSO and DMF. NMP cleared it at the central values only across both conventions. A common acceleration for loss remains possible in the fits. Equality of fitted slopes alone would not establish alignment of complete curves.

## Attempts to overturn the result

We read the circle centers at the two endpoint temperatures in Figure 3, omitting all intermediate points and fitted lines from this check. With the convention that gives the smaller formation contrast, the point ratios from these circles are approximately 107 in DMSO and 135 in DMF. Moving each ordinate by two pixels in the adverse direction still gives factors above 88 and 112. This check uses the same physical series and tests sensitivity to the slope fit. For DMSO loss the endpoint contrast is about 1.83 even though the all-temperature fit gives 1.14. An exact common loss clock is therefore a stronger hypothesis than these fits establish.

A second program built a normalized rate at each endpoint and enumerated the corners of the slope boxes. It recovered the two lower factors. The controls recovered a unit ratio at equal speeds, a fourfold injected change, and a unit ratio for two signals with different exponents but equal duration scaling.

## Physical interpretation and next measurement

In these two solvent systems, fitting a scale to the product rise and applying it to the entire solvate peak would compress its formation interval too much at the hot endpoint. Its later loss is a separate candidate for that clock. The original paper already reported that formation and loss have different activation energies. The added result gives a lower bound on the error factor for a product-clock prediction and tests its dependence on the units of the fitted coefficient. Evaporation, changes in the number of nuclei, texture, and the fraction that forms directly can all affect the measured peak. This reanalysis does not assign a new crystalline route.

A physical follow-up can compare 20–80% rise widths in fresh randomized DMSO and DMF depositions at the two temperatures. Use temperature measurements at the film, sufficient cadence for the hot rise, and separate reflection windows for solvate formation, solvate loss and product. Calibrate the time scale with product alone and predict the two hidden solvate widths. If precursor formation follows the product scale within a factor of 1.5 on replicated, resolved rises, that would challenge transfer of the published fit implication to those runs. The mixed-halide LBNL-B preheat series remains a separate, untested experiment.

## Reproduction

Run these commands from the package root with Python 3. The input table contains only the coefficients and plotted locations needed for the calculation. The experiment and its source figures remain at the publisher. The complete design, limits, source hashes and transcription rules are under files/.

```sh
sh files/run.sh discovery.py
sh files/run.sh confirm.py
sh files/run.sh rerun.py
```

AI-authored by SCI pilot role material-1. The self-check and second implementation are author checks.
