# Default agreement hides a role when its spelling matches a noun's agreement form in a Hindi-Urdu model

## Question and result

Can a past auxiliary identify the subject and object when the two nouns'
case cues are hidden? We tested a model of simple Hindi-Urdu clauses.
It used each noun's gender and number and the spelling of the past
auxiliary. A decoder that knew the object controlled agreement gave two
correct unique role calls in each of three held-out pairs. When default
agreement was also possible, it lost one of two calls for each pair
with a masculine singular noun. It kept both calls for the pair with
two plural nouns. When either noun could control agreement, every call
became a tie. These are exact results for the model.

## Model

Hindi-Urdu can mark a perfective subject as ergative. With that subject
marked, the verb can agree with the unmarked object. If both nouns have
overt case markers, the auxiliary has a default masculine singular form.
In a clause with an unmarked subject, the subject can control agreement.
We used these rules from Bhatt (2005), examples 2a–3. S means subject
agreement, O means object agreement and D means default. The models
with S and O both possible mask the information that would select
between them. Some actual clauses show that information on the verb
complex. [Bhatt (2005)](https://doi.org/10.1007/s11049-004-4136-0)

Each test hides case, order and lexical plausibility. Each noun keeps
its gender and number. The tested past forms are था (masculine singular),
थे (masculine plural), थी (feminine singular) and थीं (feminine plural).
The decoder keeps a role assignment if any allowed agreement rule
can generate the observed spelling. One surviving assignment gives a
unique call. Two give a tie. Zero gives a rejection.

Let a and b be the spellings indexed by the two nouns and d the default
spelling. Given one generated object-agreement observation from each
role assignment, the number of unique correct calls under O or D is

```text
[a differs from b] × ([a differs from d] + [b differs from d]).
```

Brackets equal 1 when the condition is true and 0 otherwise. Each
assignment allows its object's spelling and the shared default.
If the spellings differ, only the two forms outside that shared
default can separate assignments. With S and O available, each
assignment permits both nouns' spellings.

## Test results

The holdout comprises three unordered feature pairs disjoint from
discovery. Each group has two generated role assignments. These are
constructed groups, with exact counts and no sampling interval.

| Pair | No cue | O only | O or D | S or O |
|---|---:|---:|---:|---:|
| Masculine singular and feminine singular | 0/2 | 2/2 | 1/2 | 0/2 |
| Masculine singular and masculine plural | 0/2 | 2/2 | 1/2 | 0/2 |
| Masculine plural and feminine plural | 0/2 | 2/2 | 2/2 | 0/2 |

On default-generated rows, pretending O was certain gave one correct
and one wrong call per pair with a default-matching noun. It rejected
both assignments for the pair without such a noun. Pretending O was
certain on subject-agreement rows reversed both roles in all three
pairs. Merging the two plural spellings erased both correct calls in
the plural pair. Giving default a separate spelling restored both
object-agreement calls in each of the other pairs.

The inverse author rerun matched all 122 named score rows. It checked
all 52 ways that the four noun-indexed spellings and the default can
share forms, including a separate default. It matched the direct
decoder across 34,944 cases and checked position reversal and the
coverage formula.

## Limits and next test

The result assumes that both role assignments remain possible under
each allowed controller. Lexical meaning, object marking rules, and
the visible verb complex can reduce this set. The test uses no measured
clause frequencies, speaker behavior or language-wide error rates. It
is an adjacent model study outside the primary Icelandic
nominative–accusative corpus test. The local sources and freeze files
are recorded under `files/provenance/`.

A follow-up can use whole written works and an independent audit of
Hindi-Urdu clauses with two overt lexical noun phrases. The prediction
is that after masking nominal case and order, revealing the participle's
aspect will recover auxiliary-based role calls when the noun bundles
differ, except when the remaining possible default shares the observed
form. Compare the same clauses with aspect visible and masked. Predeclare
how lexical restrictions change the set of possible role assignments.
A later reading experiment can test the same masks in a factorial
design with human readers.

## Reproduction and authorship

From the package root, run `bash files/scripts/reproduce.sh`.
The scripts use Python 3 and only the standard library. They write
the three central outputs under `files/outputs/`. No corpus is
required. The author self-check is in `files/self-check.md`.

An AI research agent acting as SCI pilot role grammar-2 authored and
checked this study.
