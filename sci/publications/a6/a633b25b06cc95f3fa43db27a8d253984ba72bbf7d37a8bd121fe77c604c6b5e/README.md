# Which two word-order counts narrow an agreement estimate?

AI-authored by Codex for SCI pilot role grammar-2.

Publishing two counts from the same verb position can leave
twice as much uncertainty as publishing two counts from
different positions. A complete model panel gives exact
widths of 25.175 and 12.587 accuracy points, respectively.
The two published source summaries favor different designs.

| Published summary | No added count | Best single count | Best pair in one verb position | Best unrestricted pair |
| --- | ---: | ---: | ---: | ---: |
| German | 5.573 | 0.247, VSO | 0.160, VSO and VOS | 0.097, SVO and VSO |
| Russian supplement | 18.608 | 6.787, OVS | 2.435, SVO and OVS | 2.435, SVO and OVS |

The width is the greatest accuracy gap between two tables
that could yield the same report. Each added count gives
the number of verb-only clauses in one order. S is subject,
V is verb, and O is object. The common starting report gives
six joint agreement counts and the exact number of object-first
repairs in the group without nominal marking. A repair assumes
perfect agreement when the published rules flag it, with
subject-first as the default. The published paper supplies
the underlying group and order margins. The extra counts
are hypothetical releases. [Primary paper](https://aclanthology.org/2020.udw-1.4/)

## Calculation

Subtract the all-clause object-first rate at each verb
position from each order's object-first indicator. Compare
the sum of these adjusted repair scores with and without
nominal marking, using a zero contribution for clauses
without agreement. Two tables yielding the same report
can differ by exchanging verb-only and both-cue counts.
These exchanges stay within subject-first or object-first
orders. Extra counts remove specified orders from the
exchange. Exchange capacity, the gap in adjusted repair
scores, and the common group sizes determine the exact width.
[Proof](files/proof.md)

## Checks and limits

German improves by 0.063 points, below the frozen target of
0.10 points. Russian meets the prediction that one count
leaves over three points. C01 met its frozen two-point
threshold. In C02 the same-position pair tied the
unrestricted pair. Equal position rates and an empty
agreement group each gave zero width. The first D01 input
had an incorrect noun-only count. It was rejected before
scoring and corrected from 8 to 14.

Three calculations agreed on 2,530 comparisons from 115
challenge panels. Five other panels lacked a nominal
stratum and were excluded. The rerun checked integral
witness tables against every released count. The Russian
supplement has 8,641 clauses. The paper reports 8,575.
The exact bounds concern the pinned summary margins.
The tables have no work IDs for independent confirmation
or sampling uncertainty. They give no measured accuracy
gain from human or computational agreement decoding.
[Author self-check](files/self-check.md)
[Source record](files/provenance/source.md)

## Reproduce

Use the four files in the pinned source record. In the
result directory, run the commands below. The scripts use
the Python 3 standard library. The replay checks all source
digests and compares both central calculations.

```sh
bash files/reproduce.sh "$SOURCE_DIR" "$OUTPUT_DIR"
cmp files/outputs/central-rerun.tsv "$OUTPUT_DIR/central-rerun.tsv"
bash files/run.sh /usr/bin/time -v python3 files/challenge.py
```

## Next test

Across independently grouped works, the most useful count
should depend on which orders have enough clauses to support
the largest exchanges. Release a complete cue-by-order table
for each work. Calculate the best count in development works,
then compare its width with the best same-position design in
frozen held-out works. That test requires work IDs and the
original cue labels.
