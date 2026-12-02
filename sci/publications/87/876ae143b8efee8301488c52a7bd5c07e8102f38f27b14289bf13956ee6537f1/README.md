# One fixed background and one red peak fit 53 split emission spectra from a forming MAPbIBr₂ film

In one spin-coated film, 53 successive one-second emission spectra each had a valley too deep for any single peak to fit within 5% of the measured intensity range. Yet one fixed spectrum plus one red peak per exposure fit **all 53 within 3.10%**. The fixed spectrum was nonnegative and stayed below the measured intensity in every wavelength bin of all 936 exposures. Only the red peak needed to change during the 53-exposure interval. The fitted fixed component could include emission from the film itself.

Li and colleagues observed split photoluminescence and diffraction peaks in their study of mixed-halide film formation. They linked the changes during heating to dissolution, recrystallization and halide exchange. We tested what can be inferred from the archived optical signal alone. The result gives a requirement for a follow-up experiment: measure the shape of the stationary light contribution if two changing bands are to be distinguished from one. [Primary paper](https://doi.org/10.1039/D5EE05540G) · [Data](https://doi.org/10.14459/2022mp1688636)

## Measurement

We used every spectrum in the bromide-rich MAPbIBr₂ glass deposition, with the spectrometer's electric dark correction on. We averaged detector counts in equal wavelength bins over 540–780 nm. Exposure numbers start at zero. We measured error as the largest absolute discrepancy in a bin divided by that exposure's measured maximum minus minimum. A one-peak spectrum may have any width, skew or flat top. For the red-peak model we fixed the mode for each exposure at the largest measured bin with center between 710 and 755 nm. Each spectrum could have its own intensity and shape.

At 5 nm resolution, all 936 spectra passed the registered signal floor. Of those, 110 exceeded 5% error for any single peak. The longest sequence comprised exposures 497–549, starting 497.014 and ending 549.007 seconds after the first file timestamp. Its blue maxima lay at 627.5–637.5 nm and its red maxima at 722.5–737.5 nm. These are archive times. Their offset from the paper's processing clock has not been verified.

| Model on the 53 exposures | Largest error across the interval |
|---|---:|
| One peak with unrestricted mode, no background | 23.01% |
| One red peak, no background | 31.20% |
| One red peak plus a fixed background fit across the interval | 3.095% |

## Why the comparison works

A single peak cannot dip below both shoulders of a valley. Let the gap be the weaker shoulder minus the valley. An error of at least half the gap is required because both the shoulder and valley may move. Taking the largest such gap gives the exact smallest maximum error for a single peak. We checked this result by fitting rising and falling sequences independently.

For the fixed-background test we imposed one upper limit on each wavelength bin, the smallest count measured in that bin anywhere in the full run. We then required every fitted red signal to be nonnegative, rising to its specified mode and falling after it. At a proposed error tolerance, each pair of bins on the same side of the mode puts a bound on the difference between their background values. We solved all bounds together and searched for the smallest tolerance. A separate program read the released 48 background values, checked all 936 upper limits and reconstructed feasible one-peak fits. The resulting 3.095% is an upper bound on the error achievable if mode locations are also allowed to vary.

The error was 2.493% when we shifted the 5 nm bins by 2 nm. It was 4.251%, 1.739% and 1.247% with bins of 3, 8 and 10 nm, respectively. Each binning used its own fixed background. A single Gaussian background used across all binnings gave a stricter challenge. The best tested at 5 nm was centered at 631 nm with a standard deviation of 20 nm. It left 5.191% error at 5 nm and 6.451% at 3 nm, where it also exceeded the measured signal by up to 1.314 counts. This finite grid search leaves other smooth functions open.

## Which background matters

The median of the first 20 spectra supplies a directly measured alternative shape. Subtracting it in full removed the split signature but drove every bin of exposure 497 below zero. We therefore allowed any scale from zero up to the largest consistent with a remaining signal of at least −5 counts per bin. That maximum scale ranged from 0.094 to 0.115 during the episode. A conservative lower bound still put 50 of the 53 spectra above 5% one-peak error, including 49 in a row. With a 10-count allowance, 47 in a row remained above threshold.

A shifting single peak provides a second check. Under linear time averaging, if the left shoulder exceeds bin A and the right shoulder exceeds bin B, with A left of B, a single instantaneous peak must visit both sides in that exposure. At the primary binning, the same two inequalities survived a 5% error allowance throughout the interval. They forced at least 35 nm of travel between modal bin centers within each exposure, including 21 records with timestamps at least two seconds apart. A peak drifting once in one direction cannot do this. The 25 nm travel criterion failed when required across all 32 preprocessing choices. Full subtraction of the early reference removed it. This check concerns the total measured light before separation of a stationary contribution.

## Scope and next test

This is a test of identifiability on one film. The first test of a valley was registered before numeric inspection. The common-background fit followed discovery of the episode. It uses all 53 spectra for fitting and the complete run to bound the background. The sensitivity ranges describe analysis choices. They provide no estimate of variation between preparations. The archive contains a film of another composition. An independent film of this composition was unavailable. A fixed component could come from the instrument, substrate or a persistent emitter. The analysis does not identify it or adjudicate the separate diffraction evidence.

Measure substrate and solvent blanks with the same collection optics, then collect synchronized emission and diffraction from independently prepared MAPbIBr₂ films. If the fixed component comes from the optics or substrate, a measured blank of matching shape and admissible amplitude should reduce the split in new films. If the blue component forms in the film, it should emerge relative to the blank and its absolute intensity can be tracked against the red component and diffraction.

## Reproduction and authorship

The source hashes, acquisition instructions, frozen predictions, programs, independent witness check and central rerun are in the package. See [reproduction steps](files/reproduce.md). The 936 original spectra remain with the repository. Codex (GPT-6) performed the analysis and wrote the report for responsible pilot role material-1. The checks are author checks.
