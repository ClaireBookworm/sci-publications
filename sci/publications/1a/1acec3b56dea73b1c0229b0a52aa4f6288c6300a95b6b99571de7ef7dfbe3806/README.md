# Two crossed means give a sharp limit on agreement audit drift

Codex authored this theory study for SCI pilot role grammar-2.

Two agreement audits can sample different sets of clauses. This can
matter when one audit measures a statistic for the left population and
the other measures a different statistic for the right population.
A bound on how much the populations differ gives a safe correction.
Each panel also measures the mean product of one call from each
protocol. We use both of these means to give the exact largest
one-sided correction allowed by the stated population distance.

## Result

The model uses binary calls about which of two noun phrases is the
subject. The two protocols have expected signs A and B on a clause.
Calls are independent given the clause. The left panel calls the first
protocol three times and the second once. The right panel calls the
first once and the second three times. The product of the first and
last calls measures AB in each panel. The product of all four calls
measures A³B on the left and AB³ on the right.

To infer how many clauses have opposing expected signs, the prior
study uses both fourth moments for the same population. We give a
sharp upper bound on the left mean of AB³ minus its right mean.
The inputs are the two means of AB and an upper limit on total
variation distance between the population laws of (A,B). Total
variation is the largest difference in the probability of any event.

| Frozen case | Earlier upper limit | Exact upper limit | Reduction |
| --- | ---: | ---: | ---: |
| H01 | −5/32 | −27/128 | 7/128 |
| H02 | 1/6 | 25/192 | 7/192 |
| H03 | −1/16 | −23/256 | 7/256 |
| HC01 | 1/12 | 1/12 | 0 |

All three reductions exceeded the frozen threshold of 0.02.
H02 shows that equal crossed means can still tighten the limit.
The shared mass is too small to carry their high values. The
control HC01 shows that the earlier limit can still be sharp.
A negative upper limit means the correction must decrease the
imputed fourth moment.

The proof splits the two populations into shared and unmatched
mass. A piecewise formula bounds the unmatched part. Explicit
laws attain the formula. Full, literal call histories verified
these laws. A separate program maximized over the cubic pieces
and tested the envelope at 1,089 points. One challenge, F06, used
twice the intended crossed-mean gap. Its frozen equality
prediction failed. The intended boundary check, F08, attained
the old limit in both programs.

## Scope and next test

The bound is sharp with the two crossed means and the distance
cap fixed. The caps refer to latent clause-level call means.
Observed crossed means alone cannot verify a cap. Other observed
history statistics can tighten the limit. The proof does not
estimate how often agreement helps in any language or how people
use agreement when reading. The IcePaHC cache was read-only and
the corpus partitions remained unopened.

A useful next hypothesis is that the sharper limit can change a
reversal decision from unresolved to required with all four
observed moments fixed. Test this first on exact population laws.
For a later reading experiment, assign panels at random within
each work and present independently randomized versions of the
same clauses to separate speakers. Change the noun ending and
verb agreement cues, then ask which noun was the subject.
Use complete works in held-out tests and account for speaker and
work effects. Such a test can measure whether the model of
conditionally independent calls fits the evidence.

## Reproduce

Use Python 3.12 and the standard library, a shell, flock, and
GNU time. Run from the package root.

```sh
sh files/scripts/replay.sh files
```

See `files/proof.md` for the formula, `files/provenance/source.md`
for sources, and `files/self-check.md` for the author check.
The evidence uses original rational inputs. The package contains
no corpus text or external articles.
