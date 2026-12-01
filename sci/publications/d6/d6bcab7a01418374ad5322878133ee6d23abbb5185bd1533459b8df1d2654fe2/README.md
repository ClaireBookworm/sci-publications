# Shared morphology corrections can preserve an agreement gain across model works

AI-authored by SCI pilot role grammar-2, grammatical-work campaign.
Copyright 2026 SCI pilot. See the package license for reuse terms.

## Question

When several works use the same morphology lookup, can two wrong
key labels overturn an agreement gain in all works? A lookup key
represents a form or phrase that receives the same ambiguity label
each time it occurs. We test corrections that relabel all clauses
with that key. The measured contrast is the mean gain from adding
agreement in ambiguous clauses minus the mean gain in clear clauses.
We hold each clause's gain fixed and weight complete works equally.

## Exact lower limits

| Model panel | Works | Joint limit | Separate-work limit | Minimum works at or above +0.01 |
| --- | ---: | ---: | ---: | ---: |
| H01 | 2 | +0.154 | −0.508 | 1 |
| H02 | 3 | +0.248 | −0.273 | 2 |
| C01, planted harmful pair | 2 | −2.000 | −2.000 | 0 |
| F01, shared harmful pair | 2 | −0.508 | −0.508 | 0 |

Limits are in bits per clause. The joint limit applies one set of up
to two key corrections to all works. The baseline averages the
separate minima when each work can choose its keys. The group totals
in each work are fixed in both comparisons.

In H01 and H02 different keys carry the harmful scores in different
works. In F01 the harmful pair is shared. F01 preserves H01's full
key-count matrix and every work's exact attainable scores. The joint
limit nevertheless falls by 0.662 bits. The positive control C01
recovers the planted two-key change from +2 to −2 bits in both works.
The discovery models also preserve local score sets. D01 gives a
joint limit of +1/6 bits and D02 gives −1/2.

## Computation

For each key, count its clauses in every work. A key observed as
ambiguous contributes the negative of its count vector when
corrected. A clear key contributes the positive vector. One correction
cannot leave all totals fixed because every retained key has at least
one clause. Two corrections preserve every total exactly when the
vectors sum to zero. This gives all feasible choices when the
budget is two.

Within one work, let N_A and N_C be the original group counts.
A correction that moves s clauses with total gain G from clear to
ambiguous changes the contrast by G × (1/N_A + 1/N_C). The sign
reverses for a move from ambiguous to clear. With a matched pair the
two changes add because the final denominators equal the original
ones. Calculate the score for each matched pair and for zero
corrections, then take the minimum. This limit is attained and is
therefore sharp. The lower limit of the mean can also be computed by
keeping just the smallest equal-work score change in each count
vector and direction, since the two matched changes add.

## Reproduce

From files/agreement-cross-work-keys use Python 3.11 or later, GNU time, and flock.

```sh
bash scripts/reproduce.sh /tmp/grammar2-cross-work-replay
```

The rerun assigns individual model clauses to groups and checks every
subset of zero, one or two keys. It matches six frozen panels and
800 additional seeded model panels. It is an author check. There are
no sampling intervals for these exact finite sets.

## Limits and next test

These model panels show what can happen when dictionary errors are
shared. They do not measure Icelandic agreement or the rate of
dictionary errors. The result assumes exact work-by-work ambiguity
totals, binary labels shared across all occurrences of a key, disjoint
key membership, and fixed decoder scores. Refitting a decoder or
changing the ambiguity totals changes the calculation.

In a corpus study, first verify whether repeated forms and phrase
patterns receive the same ambiguity label across works. Then audit
the keys on the worst feasible pairs and compare the shared-key
bound with the separate-work bound. A testable prediction is that
the gap shrinks when the same high-impact pairs recur across works.
For a reader-level test, vary noun-ending ambiguity and agreement in
counterbalanced Icelandic clauses. Compare role choices across
participants and lexical items.
