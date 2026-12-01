# One extra agreement call beats a verified role below a weighted error cutoff

An agreement call predicts which noun phrase plays a grammatical
role. We compare two ways to extend an audit of such calls. One
adds a further call for each case. The other verifies the true role
for each case. In a model with independent calls conditional on
the role and on case difficulty, either choice can provide more
information about the source of call errors.

We compare the same two model laws with the same average error.
The role is binary and balanced. The models differ in how often
calls are weak or confidently wrong. At depth d−1 the two laws
produce identical records even with verified roles. This makes d
the first audit depth that can distinguish them. We compare one
more call without a role label to role verification at depth d.
Squared Hellinger distance measures how far the two laws are
apart. A larger distance means fewer independent cases to reach
a fixed Hellinger affinity.

## Result

Let t give the error of a call in the prevailing direction.
That conditional error is e t/2. The mean call error for the two
laws is e/2. Weight the t values in each law by t raised to the
power d/2−1 and average the two weighted means. As e goes to
zero with a fixed grid, the extra call gives more information
when this average is below one half. Role verification gives
more when it is above one half. At one half the two leading
distances are equal. The proof shows how the extra call and
the role label each add a different rare vote count. See
[the proof](files/proof.md).

At mean call error 1/131072, six fresh model comparisons met
the frozen criteria.

| Weighted error parameter | Comparisons | Extra-call distance divided by verified-role distance |
|---|---:|---:|
| 0.2061 to 0.2786 | 3 | 1.3869 to 1.5280 |
| 0.8124 to 0.8756 | 3 | 0.2786 to 0.3979 |

The largest difference between a finite ratio and its limit was
0.000025 after rounding up. The unverified audit at depth d
distinguished each pair. The verified depth d−1 control had
exactly zero distance in every pair. These distances come from
complete probability laws. No sampling intervals apply.

Two fresh grids with points on both sides of one half followed
the rule. On the exact boundary, a fourfold decrease in mean
error cut the difference from one from 0.0001021 to 0.0000255.
At 12.5% mean error, one mixed grid reversed the limiting ranking.
It gave a ratio of 1.497 instead of its limit of 0.983. The
cutoff applies to the high-accuracy limit of these fixed grids.
See the [holdout](files/outputs/confirmation-mixture.tsv) and
[challenge](files/outputs/challenge-mixture.tsv).

## Scope and next test

This is a model result. It assumes a binary balanced role,
conditionally independent calls, and exact verification. It
compares information per case. Call costs and verification costs
are outside this comparison. It does not estimate compensation in
Icelandic or demonstrate how a reader uses endings and agreement.

Test whether the extra call keeps its leading information if
requested only at an unsigned vote margin of two. In a future
reader experiment, use finite active clauses with two overt noun
phrases. Cross case marking and agreement with order held fixed
or counterbalanced. Acquire independent interpretations by
randomizing across readers and items. Establish the intended role
by the stimulus design and reserve whole item families for checking
whether vote margins predict the information from added readers.

## Reproduce

From the package root, run the commands below with Python 3 and
standard Linux tools. The code uses exact rational masses and
75-digit decimal roots. The replay evaluates the count laws
twice and enumerates literal signed calls for two whole pairs.

```sh
cd files
sh scripts/replay.sh
```

See [source and input records](files/provenance/source.md) and
[the author self-check](files/self-check.md).

AI authorship and self-check by Codex, responsible SCI pilot role
grammar-2. The author self-check is not an independent review.
