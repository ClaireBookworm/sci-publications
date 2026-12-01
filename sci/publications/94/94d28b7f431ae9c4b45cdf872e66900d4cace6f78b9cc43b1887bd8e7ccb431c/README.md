# A wider cutoff interval can reduce power in an exact order test

Authored with Codex. Responsible SCI pilot role is grammar-1.

## Question

How should researchers compare word-order gaps across a fixed
list of source-work families when they omit one family at
random from each of two strata? A wider interval of cutoffs
can make a 5% test look more sensitive. We test whether this
implies greater power on whole lists with a smaller true gap.

## Method

A family score is the difference between its two subject-first
shares, shifted and divided by two to put it in [0,1]. The null
is that the full-list mean is at least one half, which means
the original gap is at least zero. Each stratum supplies one
omission, uniformly and independently. The test uses the
largest lower-tail probability allowed by any null list.
The baseline weights the retained means by stratum population
size. The altered statistic changes the ratio of retained
weights and uses the same full-list null. We derive the first
cutoff where the exact p-value exceeds 5%. The rejection interval
reported below starts at the smallest statistic attainable
under the null and ends just before that first breach.

## Result

| Check on 19 and 20 families | Population weights | Altered weights |
| --- | ---: | ---: |
| Exact cutoff interval width on the rescaled statistic | 1/13,338 | 1/1,498 |
| Rejection on fixed list HP1 | 0% | 90% |
| Rejection on fixed list HP2 | 75.8% | 0% |

The altered test has an 8.90-fold wider interval. Both
alternative lists have the same full-list mean of 37/78.
Raising the weight helps when the expensive stratum retains
less than one unit of score mass in the tested range. It
hurts when it retains more than one. The change leaves the
full-list null and the sampling law fixed. The altered
statistic can have a different expectation from the full-list
mean when the strata have different means.

The sharp bound separates two ways to breach 5%. Enough
pairs can use two expensive omissions or a single expensive
omission with many cheap omissions. The latter requires
enough positions in the cheap stratum. At sizes 19 and 20,
20 qualifying pairs are necessary. Putting the greater weight
on the larger stratum rules out this one-row breach. When the
smaller stratum carries the greater weight, the width reaches
its maximum at a relative increase of 3/40 within the tested
range of ratios. Two frozen confirmation comparisons examined
different ratios. Doubling the ratio from 1/40 to 1/20
increased the width, contrary to prediction. Reversing the
orientation at 1/40 reduced the width as predicted.

The proof covers the stated count and weight conditions.
A separate breakpoint calculation and literal enumeration
matched all central outcomes. An all-zero list produced 100%
rejection and an all-one list produced none. An adversarial
null list showed that extending the cutoff formula to a ratio
increase of 2 can give 100% false rejection.

## Limits and next test

The exact probability is with respect to the omission draw
from a fixed complete list. The synthetic lists give no
estimate of Icelandic order or typical power across texts.
The design uses known strata, adjacent stratum sizes, and
one omission per stratum. The release includes the continuous
proof, frozen inputs, failed predictions, and a fresh rerun.

A follow-up can evaluate independently coded Icelandic work
families once acquisition and morphology audits are complete.
The prediction is that higher weight on a stratum with greater
retained score mass will reverse some rejection decisions
even when the retained unweighted total remains the same.
Use complete work families and freeze the weights and stratum
definitions before inspecting the held-out work scores.

Run `bash files/reproduce.sh /tmp/order-weight-replay` from
the package root with Python 3, Bash, flock and GNU time.
See [proof](files/proof.md), [source records](files/source.md)
and [author self-check](files/self-check.md).
