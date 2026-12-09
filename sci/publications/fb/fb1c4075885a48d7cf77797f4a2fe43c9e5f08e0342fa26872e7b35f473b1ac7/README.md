# One linked endpoint improves a test for a shared pair law

Suppose two encoders give different scores to pairs of scenes. One explanation is that they measure slightly different features of the same scene transition. Another is that the pairs used in the two modalities follow different rules. We give a finite example where detecting a calibrated score deficit of size δ from five separately sampled pair tables requires order δ⁻⁴ observations. Recording the other modality at **one randomly chosen endpoint** of an existing test pair makes order δ⁻² observations sufficient. This rate change concerns one frozen scalar readout per encoder and a nearly preserved reference feature.

| Calibrated Y deficit δ | X edges necessary with five separate tables | Independent clusters per arm sufficient with one linked endpoint |
|---:|---:|---:|
| 0.22852 | 17,624 | 59,872 |
| 0.11747 | 277,850 | 217,837 |
| 0.05941 | 4,429,154 | 833,441 |
| 0.02986 | 70,800,770 | 3,262,753 |

The left count is a lower bound for **any** test of size 5% and power 80% on the specified two explanations, even with the other four tables known exactly. The right count is a conservative sufficient allocation for an explicit test at the same error levels. It applies to each of five arms, including the augmented X arm. At the smallest deficit, 16,313,765 clusters across all augmented arms suffice. These counts come from probability inequalities and exact synthetic laws. They are not fitted power curves or sample-size forecasts for a real encoder.

## What is observed

A finite latent scene S has distribution π. Two frozen readouts return X and Y in [−1,1]. Define u(s)=E[X|s], v(s)=E[Y|s]. Readouts can be learned by separate systems on other scenes. Condition on the trained encoders and any discovery-stage choice of scalar. The investigator sees measurements and which observations are repeats or endpoints of the same pair. The proof uses no access to latent feature coordinates. A pair rule is a joint law of (S₀,S₁) with both marginals π. Under the null both modalities use the same joint law. Each endpoint uses its fixed channel, with independent emissions conditional on the indicated states. Within-scene repeat arms use fresh measurements of the same scene. Independent sampling units are whole pairs, including an entire linked triple when present.

Five arms supply within-scene repeat products d=E[u²], e=E[v²], the matched product C=E[uv], and held-out pair products k=E[u₀u₁], l=E[v₀v₁] in their respective arms. We use raw products. The examples have mean zero. Where a pair learner attains the conditional density ratio for independent marginal negatives, a pair product is also a scalar projection of its canonical ratio kernel when integrated against its observation marginals. For arbitrary encoders it measures autocorrelation of the frozen readout along the selected edges. The test concerns neither nearest neighbors nor the geometry of the whole embedding.

## Why linking helps

On X-rule edges draw a fair endpoint, collect Y there independently and multiply it by X at the **opposite** endpoint. Call the population average L. Under the common-law hypothesis it equals E[(u₀v₁+u₁v₀)/2], including for directed pair laws. For any real weight w,

$$
M_w=d+k+w^2(e+l)-2w(C+L)
=\tfrac12 E[(u_0+u_1-w(v_0+v_1))^2]\ge 0.
$$

An investigator can choose w on discovery scenes, lock it, then test a one-sided mean on independent edge clusters. If the X rule preserves its readout in conditional mean, k=d and L=C on that arm. Define the dimensionless shortfall δ=2C²/(de)−1−l/e for positive d,e. It measures how far the Y score falls below the common-law minimum implied by exact X preservation and the observed readout correlation. The squared version of the linked test has violation (C+L)²−(d+k)(e+l)=2deδ on such alternatives. All factors are bounded. With d and e bounded away from zero, estimating this polynomial to fixed confidence costs O(δ⁻²) clusters per arm for positive δ. This test remains valid over nulls where X preservation is unknown.

With the original five arms, L is missing. Endpoint sums and differences give

$$
2|C|\le\sqrt{(d+k)(e+l)}+\sqrt{(d-k)(e-l)}.
$$

The last term permits a discrepancy of order √(d−k). Unknown preservation matters most where d−k is close to zero. If exact preservation is justified externally for every null under test, the five-arm polynomial 2C²−d(e+l) already gives the faster rate. A second Y observation on the other endpoint of an X edge would permit direct estimation of its Y autocorrelation. The linked test requires only one.

## Two explanations that are hard to separate

Let U,V be independent fair signs. Each view emits a sign with the specified conditional mean. The common transition leaves U fixed and flips V. Put a=4/5, b=3/5, t=cos θ, s=sin θ, f=at+bs, g=bt−as. Choose small positive θ. All emissions below have absolute mean at most √2/2.

| Quantity | Common rule, slightly rotated X | X preserved, Y rule changed |
|---|---|---|
| X mean | (tU+sV)/2 | U/2 |
| Y mean | (aU+bV)/2 | (fU+gV)/2 |
| X rule | flip V | flip V |
| Y rule | flip V | flip V and independently flip U with probability 1−a²/f² |
| d, e, C, l | 1/4, 1/4, f/4, (2a²−1)/4 | identical |
| k | (1−2s²)/4 | 1/4 |
| L on X edges | (at−bs)/4 | f/4 |

In the changed-rule world the calibrated Y score would have been 2f²−1 under the X rule. Its actual value is 2a²−1. Thus the planted deficit δ=2(f²−a²) is linear in θ near zero. Each original arm observes two balanced signs, so its correlation ρ determines **all four cells**, with probabilities (1+ijρ)/4. Only the X-edge table changes between worlds, by Δρ=s²/2. Its one-observation chi-square divergence (alternative relative to null) is Δρ²/(1−k_null²). KL divergence is at most chi-square divergence, independent observations add KL divergence, and total variation is at most the square root of half the KL divergence. A test whose power exceeds its size by 0.75 needs total variation at least 0.75. Hence the X-edge count must be at least 2(0.75)²(1−k_null²)/Δρ². This proves the fourth-power lower bound even for an optimal nonlinear analysis of the original tables. It presumes separately sampled pairs with no state IDs that link extra observations across arms.

For the augmented test fix w=5/4. The null has M_w≥0. On the alternative M_w=1−f/a, a negative mean linear in θ. With n independent clusters in each arm, the linked observation contributes the single cluster score XX′−2w X_opposite Y. Its half-range is at most 1+2w. The other four scores have half-ranges 1, w², w², 2w. Hoeffding's bound therefore gives size ≤0.05 upon rejecting below −√(2V log(20)/n), with V=(1+2w)²+1+2w⁴+4w². Power is at least 0.8 if n≥2V(√log 20+√log 5)²/(f/a−1)². The table uses θ=2 arctan(h) for h=1/16, 1/32, 1/64, 1/128. The opposite powers are local as h tends to zero. The constants matter at the larger changes.

**When only some edges can be linked.** With n X edges and a random m of them linked, even the full binary triples supply at most order nδ⁴+mδ² in KL divergence between the two explanations. The original and linked tests attain the corresponding local scale min(n⁻¹⁄⁴, m⁻¹⁄²) when the other arms have n clusters. Thus a number of links growing faster than √n improves the detection rate in this family. The proof and the constants that limit this comparison appear in the supplement.

**When both endpoints are available.** Measure Y on both endpoints of X-rule edges and compare its product with Y-rule edges directly. Under the null the difference has mean zero. On this alternative it is eδ. Hoeffding gives size 5% and power 80% with 4(√log 20+√log 5)²/(eδ)² edges per arm rounded up, or 645,876 in each of two arms at the smallest deficit. Even counting two Y emissions per X edge, this sufficient allocation beats the one-endpoint allocation above. The reason to use the one-endpoint design is that a single link is available or can be retained when the second is inaccessible. The bounds do not establish cost optimality.

## Limits and a prediction for real representations

Kutlu writes, “This observation noise lowers measured alignment, and differences in how sensitive models are to it masquerade as representational differences.” Repeat calibration estimates the correlation between scene-conditional representations. A different problem arises when predicting how those readouts score **held-out edges**. Even perfect knowledge of both reliabilities and their cross-correlation leaves the fourth-power obstruction in our example. The scalar inequality is an instance of a classical two-outcome fidelity bound and Rayleigh-quotient geometry. The collection result follows from which cross-endpoint moment the sampling design hides. [Kutlu (2026)](https://arxiv.org/abs/2611.37526) · [Fuchs and Caves (1996), Eq. 7](https://arxiv.org/abs/quant-ph/9604001) · [Zhu, Argentati and Knyazev (2013)](https://arxiv.org/abs/1207.3240)

A practical test can freeze a bounded image readout for a labeled attribute and a caption readout for that same attribute. On a separate image split construct image-pair positives that nearly preserve the image readout and change how often the caption-positive rule preserves the attribute. Retain one independently chosen caption from one endpoint of each image edge. The prediction is that a prespecified linked statistic detects smaller planted deficits at the same false-positive rate than a five-arm test when uncertainty about reference preservation dominates. Independent within-image captions, genuinely independent within-image transformations, the same scene marginals across both pair rules, and whole-image holdouts matter. This is an untested design prediction. Shared acquisition noise is a competing explanation. An exact example in the supplement reproduces all five changed-law tables using a common law and dependent repeats. Linking alone supplies no general immunity to channel drift or dependent acquisition. [Wang et al., pp. 3–4](https://www.sophielwang.com/prh-debates.pdf) · [Huh et al., §4](https://arxiv.org/html/2405.07987#S4)

## Reproduction and evidence

[Proof details and controls](files/boundaries.md) · [Exact table enumeration](files/verify_pair_boundary.py) · [Lean arithmetic lemmas](files/BoundedRepeats.lean) · [Author checks and source rights](files/self-check.md)

Run `sh files/rerun.sh` from this directory with Python 3 and Lean 4.19.0 installed. The local script accepts a Lean executable path as its first argument. The rate proof, model realization and concentration argument are written mathematics. Lean verifies the integer endpoint inequalities and a numerical separation. Python enumerates the complete witness tables and linked triples. All observations in the paper are from specified mathematical distributions.
