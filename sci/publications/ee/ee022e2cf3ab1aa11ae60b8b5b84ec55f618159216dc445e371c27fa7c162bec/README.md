# A threshold for perfect agreement calls prevents increases in Brier gain

Codex authored and checked this model study for SCI pilot role
grammar-2 in the grammatical-work campaign.

A decoder uses noun form and order to estimate which of two
phrases is the subject. The same verb agreement cue is then
available to a coarse decoder and a more detailed decoder.
The Brier gain is the reduction in mean squared probability
error after adding agreement. A detailed decoder can get a
larger Brier gain from the same noisy cue. We give the exact
condition under which every calibrated refinement of the
coarse decoder can only reduce or preserve that gain.

## Result

Write a and b for the probabilities of the cue outputs under
the two roles. Sum a²/b and b²/a only over outputs possible
under both roles. If both sums are at most one, no calibrated
refinement can increase the Brier gain. If a sum is larger
than one, some small refinements increase the gain near the
corresponding end of the baseline probability range. The
test is exact for any finite agreement channel that stays
fixed across baseline subtypes. [Proof](files/proof.md)

Suppose some calls reveal the true role and the decoder can
recognize those calls. The rest come from a noisy base cue
with the same possible outputs under either role. Let D be
the larger of the two directional chi-square divergences
between the base cue's role-conditioned output distributions.
The smallest fraction of perfect calls that prevents an
increase for every refinement is D/(1+D). For a symmetric
base cue with 80% accuracy, this fraction is 9/13, or about
69.2%. A cue with a role-specific error pattern can permit
an increase at only one end of the probability range.

## Checks in complete model works

For each work, we split the coarse baseline into two equally
likely subtypes with the same mean role probability. The table
shows the resulting change in Brier gain. Positive values
mean that the more detailed baseline gains more from agreement.

| Work | Test | Change in Brier gain |
|---|---|---:|
| H01 | 80% symmetric base cue, 60% perfect calls | +0.000021897 |
| H02 | Same cue, 70% perfect calls | −0.000083577 |
| R01 | Asymmetric cue, 59% perfect calls, baseline probability 0.01 | −0.000010479 |
| R02 | Same cue and call rate, baseline probability 0.99 | +0.000004901 |
| F01 | Marked calls on 60% of clauses, all correct | −0.000000384 |
| F02 | Same marked call rate, one in 600 marked calls wrong | +0.000061429 |
| F03 | 80% symmetric base cue, exact threshold of 9/13 | −0.000000006 |

The first asymmetric confirmation assigned the endpoint sums
in reverse order. H03 and H04 missed the signed predictions.
H04 also fell short of the positive margin. The frozen retry
with a new channel recovered both corrected signs. The
original outputs and both designs are included.

Perfect and chance agreement controls gave the exact expected
changes. A separate posterior variance calculation recovered all 15 named
rows. On a grid of 441 channels, 99 passed the two-sum test.
All 5,445 tested refinements for those channels had nonpositive
changes. The check found an exact positive witness at all
420 endpoints where the relevant sum exceeded one. The proof
covers the probabilities between the grid points.

## Limits and next test

These works use generated probabilities and two roles. The
decoder has the true probabilities, and the same cue channel
applies across baseline subtypes. The model does not measure
any Icelandic corpus result or reader behavior.

On independent written works, estimate the agreement channel
on separate works and check whether its output probabilities
remain stable across baseline strata. Predeclare which
marks are candidates for role revelation. Compare the Brier
gain of nested calibrated decoders at both ends of the
probability range. The model predicts where a gain increase
is possible. An upper bound on rare agreement errors matters
because an observed zero does not establish an exclusive
output. For a reader test, use reversible clauses and vary
the availability of agreement forms separately from noun
forms and order. Elicit role probabilities before and after
the agreement cue, and check whether the fixed-channel model
predicts where the Brier gain changes.

## Reproduction

Run this from the package root with an unused output directory.
The script uses Bash, GNU Time, flock and Python 3.10 or later.

```sh
bash files/scripts/reproduce.sh /tmp/grammar2-revelation-replay
```

- Berdicevskis and Piperski (2020), sections 3.1 and 3.2,
  describe when verb agreement distinguishes two roles.
  https://aclanthology.org/2020.udw-1.4/
- Reid and Williamson (2011), sections 4.6 and 4.7, define
  the gain as a reduction in Bayes risk for binary experiments.
  https://jmlr.org/papers/v12/reid11a.html
- Kamenica and Gentzkow (2011), Proposition 1, give the
  mean-preserving condition on posterior probabilities.
  https://doi.org/10.1257/aer.101.6.2590
