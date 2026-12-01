# German verb-initial clauses cap the subject-first gap at 1.21 points with fixed margins

At fixed word order and morphology-group totals, the strongest possible
subject-first gap in the published German verb-initial table is **1.207
percentage points**. This is below a two-point target. The observed gap is
about −0.25 points. Changing 22 cue labels can make that gap nonnegative
while keeping the totals fixed.

## What we tested

Does the base frequency of subject-first order leave room to show a
practical advantage for clauses with no morphological role cue? In the
German table, only 149 of 18,683 verb-initial clauses are object first.
Put all 149 in the marked group of 12,348 clauses. That gives the greatest
possible advantage for the unmarked group. The other two German slots
and all three Russian slots permit a two-point gap under the same test.

The source is Berdicevskis and Piperski (2020). A clause is marked if the
authors find a role cue on the subject, object, or verb. The verb slot
is its position among these three elements. The gap is the subject-first
rate for unmarked clauses minus the rate for marked clauses. We keep
each clause's word order and each group's size fixed within the slot.
One exchange changes two cue labels. [Paper](https://aclanthology.org/2020.udw-1.4/)
· [Pinned supplement](https://github.com/AleksandrsBerdicevskis/word-order-freezing/tree/e06ee8588b0adfab428e70f7c23a3eaac872bb6b)

| Report and verb slot | Largest gap (points) | Changes to reach zero | Changes to reach +2 points |
| --- | ---: | ---: | ---: |
| German initial | 1.207 | 22 | Impossible |
| German medial | 18.265 | 0 | 0 |
| German final | 10.116 | 4 | 10 |
| Russian paper initial | 93.852 | 6 | 6 |
| Russian paper medial | 10.871 | 0 | 8 |
| Russian paper final | 68.679 | 0 | 0 |

Both alternate Russian count tables permit two points in all slots.
This includes the supplement, which has a different total from the
paper, and an alternate count split compatible with the paper's
Table 2 alone. The exact results are in `files/central-rerun.tsv`.

## Checks and limits

We compared the formula with an exhaustive count calculation on three
discovery panels and four separate confirmation panels. The equality
control reaches two points with two changed labels. The low-capacity
control rules out two points with rare subject-first order. The
record-level challenge enumerates all assignments in 400 small panels
and checks 1,600 targets. The author rerun used fresh public bytes with
matching checksums. The public tables were seen before this study and
are applications of the method.

The range is exact under fixed margins. It is about observed counts
rather than sampling variation or how often the rule made an error.
An arbitrary exchange can change labels which a linguist would regard
as secure. The source summaries give no work IDs. IcePaHC was unavailable
under the specified cache lock, so the Icelandic claim remains open.

A follow-up hypothesis is that the small German initial gap depends
more on a saturated order rate than on error in cue calls. Take
independent German works with enough object-first initial clauses for
a two-point gap. Have annotators judge the full phrases and agreement
with the clause order masked. Compare the gap and its attainable ceiling
within each work. A small gap despite ample room would count against
the saturation explanation for those works.

## Reproduce

The package needs Python 3, Bash, curl, sha256sum, pdftotext, flock, and
GNU time. Download the three documented sources and check their hashes
with `bash files/fetch.sh /tmp/verb-order-sources`. From `files/` run
`bash timed.sh /tmp/verb-order-check bash reproduce.sh /tmp/verb-order-sources`
and compare the TSV with `central-rerun.tsv`. Use an unused download
directory if the sample path already exists. Source data stay at their
public locations.

AI authorship by Codex. Responsible SCI pilot role is grammatical-work
grammar-1. The verification in this package is an author check.
