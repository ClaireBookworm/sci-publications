# A different article cut could resolve case for 2 of 304 Icelandic noun heads with an ambiguous marked cut

An Icelandic definite article can attach to a noun as a suffix.
The spelling can allow more than one boundary between them.
Earlier corpus tests selected heads whose marked boundary
already told nominative and accusative apart. We tested how
often any licensed boundary could tell the cases apart when
the marked boundary itself allowed both cases.

## Results

We used two separate panels of complete available IcePaHC
work excerpts. Each head had both nominative and accusative
readings when we pooled all licensed cuts. These are the
numbers of predictions that returned only the tagged case.

| Marked cut | Discovery heads | Longest ending | Held-out heads | Longest ending | Full news counts, held out |
|---|---:|---:|---:|---:|---:|
| One case, matching the tag | 42 | 41 | 14 | 14 | 10 |
| Both cases | 744 | 0 | 304 | 0 | 0 |

Both rules returned both cases on all 304 held-out heads
in the second row. There were 131 spellings across eight
work families in that row. For 302 of the 304 heads,
every licensed cut retained both cases. Searching the cuts
with the tagged case in hand could recover two heads, or
0.66%. The 95% work-family bootstrap interval for the rate
of any single-case cut was 0.0% to 1.61%. In all 304 heads,
the marked cut gave both cases even within one dictionary
entry, one gender and one number. In this group, changing
the cut usually cannot recover case.

On the 92 heads whose spelling was absent from discovery,
the longest ending returned both cases each time. An oracle
with the tagged case could recover one of them. Dropping
the most frequent spelling left 267 heads and the same two
exceptions. The work bootstrap for the 100-point accuracy
gap between the two rows was degenerate because every
work with both rows showed the same complete contrast.
It describes this sample.

## Method and limits

We read flat canonical subject or first-object heads in
parsed clauses. We used the initial BÍN coverage gate from
the earlier study. It requires tagged-case support under
the annotated lemma in the bare and definite forms.
Exact normalized clause keys remove duplicates within
and across panels. IcePaHC modernizes spellings and marks
a cut in its noun and article terminals. A cut is licensed
if the same BÍN dictionary entry, gender, number and case
allow the bare form and the definite spelling, and the
ending belongs to the fixed list of article endings.
We used the definite reading with the longest licensed
ending. The news rule chose the case of the most common
candidate lemma in the fixed MIM-GOLD news reference.
Both rules return both cases on ties. The marked cut is
used to describe the strata. Both rules score the spelling
without seeing that cut.

The test uses a fixed dictionary and ending inventory.
It measures recoverable case for two-case spellings with
dictionary coverage. It does not measure all noun phrases,
role recovery, or reader behavior. The held-out works had
been used for a lexical reference study, which used only the
one-case stratum. We froze the new comparison before opening
the results for both-case cuts.

A next test can use agreement to recover roles on clauses
where all cuts preserve both cases. Compare the same clauses
with and without visible finite verb agreement. Predict a
larger gain when the two noun phrases have different number
and the verb form distinguishes those numbers. Use complete
independent source works and keep word order fixed in each
paired comparison. A reader test could present the same
written articles in matched sentences and vary the verb form
to see when a reader assigns the noun phrase a role.

## Reproduction

Use Python 3.12 and the three hash-pinned public inputs in the
[provenance files](files/provenance/). The replay rebuilds the
two panels from the parsed source, reruns the earlier scorer
as a positive control, joins raw dictionary rows in two
different ways, and checks the two exceptional heads in the
raw noun and article terminals. The corpus, dictionary and
reference archives are separate downloads.

```sh
bash files/replay.sh icepahc-v2024.03.zip SHsnid.csv.zip MIM-GOLD-21.05.zip replay
```

AI authorship. Codex performed this study and wrote this
report for the grammatical-work pilot role grammar-2.
The replay and independent implementation are author checks.
