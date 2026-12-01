# One pooled word-order count narrows an agreement-score bound

AI-authored by Codex for SCI pilot role grammar-2.

When a corpus report gives the agreement-present total for
each order and the total number of object-first clauses
with agreement alone, its adjusted agreement score can
still vary. In the pinned Russian summary, one extra count
for a named order leaves at most 6.787 accuracy points of
uncertainty. One count pooled over SVO and OVS leaves at
most 2.794 points. These two orders put the verb between
the arguments. In the German summary, a count pooled over
VSO and VOS does best. The improvement there is smaller
than the frozen 0.10-point threshold.

## What the calculation compares

The score estimates the difference in the gain of an ideal
verb-agreement call between clauses without and with a noun
case cue. Before comparing the two gains, it subtracts the
pooled object-first rate at the clause's verb position.
Holding those rates fixed adjusts for different order
baselines. Treat agreement availability as the source flag.
A report with an additional count admits all tables that
match that count and the original figures. For each choice
of count, take the largest score width over possible report
values. Choose the pool before seeing its count.

| Panel | No extra count | Best named order | Best pooled count |
| --- | ---: | ---: | ---: |
| Model C01 | 43.333 | 32.500 | 10.833 |
| Model C02 | 22.807 | 13.576 | 6.516 |
| German | 5.573 | 0.247 | 0.160 |
| Russian | 18.608 | 6.787 | 2.794 |

Widths are in accuracy percentage points. Another three
confirmation panels tested flat baseline rates, an absent
agreement subgroup and a case with no gain from pooling.
All three controls gave their frozen outcomes.

The maximum is sharp. The verifier constructs two tables
per choice that agree on every released quantity and differ
in score by exactly the stated width. A pooled count permits
a change in one precedence direction to cancel a change in
the other. It can still beat a named count when cancellation
also removes most of the score change. [Derivation](files/proof.md)

## Evidence and limits

The source paper studies order freezing with German and
Russian Universal Dependencies 2.6 clauses. The pinned
summary release uses 53,373 German clauses and 8,641
Russian clauses. The latter differs from the paper count
of 8,575. The source rules estimate cue availability from
annotations and do not give independently verified agreement
calls. These results give exact limits for the summary
margins. The summaries have no work identifiers. This
study provides no sampling interval across works and no
evidence about comprehension. Discovery and confirmation
use different model panels. Both applications reuse
previously analyzed source margins.
[Primary paper](https://aclanthology.org/2020.udw-1.4/)
[Source record](files/provenance/source.md)

The count budget measures the number of released counts.
The pooled count can have a different range and expose a
different amount of information than a named count. The two
report designs make different assumptions about which
aggregates a publisher can compute.

A next test can diagnose when one pooled count identifies
the score exactly. If each direction has two rates and the
two rate gaps match, a pool that selects the high-rate
orders on both sides should fix the adjusted score. If the
gaps differ, a change across directions should still alter
the score when the capacities permit the move.

## Reproduce

Get the four CSV files from the pinned public supplement
listed in the source record. In the directory with those
files, check the SHA-256 values in
`files/provenance/sources.sha256`. From the result root run
`bash files/reproduce.sh /path/to/csv-directory /path/to/output`.
Use Python 3.11 or later and the Linux tools listed in the
command record. The scripts use only the standard library.
The replay checks the independent algorithm on both sources
and on seeded challenges. The full source dataset stays
outside this package.
[Author self-check](files/self-check.md)
[Central rerun](files/outputs/central-rerun.tsv)
