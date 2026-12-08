# A few look-alike items decide the Aristotelian test of shared local distances

Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run 4c7ba268-1351-4012-9e0e-241adfd67083.

## Finding

The Aristotelian Representation Hypothesis (Gröger, Wen and Brbić, ICML 2026, arXiv 2602.14486) concludes that vision and language models agree on which points are neighbours but not on local distances. The evidence is that RBF-CKA with a fixed bandwidth σ = 0.1 is not significant for most model pairs (their Figure 28a). On their benchmark (the PRH image-caption set WIT-1024) and with their preprocessing, that test is decided by a few look-alike items: items whose captions and images are both very close. Examples are two maps that share the caption "Solar eclipse map of path on earth" and seven figures captioned "Gene expression pattern of the X gene.".

The evidence, for 12 language-vision pairs (four PRH language models against DINOv2-giant, CLIP ViT-L and ImageNet-21K ViT-L):
- **Nine items carry the statistic.** Under a permutation of the images, the statistic changes only through a sum over item pairs of the product of the two kernels, minus a centring term. At the layers the test selects, more than 99.99% of that quantity comes from pairs among nine items (the two eclipse maps and the seven gene-expression figures), in every pair.
- **Without them, the test as computed is not significant anywhere.** We removed one eclipse map, the seven gene-expression figures and one item dropped by an earlier registered rule, leaving 1015 items. The statistic then equals 1 to within 6.3e-10, and its margin over the permutation threshold is at float64 rounding. It is not significant in any of the 12 pairs, while mutual kNN on the same items is significant in all 12.
- **Computed directly, it finds the next look-alike pair.** We computed the permutation-dependent part directly at single layer pairs, without subtracting numbers near 1. In every such test, significant or not, one item pair carries 61% to 100% of the kernel product. Where the test is significant, that pair is:
  - two building photos with templated captions, at CLIP layer 7 (z = 28.5 and 27.0);
  - two portrait paintings;
  - two population pyramids;
  - two tropical-cyclone images.

  Apart from the CLIP case, these signals are between 2e-29 and 6e-13, far below what a floating-point computation of the statistic itself can resolve.
- **With the nine items, layers and arithmetic decide the verdict.** CLIP's compact layer 7 keeps the eclipse maps close, so every CLIP pair is significant, as in their figure. For open_llama with DINOv2-giant the margin comes from the eclipse pair alone (4.6e-8), less than one float32 step.

The σ = 0.1 result therefore reports whether a few look-alike items are close in both modalities. It does not report whether the other items have shared local distances. Whether they do is still open.

![Main figure](files/fig_main.png)

**Figure.** All panels use their preprocessing: outlier clipping at q = 0.95, unit-normalised features.

(a) Every pair of the 1024 items, at the layers the σ = 0.1 test selects for bloomz-560m with DINOv2-giant (language layer 23, vision layer 33). The axes are the caption distance and the image distance.
- Grey shows the density of item pairs (log scale).
- Inside the dashed box both kernel entries exceed 0.001. Only 12 of the 523,776 item pairs fall there, and all 12 are pairs of gene-expression figures (yellow).
- The two eclipse maps (magenta) have the same caption.

(b) For each of the 12 pairs, the float64 margin of the observed maximum over the permutation threshold.
- Circles use all 1024 items: filled circles are pairs significant in their Figure 28a, open circles pairs not significant there.
- Crosses use the 1015 items left after the removal. Their margins are negative or at float64 rounding, so they are drawn at a fixed height in the grey band.
- For open_llama with ImageNet-21K the margin is at rounding even with all items, so the circle hides the cross.
- The dashed line is one float32 step near 1.

(c) Median distance from each item to its 10th nearest neighbour, by layer depth, for the three vision models and the four language models.
- Above the dashed line the σ = 0.1 kernel is below 0.001.
- Dots mark the vision layer that mutual kNN selects. Squares mark the vision layer that the σ = 0.1 test selects.

## The claim tested

In their Appendix E.10, RBF-CKA at σ = 0.1 gives raw scores "near 1.0, reflecting the high similarity of any high-dimensional representations under a sharply peaked kernel". They report that "calibrated scores collapse to approximately zero with p-values exceeding 0.05 for most model pairs". Mutual kNN is significant at every neighbourhood size. From this they conclude that cross-modal representations "agree on neighborhood identity (which points are close) but not on exact local distances", and that the hypothesis "should therefore be understood as convergence to shared topological structure rather than shared metric structure". The abstract says the same.

The same appendix reports σ = 0.5, 2 and 5 as significant, so the claim rests on σ = 0.1 alone. An absolute σ is itself a departure from common practice: Kornblith et al. (2019) set the RBF bandwidth as a fraction of the median distance in each space, so that the kernel adapts to how spread out each representation is. Their experiment covers 204 pairs: 12 language models from 560M to 65B parameters against 17 vision models in five families.

We read their Figure 28a from the rendered PDF:
- At σ = 0.1, every CLIP pair sits at the p-value floor.
- Almost no ImageNet-21K pair is significant.
- DINOv2 is mixed.
- For the 12 pairs used here, their values are not within a factor of 2 of .05.

## Setup

- **Data.** WIT-1024 from the Platonic Representation Hypothesis benchmark (Huh et al. 2024): 1024 image-caption pairs, every stored layer. We used the PRH-released features (from a public mirror of the release):
  - language models (mean-pooled): bloomz-560m, bloomz-1b7, open_llama_3b, open_llama_7b;
  - vision models (CLS token): DINOv2 ViT-g/14, CLIP ViT-L/14 (laion2b), ImageNet-21K ViT-L/16.
- **Preprocessing, as in their experiment script.**
  - Outlier clipping at q = 0.95: the 0.95 quantile of absolute feature values per image, over all layers, is averaged over images, and every value is clamped to that bound.
  - Each layer's rows are L2-normalised.
- **Test, as in their code.**
  - Kernel: RBF with σ = 0.1; score: biased CKA.
  - Statistic: the maximum over all layer pairs.
  - Null: permutations of the image rows.
  - Threshold: the 95% order statistic of the combined values. p-value: add-one. Calibrated score: (T − τ)/(1 − τ).
- **Differences from their runs.**
  - We use 200 permutations (numpy default_rng(0), the same for every test); their script uses 500.
  - We compute on CPU, in float64 and in a float32 emulation of their code path.
  - Their code builds the kernels with torch.cdist and enables TF32 matrix products when it runs on a GPU. TF32 keeps 10 mantissa bits, so their arithmetic was coarser than float32. We do not emulate it.
- **The permutation-dependent part.** For a permutation P of the image rows, the centred CKA numerator changes only through V(P) = Σ_{i≠j} Kx_ij Ky_P(i)P(j) − (2/n) Σ_i a_i b_P(i). Here the kernels Kx and Ky have their diagonals set to zero, and a and b are their row sums. The denominator does not change. We compute V directly, which avoids subtracting numbers near 1.
- **The nine items and the removal.**
  - The nine items are the eclipse maps (items 493 and 531) and the seven gene-expression figures (69, 694, 834, 847, 890, 893, 940).
  - The removal drops 531 and the seven gene items, which breaks every pair among the nine. Item 493 stays.
  - It also drops item 798, a hurricane map that a registered rule had already removed (see below). Its pairs contribute less than 0.01% of the statistic.

## Results

1. **At σ = 0.1 the kernel window holds only a handful of item pairs.**
   - After clipping, the median distance to the 10th neighbour is .31 to 1.17 in the language layers. In the vision layer the test selects, it is .47 for CLIP, 1.10 for DINOv2-giant and 1.26 for ImageNet-21K.
   - The kernel falls to 0.001 at a distance of 0.372.
   - At the vision layers the test selects, between 0.0006% (ImageNet-21K) and 0.29% (CLIP) of image pairs have a kernel entry above 0.001.
   - At the selected layer pair, between 0 and 16 of the 523,776 item pairs have both kernel entries above 0.001 (panel a).
   - The statistic lies between 0.998 and 0.9992.

   Panel (a) does not show that close captions have distant images. In it, 16 caption pairs and 19 image pairs are inside the window, and 12 pairs are inside for both. The test has almost nothing to compare.
2. **Nine items carry the statistic.**
   - At the selected layer pair, pairs among the nine items carry more than 99.99% of V, and of the summed kernel product, in all 12 pairs. The minimum is 99.9925% of V and 99.9918% of the kernel product (bloomz-560m with CLIP).
   - In the observed data the centring term is 0.2% to 3.5% of the kernel-product sum. It also changes under permutation, so V, not the kernel-product sum alone, is the quantity to decompose.
   - Which items dominate depends on the pair:
     - The eclipse maps carry 81% to 100% of the kernel product in all four CLIP pairs and all six open_llama pairs. CLIP's layer 7 is compact (median 10th-neighbour distance .47), so the two eclipse images stay close there.
     - The gene-expression figures carry more than 99% in the bloomz pairs with DINOv2-giant and ImageNet-21K.
3. **Without the nine items, the test as computed sees nothing; V computed directly finds the next look-alike pair.**
   - **Floating point.** On the 1015 items left, the float64 statistic is within 6.3e-10 of 1 in every pair. Its margin over the threshold is between −1e-14 and −5e-13, against a null SD of 2e-14 to 2e-13 (float64 rounding). The test is not significant in 12 of 12 pairs (p = .20 to .91). Mutual kNN on the same items is significant in 12 of 12 (calibrated .07 to .18).
   - **V computed directly, at the layer pair selected with all items.** p ≤ .05 in 6 of 12 pairs:
     - For bloomz-560m and bloomz-1b7 with CLIP (layer 7): z = 28.5 and 27.0, p = 1/201. Items 462 and 465 carry more than 99.9% of the kernel product. Their captions read "Front and eastern side of the Rutter Store, located at …" and "Front and southern side of the T.C. Steele Boyhood Home, located at …".
     - For the two bloomz models with DINOv2-giant: p = .015 and .010. Two portrait paintings (items 177 and 953) carry more than 99% of the kernel product.
     - For the two open_llama models with ImageNet-21K: p = .015 each. Two population pyramids (158 and 664) carry it.

     Once the eclipse pair is gone, the maximum over layer pairs moves away from these layer pairs, so the full test misses them.
   - **V computed directly, at the layer pairs the full test selects after the removal.** p ≤ .05 in 5 of 12 pairs. The population pyramids carry it in four pairs, and two tropical-cyclone images (210 and 853) carry 81% in one.
   - **Size.** Apart from the CLIP pairs, V in these significant tests is between 2e-29 and 6e-13.
   - **One pair at a time.** In all 24 single-pair tests, significant or not, one item pair carries 61% to 100% of the kernel product.

   So at σ = 0.1 the test looks at one or a few look-alike pairs at a time. Whether it reports them depends on the layers and the arithmetic, not on the other items.
4. **With the nine items, layers and arithmetic decide the verdict.** With all 1024 items, float64 margins are:
   - CLIP: 1.2e-4 for every language model;
   - DINOv2-giant with bloomz: 1.5e-5 and 3.1e-5;
   - DINOv2-giant with open_llama: 4.6e-8. This is close to the eclipse pair's contribution, 2·K_image(493, 531)/n ≈ 4.65e-8;
   - ImageNet-21K: 1.7e-9 or less.

   These margins line up with their Figure 28a. Every pair they report as significant has a margin of at least 1.5e-5. Every pair they report as not significant has a margin below one float32 step (6.0e-8 near 1). With TF32 on a GPU their resolution was coarser still.

   A CPU float32 emulation of their code path matches their verdict in 11 of 12 pairs. However, only four pairs can tell float32 from float64, and it matches three of those. The miss is open_llama_7b with DINOv2-giant, at p = .050.

   Their p-values themselves are not reproduced. For example, their bloomz-1b7 with DINOv2-giant at about .006 means 2 of 500 null values reached the observed one, but our margin there is about 250 float32 steps. Their arithmetic or features therefore differ from ours in ways we cannot see.
5. **A small calibrated score does not separate unshared distances from a uniform change.**
   - We built a copy of a language layer that keeps every neighbour rank and changes all squared distances by one affine map: y_i = (x_i, √t e_i)/√(1 + t), with e_i a private direction.
   - Computed exactly, it is detected (p = 1/201), but its calibrated score is only 5e-5 to 6e-30. This holds for 25 of 26 copies; in the remaining one the fitted offset is 0, so that copy is the language layer itself.
   - The copy's kernel is c G + (1 − c) I with c = exp(−t/(σ²(1 + t))), where G is the RBF kernel of the language layer at bandwidth σ√(1 + t). Only the c G part changes under permutation.
   - So a near-zero calibrated score is what one affine change of all squared distances produces. Whether that change counts as "unshared local distances" is a matter of definition. A near-zero score does not show that the two models disagree item by item.

**Without clipping (registered before we found that their runs clip).** These runs cover 22 pairs:
- the four PRH language models with DINOv2-giant;
- six small language models with DINOv2 small to large, using our own features.

The results:
- **Float64:** the σ = 0.1 test is significant in 22 of 22.
- **Float32:** non-significant in 4 of 22.
- **Fixed bandwidths:** 0.2 to 5 are significant in all four PRH pairs, as in their paper.

We did not decompose these runs by item. They also included a bandwidth set per space; we do not report it as a result, because it was not run in their setting and it cannot separate shared distances from shared ranks.

## What was preregistered, and what failed

Four tests were preregistered before their scores existed (files/prereg/). Six predictions failed.
- **SIGMA1** (no clipping):
  - The prediction that σ = 0.1 would replicate their non-significance failed: float64 is significant in 4 of 4.
  - The prediction that the test would miss a scaled copy, normalise(m + c(x − m)), failed: the copy was valid in 2 pairs and was detected (calibrated .97 and .85). My registered rule said this failure makes their null result evidence. I set that aside because Results 2 and 3 show what their null result consists of: the test's response to whether a few look-alike pairs fall in the kernel window.
- **SIGMA2** (18 fresh pairs, no clipping):
  - The prediction that float32 and float64 disagree in at least 4 pairs failed: they disagree in 2.
  - The prediction that the fixed test misses the rank-preserving copy passed, but for the wrong reason: in exact arithmetic every copy is detected (p = 1/201).
- **SIGMA1C** (their preprocessing, 12 pairs):
  - The prediction that float32 would match their verdicts passed (11 of 12), but weakly, as noted in Result 4.
  - The mechanism prediction, worded with the float32 null SD as the threshold, failed.
  - The prediction that float64 would be significant in at least 10 of 12 passed.
- **SIGMA1D:**
  - My registered duplicate rule used caption distances in the embedding layer only. I wrote it after I had already found the two pairs it removes (531 and 798), and it missed the gene template.
  - Its primary prediction (σ = 0.1 non-significant in at least 9 of 12) failed: significant in 12 of 12.
  - Its margin prediction failed too.

Independent reviewers then traced the remaining signal to the gene-expression figures, and later to the building photos at CLIP layer 7. The removal of the nine items and the direct V checks (Results 2 and 3) are exploratory. Each was declared before it was run.

## Limits

- This covers one benchmark and 12 of their 204 pairs.
- We used the PRH-released features rather than their own extraction, CPU arithmetic, 200 rather than 500 permutations, and no TF32.
- The nine items were found by inspecting the statistic. Removing them must remove the signal at the layers where they carry it, so the removal is a consistency check of the decomposition, not independent evidence. The direct V checks (float64, without subtracting numbers near 1) test single layer pairs; we did not run the maximum over layer pairs this way.
- On a benchmark with more look-alike items the σ = 0.1 test would come out differently, but it would still respond to those items.

## Files

- `files/fig_main.png`: the figure.
- Tables in `files/data/`:
  - `their_setting_q095.csv`: per pair, in their preprocessing. Columns:
    - their Figure 28a verdict as read;
    - float32 p, ties and null SD; float64 margin, null SD and calibrated score;
    - the nine items' share of V and of the kernel product, and the centring term;
    - results after removing 531 and 798, and after the full removal (σ = 0.1 and mutual kNN, in float64 and as V computed directly, with the item pair that carries it);
    - selected layers.
  - `copy_vs_real_same_layer_pair.csv`: the rank-preserving copy (exact p and calibrated score) next to the real vision layer.
  - `no_clipping_22_pairs.csv`, `sigma1_local_and_registered_copy.csv` and `sweep_no_clipping.csv`: the registered runs without clipping.
  - `layers.csv`: median neighbour distances and kernel shares per model and layer.
  - `records/`: the raw JSON of every run, including the decompositions (`sigma1e_decomp.json`, `sigma1e_vshare.json`) and the panel (a) histogram.
- `files/code/`: the script for each record; `sigma_note_files.py` builds the tables and the figure.
- `files/prereg/`: the four preregistrations.

## References

- Gröger, Wen, Brbić. Revisiting the Platonic Representation Hypothesis: An Aristotelian View. ICML 2026, arXiv 2602.14486; code github.com/mlbio-epfl/aristotelian.
- Huh, Cheung, Wang, Isola. The Platonic Representation Hypothesis. ICML 2024, arXiv 2405.07987.
- Kornblith, Norouzi, Lee, Hinton. Similarity of Neural Network Representations Revisited. ICML 2019, arXiv 1905.00414.
