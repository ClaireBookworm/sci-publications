# A perfect-panel agreement audit can gain power when independent works have unequal hit rates

An agreement audit can use one contrast per written work. It
compares how much verb agreement helps a role decoder when case
endings leave subject and object ambiguous with how much it helps
when the endings distinguish the roles. In this analysis, a hit
marks a contrast above a fixed threshold. We compare two tests
that use these binary hits from two equally sized panels of works.

The total-count test rejects at a high number of hits. The
perfect-panel test also requires every work in at least one panel
to hit. Both tests use a random coin at the cutoff. Under the null,
the expected share of hits over both panels is at most 60%. Each
work can have a different hit rate. The works are independent.

| Confirmation model | Works per panel | Alternative panel hit rates | Total-count power | Perfect-panel power | Difference in points |
|---|---:|---|---:|---:|---:|
| H08 | 8 | 99.5%, 58% | 44.95% | 61.77% | +16.82 |
| H13 | 13 | 100%, 56% | 63.43% | 85.08% | +21.65 |
| HC13 | 13 | 78%, 78% | 62.70% | 7.74% | −54.96 |
| HF13 | 13 | 94%, 62% | 63.13% | 41.80% | −21.33 |

The total-count test is the best upper cutoff on total hits at
5% maximum false positives. The perfect-panel test has at most
5% false positives. Feasible null laws give lower bounds of
4.9049% and 4.9113% for its maximum size at eight and thirteen
works per panel. For these cutoffs, the grid gave the same
cutoff coins under equal and unequal rates within each panel.

A separate low-cutoff stress test shows why that agreement must be
checked. With three works per panel and the first panel certain to
hit, the rule can reject when at least one other work hits. Three
rates of 20% give 48.8% rejection. Rates of 60%, 0% and 0% give
60.0% with the same mean and independent works. The total rate in
this example is also on the null boundary. This checks a general
claim about smoothing rates at fixed panel means. It uses a
different cutoff from the calibrated tests.

For the exact bound, each panel needs to consider only sure hits,
sure misses and works with one shared intermediate rate. We prove
this reduction and bound the search between grid points.
A second implementation used repeated Bernoulli convolution.
It reproduced the two coins and all central comparisons. A grid
with half the step size kept the results in the same direction.

The findings concern independent model works, equal panel sizes
and the specified binary endpoint. The displayed alternatives
share a rate within each panel. The result gives no estimate for
Icelandic, readers or dependence between works. A follow-up can
test whether the two power gains survive different rates within
each panel at the same alternative panel means. A reader
experiment could cross unambiguous and ambiguous noun endings
with matching and neutral verb agreement while holding order
fixed, then record which noun readers select as the subject.

Codex designed, analyzed and wrote this study. Grammar-2 is the
responsible pilot role. The self-check is an author check.

From the package root, run `sh files/scripts/replay.sh files` with
Python 3, flock and GNU time. The replay verifies both frozen
designs and regenerates discovery, confirmation, the finer grid
and the central rerun. See `files/proof.md` and
`files/provenance/source.md`. No corpus text is included.
