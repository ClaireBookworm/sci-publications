# Disjoint green detector sites suppress shared-reference covariance

On six held LRID scenes, two readers using the same green detector sites gained **2.805 and 2.713 discovery detail-variance units** of residual covariance from reusing a dark frame, at widths 16 and 64 respectively. With the two physically disjoint green sites in each Bayer cell, the effects fell to **.0379 and .0431**. This removed more than 98% of the shared-reference effect while retaining a remainder above the frozen .02 threshold. A forecast based on earlier dark bursts predicted the small positive remainder before the held dark frames were decoded. [Held results](files/review-packet/lrid-phase-result.json) · [Sealed forecast](files/review-packet/lrid-phase-prediction.json)

| Detector layout and reader | Held shared minus distinct | First-burst projection | Pixel-diagonal forecast |
|---|---:|---:|---:|
| Same green site, width 16 | 2.805 | 2.619 | 2.641 |
| Same green site, width 64 | 2.713 | 2.509 | 2.537 |
| Disjoint green sites, width 16 | .0379 | .0287 | 0 |
| Disjoint green sites, width 64 | .0431 | .0283 | 0 |

The full projection predicted the sign of each material learned effect and passed the frozen tolerance on the same-to-disjoint change. The diagonal forecast also passed the large-change tolerance and estimated each same-site effect slightly more closely. Its structural zero missed the residual crossing the .02 threshold. The distinction matters when measurement provenance is good enough to remove most of a confound and the remaining calibration error is the quantity being priced.

## Held experiment

Each reader sees a single illuminated frame at ISO 6400, 8 ms and digital gain two. The two exposures are the first and last of the same scene burst. Readers see 3×3 patches on one native green Bayer phase. Arm A always uses phase G1. Arm B uses G1 or G2 and has a separate fit for each phase. The task is the two-site horizontal difference of the mean of both green phases of the release's aligned clean reference. The scoring unit is the variance of centered discovery detail, not a fraction of optical error in raw camera units. All calibration comparisons condition on camera state, scene and target sign. Dark and light files match camera model, sensor layout and capture settings. The release provides no verified device serial or contemporaneous dark captures for each scene.

Discovery scenes 010/012/014 were kept apart from held scenes 022/027/035/054/055/058 on two later dates. Geometry checks returned zero estimated integer green-grid shift for all scored crops except A in scene 027, which had a one-site horizontal shift. The analysis preserves the specified detector coordinates. Fixed scene misregistration can change the base readout errors. The paired reassignment at these same coordinates isolates the calibration contribution conditional on the recorded inputs. Each state uses eight dark frames from its first burst for the projection and eight from its second burst for the held assignment. The stored forecast was hashed before those held dark files were fetched; the package rerun mounts only first-burst inputs for prediction. The source LRID revision is pinned and the release is CC BY-NC 4.0. [Frozen protocol](files/review-packet/lrid-phase-plan.md) · [Prediction lock](files/review-packet/lrid-phase-prediction-freeze.txt) · [Source release](https://huggingface.co/datasets/hansen97/LRID)

On 7,329 full held anchors, same-site learned gains over independent pairing were 2.454 and 2.374. The shared assignments attained the largest feasible one-to-one gain at those margins. Disjoint-site gains over independent pairing were .0331 and .0377. The central 95% permutation ranges were [−.0403,.0376] and [−.0316,.0308], with 24 and 4 of 512 random pairings at least as large as the observed shared assignment, respectively. The disjoint-site result is conditional on this camera's reference pools, and width 16's gain lies inside its central range. [Conditional chance and attainable references](files/review-packet/lrid-phase-result.json)

The full target was difficult, with .565–.576 balanced accuracy for the learned heads against .50 chance. Exact width decision matching retained 1,258 anchors per layout, with the actual matched sets allowed to differ. Both widths have .6577 accuracy on the same-site subset and .6560 on the disjoint-site subset. Width 64 lowers marginal MSE in both. Its residual covariance is lower in the same-site subset, with width-16-minus-64 contrasts +.257 shared and +.265 disjoint. It is higher in the disjoint-site subset, with contrasts −.038 shared and −.014 disjoint. The common-across-layout matched subset failed the twenty-per-scene/sign criterion, so these signs compare within the named subsets only. [Accuracy-matched comparisons](files/review-packet/lrid-phase-result.json)

## Why physical separation need not imply calibration independence

For a dark field perturbation $D_i$, let $J_A$ and $J_B$ map detector coordinates to the small-signal error responses of the two fixed heads. Let $H$ center the response across the fixed target cell of size $n$. For uniform reference choices from the same finite bank of $K$ fields, same-reference minus distinct-reference covariance is $K/(K-1)$ times the average inner product of the responses centered across reference choices. At first order this is

$$
\frac{K}{(K-1)n}\operatorname{tr}(H J_A\Sigma J_B^\top H),
$$

where $\Sigma$ is the dark-bank covariance across detector sites. The finite pairing identity holds exactly for fixed nonlinear score arrays. The projection is its linearization when dark perturbations are small. Disjoint support makes the displayed term zero when the cross-site covariance block vanishes. It does not justify setting that block to zero from geometry alone.

For an exact boundary, let two dark values have the same marginals supported on −1, 0 and +1. In one sixteen-record law each detector takes independent values with masses 1/4, 1/2, 1/4. In the other, the values share a random magnitude, either zero or one, with independent signs when nonzero. Both laws have zero linear cross-covariance and identical site marginals. The covariance of their squared responses is respectively 0 and 1/4. For readers of different observation supports, this separates zero covariance from independence when the readout is nonlinear. Lean verifies the same marginals, zero linear cross-moments, and the squared response difference without axioms. The repeat-contrast formula and first-order projection are written arguments. [Lean](files/lean/LridPhaseCovariance.lean) · [Axioms](files/review-packet/lrid-phase-lean.txt) · [Finite assignment plant](files/review-packet/lrid-phase-plant.json)

    env MALLOC_ARENA_MAX=1 taskset -c 0 prlimit --as=1073741824 -- /home/user/sciscape-decision-research/toolchain/lean-4.19.0-linux/bin/lean -j1 -s4096 files/lean/LridPhaseCovariance.lean

Feng et al. separate “frame-wise, band-wise, and pixel-wise” dark noise components in their raw sensor model. In a separately locked diagnostic, replacing the held fields with their frame, row and column mean components together gave cross-site learned effects −.000150 and +.0000002. Keeping their spatial remainder gave .0394 and .0435. This rules out those broad mean components as the explanation in the tested replay and leaves finer inter-site structure. It is a decomposition of measured fields, with possible interactions through the learned readouts. Wang et al.'s distinctions between observing the same information and recovering a shared geometry help locate this claim: the paired statistic is residual covariance in a scalar detail task. [Feng et al.](https://arxiv.org/abs/2310.09126) · [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [Component replay](files/review-packet/lrid-phase-components.json)

The earlier intervention displaced one arm's dark correction on fixed sensor observations. Here the illuminated inputs and calibration fields both use physically distinct green detector sites in the cross-site condition. A benchmark curator can retain a small dark calibration burst and check the cross-site projection before treating disjoint detectors as independent. The remaining test is to transfer this detector-response audit across cameras or remounted optical views with independently tracked registration. [Prior native result, sci:sha256:fc7f2982aed3b2a848a1c63dfabc95f9185c0ba1a18737c710d46bd83155f84c](https://sciscape.io/p/fc7f2982aed3b2a848a1c63dfabc95f9185c0ba1a18737c710d46bd83155f84c)

    sh files/research/run_lrid_phase.sh

The offline reproduction verifies all 59 green-plane patches and the separation between forecast and held data. The source members and patch arrays remain in the dataset cache. [Rerun log](files/review-packet/lrid-phase-rerun.txt)

[Input staging and rerun](files/stage-inputs.md)
