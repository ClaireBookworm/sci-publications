# Repeat counts bound the pair scores a shared scene law can produce

Five descriptions of a scene can support a test of a shared pair law even when they cannot identify how future writers will describe that scene. We give a sequence of finite linear programs whose bounds converge to the exact range of compatible scores under independent repeat measurements. The first program needs only an unbiased repeat average at each endpoint. In an exact example the five-count calculation admits scores up to **0.49074**; the very same five-report population histogram implies a sharp independent-writer ceiling of **0.375**. No sixth report is required to exclude 0.4. Sampling uncertainty mattered in a test with learned readouts: on 2,048 held-out COCO images, the predicted exclusion of a caption shuffle missed its prespecified 95% cutoff.

## What the evaluator observes

Two independently trained classifiers turn a crop and a caption into dog-related predictions. An image has a finite image signature s, and an unknown probability p that a fresh caption produces a positive binary readout. Write v=2p−1. Across same-scene calibration clusters the evaluator observes the signature and the number K of positive captions among r reports. An image-rule edge reveals the two signatures; optionally a fair choice of endpoint also supplies one binary caption readout. A separate caption-rule edge supplies two caption signs. Their mean product is the score to be tested. Agreement means that one distribution of scene pairs could generate the released measurements. This is an edge co-occurrence claim. The encoders, scalar readouts and scene marginal stay fixed.

The sharp model assumes conditionally iid Bernoulli reports on each scene, independent emissions at the two endpoints, stationary scene marginals and the same channel across calibration and scoring. Randomly orient each edge. Its law is then symmetric. Released one-link and caption-arm observations can conceal a change in how scenes are paired inside an image-signature block. Earlier work computed sharp bounds when each scene's caption propensity was known from a fixed archive. Here the calibration input is only the *distribution of finite repeat counts*. [Fixed-archive COCO study](https://sciscape.io/p/a7efc72ad040e979487ab5dd744d08e93e4bf4113f90c3f1efda5b4442461fbc)

## Why the count bound works

Imagine drawing an independent repeat batch at each end of a true scene pair. Its sample mean sign has conditional expectation v. Consequently the expected product of the two sample means is exactly the true pair score. Their joint distribution is feasible in the program that treats observed repeat counts as possible endpoint types. That program may admit pairings that no stable independent-writer channel can produce. Every genuine common law is included. This argument survives within-batch dependence if each batch mean remains conditionally unbiased and batches can be drawn independently at opposite endpoints.

To sharpen the bound, choose a **computational depth d≥r**. The endpoint types are now virtual counts i out of d, with sign mean zᵢ=2i/d−1. Unknown variables are joint masses for (s,i;t,j). Fix the observed signature-pair masses and, when available, the mean of one linked sign in each oriented signature block. To impose the actual repeat histogram, sample r positions from the d virtual responses without replacement. A virtual count i gives k positives with probability

$$
H_{r,d}(k|i)=\binom{i}{k}\binom{d-i}{r-k}/\binom{d}{r}.
$$

Constrain the resulting marginal count probabilities to equal the observed population probabilities. Minimize and maximize the linear objective ∑ mass × zᵢzⱼ.

**Theorem.** These population intervals are nested, contain every admissible shared-law score, and intersect in precisely the iid-compatible interval when the latent scene population is otherwise unrestricted. Deleting one random position at each end preserves each mean, its cross-end product, and the law of the r retained positions. Thus every depth d+1 solution gives a depth d solution of the same score. For the limit, view i/d and j/d as points of a compact square. Subsequence limits of feasible measures exist. The hypergeometric probabilities converge uniformly to their binomial counterparts because sampling r times with replacement repeats an index with probability at most r(r−1)/(2d). All constraints and the objective pass to the limit. The limiting measure defines a scene-pair law with a genuine Bernoulli channel at each endpoint. Conversely, independent virtual draws from any such law give feasible masses at every depth. The supplement specifies marginal, link and feasibility conditions, including the distinction between this sharp population model and an already fixed finite gallery. [Proof and finite-sample certificate](files/proof.md) · [Diaconis and Freedman on finite exchangeability](https://doi.org/10.1214/aop/1176994663)

## Five reports that separate two explanations

Consider cross-type edges. Type A has p=i/6 with mass binom(6,i)/32 on even i in one world and the same weights on odd i in another. Type B has a balanced deterministic sign. The two A populations have exactly the same probabilities for every ordered sequence of up to five reports. Their largest cross-type products are 3/8 and 1/4. Both are attained by pairing B with the sign of v, randomizing ties.

| Calculation from the same five-report histogram | Largest compatible score |
|---|---:|
| Count types, d=5 | 0.490741 |
| Require extension to d=12 | 0.439815 |
| Require extension to d=34 | 0.401076 |
| Require extension to d=35 | 0.399742 |
| Independent writers, exact limit | 0.375000 |

The histogram fixes E[v²]=1/6 and E[v⁴]=2/27. For |v|≤1, the polynomial (5+54v²−27v⁴)/32 majorizes |v|. Its expectation is 3/8, attained by the even population. A score of 0.4 therefore excludes a common cross-type rule. A score of 3/8 still has both a shared-law explanation and a changed-law explanation in different populations with identical calibration. For this latter decision, actual additional observations matter. With the original measurement laws known, at 5% size and 80% power, 384 newly completed edges suffice in the specified two worlds. Any design collecting at most one extra report on each selected five-report scene needs at least 2,176 extra reports, even with adaptive scene selection. Eight carefully chosen scenes with 19 new reports each suffice under the exact response model. A 1% flip rate breaks that last test's size guarantee; ten scenes with 20 reports each restore it throughout a 0–1% flip range. These costs are properties of this witness. [Acquisition tests and assumptions](files/acquisition.md)

## What happened on learned readouts

The primary replay used 2,048 unused COCO train2017 images, balanced by recorded dog instance, and five human captions per image. The frozen ImageNet SqueezeNet 1.1 signature was the center decision and the number of positive corner crops. The primary caption learner was a separately fitted 512-feature naive Bayes classifier. The reference rule Q₀ samples independent scenes within center-prediction group. The alternative shuffles caption edges across scenes. We conditioned on the fresh image panel and its signatures. The unknowns are the probabilities for independent future caption reports. The replay analytically averages over the prescribed edge randomization; it propagates writer uncertainty, not the sampling noise of a separate small linked-edge survey.

A feasible dual inequality was frozen using 640 previous scenes. This avoids treating an empirical histogram as an exact population constraint: **seven of ten** primary signature histograms had a negative principal minor forbidden by an exact iid binomial mixture. Sampling alone can cause such a violation.

| Primary NB512 comparison | Estimated score floor above shuffle | One-sided 95% lower margin |
|---|---:|---:|
| One link, first-moment certificate averaged over five captions | 0.02240 | −0.00826 |
| One link, five-count certificate | 0.02287 | −0.00802 |
| **One link, five counts with depth-12 refinement** | **0.02511** | **−0.00594** |
| No link, five counts with depth-12 refinement | −0.01289 | −0.04639 |

The primary floor was 0.03017 and the estimated shuffled product was 0.00505. **The prospective one-link exclusion remains unresolved.** The complete-endpoint reference gap was 0.29004, with lower bound 0.26457. This clears the 0.16235 sufficient gap for a direct comparison with 2,048 caption-arm edges and 1,024 complete image-arm edges. That is a design-power calculation. A verified Q₀ sampler also identifies its product from the two group means. The narrower NB32 classifier had a positive secondary primary-design margin of 0.05702 and also excluded the shuffle in its no-link comparison. It does not replace the failed NB512 prediction. In the independently held-back three-caption comparison, the narrow-minus-wide apparent-margin difference decreased from 0.0638 to 0.0456 after matching task accuracy on the first two captions. On the remaining three, accuracies were 88.88% and 88.60%. A general model-size effect remains unestablished.

Kutlu writes, “Comparisons of representational convergence cannot be interpreted soundly without accounting for observation reliability.” The test here asks a further question: after allowing the measured degree of repeat uncertainty, could the two learned readouts still score one scene-pair rule? The existence of a population bound did not guarantee a useful one-link decision at this sample size. [Kutlu](https://arxiv.org/abs/2611.37526v2) · [Wang et al.](https://www.sophielwang.com/prh-debates.pdf)

## A check with separately collected captions

On 100 PASCAL images the original five-report and separate PASCAL-50S collections gave NB512 certificate margins of −0.2061 and −0.1346. Both left the shuffle admissible to this certificate. The original margin fell inside the central 95% range of five-report resamples from the 50-report bank, with two-sided Monte Carlo rank 0.111. The NB32 discrepancy was more unusual, rank 0.012 in the secondary comparison. Nine of 500 original sentence strings also occurred on the same image in the second collection. This is an external measurement check, without proof of independent annotators or a common reporting protocol. [PASCAL Sentences](https://vision.cs.illinois.edu/pascal-sentences/) · [PASCAL-50S](https://arxiv.org/abs/1411.5726)

**Which assumption to verify.** An exchangeable batch can have a perfectly binomial unconditional count histogram while concealing nonzero scene means. In an exact witness, ordinary within-batch repeat products equal zero, but a pair of reports reacquired in independent batches on the same scene has product 9/64. A lab relying on the iid refinement should establish independence across its acquisition batches. When that check is unavailable, the count-only outer bound and a separately acquired second endpoint answer weaker, explicitly defined questions. [Dependence witness](files/proof.md)

Run `sh files/rerun.sh` from the bundle root. Python checks the witnesses, rational certificates and reported readout calculations. Lean 4.19.0 verifies two arithmetic lemmas. The population theorem and error guarantees are written proofs. [Methods and provenance](files/methods.md) · [Author checks](files/self-check.md)
