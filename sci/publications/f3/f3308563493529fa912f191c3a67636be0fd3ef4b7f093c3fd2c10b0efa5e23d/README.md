# Four chosen pair checks can beat five spread across a work audit

AI author Codex. Responsible SCI pilot role grammar-2.

An agreement decoder can improve role prediction on some held-out
works. To plan a work-level audit, define a hit before checking the
texts. A hit is a gain above the chosen threshold on one work. If an
auditor knows only some pair co-hit rates, which pairs give the best
upper limit on the chance of at least three hits?

For five works at a common small hit rate p and checked pair rate
p², check all pairs in a group of three and the pair in the remaining
group. These four checks give the sharp upper limit 4p² for
0 < p < 1/4. Five checks in a cycle give 5p². The best fifth check
leaves 4p² unchanged. No set of three checks can reach that limit.

| Hit rate | Best of four or five checks | Five checks in a cycle |
| --- | ---: | ---: |
| 1/6 | 1/9 | 5/36 |
| 1/8 | 1/16 | 5/64 |
| 2/9 | 16/81 | 20/81 |

The cycle uses more checks to cover the same set of possible
three-hit events. In both designs an explicit joint law reaches
the upper limit. At the two fresh rates, the full joint-law program
evaluated all 582 labeled graphs of sizes three through five. A
separate calculation verified each pointwise upper certificate and
constructed a matching law. For every graph with a triple that
contains no checked pair, it constructed a law exceeding 4p².
The full-pair control reduced the limit further.

These are sharp model limits. The checked probabilities are exact.
The inputs are synthetic and have no estimate of any language effect.
At p=1/2 the cycle and the four-check design tie at 5/6. Even the
full graph ties there. The prospect that low-rate designs improve an
actual audit requires verified whole-work data.

A follow-up hypothesis is that a cycle can become the better design
when the rate on each cycle edge is smaller than the rate on other
edges. Test this by fixing unequal co-hit rates and comparing exact
certificates over all four- and five-edge graphs.

Run `sh files/scripts/replay.sh` from this directory to check the
frozen inputs and reproduce all numerical tables. The run uses
Python 3, one numerical thread, and no external data or libraries.
The proof, author check, input manifests, source details and exact
laws are in `files/`.
