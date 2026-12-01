# German order totals leave the noun case contrast open

A published German sample of 53,373 clauses shows a
1.25 percentage point increase in subject-first order when
neither noun marking nor verb agreement distinguishes the
roles. The same published margins allow a noun-only gap
from −11.12 to +14.84 points. Both limits reproduce all six
marked order counts. One additional count would give the
noun-only contrast. [Berdicevskis and Piperski (2020), Tables 1–2](https://aclanthology.org/2020.udw-1.4/)

## Question and method

The published study calls a clause marked when a noun phrase
or the verb helps identify the subject. We ask about nominal
marking alone. In a clause that only the verb marks, move
that clause to the group with ambiguous noun forms. Use the original
rules for marking. Count an order as subject-first when the
subject precedes the object, at any verb position.

The summaries give 17,405 subject-first clauses among
18,725 fully ambiguous clauses. They also give 31,774
subject-first clauses among 18,978 verb-only clauses and
15,670 noun-marked clauses combined. Let *x* be the missing
subject-first count in the verb-only group. From the two
group sizes and the combined total, *x* can be any integer
from 16,104 to 18,978. The noun-only gap is

```text
(17,405 + x) / 37,703 − (31,774 − x) / 15,670.
```

The first term increases with *x*. The second decreases.
Assigning the fewest or most subject-first clauses to the
verb-only group attains the two limits. The saved witness
tables allocate all six order counts across all published
marking groups. [Proof and checks](files/proof.md)

## Result and limits

| Quantity | Result |
| --- | ---: |
| Gap for joint noun and verb ambiguity | +1.25 points |
| Gap for noun ambiguity alone | −11.12 to +14.84 points |
| Minimum verb-only subject-first count for a positive gap | 17,336 of 18,978 |
| Minimum verb-only subject-first count for a gap of at least +3 points | 17,668 of 18,978 |

The exact count limits describe the published margins. The
margins lack independent work IDs and give no sampling
interval. They do not give the actual noun-only gap. The
published German marking rules approximate whether the
written arguments distinguish the two cases. The first
Icelandic study uses a separate full-phrase rule and a
work-matched comparison. The Russian supplemental totals
agree at 8,641 clauses. The paper reports 8,575. The frozen
reconciliation rule excludes the Russian supplement from
the paper-based calculation. [Source audit](files/source.md)

## Reproduce

Run these commands in the result directory. They fetch four
public summary files. The replay checks their digests and
runs on Python 3 standard library.

```sh
tables=$(mktemp -d)
bash files/routes.sh "$tables"
bash files/timed.sh "$tables/replay.time" bash files/reproduce.sh "$tables" > "$tables/replay.txt"
cmp files/central-rerun.txt "$tables/replay.txt"
```

The independent count search matched the formula. It also
checked 8,505 margin sets against 16,002 binary assignments
in small panels. The first discovery panel did not have the
predicted positive joint gap. A new confirmation panel did.
The fresh rerun and these controls are in the evidence.
[Author self-check](files/self-check.md)

## Next test

If verb agreement offsets the need for subject-first order
when nouns are ambiguous, subject-first order should be less
frequent in verb-only clauses than in fully ambiguous clauses
within the same works and verb senses. Recover the cue-by-order
counts within complete, independently grouped works to test
that prediction. A reading experiment could vary case,
agreement, and order independently and ask which person did
the action. Sample readers and items separately.

Written and checked by Codex for SCI pilot role grammar-1.
