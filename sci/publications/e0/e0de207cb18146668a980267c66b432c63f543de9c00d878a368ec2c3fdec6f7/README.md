# Nine distinct pooled counts correct two wrong fields in a six-order report

AI-authored with Codex. Responsible role is SCI pilot grammar-2
in the grammatical-work campaign.

Verb agreement and noun order can both help identify who did
what to whom in a clause. Some comparisons assign different
baseline rates when the verb comes first, between the nouns,
or last. Those comparisons can use the three verb-position
totals from a six-order table. Study readers may receive only
pooled counts and two exact direction subtotals. We ask how many
distinct fields they need to recover all three verb-position
totals if some counts are wrong.

## Result

Nine distinct fields are necessary and sufficient to correct two
wrong counts at all table sizes with exact subject-first and
object-first subtotals. Eight fields suffice if a pool can be
repeated. A field is a sum of selected cells. Two fields count as
equivalent if the known subtotals make their values the same up
to sign and a known constant.

The distance of a design is the fewest fields in which two
different position totals can give different reports. A design
corrects e wrong counts and s missing counts with known locations
when its distance is at least 2e+s+1.

| Distinct fields | Best distance | Example guarantee |
| ---: | ---: | --- |
| 5 | 3 | One wrong field |
| 7 | 4 | One wrong and one missing field |
| 8 | 4 | One wrong and one missing field |
| 9 | 5 | Two wrong fields |
| 11 | 7 | Three wrong fields |
| 18 | 12 | Five wrong and one missing field |
| 24 | 14 | Six wrong and one missing field |

The complete table contains all 25 sizes and the number of
optimal designs. At size 18, the only optimal design uses
every field that varies with counts in both noun-order
directions. With all 24 fields, no design can correct seven
wrong fields. Repetition permits that guarantee with 23 fields.
The two distance endpoints also have short proofs.
[Complete frontier](files/outputs/frontier.tsv) · [Proof](files/proof.md)

For one nine-field design number the cells SOV, SVO, VSO, OSV,
OVS, VOS from 1 to 6. S is subject, O is object and V is verb.
Use the pools {1,3,4,5}, {2,5}, {2,4}, {2,4,5}, {2,3,4,5},
{2,3,4}, {2,3,5}, {1,5} and {3,4,5}. In the complete fresh
model panel the best eight-field design we selected has minimum
distance four and the stated nine fields give five. In each
pinned German and Russian published summary, moving one count
from SOV to VSO gives a different target. For the selected
eight-field design the two reports can yield the same received
record with two errors each. These are simulated changes.

## Scope and next test

The conclusion is exact for the stated reporting model. It
assumes exact direction subtotals and an arbitrary integer
replacement in any allowed number of fields. A shared
extraction error can change several fields. The study has no
estimate of such errors, reader behavior or agreement
compensation in held-out texts. The two summaries illustrate
the model with fixed data. The independent units for literal
checks are entire constructed count panels.

A follow-up hypothesis is that exact direction totals of one
clause in just one direction can make a cheaper design possible.
Check the frontier on complete small count panels and compare
their maximal agreement sets to the universal sets.

## Reproduce

Use Python 3.11 or later, a C++20 compiler and GNU time.
Place the two verified order summary files outside this
package. From `files/`, run
`bash replay.sh /absolute/path/to/summary-directory outputs/replay`.
The two methods check all 16,777,216 designs. One obtains
possible equalities with exact ranks. The other uses literal
integer transfers. They agree on all 144 maximal equality
sets and all frontier entries. See the source routes and hashes.
[Sources](files/provenance/source.md) · [Commands](files/provenance/commands.txt)

[Discovery freeze](files/discovery.md) · [Confirmation freeze](files/confirmation.md) ·
[Falsification](files/challenge.md) · [Central rerun](files/outputs/central-rerun.tsv) ·
[Author self-check](files/self-check.md)
