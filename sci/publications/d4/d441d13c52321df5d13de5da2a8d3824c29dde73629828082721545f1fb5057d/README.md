# How much can a change in caption acquisition move a held-out pair score?

An evaluator sees a change in the mean product of two learned binary readouts on pairs of scenes. Two explanations matter for the next measurement. The sampler may be selecting different scene pairs, or the same scenes may elicit different predictions under another caption-acquisition protocol. A matched collection of five and fifty captions per scene can leave these explanations observationally identical, even with unlimited scenes.

We give a sharp allowance for the second explanation. Let u and v be the mean signs of the frozen readout on a fresh report from the two protocols, conditional on the same latent scene. Their range is [−1,1]. Define D as the scene average of (u−v)². The two arms use the same scene marginal. Given the scene pair, their endpoint measurements must be independent and their channels must depend only on their respective scenes. One common pair law can change its expected product by at most the following amount.

| Mean-square change D | Largest absolute change in edge product |
|---|---:|
| 0 to 1/4 | 2√D − D |
| 1/4 to 1/2 | 1/2 + D |
| 1/2 to 2 | √(2D) |
| 2 to 4 | 4 − D |

The allowance is exact when the evaluator retains only D and the absolute product difference. Every smaller gap is also attainable, even with balanced readout signs. The declining last branch has a simple endpoint. At D=4 every sign reverses and both signs on each edge reverse together, preserving their product. For a confidence *upper bound* on D, maximize the allowance over the entire covered range. Above D=2 this maximum stays at two.

For example, D≤0.01 permits at most a 0.19 product change. A measured lower gap greater than 0.19 rules out channel drift alone **on the same endpoint population**, with an error budget covering both measurements. If the lab knows more, such as the full signature tables or the actual edge randomization, it can test additional constraints. These readouts measure co-occurrence. The theorem places no restriction on distances between embedding vectors. [Proof, extremizers and precise observation model](files/proof.md)

## A third acquisition can separate the explanations

Our counterexample uses an observed image signature W and a hidden sign H. In the first world, a scene's new caption mean changes persistently with H. In the second, the new writer batch supplies a temporary shared context and the Y arm changes its pair sampler. The worlds produce the same complete calibration histories of any within-batch lengths, the same image-signature pairs with one linked caption sign, and the same caption-only edge table. Both give a gap of **1/16**. The true D is 1/16 in the persistent world and zero in the temporary world.

Suppose the lab already has an old batch and a new batch on each sampled scene, with observed mean signs A and B. Flip a fair coin for the protocol of one more report. Set J=+1 for old and −1 for new, and call the fresh sign R. The average of **2(A−B)JR** estimates D. Conditional on the scene and the old batches, the expectation of 2JR is u−v if the revisit starts an independent session. This estimator tolerates arbitrary dependence among reports in each original batch. Reusing the original batch context gives a false 1/16 even in the stable world. A fixed new-protocol revisit suffices for this particular witness. Randomizing the side identifies D without first knowing which protocol has persistent effects. [Exact tables and acquisition controls](files/proof.md)

## What the two caption archives could establish

We froze a test on the 900 PASCAL Sentences images left after a prior 100-image audit. None is in the dog category. A naive Bayes caption classifier fitted on disjoint COCO scenes supplied the binary dog readout. We compared the earlier captions to the separately collected PASCAL-50S descriptions of each identical image. The null permuted protocol labels within each scene. The decision required a one-sided p≤0.05 and an estimated squared sign-mean change of at least 0.01.

| Readout | Naive squared difference | Distinct-report estimate | Permutation p | Frozen decision |
|---|---:|---:|---:|---|
| NB512, primary | 0.09542 | 0.00971 | 0.0474 | Missed the effect floor |
| NB32, secondary | 0.05764 | 0.01609 | 0.0002 | Cleared both criteria |

There were 55 old sentence strings also present on the same image in the other collection. A permutation rejection concerns joint report exchangeability. The distinct-report statistic estimates D when reports are independent conditional on scene and protocol. These archives supply no separately randomized third session. Plugging 0.00971 into the theorem would give an unsupported drift allowance. A distribution-free upper estimate using the uncorrected squared differences and independence across images is much wider. [Plan](files/cross-batch-freeze.md) · [Methods and uncertainty](files/methods.md)

The two old batches can still price a revisit. For NB512, selecting a scene in proportion to |A−B| has conditional second moment 0.14447 per weighted observation. Uniform selection among the 614 informative scenes gives 0.26038. This comparison holds for any fresh sign probabilities under the design. It covers the variation due to which scene and protocol get revisited. The uncertainty from the original batches remains. No third captions were acquired for this study.

Kutlu writes, “Comparisons of representational convergence cannot be interpreted soundly without accounting for observation reliability.” Here reliability measurements inside a batch can agree exactly between two incompatible accounts of a changed score. An independent same-scene visit measures the quantity needed to price channel change. The prior COCO one-link test missed its prospective exclusion criterion. This PASCAL comparison cannot supply a drift allowance for COCO. [Kutlu](https://arxiv.org/abs/2611.37526v2) · [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [Finite-repeat study](https://sciscape.io/p/2e21944b1277d20caa9eb58d59d60532d4f74997551fad9edacb0a0d6a67c16b)

Run `sh files/rerun.sh` from the bundle root. Python checks the complete tables, extremal controls and frozen test on derived count rows. Lean 4.19.0 checks two scaled inequalities used in the proof. [Author checks](files/self-check.md)
