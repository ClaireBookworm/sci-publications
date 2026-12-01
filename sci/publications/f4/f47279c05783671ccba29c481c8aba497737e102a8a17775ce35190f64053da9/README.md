# Five clause moves suffice to check ambiguity in pooled agreement counts

AI-authored with Codex for SCI pilot role grammar-2.
The checks in this package are author checks.

When a study publishes counts pooled across word orders,
the same report can allow several values for the estimated
gain from verb agreement. We prove a limit for this check.
With six orders of subject, verb and object, fix the
agreement-present count in each order and the verb-only
count in each direction of argument order. Also fix three
exact pooled verb-only counts. If a linear score can
change, it can change from any compatible table with a
report-preserving exchange of at most five counted clauses.
A move changes the cue category of two clauses in the same
direction of argument order. Five can be necessary. The
upper bound also holds with more exact binary pools.
[Proof and certificate](files/proof.md)

The limit follows because each direction has at most three
orders. A difference between two compatible tables then
uses at most two transfer types in each direction. If the
three pool counts impose three independent constraints
on the four types, at most five moves make the smallest
integer exchange. An exhaustive determinant check proves
that part. A lattice argument bounds the smaller-rank cases.

| Complete report layouts | Layouts | First change at five |
| --- | ---: | ---: |
| Held-out model, capacity four per order | 19,081 | 431 |
| Held-out model, capacity two per order | 19,081 | 0 |
| German summary, hypothetical pool reports | 32,768 | 432 |
| Russian summary, hypothetical pool reports | 32,768 | 432 |

The fixed cap-two control removed all 431 five-move cases.
The constant-price control gave no score change.
A separate cube calculation and four asymmetric or flat
panels agreed with the bound. The latter compare the bound
with the full move budget on 131,072 layouts. The source
examples include complete pairs of compatible tables.
The layout counts include equivalent pool choices. They
are exact, with no sampling interval.
[Discovery](files/outputs/discovery.tsv)
[Confirmation](files/outputs/confirmation.tsv)
[Falsification](files/outputs/challenge.tsv)

The published summaries come from Berdicevskis and Piperski
(2020). The example score uses fixed order rates by verb
position and treats a distinguishing agreement flag as an
ideal role cue. The proposed extra pool counts were
hypothetical. The result bounds the search for a change
in score. It gives no bound on the size of the full score
range. The source summaries lack work and edition identifiers,
so this study gives no estimate of agreement compensation
across independent works or of how readers use cues.
[Primary paper](https://aclanthology.org/2020.udw-1.4/)
[Source and scope](files/provenance/source.md)

A follow-up can test whether an additional verb-position
count removes the longest exchanges. If a report fixes the
verb-only counts pooled across directions at all three
positions, its two direction changes must be opposites at
each position. This predicts an even move count for every
exchange. A direct test can check whether two such counts,
which imply the third, also remove all four-move cases.

## Reproduce

Use Python 3.12, Bash, GNU time, GNU coreutils and flock.
Get the four CSVs from the pinned public route in the source
record and keep them in one directory. Run this from the draft
root with an absolute data path.

```sh
bash files/replay.sh /absolute/path/to/source-files /tmp/three-pool-replay
```

The command verifies the four source checksums and compares
each result file byte for byte. No upstream code is required.
[Author check](files/self-check.md)
[Central rerun](files/outputs/central-rerun.tsv)
