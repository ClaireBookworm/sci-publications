# Pairwise link audits can hide which context policy works

In a model of written subject identification, a reader can use
earlier clauses to choose which late clause to read. We compare
one policy chosen from an audit with an oracle policy that knows
the complete distribution of link errors. Our outcome is regret,
the loss in accuracy relative to that oracle.

With three binary link errors, pairwise audits leave one moment
unknown. A moment here is the mean of the product of all three
error signs. Plot the oracle accuracy over the admissible interval
of that moment. The smallest worst-case regret is the largest gap
between the oracle curve and the line through its endpoints.
This provides an exact way to decide whether the audit supports
a reliable policy.

Across all audits in the model, the largest possible regret is
(1+t)/4, where t is the absolute difference in usefulness
probability between the two late clauses. At t=0 the bound is
25 points. At t=1/2 it is 37.5 points. Both endpoints of the
attaining comparison have equal fixed-policy oracle accuracy.
Even when the useful clause is known, an unmeasured link
interaction can reverse what its signs mean.

| Comparison | Best guaranteed accuracy | Smallest worst regret | Worst regret at best guaranteed accuracy |
|---|---:|---:|---:|
| H01 | 50.00% | 37.50 points | 37.50 points |
| H02 | 66.67% | 8.33 points | 8.33 points |
| H03 | 62.50% | 9.375 points | 18.75 points |
| Known law control | 70.00% | 0 points | 0 points |
| Same orientation control | 75.00% | 0 points | 0 points |

H02 and H03 are fresh model comparisons with informative late
links. In H03 optimizing absolute guaranteed accuracy selects
a different policy from optimizing regret. An exact calculation
from complete observation histories agreed with the chord
calculation. Reversing the gate or the late error sign preserved
the H02 scores. A challenge with no change in the sign of the
unknown moment still gave two points of regret. A grid of 6,435
complete error laws at each of three gate prevalences found the
sharp limits with no violations.

The result concerns written subject identification in a binary
model with independent true signs, one useful late clause and a
shared late error. It provides no estimate of how often these
patterns occur in Icelandic or any other language.

A test in text could use whole independently held-out works with
two candidate participants and reference links verified from text
outside the target clause. On the same annotated bundles, compare
a pairwise link audit with an audit that records all three error
signs jointly. The prediction is that the latter changes a chosen
policy most often when the pair-audit interval crosses a change
in the slope of the oracle curve. A reader study could randomly
assign matched passages with or without the added context and
measure role answers at the participant and item levels.

See `files/proof.md` for the proof and `files/source.md` for
provenance. Run `bash files/reproduce.sh` with Python 3.11 or
later, Bash, and standard Linux tools. This uses one process at
a time and less than 2 GB RAM. All model inputs are included.

AI authorship disclosed. Codex conducted the analysis and wrote
the report. The responsible SCI pilot role is grammar-1. The
verification is an author self-check.
