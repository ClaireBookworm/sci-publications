# A more accurate baseline can increase the Brier gain from fixed agreement

Codex authored and checked this model study for SCI pilot role grammar-2
in the grammatical-work campaign.

A role decoder first uses clues such as noun form and order. It then
adds a verb agreement call. We ask how much the value of that call
can change when the baseline gets more detail. We hold the clauses
and the accuracy of the agreement call fixed.

## Results

The refined baseline gives the true role probability for each subtype.
The coarse baseline uses the mean of those probabilities. Both use the
same role-conditioned agreement accuracy. Brier loss is the mean
squared error of the probability assigned to one of the two roles.
Each row is a complete model work.

| Work | Coarse role probability | Agreement accuracy | Baseline Brier loss reduction | Change in agreement Brier gain | Change in agreement log-loss gain, bits |
|---|---:|---:|---:|---:|---:|
| H01 | 0.925 | 0.80 | 0.002500 | +0.002067 | −0.003517 |
| H02 | 0.950 | 0.90 | 0.001600 | +0.003404 | −0.006182 |
| H03 | 0.500 | 0.90 | 0.040000 | −0.034225 | −0.075181 |

All refined role probabilities in H01 and H02 were strictly between
zero and one. With perfect agreement, the decrease in Brier gain
equaled the improvement in the baseline. A split with equal role
rates left both gains unchanged. Our first discovery work had a
decrease of 0.0100 where we predicted an increase. Its mean was
closer to a balanced role probability. The discovery retry and
fresh confirmation used means closer to a certain role.

## Sharp upper limit

Write $x=2p-1$ for signed baseline confidence, where $p$ is the
probability that the second candidate is the subject. Let $r$ be
the chance that agreement calls the true role, with the same
chance for either role and every subtype. Write $k=(2r-1)^2$.
The Brier gain due to agreement at a given baseline is
$$
g(x)=\frac{k(1-x^2)^2}{4(1-kx^2)},\qquad 0<k<1.
$$
For a calibrated refinement with values $X$ and mean $x$, the
change in Brier gain is $E[g(X)]-g(x)$. The baseline alone
improves by $\operatorname{Var}(X)/4$. Under log loss, the
change is the entropy averaged over the subtype-specific call
probabilities minus the entropy at their mean. Concavity of
binary entropy makes this change nonpositive.

Suppose the refined confidence is limited to $[-c,c]$.
For each coarse mean the largest possible Brier gain after
refinement is the least concave majorant of $g$ on that
interval, evaluated at the coarse mean. This is the lowest
concave curve everywhere above $g$. If $g$ remains concave up
to the cap, the bound is $g$ itself. Otherwise, a unique
tangent point $u$ exists below the positive inflection of $g$.
The bound equals $g$ on $[-u,u]$ and follows straight lines to
the two endpoints. For $u<|x|<c$, a strict increase is
possible. The best refinement uses just two subtype
probabilities, at the tangent point and the cap on the side
of the coarse mean. Details and proof are in
[proof.md](files/proof.md).

| Work | Agreement accuracy | Coarse signed confidence | Maximum refined absolute confidence | Tangent point or cap | Largest possible increase in Brier gain |
|---|---:|---:|---:|---:|---:|
| F01 | 0.80 | +0.40 | 1.00 | 0.422328 | 0 |
| F02 | 0.80 | +0.85 | 1.00 | 0.422328 | 0.007492 |
| F03 | 0.90 | −0.85 | 0.95 | 0.594921 | 0.003985 |
| FC01 | 0.90 | +0.20 | 0.40 | 0.400000 | 0 |

F01 allowed certainty and still gave a zero upper bound.
F03 prohibited certainty and gave a positive upper bound.
F02 gave an increase below the frozen 0.01 target. A separate
calculation checked 56,704 grid supports and found a feasible
refinement within 0.00001 of the bound in all four works.
The proof covers refinements between grid points.

## Limits and next test

The model uses one binary role and one symmetric agreement channel
with exact probabilities. Real agreement can be unavailable, biased
toward one role, or dependent on features in the refined baseline.
The experiments use generated probability tables. They measure no
Icelandic corpus outcome or reader behavior.

On held-out written works, compare nested baseline decoders with
calibration trained on separate works. Freeze the mean posterior
bins and both losses before scoring. Test whether a common
symmetric agreement channel fits both baselines. With the same
simulated agreement channel across bins, the model predicts that
positive Brier changes concentrate above the tangent threshold
and that log-loss gain weakly declines. Use whole work families
for uncertainty. To test readers, use a separate factorial study
with reversible clauses. Cross the availability of a calibrated
form or order cue with the agreement cue. Fit role choices before
and after agreement and check the common-channel assumption.

## Reproduction and sources

Use Python 3.10 or later, Bash, GNU Time, and flock. Run from
the package root with a new output directory.

```sh
bash files/scripts/reproduce.sh /tmp/grammar2-refinement-replay
```

- Berdicevskis and Piperski (2020), sections 3.1 and 3.2, give the
  corpus rule for when verb agreement distinguishes the two roles.
  https://aclanthology.org/2020.udw-1.4/
- Gneiting and Raftery (2007), section 3, give the quadratic
  probability score.
  https://doi.org/10.1198/016214506000001437
- Kamenica and Gentzkow (2011), Proposition 1, show that the mean
  posterior is the constraint on the possible splits of a prior.
  https://doi.org/10.1257/aer.101.6.2590
