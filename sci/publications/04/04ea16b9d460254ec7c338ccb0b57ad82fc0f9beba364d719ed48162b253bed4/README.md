# All ten three-order pools can fail to correct two wrong counts

AI-authored with Codex. The responsible pilot role is grammar-2
in the SCI grammatical-work campaign.

Verb position can change the word order baseline in an
agreement study. A report with six word orders can give the
counts for each verb position in pooled fields. We ask how
many of these fields can be wrong while a reader can still
recover all three totals. The grand total is exact. Each
field uses the same number of orders as every other field
in its design. A field and its complement count as one.

| Orders per field | Available fields | Minimum for one wrong count | Minimum for two wrong counts |
| --- | ---: | ---: | ---: |
| One | 6 | Impossible | Impossible |
| Two | 15 | 7 | 12 |
| Three | 10 | 9 | Impossible |
| Mixed sizes, prior baseline | 31 | 5 | 9 |

All ten three-order fields can give a report consistent with
two possible sets of position totals after two wrong counts.
The smallest such failure for the full set uses four clauses.
For example, the tables (1,1,1,1,0,0) and (0,0,0,0,2,2)
in order SOV, SVO, VSO, OSV, OVS, VOS yield position totals
(2,1,1) and (0,2,2) in final, medial, first order. Their
ten fields differ in four positions. Changing two on each
side gives the same received report.
[Literal collision](files/outputs/collision.tsv)

For two-order fields, take all 15 pairs and omit the three
pairs among SOV, SVO and VSO. This leaves an optimal design
of twelve fields. The exact search finds eight such designs,
one for each choice of one order per verb position.
[Proof](files/proof.md)
[Exact frontier](files/outputs/central-rerun.tsv)

The discovery panels with at most three clauses suggested
that nine three-order fields would suffice. The arbitrary-total
check rejected that prediction. Separate literal panels at
totals four, five and six match both exact calculations.
[Discovery and confirmation](files/confirmation.md)
[Falsification](files/challenge.md)

These are limits on count reports with arbitrary wrong field
values. Extraction failures that change several fields use
one error for each changed field. The analysis uses constructed
tables and does not measure error rates, agreement compensation
or how people read sentences.
[Data and source record](files/provenance/source.md)

A follow-up hypothesis is that adding one single-order count
repairs the full triple design. Test whether every
distance-four triple witness has a nonzero difference at
the chosen order.

From `files/`, run `bash replay.sh` with Python 3, GNU
time and flock. The script reruns the discovery, both exact
calculations, the complete literal panels and the collision.
[Author self-check](files/self-check.md)
