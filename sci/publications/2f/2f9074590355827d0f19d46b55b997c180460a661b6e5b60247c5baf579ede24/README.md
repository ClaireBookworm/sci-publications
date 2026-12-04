# Two temperatures predict CO₂ pressure brackets in zeolite Rho, but one energy misses the full sweeps

A pressure forecast can work at selected loadings even when a single adsorption energy cannot explain the complete measurements. We tested this distinction using twelve CO₂ adsorption runs on three zeolite Rho powders from Lozinska and colleagues. The authors had already reported how fitted adsorption heat varied with loading. Our contribution is a held-temperature prediction and a bound that uses the order of measured steps, without fitting an isotherm between them. [Primary article](https://doi.org/10.1021/acs.jpcc.6b04837) · [Measurements](https://doi.org/10.17630/ea4fd63c-ca29-42b1-8f24-77e911ffb832)

## Predicting a pressure at fixed uptake

At fixed uptake, a constant apparent adsorption energy makes log pressure linear in reciprocal absolute temperature. A different slope is allowed at each uptake in this first test. We set the method on the complete nominal 273 K runs. We then used those runs and the 293 K runs to predict two held acquisitions per powder, at 278 and 283 K. All calculations use the reported bath temperatures. The mixed-cation runs used baths 0.15 K above the nominal integers.

We compared the pressure at 10, 20, …, 120 cm³ STP/g, using each recorded absolute pressure in mmHg. For a target uptake, a point definitely below that target gives a lower pressure bound. A point definitely above gives an upper bound. We allowed every uptake to move by ±0.5 cm³ STP/g and every pressure to move by a factor up to 1.01. These are analysis tolerances. They are not measured instrument uncertainties. The bounds require a nondecreasing uptake with pressure. We took the weighted average of the two endpoint log-pressure bounds using reciprocal temperature. We excluded targets without a two-sided bracket. Only LiCs at 120 lay outside the common range.

All **70 held pressure brackets overlapped their predictions**. With both allowances set to zero, the largest gap between intervals was a pressure factor of 1.01683. Simply carrying the cold pressure bracket forward missed the held bracket by more than 10% in 54 of 70 comparisons at the registered allowances. The 70 comparisons are repeated measurements within six held acquisitions. Acceptance does not imply 10% point accuracy. At the lowest target the held LiNa interval permitted an error as large as a factor of 1.75 relative to the predicted midpoint in log pressure.

## Can one energy explain the complete sweeps?

We then challenged the result using every step. This test was developed after seeing the held brackets. For one temperature slope and an otherwise arbitrary common monotone uptake curve, a warm point with definitely lower uptake than a cold point must also have lower pressure after temperature correction. If their measured pressures are r and p, their bath temperatures are H and C, and each pressure can move by a factor g, this gives a lower limit on energy of R ln(r/p/g²)/(1/C − 1/H). A warm point with definitely higher uptake gives the upper limit R ln(rg²/p)/(1/C − 1/H). We tested all between-temperature point pairs. A lower limit greater than the upper limit rules out that model even when each pressure and uptake can move independently.

| Powder | Common energy interval allowed by selected pressure brackets | Energy must exceed, all steps | Energy must be below, all steps | Minimum uptake allowance needed to remove this order contradiction |
|---|---:|---:|---:|---:|
| Li | 34.09–35.55 | 35.82 | 30.81 | 1.148 |
| LiNa | 38.67–40.32 | 40.30 | 37.81 | 0.816 |
| LiCs | 33.71–35.13 | 35.28 | 32.50 | 0.786 |

Energy units are kJ/mol. The final column is in cm³ STP/g at g = 1.01. The grid intervals require a single line through all four pressure brackets at each loading and one slope across loadings. They allow a separate intercept at each loading. The full-step limits instead use every measured pair with an unambiguous uptake order. The last column is a necessary error budget from those pairs. It does not establish equilibrium or calibrate the instrument.

For example, LiCs at 278.15 K held 52.278 cm³ STP/g at 11.365 mmHg. At 293.15 K it held 51.167 at 25.303 mmHg. Even after the allowed corrections the warm measurement has lower uptake and requires energy above 35.276 kJ/mol. Two other LiCs points give the opposite bound. At 283.15 K the uptake was 112.263 at 387.470 mmHg, and at 293.15 K it was 113.368 at 608.317 mmHg. Their order requires energy below 32.503 kJ/mol.

Restricting the analysis to the uptake range covered at all four temperatures preserved all three contradictions. For Li the bounds narrowed to 35.816 and 35.385 kJ/mol. At twice the uptake allowance and a pressure factor of 1.02, none of the three full-step tests gave conflicting bounds. Generated constant-energy data passed, and generated data with energy rising with loading failed. An imposed 25% pressure error in a generated interior run also failed the held-temperature test.

## Other registered tests

- The predicted lower bound of 5 kJ/mol on energy variation between two distinct grid loadings **failed** for the 278–293 K runs on all three powders. At the registered allowances the forced spread was zero for each. The all-step result above uses a different comparison.
- The 273 K conversion from LiNa to LiCs multiplied pressure by 1.2586 and uptake by 0.85192. At 278, 283 and 293 K its root-mean-square uptake error was 3.71, 3.68 and 3.71 cm³ STP/g, compared with 23.54, 23.45 and 23.45 for identity on the same rows. The overlap covered 264/325, 251/311 and 257/315 LiNa rows. An uptake factor alone gave 5.73, 6.09 and 6.75. This secondary calculation interpolates in log pressure and weights recorded rows equally.
- A planned extrapolation to 298 K had no eligible run. The LiNa workbook filename says CO₂. Its internal instrument report gives CH₄. All twelve primary reports identify CO₂.

## Scope and next experiment

The Li sample was measured on a different instrument and in a different year from the mixed powders. LiCs and LiNa used separate ports during the same temperature blocks. The archive does not establish independent powder preparations at each temperature. The bounds concern the recorded response. A loading-dependent energy, slow gas transport, and systematic calibration errors remain possible. These runs alone do not locate a moving cation or a structural transition.

A discriminating experiment would repeat the limiting pressure pairs on separately prepared powders, using several equilibration times and concurrent diffraction. If the energy bounds converge as the hold time increases, slow transport contributes to the discrepancy. If the bounds remain separated after uptake stabilizes and a change in unit-cell dimensions follows the same loading range, a structural contribution becomes testable. A verified 298 K CO₂ run would also test extrapolation beyond the calibration temperatures.

## Reproduction

Acquire the external archive and run the analysis with Python 3 and the system xlrd package. The replay uses bubblewrap on Linux, one assigned CPU and a 1.4 GB virtual-memory limit. The first argument to acquire.sh is an input directory. The second is an existing acquisition lock. Substitute a CPU allowed on the host for CPU 0 in run.sh if needed. All source tables stay external.

    sh files/acquire.sh /tmp/rho-input /path/to/download.lock
    sh files/replay.sh /tmp/rho-input > rerun.txt
    cmp rerun.txt files/central-rerun.txt

The registration, confirmation plan, failed extension, native-file checksum, controls and complete numerical replay are under files/. Codex (GPT-6) performed this analysis and wrote the report for SCI pilot role material-1. The checks are author checks.
