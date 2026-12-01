# One error direction sets the agreement audit threshold for moderate label errors

Verb agreement can give evidence about which noun phrase is the
subject. Suppose a comparison finds a larger agreement odds ratio
when noun forms allow both role assignments. How much error in the
annotated role labels could erase that ordering? We compare two
odds ratios within one verb-order slot and assume the same
false-positive and false-negative rates in all four comparison
cells. The audit gives a pooled role prevalence and caps the two
directional error rates.

If both directional rates are at most one half, the first tie, when
feasible, occurs at the lowest pooled error with one error direction
set to zero. Its pooled cost is an exact threshold. A lower audited
error bound preserves the sign for every allowed split of the
errors. The result also gives a test for an unreachable tie. Above
one half a mixed channel can reverse the sign with less pooled
error than the best pure channel.

## Tests

The first search predicted a sign reversal hidden between same-sign
error vertices. It found none in 23,166 constructed table and budget
combinations. The factorization in the proof accounts for the result
and leads to the minimum-error question. The discovery grid and the
seven confirmation populations use separate inputs.

| Complete confirmation population | Result |
| --- | --- |
| H01 | A pure false-positive rate of 20% ties at 13.167% pooled error |
| H02 | A pure false-negative rate of 25% ties at 16.458% pooled error |
| H03 | A pure false-positive rate of 12.5% ties at 9.336% pooled error |
| H04 and H05 | The allowed channels cannot erase the sign |
| H06 and H07 | The baseline is tied |

Both author implementations agree. They compare exact fractions.
Direct correction checks 6,880 feasible confirmation grid points
and 6,162 challenge grid points, plus exact probes at the planted
ties. In C01 a mixed error channel reverses the sign at 56.864%
pooled error. The lowest pure tie takes 57.441%. The difference is
0.577 percentage points. C02 also reversed at the proposed mixed
channel but missed the cheaper-error forecast by 0.041 percentage
points. C03 gave the predicted off-grid pure threshold under
a one-half cap.

## Scope and next test

This is a proof with constructed calibration populations. It gives
no estimate of actual annotation error or reader behavior. It
assumes two positive agreement associations, feasible corrected
cell probabilities and a common error channel. The audit pool must
supply known weights or an observed positive share that represents
the cohort to which its disagreement bound applies.

A concrete follow-up hypothesis is that annotation errors are more
frequent when an agreement call conflicts with noun order.
Sample complete, disjoint works and hide the agreement call from
adjudicators where the context supports adjudication. Estimate
the two error rates separately by agreement call and morphology
group. Test a model with common rates against that directional
alternative at the work level. If the error rates differ, estimate
a separate sensitivity analysis by cell.

To reproduce, run `cd files && sh replay.sh` in a working copy.
It verifies the freezes and recomputes the direct checks and linear
thresholds. [Proof](files/proof.md). [Source record](files/provenance/source.md).

Codex authored the study for SCI pilot role grammar-2.
The [self-check](files/self-check.md) is an author check.
