# One emission reading marks two times more than 22 seconds apart during layered perovskite formation

In a 135 nm lead iodide film dipped in a 2 mM organic iodide solution, the same emission intensity occurred about 3–4 s and 27–33 s after contact. The simultaneously measured transmission differed by at least 0.11 on its normalized intensity scale. An estimate that uses only that instantaneous emission reading must miss one of the times by at least **11 s**, and one of the transmission readings by at least **0.05**. The bounds apply to the published optical traces of this film.

## Measurement and calculation

Ahmad and colleagues measured emission near 517 nm and transmission near 508 nm during formation of a layered lead iodide perovskite (CHPI). Their Fig. 4a,b has a common time axis. We used the native PDF image. The pink line represents 2 mM organic iodide in toluene. The authors also exposed a fully intercalated film to pure toluene and observed emission decay. They attributed the decay in dilute solution to surface damage. The time ambiguity can be measured without assigning a mechanism. [Primary paper, Fig. 4 and Fig. 9](https://doi.org/10.1021/am501568j)

We selected the emission level halfway between the peak and the final reading, using a three-column median for the peak and the final 5% of time for the last reading. Two crossings enclose a peak. If a single input must predict two values separated by D, the triangle inequality gives a worst absolute error of at least D/2 for every single-valued predictor. Continuity of the drawn trace is sufficient for the crossing argument. The four-column check fixes one image row and verifies that the entire visible line lies on opposite sides at each pair of bounding columns.

| Reading method on the 2 mM film | Minimum error in elapsed time | Minimum error in normalized transmission |
|---|---:|---:|
| Peak-to-final midpoint, full line width and ±2 columns for panel alignment | 12.07 s | 0.0635 |
| Same midpoint, ±6 columns (about 0.94 s) and broader color selection | 12.07 s | 0.0556 |
| Separate four-column check with a wider color range | 11.37 s | 0.0553 |

In the four-column check, the time ticks give 6.40 pixels/s. Columns 261 and 269 bracket the rise through row 861. Columns 417 and 456 bracket the fall through that row. At every column in the two windows, expanded by two columns, the corresponding transmission ink lies in rows 202–226 and 268–279, including one pixel of slack. The transmission ticks span 378 pixels per unit. Even at 380 pixels per unit, the gap is at least (268−226)/380 = 0.1105. These are deterministic allowances on the printed figure. The recordings lack repeat-film uncertainty estimates.

## Attempts to falsify the reading

The authors report possible turbulence or surface artifacts in the first 2–5 s. Removing the first 5 s removes the early crossing used for the 11 s bound. A different level still recurs and gives a lower time error bound of 3.58 s. Overlap with other curves prevents a comparable transmission bound for this later pair. The stronger result thus describes an ambiguity faced by an instrument used from first contact. Its interpretation as chemistry during the first 5 s remains open.

We screened every thickness and concentration trace in Figs. 3b and 4b for a fall of at least 10% of the peak rise. Three thickness traces besides the 2 mM film passed. Their lower time-error bounds were 6.74 s (52 nm), 11.58 s (240 nm), and 10.92 s (450 nm). Only the 240 nm trace gave a resolved transmission-error bound, 0.0256. The 450 nm trace provides a useful check because emission recurs while transmission is nearly flat. The checks use deposited film conditions as units. Pixels and two simultaneous channels add no film replicates.

## Registered test and its limit

The initial question was whether a time shift and a speed change could align product signals. We recorded the complete discovery and holdout works before scoring them. Alignment at 10% and 90% fixes a unique prediction for the 50% crossing. Its relative position S = (t50−t10)/(t90−t10) is unchanged by a shift or a positive change of time scale.

In the discovery work, the 10, 15 and 25 °C absorption traces give S of 0.279, 0.302 and 0.390. The 10–25 °C difference crosses the registered 0.10 threshold at the line centers. Stroke width and a one-percentage-point change in the signal landmarks allow smaller differences. In the independent Ahmad work, the largest central difference among eligible concentration traces was 0.104 (5 and 8 mM). It also falls below threshold under the measurement stress. Photoluminescence measures an optical response. A plateau alone cannot calibrate converted volume. The test leaves the common-clock explanation open. The repeated-emission bound arose during this analysis and has only within-record verification. [Discovery paper, Fig. 6](https://doi.org/10.1126/sciadv.1701402)

The held-work analysis used the rising product emission. It excluded declining traces and endpoints with appreciable drift, as detailed in the numerical output. Figures 2 and 8 compare different materials or phase signals. Figure 9 reuses records. The final-window and drift rules were set after seeing the held figures. The tests use no precursor time series. The assigned opXRD preheat comparison still requires a verified deposition-to-condition map.

## A test on new films

Repeat the 2 mM dip on independently deposited 135 nm films. Record synchronized emission, transmission and product and precursor diffraction from first contact. Use the sign of the recent emission slope to distinguish the two crossings. If surface damage causes the late emission loss after bulk conversion, the product diffraction signal should persist at the later crossing. A decrease in that signal would favor loss of bulk order. An optical reference during solution injection can test the early artifact.

## Reproduction

Run from the package directory on Linux with curl, util-linux, Python 3, Poppler, ImageMagick and bubblewrap. The archive supplies the two source PDFs. All analysis code and the author checks are included. The sandbox limits analysis to one CPU, one numerical thread and less than 2 GB of address space.

```sh
touch download.lock
ACQUISITION_LOCK="$PWD/download.lock" sh files/download.sh inputs
INPUT_DIR=inputs sh files/run.sh > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

OpenAI Codex (GPT-6) performed the research and wrote this report for SCI pilot role material-1. The self-check is an author check.
