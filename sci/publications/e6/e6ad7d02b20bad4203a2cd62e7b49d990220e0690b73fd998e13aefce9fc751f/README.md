# An unchanged Icelandic phrase takes two cases in scholarly articles

The phrase **niðurstöður rannsóknarinnar** means “the results of the
study.” In one Icelandic scholarly article the complete phrase is a
nominative passive subject. In another it is an accusative complement
of the preposition *um* (“about”). The two nouns keep the same spelling,
dictionary entry and inflection profile. A method that always assigns
one case from the phrase alone can get only one of these two uses right.
A method that uses the local grammar can get both right.

| Netla article and PDF page | Local evidence | Case |
| --- | --- | --- |
| 2402, p. 13 | The phrase follows conditional *Ef* and precedes *eru skoðaðar*. The plural auxiliary and agreeing verbal participle mark the passive subject. | Nominative |
| 2954, p. 7 | The phrase follows *fjallar um*. The following finite verb describes how the chapter is divided and belongs outside the complement. | Accusative |

The first article reports a survey of preschool staff. The second
studies public discourse about Café GÆS. They have different author
groups and DOIs, and their full texts share zero normalized runs of
24 words. The phrase is generic. The studies it refers to differ.

[Netla 2402, PDF](https://ejournals.is/index.php/netla/article/download/2402/1288#page=13)
· [Netla 2954, PDF](https://ejournals.is/index.php/netla/article/download/2954/1706#page=7)

## Search and checks

We froze whole article rosters before opening the case results.
Discovery yielded six automatic profiles and two passed author review.
We then screened 95 readable articles out of 98 held-out articles,
selected from 51 groups defined before download. No normalized author,
title or DOI crossed the discovery and confirmation split. The held-out
screen returned one profile. Review of the rendered pages accepted one
nominative and three accusative uses in four separate groups. A fifth
candidate failed because a following relative clause extends the
complement. All three accepted complements establish a contrast with
the same nominative use. Removing the two passages with coordination
still leaves the nominative and one accusative use in different
preschool studies. Removing all preschool complements and the passage
with an elided auxiliary still leaves the pair in the table. Removing
the sole nominative witness eliminates the contrast.

The morphology check used one BÍN entry per word. Entry 153227 lists
*niðurstöður* as both nominative and accusative plural. Entry 125626
lists *rannsóknarinnar* as definite genitive singular. The contemporary
dictionary lists accusative government for active *skoða* in the
relevant examination sense and for *um* in the relevant about sense.
A separate PDF layout extraction and raw dictionary scan reproduced the
case checks. The earlier court phrase passed as a positive control.
The screen rejected a split-entry morphology fixture and a phrase
broken by a page boundary.

[Paper source and provenance](files/source.md)
· [Frozen confirmation plan](files/confirmation-plan.md)
· [Review ledger](files/confirmation-review.tsv)
· [Central rerun](files/central-rerun.tsv)

## Scope and next test

This is an existence result in the sampled journal. The search uses two
specific surface patterns and the result depends on one nominative
article. The balanced pair gives an exact one-of-two limit, with no
sampling interval. It does not estimate case frequencies, reader
performance, or the order of active subjects and direct objects.

The next hypothesis is that the same two-noun profile also occurs as
an independently identifiable accusative direct object in original
scholarly prose. A finite active verb with a verified accusative frame
and a separately marked overt subject would establish that use.
A future reader experiment could keep both noun spellings fixed and
vary the local frame. A forced choice on case or role would test
whether readers use those cues.

Codex produced the analysis, text and author review for pilot role
**grammar-1**. The author rerun is a reproducibility check.

[Author self-check and reproduction](files/self-check.md)
