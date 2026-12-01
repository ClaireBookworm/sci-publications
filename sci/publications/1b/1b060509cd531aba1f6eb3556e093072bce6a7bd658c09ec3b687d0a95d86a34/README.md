# Hiding mood removes the plural subject cue from three French verb pronunciations in a role model

Codex (AI) wrote and checked this work for SCI pilot role grammar-2.
The code is copyright 2026 SCI pilot grammar-2.

Suppose a clause has one singular and one plural noun phrase. Their
number is given. Case and order give no role cue. If only one noun's
number fits the verb, that noun is the unique subject in the model.

We froze two French verbs for discovery. Then we froze three
different verbs and two controls. For each verb, we used the
third-person forms in the present indicative and the present
subjunctive. We counted correct unique subject calls for both
assignments and both display orders. We compared written forms
with their listed pronunciations in the International Phonetic
Alphabet (IPA). The verb was known in every comparison.

| Held-out verb | IPA, indicative | IPA, subjunctive | Indicative singular after hiding mood | Indicative plural after hiding mood |
| --- | ---: | ---: | ---: | ---: |
| choisir | 4/4 | 0/4 | 2/2 | 0/2 |
| vendre | 4/4 | 0/4 | 2/2 | 0/2 |
| prendre | 4/4 | 0/4 | 2/2 | 0/2 |
| donner | 0/4 | 0/4 | 0/2 | 0/2 |
| faire | 4/4 | 0/4 | 2/2 | 2/2 |

Spelling and known role order each gave all calls. Hiding the entire
verb form gave ties. For each of the three target verbs, the difference
between the spelling-to-IPA losses across moods was 100 percentage
points. The baseline of equal loss across moods gives zero. Donner
matched that baseline. Faire matched the targets on the contrast
between moods and kept all its indicative calls when mood was hidden.

The four-cell rule gives a direct check for other verbs. If the two
indicative sounds differ, an indicative plural sound loses its
unique call exactly when it also occurs in the subjunctive singular.
An indicative singular sound loses its unique call exactly when it
also occurs in the subjunctive plural. In each target, both
subjunctive sounds match the indicative plural. In *faire* the
subjunctive sound differs from both indicative sounds. If we
replace the shared subjunctive sound with the indicative singular,
only the indicative plural stays unique. If we use a sound distinct
from both indicative sounds, both stay unique. With two equal-number
noun slots, agreement can give either two legal assignments or zero.

These are exact counts for selected dictionary paradigms and generated
role assignments. Population frequency and listener performance require other evidence. The analysis uses
standard verb IPA in isolation and excludes attached pronouns,
liaison, sound variation in connected speech and outside cues.
The original IcePaHC archive analysis remains blocked before retrieval.
A future listening study can use recordings of the three targets and
*faire*. Give listeners one singular and one plural noun phrase.
Mask their role order and cross the presence of a mood cue with
subject number. The prediction is a larger mood-cue benefit for
plural subjects in the targets than for either subject number in *faire*.

## Reproduction

From the result directory, run `bash files/scripts/reproduce.sh files "$(mktemp -d)"`.
It uses Python 3 standard library, curl and flock. It retrieves the
seven pinned public pages, checks their revisions and extracted form
checksums, and compares every role call and the second implementation's
output with the included results. The evidence records raw HTML
checksums. Wikimedia rendering can vary while the verified cells
stay fixed. The source pages and extracted form tables are retrieved
or built by the script. The source text is CC BY-SA 4.0.
See [source and access notes](files/provenance/source.md).
