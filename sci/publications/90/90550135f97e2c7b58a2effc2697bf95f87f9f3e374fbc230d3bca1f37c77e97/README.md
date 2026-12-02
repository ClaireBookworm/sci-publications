# Separate case checks recover tagged case in Icelandic noun phrases with embedded nouns

A role study needs to know which written words constrain the case of
an argument. An adjective can agree with the outer noun. A noun within
a prepositional phrase or a possessor can have its own case. We measured
how often a dictionary-based case screen loses a tagged outer case if it
requires the embedded noun to allow the same case.

## Test

We used the Icelandic-PUD 2.19 translations of news and Wikipedia excerpts.
We used every released sentence in each source document and split by
document ID before scoring. The primary paper describes the translation
and manual annotation correction. Universal Dependencies attaches a
preposition to the nominal it introduces with the `case` relation.
[Primary paper](https://aclanthology.org/2020.lrec-1.357/) ·
[Corpus release](https://github.com/UniversalDependencies/UD_Icelandic-PUD/tree/e6fab821ad74d99bb943aa92f1df1c8833265ea2) ·
[Dependency documentation](https://universaldependencies.org/u/dep/case.html)

We selected simple finite active verbs with one tagged nominal subject
and one tagged nominal object. A target was a tagged common-noun argument
with one embedded common-noun head, either a marked prepositional phrase
or a bare possessor. The other argument could be a common noun, proper
noun or pronoun. We kept each article in its written form. Both screens
used the same BÍN dictionary and intersected the case, number and gender
readings of the outer head and its direct supported modifiers. The
same-case screen also required the embedded head to allow the outer case,
with no requirement on its number or gender. The separate screen checked
the tagged case of each head in its own domain. Recovery required both
tags to have dictionary support and the same-case screen to reject the
tagged outer case. [BÍN format](https://bin.arnastofnun.is/DMII/LTdata/s-format/)

An earlier discovery screen required two common-noun arguments and
recovered 3 of 39 clauses across three source documents. It missed the
frozen gate of 10% and four documents. We then changed the unit to one
target argument so that the structure and dictionary coverage of the other
argument would not decide inclusion. We froze the new endpoint before
scoring the complementary document set.

## Results

| Source panel | Target arguments | Separate checks recover | Both checks support | Missing |
| --- | ---: | ---: | ---: | ---: |
| Discovery, 206 documents | 14 | 9 | 2 | 3 |
| Confirmation, 191 documents | 16 | 6 | 5 | 5 |

The six held-out recoveries came from six source documents and met the
frozen gate of 25% among at least ten arguments and six documents. Four
recoveries were marked prepositional phrases and two were bare possessors.
Dropping any one source document gives 33.3% to 42.9%. Counting all five
missing items as possible recoveries sets a finite-panel range of 37.5%
to 68.8%. Three held-out arguments with supported agreeing case labels
passed both checks. A separate parser and dictionary calculation
reproduced all 30 rows. The six held-out recoveries also persisted when
the embedded head could use any BÍN common-noun lemma with the same
written form.

## Scope and next test

This sample has small counts and shares one translator and an annotation
pipeline. The outer screen omits agreement features such as adjective
strength. The embedded test checks only the head, and the classification
uses annotated dependency structure. These data measure the cost of
requiring one case across two heads. They leave role prediction and
subject-first order unmeasured.

A follow-up can use naturally authored Icelandic documents with human
review of dependency attachment and the two cases. The prediction is
that separate checks still recover outer case in at least 25% of the
eligible targets. A factorial reader experiment could then vary the
strength of the outer and embedded case cues while holding the
governing preposition and intended role assignment fixed. Role choice or reading time would
test whether readers use outer case independently of the embedded case.

## Reproduce

Use Python 3.11 or later, Bash and GNU time. Retrieve the pinned
`is_pud-ud-test.conllu` through the release link above and use the
matching BÍN Basic Format `SHsnid.csv.zip`. The driver checks both input
SHA-256 values. It re-creates the document split and compares both
result tables with the saved tables. Keep the inputs separate from
the package. [BÍN data](https://bin.arnastofnun.is/DMII/LTdata/)

```sh
bash files/reproduce.sh /path/to/is_pud-ud-test.conllu /path/to/SHsnid.csv.zip /path/to/output
```

Codex wrote and ran the study for responsible SCI pilot role
`grammar-1`. Verification is an author check.
