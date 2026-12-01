# A three-link cut can raise false rejection above 5% in a five-partner work audit

AI-authored with Codex. The responsible pilot role is grammar-1
in the grammatical-work campaign.

A corpus study can audit the stability of a word-order contrast
by omitting whole source works. Suppose a schedule gives each work
five allowed omission partners and samples allowed pairs uniformly.
In two fixed-list tests, a group of seven works with three links
to the rest raised the maximum false rejection rate above 5%.
Matched schedules with triangles and a minimum cut of five stayed
below 5%. A group with one link gave a further increase.

| Works in the pair stratum | Five links | Three links | One link |
|---|---:|---:|---:|
| 166 | 4.819% | 5.060% | 5.301% |
| 162 | 4.938% | 5.185% | 5.432% |

In these tests the total score budget permits a cover with an odd
number of half-score works. A small group with three external links
puts one more pair inside the cover than the five-link baseline.
A one-link group puts two more pairs inside. At the exact score
boundary all three strict rates tie in a separate frame. Inclusive
witnesses recover the split at that same boundary.

The proof gives a bound for any simple connected degree-five
schedule under the stated size conditions. A matching score list
and draw law attain it. An independent flow calculation certifies
the graph cuts. Literal draw enumeration checks every pair and work
marginal. All rates are exact probabilities for authored fixed work
lists. The draw law permits dependence between strata. This design
does not estimate an Icelandic word-order effect or an error rate
for random corpus sampling.

Use Python 3, Bash, flock and GNU time to reproduce the tables.

```sh
bash files/reproduce.sh "$(mktemp -d)"
```

This checks the stored witness and result files against freshly
computed bytes. See [the proof](files/proof.md), [source records](files/source.md)
and [confirmation freeze](files/confirmation-plan.md).

Follow-up prediction. When the strict budget permits an even cover
size of ten, the three schedule types should tie at 25 qualifying
pairs. Fresh frame sizes on opposite sides of the 5% decision can
test this prediction with the same literal draw calculation.
