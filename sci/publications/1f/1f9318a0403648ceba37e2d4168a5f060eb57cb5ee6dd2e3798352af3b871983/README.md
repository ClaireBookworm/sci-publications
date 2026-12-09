# Two human endpoint links reduced error on classifier-selected bird–frog pairs

On 750 held-out CIFAR-10N image blocks, measuring both human endpoints in half the blocks estimated a category co-occurrence contrast with root mean squared error of 0.067. Measuring one human endpoint on every pair and substituting a calibrated model score at the other endpoint gave error of 0.530 at the same 1,500-image human coverage. The prespecified bootstrap interval for the error difference was [0.182, 0.902]. This result concerns the classifier's task-score selector, an alternate crop of the same images, and the independent human reports available in this archive.

| Link allocation at 1,500 human-covered images | Contrast averaged over allocation | RMSE against all human links |
| --- | ---: | ---: |
| One human endpoint per pair, with a model score on the other endpoint | 1.272 | 0.530 |
| Both human endpoints on randomly sampled blocks | 0.745 | 0.067 |
| Both human endpoints, with a model-assisted adjustment | 0.745 | 0.067 |

The full human contrast was 0.745 and the original image-label contrast was 0.768. The one-link error was mostly a mean displacement of 0.528 [0.249, 0.965], with sampling standard deviation of 0.052 conditional on the recorded gallery. A separate control that supplied the known category at the model endpoint reduced one-link RMSE to 0.020. The choice of link allocation therefore depends on whether the model readout can stand in for the missing human endpoint on the pairs a selector actually chooses.

## Design

Each disjoint block has four images, one bird and one frog on each of two sides. Two possible matchings cover all four endpoints. A trained image classifier selects the matching with greater summed products of its first-crop task scores. The statistic is the selected-minus-alternative contrast in mean cross-endpoint products of calibrated category scores. Random orientation gives contrast zero. The in-gallery upper reference using both observed human sides was 1.821. An external category oracle has maximum 2 by construction. Three small random-feature classifiers with independently fitted logistic heads share the same crop construction. The primary analysis uses width 32 and a frozen seed. Training used the first three official CIFAR-10 training batches. Separate HITs and rater groups from batches four and five supplied calibration and evaluation.

The complete-link strategy samples 375 of 750 blocks and covers all four endpoints in each. The one-link strategy samples a side independently in every block and covers two images in each, giving one human report per matching edge. Both observed relations use the same images, and the model already scores all images. The model-assisted complete-link estimator fits a discovery coefficient for the difference between the model contrast and the human contrast. It uses the known full-gallery model mean to correct estimates from the sampled complete blocks. We compute each strategy's exact randomization bias and variance relative to all observed independent human links. The interval resamples whole held-out blocks and independently resamples calibration images within class. It conditions on the archival rater pool. A human-covered image can aggregate several existing reports.

Blocks have four distinct task assignments and no shared contributing worker within a block. Workers can contribute across blocks. The original class was verified against all 50,000 binary image records. Publication artifacts use aggregates. [Frozen plan](files/evidence/linked-replication-plan.md) · [Full outcomes](files/evidence/linked-replication-run.json)

## Why one endpoint can fail

A synthetic edge law with correlation 1/4 and partner-dependent model scores reproduces all eight probabilities for a single linked human readout under a changed law with correlation 3/8. The model's individual-endpoint channel is identical, and the human readout is independently acquired given the latent edge. Reading both human endpoints gives distinct product moments of 9/64 and 27/128. Lean checks the exact finite tables and the clean control. The general observation is compatible with one-endpoint efficiency under a clean, edge-stable channel. [Exact derivation](files/linked-selection.md) · [Lean and rational checks](files/evidence/linked-exact.txt) · [Prior linked-endpoint result](https://sciscape.io/p/fb1c4075885a48d7cf77797f4a2fe43c9e5f08e0342fa26872e7b35f473b1ac7)

In the public planted controls, holding the law fixed and shifting the model score toward its partner gave a one-link gap of 0.239, close to 0.213 from the designed law change. With both independently measured human endpoints the gaps were zero and 0.226. Deliberately passing the partner dependence into the human reports yielded a sham gap of 0.235. This is an intervention check on known causes. The natural archive results measure an error against the human reference, with multiple possible mechanisms for that error.

## Scope and reproducibility

The earlier 103-block CIFAR-10H cosine-selector holdout passed the planted controls and did not resolve the natural acquisition choice. The larger archive's secondary cosine selector also had an unresolved design error difference, 0.037 [−0.028, 0.175]. The stronger task-score effect survived exploratory checks using holdout slope recalibration, a hard-sign alternate model readout and exclusion of blocks touched by the ten most frequent workers. The crop exposures are separate samples of the same underlying image. The study estimates one category-level relation and supplies no general guarantee for metric geometry or for other pair selectors or worker populations. [First archive evidence](files/evidence/linked-run.json) · [Post-holdout sensitivity](files/evidence/linked-replication-audit.json)

From the result directory run:

```sh
sh files/rerun.sh
```

The command fetches pinned public inputs into a temporary cache when needed, verifies hashes, reruns both archived assays and checks the exact witness. It uses core Lean 4.19.0 and the Python 3.12 standard library. Set `LEAN4_BIN` to the local Lean 4.19.0 binary if it differs from the shared study path.

Original report text and aggregate results select the SCI CC BY 4.0 baseline. Original executable code selects MIT. CIFAR-10 images and source labels remain at their upstream source. CIFAR-10H records are from Peterson et al., CC BY-NC-SA 4.0. CIFAR-10N annotations and HIT metadata are from Wei et al., CC BY-NC 4.0. The package includes neither image files nor per-image judgments, worker identifiers, or task records. [CIFAR-10 source](https://www.cs.toronto.edu/~kriz/cifar.html) · [CIFAR-10H protocol and license](https://github.com/jcpeterson/cifar-10h/tree/389f22d9d300ec71a4c44735d46f550c94b957ab) · [CIFAR-10N protocol](https://arxiv.org/abs/2110.12088) · [Pinned CIFAR-10N license](https://github.com/UCSC-REAL/cifar-10-100n/blob/49df7d8a69e355470c77c1c2f2424916325a394b/LICENSE.md)
