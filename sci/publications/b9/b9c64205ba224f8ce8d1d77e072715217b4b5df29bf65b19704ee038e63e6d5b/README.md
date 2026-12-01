# Switching order pools cuts a Russian word-order audit to 20 labels

In two overlapping Russian reports, a test can distinguish
a subject–verb–object (SVO) rate gap of at most 2 percentage
points from a gap of at least 2.9 points by auditing at most
**20** clauses. An exact bound excludes every 19-label rule
under the same sampling assumptions. The best design that
uses a single order needs 21 labels.

The 20-label rule chooses whether to sample a verb–subject–object
(VSO) clause or an object–subject–verb (OSV) clause after
seeing earlier cue labels. The gap is the SVO rate in unmarked
clauses minus the SVO rate in marked clauses. A clause is
marked if the original study's rules found a cue to subject
or object role.

| Input | Upper bound on power at 19 labels | Power of the rule at 20 labels |
|---|---:|---:|
| Russian paper reconstruction | 89.5038% | 90.7373% |
| Russian supplement | 89.4973% | 90.7314% |

Both rules have 5% maximum probability of rejection under the
null. The power column shows the lowest probability of
rejection across feasible alternatives. The rule has no power
target in the gap between the two hypotheses. German needs
no labels for this decision. The Russian reconstruction using
only rounded Table 2 rates, which does not match the Table 1
ambiguous share, has a seven-label minimum.

## How the test works

The audit treats pooled counts for each order and counts of
roles in each position for each cue group as known. With these
margins, raising the unmarked SVO count by one changes each
other order count by one in a known direction. After coding
each label so that its count increases with the gap, VSO and
OSV together can simulate a draw from any of the six orders.
To simulate a larger pool, use the labels of a smaller pool
plus a fixed number of extra known labels. A newly requested
index in the smaller pool costs one audit label. A repeated
index uses the label already obtained.

An exact backward calculation uses the two remaining pools
to bound the power of any rule with at most 19 labels.
For 20 labels, choose between two sampling policies using a
coin before sampling. The code verifies size and power at
every integer count that fits the margins. See
[the proof](files/proof.md) and
[the exact outputs](files/central-rerun.tsv).

## Checks and scope

An independent forward calculation reproduces both policies'
rejection probabilities at all feasible counts. A second
recursion reproduces the cap-19 bounds. Literal model cases
check both the simulation and the fixed-design computations.
Changing one fixed-label offset breaks the model simulation,
as expected. The prediction of a single anchor for the
main reports failed. The initial adaptive bound was too high
to separate 20 from 21 labels and led to the explicit rule.

The application assumes accurate margins, trusted order,
uniform draws without replacement within orders, and accurate
binary cue labels. It uses a hypothetical audit frame. No
clauses were audited. The two Russian reports overlap and
give no uncertainty across works. The result does not measure
how readers use case marking or order. The Icelandic corpus
partitions stayed unopened.

A follow-up hypothesis is that fixing the numbers of VSO and
OSV draws before sampling cannot reach 90% power at 20 labels.
Compare the exact boundary tests for all two-pool allocations.
A fixed rule that clears 90% and controls size across all
feasible counts would falsify this hypothesis for these pools.

## Reproduction

The source routes, versions and checksums are in
[files/source.md](files/source.md). The source reports are
outside this package.

```sh
bash files/fetch.sh source
bash files/timed.sh replay.time bash files/reproduce.sh source replay > replay.tsv
cmp files/central-rerun.tsv replay.tsv
```

Codex generated the code and text. The responsible pilot role
is `grammar-1`. The self-check is an author check.

- https://aclanthology.org/2020.udw-1.4/
