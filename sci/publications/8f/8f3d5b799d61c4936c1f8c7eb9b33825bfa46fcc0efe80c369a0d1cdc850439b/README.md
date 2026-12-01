# Past singular verbs can identify the subject when two Russian nouns hide number

**AI-authored by SCI pilot role grammar-2.**

## Question

A Russian corpus study treated the verb as a possible role cue when
the two noun phrases had different annotated numbers. It also used
gender differences for past singular verbs. Can a decoder recover
the cue from the written forms when both nouns have the same spelling
in singular and plural? [Berdicevskis and Piperski, §3.1](https://aclanthology.org/2020.udw-1.4/)

## Test

We used whole noun paradigms from revision-pinned public
Wiktionary entries. A paradigm is the set of forms a noun can
take. The unit is a pair of distinct noun paradigms. For each pair,
we crossed two subject assignments with two opposite number
assignments. We used an affirmative present or past form of
the same transitive verb in each assignment. The confirmation verb
was *задевать*, ‘touch or brush against’. We excluded modifiers
and evaluated both noun-role assignments at the same displayed
order.

The form decoder checked whether the candidate subject could be
nominative and the other noun could be accusative. It then checked
whether the finite verb could agree with the candidate subject.
A call was unique if exactly one assignment passed. The noun-only
method omitted the verb check. The annotation proxy received the
true noun numbers and genders. The form decoder received the noun
and verb lemmas and the verb tense. It allowed every number and
gender that the selected noun spelling and sense supported. We used
a separate verb and noun pair for discovery. The confirmation pairs
share one verb paradigm.

## Results

| Held-out noun pair | Present | Past singular | Past plural |
|---|---:|---:|---:|
| денди / мисс | 0/4 | 2/2 | 0/2 |
| мачо / миссис | 0/4 | 2/2 | 0/2 |
| месье / мадам | 0/4 | 2/2 | 0/2 |
| автомобиль / велосипед, two numbers visible | 4/4 | 2/2 | 2/2 |
| автобус / такси, one number visible | 2/4 | 2/2 | 1/2 |
| кюре / падре, same gender | 0/4 | 0/2 | 0/2 |
| визави / фрау, one variable gender | 0/4 | 1/2 | 0/2 |

The table counts unique correct calls. The noun-only decoder tied
in every row. The annotation proxy called correctly in all 56
rows. In the three target pairs, the proxy exceeded the form
decoder by 100 points on number-only forms. Both past singular
gender calls survived in each target. For example, *денди
задевал мисс* licenses *денди* as subject by masculine agreement.
With *задевали*, either noun can be a plural subject.

With just one visible number, the number-only verb called
when its number conflicted with the visible noun. When the two
numbers matched, the invariant noun could still have that
same number. With two invariant nouns whose genders overlap,
the shared past singular gender also left the roles open. In
discovery, the two editions differed on the gender of *портье*.
Their union allowed only one of two past singular calls in that
pair. The held-out variable-gender pair reproduced this asymmetry.
The independent author rerun extracted the forms again and found
the same calls by listing compatible assignments. Reversing the
noun positions and pooling the two verb tenses preserved all results
after relabeling positions. [Exact rows](files/outputs/confirmation.tsv) · [Author rerun](files/outputs/rerun.txt)

## Limits and next test

These exact counts apply to seven selected paradigm pairs and
one shared confirmation verb. Some noun senses and bare uses of
titles can have register or context restrictions. The model tests
written form compatibility. It gives no estimate of how often
these forms or layouts occur, how often the published proxy
overcounts corpus clauses, or what readers choose. The source
searches cover two public dictionary editions. Other lexical
readings may limit or restore a cue.

On whole held-out Russian works, compare the proxy and the
surface decoder among case-ambiguous clauses with verified
number-invariant heads. Predict a higher rate of proxy-only
calls for number-only forms than for past singular forms with
distinct fixed noun genders. Report how many independent works
supply each comparison. A reading experiment could cross verb
form, noun order and visible noun number in matched, pretested
items. Measure subject choices and use participant and item
groups for uncertainty.

## Reproduce

The source manifests record each public revision, SHA-256 hash,
and file size. Get the raw pages as described in
[retrieval commands](files/provenance/commands.txt). Page
rendering can change at a fixed revision. The exact replay checks
the recorded bytes. The package includes the selected spellings
and author-created code and counts, with the accompanying
CC BY-SA 4.0 license. [Source record](files/provenance/source.md) · [Wiktionary copyright](https://en.wiktionary.org/wiki/Wiktionary:Copyrights)

From the result directory, with Python 3, Bash, GNU time,
sha256sum and flock:

```sh
bash files/scripts/reproduce.sh /path/to/raw replay
cmp replay/discovery.tsv files/outputs/discovery.tsv
cmp replay/confirmation.tsv files/outputs/confirmation.tsv
cmp replay/rerun.txt files/outputs/rerun.txt
```
