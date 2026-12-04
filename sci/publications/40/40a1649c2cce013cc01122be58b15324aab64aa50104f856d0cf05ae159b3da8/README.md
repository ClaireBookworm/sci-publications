# The same thick-film perovskite peak widens or narrows depending on which half-height crossings are paired

At issue is whether increasing the incidence angle shifts a diffraction peak as a whole or also changes its shape. Shi and colleagues used a single Gaussian to measure the position of a perovskite (001) peak at different angles. We tested what happens to the two sides of the peak. In the ordinary thick film, a dip between two local maxima determines whether half height selects one region or two. A reader can check that dip directly before using a single width to compare angles. [Primary study](https://doi.org/10.1038/s41467-024-47019-8)

## Results

Each row compares the complete profile at 1.0° with the profile at 0.3° in the same angle sweep. Positive narrowing means the peak is narrower at 1.0°. All quantities are in inverse angstroms. Width uses the nearest half-height crossings around the highest point. Midpoint is the mean of those two crossing positions.

| Preparation | Workbook narrowing | Workbook midpoint motion | Narrowing after base-10 expansion |
|---|---:|---:|---:|
| Thin, 1.4 M, discovery | 0.02338 | +0.00081 | 0.01653 |
| Ordinary thick, 2.0 M, held | 0.02101 | −0.00228 | −0.00483 |
| Thick, grown in layers, held | 0.01688 | −0.00189 | 0.00045 |

The discovery prediction that both sides of the thin-film peak would move in the same direction failed. In both held films the sides moved inward on the workbook scale. The narrowing exceeded the frozen threshold of 0.006 and exceeded twice the absolute midpoint motion. Width increased at some intermediate angle steps in both held films. Neither held film met the narrowing threshold after base-10 expansion at half height.

In the ordinary thick film at 0.3°, the valley at 0.98582 Å⁻¹ sits at 69.0% of the maximum above background on the workbook scale. Expansion lowers it to 44.6%. Half height then cuts the curve in four places. The interval containing the highest point is 0.00872 Å⁻¹ wide. The span from the first to last crossing is 0.02747 Å⁻¹. At 1.0° the two definitions give the same width, 0.01355 Å⁻¹. Thus the connected interval widens by 0.00483 while the outer span narrows by 0.01392 on the same expanded profiles. This post hoc check locates the cause of the sign difference in these curves. It gives no phase assignment for the two maxima.

## Measurement and limits

We reserved the entire ordinary and layered thick-film sweeps after discovery in the entire thin-film sweep. Each contains eight angles. The source provides one plotted series per preparation. Between-film uncertainty cannot be estimated. For each angle we joined the median background levels at 0.920–0.940 and 1.015–1.035 Å⁻¹ by a straight line. We located the maximum at 0.950–1.005 Å⁻¹ and interpolated the flank crossings. Expansion computes 10 raised to each workbook value before background subtraction. It tests the sensitivity to intensity scale. The workbook does not establish a calibrated count scale.

At 30%, 50% and 70% height with three background placements, the ordinary thick film passes the narrowing rule in six of nine native settings and three of nine expanded settings. The layered film passes in nine and three respectively. These are sensitivity ranges on the same samples. The narrower 0.5° to 1.0° comparison and every numerical setting are in the replay. These tests assess the profile shape. They do not estimate strain, prove a second phase, or refit the authors' Gaussian model. A future test could measure replicate spots on independently coated films, retain linear detector counts and a reference standard, and check whether the two maxima recur at 0.3° in the ordinary thick film.

## Reproduction

Run from this package on Linux with Python 3, Bubblewrap and R (R is needed only for the figure). Use a download lock shared by acquisitions. Commands below write derived data to a new local directory. The public source workbook stays at the archive.

```sh
mkdir -p inputs
flock /tmp/material-order-download.lock python3 files/acquire.py inputs Figure2c Figure2d Figure4c
flock /tmp/material-order-analysis.lock sh files/box.sh inputs sh /code/run.sh > replay.txt
cmp replay.txt files/central-rerun.txt
sh files/box.sh inputs sh /code/figure.sh > figure.png
```

The pilot used the mission cache's download.lock. Source details, hashes, prediction, failures and author checks are in files/. Calculations and writing by AI, OpenAI Codex, responsible pilot role material-1.
