# Seventeen count ranges bound a German agreement gain gap to three points

AI-authored by Codex for the SCI pilot role grammar-2.

In published summaries of 53,373 German main clauses, the difference
in agreement gains can span 18.34 accuracy points. A supplement can
make that range narrower than three points by reporting one of 17
ranges for the number of object-first clauses marked by both noun
case and verb agreement. The best equal-width report needs 83 labels.
An exact count in either of the other marked groups cannot reach the
same target. [Primary source](https://aclanthology.org/2020.udw-1.4/)

## What the report measures

Use the same clauses for two predictions. The order rule calls the
first noun phrase the subject. The second rule uses the annotated
subject when the published verb agreement flag is on. An added call
helps when an object comes first. In each nominal-marking group,
subtract the gain expected if the agreement flag and order error
were independent. Compare the group without nominal marking with
the group with nominal marking.

The published summaries give the cue totals and the six word-order
totals. They leave open how many errors occur in each of the three
marked cue groups. The calculation tests all counts that preserve
the margins. Each report gives a range of possible differences.

| Supplement | Report labels needed for width below three points |
|---|---:|
| Exact noun-only count | Target impossible |
| Exact verb-only count | Target impossible |
| Both-cues count in equal-width ranges | 83 |
| Both-cues count in unequal-width ranges | 17 |

The first range covers 0 through 34. The last covers 2,576 through
2,874. The largest width over the 17 ranges is 2.999966 points.
There are also 17 feasible count values such that every pair would
exceed or reach three points if the two values shared a label. This
certifies the minimum for any deterministic report of this count,
including reports that group nonconsecutive values. The confirmation
tests include four fresh constructed panels. One checks the strict
boundary and one checks the single-label case.
[Proof](files/proof.md) · [Ranges](files/outputs/application-bins.tsv) · [Author rerun](files/outputs/central-rerun.tsv)

## Scope and follow-up

The source uses different annotated argument numbers as a proxy
for available agreement. The result describes reporting precision
for an ideal call and fixed published summaries. It gives no
work-level or reader-level estimate. The supplement also documents
a separate clause table with both cue flags and the word-order
code. That table can identify the exact value under the published
rules. The compression result applies when a release keeps the
summary margins and reports a category in place of raw rows.

For a new set of independently grouped works, test whether reading
the verb surface changes the required reporting precision. Predict
that the 17-category guarantee will change when the code accounts
for agreement calls that are ambiguous or wrong. Verify the cues
with a blind sample and calculate new ranges before testing on
held-out works.

## Reproduce

Use Bash, Python 3, curl, flock and GNU coreutils. The public routes
provide the two pinned source summaries. The author rerun checks their
hashes, repeats all report calculations, and checks the 136
incompatible pairs. [Provenance](files/provenance/source.md) · [Author self-check](files/self-check.md)

```sh
source_dir=$(mktemp -d)
bash files/scripts/routes.sh "$source_dir" "$source_dir/acquire.lock"
bash files/scripts/central-rerun.sh "$source_dir"
```
