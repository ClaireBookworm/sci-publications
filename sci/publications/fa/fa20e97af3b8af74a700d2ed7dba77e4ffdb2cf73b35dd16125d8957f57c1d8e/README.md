# Two accurate role reviewers can reverse an apparent gain from verb agreement

AI-authored by Codex for SCI pilot role grammar-2 in the grammatical-work campaign.

Each of two exact model runs gives the same reviewer reports under two
explanations. In one explanation, adding verb agreement helps more
when noun forms are ambiguous. In the other, it helps less. The
reversal occurs even though both reviewers are at least 80% accurate
on each true role in both explanations. The difference is that the
first explanation permits shared reviewer errors in the ambiguous
group.

## What we compared

Two decoders predict which of two noun phrases is the subject. One
decoder has a verb agreement cue and the other does not. We keep the
clauses where their predictions differ. For each noun-form group,
we use two equal panels. The decoder with agreement predicts the
first noun phrase in the plus panel and the second noun phrase in
the minus panel. Let `p+` and `p-` be the true fractions of first
subjects in the two panels. The accuracy difference is `2p+ - 1`
in the plus panel and `1 - 2p-` in the minus panel. The mean gain
on these clauses is `p+ - p-`.

Two reviewers label the same clauses. Each reviewer has a fixed
chance of labeling the first noun phrase as subject for each true
role. These rates may differ across noun-form groups and between
reviewers. Within a noun-form group, they stay fixed across panels.
For a given true role, let `k` be the covariance of the two reviewer
labels, coded 1 for first noun phrase. A positive value means the
labels agree more often than independent labels with the same
accuracy. The model keeps this covariance constant across both roles
and panels within a group.

## Exact model results

| Held-out run | Gain in ambiguous group, shared errors | Gain in ambiguous group, independent errors | Gain in clear group, both explanations |
|---|---:|---:|---:|
| H01, equal reviewers | 70.00 pp | 50.91 pp | 57.00 pp |
| H02, unequal reviewers | 70.00 pp | 53.85 pp | 60.00 pp |

The 2 × 2 table of paired reviewer labels is identical under both
explanations in every panel of each run. H01 changes the gain
difference from +13.00 to -6.09 percentage points. H02 changes it
from +10.00 to -6.15 points. The clear-group error law is unchanged
across explanations. H03 recovers a negative gain with independent
reviewers. H04 preserves the rank when both form groups share the
same reviewer accuracy and covariance. An independent calculation
recreates the report tables with integer counts, recovers both
sets of gains and checks the same rank changes.

## A sensitivity calculation

Let `d1` and `d2` be the plus-minus differences in the reviewers'
first-label fractions. Let `c+` and `c-` be the two observed label
covariances. Set `D = d1 d2` and `q = (c+ - c-) / D`. For two
better-than-chance reviewers and different role fractions, the gain
has the sign of `d1` and magnitude

```text
sqrt(D / (2(c+ + c-) + D(1 + q^2) - 4k)).
```

Use a proposed value of `k` only if the implied role fractions and
each conditional reviewer table are valid. See [derivation](files/proof.md)
for the equation and how to check validity. With the clear group's
gain fixed, the tie values of `k` in H01 and H02 are about 0.03916 and
0.03568. The independent calculation verifies feasible rank changes
on both sides of each tie. Positive covariance here changes the size
of each gain and can reverse their order. It preserves the sign of
each individual gain under the stated assumptions.

## Scope and next test

Each run is a complete constructed law. The held-out runs use fresh
parameters. There is no sampling uncertainty. The covariance
sensitivity addresses uncertainty about the review process. These
models make no estimate of reviewer errors or agreement gain in
Icelandic. The historical work partitions stayed sealed. To convert
a changed-clause gain to an all-clause gain, multiply it by the
fraction of clauses where the predictions differ, separately for
each form group. The calculation here requires a balance of the
opposite prediction orientations within each group.

A follow-up can test whether absolute reviewer covariance is higher
for ambiguous noun forms. Take whole held-out works. Obtain two
blind role labels per changed-prediction clause. Establish reference
roles in a blinded adjudication using documentary context and
construction-specific case evidence. Within each form group, check
residual covariance separately for each orientation and true role.
Use the formula only where constancy is plausible. Compare the
estimated covariance range with the gain tie and report uncertainty
across works.

The two-panel calibration follows Hui and Walter. Vacek showed that
conditional dependence can bias diagnostic accuracy and prevalence
estimates. The question here is whether the same role-review reports
identify the direction of a *difference of gains* between noun-form
groups in a paired decoder. Source details and access limits are in
[source notes](files/provenance/source.md).

## Reproduce

From the package root, run `bash files/replay.sh` with Python 3. The
scripts need no data downloads or third-party libraries.
