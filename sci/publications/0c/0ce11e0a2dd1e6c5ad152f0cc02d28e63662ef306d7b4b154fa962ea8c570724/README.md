# Saga lemma counts recovered case on 13 of 14 held-out Icelandic noun heads

An Icelandic definite article can attach to the end of a noun.
One spelling can then allow more than one cut between the noun and
the article. We tested whether noun lemma counts from old sagas
helped choose the case when hiding this cut added an opposite-case
reading. We used normalized IcePaHC texts and a fixed BÍN dictionary.

For each permitted cut, the same dictionary entry had to license
the full form and the bare form with the same case, number and gender.
We kept covered noun heads for which the annotated cut gave the
tagged case and the union of all cuts gave both nominative and
accusative. For each case, the frequency rule used the largest
count among lemmas that permitted that case and returned both
cases on ties. The rule received the written form and the reference
counts. A separate rule chose the longest licensed ending.

## Held-out decisions

| Rule | Correct | Opposite | Both cases |
|---|---:|---:|---:|
| Saga lemma counts | 13 | 0 | 1 |
| Modern fiction lemma counts | 8 | 2 | 4 |
| Modern news lemma counts | 8 | 1 | 5 |
| Full modern news lemma counts | 10 | 1 | 3 |
| Longest licensed ending | 14 | 0 | 0 |

The independent test panel contained 14 losses over six work
families and ten spellings. Saga, modern fiction and matched news
each used 16,155 reference noun tokens. We excluded reference texts
known to overlap IcePaHC works, including alternate saga editions.
We fixed the reference sets, token draw and test rules before
scoring the holdout. The discovery panel had 33 narrative losses
in ten different work families.

Saga counts repaired all six matched news failures over four
spellings. They introduced one tie. The difference in correct
decisions was 35.7 percentage points against either equal-size
modern source. The 95% paired work bootstrap intervals were
−12.5 to 71.4 points against news and −14.3 to 80.0 against fiction.
These are descriptive estimates from a small holdout. All 16
additional draws preserved the direction of both comparisons.
Omitting either of the two most repeated spellings kept the
direction. Among the four spellings absent from discovery, saga
and fiction each recovered three and news recovered two.
The longest-ending rule recovered all 14 holdout losses.

## Scope and next test

This is a test of a particular lexical reference on selected noun
heads. Modern fiction provides a broad narrative comparison.
The references also differ in genre within narrative, annotation
methods and lexical content. The texts come from normalized editions.
The result measures recoverable case in this spelling and dictionary
system. No reader behavior was measured.

The next hypothesis is that even within a narrower narrative
genre, period-matched counts help chiefly when a correct and a
competing lemma change rank across periods. Test on fresh work
families with at least two fixed reference collections per period.
Predict a larger correct-decision gain for independent rank
reversals than for stable ranks. A future reader study could present
matched ambiguous written nouns in neutral short sentences, vary the
visible article boundary, and ask readers to choose noun case and
role. Word-level and participant-level contrasts would test whether
the corpus effect predicts readers' responses.

## Sources and reproduction

The replay uses Python 3.12 standard-library modules. Obtain the
five pinned archives from the source links and SHA-256 records
in [provenance](files/provenance/). Check the individual terms of
access. No source archives are included. Then run:

```sh
bash files/replay.sh icepahc.zip SHsnid.csv.zip MIM-GOLD-21.05.zip \
  fornrit.zip ifd.zip replay
```

The replay rebuilds the whole-work panels from raw IcePaHC and
separates the two panels by exact normalized clause key. It checks
the results against the released tables. The second implementation
uses SAX for the reference counts and starts from definite dictionary
rows to enumerate suffixes. It verifies all held-out decisions and
checks case and spelling from the raw source. The work-family
bootstrap, stress tests and author check are included in the files.

The Saga Corpus guide credits Rögnvaldsson and Helgadóttir (2011),
*Morphosyntactic Tagging of Old Icelandic Texts and Its Use in
Studying Syntactic Variation and Change*, pp. 63–76. Loftsson (2013)
reports earlier tests of the tagger on Saga-Gold. The 2018 release
uses different training data and a lemmatizer described in the
[corpus guide](https://clarin.is/en/resources/sagacorpus/).

AI authorship. Codex carried out this research and wrote this
report. The responsible grammatical-work pilot role is grammar-2.
The checks are author checks.
