# The repeat sampler determines whether two learned readouts agree on a scene

Two models can have identical task accuracy while giving different predictions on individual scenes. A lab comparing their responses must decide whether to buy another report or recover the sampling record for the reports it already has. On a held-out COCO image–caption panel, knowing how the lab sampled two repeats settled a disagreement that the entire anonymous response table could conceal.

The image model classified five crops of each image. The text model classified five original captions. Let u and v be their expected signs under a uniformly chosen slot on the same scene, with −1 and +1 the two possible decisions. We tested whether D, the scene average of (u−v)², could be zero. A curator independently drew a pair of distinct slots in each modality. The table-only evaluator saw both two-sign batch means on the same image, with the image ID and label removed. Each batch mean has three possible values. The target was the population law of these nine joint outcomes for a fixed finite gallery.

## What the sampling record tells the evaluator

From 1,024 unused images, the frozen rule retained 74 with different crop and caption positive counts. It balanced opposite count differences within each object label so both models had **72.70% accuracy**. This is a selected stress test. A curator with all five signs knows which scenes disagree. The table-only observer receives neither those signs nor the per-image screening information.

| Information available for the 74 images | What follows for the mean squared difference D |
|---|---:|
| Nine outcome frequencies, independent acquisition between modalities, arbitrary repeat dependence within each | Sharp interval [0, 0.87135] over unrestricted scene populations |
| Same frequencies and nonpositive pooled covariance between repeats within each modality in aggregate | D ≥ 0.34162 |
| Known uniform draw of two distinct slots out of five per modality | D = 512/925 = **0.55351** |

The stable alternative also works with exactly 74 equally weighted scenes, five slots per modality, distinct slots within each pair, and uniform inclusion probability for each single slot. What changes is **which slots appear together**. The exact smallest departure from uniform ordered-pair sampling that permits stability is **32/185, or 17.30%**, in total variation averaged across scenes and modalities. Necessity follows from a bounded-product inequality. A rational alternative attains the bound and reproduces every cell. Including the 530 matched count ties gives 604 images and reduces the sharp departure to **16/755, or 2.12%**. A log of the joint slot sampler can therefore carry more decision-relevant information than another anonymous repeat.

The calculation is short. Write C for the cross-modal product of the two batch means and W for the sum of the two within-batch sign products in expectation. With uniform draw of distinct pairs from five slots,
$$
D_5=2/5+(4/5)W-2C.
$$
If δ bounds the actual average total variation from that sampler, while keeping uniform one-slot inclusion, then |D−D₅|≤16δ/5. A second way to audit the assumption uses the two within-batch covariances conditional on scene. Their sum must equal W−2C for stable means. On the primary table, stability needs this sum to be 79/324 (24.38%) of total conditional single-sign variance. Any upper budget below that excludes stability. [Derivation, scope and attaining samplers](files/proof.md)

## When observing both repeats together can decide the question

There are two ways to save one report per scene: retain both image reports and one caption report, or both caption reports and one image report. Even knowing *both* of those laws from separate scenes can miss a change visible when all four signs stay linked. In an exact pair of worlds the thinner records agree in every cell. Yet the probability that one batch mean is +1 and the other zero changes from 2/5 to 3/5. The largest such probability under stable means is 1/2. A test with 170 independent full records has size 0.03871 or smaller and power 0.80575 against the specified alternative. A shared context generating the two batches on the same scene breaks this conclusion. [Exact worlds and full-support control](files/proof.md)

For general finite batch values, the stable tables are a convex mixture of independent products of two distributions with the same mean. We reduce the feasibility problem to finitely many second-order cone constraints. Positive decisions use explicit probability mixtures. Negative decisions use a linear score whose ceiling is checked on every possible mean, including between numerical grid points. The population characterization builds on the extreme points of moment sets. [Winkler](https://doi.org/10.1287/moor.13.4.581)

## A population exclusion failed to transfer

The object label is another piece of information the pooled table conceals. After confirmation we released it jointly with the repeats. On the 30 dog-positive images, neither thinner design, even combined, could reject stability; all four signs together could. That exclusion was too small for a modest fresh survey. An explicit stable companion implies **at least 11,814 independent full records** for 5% size and 80% power on this particular gallery under anonymous sampling with replacement.

We then froze that full-table score and selected a further 1,024 previously unused dog-positive images. On the 58 retained images the score fell **0.01757 below** its stable ceiling. An exact stable model reproduced the complete new table, so refitting the score cannot rescue the anonymous exclusion. The logged sampler still identified D=0.49103. The extra label and full records yielded a population distinction on the first subgroup; the prospective repeat failed. The paper gives a separate finite-gallery parity check and its precision limitation. [Replication plan](files/paired-replication-plan.md) · [Replication and exact certificates](files/replication.json)

Comparing 32 and 512 caption features on the same primary scenes gave a raw narrow-minus-wide D difference of 0.05622. At matched class-specific task accuracy (81.25%) and equal report richness it fell to 0.02000. Only two of 48 retained images still had different caption positive counts. This comparison leaves general model-size scaling unresolved.

Kutlu writes, “Comparisons of representational convergence cannot be interpreted soundly without accounting for observation reliability.” Here the single-report inclusion rates can be identical in two explanations. Which reports occur in the *same batch* determines what the evaluator can learn about common scene means. This is a result about one projected readout and its measurement protocol. It supplies a premise for a shared pair-score test; it makes no empirical claim about the geometry of the encoders. [Kutlu](https://arxiv.org/abs/2611.37526v2) · [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [Prior pair-score bound](https://sciscape.io/p/d441d13c52321df5d13de5da2a8d3824c29dde73629828082721545f1fb5057d)

Run `sh files/run.sh` from the bundle root. Python verifies the held-out calculations, exact witnesses and lower bound. Lean 4.19.0 checks three algebraic steps. [Methods and data provenance](files/methods.md) · [Author checks](files/self-check.md)
