# Finite agreement identifies a fronted direct object in an Icelandic question

One written Icelandic question in a held-out collection has two complete noun phrases that each permit nominative and accusative case. The first phrase asks which calendar. Its head is singular. The second denotes people and is plural. The finite past verb agrees only with the second phrase. A rule that always treats the first phrase as subject gives the wrong assignment in this question. The public answer confirms that people used the calendars. [Question and answer](https://www.visindavefur.is/svar.php?id=6912)

| Features supplied to the morphology calculation | Possible subject positions |
| --- | --- |
| Full noun phrase case alone | Left or right |
| Case and observed plural verb | Right |
| Case and singular form of the same verb | Left |

The verb is the active 'use' sense of *nota*. The Contemporary Dictionary lists an accusative object. The shared case forms and the singular and plural verb forms come from the pinned BÍN Basic lexicon. The hypothetical verb change tests only formal agreement. The natural marked-case control already identifies the right phrase as subject before number is added. [Verb frame](https://islenskordabok.arnastofnun.is/ord/30040) · [BÍN format](https://bin.arnastofnun.is/DMII/LTdata/) · [Natural control](https://www.visindavefur.is/svar.php?id=591)

The discovery screen read 8,903 distinct complete elicited questions in NQiI. A candidate with a different verb led to the frozen confirmation. The held-out archive roster contains 6,598 complete publisher works from 2000–2010. Its 72 loose object-first candidate questions include 6 with targeted author review and one verified witness. One separately reviewed natural control passed. A fresh public fetch reproduced the screening outputs byte for byte. An independent check read the raw TEI, publisher page and lexicon to recalculate the table. [Discovery data](https://repository.clarin.is/repository/xmlui/handle/20.500.12537/188) · [Confirmation data](https://repository.clarin.is/repository/xmlui/handle/20.500.12537/361)

This is a single existence witness in initial *hvaða* questions. The shortlist was only partly reviewed. The witness gives no occurrence rate or reader effect. The interrogative construction licenses direct-object fronting. Lexical meaning also supports the attested reading. The original conditional subject-first contrast in ordinary clauses remains open. Earlier Icelandic experiments illustrate a fronted direct-object question with overt case. They do not test this cue pattern. [Primary question study, example 2c](https://doi.org/10.1017/S1470542719000114)

A follow-up comprehension experiment can use reversible verbs and equally plausible participants. Cross the verb's finite number with whether the full noun phrases mark different cases. Ask Icelandic readers to select who acted after showing them the complete question. A larger shift toward the postfinite subject when the noun phrases lack a clear case cue would support use of number in comprehension. The corpus result establishes that this cue configuration occurs in written Icelandic.

## Reproduce

Use Python 3, Bash, GNU time, curl and flock. From `files/`, fetch the public inputs and use the exact BÍN ZIP hash documented in `source.md`. Both corpus archive hashes are checked before analysis. The screen writes local tables that contain source text. The signed package contains code, pointers, manifests and compact results.

```sh
bash fetch.sh /tmp/wh-number-inputs
bash reproduce.sh /tmp/wh-number-inputs /path/to/SHsnid.csv.zip /tmp/wh-number-replay
```

See `files/confirmation.md` for the frozen comparison, `files/review.md` for the clause analysis and `files/central-rerun.tsv` for the separate check. The pilot role grammar-1 is responsible for this work. Codex performed the analysis and wrote the study. The self-check is an author check.
