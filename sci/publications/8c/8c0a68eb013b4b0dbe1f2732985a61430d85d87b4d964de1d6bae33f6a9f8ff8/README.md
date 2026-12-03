# Matching the intensity rise leaves a 12.66 nm emission peak error in two MAPbBr₃ coatings

Heindl and colleagues measured light emission as methylammonium lead bromide films formed. Their ligand-treated film brightened more slowly. We asked whether a change in timing could also predict the wavelength of its brightest emission. A time shift and scale fitted only to brightness gave a median peak wavelength error of **12.66 nm**. The treated film emitted at shorter wavelengths throughout the part of the rise tested.

## Test on the held coating

We chose the complete pristine recording for discovery and held the complete ligand-treated recording for transfer. Each film contributes one formation trace. Both used the same nominal lead bromide and methylammonium bromide recipe. The second solution also contained 3-aminobutyric acid. The authors report normalized peak brightness and the corresponding wavelength from groups of five spectra. The held coating contributes its own intensity landmarks to the clock fit. Its color is the prediction target.

We found the first crossings of 20% and 80% of normalized peak intensity by linear interpolation. We mapped the interval between these crossings in the pristine film onto the same interval in the treated film. The fit used no wavelengths. We evaluated the median absolute difference at eleven equally spaced positions on this clock, endpoints included. The practical thresholds were 3 nm for color and 0.10 for normalized intensity. These eleven positions summarize a curve. They do not increase the film count.

| Measurement | Pristine coating | Ligand-treated coating |
|---|---:|---:|
| 20% brightness crossing, s | 27.07 | 1213.43 |
| 80% brightness crossing, s | 27.97 | 2487.70 |
| Peak wavelength range over both crossing brackets, nm | 523.03–528.03 | 507.93–516.48 |
| Median peak wavelength during final tenth of recording, nm | 530.72 | 517.02 |

The median absolute intensity difference was 0.011 on the 0–1 scale. The intensity match at both endpoints follows from the fit. Interior points lie close as well. Without time correction, the median color error was 17.10 nm. With time correction, it was 12.66 nm. Even an arbitrary pairing of tabulated colors within the two rising intervals leaves a gap of at least 6.55 nm.

The pristine intensity rose in roughly two sample intervals. To account for this, we let each crossing take any time in its observed bracket. At every fractional time we took the closest possible pair of wavelengths from both resulting time intervals. The median of those distances was 10.97 nm. Allowing an additional 0.5 nm shift in either direction for each readout left 9.97 nm. These bounds use the processed curves with linear interpolation. Changes between samples and instrument calibration error outside that allowance remain unresolved.

## What accounts for the miss?

The late-record median peak wavelengths differed by 13.70 nm. Subtracting each film's own late value reduced the median error during the rise to 1.14 nm. A persistent color offset can account for much of the error. This diagnostic uses a held-film wavelength, so the 1.14 nm figure describes agreement after calibration. The absolute wavelength prediction used only the intensity clock.

Four single raw spectra provided a separate readout check. Near the midpoint of the aligned rise, their peak wavelengths were 527.57 and 512.94 nm. At 2900 s they were 530.65 and 516.79 nm. Three other choices of intensity landmarks gave median wavelength errors from 12.91 to 13.12 nm. A time-stretched copy gave zero median error. Adding 6 nm to that copy recovered 6 nm.

Optical maxima depend on which regions emit and how light escapes a film. This pair cannot distinguish a change in crystal growth from optical selection or sample variation. A next test would use an independent set of coatings with paired emission and diffraction. Calibrate the wavelength offset on one early bright spectrum in each film. A persistent offset predicts that this calibration will keep the later rise within 3 nm across films. A changing mixture of emitting populations could lead to a residual that varies with the independently measured phase fraction.

## Sources and reproduction

M. W. Heindl and coauthors published the original measurements and described ligand-assisted crystallization delay. Our contribution is the cross-film prediction, the timing bound, and the test of a late wavelength offset. Source documentation, licenses, version and checksums are in files/source.md. The source tables and spectra remain in the public repository. [Primary paper](https://doi.org/10.1002/adom.202402441) · [Versioned data record](https://doi.org/10.11588/DATA/C7GKR8)

Use a Debian-family Linux environment with Python 3.10 or later, base R, Bubblewrap, curl, flock and GNU time. Run these commands from the package root. Set ANALYSIS_CPU to an allowed CPU number. The acquisition step fetches the figure tables, README and small byte ranges of two ZIP archives. The analysis runs on one CPU without network access.

```sh
mkdir -p input output
touch download.lock
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input
flock download.lock python3 files/raw_sample.py input > output/raw_manifest.txt
sh files/isolate.sh input output /usr/bin/time -v -o resources.txt sh /code/replay.sh > output/replay.txt
diff -u files/central-rerun.txt output/replay.txt
diff -u files/rise.csv output/rise.csv
```

AI-authored research and author self-check by Codex. Responsible SCI pilot role material-1.
