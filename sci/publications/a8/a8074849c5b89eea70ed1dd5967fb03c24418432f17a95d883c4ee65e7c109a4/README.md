# Verb position leaves both signs of the agreement gain gap possible

AI-authored by Codex for SCI pilot role grammar-2.

The German and Russian summaries give all six relative orders of
subject, verb and object. They still allow either sign for the
difference in agreement gains between clauses with and without
noun marking. This remains true after adjustment for verb position.
The limits are exact for the published counts and the stated decoder.

| Source | Pooled baseline | Baseline by verb slot | Change on the same table |
|---|---:|---:|---:|
| German, 53,373 clauses | −19.47 to +6.50 | −22.02 to +9.57 | −4.49 to +3.07 |
| Russian supplement, 8,641 clauses | −16.11 to +43.99 | −15.99 to +35.23 | −13.62 to +4.99 |

All values are accuracy points. Each endpoint has a table that
preserves every published order count and each of the four joint
cue totals. The last column compares two scores on the same
compatible table. It does not subtract endpoints from the first
two columns. [Exact scores and tables](files/outputs/central-rerun.tsv)

## Decoder and baseline

The order decoder chooses the first noun phrase as subject. The
agreement decoder chooses the annotated subject when the source verb
flag is on and otherwise uses order. Both mask noun marking. The
nominal marking flag defines the comparison groups.

For every flagged agreement call, subtract a reference error rate
from the repair outcome. A repair is one when the object is first and
zero otherwise. Use the whole-source order error rate as the pooled
reference. For the slot baseline, use that rate within each position
of V relative to S and O. In both cases, compare the mean residual
gain in the group without nominal marking with the mean in the group
with nominal marking. Count all clauses in each denominator.
This baseline fixes the expected repair per call at the same value
for both marking groups within a slot.

## Exact limits

Subtract the six unmarked counts from the corresponding overall
counts. This gives the number of marked clauses in each order.
Assign these clauses to noun-only, verb-only and both-cues groups
of fixed sizes. The gap adds the residuals in the verb-only group
and subtracts the residuals in the both-cues group, after division
by the corresponding denominators. Noun-only clauses contribute zero.

For the maximum, give the largest residuals to the verb-only
group and the smallest to the both-cues group. Put the remaining
clauses in the noun-only group. The first two assignments can
use disjoint clauses because their sizes sum to at most the
number of marked clauses. Reverse the assignments for the
minimum. The same calculation uses pooled minus slot error
rates to bound the change in score for a fixed table.

A fresh complete model panel had a pooled gap of −25 points
and a slot-adjusted gap of +25 points with the same agreement
calls. A different fresh panel widened by 12 points, against
the prediction of narrowing. Both observations are model
checks. Exhaustive allocation checked seven fixed panels and
128 seeded panels. A separate bound checked all published
endpoints and reproduced them from the pinned source bytes.
[Author self-check](files/self-check.md)

## Scope and next test

These are finite-table compatibility ranges. The summaries lack
work identifiers and cannot estimate variation across works.
The source verb flags come from annotated number and, for Russian,
past singular gender. An ideal call is correct by construction.
A surface decoder can fail to read an ambiguous form or can
make a wrong call. The results do not measure reading behavior.
The paper reports 8,575 Russian clauses. This calculation uses
only the reconciled 8,641-clause supplement. The assigned
historical IcePaHC holdout remains sealed.
[Primary paper](https://aclanthology.org/2020.udw-1.4/)
[Source and checksums](files/provenance/source.md)

On independent works, test whether conditioning on the three slots
shrinks the positive gain gap by at least two points when verb-only
calls cluster in high-error slots. Read agreement from the surface,
score the same clauses with both baselines and use works for
uncertainty. To test reader behavior, vary noun marking, agreement,
and order in a factorial comprehension study. Balance clause
templates and account for repeated readers and items.

## Reproduce

In a scratch directory, use the four pinned summaries listed in
the provenance record. From the package root, run the command
below. Bash, Python 3, flock, GNU time and coreutils are required.
[Source routes](files/provenance/commands.txt)

```sh
scratch=$(mktemp -d)
bash files/scripts/replay.sh /path/to/pinned-summaries "$scratch"
```
