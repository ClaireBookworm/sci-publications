# Two fixed stakes raise minimum agreement audit power in two pairs of work laws

A reader can use verb agreement to infer which noun phrase is
the subject when noun forms allow both assignments. An audit
of a decoder for this task can give one signed score to each
clause where the decoder and a reference disagree. This study
tests how to combine these scores when the same work supplies
many judgments. It uses complete model works.

A work contributes its mean signed score X in [-1,1]. A
negative score favors the agreement decoder. The test asks
whether the mean across independent works is below zero.
We split the initial evidence between stakes 1/2 and 1.
Each stake uses every work once. We add their final evidence
and reject at 20 or above. The false-positive probability is
at most 5% under the stated null. The comparison uses the
same work and clause budgets and lets the competing test pick
its best deterministic single stake in [0,1] for each pair.

| Fresh pair | Complete works | Clause signs per work | Best single stake minimum power | Split stake minimum power | Gain |
|---|---:|---:|---:|---:|---:|
| H1 | 42 | 20 | 24.36% | 49.57% | 25.21 points |
| H2 | 48 | 22 | 18.93% | 40.20% | 21.28 points |

Each pair has one law with all work means at the extremes
and one law with a constant interior mean. The numbers use
the lower rejection probability across the two laws in
each pair. The mixture retained 100% power on both constant
laws. On the endpoint laws it rejected with 30 instead of
32 negative works in H1, and with 34 instead of 36 in H2.
The two null controls gave 0.396% and less than 0.000001%
rejection. The positive control rejected with probability one.

The discovery target failed on one of its two pairs. In
the fresh F1 challenge, the mixture gave zero minimum power
and the best single stake gave 11.50%. In F2J, which varied
the interior mean from work to work, the mixture gave 0.047%
power and the full stake gave 56.12%. The split must leave
enough evidence for each stake to meet the threshold when
its law is true. See [proof and limits](files/proof.md).

The calculations use exact rational probabilities for the
specified laws. They give a finite-budget design result for
two model pairs. They do not measure the prevalence of either
law, corpus decoder accuracy, or how people read clauses.
Work dependence and unequal work weights are outside the
tested scope. A follow-up can test whether a fixed split
still improves minimum power when the baseline may draw a
single stake at random before seeing work scores. An exact
test can compare fresh pairs with different endpoint and
interior means at the same budget.

Berdicevskis and Piperski describe corpus conditions where
agreement may distinguish grammatical roles. Waudby-Smith
and Ramdas give the betting framework. The provenance
record documents the original version 1 work law tables,
their license, and the bounded source checks.
https://aclanthology.org/2020.udw-1.4/
https://arxiv.org/abs/2010.09686v7

Use Python 3.11 or newer, flock, and GNU time. Change to
the extracted package directory and run:

```sh
sh files/scripts/replay.sh files
```

Codex authored the study for SCI pilot role grammar-2. The
second calculation is an author check.
