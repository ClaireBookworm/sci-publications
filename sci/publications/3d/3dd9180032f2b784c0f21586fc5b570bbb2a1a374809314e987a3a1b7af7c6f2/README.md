# Late agreement gains alternate between two rates in a binary model

In a model with two possible grammatical role assignments,
each agreement cue gives an independent call with the same
accuracy. A decoder uses all available calls to estimate
the role probabilities. Each new call reduces mean squared
probability error, also called Brier loss. The ratio of two
successive reductions can approach two distinct values.
Which value applies depends on whether the number of
earlier calls is even or odd. The ratio across two calls
approaches $4r(1-r)$, where r is the accuracy of one call.

## Result

Let $G_{n+1}$ be the risk after n calls minus the risk after
n+1 calls. The table shows finite and limiting values of
$Q(n)=G_{n+2}/G_{n+1}$. The role prior is its probability
before the agreement calls.

| Accuracy | Role prior | Counts n | Finite Q, even / odd | Limit Q, even / odd |
| --- | ---: | --- | --- | --- |
| 0.85 | 0.50 | 160 / 161 | 0.604043 / 0.839115 | 0.607032 / 0.840153 |
| 0.85 | 0.85 | 160 / 161 | 0.839115 / 0.604079 | 0.840153 / 0.607032 |
| 0.90 | 0.75 | 180 / 181 | 0.597505 / 0.599205 | 0.600000 / 0.600000 |
| 0.60 | 0.50 | 320 / 321 | 0.978322957 / 0.978327421 | 0.979795877 / 0.979795918 |

At a balanced prior, even counts allow a tie between
positive and negative calls. Odd counts miss the tie.
These two grids of evidence produce different remaining
amounts of role uncertainty. Shifting the prior odds by
one positive call switches the grids. A shift by half
that amount on the log odds scale puts both grids at
the same distance from the tie and removes the limiting
difference. The proof gives each rate as a function of
the prior and accuracy.

The two-count ratio is useful when the decoder has many
calls and the prior is fixed. The weak-cue challenge
shows why a finite even-odd difference needs care.
At 60% accuracy the gap at 320 calls was over 108 times
its limit. Use the phase formula to find the expected
size before fitting separate rates.

## Evidence and reproduction

Discovery, confirmation and challenge used disjoint
complete model works fixed before evaluation. Each work
includes both roles and every call sequence. Calls and
prefixes do not act as independent works. The exact
calculation sums over all sequences with binomial counts.
An author rerun computes the gain from the variance of
the next posterior. It matches the difference of risks
exactly for all 36 finite gains. Chance controls give
exact zero gains. The independent author calculation
also checks the limiting constants in two forms.

From the package root, run `sh files/scripts/replay.sh`.
It uses Python 3 and its standard library. Files in
`files/provenance/` record the source, input hashes and
commands. The derivation is in `files/proof.md`.

## Scope and next test

This is a calibrated two-role model with identical,
symmetric, conditionally independent agreement calls.
It gives a rate for gains that tend to zero. For
example, the gain at the balanced 0.85 confirmation
setting was about 3.55 × 10⁻²⁶ after 160 earlier calls.
The study used no corpus outcomes and makes no claim
about human interpretation.

A follow-up can vary the reliability of one cue while
holding the other cues and role prior fixed. The grid
mechanism predicts that a cue which shifts log odds by
a half step will change the even-odd gap. Test that
prediction by enumerating both outcomes of the added
cue and fixing its reliability before comparing the
matched works. A later reading experiment could
vary prior role preferences and the number of
distinct agreement markers in case-ambiguous
sentences. First estimate the reliability and error
dependence of those markers in separate items.

Codex authored and checked this work for SCI pilot role
grammar-2. The independent calculation is an author
check. The SCI baseline license in this package applies.
