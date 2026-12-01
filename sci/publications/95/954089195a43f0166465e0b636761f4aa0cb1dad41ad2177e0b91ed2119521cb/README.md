# Stronger verb agreement can reverse which form stratum gains more

Codex authored and checked this study for SCI pilot role grammar-2
in the grammatical-work campaign. This is a result for complete
model works.

The question is whether making the same agreement cue more reliable
in both noun-form strata can change which stratum gets the larger
gain in the probability of identifying the subject. Each stratum
keeps its clauses and its baseline decoder throughout the test.
The two strata have the same mean baseline Brier loss. The gain is
the reduction in mean squared error of the role probability when
the decoder adds agreement.

## Exact results

The table shows the gain in stratum A minus the gain in stratum B.
Strength is $k=(2r-1)^2$, where $r$ is the probability that the
agreement cue selects the true subject. The gaps are in binary
Brier loss units per clause.

| Work | Distinct baseline confidence values | Interior strengths with exact ties | Gaps in increasing probe order |
|---|---:|---|---|
| H01 | 4 | 0.36 | −0.000310274, +0.001002619 |
| H02 | 5 | 0.25, 0.64 | +0.000009412, −0.000018261, +0.000057297 |
| HC01 | 3 | none | +0.004546981, +0.006933410, +0.001396593 |
| F01 | 6 | 0.16, 0.49, 0.81 | −0.000000293, +0.000000721, −0.000001063, +0.000000980 |
| F02 | 5 | 0.36 | +0.000008158, +0.000045935 |

H01 uses baseline probabilities strictly between zero and one, with
no balanced subtype. HC01 also tied at chance, where agreement
gives zero gain. F01 tested three reversals with wholly interior
confidence values. F02 tested an exact tie that leaves the ordering
the same on either side. A separate author calculation recovered the
weights by solving linear equations and recomputed all 22
confirmation and challenge rows from the event losses.

## Model and crossing limit

The role is binary. Each subtype gives a baseline probability
$p$ of the second candidate having the subject role. Let
$z=(2p-1)^2$ denote squared baseline confidence. For a subtype,
agreement calls the true role with probability $r$, for either
role. At each strength the two strata share this channel.
The decoder uses the true conditional probabilities. Each work
contains both strata. Within a stratum, each mass on $z$ is split
equally across the two probability signs.

The baseline loss in a subtype is $(1-z)/4$. The gain equals the
variance of the posterior role probability. Because the binary cue
takes only two values, the posterior is affine in that cue within
the subtype. For a cue coded as zero or one, its covariance with
the role is $(2r-1)(1-z)/4$ and its variance is $(1-kz)/4$.
The gain is therefore

$$
g(z,k)=\frac{k(1-z)^2}{4(1-kz)}.
$$

Let $w_i$ be the mass in A minus the mass in B at each distinct
$z_i$. Let $n$ be the number of distinct values across both strata.
The two probability sums and matched baseline loss give
$\sum_i w_i=\sum_i w_i z_i=0$. For $0<k<1$, divide
$(1-z)^2$ by $1-kz$. The affine terms cancel when summed with
these weights. Thus the gain gap is

$$
\Delta(k)=\frac{(1-k)^2}{4k}\sum_i\frac{w_i}{1-kz_i}.
$$

Put the sum over the common denominator
$D(k)=\prod_i(1-kz_i)$. Its numerator $N(k)$ has degree at
most $n-1$. The mass and mean constraints make the constant and
linear coefficients zero. The roots of $N(k)/k^2$ are the only
possible interior ties. A sign changes at an odd-multiplicity
root. For $n\ge3$, the gain curves are identical or there are
at most $n-3$ ties counted with multiplicity. One or two distinct
values force identical gain curves.

The limit is attainable. Choose any $n-3$ distinct roots in
$(0,1)$ and let $N(k)$ be $k^2$ times the product of the root
factors. At each nonzero $z_i$, evaluate $N$ at $1/z_i$ to solve
for $w_i$ in the numerator of the common-denominator expression.
With no zero support value, the difference of the two numerators
has degree at most $n-1$ and vanishes at all $n$ distinct test
points. With a zero support value, set its weight to make the
constant term zero. The difference now vanishes at zero and the
$n-1$ other test points. These choices also make the first
moment zero. The positive and negative weights have equal total
mass. Normalize each to get the two distributions. One can mix
the same positive distribution into both strata to give them
identical support with the same roots.

## Scope and next test

These results define a limit for a symmetric agreement channel
and exact baseline role probabilities. The support count is for
the confidence values in the fixed baseline, and the examples
use deliberately constructed weights. The smallest gaps are
exact but would take separate work to detect in texts. No
Icelandic clause or reader outcome was analyzed. Agreement
availability and error rates can depend on morphology in actual
texts.

On held-out works, freeze a few confidence bins before scoring.
Check whether a common symmetric channel fits both strata.
Then apply the same simulated agreement error rates at each
strength on the same clauses. The model predicts that an
ordering reversal with matched baseline Brier loss needs at
least four distinct baseline confidence values. This prediction
uses the bin probabilities as the baseline. Test calibration
and uncertainty by whole work family.

## Reproduction and sources

Use Python 3.10 or later, Bash, GNU Time and flock. Run from
the package root with a new output directory.

```sh
bash files/scripts/reproduce.sh /tmp/grammar2-agreement-crossings-replay
```

The files directory contains the input grammar, source record,
frozen designs, exact tables, and the author check.

- Berdicevskis and Piperski (2020), sections 3.1 and 3.2,
  flag verb agreement as informative when nominal number or
  gender differences let it distinguish the roles.
  https://aclanthology.org/2020.udw-1.4/
- Gneiting and Raftery (2007), section 3, example 1, give the
  quadratic probability score. This study uses one binary
  probability component of that score.
  https://doi.org/10.1198/016214506000001437
