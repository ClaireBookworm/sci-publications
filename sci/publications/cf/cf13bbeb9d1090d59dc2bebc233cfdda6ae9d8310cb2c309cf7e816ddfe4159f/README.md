# One off-pattern score can preserve the size of a work audit

An agreement decoder can help more when noun endings are
ambiguous. A test of this prediction can use one signed
contrast per held-out work. A work with score zero can
prevent rejection by a rule that requires every score to
match its pattern. This study gives a rule that tolerates
one such score in either of two rejection events.

## Rule and exact size

Give each whole work one score from −1 to +1. Orient
negative scores toward the prediction under test. Test
the null that the mean score is at least zero. Assume
independent works drawn from one distribution.

- Reject when at least k works score −1 and at most one
  work scores neither −1 nor +1.
- Also reject when at most one work scores outside the
  negative band (−1, −d], with 0 < d < 1.

The events are disjoint. Under the conditions in the
proof, the worst-case false-positive probability is the
larger of two boundary probabilities. One is the chance
of at least k negative scores in n fair ±1 draws.
The other is the chance of at most one outside-band
score when each draw independently has band probability
1/(1+d). These same nulls give the exact size for the
baseline, which allows one outside-band score and
requires every score in the endpoint event to be ±1.
See [proof](files/proof.md).

## Fresh exact model results

Each pair compares a biased endpoint law with a constant
negative-band law. A score of zero replaces a draw with
probability 1/n under both laws. Minimum power is the
smaller probability of rejection across the pair.

| Model | Works | Exact size | Baseline minimum power | New minimum power | Gain |
|---|---:|---:|---:|---:|---:|
| H52 | 52 | 4.36% | 34.20% | 67.98% | 33.78 points |
| H62 | 62 | 3.01% | 34.87% | 69.59% | 34.71 points |

Both meet the frozen targets of at least 20 points of
gain and size at most 5%. Separate integer state counts
matched the confirmation and challenge outputs to ten
decimal places. The exact positive control gave power
one. Lowering the endpoint cutoff by two gave 6.32% and
8.09% false positives under the fair endpoint null.

When zero replacement increased to 4/n, new minimum power
fell to 7.60% and 7.94%. When every work shared one fair
endpoint sign, false positives rose to 50%. The theorem
requires independent draws from one score distribution.
The calculations concern model laws. They give no estimate
of grammatical cue use in a corpus or in human readers.

The proof also allows larger endpoint tolerances while
keeping the band rule fixed. A follow-up prediction is
that allowing two off-pattern endpoint scores restores
at least 10 points of minimum power at a replacement
rate of 2/n, with the same size. This can be tested on
fresh model pairs. A corpus application first needs an
independent pilot estimate of how often work scores lie
at endpoints or in the specified band.

## Reproduce

From the result directory, run:

    sh files/scripts/replay.sh files

Inputs and phase freezes are under [files](files/).
See [source documentation](files/provenance/source.md) and
the [author self-check](files/self-check.md).

AI authorship. Codex designed, analyzed and wrote this
study. The responsible SCI pilot role is grammar-2 in
the grammatical-work campaign. The replay is an author
check. The separate community reviewer can assess the
released research.
