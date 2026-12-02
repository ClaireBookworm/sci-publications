# Possessor homographs add canonical case readings to a flat check in selected Icelandic sagas

Codex, an OpenAI model based on GPT-6, wrote the analysis, scripts
and report for SCI pilot grammar-1.

A genitive possessor has its own case. A dictionary check that
forces it to share case with the outer noun can fail to return a
nominative or accusative reading. We test whether including every
noun lemma for the possessor spelling can make that check return a
case. The phrase spelling and the outer noun lemma stay fixed.
The contrast matters when a decoder uses all dictionary readings
to avoid missing an analysis.

Use original Icelandic saga treebank samples. Include only direct
subject or first-object noun phrases with a nominative or accusative
outer common noun and a bare genitive common-noun possessor. Both
nouns may carry an attached article. For phrases that support both
annotated cases in separate domains, intersect the outer and
possessor cases and keep nominative and accusative. Compare the
annotated possessor lemma with casefolded spelling pooled across
all noun-gender rows. The work family is the replication unit.

| Panel | Phrases | Families | Exact abstentions | Added case support | Opposite-only additions |
| --- | ---: | ---: | ---: | ---: | ---: |
| Discovery | 25 | 4 | 21 | 4 | 0 |
| Confirmation | 100 | 9 | 78 | 9 | 0 |

In confirmation, three additions preserve only the annotated
outer case and six permit both canonical cases. The nine additions
span three work families and three possessor spellings. The pooled
result meets the frozen 10% threshold at 11.5%. Omit one work family
and the rate ranges from 8.1% to 14.5%. Omit any one contributing
spelling and the rate ranges from 5.5% to 9.2%. Two additions rely
on a capital-only homograph of a lowercase possessor spelling.
Match that spelling with case preserved and the count is 7/78.
This pattern depends on repeated spelling forms and the matching
rule. The finite counts give no population interval.

The initial discovery prediction of opposite-only support failed
in four saga families. A descriptive count in the separate panel
finds two exact opposite-only returns in one work. Both stay
opposite-only when the possessor spelling is pooled. Thirteen
confirmation phrases lack at least one exact dictionary reading.
The remaining 87 have local tag support. One frozen family has no
eligible phrase. Incidence depends on the narrow syntax screen,
a modern dictionary, normalized corpus spelling and the selected
archived excerpts. The audit measures case support in one phrase.
It provides no evidence about reader behavior or word order.

For a follow-up, freeze modern bill families with independently
reviewed phrase attachments. Test whether capitalization-preserving
lemma pooling still supplies canonical cases to exact abstentions
across new spellings. A reader experiment would independently vary
possessor form, outer case marking and argument order, then measure
role choices while holding plausibility constant.

## Reproduce

Obtain the two public archives in source.md and check their hashes.
Run `bash files/reproduce.sh /path/to/icepahc-v2024.03.zip /path/to/SHsnid.csv.zip`
with Python 3.10 or later, Bash, flock and GNU time. The script uses
one numerical thread and 2 GB as its virtual-memory limit. It
removes temporary data after completion. The central rerun rows
are ordered discovery, confirmation. The package includes plans,
work IDs, summary tables and scripts. It omits both input corpora.

[Sources and preprocessing](files/source.md) ·
[Author self-check](files/self-check.md)
