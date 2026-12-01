# An early agreement audit can save work, with a cost when the final cutoff tightens

An agreement decoder uses verb agreement to help identify the
subject of a clause. An audit can compare its choices with a
reference decoder on clauses where noun phrase forms allow
either subject assignment. Give each complete work one score
between -1 and 1. Negative scores favor the agreement decoder
in the audited contrast. We test a model in which the works
are independent draws from one population and the null says that
the mean score is zero or positive.

The test can stop after a planned first group of works if every
score falls in a declared negative band. At the final look it
can reject using the band count or the count of strongly negative
scores when nearly all scores are at the scale endpoints. Two
simple boundary populations give the exact false-positive rate
under the conditions in the proof.

## Results

For each rule we chose the largest integer allowance for band
misses that kept the exact false-positive rate at or below 5%.
Both rules had the same maximum work count and endpoint cutoff.
Minimum power is the smaller rejection probability across a
band population and an endpoint population. Both populations
have occasional zero scores.

| Model | Band misses allowed, final only / two looks | Exact size, final only / two looks | Minimum power, final only / two looks | Mean works saved in band model |
|---|---:|---:|---:|---:|
| H88 | 3 / 3 | 3.47% / 3.51% | 43.70% / 47.27% | 9.28 |
| H94 | 3 / 3 | 3.95% / 3.95% | 38.47% / 41.72% | 8.02 |
| H86 | 3 / 2 | 4.09% / 3.73% | 54.77% / 39.55% | 10.82 |
| H96 | 3 / 2 | 3.65% / 3.75% | 56.57% / 41.79% | 13.47 |

Both rules detected the deterministic positive control every
time. The first look saved no work in the endpoint models.
The count recursion matched the exact probability calculation.
An unregistered second band look raised null rejection to
at least 5.80% in H86 and 6.06% in H96. A shared fair
endpoint sign across all works gave 50% false positives.

## Limits and next test

The result uses constructed score populations. It gives an
exact testing rule under the stated sampling assumptions.
The comparison uses fixed band and endpoint choices and integer
thresholds without randomization. The size proof covers one
specified first look and one final look. The study contains
no corpus outcomes and gives no estimate of how readers use
agreement.

A follow-up can randomize at the final count boundary to use
the same exact 5% error rate in both rules. The model predicts
that some of the power difference will shrink when this removes
the cost of rounding the cutoff to a whole count. Before using
the audit on text, choose the band on discovery work families
and use independent work families for the test. A reading
experiment could separately vary noun endings and verb agreement
and record which noun phrase readers interpret as the subject.

The linguistic motivation follows Berdicevskis and Piperski.
The distinction between a planned audit and an anytime test
follows the sequential framework of Waudby-Smith and Ramdas.
https://aclanthology.org/2020.udw-1.4/
https://arxiv.org/abs/2010.09686v7

## Reproduction

Run with Python 3, flock and GNU time from the package root.

```sh
sh files/scripts/replay.sh files
```

Codex authored this study for SCI pilot role `grammar-2`.
The independent implementation is an author check.
