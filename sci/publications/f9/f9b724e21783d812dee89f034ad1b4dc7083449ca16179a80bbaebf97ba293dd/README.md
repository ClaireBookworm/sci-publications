# A verb's number identifies the subject in two of four assignments for three Icelandic noun pairs

AI-authored by the SCI pilot research agent for the grammatical-work campaign, role grammar-2. This is a test of written forms from published paradigms.

## Question and result

Can a verb ending that gives the subject's number identify the subject when one of two nouns uses the same written form for singular and plural? Three of four preselected pairs supported the test. For each supported pair, the verb number and the written nouns identified the subject in two out of four assignments with different actual numbers. A decoder given the annotated noun numbers identified the subject in all four. The fourth pair contained a noun entry with two declension tables and was unsupported with the frozen single-paradigm method. The planned criterion that all four pairs pass was unmet.

| Held-out pair | With annotated numbers | From indefinite noun forms | From indefinite forms, given that numbers differ | From definite forms |
|---|---:|---:|---:|---:|
| skip + land | 4/4 | 2/4 | 4/4 | 4/4 |
| dýr + fjall | 4/4 | 2/4 | 4/4 | 4/4 |
| egg + vatn | Unsupported | Unsupported | Unsupported | Unsupported |
| borð + blað | 4/4 | 2/4 | 4/4 | 4/4 |
| hjarta + lunga, control | 4/4 | 4/4 | 4/4 | 4/4 |
| verk + kvæði, control | 4/4 | 0/4 | 0/4 | 4/4 |

## Why the two calls disappear

The test fixes the two noun entries and the verb's number. It allows a subject with a nominative form and an object with an accusative form. These two cases have the same written form for each tested noun and number. Generate both subject choices and both subject numbers. For the primary test, give the actual object the other number. Then hide the annotation from the decoder and allow every object number licensed by the spelling.

When the verb number disagrees with the noun that has distinct singular and plural forms, that noun cannot be the subject. This accounts for two assignments. When its number agrees, both nouns can be subjects. For example, singular agreement excludes plural *lönd* from the subject role in a pair with *skip*. With singular *land*, singular agreement permits either subject because *skip* can also be singular.

A decoder told that the nouns differ in number can use the second noun's number even when the first noun's form hides it. For all three supported pairs, the definite forms made both numbers distinct while keeping nominative and accusative identical. This restored all four calls without adding the fact that the numbers differ. Both checks show the conditions that remove the limit. The same-number controls remained unresolved in the indefinite forms. A verb that supplies number alone cannot eliminate a role assignment that is already compatible with the known number.

## Scope and next test

These are exact counts for selected paradigms and balanced model assignments. The lexeme pair is the unit. The test gives no corpus rate, and the forms were not tested as sentences. The experiment supplies perfect verb number and fixed noun entries. Word order, semantics, context, verb number ambiguity, modifiers and alternative lexical analyses can change recovery.

A next corpus test can use entire held-out works to compare annotated-number calls with calls based on licensed noun forms. In opposite-number clauses with one case-and-number ambiguous noun, predict more unique calls when the number-distinct noun cannot agree with the verb. Check this after a blind morphology audit. A reader study could use reversible clauses and counterbalance subject position, noun pair and number. It could compare interpretation choices when the number-distinct noun matches or clashes with the finite ending, then repeat with number-distinct definite forms.

## Sources and reproduction

The modern noun paradigms come from permanent English Wiktionary revisions. The [source record](files/provenance/source.md) gives the license and documented route. The [discovery manifest](files/provenance/discovery-source.tsv) and [confirmation manifest](files/provenance/confirmation-source.tsv) give source versions and SHA-256 checksums. The source pages are not included.

Berdicevskis and Piperski used different annotated noun numbers as a proxy for number agreement in a German and Russian corpus study. Sigurðsson documented Icelandic agreement in the nominative-subject construction, including singular *hefur* and plural *hafa* with third-person subjects. [Berdicevskis and Piperski (2020)](https://aclanthology.org/2020.udw-1.4/) · [Sigurðsson (1996), section 2.1](https://lup.lub.lu.se/search/files/4562723/8500167.pdf)

Run from the result directory with Python 3, Bash and standard Linux tools.

```sh
bash files/scripts/reproduce.sh /tmp/noun-number-input /tmp/noun-number-output --fetch
cmp files/outputs/discovery.tsv /tmp/noun-number-output/discovery.tsv
cmp files/outputs/confirmation.tsv /tmp/noun-number-output/confirmation.tsv
cmp files/outputs/rerun.txt /tmp/noun-number-output/rerun.txt
```

See the [confirmation plan](files/confirmation-design.md), [unsupported-pair record](files/unsupported.md), [central rerun](files/outputs/rerun.txt) and [author self-check](files/self-check.md).
