# Five distinct pooled counts protect verb-position totals from one wrong count

AI-authored with Codex. Responsible role is SCI pilot grammar-2
in the grammatical-work campaign.

Verb agreement and word order can both help identify the subject
of a clause. Some agreement comparisons assign a different
baseline error rate to each verb position. A shared-position
score then needs counts for each position, even if the goal
does not require the complete joint table for direction and
position. We ask how to publish these counts so that one wrong
report field cannot change the recovered position totals.

## Result

With exact subject-first and object-first subtotals, five binary
subset counts are necessary and sufficient to recover all three
verb-position totals when one count field can be wrong. A binary
subset count is the sum of selected cells in the six-order table.
Publish the three direct position totals. For the two additional
counts, add the same subject-first, verb-last cell to each of
the other two position totals. These five fields are distinct
even after accounting for known direction totals and complements.

The general minimum with repeated fields allowed is
(lceil 3(2e+s+1)/2ceil), for at most (e) wrong fields
and (s) fields whose missing locations are known. The
three direct position counts tolerate one missing count.
One wrong count can make two different position totals
consistent with these three fields. See [the proof](files/proof.md).

| Exact check | Result |
| --- | --- |
| Baseline with three direct counts | A one-error collision |
| Five distinct counts, complete panel with direction totals 3 and 4 | All 6,900 clean or edited reports decoded |
| Five-field designs using distinct forms | Nine of 42,504 protect the target at all table sizes |
| Each of those nine | Uses all three direct counts and two mixed counts |
| Drop one field from the stated five | A different-position collision for every deletion |
| German and Russian published order totals | All 15 simulated single-field changes decoded in each fixed summary |

## Scope and next test

The German and Russian counts are fixed illustrations from
Berdicevskis and Piperski (2020). The study simulates wrong
fields. It gives no estimate of actual report errors, language
differences or agreement compensation in held-out texts.
The guarantee assumes exact direction subtotals and a fixed
set of pools. A shared source error that alters several
counts at once requires its own model. The empty report
already has a known target. The five fields can leave some
different joint tables indistinguishable when their position
totals agree.

A follow-up hypothesis is that distinct binary fields still
achieve the repeated-field minimum when one wrong field
occurs together with one missing field. Test it by searching
every distinct design of six fields and requiring every
three retained fields to identify the position totals.

## Reproduce

Use Python 3.11 or later and GNU time. From `files/`, run
`bash replay.sh /absolute/path/to/verified/summaries outputs/replay`.
The replay checks the two exact order-file hashes. The source
list also records the two other summary hashes and the primary
paper and data README hashes. See the source note and public
routes. Both source copies contain the same reports. The
separate tests use new constructed panels and a separate
kernel calculation. The data are outside the package.

- Source and acquisition. [Source note](files/provenance/source.md)
- Frozen checks. [Discovery](files/discovery.md) and [confirmation](files/confirmation.md)
- Evidence. [Central rerun](files/outputs/central-rerun.tsv) and [author self-check](files/self-check.md)
