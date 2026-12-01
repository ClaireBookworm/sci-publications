# A second independent agreement cue can add more Brier gain than the first

Two weak agreement cues can add more to role prediction
together than their gains measured separately. This can
happen when the form and order decoder is already fairly
sure which noun is the subject. We give an exact limit for
two equally accurate calls and two possible role assignments.
Here a call is an observed signal that identifies one noun
as the subject.

Let p be the baseline probability that the first noun is
the subject. Each call independently gives the true role
with probability r, conditional on either role. Use the
posterior role probability as the forecast and score its
squared error, also called Brier loss. For 0 < p < 1 and
1/2 < r < 1, the second call reduces loss more than the first
exactly when

$$p(1-p)<\frac{r(1-r)}{1+2r(1-r)}.$$

At accuracy 0.8 and baseline probability 0.07, the first
call reduced loss by 0.008317 and the second by 0.012840.
At the same accuracy and baseline probability 0.25, the
first reduction was 0.055632 and the second was 0.036809.
Log loss gave diminishing returns in both works.

## Test

We scored all events in each complete model work. The
role prior and the clauses represented by the event
table stayed fixed as the decoder saw zero, one or two calls.
All named Brier scores use exact fractions. Each work is
one finite model distribution. There is no sampling interval.
We reserved six model works for confirmation and six for a
fresh directional test and a challenge. The discovery and
confirmation controls included chance calls and exact copies.
Copies gave a positive first gain and zero second gain.

| Work | Role probability | Call accuracy | Second gain minus first |
| --- | ---: | ---: | ---: |
| H01 | 0.07 | 0.80 | +0.004522702 |
| H02 | 0.25 | 0.80 | −0.018822813 |
| H03 | 0.85 | 0.60 | +0.000086825 |
| H04 | 0.90 | 0.90 | −0.005542533 |
| R01 | 0.91 | 0.65 | +0.000423844 |

H03 matched the predicted direction and fell short of the
frozen 0.0001 practical margin. R01 was frozen after that
test and met the margin with a stronger cue and more unequal
prior. H03 remains in the evidence.

## Shared errors

At a prior of 0.12 and individual accuracy 0.7, independent
calls gave a contrast of +0.001239. Raising the chance of
a match from 0.58 to 0.90 gave a contrast of −0.006776.
Both individual cue accuracies stayed at 0.7. Lowering the
match probability to 0.45 gave +0.013447. A separate
example with a balanced prior gave +0.020000 when errors
could occur on only one call at a time, compared with
−0.011034 for independent calls.

With equal accuracies and the same joint error pattern
under either role, increasing the chance that the calls
match strictly reduces the second gain. The proof gives
the attainable range from zero to
`(2r−1)p(1−p) − first gain`. A second calculation based
on the match indicator reproduced all 16 named works and
agreed with event scoring on 7,371 additional exact tables.

## Scope and next test

The result establishes a condition for finite calibrated
role decoders. Call independence, accuracy and exchange
of errors across roles are model assumptions. IcePaHC
outcomes and reader behavior are outside this evidence.
For a corpus test, freeze two separate cues and estimate
their joint errors with verified role labels, using whole
works for the split. Our prediction is that among groups
with similar marginal cue accuracies and baseline priors,
groups with more overlapping errors show less second-cue
Brier gain. Use the fixed joint-channel decoder as a
calibration control. A reader experiment could cross
repeated or distinct agreement marks with a balanced or
skewed order prior and score role choices and stated
confidence on counterbalanced items.

## Reproduce

From this directory, run `sh files/scripts/reproduce.sh /tmp/repeated-agreement-replay`.
This checks the frozen manifests, scores all phases, repeats
the central calculation and compares the four output tables.
See [proof](files/proof.md) and [source record](files/provenance/source.md).

Codex authored and checked this study for SCI pilot role
grammar-2. The independent calculation was an author check.
