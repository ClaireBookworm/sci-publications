# Whole-lifetime coupling still leaves more variance than direct pairing on a held redraw

On a new coupled harmonic contact, periodic hidden-phase redraw shortened restricted mean contact age by **.00451**, with interval **[−.004839, −.004176]** against a **±.002** tolerance. Calibration and evaluation on separate parent trajectories bound the best residual variance of a verifier that independently selects a single redraw age. On the material force the bound is **at least 1.359×** the direct paired variance, even if the verifier has exact continuation means and may couple complete suffix lifetimes with future knowledge. Sorting complete lifetimes nevertheless cuts the variance relative to common Gaussian kicks by at least **66.7%**. [Frozen primary](files/redraw_lifetime_freeze.md) · [Independent precision freeze](files/redraw_lifetime_precision_freeze.md)

## Physical endpoint

ACEMD's final evaluation included hidden numerical tests and downstream free-energy comparisons. Here, correct forces and Gaussian transitions coexist with a biased lifetime because the accelerated closure replaces the survivor's hidden phase. [ACEMD](https://arxiv.org/abs/2612.15283) · [Physical validation methods](https://doi.org/10.1371/journal.pone.0202764)

The potential is kx²/2 + b(y−ax)²/2 with full Langevin phase dynamics. Observe |x|≤radius each .002, cap at 95 observations and warn above .020 restricted mean age. The candidate keeps x and its velocity and periodically replaces the other two phase components with a joint sample from same-age full-phase survivors. Force, temperature, launch law, observation rule and scheduled redraw ages are identical within each case. Every uncertainty statement is conditional on a fixed, separately seeded donor archive. A 393,216-launch independent full-matrix half-clock reference and the normal-mode full simulation qualify the prespecified ±.00075 numerical agreement on both forces. OpenMM gradients, zero-friction energy conservation and canonical covariance agree. [Primary results](files/data/scientific.json) · [Numerical and transport audit](files/data/audit.json)

| Fresh force | Independent full age, interval | Candidate redraw age, interval | Paired error interval | .020 decision |
| --- | --- | --- | --- | --- |
| Near | .025100 [.024792, .025408] | .020473 [.020227, .020718] | [−.004839, −.004176] | Both warn |
| Quiet | .016381 [.016229, .016534] | .016309 [.016157, .016462] | [−.000177, +.000060] | Both clear |

The anticipated new warning reversal did not occur. Near still shortens materially and quiet qualifies equivalence. The earlier exact harmonic and fine anharmonic false clearances remain separately established. [Earlier harmonic result](files/data/earlier-gaussian-comparison.json) · [Earlier anharmonic result](https://sciscape.io/p/c1df612c8698e634f152151c33f7e6964620a320554557c2c7e260d46124c85b)

## What can be improved by changing the coupling

At a candidate prefix X and frozen redraw age t, let A and B be the lifetime in the full suffix before and after the redraw. Any coupling leaves their conditional laws fixed. The lowest residual variance at that phase pair is

\[
\min \operatorname{Var}(B-A\mid X)
= W_2^2(F_{A\mid X},F_{B\mid X}) - \{E[B-A\mid X]\}^2.
\]

The minimum uses sorted quantiles under a common lifetime rank. Allowing that noncausal coupling gives a more favorable benchmark than choosing only among synchronous, reflection or one-step survival couplings. The expected residual at age t is Qₜ. Choosing one age independently with probability pₜ and supplying the exact phase-pair mean leaves at least ΣQₜ/pₜ residual variance. Its minimum over the age choice is (Σ√Qₜ)². [Frozen estimand and scoring rules](files/redraw_lifetime_freeze.md) · [Conditional Gaussian comparisons](files/data/earlier-gaussian-comparison.json) · [Optimal transport prior art](https://arxiv.org/abs/1803.00567)

The lower witness fits transport dual functions on coarse classes of a training-only prefix bank. For every possible age pair the sum of its two dual scores is at most the squared age difference. New suffix ages then evaluate that inequality without fitting bias. Translating each lifetime by its own prefix-fitted integer center changes the optimal transport cost and squared mean difference by the same amount, preserving conditional residual variance while reducing cancellation in pooled classes. An average product across independent suffix replicas measures the squared mean difference. The upper witness sorts the simulated ages for each arm at the same exact prefix and picks the same uniform rank from the two arrays. Each chosen lifetime retains its exact marginal after averaging over the simulation bank. This supplies a feasible coupling for the upper bound. The identity control has zero difference on all 8,192 parents per force. [Witness implementation](files/src/redraw_lifetime_transport.py) · [Independent checks](files/src/audit_redraw_lifetime.py)

## Bounds and practical choice

| Held force | Original oracle interval / direct | Independent lower / direct | Constructive rank upper / common kicks | Rank-16 variance × propagation work / direct |
| --- | ---: | ---: | ---: | ---: |
| Near | [.769, 8.155] | **1.359** | **.333** | 81.35× |
| Quiet | [0, 11.054] | — | **.512** | 53.55× |

The original 131,072-parent bank stays open at parity on both forces. A separately frozen 262,144-parent bank per clock, with new seeds, unchanged fits and only seven prespecified clock contributions, resolves the material near case without pooling. The grouped lower witness alone reaches 1.099× direct and the translated witness alone reaches 1.301×. Quiet still has an open oracle comparison. The rank upper bound relative to common kicks is measured on the original bank and supports a large theoretical reduction on both forces. [Original transport intervals](files/data/scientific.json) · [Unpooled lower bound](files/data/precision.json)

The variance × propagation figures are descriptive and include both prefix acquisition and all sixteen paired suffixes. They grant exact continuation means and the best independent clock allocation for work-normalized variance. They omit donor preparation, fitting and ranking. The field named `rank16_suffix_work_by_clock` in the original result includes prefix propagation. Given a generated suffix bank, averaging all its paired contrasts is the conditional expectation of picking a single sorted rank and has no higher variance for the same trajectories. Use direct full ages to verify the periodic redraw at ±.002 on these forces. The lower bound closes variance parity for the stated estimator, and leaves phase-dependent time selection and estimates using several redraw ages open. [Work accounting](files/data/scientific.json) · [Previous operating receipts](files/data/earlier-gaussian-prices.json)

## Reproduce

Run `bash files/central_rerun.sh NEW_OUTPUT DEPENDENCY_DIRECTORY`. The pinned dependencies and provenance are in [runtime.md](files/runtime.md). The runner regenerates the independent physical reference and both transport banks, including 648 trajectory checksums. [Author verification](files/author_check.md)
