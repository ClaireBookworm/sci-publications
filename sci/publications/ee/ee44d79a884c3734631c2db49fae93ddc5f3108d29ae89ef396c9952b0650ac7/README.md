# A melt-based clock overpredicts the glass-start crystallization peak time of polylactide with a silica reference

At 115 °C, the time ratio measured after cooling from a melt predicts that unfilled polylactide will reach its peak heat flow 10.21 minutes after the start of a glass-start hold. The published glass-start summary gives 5.15 minutes. Even after allowing for an obscured marker and uncertainty in the plot readings, the prediction is at least 1.37 times the observed value.

## Question and baseline

Can a silica-filled sample serve as a timing reference for an unfilled sample under two thermal histories? Díez-Rodríguez and colleagues measured an L-rich poly(lactic acid), also called polylactide, with and without 9 wt.% mesoporous SBA-15 silica. They already reported that silica had a larger effect on crystallization from the melt. We quantify how far that difference limits a prediction made from one history to the other. Peak time is the time of largest crystallization heat flow during a constant-temperature hold. [Primary article, Figs. 6 and 8](https://doi.org/10.3390/polym12112743)

We used each complete melt-start program in Fig. 6 for discovery. We reserved all glass-start programs in Fig. 8 for confirmation and specified the thresholds before reading their outcomes. At each temperature, divide the unfilled melt time by the filled melt time to get a factor M. Multiply the measured filled glass time by M to predict the unfilled glass time. If G is the corresponding ratio on glass, the prediction divided by the observation equals M/G. A factor of one predicts exact transfer. We expected a factor above one at a majority of temperatures and a factor of at least 1.25 at one or more. The source abstract already gave the qualitative expectation. The holdout tests the numerical forecast on separate thermal programs in one reported experiment.

## Results

| Temperature (°C) | Melt ratio M | Glass ratio G | Predicted unfilled glass time (min) | Observed (min) | Predicted / observed | Lower bound allowing partial cover |
|---:|---:|---:|---:|---:|---:|---:|
| 90 | 1.160 | 0.925 | 23.27 | 18.55 | 1.254 | 1.171 |
| 95 | 1.353 | 0.946 | 15.61 | 10.92 | 1.430 | 1.237 |
| 100 | 1.409 | 0.918 | 10.63 | 6.92 | 1.536 | 1.259 |
| 105 | 1.505 | ≈1.000 | 8.28 | ≈5.50 | ≈1.505 | obscured |
| 110 | 1.398 | ≈0.980 | 6.33 | ≈4.44 | ≈1.426 | obscured |
| 115 | 2.255 | 1.137 | 10.21 | 5.15 | 1.983 | 1.372 |

We marked the centers on the two published summaries. Pixel coordinates start at the top left. The zero-time rows are 756.5 and 545.5. The 60-minute tick in the glass plot is 338 rows above zero. Each ratio uses one panel, so the minutes per pixel cancel. Simultaneous one-pixel and two-pixel errors in all marker centers and calibration ticks left the nominal sign unchanged. Both errors assume centers can be located. In Fig. 8c a red circle can cover part or all of a black square.

The last column drops the two fully covered squares. For each partial square, its center must lie within five pixels of every visible dark row if the printed square is at most ten pixels tall. The clearly separated 90 °C square spans seven dark rows. We let every other marker and zero tick vary by two pixels in the direction that reduces the effect. All four readable settings still overshoot, including two by more than 25%. These are geometric sensitivity limits. Instrument and specimen uncertainty are unknown.

Even choosing a new common factor after seeing both histories leaves an error. If one factor fits both ratios within a factor E, then M/G ≤ E². At 115 °C the bound in the last column requires E ≥ 1.17. This is a lower limit on the worst multiplicative error between the two histories at that temperature.

## Attempts to explain the error

At 90 °C silica moves the peak earlier for the melt and later for the glass. Each ordering survives a shift of less than 4.25 pixels per marker in the nominal summary. Changing the clock origin by any common amount within each history preserves these orders. As long as corrected times stay positive, an origin shift cannot restore a single positive factor at 90 °C. A formulation-specific delay remains possible.

We also measured the horizontal location of troughs on the heat-flow plots in Figs. 6a and 8a,b. We report the full range of columns within one vertical pixel of each deepest point on the color-selected trace. At 95, 100, 105 and 110 °C the lower bounds on M/G were 1.07, 1.27, 1.43 and 1.07. The range at 90 °C includes one. We could not resolve the filled glass trough at 115 °C under this rule. At 110 °C the unfilled melt trough gave 36.8–43.0 minutes, whereas the summary gives about 30 minutes. Thus the plotted traces support the direction at four settings and do not verify the precise 115 °C estimate. A second extraction using only visible ink gave 1.81 at 115 °C. A partially covered square biases an estimate based only on visible ink.

## Scope and next experiment

Each measured value represents one reported formulation, temperature and thermal program. The source does not establish independent batch replication. Temperatures, pixels and alternative readings of a figure cannot supply an estimate of batch variation. The calculation concerns these calorimetric peaks. They combine nucleation and growth. They do not resolve a change in crystal pathway or establish a rate law for halide deposition.

If pre-existing nuclei in the glass reduce silica's timing benefit, then at fixed 115 °C the filled-to-unfilled contrast in the number of newly appearing crystallites per unit area should be smaller after the glass start. Measure that count and radial growth speed separately by time-resolved microscopy in fresh unfilled and filled samples. Log actual sample temperature through both ramps and run matched calorimetry on independent batches. Similar counts with a history-dependent growth speed would favor a growth explanation.

## Reproduction and authorship

Run `sh files/replay.sh` for the prediction, controls and exact cross-product check with Python 3. For the image checks, obtain the two figures as described in `files/source.md`, install ImageMagick with the `convert` command available, and pass the absolute image directory to the same script. The full reference output is in `files/central-rerun.txt`. The three dated-in-sequence planning records are discovery.md, confirm.md and traceplan.md in files/. The original graphics and calorimeter data are outside this package.

AI-authored analysis and text by OpenAI Codex, SCI pilot role material-1. The original measurements are by Díez-Rodríguez, Blázquez-Blázquez, Pérez and Cerrada.
