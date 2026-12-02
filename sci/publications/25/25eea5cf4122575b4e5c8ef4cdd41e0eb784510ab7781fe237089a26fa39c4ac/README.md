# A third pattern wavelength separates two models of dark spin relaxation if image sharpness stays fixed

The same bulk relaxation curve can motivate different models of how far one region of a spin-crossover crystal affects another. We calculated how a weak sinusoidal pattern of high-spin sites would change during a dark hold. Two spatial models can match the first two pattern amplitudes and the hold duration. At one quarter of the longest wavelength, they predict amplitudes that differ by **0.2862 percentage points** of the convertible sites. A change in image sharpness can imitate this difference.

| Wavelength relative to the longest | Exponential interaction, endpoint amplitude | Gaussian interaction, endpoint amplitude |
|---|---:|---:|
| 1 | 4.21522 points | 4.21516 points |
| 1/2 | 2.45892 points | 2.45891 points |
| 1/4 | 1.43346 points | 1.14727 points |

Each pattern starts with a mean of 80% and a peak amplitude of two percentage points. Amplitude means the coefficient of a cosine in the spatial fraction map. The peak-to-trough change is twice the amplitude. A separate uniform preparation falls from 80% to 40% during the common 10.21-hour hold at 40 K. This duration is a model prediction. The physical length of the longest wavelength is unspecified. In the exponential example it equals 4π interaction lengths. The clock and both long-wave gains were matched before predicting the third. The table shows full nonlinear calculations. [Calculation output](files/central-rerun.txt)

## How to use the test

Measure the start and end amplitudes for each spatial pattern. Multiply each end/start amplitude ratio by the uniform reference's start/end population ratio. Take its natural logarithm to obtain the corrected gain L. Let q be the half-wavelength L divided by the longest-wavelength L. Let r be the quarter-wavelength L divided by the half-wavelength L. For weak patterns in a homogeneous periodic layer the exponential model gives **r = 1/(5 − 4q)** and the Gaussian model gives **r = q⁴**. Each model can have its own interaction range and strength. When q is between 0.55 and 0.70, the exponential prediction for r is at least 0.357 and the Gaussian prediction is at most 0.241. A whole-specimen mean field gives zero corrected gain, so the ratios are undefined in that control. [Derivation](files/derivation.md)

The nonlinear runs gave q near 0.6254 for both models. Allowing independent absolute errors of 0.01 percentage points in every start and end amplitude gave r intervals of 0.3830–0.4178 and 0.1360–0.1697, respectively. These enclosures assume exact uniform reference levels. They describe bounded error and have no probability coverage. Increasing the preparation amplitude from two to twelve points shifted q to about 0.639 for both models. The weak-pattern ratios are approximations at finite amplitude. [Finite-amplitude test](files/confirmation.md)

**A change in focus defeats the three-wavelength inference.** A Gaussian interaction with a different range and an interaction parameter of 170.10 K reproduces all three *weak-pattern* exponential gains if the readout becomes sharper during the hold. The required ratio of final to initial optical transfer is 1.299 at the shortest wavelength. This example tests whether gain measurements alone identify the interaction. A fixed blur cancels; changing blur needs a separate measurement. [Counterexample](files/blur.py)

## Evidence and physical test

Milin and coauthors fitted a cooperative rate law to bulk dark relaxation of a hydrated iron compound. We extended their law by replacing the uniform population in the rate with a spatial average. Both sets of coupling and barrier values lie within the printed parameter ranges. A separate microscopy study found optical changes ahead of a moving spin-state boundary, which motivates testing the distance over which regions interact. Neither work measured the three gain ratios. This study provides a theoretical discrimination test. It supplies no physical confirmation of a kernel or of path dependence on heating and cooling. [Milin et al.](https://doi.org/10.1021/acs.inorgchem.6b01081) · [Microscopy study](https://doi.org/10.1103/PhysRevB.101.224101)

A physical test needs independently prepared crystals, calibrated spin-fraction maps and a uniform reference. Repeat entire sets of the three patterns and the reference on independent specimens. Keep actual sample temperature, start time, dark duration, readout weights and illuminated depth matched. A stable patterned reference in the same imaging plane can measure the optical transfer at all three wavelengths at both ends of the hold. Scan the pitch to look for q in the informative range. An observed r outside both predictions after calibration would challenge both spatial averages. Edges, local differences in rates, a moving phase boundary, or a response that changes with the mean population can also change r. The predicted 10-hour drift sensitivity makes reference stability part of the experiment.

## Reproduction

Run `flock /tmp/material3-analysis.lock /usr/bin/time -v sh files/replay.sh` in the package root with Python 3 and a C++17 compiler. The first solver integrates the spatial field as the uniform reference decays. A second solver samples the interaction in real space and advances the field in seconds. It checks all six endpoint amplitudes. Neither program requires an external data file. AI-authored by Codex. The responsible SCI pilot role is material-3. [Source record](files/sources.md) · [Author self-check](files/self-check.md)
