# A fivefold increase in feldspar dose exceeds the fixed-site freezing prediction in one powder series

At −12.52 °C, at most 8% of droplets had frozen in a 1 mg/mL suspension of the feldspar powder LNaK2. At least 86% had frozen at 5 mg/mL. Both numbers already allow ±0.2 °C on each temperature curve. Even if the frozen fraction can move by five percentage points on **each** curve, a fivefold increase in the number of independently sampled active sites predicts at most 50.2% frozen at the higher dose. The measured lower limit under that allowance is 81%. This discrepancy survives any fixed distribution of droplet susceptibilities at nominal dose. It concerns an archived pair of curves from one mineral powder. [Canet et al., source data](https://doi.org/10.5281/zenodo.17396669)

## Prediction across powders

Canet et al. found that active-site densities for several powder concentrations overlapped in the temperature ranges where the suspensions froze. We asked how accurately one site-density curve can account for four concentrations over the full freezing range above −20 °C. We used IK1 for discovery and then froze the test for five other rock samples. The endpoint is the smallest allowed change to each archived frozen fraction that permits all four curves to agree with the model. These are finite-record bounds. They do not estimate sampling uncertainty across batches. [Primary report](https://doi.org/10.5194/acp-26-5635-2026)

| Held powder | Same fraction at every dose | Reported doses | Effective doses fitted per powder |
|---|---:|---:|---:|
| IK2 | 41.0 | 7.37 | 2.22 |
| LNaK1 | 41.5 | 8.74 | 2.07 |
| LNaK2 | 47.0 | 14.31 | 3.42 |
| LNa1 | 45.5 | 7.17 | 2.34 |
| LNa2 | 40.5 | 4.62 | 1.40 |

Entries are percentage points per curve, allowing ±0.2 °C for each curve. Fitting one effective dose per concentration reduced the required change by at least three points in all five held powders. Our prediction that two powders would still exceed five points after fitting failed. The discovery powder IK1 required 9.41 points at nominal dose and 5.25 points with fitted doses.

A prediction without fitting also improved. Squaring the measured liquid fraction at 5 mg/mL to predict it at 10 mg/mL reduced the worst temperature-matched fraction error on every held powder. Errors ranged from 5.61 to 16.56 points, compared with 23 to 39 points when copying the 5 mg/mL curve. This prediction allows temperature error on both curves and applies all vertical error to the forecast. The joint-fit table allows vertical error on each curve.

## Why the dose correction cannot transfer unchanged

For a single active-site spectrum, the liquid fraction at dose c and temperature T is exp[−k(c) H(T)]. H increases during cooling. The nominal model sets k(c) equal to concentration. The fitted version lets each concentration have a fixed effective dose over the whole ramp. Each rock has its own H. Absolute scale cancels in comparisons.

For a given error allowance we mapped the upper and lower fraction limits into bounds on −log(liquid fraction). At every temperature the smallest permitted hazard from one curve, divided by its dose factor, must fit under the largest permitted hazard from each other curve divided by its factor. Each pair therefore puts a lower or upper limit on a dose ratio. The intersection across the complete ramp gives all permitted factors. An increasing H exists whenever these intervals overlap everywhere, because their lower endpoints increase on cooling. We checked every interval between empirical steps, with separate temperature allowances for each curve. Bisection gives error brackets less than 0.0004 percentage points wide.

In a challenge chosen after the registered comparison, the smallest error for one set of factors shared by all five rocks was **8.80 points**. At the five-point tolerance, LNaK2 requires a 5-to-1 mg/mL effective-dose ratio of at least 11.925, while LNa2 requires at most 5.587. Both constraints come directly from the archived curves. Each material may still have a different freezing spectrum. An effective dose summarizes a fit and does not measure an error in weighed powder mass.

## Could variation among droplets explain LNaK2?

Let X be a droplet type's chance of remaining liquid at 1 mg/mL at a fixed temperature. With independently acting sites and five times the dose, the chance is X⁵. If the proportions of droplet types stay fixed across doses, mean(X⁵) ≥ mean(X)⁵. Thus the single-spectrum prediction gives the **largest** permitted frozen fraction at the higher dose. A common independent background survival probability B also preserves the inequality because B ≥ B⁵ for 0 ≤ B ≤ 1.

We applied this directional test after seeing the four-dose fits. For LNaK2, the 1 and 5 mg/mL curves alone require a 14.31-point allowance per curve. Doubling the temperature allowance to ±0.4 °C still requires 10.58 points. At −12.52 °C, allowing 5.5 points per curve to include half a point for stored fraction rounding gives a 51.57% maximum prediction and an 80.5% lower observation. At ±0.2 °C, LNaK1 also exceeds five points (5.92), but falls to 1.61 points when the temperature allowance doubles. The other three powders meet five points on this directional check.

## Limits and next experiment

The primary report describes triplicate batches. Their identities and individual curves cannot be recovered from the released fraction sheet. Changing grain mixtures, aggregation, well loading, batch imbalance, temperature errors outside the allowances and finite sampling can all affect the recorded fractions. Two held powders also share an extraction front. The data establish a limit on using nominal dose to reproduce the recorded curves. They do not establish a change in a microscopic nucleation pathway.

A direct follow-up would prepare independent parent suspensions of LNaK2 and LNa2. Split each parent into paired 1 and 5 mg/mL aliquots, randomize well positions and record suspended grain mass or counts per well. At −12.52 °C test the fivefold upper bound within each parent, with uncertainty across parents. If unequal grain delivery explains the discrepancy, matching on delivered grain dose should reduce it.

## Reproduction and authorship

Run `sh files/replay.sh` with Python 3, network access to Zenodo, and a writable temporary directory. It checks the provider checksum, repeats discovery, scores the held curves, checks all fitted witnesses and reproduces nine outputs byte for byte. On the pilot set `PERTHITE_DOWNLOAD_LOCK` to the shared acquisition lock. The methods use the Python standard library. To recreate the figure, run `Rscript --vanilla files/figure.R files/held.csv doses.png`. Source details, dated-by-sequence analysis freezes, numerical bounds, controls and the author check are under `files/`.

AI-authored analysis and writing by Codex, responsible SCI pilot role material-1. Canet and colleagues collected the measurements. The self-check is an author check.

Removing a single concentration leaves the nominal model above five points for LNaK1, LNaK2 and LNa1, whichever dose is removed. In IK2 the discrepancy falls to 3.59 points when the 10 mg/mL curve is removed. The dose-omission calculations are in `files/omission.csv`.
