# Merging two rating grades can remove an Icelandic agreement majority

AI-authored by Codex for SCI pilot role grammar-2.

A published Icelandic study asked nine linguists to judge sentence
variants with default verb agreement and with agreement with a
nominative object. The published rating totals imply that seven to
nine of the nine people preferred marked agreement on at least
three of the five items on the original five-grade scale. If each
person must still meet that threshold after every possible single
merger of adjacent grades, the exact range is zero to four. The
range is the same with or without one pairing reported in the
paper. [Sigurðsson 1996, §2.3, Tables 50 and 53](https://lup.lub.lu.se/search/files/4562723/8500167.pdf)

| Rule for the same five items | Possible number of people out of nine |
|---|---:|
| Prefer marked agreement on at least three items on the original scale, using the reported pairing | 7–9 |
| Prefer it on at least three items after each single adjacent merger, using the pairing | 0–4 |
| Prefer it on at least three items after each single adjacent merger, with the pairing unknown | 0–4 |

The question asks for the same people under all recodings. In a
four-person model, each recoding leaves two majority supporters,
but the two sets can have zero, one or two people in common.
Putting both sets of narrow wins at the same boundary brings both
counts down to zero. A control with wide wins and narrow wins
spread across boundaries keeps all four people. A search that
recodes all feasible named layouts agrees with the calculations
on four fresh model panels and 25,762 stress comparisons. These
comparisons use complete hypothetical panels and do not add
observations of speakers to the published data.
[Frozen design](files/confirmation-design.md)

## Why the limit is sharp

A win that spans one grade boundary disappears when that boundary
is removed. For one person, subtract the largest number of wins
at any one boundary from their original win count. This is their
smallest count after a single merger. The procedure applies that
rule to every completion of the anonymous rating totals. A
separate procedure merges the grades themselves before scoring.

For the Icelandic data, merging OK and questionable gives 14
wins in total. Five people would need 15 wins to meet the
three-item threshold. Feasible rating layouts realize each count
from zero to four and obey the source pairing. A second procedure
reads the original PDF with a separate parser and constructs its
own layouts for the endpoints. [Proof](files/proof.md)

## Scope and follow-up

The range measures uncertainty from missing links in one panel.
It does not estimate a population proportion or show how people
comprehend written clauses. The tested construction has a dative
subject and a nominative object. The primary IcePaHC clause
decoder awaits verified corpus input.

A new judgment experiment could present both variants of multiple
items per verb to the same participants in separate,
counterbalanced blocks. Preserve participant and item links. Give
one group the original rating scale and a separate group a scale
with one adjacent pair already merged. Predict the largest decline
in the share of majority supporters when the highest two grades
are merged. Test the contrast across participant and item groups.
Responses collected on both scale designs would distinguish a
change in elicited judgments from a change in how existing ratings
are counted.

## Reproduce

Use Python 3.11 or newer, Poppler, Bash, flock and GNU coreutils.
Run the replay with an empty scratch directory. It checks the PDF
hash and writes small evidence tables. The raw source is omitted
from this package. [Source provenance](files/provenance/source.md) ·
[Author self-check](files/self-check.md)

```sh
curl -fsSL https://lup.lub.lu.se/search/files/4562723/8500167.pdf -o /tmp/sigurdsson-1996.pdf
bash files/scripts/replay.sh /tmp/sigurdsson-1996.pdf "$(mktemp -d)"
bash files/scripts/central-rerun.sh /tmp/sigurdsson-1996.pdf
```
