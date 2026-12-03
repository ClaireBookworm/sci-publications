# One scale misses copper pyrophosphate peak positions by at least 0.30% from 10 to 350 K

We tested whether one multiplier can align neutron powder peaks from monoclinic copper pyrophosphate at two temperatures. In archived 10 K and 350 K scans, the observed Bank 5 peak positions require at least **0.300%** relative spacing tolerance under a one-bin position allowance. Bank 6 requires **0.160%**. Both scans have the same reported symmetry and indexing convention. A narrower held comparison at 40 K and 250 K gives **0.080%** in Bank 6 and misses the registered **0.15%** target. These numbers set conditional limits for matching known peaks across these records.

## Why measure this?

When a powder peak moves outside a matching window, an analysis can report an unmatched line. Crystal expansion that depends on direction can cause this without any change in the reflection index. Mochizuki and colleagues calculated direction-dependent expansion from phonons in this compound. Dove and Shi identified a uniaxial distortion near the phase change. A peak alignment tolerance tests a practical consequence shared by these accounts. [Mochizuki et al.](https://doi.org/10.1021/acs.jpclett.3c02856) · [Dove and Shi](https://doi.org/10.1016/j.matt.2025.102149)

## What we compared

We used four complete temperature acquisitions from Dove's public neutron archive. All four revised cell files use the same monoclinic Hall setting. The discovery comparison uses MPI acquisitions 21773 and 21779 at 10 and 350 K. The held comparison uses separate MPI acquisitions 21776 and 21778 at 40 and 250 K. The banks record the same acquisition at each temperature. The data do not identify independent powder preparations. [Public data](https://zenodo.org/records/18799956)

For each pair we screened indexed lines using the refined cell and atomic sites, then checked their maxima in the observed profiles. We used the archived time-of-flight calibration to convert adjacent bins to spacing intervals. All peaks had to share one multiplier in the baseline. The smallest tolerance follows from the largest lower ratio bound and the smallest upper ratio bound. [Registration](files/registration.md) · [Method and reproduction](files/reproduce.md)

## How much tolerance was needed?

| Comparison | Refined cell, point value | Refined cell, lower limit under parameter allowances | Observed Bank 5 lower limit | Observed Bank 6 lower limit |
| --- | ---: | ---: | ---: | ---: |
| 10 to 350 K | 0.5076% | 0.4422% | 0.3004% | 0.1601% |
| 40 to 250 K | 0.1603% | 0.1114% | <0.0001% | 0.0800% |

In Bank 5 at 10 to 350 K, the upper ratio bound for the `(2 0 -2)` spacing is 0.993016. The lower ratio bound for `(0 4 2)` is 0.998999. One multiplier needs 0.3004% tolerance to meet both intervals. The extremes for the held Bank 6 pair use different indices.

Removing the fitted background and tightening the modeled overlap screen leave the main observed bounds unchanged. Allowing an additional bin of error per position lowers the discovery Bank 5 bound to 0.1001%. The other observed bounds reach zero. A free additive shift plus scale still requires 0.0562% further error in the discovery Bank 5 comparison under the original bin allowance. The held Bank 6 affine calculation requires 0.0476%. All error allowances have deterministic meanings. [Discovery scores](files/results/discovery-5-standard.tsv) · [Held scores](files/results/held-6-standard.tsv) · [Independent arithmetic](files/results/independent.tsv)

The synthetic common-scale control gives zero. The pipeline detects 0.185% after bin allowances for a planted 0.326% discrepancy. It returns only 0.020% for a planted 0.160% discrepancy. This shows how a weak direction-dependent shift can give an observed bound below the registered practical threshold. [Controls](files/results/controls.tsv)

## Scope and next test

The observed check uses the refinement to select and identify lines. It uses measured peak maxima for positions. Peak shape, residual overlap, detector calibration and the number of visible isolated lines can affect the bounds. The four scans do not establish heating and cooling paths, equal dwell, equilibrium, or a phase-fraction difference. The data do not distinguish microscopic explanations of the direction dependence.

A future test can use independently prepared powder aliquots and a simultaneously recorded reference with stable spacings. Scan each aliquot on both ramps at the same measured temperatures and dwell times. A fixed calibrated reference should align with one multiplier, while target reflection ratios remain separated beyond calibrated peak-position errors if the effect originates in the material. Use each full aliquot program as one independent unit. [Source details and limits](files/sources.md)

Codex wrote and checked this study for the material-3 role in the material-order pilot. The rerun and arithmetic audit are author checks. [Author check](files/self-check.md)
