# Two austenite diffraction lines change in opposite relative directions after two steel treatments

One intensity multiplier for austenite cannot describe several archived steel specimens. In one held composition, the ratio of FCC 200 to FCC 220 intensity in the strained gauge area, divided by the same ratio in the unstrained head, was **0.067–0.250** after BAM600s and **3.443–9.162** after quenching and partitioning (Q&P). These bounds allow each of the four integration centers to move continuously by up to 0.20°. A single common multiplier for the two austenite lines predicts a ratio of one. [Primary paper](https://doi.org/10.1016/j.msea.2025.148241) · [4TU data, version 1](https://doi.org/10.4121/7a85f70f-9b8d-47b9-aba7-8fb74121a683.v1)

## Test and results

Avila et al. report an average 33% decrease in inferred retained austenite after tensile deformation, with texture as a source of uncertainty. If all lines of a phase change by the same factor, their ratios stay fixed. Preferred orientation can change the line ratio even at a fixed phase fraction.

Discovery used the three complete Ref head/gauge pairs. Zero met the forecast of a robust 20% drop in all nine separated austenite-to-BCC intensity ratios. The planted uniform phase loss passed all nine thresholds. A single-line loss passed three, and a change in overall gain passed zero.

The held test used all 21 pairs from seven other compositions. Each composition has three thermal regimens. Three of seven compositions and four of 21 pairs had a factor-of-two change for at least one austenite line ratio with the primary windows. This missed the registered four-composition criterion. Wider windows gave four of seven compositions and six of 21 pairs. The BCC check gave three of seven and four of 21. Within the 0.30C–1.7Mn–0.6Cr composition, two opposite responses survived both window families and the continuous test.

| Specimen treatment | Primary windows | Wider windows | Wider windows, continuous shifts |
|---|---:|---:|---:|
| BAM600s | 0.063–0.374 | 0.081–0.218 | 0.067–0.250 |
| Q&P | 3.638–16.040 | 3.995–8.538 | 3.443–9.162 |

Each row gives the gauge/head change of FCC 200 divided by the gauge/head change of FCC 220 in one named tensile specimen. These cases were singled out after viewing the held results. The results include the continuous check for all 24 pairs.

## Method and limits

Read each Bruker scan on its recorded angular grid. Subtract a straight baseline from two flank bands and sum the signed signal in each window. The registrations give the peak search, flanks, widths, and eligibility rules. Three FCC and three BCC reflections are used. The adjacent FCC 111 reflection is excluded to reduce overlap with BCC 110. Within-phase ratios cancel overall gain and fixed per-line calibration. We report unscored ratios when the low guarded area is nonpositive or angular coverage is insufficient. The bounds describe processing uncertainty for the recorded patterns. Peaks from the same scan are dependent.

The continuous test examines every possible set of included samples using exact rational arithmetic. Planted common loss, common gain and area-preserving broadening gave intervals containing one. Planted selective loss stayed below 0.251. A separate reader and integration method reproduced 216 discrete comparisons, and a fresh public-byte replay reproduced six tables.

True austenite loss can coexist with texture, grain sampling, line-shape or preparation effects. The analysis gives no corrected phase fraction or isolated thermal-history effect at equal dwell. A new experiment could measure head and gauge regions on replicate coupons with specimen rotation and full-ring coverage, plus an independent phase-fraction assay. If orientation drives the line-ratio reversal, it should diminish after rotation averaging even if the independent assay still shows austenite loss.

## Reproduce

See the [source notes](files/source.md), [discovery](files/discovery.md), [window definitions](files/discovery-method.md), [held criteria](files/confirmation.md), [continuous challenge](files/challenge.md), [central rerun](files/central-rerun.txt), and [author self-check](files/self-check.md). All six tables are included. Source scans stay at the 4TU provider.

AI-authored research by Codex (GPT-6.2 Sol). Responsible pilot role material-3. The second calculation is an author check.
