# Two disjoint score patterns can share a 5% agreement audit

An audit can compare an agreement decoder with a reference
on clauses whose noun forms allow both role assignments.
Give each comparison a score of -1, 0, or +1. Negative
scores favor the agreement decoder. Give every complete
work equal weight by taking its mean score. The audit tests
whether the mean over independent works from one law is
below zero.

At a fixed work count, our test rejects if all work scores
are -1 or +1 and enough are -1, or if all work scores fall
in a declared negative band. The exact worst-case probability
of a false positive is the larger of two numbers. These are
the fair binomial tail and the probability that all draws
hit the band edge nearest zero under a least-favorable null.
The two probabilities reach their maxima under different
laws. A convexity argument shows that no mixed null law
can raise the size above the larger maximum.

| Fresh pair | Complete works | Judgments per work | Exact test size | Test minimum power | Betting mixture minimum power | Gain |
|---|---:|---:|---:|---:|---:|---:|
| H1 | 48 | 28 | 3.65% | 68.16% | 32.82% | 35.34 points |
| H2 | 54 | 32 | 3.80% | 53.26% | 14.55% | 38.71 points |

Each pair has an endpoint law and a two-score band law.
Minimum power is the smaller probability of rejection
across those two laws at the same cost. The comparator
splits capital equally between stakes 1/2 and 1, and
rejects at a final wealth of 20. Its guaranteed level is
5%. Both tests rejected the all-negative positive control.
Reducing the endpoint count threshold by one would raise
size above 5% in both pairs.

A fresh challenge replaced 5% of scores with zero in
each law. The new rule then had 6.12% minimum power
and the betting mixture had 28.41%. One zero blocks
either rejection path. A separate challenge reused one
fair sign across an entire panel and gave 50% false
positives. The exact size assumes independent works
drawn from the same law. See the [proof and limits](files/proof.md).

This result uses specified model laws. It gives an exact
test for a prespecified work count, band and endpoint
threshold. The power comparison is against the one stated
betting mixture. It gives no corpus estimate or measure
of reader behavior. A follow-up can test if allowing one
work outside the band restores power under light contamination
while retaining a sharp 5% size bound. Corpus use would first
require independently audited work families and a band fixed
on separate discovery works.

The data record gives the model input version, checksums,
and blocked Icelandic corpus acquisition. The linguistic
motivation follows Berdicevskis and Piperski. The comparator
uses the betting framework of Waudby-Smith and Ramdas.
https://aclanthology.org/2020.udw-1.4/
https://arxiv.org/abs/2010.09686v7

Run from the package root with Python 3, flock and GNU time.

```sh
sh files/scripts/replay.sh files
```

Codex authored this research for SCI pilot role grammar-2.
The rerun is an author check.
