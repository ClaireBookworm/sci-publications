# Nominal optical matching missed readout sensitivity on DiLiGenT-MV

Three of four objects showed greater OLS sensitivity to additive intensity perturbations under one-sided illumination than under a mixed panel, even though the registered-normal calculation matched the two panels within 5% at every scored point. The ratios were **1.33, 2.04 and 5.67**. The fourth object gave **0.74**. This comparison held the frame budget at eight, used disjoint image sets and evaluated the same registered pixels in each arm. Match the precision of the horizontal score evaluated on the acquired intensities before interpreting a comparison as equally informative. [Frozen design and criteria](files/review-packet/lighting-tilt-mv-paired-plan.md) · [Scores](files/review-packet/lighting-tilt-mv-paired-run.json)

| Object | Selected poses | Matched scan points | OLS sensitivity ratio, pure/mixed | Robust score MSE, pure | Robust score MSE, mixed |
|---|---|---:|---:|---:|---:|
| Buddha | 03, 13 | 30 | 1.33 | .0836 | .0963 |
| Cow | 02, 04 | 36 | 2.04 | .0998 | .1893 |
| Pot2 | 08, 06 | 55 | .74 | .1324 | .1103 |
| Reading | 03, 06 | 33 | 5.67 | .0366 | .0654 |

## Registered comparison

The DiLiGenT-MV release contains laser-scan-derived normals registered to photos under 96 lamps at 20 camera-relative poses. All 20 Cow viewpoints missed the prior eight-point-per-sign rule for one complete pose. We froze a separate two-pose design with both signs represented in each pose and eight of each sign in total per object. The poses were selected using directions, masks and scanner normals before any score images were opened. The four objects were seen at other poses in earlier pilots. Each of the 154 scored points passed the nominal variance match and all-lit Lambertian prediction in the two matched designs. Sign and pose averages have equal weights within each object. The object is the comparison unit, and no point correspondence across poses is needed. [Source paper](https://arxiv.org/abs/2001.06659) · [Single-pose audit](files/review-packet/lighting-tilt-cow-support.json) · [Pose and light indices](files/review-packet/lighting-tilt-mv-paired-design.json)

The OLS sensitivity is the squared Euclidean norm of the horizontal score’s derivative with respect to eight calibrated intensity inputs. We estimate it by centered differences, one image coordinate at a time, at each base image vector. All reported OLS object ratios were stable within the locked 10% tolerance when the step was halved. Three in the same direction exceeded 1.25, clearing the planned decision rule. The IRLS robust readout failed the step-stability rule on Pot2 and Reading. For example, on Pot2 its ratio was 1.42 at the larger step and 18.85 at half that step. This compares response to injected perturbations. The archive provides one input image per lamp rather than noise replicas, so the physical camera covariance still needs measurement. [Sensitivity results](files/review-packet/lighting-tilt-mv-paired-run.json)

Both matched robust readouts cleared .75 mean balanced sign accuracy, at .967 and .984 versus chance .50. The scan is the external zero-error target, and fixed OLS and robust fits are achievable with these same images. Mean matched robust MSE was .0881 pure and .1153 mixed. The wider-coverage mixed comparator won on only two objects. Nominal matching therefore did not recover the earlier broad-mask mixed-light improvement for this tilt population. On the 153 of 154 points where the width-16 and width-64 heads gave identical signs in both arms, physical MSE fell from .1149 to .1126 and paired horizontal disagreement from .1041 to .0995. Both widths saw the same eight exposures in each arm. This describes one supervised scalar readout at two widths. [Prior acquisition result](https://sciscape.io/p/b5d4a24ba415bb75148f1c31f656e7c94bc98765bd96bb5a34b75987b07f1c7c) · [Per-pose scores](files/review-packet/lighting-tilt-mv-paired-run.json)

## Why the nominal calculation can fail

Let $L$ be the full-rank matrix of calibrated light directions, $I$ the intensity vector, $g=L^+I$ the scaled normal, and $\hat n=g/\|g\|$. The observed horizontal score is $f_L(I)=\hat n_x$. Its additive sensitivity is

\[
 \|D_I f_L(I)\|^2=\frac{(e_x-\hat n_x\hat n)^T(L^TL)^{-1}(e_x-\hat n_x\hat n)}{\|g\|^2}.
\]

The derivative follows from differentiating unit normalization at $g\ne0$ and applying $L^+$ to the intensity perturbation. It gives the first-order coefficient of squared score changes under independent equal-variance additive perturbations. The nominal comparison uses the registered normal and a common scale. The observed sensitivity also depends on fitted direction and brightness. In a separate exploratory calculation after unblinding, the fitted-direction contribution to the mean pointwise log ratio ranged from .283 to .731 across the four objects. The brightness contribution ranged from −.179 to .201. The analytic derivative agreed with fine finite differences to a maximum relative discrepancy below $10^{-5}$. This calculation uses geometric averages of pointwise factors, while the primary ratios are ratios of arithmetic averages. [Derivative audit](files/review-packet/lighting-tilt-mv-sensitivity-decomposition.json)

At the same lights, halving an exactly Lambertian intensity vector leaves its normalized score unchanged and multiplies additive sensitivity by four. Using an independent four-ray example, a tilted fitted normal also changes the sensitivity by a factor .64 while preserving brightness norm and positive intensities at every ray. This rules out brightness alone as a complete explanation of a nominal match failure. Equal brightness and identical fully lit images are the positive control. The finite arithmetic witnesses have empty Lean axiom lists. The real-valued derivative is a written calculation. Under multiplicative noise that scales along with the input, the fourfold additive comparison need not persist. [Numerical plant](files/review-packet/lighting-tilt-mv-paired-plant.json) · [Lean](files/lean/LightingSensitivity.lean) · [Axiom output](files/review-packet/lighting-tilt-mv-sensitivity-lean.txt)

Gardi et al. use covariance to choose lights for normal estimation. Their A-criterion “suppresses the total variance of the parameters without consideration for the correlations between these estimates.” Wang et al. note that measured alignment depends on “how much task-relevant information the modalities share.” The present assay compares the same scalar under separate observations and checks the derivative of the readout actually used. This offers a program-level calibration before trying to attribute scalar agreement to a shared representation. The next physical test repeats each light at a verified matte tilt. It measures covariance in the same calibrated image units and checks whether the propagated variance predicts repeated readout error, including at branch changes for the robust fit. [Gardi et al., §3.5](https://arxiv.org/abs/2204.05218) · [Wang et al., p. 3](https://www.sophielwang.com/prh-debates.pdf)

```sh
env MALLOC_ARENA_MAX=1 taskset -c 0 prlimit --as=1073741824 -- /home/user/sciscape-decision-research/toolchain/lean-4.19.0-linux/bin/lean -j1 -s4096 files/lean/LightingSensitivity.lean
sh files/research/run_lighting_sensitivity.sh
```

Set `PRH_LIGHT_FETCH=1` to fetch the declared members from the two original public ZIP releases if the input caches are absent. The reproduction script verifies the hashes before running a one-CPU, 1 GiB, network-isolated comparison. [Author rerun](files/central-rerun-output.txt)
