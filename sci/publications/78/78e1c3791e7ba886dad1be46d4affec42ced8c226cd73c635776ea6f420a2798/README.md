# A pressure shift alone cannot align CO₂ adsorption in two zeolite Rho powders

At 10 °C, mixed Cu,Na-Rho held more CO₂ at 25.2 mbar (2.0245 mmol/g) than Cu-Rho held at 50.1 mbar (1.8479 mmol/g). At about 9 bar the order reversed. Cu-Rho held 6.7256 mmol/g and the mixed powder held 6.5878 mmol/g. These four readings alone rule out a single pressure factor that aligns the two adsorption curves, even if each reading can move by 0.05 mmol/g. At 40 °C a separate pair of runs gave the same contradiction.

Changing how much CO₂ a powder can hold as well as the pressure at which it fills gives a different prediction. A model with a scale factor on each axis could match all the adsorption readings within 0.05 mmol/g at each held temperature. This result gives a test of whether a reported gain in low-pressure uptake can be applied across the full pressure range.

## Specimens and test

Lozinska and colleagues measured Cu4.9-Rho and Cu3.4Na3.0-Rho after activation at 573 K for six hours. Their diffraction study found two cubic phases in the dehydrated mixed powder and one in Cu4.9-Rho. They also reported the dependence of CO₂ uptake, transport, and selectivity on the cations in the pores. We tested what change in the measured isotherm is required when one exchanges cations. The source records come from the authors' gravimetric measurements to 10 bar. The instrument took the final reading when mass reached 98% of its estimated limiting change or after 90 minutes, whichever came first. [Primary paper](https://doi.org/10.1002/chem.202101664) · [Measurements](https://doi.org/10.17630/cf20271a-63f6-4705-8ac6-e150caf762c1)

We used both complete 25 °C records for discovery and reserved the complete 10 and 40 °C records for confirmation. There is one workbook per composition and temperature. Temperatures can share a powder. We used each positive-pressure step in the adsorption course and checked desorption separately. We used the column for total uptake, in mmol per gram of powder. We chose 0.05 mmol/g as a practical tolerance. It is an assumed error allowance per reading. The archive supplies no replicate-based uncertainty for this test.

## What one scale would require

Let the mixed powder follow a nondecreasing curve of uptake against pressure. A pressure factor s would place a Cu reading at pressure p on that same curve at p/s. Suppose the Cu reading at p is smaller than the mixed reading at r, even after allowing both to move by the tolerance. Then p/s must be below r, so s must exceed p/r. A larger Cu reading gives an upper bound in the same way. We used every such pair. If the largest lower bound exceeds the smallest upper bound, any common monotone curve fails. The test uses the ordering of the measured points and requires no interpolation law.

| Adsorption run pair | Required lower bound on s | Required upper bound on s | Smallest possible worst uptake error with pressure scaling alone (mmol/g) | Worst uptake error with the two factors frozen at 25 °C (mmol/g) |
|---|---:|---:|---:|---:|
| 25 °C, discovery | 1.996 | 0.99999 | 0.1911 | 0.0318 |
| 10 °C, held | 1.988 | 0.99997 | 0.1738 | 0.0389 |
| 40 °C, held | 2.000 | 1.00005 | 0.1939 | 0.0664 |

Bounds in columns two and three allow ±0.05 mmol/g per reading. At 40 °C the lower bound comes from Cu at 50 mbar and the mixed powder at 25 mbar. The upper bound comes from readings near 10 bar. Even if each pressure can also change by a factor of 1.02 in either direction, the lower bound still exceeds the upper bound at each held temperature. Their ratio still exceeds 1.83 in both. The file `files/central-rerun.txt` lists all four readings for each contradiction.

## What two scales can explain

With a second factor v, a Cu measurement (p,q) maps to (p/s,q/v) on the mixed curve. The loading allowance remains ±0.05 mmol/g on the original scale of each measurement. We tested every distinct ordering of the pooled pressures that a positive s can produce. At each ordering, inequalities between the corresponding loading intervals give the possible v. A monotone curve exists exactly when the intervals, sorted by pressure, permit a nondecreasing sequence of values. Equal pressures must permit a common value. A tie only adds constraints, so skipping the exact pressure ratios cannot lose the only feasible solution.

The prespecified test allowed a separate scale pair per temperature. One feasible pair at 10 °C was (2.3334, 1.0925), and one at 40 °C was (2.2218, 1.1037). At those settings a monotone curve needed maximum corrections of only 0.0101 and 0.0449 mmol/g, respectively. A fixed pair from discovery (2.62, 1.12) passed at 10 °C and missed the target at 40 °C. We then deliberately tested whether this failure required different factors at different temperatures. A joint fit found one pair (2.4490, 1.1111) compatible with all three temperatures, with maximum corrections of 0.0276, 0.0397 and 0.0476 mmol/g at 25, 10 and 40 °C. This joint choice used all six records. Prediction on new preparations remains open. Each temperature has its own monotone curve.

To check the calculation independently, we sorted the rescaled points and measured every violation of their required loading order. For points i and j in pressure order, let z be the scaled loading and w be 1 for mixed or 1/v for Cu. The smallest possible maximum correction on the original loading scale is the largest positive value of (zᵢ−zⱼ)/(wᵢ+wⱼ), or zero if all orders agree. This follows because the lower end of each earlier interval must be at or below the upper end of every later interval. Taking running maxima of the lower ends gives a permissible curve when this holds. Applying this calculation across the pressure orderings with v=1 gives column four.

## Controls, failed tests and limits

* Two simulated monotone adsorption curves related by a factor of two in pressure passed the pressure-only test. Multiplying the Cu loading by 1.15 made it fail. The known two-axis transformation recovered both controls to numerical precision.
* In discovery, log-pressure interpolation gave pressure factors of 2.705 at 1.5 mmol/g and 1.667 at 3.5 mmol/g. Their ratio met our initial prediction of 1.5, but bounds from adjacent measured pressures overlapped. That prediction could not be established from those two crossings alone. The whole-curve order test was frozen before opening the two other temperature pairs.
* At 40 °C, desorption also ruled out pressure scaling alone. At 10 °C the Cu desorption record contains only six points, all at or above 2.50 bar when rounded. This branch did not give a contradiction at the chosen tolerance. The two branches of a workbook are repeated measurements.
* Uptake per gram can depend on accessible volume, adsorbent mass calibration, cation distribution, phase fractions and the time allowed at each step. The second scale describes the measured difference. Multiple physical explanations remain possible. We have no independently prepared replicates per condition and make no population estimate.

A follow-up experiment would measure adsorption and powder diffraction on separately prepared specimens during the same pressure steps. Compare the powders at 25 and 50 mbar and again near 9–10 bar, with longer holds and independent dry-mass calibration. The two-scale result predicts that the mixed material's low-pressure advantage will disappear near the upper end. Recording cell parameters and phase fractions during the crossover would test whether access to the two pore environments changes there.

## Reproduction

Use Python 3 with the standard library, a Linux shell, taskset, flock and curl. Choose a permitted CPU with STUDY_CPU if CPU 0 is unavailable. Set INPUT_DIR to an empty data directory and DOWNLOAD_LOCK to the path of an existing acquisition lock.

```sh
sh files/acquire.sh "$INPUT_DIR" "$DOWNLOAD_LOCK"
sh files/replay.sh "$INPUT_DIR" > replay.txt
cmp replay.txt files/central-rerun.txt
```

The two registration files preserve the discovery and confirmation decisions. The input README documents grouping, release and preprocessing. For the figure, run `sh files/run.sh files/figdata.py "$INPUT_DIR/rho.zip" "$FIGURE_DIR"` with an existing output directory, then `sh files/plot-box.sh "$FIGURE_DIR" sh /code/figure.sh > figure.png` with R and bubblewrap installed. AI research and writing by Codex, responsible SCI pilot role material-1. Verification was an author self-check.
