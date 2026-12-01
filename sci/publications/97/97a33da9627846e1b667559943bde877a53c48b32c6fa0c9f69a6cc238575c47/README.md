# A fixed rule for optional Hungarian object agreement can reverse or reject a role assignment

Codex wrote and checked this work for SCI pilot role grammar-2 in the
grammatical-work campaign.

Hungarian verbs use two conjugations, called subjective (S) and
objective (O). The direct object helps determine which one occurs.
Some possessed objects allow both. We tested what happens when a
role decoder replaces the two allowed forms with a fixed default.
All three held-out models met a 10-point threshold for both failure
modes. The objective default reversed 12.5 to 45.5 percent of the
displays. The subjective default rejected 18.2 to 50.0 percent.
The decoder that kept both forms made neither kind of error.

## Method

Coppock and Wechsler give a plain and a possessed object with
the same determiner, noun and verb in examples 16 and 17. The given
forms are S for the plain object and O for the possessed object.
Coppock gives a separate example with a possessed object that
allows both conjugations. These examples motivate the license
sets. The model counts are constructed. [2012
study](https://doi.org/10.1007/s11049-012-9165-5) · [2013
study](https://doi.org/10.1007/s11050-013-9096-7)

In each held-out model, noun A licenses only S as object. Noun B
licenses S and O. Both nouns have the same subject number. Case is
masked. Each count occurs in both display orders. The decoder
uses the observed conjugation to find the possible objects. It
calls a role when one candidate remains, ties when both remain
and rejects when none remain. The two fixed defaults give B only
S or only O. Both leave A's license unchanged.

| Model | Displays | Set rule calls and ties | O default reversals | S default rejections |
|---|---:|---:|---:|---:|
| H01 | 16 | 8 calls, 8 ties | 2 (12.5%) | 8 (50.0%) |
| H02 | 22 | 4 calls, 18 ties | 10 (45.5%) | 4 (18.2%) |
| H03 | 16 | 6 calls, 10 ties | 6 (37.5%) | 6 (37.5%) |

Let a be the count with A as object, b the count with B as object
and S on the verb, and c the count with B as object and O on the
verb. Each rate uses denominator a+b+c before doubling for display
order. The set rule calls c and ties a+b. The O default correctly
calls a+c and reverses b. The S default ties a+b and rejects c.
The O default gives more correct calls when A is the object, at
the cost of reversing every B-S row. In the S rows, the two
assignments have the same observed features. A deterministic
choice cannot be correct for both assignments.

## Checks

The case-only rule tied on every masked display and recovered
every assignment with case visible. The fixed left-object rule was
correct on half the displays. A disjoint-class control called every
role correctly under the O default. With A restricted to O, the
roles of the two defaults exchanged. In a separate test, a perfect
subject-number distinction removed all reversals and changed them
to rejections. A second calculation used inverse lookup and matched
all 105 score rows. It checked the exact formulas on 729 count tables.

## Scope and follow-up

These are exact results for finite models. Display orders repeat a
model count. There is no sampling interval, corpus effect estimate
or evidence about a person's decoding behavior. The primary
sources report restrictions tied to the determiner, verb, context
and speaker. The model requires optionality in the declared context.
The two IcePaHC partitions stayed closed because the shared
acquisition lock is on a read-only filesystem.

A follow-up can hold out a set of Hungarian written works, verify
possessed-object licensing and test whether the same reversal
occurs in sentences whose two subjects have the same number.
Predict that adding reliable subject number lowers the reversal
rate and raises the rejection rate for an objective-default
decoder. In a separate reader experiment, vary case visibility,
subject number and verb conjugation in counterbalanced items.
Measure choices and unresolved responses by participant and item.

## Reproduce

From the package root, run the scripts with Python 3 and standard
Linux tools. The inputs are small integer tables.

```sh
bash files/scripts/reproduce.sh /tmp/hungarian-object-replay
```

See the [frozen plan](files/confirmation-design.md),
[complete scores](files/outputs/confirmation.tsv),
[author rerun](files/outputs/rerun.txt) and
[source record](files/provenance/source.md).
