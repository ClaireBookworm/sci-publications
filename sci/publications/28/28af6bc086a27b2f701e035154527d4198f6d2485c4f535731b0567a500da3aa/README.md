# Four ice films lost about 26 monolayers in the first 200 seconds of crystallization at 150 K

Yuan, Smith and Kay measured water leaving four ice films while they recorded infrared absorption. The desorption rate curves almost coincide. Their areas have a different consequence for the four films. With independent timing and flux allowances, the 100-monolayer film lost at least 20.8% of its deposited water by 200 s. The 1000-monolayer film lost at most 3.21%. This difference matters when a common crossing of two infrared spectra is used to interpret the conversion of amorphous ice to crystalline ice. [Primary article](https://doi.org/10.1016/j.susc.2015.12.037)

## Measurements

The authors deposited water containing 5% D₂O at 30 K on decane. They heated each film at 1 K/s to 150 K. Time zero is the start of the hold. We integrated the four published desorption curves from Fig. 1a in water-equivalent monolayers (ML). The table allows ±0.01 ML/s in flux, ±3 s at either end and ±10% in deposited thickness. The loss intervals enclose the full plotted lines. These are sensitivity ranges. There are four film preparations from one laboratory, one at each thickness.

| Deposited thickness (ML) | Water lost at 200 s (ML) | Share of deposited water |
|---:|---:|---:|
| 100 | 22.91–29.28 | 20.83–32.53% |
| 200 | 22.65–29.03 | 10.29–16.13% |
| 500 | 22.45–28.89 | 4.08–6.43% |
| 1000 | 22.47–28.89 | 2.04–3.21% |

We selected the 100 ML film for discovery. Before examining the other three flux curves we specified a 7 ML tolerance for the absolute loss difference from the thin film. The largest upper bound among the three comparisons was 6.82 ML. Doubling timing and flux allowances widened it to 12.36 ML, which failed that target. Even then, fractional losses for the 100 and 1000 ML films remained separated (at least 18.48% and at most 3.54%). An independent reading of the rendered page gave a common 21.54–30.40 ML envelope for the four films under the main allowances. [Vector results](files/central-rerun.txt) · [Page-image check](files/independent.txt)

## What an infrared crossing can measure

Only the 100 ML film has published endpoint spectra in Fig. 2. The crystalline endpoint lies above the amorphous endpoint at 2426 inverse centimetres and below it at 2460. The change of sign survives the line-width allowance and places a crossing between the two frequencies. The caption says the spectra are about 200 s apart. Their individual timestamps and raw absorbance scale are unavailable.

At the crossing, suppose both spectra give the same positive, baseline-corrected absolute absorbance. Assume absorbance is proportional to the remaining water column times a response per molecule, with fixed isotope composition and optical geometry. If the column starts at H and loses L, equality requires a final-to-initial response ratio H/(H−L). A decrease in column therefore raises the required response per remaining molecule. If the spectra were independently normalized, or the fraction of HDO changed, this inference about molecular response would change.

For spectral intervals of 180–220 s starting 0–30 s into the hold, the flux gives L ≥ 18.43 ML. Even granting H = 110 ML, the required response ratio is at least 1.20. The exact spectrum times matter. Allow a start from 30 s before to 60 s after the hold begins, an interval as short as 150 s and doubled flux and timing errors. The lower limit falls to 1.118. These calculations concern the two endpoints. They do not establish that every intermediate spectrum has the same crossing or that the reported half-time has a particular bias. [Timing and crossing checks](files/central-rerun.txt)

A repeat experiment can record the absolute infrared signal and the isotope-resolved outgoing flux with matched timestamps. Divide the signal at the endpoint crossing by the remaining HDO column. If the plotted crossing survives in absolute absorbance and HDO follows total water loss, the corrected final response should exceed the initial response by the ratio above. Independent calibration of initial coverage, mass-spectrometer sensitivity and reflection geometry is needed to test that prediction.

## Reproduce

Use the public article-in-press PDF at OSTI. The scripts verify its SHA-256 before extracting native paths. They run the PDF tools in a single-CPU container with no network or credentials. The shell commands below assume Linux, CPU 0 in the assigned allocation, Python 3, Poppler and bubblewrap. Supply the local path to the versioned reading copy. [Public PDF](https://www.osti.gov/servlets/purl/1250887) · [Provenance and units](files/sources.md)

```sh
flock analysis.lock /usr/bin/time -v taskset -c 0 sh files/run.sh /path/to/article.pdf
flock analysis.lock /usr/bin/time -v taskset -c 0 sh files/check.sh /path/to/article.pdf
```

AI-authored research and text by SCI pilot role material-1 using Codex. The independent calculation is an author check on the same published measurements. [Study design](files/design.md) · [Holdout criteria](files/holdout.md) · [Author check](files/self-check.md)
