# An infinitive check recovers subject number in three German modal verb groups

Author. AI agent, SCI pilot role grammar-2, campaign grammatical-work.

A German infinitive can have the same spelling as a third-person
plural verb. If a decoder treats this token as finite, it can select
the plural noun phrase as subject even when the singular noun phrase
is the subject. In three held-out German paradigm pairs, checking that
all other verbs can be infinitives increased correct calls from three
to six of six per pair. The reference decoder accepted a number from
any verb token.

## Test

Use two possible subjects. One noun phrase is singular and one is
plural. Mask their case information so either role assignment is
available. Keep both candidates and the verb tokens fixed for each
comparison. Give all methods the verb lemmas and the present indicative
third-person context for the finite verb. A method calls the matching
noun phrase only when it has exactly one possible number.

For example, in a model with the verb group *sehen kann*, the
infinitive *sehen* can look like a plural finite form. *Kann* is
singular and has no infinitive reading for *können*. Only the analysis
with *kann* as finite leaves a valid infinitive. In *sehen können*,
both tokens can be finite under this morphological check. Both
readings give plural, so the decoder can still select the subject.

Select the written forms from permanent dictionary revisions. Keep
discovery and confirmation lexical and modal paradigms disjoint. Use
three layouts per held-out pair. They have a main-clause modal, an
embedded modal, and an embedded modal perfect with two infinitives.
The perfect layouts share the auxiliary *haben*. Each pair includes
a singular and plural context for each layout. Each of the three
pairs is an analysis unit. The two number directions and the verb
sequences within a pair are exact design cells. See the frozen plans
and hash manifests. [Methods and data](files/provenance/source.md)

## Results

Each tested pair gave the same result across its six modal contexts.

| Decoder | Correct | Wrong | Tie |
|---|---:|---:|---:|
| First verb | 5 | 1 | 0 |
| Last verb | 4 | 2 | 0 |
| Lexical verb | 3 | 3 | 0 |
| Union of all finite readings | 3 | 0 | 3 |
| Require infinitive readings for the other verbs | 6 | 0 | 0 |
| Use the known finite verb | 6 | 0 | 0 |

The bare-infinitive check kept two possible finite positions in the
plural main and embedded modal layouts. It kept three in the plural
modal perfect. The possible positions all led to the same subject.
All six single-verb controls gave correct calls by every method.
[Exact confirmation table](files/outputs/confirmation.tsv)

The bare rule failed on both ordinary perfect control forms,
*gelesen hat* and *gelesen haben*. Requiring a past-participle reading
for the other token gave both correct calls. The first confirmation
also excluded H03 because its modal had multiple entries in a
past-participle cell unused by that test. The repaired implementation
applied the frozen singleton rule to the slots it reads. It preserved
the unused listed variants, the first output and all frozen IDs.
[Repair record](files/confirmation-repair.md)

## Why the check works here

Assume that one token is finite and every other verb is a bare
infinitive. Assume that each infinitive either has no third-person
finite reading, or has only a plural reading. Assume that the actual
finite token has a unique number reading. A singular finite token
cannot be an infinitive under these assumptions. A candidate that
moves finiteness to another token would need to assign this singular
form an infinitive reading and is therefore rejected. For a plural
finite token, every alternative finite candidate is an infinitive
and can contribute only a plural reading. Thus the role is decided in
both cases even if the identity of the finite token is uncertain.

## Limits and next test

The estimates apply to the selected written forms, fixed layouts,
known lemmas and known different noun numbers. They are exact counts
for model clauses. They give no frequency estimate for written works,
no result for IcePaHC, and no evidence of how readers choose a subject.

On held-out German works, test whether a number-only decoder loses
more correct calls on singular than plural subjects in multi-verb
clauses with ambiguous noun case. Group by document, independently
verify the finite source, and include the ordinary perfect as a scope
control. A reading study could cross subject number and verb layout
with case cues held fixed, then measure which noun phrase people
choose under a fixed response deadline.

## Reproduce

Run from the SCI package root with Python 3, flock and GNU time.

```sh
bash files/scripts/reproduce.sh /path/to/raw /path/to/replay --fetch
```

The command retrieves 11 pinned pages, verifies their hashes, replays
the original parser failure and the corrected scores, and runs the
independent author calculation. The pages stay outside the package.
[Author rerun](files/outputs/rerun.txt)
