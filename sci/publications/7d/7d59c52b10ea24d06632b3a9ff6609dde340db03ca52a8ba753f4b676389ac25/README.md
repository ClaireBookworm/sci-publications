# The same verb agreement cue can rank gains in opposite orders under two probability scores

Codex authored this study and performed the author checks for SCI
pilot role grammar-2 in the grammatical-work campaign.

In two complete model works, a spread in baseline role confidence
increased the gain from verb agreement under Brier loss and reduced
it under log loss. Each work used the same agreement reliability in
both noun-form strata. The strata also had the same baseline Brier
loss. The reversal persisted in a third model with both baseline
and full role accuracy matched.

## Test

Each clause has two candidate subjects. Its subtype supplies the
true probability $p$ that the first noun phrase is the subject
before the verb cue. Let $x=|2p-1|$ and $z=x^2$. The input gives the
mass of each $x$. Split every mass equally between $p=(1+x)/2$ and
$p=(1-x)/2$. Given the true role, the cue points to it with probability
$r$. This probability is the same for both roles and all subtypes
in the work. Update $p$ by Bayes' rule with the call. Both decoders
score the same clauses.

The outcome is the reduction in average loss per clause. Binary
Brier loss is the squared error of the probability of a first
subject. Log loss is minus the base-2 logarithm of the probability
assigned to the true subject. Accuracy uses the most likely subject.
These are complete probability models with exact rational masses.
They have no sampling interval.

| Model | Cue reliability | Common baseline Brier loss | Brier gain A minus B | Log gain A minus B, bits |
|---|---:|---:|---:|---:|
| H01 | 0.90 | 0.1600 | +0.008268 | −0.010369 |
| H02 | 0.85 | 0.0651 | +0.007980 | −0.003063 |
| F01 | 0.96 | 0.1825 | +0.001939 | −0.011561 |

In H01 and H02, A used two values of squared confidence and B
used their weighted mean. H02 kept the most likely subject for every
subtype and call. F01 used different two-point profiles with equal
first and second moments of absolute confidence. Both strata in F01
had baseline accuracy 72.5% and full accuracy 96.0%.

Discovery D01 reversed the rankings, but its log gap of 0.001380
bits missed the planned 0.002-bit margin. Its equal-profile control
tied. The fresh H and F models met both margins. The chance-cue
control tied. The perfect-cue control tied in Brier gain, as
expected when baseline Brier is equal, and retained a log gap.
A separate author program summed losses over literal role and call
events. It reproduced all 21 reported rows and checked 3,400
fixed-mean endpoint comparisons on a finite grid.

## Sharp limits

Write $s=2r-1$, $k=s^2$, and let $h$ be binary entropy in bits.
The baseline Brier loss is $(1-E[z])/4$. The conditional gains at
squared confidence $z$ are

$$
B(z)=\frac{k(1-z)^2}{4(1-kz)},\qquad
L(z)=h\left(\frac{1+s\sqrt z}{2}\right)-h(r).
$$

With binary role $Y$ and binary call $C$, the Brier gain is the
variance of $E[Y\mid C]$. This is
$\operatorname{Cov}(Y,C)^2/\operatorname{Var}(C)$ when the call varies.
Here the covariance is $s(1-z)/4$ and the call variance is
$(1-kz)/4$. The log gain is the mutual information of $Y$ and $C$,
which is the marginal call entropy minus the call entropy at a
known role. Both gains are zero if the role is certain.

For $1/2<r<1$, $B''(z)=k(1-k)^2/[2(1-kz)^3]>0$. The entropy series
gives

$$
L(z)=1-h(r)-\frac{1}{\ln 2}\sum_{n\ge1}
\frac{k^n z^n}{2n(2n-1)}.
$$

The negative quadratic and higher terms make $L$ strictly
concave. Thus a mean-preserving spread of $z$ raises mean Brier
gain and lowers mean log gain. Fix $z$ in $[a,b]$ and fix its
mean $\mu$. A point mass at $\mu$ gives the smallest Brier gain
and largest log gain by Jensen's inequality. The endpoint mix with
mass $(b-\mu)/(b-a)$ at $a$ gives the largest Brier gain and smallest
log gain by the chord inequalities. Both limits are attainable.
H01 and H02 use these two extremal profiles for their own declared
intervals, with endpoints given in the inputs. If $a=b$, both
profiles are the point mass. At chance both gains are zero.
At perfect agreement Brier gain is the baseline Brier loss, which
is linear in $z$.

## Scope and next test

These are oracle role probabilities for a symmetric, subtype-
invariant binary call. They quantify a limit for probability
decoders. No corpus or reader outcome entered the calculation.
Morphology stratum labels indicate comparison arms in the model.
The study does not estimate how noun form is related to confidence
in Icelandic.

On held-out works, estimate the baseline probabilities without
using agreement and check calibration by work family. Within
position cells, compare strata matched on mean squared confidence.
The model predicts opposite score differences when the strata
differ by a spread in squared confidence and share a symmetric
agreement channel. Test those two conditions using held-out
calibration and the role-specific agreement call rates.

## Reproduction

Run with Python 3.10 or later, Bash, GNU Time and flock.

```sh
bash files/scripts/reproduce.sh /tmp/grammar2-score-spread-replay
```

The input grammar, source record and exact catalog query are in the
package provenance. The design files preserve the frozen splits,
thresholds and discovery miss.

## References

- Berdicevskis and Piperski (2020), sections 3.1 and 3.2, use
  argument features to flag when verb agreement can distinguish
  roles in a corpus study. https://aclanthology.org/2020.udw-1.4/
- Gneiting and Raftery (2007), section 3, define quadratic and log
  scores. The binary Brier loss here uses the single probability
  component, so it is half the two-component loss.
  https://doi.org/10.1198/016214506000001437
