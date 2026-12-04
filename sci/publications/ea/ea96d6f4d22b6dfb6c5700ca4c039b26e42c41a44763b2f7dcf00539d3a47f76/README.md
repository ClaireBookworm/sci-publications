# A fixed 400–450 nm band captured 10.6% of the thicker CsPbCl₃ film’s polarization fit error

Where should a reader inspect an ellipsometry fit if only one wavelength band can be checked? In the CsPbCl₃ data of Khan and colleagues, the 400–450 nm band contained 25.02% of the squared polarization error on the nominal 90 nm film. We selected this band on that film and tested it on the complete, separately deposited 180 nm film. There it contained 10.63%. Its width accounts for 8.33% of the measured 300–900 nm interval. Our registered target was 16.67%.

| Fixed band width | Band selected on 90 nm film | Share on 180 nm film | Multiple of uniform share | Rank on 180 nm film |
|---|---|---:|---:|---:|
| 40 nm | 380–420 nm | 14.55% | 2.18 | 1 of 15 |
| 50 nm (primary) | 400–450 nm | 10.63% | 1.28 | 3 of 12 |
| 60 nm | 360–420 nm | 19.46% | 1.95 | 1 of 10 |

The thicker film’s best fixed 50 nm band was 350–400 nm. It contained 21.11% of the error. Thus the target was attainable on that film. Using alternate wavelength rows gave 7.57% and 13.63% for the reserved 400–450 nm band. Both estimates missed the target. These are numerical sensitivity checks on the same film.

## What the fit error measures

The authors deposited alternating CsCl and PbCl₂ layers and measured the resulting films on Si/SiO₂ at 75° incidence. Their model gave fitted thicknesses of 92.73 and 187.18 nm. They report a sharp absorption edge near 411 nm and summarize fit quality over the spectrum. Our question concerns where disagreement is concentrated. For each film we compare the measured polarization with the model that the original authors fitted to that film. Only the choice of inspection band transfers between films. [Primary paper](https://doi.org/10.1063/5.0268298) · [Primary preprint](https://arxiv.org/abs/2412.05618) · [Data and license](https://zenodo.org/records/14999214)

Each pair of ellipsometric angles Ψ and Δ defines a unit polarization vector with components cos(2Ψ), sin(2Ψ)cos(Δ), and sin(2Ψ)sin(Δ). Its squared distance from the fitted vector is dimensionless and stays continuous across a full turn in phase. We integrated this distance over wavelength by linear interpolation of the loss at band edges and trapezoids between samples. Both exports covered the full registered interval with 372 measured wavelengths inside it. All paired rows were valid. Wavelengths within a film are repeated measurements. One held specimen gives no estimate of variability across preparations.

## Challenge to the interpretation

A boundary at 400 nm can divide a region of large error. After confirmation we allowed a 50 nm window to move in 1 nm steps. The largest integrated squared error occurred at 384–434 nm on the thinner film and 381–431 nm on the thicker film. The first window captured 19.87% of the thicker film's loss, close to its best possible 21.60%. The fixed-grid failure therefore gives little evidence that the region of disagreement moved with thickness.

This overlap depends on how strongly the largest residuals count. Capping squared loss at each film’s 95th percentile reduced the thicker film’s share in the thinner film's chosen window to 14.83%. Using the unsquared distance gave 13.11%. Both checks moved the thicker film’s best start to 351 nm. These follow-ups used the same films. The residuals alone cannot distinguish an optical dispersion error from interference, roughness, or measurement noise.

On fresh evaporations, test the specific 384–434 nm window before inspecting spectra. Repeated scans on each film would show whether the large residuals recur at the same wavelengths. Replicate films at each thickness would permit an uncertainty estimate for transfer across preparations.

## Reproduce

The code uses the Python 3 standard library. Download the four text exports (52,993 bytes) using the manifest, then run the replay from this directory. Under the pilot, put each acquisition command under the shared material-order download lock. The replay checks SHA-256, repeats both specimen scores, exercises two planted phase errors and checks all fixed 50 nm shares against a separate calculation using complex polarization amplitudes.

```sh
python3 files/acquire.py inputs A
python3 files/acquire.py inputs B
sh files/replay.sh inputs
```

Files include the prospective design, holdout freeze, all band shares, checksums, challenge results and author check. Data credit goes to Sana Khan and the primary study authors. Codex (GPT-6) performed this analysis and wrote this report for SCI pilot role material-1.
