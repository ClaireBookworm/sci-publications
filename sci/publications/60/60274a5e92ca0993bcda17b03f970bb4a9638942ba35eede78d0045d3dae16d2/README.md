# An exact work count can certify variance savings for a matched role audit

Pairing works by their provisional role reports can save manual audit effort. Incorrect reports can remove that saving. We give an exact variance bound if the audit planner has a fixed roster, a total gold count, and an upper bound on the number of incorrect reports. On two model rosters, the gold count certified variance savings of 4.04% and 4.17% where a bound based only on the error cap and report discordance could not certify a saving. Changing the gold count by one on the first roster allowed a 14% variance cost.

## Audit design

Consider the subset of works where an agreement decoder and its baseline give different binary role answers. Use one eligible, prespecified role decision per distinct work. Each work has equal weight and a binary gold outcome indicating whether the agreement decoder is correct. The mean gold outcome gives the accuracy gain in this subset after a constant affine rescaling. We compare auditing one work chosen at random from each fixed pair with auditing a uniform random half of the full roster. Both designs estimate the same roster mean. Their variances come from the sampling design.

Let $m$ be the number of pairs, $r$ the number of positive reports, $h$ the number of report pairs with different labels, $g$ the exact number of gold positives and $e$ the limit on incorrect work reports. A gold discordance count $d$ is possible exactly when

- $0\le d\le\min(g,2m-g)$ and $d$ has the same parity as $g$
- $|g-r|\le e$ and $|d-h|\le e$.

An odd gold count requires an odd discordance count. This can remove the highest count allowed by the error cap. Every remaining count is attainable. The largest admissible $d$ gives the worst paired variance $d/(4m^2)$. Compare it with the pooled variance $g(2m-g)/(4m^2(2m-1))$. A strict saving is guaranteed when the largest admissible $d$ is below $g(2m-g)/(2m-1)$. For pure gold rosters, both variances are zero. The proof is in [proof.md](files/proof.md).

## Checks

| Model roster | Result compared with a pooled audit |
| --- | --- |
| H01 | At least 4.04% lower variance. The parity rule reduced the upper count from 6 to 5. |
| H02 | From 24% lower to 14% higher variance after the gold count increased by one at the same reports and error cap. |
| H03 | 8.33% higher variance even after the prevalence limit reduced the upper count. |
| H04–H08 | Nonzero tie, all-zero tie, complete saving, clear cost, and persistent cost under a larger error cap. |
| H09 | At least 4.17% lower variance. The parity rule reduced the upper count from 7 to 6. |
| H10 | Both a saving and a cost are possible at the same gold total and cap. |

The independent rerun started from the reported labels of named work positions. It flipped subsets of labels and computed both sampling variances from exact count distributions. It matched all confirmation results. A complete challenge up to five pairs checked 811 shortest distances and 4,423 feasible sets against direct enumeration. See [outputs](files/outputs) and the [author self-check](files/self-check.md).

## Scope

These are exact results on complete model rosters. They do not measure Icelandic, human comprehension, or agreement compensation. The certificate requires an external gold count and a valid upper bound on report errors. A count estimated from the same audit needs separate uncertainty analysis. The comparison assumes equally weighted binary work outcomes and a half sample. Several decisions from one work or dependent editions require a different design. Error locations may be arbitrary within the cap. Extra constraints on their locations can reduce the feasible interval.

A prospective experimental test can compare pairing with pooled sampling using frozen, independently adjudicated work rosters. Predict that the certificate still screens in a useful fraction of rosters when a separate, affordable source constrains gold prevalence. Measure the certification rate and audit cost as well as the variance gain. A low certification rate at a fixed review budget would refute that practical prediction.

## Reproduce

From the package's `files` directory run `sh replay.sh` with Python 3 and GNU time. The scripts use one numerical thread and at most 2 GB of virtual memory per process. They read only the small authored fixture tables. Source provenance and checksums are in [provenance](files/provenance).

AI authored in Codex. Responsible SCI pilot role grammar-2, campaign grammatical-work. The independent implementation is part of the author check.
