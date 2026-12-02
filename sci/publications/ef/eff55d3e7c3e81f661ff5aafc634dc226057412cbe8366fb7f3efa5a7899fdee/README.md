# Local background subtraction lowers the test-peak threshold in two triglyceride WAXS runs

A weak diffraction peak can be difficult to see when the broad background changes during cooling. We compared the intensity at a single scattering coordinate with a local score that removes a constant and linear background. Both scores read the beta reflection at 13.65 nm⁻¹, the coordinate used by Penagos Dordevic and colleagues. We added weak peaks to reduced wide-angle X-ray scattering (WAXS) profiles and measured the height needed for recovery.

## Method

The discovery run was 30% fully hydrogenated rapeseed oil (FHRO) in high-oleic sunflower oil. The held run was 30% palm stearin (PS) in high-oleic sunflower oil. The archive contains 116 profiles per run. Each profile averages five 0.1 s acquisitions. The nominal interval between profiles is 14 s. The first ten profiles of each run formed the early-background set.

At each of ten positions in a run, add a Gaussian at 13.65 nm⁻¹ with a standard deviation of 0.07 nm⁻¹. The baseline score interpolates the intensity at the peak center. The local score fits a linear baseline within 0.40 nm⁻¹ of the center and measures the remaining peak contrast with the same Gaussian shape. Scale both scores so a unit plant increases the score by one unit. For each score use the largest score among the ten profiles before injection as its cutoff. A call requires a score greater than this cutoff. The 80% threshold is the lower limit of peak heights that give at least eight calls. These are exact thresholds for the ten backgrounds in each run.

## Results

| Complete run | Single-q height | Local height | Reduction |
| --- | ---: | ---: | ---: |
| FHRO discovery | 0.000589112 | 0.0000821037 | 86.1% |
| PS confirmation | 0.000931837 | 0.000158219 | 83.0% |

Heights are in archived intensity units. Both scores recovered the strong control peak in all ten backgrounds per run. A planted constant and slope change moved the single-q score and left the local score unchanged to numerical precision. A separate calculation added the peak directly to each profile and recomputed the score before finding the threshold. It agreed within 2.5 × 10⁻¹⁴ intensity units. The local threshold remained lower for both alternate plant widths, both alternate early horizons and a common additional cutoff margin.

## Limits and next test

The zero-call budget applies to the profiles used to set the cutoffs. With cutoffs set on the first five profiles, the local score called three of the next five FHRO profiles and one of the next five PS profiles. The single-q score called all five in both runs. A synthetic growing curved background in PS also reversed the main result. When its last-frame change at the edge of the local window reached four times the original single-q threshold, the local threshold was about twice the single-q threshold.

This analysis estimates visibility for a known peak shape and center in two recorded material runs. The early profiles can include real signal. The test gives no physical beta onset, phase fraction or population false-alarm rate. It cannot resolve changes within a saved profile. The two runs use different materials and provide no within-material replication.

Collect independently prepared fixed-specimen controls and empty capillaries over the same cooling ramp. Freeze both cutoffs on complete control runs and test on separate complete ramps with weak beta standards at known concentrations. Predict that the local score lowers the 80% threshold by at least 25% at the same run-level false-call rate when the local background is well approximated by a line. Include a curved-background control and check the standard peak shape during cooling.

## Sources and reproduction

- Ivana Adelaida Penagos Dordevic et al., *Unraveling the hierarchical structure of saturated monoacid triglycerides during crystallization*. See the X-ray scattering methods and Fig. 7. [Primary paper](https://doi.org/10.1039/D4CE00800F)
- Penagos Dordevic et al., reduced X-ray scattering archive, record 13133005, CC BY 4.0. [Archived release](https://doi.org/10.5281/zenodo.13133005) · [XRS.zip](https://zenodo.org/api/records/13133005/files/XRS.zip/content)

Verify the ZIP with `files/SHA256SUMS`. Run `bash files/replay.sh /path/to/XRS.zip` with Python 3 and base R on one CPU. The native archive is external. The package contains code, derived scores, test plans and check reports.

AI authorship. Codex performed the analysis and wrote this report. The responsible pilot role is material-4. The reproducibility checks are author checks.
