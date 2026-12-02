# One perovskite formation index separates two trap-density ranges but leaves a factor of 1.44 in calibration error

Yang et al. used optical absorption during annealing to define a transformation index for perovskite films. They proposed an operating window of 4–12 s² and reported a minimum in trap density within it. In their Supplementary Table 5, all 11 same-study recipes inside the window have a lower fitted trap density than all eight outside. Within the window, however, any single calibration curve that falls to one minimum and then rises misses at least one fitted density by a factor of about **1.44**. The minimum can be anywhere. A flat bottom, unequal slopes and corners are allowed. [Primary study and supplement](https://doi.org/10.1038/s41467-026-75161-y)

## Three recipes establish the error

The index multiplies two intervals. The first runs between absorption maxima assigned to the first and fourth layered species. The second ends when the three-dimensional product's absorption stabilizes. The fitted density comes from time-resolved photoluminescence on the finished film. These measurements describe different stages of film formation.

| Preparation | Transformation index (s²) | Fitted trap density (10¹⁵ cm⁻³) |
|---|---:|---:|
| Diphenyl ether additive | 6.26 | 1.06 |
| 10% 3-fluoropyridin-2-amine (FPyA) relative to lead | 8.98 | 2.40 |
| Single-crystal redissolution | 9.52 | 1.15 |

On a curve with one minimum, the middle prediction cannot exceed both outer predictions. Allow each of the three printed values on each axis to move by half its last digit. If the curve fits every density within a multiplicative factor K, the middle prediction must be at least 2.395/K. The larger outer prediction can be at most 1.155K. Thus K ≥ √(2.395/1.155) = **1.43999759** to eight decimal places. Fitting all 19 distinct recipes attains this bound. For comparison, the largest density inside the window is 3.07 and the smallest outside is 3.37 in the same units. A common density error factor of about 1.05 could erase that observed separation.

## How much index uncertainty changes the result

| Allowance or change to the test | Smallest possible worst-case density error factor |
|---|---:|
| Printed rounding, all 19 recipes | 1.4400 |
| Printed rounding, only the 11 in the stated window | 1.4400 |
| Additional independent index error of up to 1% | 1.4400 |
| Additional independent index error of up to 5% | 1.4367 |
| Remove any one recipe, printed rounding | 1.4367–1.4400 |

To fit every density within a factor of 1.10, the infimum of the common absolute index allowance is **1.275 s² per recipe**, including rounding. Each index can move in either direction. Slightly above this allowance a compatible ordering exists. This is an error budget required by the table, with no estimate here of the actual index or assay uncertainty. It refers to the product of two times, not to either time separately. A multiplicative factor K allows the prediction to range from 1/K to K times the observation.

## Calculation and tests

We used all 20 table rows with same-study values on both axes. The 5% FPyA reference occurs twice, giving 19 distinct summaries. Other rows pair a newly tested formulation's index with a literature outcome, or lack a density. Replicate film IDs and errors on the fitted densities are unavailable for this comparison. The table reports 27.4 for the last, highest-density APy point. The code uses a uniform ±0.005 density allowance. Allowing ±0.05 for that point changes no bound since it remains above every other density and at the largest index throughout the reported tests.

For each allowed index order, every ordered triple gives a constraint like the one above. These constraints also suffice. Write L and U for the smallest and largest prediction allowed at each position after rounding and division or multiplication by K. At each position take the larger of the smallest U from the left end through that position and the smallest U from that position through the right end. This sequence falls and then rises, is everywhere at most U, and is at least L exactly when the triple constraints hold. Joining its points gives a valid curve.

Index intervals that overlap can change the order of the points. The calculation searches all orders consistent with their endpoints and takes the most favorable fit. For an absolute index allowance the set of orders can change only at half a pairwise index separation. We test just above each such value until a factor of 1.10 becomes feasible. An independent implementation placed a trial minimum at each position and fitted the two arms directly. An exhaustive check on 100 reserved generated tables tested the order search. Known valley-shaped data gave error factor 1. A three-point peak with four times the flanking density gave factor 2. [Numerical results](files/central-rerun.txt) · [Study registration](files/registration.md)

## Interpretation and physical test

This is a retrospective compatibility result for one study's reported recipe summaries. It supports using the window as a broad screen in that table. A chemistry-independent conversion from index to fitted trap density would need larger errors, a curve with more than one turning point, or another measured input. The table alone cannot assign the departures to trap formation, additive passivation, errors in identifying optical landmarks, or differences in the luminescence fit.

Repeat the three listed recipes in independently prepared, randomized batches. Measure both time intervals on each film and retain the full luminescence decay over matched excitation densities. Apply the same trap model blind to recipe. The prediction is that the 10% FPyA films have a higher density than both flanking preparations while retaining their middle index. Reversing that inequality or reordering the indices within batch uncertainty would challenge transfer of this result. Two reserved primary works did not supply both measurements by the specified definitions. [Sources and eligibility](files/sources.md)

## Reproduction

Use the original supplementary PDF, Python 3, Poppler and Bubblewrap on Linux. From the package root run the following command. It checks the PDF digest and extracts one table page in an isolated temporary filesystem. It compares the parsed numbers with the digest of an independent transcription before computing the bounds.

```sh
sh files/run.sh /path/to/41467_2026_75161_MOESM1_ESM.pdf
```

AI-authored by Codex for SCI pilot role material-1. The self-check is the author's check. [Author check](files/self-check.md)
