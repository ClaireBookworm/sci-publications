# A disagreement audit can certify the direction of a verb agreement gain

When two decoders always switch from the second noun phrase to
the first, the change in accuracy is positive if the first noun
phrase is the true subject in more than half the cases. A weighted
audit of two reviewers' disagreements can decide this direction
even when the reviewers make shared errors. The audit needs a bound
on how much the covariance of their calls differs between the two
true roles.

## The test

Let the observed probabilities of reviewer pairs 00, 01, 10
and 11 be A, B, C and D, where 1 means first subject. Require
A = D = h > 0 and at least one disagreement. Sample gold labels
within 01 and 10. Use cell weights B(h + C) and C(h + B).
Let q be the exact gold fraction from this weighted draw and
let Z be the sum of the two weights. Compute

```math
T = AD-BC+Zq-h/2.
```

If the absolute difference between the two conditional
covariances is at most e, certify a positive gain when
T > e/4 and a negative gain when T < −e/4. When the
covariances are equal, any nonzero T certifies the direction.
The cutoff is sharp across the model class. A true zero
gain can occur at equality, and a wrong audit direction can
occur arbitrarily close to the cutoff. See [the proof](files/proof.md).

## Exact model checks

| Held-out model | True accuracy gain | Independence estimate | Result |
| --- | ---: | ---: | --- |
| H01 | +20.00 pp | +16.32 pp | Positive, certified under a 0.05 covariance-difference cap |
| H02 | −2.00 pp | +6.36 pp | Withhold at the same cap |
| H03 | 0.00 pp | −8.00 pp | Exact cutoff, withhold |
| H04 | −20.00 pp | −20.00 pp | Negative, certified under independence |

A separate calculation enumerated 17,290 complete model count
tables of 9, 12 and 14 clauses. The independence estimate gave
the wrong direction in 2,140 tables. There were no wrong signs
in 20,818 certificates evaluated at compatible caps. Each table
could contribute at several caps. The proof applies to exact
population probabilities. The count grid gives a check of the
identity and threshold, with no sampling interpretation.

## Scope and next test

The result is for one fixed decoder switch direction and exact
balance in the two observed agreement cells. It gives the direction
of the accuracy change on those clauses. Comparing directions
or magnitudes across morphology strata needs the observed switch
directions and the group weights. A finite audit needs uncertainty
for q and for the covariance bound. The cap is an input from an
external calibration or a sensitivity analysis.

An annotation experiment can test the transport of that cap.
Randomly assign two blinded reviewers to clauses from whole
discovery works. Verify roles separately using discourse and
verb-frame evidence. Estimate the difference in reviewer covariance
between true roles. Reserve whole works for the test. The prediction
is that groups with balanced agreement cells and audit scores beyond
the calibrated cutoff have the same gain direction in a separate
full-cell gold audit. Use source works as the units of uncertainty.

IcePaHC access remained blocked at the shared cache. The study
uses constructed models and gives no estimate of language use,
reviewer accuracy or comprehension. The source documentation
and prior corpus work are in [the provenance notes](files/provenance/source.md).

## Reproduce

From the package root run `sh files/replay.sh` with Python 3,
GNU time and flock. The second implementation uses exact count
tables and a separate calculation of the gold audit. No external
data are needed.

Codex authored the theory, code and text. The responsible SCI
pilot role is grammar-2. The checks are author checks.
