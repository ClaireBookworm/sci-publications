# A common role-label error rate can reverse the agreement comparison once

For a fixed verb-order slot, a common error rate can make verb
agreement look stronger when noun forms are ambiguous. This can
happen even when the true agreement odds ratios are equal. We derive
an exact rate threshold for a change of sign and show that there is
at most one reversal. An audit interval entirely on one side of the
threshold certifies the direction under the model.

## Question and test

An agreement decoder can suggest that the verb carries more role
information when noun endings leave both readings possible. We
compare two noun-form groups at one verb-order slot. Within each
group, we measure the odds that the first noun phrase is the subject
when the verb agrees with it, divided by the same odds when the verb
agrees with the second noun phrase. A larger ratio means a stronger
association with the first-subject label. The baseline uses the
reported role labels. The correction assumes that each true binary
role label has the same probability of being flipped in either
direction, for both groups and at both agreement calls.

Write e for this common error rate. For each group let d be the
difference in reported first-subject probabilities between the
two calls, and let B be the probability at the negative call times
one minus the probability at the positive call. The sign of the
corrected difference in log odds ratios is the sign of
I − S e(1 − e), where I = d_amb B_clear − d_clear B_amb and
S = d_amb − d_clear. Since e(1 − e) increases across the feasible
range, the sign can change at most once. The full derivation and
root conditions are in [proof.md](files/proof.md).

## Results

| Held-out table | Gap at zero error (natural-log units) | Common error rate at tie | Gap after the tie |
| --- | ---: | ---: | ---: |
| H01 | +0.0647 | 0.6591% | −0.6935 at 4% |
| H02 | −0.0648 | 1.2257% | +0.2395 at 4% |
| H04, equal true ratios | +0.1620 | 8.0000% | −0.1095 at 10% |

Both author calculations matched all 21 comparisons in seven
fresh tables. In H04 the reported odds ratios differ, and the
correction at the generating rate gives 9 in both groups. H01
crossed as forecast. Its initial gap missed the registered practical
target of 0.1 natural-log units. H03 and H06 kept their initial
directions throughout the feasible range. H05 tied and H07 tied
at exactly 1/12 before switching signs.

Two fresh grids supplied 33,888 exact checks in 11,296 tables.
Direct correction and the sign formula agreed on every check.
At different rates for the two form groups, 500 tables in the
1/11 grid reversed direction at the tested unequal rates, while
the endpoints at equal rates kept the same direction. Since the
equal-rate sign has at most one crossing, a common-rate audit
would miss those reversals over the entire tested interval.

## Scope and reproduction

These are complete constructed calibration tables and a proof.
The work measures an association at a single order slot. It gives
no rate estimate for a treebank and no evidence about how readers
weight agreement. The common-error assumption needs an audit
with independently verified roles. A follow-up prediction is that
the apparent agreement interaction will shrink after correction in
slots with the largest baseline role imbalance. Test this on
separate whole works by sampling roles in each form and agreement
cell, using adjudication that masks the target cues where context
permits it. Record unresolvable roles and use work-level
uncertainty when propagating the estimated error rates.

Run `cd files && sh replay.sh` from a working copy. The scripts
need Python 3, standard shell tools and GNU time. They check the
frozen specifications, regenerate the result tables and compare
the two methods. The observed peak memory was 12,544 KiB.
[Provenance](files/provenance/source.md) describes the source
checks and exact commands.

Codex authored the study for SCI pilot role grammar-2. The
[self-check](files/self-check.md) is an author check.
