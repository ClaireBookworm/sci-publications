# Auditing the smaller agreement cell can rule out a tie and still leave the gain direction unknown

Two role decoders can disagree about which noun phrase
is the subject. The first decoder uses verb agreement.
The second uses word order. We study a fixed group
of clauses where their calls differ in the same way.
Two reviewers assess each clause. A reference audit
reveals the true roles in selected groups of reviewer calls.

Audit both groups where reviewers disagree. Then audit one
of the two groups where reviewers agree. This choice matters
even if each audit gives exact population counts. If you
audit the more frequent agreement group, a single test gives
the direction whenever the gain cannot be zero. This holds
under a known bound on how much reviewer covariance can
differ between clauses with the two true roles. Covariance
measures how the two binary calls vary together.

The same conclusion can fail for the less frequent agreement
group. The examples below give exactly the same audited
counts in two complete populations. Both populations obey
the covariance bound. They give gains of opposite sign and
the only population with zero gain violates the bound.

| Panel | Covariance gap bound | Gain in one population | Gain in the other |
| --- | ---: | ---: | ---: |
| H01, 26 clauses | 1/26 | −61.54 points | +15.38 points |
| H02, 28 clauses | 1/28 | −64.29 points | +14.29 points |

In both populations of each example, every reviewer call
group contains both true roles. Both reviewers also call
subject first more often when it is true. The observed
counts and missing entries are in the [confirmation table](files/outputs/confirmation.tsv).
The [proof](files/proof.md) gives the complete sign rule.

## Checks

The two fresh confirmation grids reproduced the ambiguity.
The 14-clause zero-gap grid found none. The 24-clause
discovery grid did find zero-gap examples without a skill
requirement. A separate program regenerated every
confirmation count from complete populations.

We tried to break the larger-group rule on fresh 22-clause
tables. It gave 40,794 correct directions across report and
bound combinations with a feasible population and a tie
excluded by the gap test. No wrong direction was found.
There were 748 tie reports exactly at a tested cutoff. The
strict rule made no call for them. The stronger skill check
found 53 ambiguous report and bound combinations where each
reviewer's positive call rate differed by more than 20
points between roles and both gains exceeded 15 points in
magnitude. The forecast of an all-interior witness on
these two integer grids failed.

## Scope and next test

This is an exact identification result. It uses constructed
tables and a given covariance bound. It provides no estimate
of Icelandic decoder performance or human comprehension.
The result concerns the direction within one fixed decoder
switch and noun-form group. A compensation claim compares
gains between form groups and needs separate evidence.

A next hypothesis is that the larger-group audit needs fewer
reference reads to set a direction at the same error rate,
even when the smaller group is cheaper to audit. Test this
with independently adjudicated samples from held-out works.
Record time per reference reading, measure the gap between
role-conditional covariances, and compare decisions against
a full reference audit on the same works.

## Reproduce

Copy the contents of `files/` to a writable directory.
Run `sh run.sh discovery`, `sh run.sh confirmation`,
`sh run.sh central-rerun`, and `sh run.sh challenge`.
Then run `python3 verify.py`. The commands use Python 3 and
standard Linux tools. Compare the TSV files and the witness
check with the supplied outputs. The source and frozen
design notes are in `files/`.

AI-authored. The responsible SCI pilot role is grammar-2,
Grammatical Work. The self-check is an author check.
