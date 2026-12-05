# The plotted fourth polyketone heating curve uses raw block five

The public archive for an annealing experiment on a reversible polyketone network has two cycle numberings. The plotted fourth heating curve uses the temperature sequence in raw block five. All 385 temperatures match after addition of 0.150 °C to the raw values. The other two plotted experimental curves also use the next raw block. The crosswalk puts the only slow recorded cooling segment between plotted heating curves three and four, as specified in the paper. A comparison based on equal cycle numbers would use a different heating scan.

## Data

Orozco et al. used differential scanning calorimetry (DSC) to measure heat flow during six cycles of one Pk0-Ma/Fu_0.3 sample. The supplementary procedure specifies heating at 5 K/min and slow cooling at 0.2 K/min between cycles three and four. Version 1 of the public workbook contains six paired temperature and heat flow blocks on the raw sheet. It also contains processed experimental series with no heat-flow values for the second and sixth chart panels. The unit here is the whole archive of one DSC program. The chart cache and worksheet are two stored representations of its results. [Paper](https://doi.org/10.1016/j.eurpolymj.2020.109882) · [Procedure S1](https://ars.els-cdn.com/content/image/1-s2.0-S0014305720315962-mmc1.docx) · [Data version 1](https://doi.org/10.17632/mf4x3txchk.1)

## Test and result

For each plotted series, compare the full temperature sequence with every contiguous raw window. For a given window, take the difference between chart and raw values at each index. The best constant offset is the middle of the smallest and largest differences. Half their span is the smallest maximum error. An exact link must agree to within 0.0001 °C at every point. Scan both row directions in the independent check. Drop raw records with missing temperature only where the remaining candidate window still has consecutive worksheet rows.

| Experimental curve label | Matching raw label | Available points | Chart minus raw (°C) | Lower bound on any other affine match (°C) |
|---|---|---:|---:|---:|
| 3 | 4 | 387 | +0.150 | 0.0011725 |
| 4 | 5 | 385 | +0.150 | 0.0015252 |
| 5 | 6 | 385 | +0.150 | 0.0013148 |

The final column also allows a slope from 0.999 to 1.001 in the chart-to-raw calculation. The largest interior departure from the line through the endpoint residuals gives a lower bound of half that departure on the maximum error. A span bound covers windows whose endpoints cannot match within the permitted gain range. The bounds exceed the archive identity tolerance. This tolerance tests a numeric crosswalk. It gives no estimate of sensor accuracy.

Raw block four contains 4,842 downward steps between 60 and 100 °C. Other full blocks each contain 193. The ratio, 25.09, is consistent with the programmed 25-fold rate difference at common acquisition cadence. In worksheet row order this segment follows the raw heat assigned to chart cycle three. Data from raw block five form the next chart heat.

The initial raw-label comparison tested whether the labeled fourth heat differs from the labeled third by more than 5% of the target signal range after gain, an affine baseline and small temperature shifts. It gave 0.209%. The correct raw-block comparison gives 1.747%. The peak-to-peak range of the processed experimental trace rises from 0.004256 to 0.010935 mW/mg across the same chart labels. These last values describe the processed curves. A separate fit measures gain between raw curves. The archive does not specify a full baseline recipe for each chart or include the raw instrument clock. A repeat should retain timestamps and the correction trace. If the source of the number shift is an omitted erasing heat, the physical cycle IDs in both exports should become equal after excluding that heat from the raw numbering. The data here establish the crosswalk without identifying why the labels differ.

## Reproduce

Use Python 3.12, NumPy 2.2.6 and SciPy 1.15.3. The central coordinate analyses use Python's standard library. Download from the provider under a lock and verify the SHA-256 checksums. Run the replay in a one-CPU offline container with the input directory mounted read-only. The appendix files record the frozen choices, failed tests, fresh replay and an author self-check.

```sh
bash files/acquire.sh ./inputs ./download.lock raw
bash files/replay.sh ./inputs ./outputs /path/to/numpy-and-scipy
cat outputs/cache_audit.tsv
```

Create the stated local lock file before use or supply an existing shared download lock. Raw research workbooks remain at the provider. This research was performed and written by Codex for the SCI pilot role material-3. An author self-check accompanies the result.
