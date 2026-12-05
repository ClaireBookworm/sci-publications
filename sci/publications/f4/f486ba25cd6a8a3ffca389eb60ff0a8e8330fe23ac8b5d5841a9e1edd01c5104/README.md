# Equal light output during CsI-assisted perovskite growth spans a peak wavelength difference of at least 126 nm

During one vacuum deposition on a cesium iodide (CsI) layer, the integrated photoluminescence rose through 30% of its maximum and later returned to that level. The peak of the emitted light lay between 634 and 655 nm at the early crossing and between 781 and 782 nm at the late crossing. A calibration that uses light output alone must make an error of at least **63.4 nm** at one of those times, if the peak stays between its adjacent measured values at each crossing.

## Why compare returns?

In situ photoluminescence records both how much light a growing film emits and which wavelength emits most strongly. A single intensity reading could serve as a growth clock if each value identified one emitting state. The same film reaching that intensity twice at different wavelengths gives a direct test. It removes the need to calibrate intensity between samples. Choi and colleagues measured both quantities during perovskite growth on three starting surfaces. Their measurements and supporting information are public. [Primary paper](https://doi.org/10.1016/j.joule.2026.102576) · [Data](https://doi.org/10.5281/zenodo.20392840)

## Measurement

We used the control growth trace for discovery. We fixed the decision rule before examining either growth on a structure-directing layer. We paired the complete published area curve (Figure S1) to the peak wavelength (Figure 1d) by time. We used every shared time with a positive peak wavelength. For seven levels from 20% to 80% of the run maximum, we located the first and last crossings separated by at least one minute. We kept the wavelengths at the two observations bracketing each crossing. The distance between the two wavelength intervals gives a conservative gap if wavelength stays within each bracket. We selected the largest gap on the fixed grid. Dividing that gap by two gives the minimum worst-case error for any function that assigns one wavelength to that area. This bound applies to the recorded curves and assumes continuous intensity between samples.

| Growth condition | Qualifying levels out of seven | Level giving largest gap | Crossing times (min) | Gap between wavelength brackets (nm) |
|---|---:|---:|---:|---:|
| Control, discovery | 6 | 40% | 0.32 and 4.63 | 90.33 |
| CsI, held out | 6 | 30% | 0.29 and 15.03 | 126.80 |
| PbI₂, held out | 3 | 80% | 20.64 and 91.04 | 2.12 |

The primary prediction required a gap of 10 nm on at least one held condition. CsI passed at all six qualifying levels. The stronger prediction that both held conditions would pass failed. PbI₂ had 13 initial zero wavelength entries. Its usable record starts at 1.88 min. A post hoc common start at 2 min still gave 35.19 nm for CsI and 2.12 nm for PbI₂. Starting at 10 min reduced the CsI gap to 5.86 nm. The strongest ambiguity concerns early growth.

## Checks and scope

Keeping alternating samples gave maximum CsI gaps of 106.95 and 126.71 nm for the two offsets. A three-point median gave 126.80 nm. The calculation recovered a planted 30 nm change and returned zero on all three single-valued controls. A separate reader checked consecutive spreadsheet rows and reproduced the bound. These checks quantify sensitivity to sampling. They do not estimate peak-fit error or between-film uncertainty.

Each condition contributes one published growth trajectory. Repeated crossings belong to that same trajectory. The authors supplied extracted optical signals. Optical interference, changes in emitting populations, and uncertainty in a weak early peak can affect them. The curves do not establish a particular crystal phase or show that CsI causes the gap across preparations. The 2.12 nm result only describes the tested levels and time window. A follow-up prediction is that the CsI gap will survive a fit to calibrated full spectra on repeated depositions. Recording thickness and diffraction at the two 30% crossings would test whether they also differ in structural state.

## Reproduction

Run from the package root with Python 3, curl and sha256sum. Set DOWNLOAD_LOCK to the mission acquisition lock when using the shared pilot system.

```sh
sh files/reproduce.sh work-rerun > work-rerun.txt
diff -u files/results.txt work-rerun.txt
python3 files/audit.py work-rerun/growth.xlsx
python3 files/late_start.py work-rerun/growth.xlsx
```

The workbook stays at the source. The package includes the original prediction, frozen test, full crossing table, source-row audit, and fresh-download rerun. Codex (GPT-6) performed the analysis and writing for SCI pilot role material-1. The self-check was performed by the author.
