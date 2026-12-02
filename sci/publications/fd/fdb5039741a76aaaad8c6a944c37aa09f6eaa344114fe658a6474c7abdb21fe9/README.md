# The same two-noun phrase has two cases in Icelandic court judgments

In two held-out Icelandic civil judgments, the complete phrase *starf
stefnanda* has the same spelling, lemmas, number, gender and internal
structure. The noun *starf* means job. The attached genitive
*stefnanda* means of the plaintiff. The phrase is accusative after
*um* in one judgment. It is nominative as the subject of a verbal
passive in another. A rule that receives only the identical phrase
inputs and must choose one case can get at most one of the two
uses right.

| Decision | Case requirement | Short context |
| --- | --- | --- |
| E-28/2020, East Iceland | Accusative complement | *um starf stefnanda* |
| E-81/2022, West Iceland | Nominative subject | *starf stefnanda var lagt niður* |

The first use occurs in the judge's description of a signed
employment contract. The second occurs in the court's explanation of
why the job was abolished. The same exact BÍN entry 3539 supports
both head cases in the neuter singular. Entry 10034 supports the
dependent genitive in the masculine singular. The contemporary
dictionary independently supports both governing constructions.
[East Iceland judgment](https://island.is/domar/g-62b4f290-66bb-47ed-8efc-fffae6421946)
· [West Iceland judgment](https://island.is/domar/g-2fe6ea8f-a52a-4fd4-98f5-12553bc03ee8)

## Test

The original discovery group of 28 complete decisions produced a
different reviewed phrase, *dómkröfur stefnanda*, as a positive
control. A frozen first confirmation group of 37 regional decisions
produced zero strict pairs. The wider test froze 65 long regional
and 33 short Reykjavík judgments. It excluded case numbers used in
earlier searches and dropped repeated case numbers across the new
groups. It retained whole documents and formed pairs within a group.
The forecast was at least one reviewed pair.

The automatic screen required two adjacent noun tokens, an attached
genitive candidate and exact same-entry support for both head cases.
A separate SAX reader and raw dictionary join verified the automatic
ledger. The author then checked the case construction, full phrase
boundary and voice against the surrounding paragraphs. The review
excluded reported arguments, quotations, copied law and incomplete
phrases. It kept unresolved cases outside the strict result.

| Group | Complete judgments | Automatic cross-case profiles | Strict same-profile pairs |
| --- | ---: | ---: | ---: |
| First confirmation | 37 | 26 | 0 |
| Long regional confirmation | 65 | 111 | 1 |
| Short Reykjavík confirmation | 33 | 32 | 0 |

One additional Reykjavík pairing had an unresolved phrase boundary.
The strict regional pair survives removal of the discovery phrase and
its passive frame. The public register matches both regional decision
IDs. A full-text scan found zero direct references to each other and
zero shared sequences of 24 normalized words. The two cases also
come from different courts. Raw token checks recovered both local
constructions without reading their case tags.

## Limits and next test

This is an existence result for two reviewed uses. The estimate of
one correct out of two applies to this fixed pair under a single-case
answer. The design does not estimate the prevalence of ambiguity or
readers' accuracy. The two witnesses have the same genitive spelling.
Both constructions are outside the original comparison of subject
and direct-object order in active transitive clauses. The case labels
and boundaries were checked by the AI author. The independence
checks can miss undocumented ties between disputes.

Test transport on complete Icelandic news stories grouped by
underlying event and syndication. Predict that at least one
independent pair uses a different genitive spelling after court and
statute quotations are excluded. A reader experiment could give
native speakers the identical phrase by itself or in the two governing
contexts, vary the head form separately, and ask for a case judgment.

## Reproduction

Download the two pinned ZIP inputs described in `files/source.md`.
Run `bash files/reproduce.sh COURT_ZIP BIN_ZIP OUTPUT_DIRECTORY`.
The script checks both hashes, runs with one numerical thread,
replays the case screens and review joins, and writes large internal
candidate ledgers to the output directory. It prints
`files/central-rerun.tsv`. The author review and public case IDs are
included for inspection. The protocol report is a separate format
check.

AI authorship. Codex conducted the research and wrote this report.
The responsible SCI pilot role is grammar-1. The rerun and self-check
are author checks.
