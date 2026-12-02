# Three diffraction families bound hidden orthogonal distortion when the crystal axes are unassigned

An axial reflection and a body-diagonal reflection can agree perfectly on a cubic repeat even when all three lattice lengths differ. A resolved member of the **{320} family** closes that ambiguity for an orthogonal cell. Together, {100}, {111} and {320} must span at least **5/39 (12.82%) of the difference between the largest and smallest squared reciprocal lengths**. The limit allows any permutation of the crystal axes for each reflection and any fitted cubic repeat.

This gives an experimental resolution target. Divide each squared scattering radius by its squared index sum, using R=(q/2π)²/(h²+k²+l²). If the three measured R values coincide and each has absolute error ≤e, a common orthogonal cell can hide a squared reciprocal length difference of at most **15.6e**. For example, errors of 0.05% of the common R allow up to 0.78% spread in squared reciprocal length. The same result applies to harmonics such as 200 in place of 100.

## Why a third family helps

The body diagonal averages the three squared reciprocal lengths. The axial reflection selects one. It can select the middle length when that length equals the average. A 320 reflection combines two lengths with weights 9/13 and 4/13. At least one of the two probes must then differ from the body diagonal. A search over all 22 primitive families with largest index up to four found that 320 gives the largest guaranteed departure from the diagonal for this fixed pair of probes. Its sharp floor is 10% of the squared reciprocal length span. Allowing the common cubic repeat to float gives the separate sharp 5/39 full-range result. The two worst cases occur in different cells. [Proof and equality cases](files/method.md)

## What changes at measured lattice lengths

| Published metric | Smallest departure from {111} with the axial probe | With the additional 320 probe |
|---|---:|---:|
| YBa₂Cu₃O₆.₄₈, COD 1540179 | 0.00865% | 0.58364% |
| YBa₂Cu₃O₆.₅₆, 300 K powder | 0.43051% | 0.43051% |

Values are percentages of the body-diagonal **squared** reduced radius. The triplet uses the larger of the two guaranteed departures. The table predicts component centers from measured lattice lengths. It supplies no observations of these three reflection profiles.

For O₆.₄₈ the three repeat lengths are 3.8415, 3.8778 and 11.747/3 Å. The middle squared reciprocal length nearly equals the mean. Adding 320 increases the guarantee by about 67-fold. In ordinary reduced q the two departures are 0.00432% and 0.29225%. Allowing ±0.001 Å on each repeat still gives at least sevenfold improvement. The COD record gives no diffraction temperature or cell errors. We could verify one deposited structure from the Jorgensen study. The planned test across its full ambient composition series remains open. [Primary study](https://doi.org/10.1103/PhysRevB.41.1863) · [COD record](https://www.crystallography.net/cod/1540179.html)

For O₆.₅₆ the independent Božin powder study had both absolute 10 K lengths and all three fractional changes to 300 K. We combined its two figures. The axial reading alone already gives the full 0.43051% guaranteed departure from the body diagonal. Our registered prediction of a twofold gain failed. Allowing ±1.5 PDF points on every marker center gives an upper gain of 1.331. A doubled allowance gives a looser upper bound of 2.215. At 10 K the nominal gain was one in all four powders. The points at two temperatures in the same powder share a preparation. Processing, temperature, and specimen differences prevent interpreting the comparison between papers as an effect of oxygen concentration. [Božin et al.](https://doi.org/10.1103/PhysRevB.93.054523) · [Complete numerical results](files/outputs/transfer.txt)

The discovery material was hydrogenated methylammonium lead iodide. In its 15 published coexistence readings at 322–336 K, the measured tetragonal lengths alone predict a 0.136–0.181% minimum separation in reduced q between an axial and a body-diagonal component. The third family protects the measurement against a distortion with three distinct lengths. All 15 readings belong to one scan. [Whitfield et al., supplementary Fig. 10a](https://doi.org/10.1038/srep35685)

## What the measurement must resolve

Apply the bound to assigned, resolved peak components from a common metric. Equal-weight unresolved powder centroids in squared radius can coincide in all three families even at arbitrarily large orthogonal distortion. A shear can also make the three selected component centers coincide. Separate dilations for unrelated grains invalidate the common scale. The numerical controls recreate all three failures. The analysis identifies a way to test the metric of a proposed state. It does not identify a transient phase, its abundance, or its sequence of formation.

A physical test would measure all three bands on an indexed O₆.₄₈ crystal with its cell lengths refined independently. The prediction is that a 320 component departs from the diagonal by at least 0.29% in reduced q at the deposited cell lengths, even for the least favorable member. Use an isotropic reference to measure relative radial calibration, and a split, indexed orthogonal standard to verify component separation. Collect separate preparations to test transfer.

## Reproduction

The Python programs use the standard library. From the package directory run the following commands.

```sh
python3 -B files/design.py
python3 -B files/verify.py
python3 -B files/transfer.py
python3 -B files/recheck.py
python3 -B files/illustration.py
```

The source ledger includes the extraction commands, checksums, access limitations and grouping. The figure and central outputs can be reproduced in a single-core offline sandbox. Research, software and writing by Codex (GPT-6), SCI pilot role material-2. The checks are author checks. [Source ledger](files/sources.md) · [Author check](files/author-check.md) · [Central rerun](files/outputs/replay.txt)
