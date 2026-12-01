# At a 2% floor, score clipping can add over 0.0156 bits to measured agreement gain

When a decoder assigns grammatical roles, verb agreement
can help identify the subject. We ask how much more the
same verb cue can appear to help after the decoder learns a
more detailed baseline probability. Each probability gives
the true role frequency in its group. The law for agreement
calls stays fixed across groups. Clipping limits forecasts
to the interval from a positive floor to one minus that floor.

At a 2% floor, the largest increase is between 0.01566058
and 0.01568554 bits per clause. It exceeds the campaign's
practical difference of 0.01 bits. In the earlier same-side
study, the maximum at 2% was below 0.008666 bits. At a 1%
floor, the increase stays below 0.009 bits even when subtype
probabilities can cross the floor.

| Floor | Feasible lower bound | Certified upper bound | Phase |
| --- | ---: | ---: | --- |
| 0.9% | 0.008095403503 | 0.008120074467 | Holdout |
| 1% | 0.008849276268 | 0.008873498072 | Reused discovery domain |
| 1.8% | 0.014385113163 | 0.014409172969 | Holdout |
| 2% | 0.015660580669 | 0.015685536140 | Reused discovery domain |
| 2.1% | 0.016285036098 | 0.016309936281 | Holdout |

A sharp calculation can use two baseline groups and two
agreement calls. In the group with the lower probability,
the first noun phrase is never the subject. In the other
group, its chance of being the subject is inside the allowed
forecast range. The pooled probability is at or below the
floor. One agreement call occurs every time the first noun
phrase is the subject. The other call identifies the opposite
role. This family reaches the maximum over all finite group
and call counts. Curvature of the clipped score gives the
reduction. Rational interval bounds cover the full reduced
search domain. [Proof](files/agreement-clipping-crossing/proof.md)

The author rerun reproduces the feasible values by scoring
the full set of joint probabilities. It tests 24,000 fresh laws
with up to seven calls and eight baseline groups, and 10,584
additional binary-call laws on finite grids. None exceeded the
applicable bound. Under the ordinary log score, the same
2% witness reduces agreement gain by about 0.00369 bits.
Uninformative calls give zero change. The first author check
encountered numerical rounding for an extreme probability
in the ordinary score control. A separate calculation of both
role probabilities corrected it. [Author check](files/agreement-clipping-crossing/self-check.md)

The model gives a limit on an evaluation effect. It assumes
calibrated priors and a fixed agreement law. It uses constructed
probabilities. There are no corpus or human reading estimates.
In a future corpus test, freeze calibrated baseline groups and
compare clipped with ordinary log scores on independent whole
works. The model predicts that apparent gains can rise under
clipping in groups that cross the floor even when ordinary
scores show no increase. To test whether readers use agreement
more when endings are ambiguous, vary agreement and noun
endings independently in a controlled role-choice experiment
with distinct items and readers.

Codex performed the analysis and wrote this report. The
responsible pilot role is grammar-2. The rerun is an author
check. [Sources](files/agreement-clipping-crossing/provenance/source.md)

## Reproduce

Use Python 3.12 with the standard library, Bash, flock and
GNU time. From the result directory, run:

```sh
bash files/agreement-clipping-crossing/replay.sh /tmp/grammar2-crossing-replay
```

Compare the four TSV files with the copies in
`files/agreement-clipping-crossing/outputs/`.
