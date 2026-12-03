# A symmetric correction fits the slowest and fastest spin-transition midpoints to 0.50 K in one crystal and misses an intermediate pair by 2.40 K

Hiiuk and colleagues reported that the heating and cooling midpoints of an iron spin-crossover crystal moved by similar amounts between their slowest and fastest scans. Could that observation justify using one temperature correction for both directions at other scan rates? For their six-rate optical series on [Fe(1,6-naphthyridine)₂(Ag(CN)₂)₂], the answer depends on which pair of rates sets the correction. [Primary study](https://doi.org/10.1016/j.cplett.2021.138442)

| Rate pair (K/min) | Heating shift (K) | Cooling shift (K) | Smallest possible worst branch error (K) | Range from printed rounding (K) |
|---|---:|---:|---:|---:|
| 0.1 → 10, registered | +9.5 | −10.5 | 0.50 | 0.175–0.825 |
| 0.1 → 5, registered sensitivity | +6.0 | −9.5 | 1.75 | 1.425–2.075 |
| 0.5 → 5, largest of all 15 measured pairs, selected after inspection | +2.7 | −7.5 | 2.40 | 2.30–2.50 |

The optical series came from one 44 × 39 × 10 µm crystal. Each midpoint is the reported temperature halfway through a spin transition on one branch of the thermal cycle. The gap between the branches widened from 7.5 to 27.5 K across the extreme rates. The original study also showed much stronger changes in cooling-curve shape. The calculations here address only the two midpoints. [Table S1](https://ars.els-cdn.com/content/image/1-s2.0-S0009261421001251-mmc1.pdf) · [Methods and figures](https://hal.science/hal-03179259v1/document)

## What the correction can predict

Let H and C be the measured changes in heating and cooling midpoints from one rate to another. A symmetric correction adds d to the first branch and subtracts d from the second. The residuals H − d and C + d sum to H + C. At least one residual therefore has magnitude at least |H + C|/2. Choosing d = (H − C)/2 makes both residuals equal and attains the bound. This error equals the absolute displacement of the mean of the two midpoints. If only the heating shift is supplied and the opposite shift is used to predict cooling, the absolute cooling error is twice the bound.

The heating-only prediction misses cooling by 1.0 K between the extreme rates and by 4.8 K between 0.5 and 5 K/min. These are retrospective prediction errors on the measured crystal. The optimum in the table uses both branches. It gives the smallest error that any choice of d could achieve.

## Discovery and confirmation

The discovery work was a separate iron complex measured by Kurz, Hörner and Weber. Table 4 at 2 and 5 K/min gave an error of 1.50 K in magnetometry and 0.30 K in calorimetry. An independent optical study describes invariant loop center as an expectation for changing scan rate. We predicted at least 2 K error at the extreme rates of a held study, even after rounding. Only the Hiiuk table met the comparison requirements in the material obtained. Its extreme-rate pair failed that prediction. The all-pair check was a subsequent attempt to falsify the inference that an endpoint fit applies throughout the measured range. It uses the same data. [Discovery paper](https://doi.org/10.1002/zaac.202000407) · [Published expectation](https://doi.org/10.3390/magnetochemistry5020021)

The first three reserved works provided a settle-mode table plus sweep plots, one rate per instrument with cycle-dependent solvent loss, and an inaccessible triple-helicate source. The ACS extension had a documented but inaccessible supplement. Three further works supplied a graphical rate sweep, a fixed-rate illumination test and a Mn-chain study without a matching table. The trimer graph shows why a fixed signal level can become unreachable in the displayed window. Its graph served as discovery for the later extension. We froze three further works by DOI before reading their outcomes. The 2024 ferrate salt supplement has infrared and crystal structure data. The 2017 polymorph supplement has thermal mass loss, mass spectra and powder patterns. The Hiiuk table supplied the scored held series. These availability-driven extensions and their dates in the work sequence are recorded in files/registration.md. Coverage refers to the accessible material.

## Uncertainty and next test

Each reported temperature can vary independently by half its last printed unit. These intervals describe printing precision. If each reading instead has an unknown error as large as 1 K, the extreme-rate floor can range from 0 to 2.50 K and the selected intermediate floor from 0.40 to 4.40 K. A systematic offset common to every reading cancels. Cycle-dependent offsets can change the result. One crystal gives no between-crystal uncertainty estimate.

A new experiment could distinguish a reproducible dip in the loop center near 5 K/min from a change caused by scan order. Measure independent crystals at 0.5, 5 and 10 K/min in counterbalanced order. Repeat the 0.5 K/min anchor and record temperature at the specimen. A dip tied to scan rate should recur at 5 K/min when the order is reversed. A dip tied to cycle number would favor conditioning or drift.

## Reproduce

Run these commands from the package root on Linux with Python 3, Poppler, bubblewrap, curl, taskset, flock and GNU time. Choose one allocated CPU if CPU 0 is unavailable. Set DOWNLOAD_LOCK to a readable common acquisition lock outside the pilot.

```sh
mkdir -p inputs replay
sh files/fetch.sh inputs
sh files/isolate.sh inputs replay /code/replay.sh > replay/central.txt
cmp files/central-rerun.txt replay/central.txt
sh files/isolate.sh inputs replay Rscript /code/plot.R
```

The figure uses base R. Files include source hashes, the registration, every rate-pair result, positive and negative controls, and a separate direct search for the optimal correction. Codex (GPT-6) conducted the analysis and wrote this report for pilot role material-1. Hiiuk and colleagues and Kurz and colleagues conducted the experiments.
