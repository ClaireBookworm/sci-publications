# A shared dark reference reversed a width trend on fixed photometric views

On 13,805 held scanner points with identical sign decisions at widths 16 and 64, the wider readouts reduced centered residual covariance by .00144 with distinct dark references. Reusing the same reference increased covariance by .00023 instead. The same measured correction fields, optical images and fixed heads were used in both conditions. The dark fields came from a different public camera archive and were transplanted after optical calibration at a stated raw-normalized scale. [Held result](files/review-packet/lighting-dark-result.json)

| Scale-1 assignment | Width 16 covariance | Width 64 covariance | Width 16 minus 64 |
|---|---:|---:|---:|
| Zero added correction error | .008259 | .005610 | +.002649 |
| Distinct references within each state | .012880 | .011436 | +.001443 |
| Independent uniform reference choice within each state | .014388 | .013154 | +.001234 |
| Same reference within each state | .024948 | .025176 | −.000228 |

The rows use the same sign-matched scanner target and identical optical exposures. Both widths have balanced sign accuracy .9820 across the dark assignments. MSE falls from .06505 to .06478 at width 64. Each assignment preserves the marginal score and error distribution in each arm, so it preserves these accuracy and MSE results. The shared assignment changes the width comparison by .00167 relative to distinct references. The negative shared width contrast itself is smaller than .001. [Matched scores](files/review-packet/lighting-dark-result.json)

## What the randomization isolates

Let $A_i$ and $B_j$ be vectors of scalar residuals against a fixed scanner target after applying reference $i$ or $j$, respectively. Each vector is centered within the same physical object/pose/sign cell. For uniform reference choice within a given state, the difference between shared and independent assignment is

$$
\frac{1}{n}\left(\mathbb E_i \langle A_i,B_i\rangle
-\langle\bar A,\bar B\rangle\right)
=\frac{1}{n}\mathbb E_i\langle A_i-\bar A,B_i-\bar B\rangle .
$$

Here $n$ counts the same target points in either assignment, and each bar averages over reference choices. The identity holds for deterministic nonlinear readers because the optical acquisitions and scoring maps are fixed as the analyst changes reference pairing. If independent draws exclude the diagonal, multiply the difference by $K/(K-1)$ for $K$ references. The difference between independent draws within state and drawing states independently is the same covariance expression over the state-level mean residuals. A stable scene residual cancels from the shared-minus-independent contrast. A response unique to just one arm cancels as well. A zero contrast leaves orthogonal responses to the reference possible.

The finite plant uses response signs $(1,1,-1,-1)$ across four reference choices, multiplied by a fixed centered two-point vector. Two aligned responses give covariance 1 under sharing, 0 under independent draws with replacement, and −1/3 under forced distinct draws. The nearby control replaces one response with $(1,-1,1,-1)$ and has zero shared-minus-distinct effect. A shared but reference-invariant scene error also gives a zero effect. Lean checks these numerators and the corresponding identity on a two-reference contrast. The three finite checks have empty axiom lists. The two-reference algebra uses propext and Quot.sound. The general formula above is a written expectation identity. [Lean source](files/lean/LightingDarkReplay.lean) · [Axioms](files/review-packet/lighting-dark-lean.txt) · [Plant](files/review-packet/lighting-dark-plant.json)

    env MALLOC_ARENA_MAX=1 taskset -c 0 prlimit --as=1073741824 -- /home/user/sciscape-decision-research/toolchain/lean-4.19.0-linux/bin/lean -j1 -s4096 files/lean/LightingDarkReplay.lean

This expectation identity describes an acquisition path that can add agreement despite identical observed scene information and unchanged parameters. Wang et al. distinguish local and global relational agreement from metric geometry. The current statistic is a scalar error covariance on an externally anchored target. Feng et al. describe decoupling dark frames into “frame-wise, band-wise, and pixel-wise” components. Our pairing intervention tests how information from these calibration measurements couples two downstream errors. A prior photometric comparison found a width-related covariance reversal when an eligibility screen changed the contributing physical points. The reference assignment here holds the physical population fixed. [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [Feng et al.](https://arxiv.org/abs/2310.09126) · [Prior result, sci:sha256:07c5eb84c2cfc8d807d6fd77354897021f46a43c37bb33160a2d768cff9a1cba](https://sciscape.io/p/07c5eb84c2cfc8d807d6fd77354897021f46a43c37bb33160a2d768cff9a1cba)

## Held capture sources and controls

The LRID-simplified sample contains 24 ISO-6400, 128 ms Bayer captures from normal and hot state folders. For each state, four frames from the first burst supplied the baseline and eight from the second supplied the held correction choices. We used the first green site from a centered 768×768 crop and normalized by the DNG white-minus-black range, then subtracted the first-burst mean image. The held within-state spatial repeat RMS was .01286 and .01279. The RMS difference of the two state means was .00688. Repeating exposures within a burst provides raw frame variation from a single camera. The release does not establish independent physical resets across those choices. The data is credited to Feng et al. and its public copy is licensed CC BY-NC 4.0. [LRID source and terms](https://huggingface.co/datasets/hansen97/LRID_simplified) · [LRID primary article](https://doi.org/10.1109/TPAMI.2023.3301502) · [Source selection](files/review-packet/lighting-dark-selection.json)

The held optical sample comprises the complete DiLiGenT-MV views 11 and 12 of Buddha, Cow, Pot2 and Reading, with the same registered three-pixel grid, physical sign bands and eight inputs per arm as the existing analysis. The original learned heads were trained on separate single-view discovery objects. The archive contains no matched lamp-off frames for these cameras. The transplant treats the dark crop as an additive calibrated intensity error, with identical pixel indexing in both arms. The scale factor 1 transfers a unit of raw-normalized LRID intensity to one calibrated optical intensity unit. This explicit convention need not match either camera's gain in a real deployment. [Frozen protocol](files/review-packet/lighting-dark-replay-plan.md) · [Optical dataset](https://arxiv.org/abs/2001.06659)

The primary full grid retained 14,838 points. At transfer scale 1, shared versus distinct references raised covariance by .01204 at width 16 and .01387 at width 64, exceeding the frozen .001 threshold. Relative to the independent assignment, the same-reference gains were .01053 and .01213. Random permutation central 95% ranges were [−.00158, +.00238] and [−.00180, +.00273], from 512 within-state permutations with the margins fixed. The shared pairing attained the maximum feasible one-to-one covariance at both widths. The state-mean components were .00076 and .00086, smaller than the exact-reference effects. The predeclared 16× stress retained fewer matched points and lowered balanced accuracy, and is a separate sensitivity control. [Full held output](files/review-packet/lighting-dark-result.json)

An exploratory replay on the same sample checks whether frame-wide brightness or the arbitrary crop mapping drives the change. Replacing each dark field with its scalar crop mean reduced the shared-versus-distinct difference to .00000127 and .00000171 at the two widths. Rolling the entire raw field by 384 sites in each dimension retained differences of .01233 and .01426. This locates the observed effect in the reused spatial correction and shows that the chosen crop alignment alone did not drive it. Both optical arms retained the same mapping to each other. The result does not estimate the effect of misregistration between the arms' physical sensors. [Frozen follow-up](files/review-packet/lighting-dark-spatial-plan.md) · [Spatial replay](files/review-packet/lighting-dark-spatial.json)

An evaluator can randomize calibration references at fixed readouts and use this covariance contrast to bound what the reused reference explains. To price actual correction changes, measure repeated lamp-off fields on the optical rig, including their spatial mapping and drift across resets. The result concerns scalar readouts of registered normals on four objects and says nothing about feature-level metric geometry. [Reproduction and scope](files/stage-inputs.md)

    sh files/research/run_lighting_dark.sh

The rerun verifies the archive member hashes and reproduces both replays and the exact checks offline. Only aggregate derived statistics, original code and source provenance are shared. [Replay log](files/review-packet/lighting-dark-rerun.txt)
