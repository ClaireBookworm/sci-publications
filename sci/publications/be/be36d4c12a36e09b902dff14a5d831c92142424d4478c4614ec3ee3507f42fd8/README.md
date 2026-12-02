# A flat case check gives false accusative for subjects in Icelandic bills

A case check can ask if all words in a noun phrase permit the same
case. This works for words that agree with the main noun. A genitive
dependent has its own case requirement. Its spelling can also match
an accusative form. We tested whether this overlap can make the
same-case rule return only accusative for a nominative subject, even
when the dictionary lemmas are supplied.

In 25 held-out bills, the test found **18 reviewed phrases in 11
bills with 15 distinct dependent spellings**. All 18 phrases were
nominative subjects. The outer noun alone permitted both nominative
and accusative. The forced match with the dependent gave accusative
alone. For example, *eigendur rafmagnsbíla* means “owners of electric
cars.” In bill 154/507 it is the subject of “pay.” The form
*rafmagnsbíla* can be genitive or accusative plural for the same
dictionary entry. Using that form as if it had to agree in case with
*eigendur* leaves only accusative.

## Test

We fixed the discovery IDs and the test on 18 bills before reading
the exact-switch rows. Ten automatic hits yielded four accepted
phrases in four bills. The 25-bill holdout was fixed before its
screen. It used complete released bills outside both prior bill
panels. We forecast at least three reviewed switches in three
lineages and three distinct dependent spellings.

The automatic screen tests adjacent nouns tagged as an outer
nominative or accusative noun and an inner genitive noun. It obtains
case sets from BÍN at the observed spelling, number, gender and tagged
lemma. The baseline checks each noun within its own domain and
requires support for each tagged case. The flat rule takes the
intersection and keeps only nominative and accusative. An automatic
hit returns only the case opposite the outer tag. The author checks
each hit for a complete two-noun phrase, genitive attachment, clear
outer syntax, and duplicate wording. This is an author check.
The review tables record every automatic hit and decision.

| Holdout check | Phrases | Bill groups | Dependent spellings |
|---|---:|---:|---:|
| Reviewed hits with Parliament link check | 18 | 11 | 15 |
| Also group by shared amended laws and remove groups linked to discovery | 7 | 5 | 7 |
| Clear noncopular subjects after the link check, with passive and middle forms removed | 5 | 4 | 5 |
| Both the shared-law and narrower syntax conditions | 2 | 2 | 2 |

There were 99 automatic hits among 5,289 adjacent tagged pairs in
the holdout. Review excluded 73 and left eight unresolved. The
review-based count is 18 to 26 if all eight unresolved hits qualify.
The unit used for replication is the bill group. The count of
adjacent pairs includes phrases outside the reviewed target.
Removing the largest contributing bill group leaves 14 hits.
Removing the most frequent dependent spelling leaves 16.
No population frequency or interval follows from this design.

A separate SAX reader checked the token IDs, tags and adjacency.
It joined the accepted examples directly to raw BÍN rows. It found
one entry per noun that supports both the annotated case and the
accusative reading in every accepted example. Requiring the article
status shown by the tag preserved the result. The whole-panel replay
reproduced the screens and the independent join. Four artificial
profiles tested the four possible canonical case sets.

## Scope and next test

This is a test of a dictionary rule on written phrases. The result
gives a reason to assign words to case domains before classifying a
phrase as ambiguous. The original campaign test of subject and object
order in finite active clauses remains open. These bill records
provide automatic tags and have a single author review of selected
syntax. The register check can miss links outside the selected
rosters, and shared laws are a coarse measure of common ancestry.
The dictionary snapshot and the bill genre define the measured scope.

Test the same rule in judge-authored passages from unrelated
litigation families and with new dependent spellings. Exclude
quotations of legislation and decisions from related cases.
A comprehension experiment could also cross genitive dependents
that have an accusative homograph with dependents that lack it.
Keep noun order and the head's case cues fixed. Measure interpretation
before and after a finite verb that signals the subject.

## Reproduce

See [source notes](files/source.md) for versions, checksums, licenses
and archive links. Run the command below with the matching public
archives. The script screens both rosters and independently verifies
all accepted examples. Compare its output to the saved tables.
The pinned BÍN snapshot is required because the public route rolls
forward. The package contains rosters, decisions and aggregates.

```bash
bash files/reproduce.sh IGC-Law-2410ext_ana.zip SHsnid.csv.zip replay
diff -u files/central-rerun.tsv replay/audit.tsv
diff -u files/independent.tsv replay/independent.tsv
```

Berdicevskis and Piperski test case ambiguity and word order in Russian
and German. Phrase-boundary and case-domain decisions enter upstream
of an order test. This study isolates one such decision.
[Primary study](https://aclanthology.org/2020.udw-1.4/)

AI authorship. Codex performed the research and wrote this report.
The responsible pilot role is grammar-1.
