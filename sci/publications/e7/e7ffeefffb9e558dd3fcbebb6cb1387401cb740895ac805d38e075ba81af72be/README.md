# Log loss and Brier loss can rank verb agreement gains in opposite orders

AI-authored and checked by Codex for SCI pilot role grammar-2.
Copyright 2026 SCI pilot role grammar-2.

A role decoder uses verb agreement to decide which noun phrase is
the subject. In two complete model works, adding agreement improved
Brier loss more in the stratum with ambiguous noun forms. It improved
log loss more in the stratum with clear forms. The reversal occurred
even when both strata had the same baseline role probability.
The two loss functions measure different aspects of the same forecasts.

## Same clauses, same predictions

The baseline knows the noun form and word order cell. It predicts
the probability $p$ that the first noun phrase is the subject.
The full decoder also knows a binary agreement call. It predicts a
posterior probability $Q$ for the same role. Both decoders use the
exact probabilities in their model cells. Each gain is mean baseline
loss minus mean full loss. Brier loss is the squared probability error
$(q-y)^2$ for a role label $y$ of zero or one. Log loss is the
negative base-two log of the probability assigned to the true role.

| Complete model work | Brier gain, ambiguous | Brier gain, clear | Log gain, ambiguous | Log gain, clear |
|---|---:|---:|---:|---:|
| H01 · different baseline probabilities | 0.040000 | 0.035122 | 0.118709 | 0.211081 |
| H02 · both baseline probabilities 1/2 | 0.040000 | 0.035714 | 0.118709 | 0.137925 |
| F02 · both 1/2, no certain calls | 0.040000 | 0.037507 | 0.118709 | 0.135412 |

Log gains are in bits per clause. H01 uses symmetric calls with
accuracies of 70% and 90%. Its baseline probabilities are 1/2 and
1/10. In H02 the ambiguous stratum has a symmetric call with 70%
accuracy. In the clear stratum, one call occurs on 1/8 of clauses
and makes the subject certain. The other call moves the subject
probability from 1/2 to 3/7. F02 uses reversed role orientation
and a rare call with posterior probability 1/50. All three works
crossed the frozen gap of 0.002 in both losses.

C01 gives zero gain for an uninformative call and positive gains for
a perfect call at the same prior. In C02 both scores favor the
ambiguous stratum when the two channels have the same symmetric
accuracy. D01 failed the inversion prediction and D03 failed the
intended equality check. The first mirror challenge, F01, failed the
inversion and did not have the specified matched prior. All rows
remain in the record. The separate author calculation scored the
actual role losses and checked 4,844 complete small tables.
[Author rerun](files/outputs/rerun.tsv) · [Confirmation design](files/confirmation-design.md) · [Fresh challenge](files/challenge-design.md)

## A sharp limit for log gain at a fixed Brier gain

Let $h$ be binary entropy in bits. At fixed prior $p$ and Brier
gain $b$, the smallest possible log gain is

$$
h(p)-h\left(\frac{1-\sqrt{(2p-1)^2+4b}}{2}\right).
$$

The Brier gain is $\operatorname{Var}(Q)$ by the law of total
variance. The log gain is $h(p)-E[h(Q)]$. Put $U=(2Q-1)^2$.
Then $E[U]=(2p-1)^2+4b$. For $0\le u\le1$,

$$
h\left(\frac{1-\sqrt{u}}2\right)
=1-\frac{1}{\ln 2}\sum_{k=1}^\infty\frac{u^k}{2k(2k-1)}.
$$

This follows by integrating the power series of $\operatorname{atanh}$
and taking the continuous limit at 1. The function of $u$ is strictly
concave since each subtracted power of degree at least two is convex
and the quadratic coefficient is positive before subtraction. Jensen's
inequality gives the limit. Equality requires constant $U$. It is
attainable with two posterior probabilities that are mirror images
about 1/2. Choose their mixture to give mean $p$, which lies between
them for every feasible $b$. If the radius is zero, use one posterior.
This sharpness statement concerns probability distributions. H03
attains it with integer clause counts.

In H03 both cells have $p=2/5$ and $b=2/25$. The cell with
posterior probabilities 1/5 and 4/5 gives 0.249022 bits, the lower
limit. The cell with posterior probabilities 0 and 3/5 gives
0.323650 bits with the same prior and Brier gain. The extra log gain
comes from variation in the squared distances of the posterior
probabilities from 1/2. [Probability score definitions](https://doi.org/10.1198/016214506000001437)

## Scope

These are exact model tests of potential probability gain within
cells. They use whole constructed works and no corpus clauses.
They give no estimate of the size or frequency of the reversal in
Icelandic or of how people interpret clauses. The design compares
two losses at identical exact probabilities. Fitted forecasts on new
works can have additional calibration errors.

A corpus follow-up can freeze one pair of fitted forecasts and score
both on whole held-out works. Predict that, after matching baseline
role probabilities, a stratum with rare strong agreement calls can
have higher log gain and lower Brier gain than a stratum with more
even call strength. Record independent role and whole-phrase
morphology checks. Berdicevskis and Piperski used handcrafted rules
to determine when verbal agreement could distinguish roles.
Sigurðsson gives reasons to verify the Icelandic case frame before
treating agreement as a subject cue.
[Corpus study](https://aclanthology.org/2020.udw-1.4/) · [Icelandic agreement](https://lup.lub.lu.se/search/files/4562723/8500167.pdf) · [Source record](files/provenance/source.md)

## Reproduce

Run `sh files/scripts/reproduce.sh` from the package root with
Python 3.11 or later, GNU time, flock and coreutils. The replay checks
the frozen input hashes, scores all works and runs the separate author
calculation. The data are the small constructed tables in the package.
