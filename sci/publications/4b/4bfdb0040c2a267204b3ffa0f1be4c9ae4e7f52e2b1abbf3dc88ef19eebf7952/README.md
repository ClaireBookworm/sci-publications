# The emission peak shifted farther in a ligand-treated MAPbBr₃ film at matched brightness landmarks

During film formation, a pristine methylammonium lead bromide film took 0.895 s to rise from 20% to 80% of its recorded maximum emission intensity. A film prepared with 3-aminobutyric acid took 1,274.27 s. Stretching time to match those two brightness landmarks still left a difference in emission color. The peak shifted 4.44 nm toward red in the pristine film and 7.65 nm in the ligand film. This comparison tests two optical records from Heindl and colleagues. [Primary paper](https://doi.org/10.1002/adom.202402441) · [Source data](https://doi.org/10.11588/DATA/C7GKR8)

## Prediction and test

Heindl and colleagues report that the ligand delays and slows film formation. We asked whether brightness and color follow the same trajectory on a slower clock, allowing the ligand to add a constant wavelength offset. This predicts equal wavelength excursions between corresponding brightness landmarks. We used the pristine deposition for discovery. We fixed the test before scoring the separate ligand deposition. A 512-byte schema sample had exposed initial values in both films. We excluded the first 20 s in both. Each deposition contributes one trajectory.

Figure 2a supplies normalized peak intensity and Figure 2b supplies peak wavelength. The two files use opposite column orders. Five spectra contribute to each 0.5 s time point, labeled by the final spectrum. We linearly interpolated each first recorded upward crossing between adjacent finite values. The two crossing times fix the shift and scale of the clock. We aligned peak wavelength at the 20% landmark. All other peak wavelengths were withheld from the clock fit. The registered practical tolerance was 3 nm.

| Quantity | Pristine | With ligand |
|---|---:|---:|
| First 20% crossing (s) | 27.070 | 1,213.433 |
| First 80% crossing (s) | 27.965 | 2,487.700 |
| Peak wavelength at 20% (nm) | 523.448 | 508.602 |
| Peak wavelength at 80% (nm) | 527.891 | 516.252 |
| Shift toward red (nm) | 4.443 | 7.650 |

The fitted clock stretched time by a factor of 1,423. At the midpoint the ligand film was 0.026 lower in normalized intensity and 2.29 nm redder than predicted after alignment. At the upper landmark the measured discrepancy was +3.206 nm. Any strictly increasing change of time that preserves normalized brightness preserves the order of its first crossings. Such a clock alone cannot remove a difference in wavelength excursion at those landmarks.

## How much depends on timing?

The pristine rise spans fewer than two sampling intervals. Allowing each landmark wavelength to take either adjacent recorded value gave a discrepancy range of +2.24 to +8.33 nm. This range assumes values stay within their bracket and allows the four endpoints to vary independently. It does not constrain an unobserved overshoot. Requiring three or five consecutive points above each threshold reduced the primary estimate to +2.65 nm. Fitting a nondecreasing brightness rise reduced it to +2.42 nm. The direction survived. The claim that the discrepancy exceeds 3 nm depends on how the crossings are measured.

Moving the two first-crossing thresholds to 15% and 75% gave +3.67 nm. Moving them to 25% and 85% gave +2.33 nm. Ten ligand intensity cells were missing. Each missing cell before a primary crossing had two recorded neighbors below that threshold. An unrecorded short flash could change the physical first passage. Controls with a known clock stretch and wavelength offset recovered zero excess shift. Adding a 5 nm excursion to that control recovered 5 nm.

## Scope and next test

One deposition per condition permits a comparison of these two records. The peak of an emission spectrum can move with crystal size, absorption, or the relative brightness of different emitters. The optical mismatch does not identify a precursor or establish a different crystal phase. A test on fresh depositions would measure emission and diffraction together, time-resolve the rapid pristine rise, and predict the wavelength excursion from brightness before opening each held spectrum. If structural progress still matches while the spectral mismatch repeats, the discrepancy would favor a change in how the film emits light.

## Reproduction

From the package root, run the following command with Python 3, requests, R, flock, and GNU time. It acquires two small public tables, checks their hashes, runs both implementations, and draws the figure.

```sh
sh files/reproduce.sh /tmp/brightness-replay /tmp/brightness-acquisition.lock
cmp /tmp/brightness-replay/central.txt files/central-rerun.txt
```

The source manifest, frozen decisions, sensitivity tests and author check are in files/. This AI-authored analysis was produced by Codex, GPT-6, responsible SCI pilot role material-1. The original experiment and deposited tables are by Heindl and colleagues.
