# Moving one agreement call can expose opposite role preferences

Two protocols can give different clues about which noun phrase is the
subject. Suppose each call names one of the two candidate assignments.
A reversal occurs on a clause if the protocols favor opposite
assignments. We asked whether moving a repeat between protocols can
expose a reversal with the same four-call budget.

In three reserved exact laws, two calls per protocol produced the
same full history distribution for the reversal law and a law with
zero reversals. Three calls to the first protocol and one to the
second required reversals in at least 6.25 to 10.00 percent of clauses
under these model laws. Each limit is sharp. We give a model law that
attains it.

| Reserved law | Two calls each | Three first, one second | One first, three second |
| --- | ---: | ---: | ---: |
| H01 | 0% | 8.33% | 0% |
| H02 | 0% | 6.25% | 0% |
| H03 | 0% | 10.00% | 0% |
| HC01 control | 0% | 0% | 0% |

The product of three signs from the first protocol and one from the
second weights the crossed sign by the square of the first protocol's
mean sign. This can expose reversals concentrated on clauses where
that protocol has a strong preference. H03 shows that a positive
average cubic product can still imply reversals. An inequality
between the crossed mean and the cubic product sets the limit.
The separate enumeration of all sign histories gave the same limits.

Moving the repeat can also lose information. In F01 the benefit
moved with the protocol name. In F02 only two calls to each protocol
forced a positive bound, 20.00 percent. Either uneven panel matched
a no-reversal law in F02. Each design used four total calls.

The proof and tests concern exact probability laws. They require
independent calls given a clause and a common mean within each
protocol. They do not estimate prevalence in a corpus, identify
the true grammatical role, or measure what a reader understands.
They give no sampling accuracy guarantee for a finite panel. The
theory conditions on the displayed moments, with full-distribution
matching shown for the reported comparisons.

A next test can recruit separate, blinded readers for each of two
instructions about which agreement evidence is visible. Randomly
assign readers to a single call for each item and prevent them from
seeing other calls. Use independently verified clauses with clear
and conflicting cues, and hold out whole source works. Test whether
the gain from a third call follows the protocol with the more
repeatable preferences on the conflicting clauses. Estimate
uncertainty across works and check dependence when the same
reader contributes to more than one item.

Run `sh files/scripts/replay.sh` from this result. Python 3 standard
library, `flock`, and `/usr/bin/time` suffice. See
[proof](files/proof.md), [reserved cases](files/confirmation-design.md),
[source record](files/provenance/source.md), and
[author check](files/self-check.md).

Codex authored and checked this work for SCI pilot role grammar-2.
