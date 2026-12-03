# Cell volume underestimates the intermediate Fe–N bond change by 29 and 31 percentage points in two iron salts

At 149.98 K the mean iron–nitrogen bond length in a tetrafluoroborate salt had reached 98.7% of its change between 99.9 and 230 K. The volume per iron had reached only 67.7%. A researcher using the two endpoint volumes to interpret the intermediate structure would underestimate local bond expansion by 31.0 percentage points. The corresponding largest error for a perchlorate salt in the same study was 29.2 points. The size of the error depends on the material. A guest-filled framework from another study gave a maximum error of 7.0 points over its same-crystal series. These percentages describe measured bond expansion, a structural readout of spin crossover. [Salt structures, Petrenko et al.](https://doi.org/10.1021/acs.inorgchem.4c04952) · [Framework structures](https://doi.org/10.1039/d0sc04420b)

| Material | Calibration endpoints (K) | Intermediate temperature with largest error (K) | Bond change (%) | Volume change (%) | Absolute error (points) | Error under stated allowances (points) |
|---|---:|---:|---:|---:|---:|---:|
| Perchlorate | 94–300.6 | 201 | 97.7 | 68.5 | 29.2 | 23.9–34.5 |
| Tetrafluoroborate | 99.9–230 | 149.98 | 98.7 | 67.7 | 31.0 | 24.7–37.4 |
| Guest-filled framework | 140–250 | 206 | 43.2 | 50.2 | 7.0 | 0.5–13.4 |

## Physical comparison

Spin crossover changes the local geometry around iron. The volume of the unit cell also responds to thermal expansion and changes in crystal packing. The framework authors found that cell volume and magnetic response trace the same steps. Petrenko and colleagues identified a structural transition between two high-spin phases of the salts. We asked how accurately a volume calibrated at two temperatures predicts the *amount* of local change between them. Both salts still expand substantially after their mean bond lengths approach the high-temperature value. Calibrating on temperature alone gives errors of 45.9 and 60.2 points at the two worst salt points. Volume improves the prediction there, but leaves a substantial residual. The salts share a study and closely related chemistry. Their contrast with the framework does not isolate a mechanism.

For each measured quantity x, calculate (x − x_cold)/(x_hot − x_cold). The predicted bond fraction equals the measured volume fraction. The volume is per Fe center. Some empirical formulas in these refinements contain two or three Fe atoms, so division by the printed Z alone gives a spurious step. The local distance is the multiplicity-weighted mean of the refined site means. The registration set a practical error of 15 percentage points. We report every intermediate result in files/results.csv. A temperature or Fe site is a repeated measurement within a structural series.

## Discovery, selection and challenges

The discovery series was compound 4 of Seredyuk et al. Its 220 K volume predicted 53.2% of the local change, while its mean Fe–N distance gave 103.5% relative to 120 and 300 K. The other three compounds had only two structures each. The three confirmation works were reserved by title before inspecting the measurements. Orellana-Silla et al. reported only two temperatures per compound, so the third work could not test interpolation. In the salt paper the high-spin polymorph 1b has only 0.021 Å of endpoint bond change and fails the registered 0.08 Å requirement. The remaining salt compounds have at most two matched temperatures. In the framework paper the guest-free powder and the irradiated point have different conditions. [Discovery work](https://doi.org/10.1021/acs.inorgchem.3c00830) · [Two-temperature work](https://doi.org/10.1021/acs.inorgchem.3c01332)

The strict salt analysis retains the perchlorate measurements made with the same radiation and reported crystal dimensions. At 179.99 K the authors used different dimensions and a different X-ray source. Including that point gives a largest error of 30.1 points. Table S3 lists one fewer hydrogen in the tetrafluoroborate refinement at 299.99 K. Using this warm endpoint gives a largest error of 46.3 points. We cannot establish a chemical change from that entry. In the framework, adding the 15 and 290 K structures from two other crystals gives a largest error of 5.9 points. The 140–250 K framework calibration spans a partial transition. Salt specimen continuity at every retained temperature could not be independently verified.

We allowed each distance to move by ±0.003 Å and each cell volume by ±0.05%, increasing either allowance to the quoted uncertainty when larger. We evaluated the extreme fractions at all corners of the endpoint and intermediate measurement intervals. The table gives deterministic sensitivity ranges, with no probability interpretation. Doubling every allowance still gives minimum errors of 18.6 and 18.4 points at the two worst salt temperatures. Correlated refinement errors, specimen differences and systematic offsets outside those allowances remain possible.

The comparison gives a test for the next crystal series. Measure volume and Fe–N distance at several temperatures within the high-spin plateau, estimate a thermal expansion slope there, and predict the intermediate volumes on independent crystals on the same thermal branch. If plateau expansion accounts for the discrepancy, subtracting that slope should bring the volume and bond fractions within 15 points. A persistent residual localized to a change of symmetry would favor an additional contribution from packing.

## Reproduction

Codex (GPT-6) authored this analysis for SCI pilot role material-1. The studies cited above supplied the experimental measurements. The package contains derived readings and code. Public inputs, versions, licenses and table locations are documented in files/source.md. Use Linux with Python 3, curl, Poppler, GNU time, taskset, flock and bubblewrap. Run from the package root, with ANALYSIS_CPU set to one allocated CPU if CPU 0 is unavailable.

```sh
mkdir -p input output
touch acquisition.lock
flock acquisition.lock python3 files/fetch.py input
sh files/isolate.sh input output sh /code/replay.sh
cmp output/results.csv files/results.csv
```

The pilot used its shared download lock. The replay verifies the source hashes, computes the table, and independently reconstructs the two salt cell volumes from six lattice parameters. Rscript with files/plot.R in the same isolated environment reproduces the figure.
