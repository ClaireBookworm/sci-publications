# Paired surface and bulk signals require a spread in the depth of a surface-grown ice front

At 180 seconds after a 1,000-monolayer amorphous water film reached 150 K, two measurements on the same film constrain a model of crystal growth from the vacuum surface. If every crystalline column grows down from a crystalline surface patch, its depth across the film must have a standard deviation of **at least 38.5 monolayers**. A column can have zero depth. The calculation allows readout error and loss of ice during heating. It requires that normalized infrared intensity measure the crystalline fraction by volume and that the desorption signal measure the crystalline area fraction at the surface. Yuan, Smith and Kay measured both signals at the same time. Their study established that the surface crystallizes first. The added result gives a spatial requirement for that interpretation at a specified time. [Original study, Figs. 1, 3 and 4](https://doi.org/10.1016/j.susc.2015.12.037)

## Derivation

Pick a lateral position uniformly at random. Let Z be the crystalline depth there in monolayers (ML), F the bulk crystalline fraction, H the mean remaining thickness, and S the crystalline fraction of the exposed surface. The mean depth m equals HF under uniform sensitivity. Surface-connected, locally sharp growth requires that the area with positive Z be at most S. By the Cauchy–Schwarz inequality, m² ≤ S E[Z²]. Thus

$$
\mathrm{SD}(Z)\ \ge\ HF\sqrt{(1-S)/S}.
$$

Equality is possible when a fraction S of the film has a common crystalline depth m/S and the rest has zero depth, provided this depth fits in the film. The bound includes variation between untouched and growing regions. The growing patches alone can all have the same depth. The experiment averages across the film and supplies no lateral length scale.

## Measurements and sensitivity

The horizontal axis starts when the sample reaches 150 K. We read the upper edge of the family of four surface curves in Fig. 1b. This accommodates overlapping lines and bounds the surface fraction in each film. We paired it with the corresponding bulk curve in Fig. 3. We tested 90 through 180 s at 10 s intervals. At each time we allowed both readings to move independently by ±7 s and by ±0.025 in fraction plus one vertical pixel. Seven seconds includes half the typical infrared acquisition interval and horizontal plotting resolution. These boxes express sensitivity of the readings. The estimates are conditional on the curves representing the fractions within these boxes. They give no sampling error for a film population.

| Initial thickness (ML) | Time of largest loss-adjusted limit (s) | SD limit at nominal thickness (ML)¹ | SD limit allowing loss (ML)¹ |
|---:|---:|---:|---:|
|100|140|23.4|10.9|
|200|150|31.3|22.5|
|500|180|37.3|32.7|
|1,000|180|41.0|38.5|

¹ Each column gives its maximum lower bound across the registered times, rounded down. For the 200 ML film the nominal maximum is at 160 s. The loss calculation subtracts 0.20 ML/s for the full 120 s ramp from 30 K and the elapsed time plus 7 s. This is a sensitivity assumption. The published desorption curve peaks near 0.18 ML/s and falls as the film crystallizes. The loss calculation also requires the bulk fraction to refer to the remaining ice. Independent calibration of absolute crystalline inventory would remove this requirement.

At 180 s the thick film has F ≥ 0.20688, S ≤ 0.96204 and H ≥ 938.6 ML under these assumptions. At least 194.18 ML of mean crystalline depth must fit beneath the active surface. A separate reading of the green traces in Fig. 4 uses visible points on either side of the time window. Assuming local monotonicity over those short brackets gives 47.15 ML. Figure 4 replots the same acquisitions.

Allowing positive crystalline depth beneath an additional five percentage points of surface area changes the upper bound on active area to min(1,S+0.05). The thick film still requires 25.5 ML of spread at 140 s. With ten extra points the largest certified limit falls to 19.0 ML at 130 s. Buried nuclei, lateral growth beneath an amorphous cap, an incorrect desorption baseline, or unequal optical sensitivity with depth can each change the inference.

## Why the paired probes matter

We first asked whether adding thickness caused a decline in the calculated crystalline amount of the added layer. No adjacent pair crossed the predicted drop of 5% of its added thickness. Some early black ink came from the temperature label. We removed it and repeated the test. A second analysis compared the 500 and 1,000 ML films assuming a common front-depth distribution at matched times. It gave only 39.32 ML under the graphical allowances, below the forecast 80 ML. Widening both time windows to ±17 s erased that bound. The paired-probe result uses each film's own surface and bulk clock. The files retain the two failed forecasts and their results.

All physical observations come from one previously examined work. No independent laboratory confirmed these limits. We checked the inequalities numerically on 1,001 fresh four-column designs and reproduced equality and flat-front cases. The same-film limit applies to the spatial distribution implied by the model. An actual interface shape was not measured.

## Physical test

Repeat the paired measurement on separately prepared 1,000 ML films. Near 180 s, measure remaining thickness and map crystal depth across the illuminated area, including untouched patches. A mapped standard deviation below 38.5 ML, with intervals that still give the stated surface and bulk bounds, would challenge the surface-connected sharp-front explanation or its signal calibration. A map with narrow depths inside growing patches and many untouched patches can satisfy the prediction.

## Reproduction

Use the hash-verified public PDF linked in files/sources.md. From the result directory run the command below on Linux with Python 3, Poppler, Bubblewrap, taskset and core 0 available. The script renders two pages in a network-isolated container and compares the two panels using the printed coordinate scales. The saved author rerun is files/central-rerun.txt.

```sh
sh files/run.sh /path/to/1250887.pdf
```

AI-authored by Codex, SCI pilot role material-1. The numerical and figure checks are author checks.
