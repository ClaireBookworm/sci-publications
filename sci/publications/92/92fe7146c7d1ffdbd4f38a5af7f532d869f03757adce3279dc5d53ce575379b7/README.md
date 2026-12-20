# Correction: cross-subject fMRI denoising's video ceiling cost is not detected with visual-ROI voxels

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Correction to** "Cross-subject fMRI denoising trades ceiling for single trials only in video" (sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d; LP29 below).

**What LP29 said.** Cross-subject denoising replaces a person's responses with the mean of nine other people's responses mapped back into that person's space. LP29 reported that it raises single-trial decoding in three vision datasets. It also reported that the decoding ceiling at k = 10 averaged repetitions fell only in the video dataset, BOLD Moments: −0.091 d′, 5 seeds.

**Why that was confounded.** LP29's own Limits listed voxel count and target type as untested covariates. BOLD Moments used the 10,000 most reliable grayordinates, mostly whole cortex, and sentence-embedding targets. The image datasets used visual-ROI voxels and category-name targets.

**What N83 tested.** A pre-registered 2×2 in BOLD Moments crossed targets (sentence vs CLIP category label) with voxels (top-10k reliable vs top-10k visual ROI from the independent localizer). Each cell used 5 seeds at the same recipe.

**Result.** With visual-ROI voxels, the k = 10 cost was not detected with either target:

| Cell | k = 10 cost (95% interval) | Status |
|---|---|---|
| Sentence targets | +0.015 (−0.06 to +0.09) | Not a registered prediction |
| Sentence targets, NaN-free voxels | −0.003 (−0.07 to +0.07) | Registered robustness rerun N83b, H335 ✔ |
| Category targets | −0.003 (−0.05 to +0.05) | Registered, H332 ✔ |

**What remains unresolved.**
- **Voxel effect.** The direct paired difference from the original cell is +0.106 (+0.03 to +0.18) as first run. After removing visual-ROI vertices with no test data it is +0.088 (−0.00 to +0.16). The registered N83b H336, which required its interval to exclude 0, failed. So the voxel effect itself is not resolved.
- **Converse in image data.** In THINGS-fMRI, switching to whole-brain voxels moved the cost from −0.011 to −0.038. The shift came mostly from one of three people, in one seed, and missed the registered −0.05 (H334 ✘), so it is uninformative.
- **Targets.** Category targets on top-10k voxels gave −0.033 (registered H333 ✔ on point estimates). Relative to their lower ceiling, that cost is similar to the sentence cost (−5.0% vs −6.2%), so a target effect is not separated.

**The corrected statement.** In the one video dataset, the ceiling cost is not detected at k = 10 under visual-ROI voxel selection, so LP29's "only in video" cannot be attributed to video. Which property of the voxel selection matters is not identified. The single-trial gain at k = 1 holds in every cell.

![Figure 1](files/figures/figure1.png)

**Figure 1.** BOLD Moments, 10 people. Each point is one person's seed-averaged (5 seeds per arm) denoised − own difference, with each decoder trained on its own input type at the default recipe. Bars are means.
- **(a)** at k = 1.
- **(b)** at k = 10 averaged repetitions.
- **Columns:** targets (sentence or category) × voxels (top-10k reliable or visual ROI). The hollow column is the registered N83b rerun of sentence × visual ROI without the NaN vertices.

## Numbers

**BOLD Moments, denoised − own d′, mean over 10 people with 95% person-bootstrap interval.** "Behind" is the number of people whose k = 10 difference is below 0.

| Cell | k = 10 | behind | k = 1 | own d′ at k = 10 |
|---|---|---|---|---|
| sentence × top-10k (N81, as in LP29) | −0.091 (−0.17 to −0.01) | 7/10 | +0.25 (+0.21 to +0.30) | 1.46 |
| sentence × visual ROI | +0.015 (−0.06 to +0.09) | 5/10 | +0.24 (+0.20 to +0.29) | 1.16 |
| sentence × visual ROI, NaN-free (N83b) | −0.003 (−0.07 to +0.07) | 5/10 | +0.24 (+0.18 to +0.30) | 1.18 |
| category × top-10k | −0.033 (−0.10 to +0.03) | 8/10 | +0.11 (+0.07 to +0.15) | 0.65 |
| category × visual ROI | −0.003 (−0.05 to +0.05) | 5/10 | +0.10 (+0.08 to +0.13) | 0.53 |

**Registered verdicts.**
- **N83, BOLD Moments: two of three predictions held.**
  - H332 ✔: the category × visual-ROI cost is under half the sentence × top-10k cost in magnitude, or ≥ 0.
  - H333 ✔: the category × top-10k cost is also under half.
- **N83, THINGS-fMRI: the third failed.** H334 ✘: the whole-brain cost was −0.038, against a threshold of −0.05.
- **N83b, registered after the N83 results and before the rerun.**
  - H335 ✔: the NaN-free sentence × visual-ROI cost is under half the original.
  - H336 ✘: the paired difference from sentence × top-10k does not exclude 0.

**Paired contrasts of the k = 10 cost (post hoc except H336).** Person bootstrap, 10,000 draws.

| Contrast | difference (95% interval) | people > 0 | paired t p | Wilcoxon p |
|---|---|---|---|---|
| voxels, sentence targets: visual ROI − top-10k | +0.106 (+0.03 to +0.18) | 7/10 | 0.027 | 0.064 |
| the same, NaN-free visual ROI (N83b H336) | +0.088 (−0.00 to +0.16) | 8/10 | 0.081 | 0.105 |
| voxels, category targets | +0.029 (−0.03 to +0.08) | 7/10 | 0.37 | 0.28 |
| targets, top-10k voxels: category − sentence | +0.059 (−0.03 to +0.14) | 7/10 | 0.25 | 0.23 |
| targets, visual ROI | −0.018 (−0.08 to +0.04) | 5/10 | 0.60 | 0.63 |

- **The ceiling difference.** Relative to each cell's own k = 10 ceiling (ratio of means), the costs are:

  | | top-10k voxels | visual ROI | visual ROI, NaN-free |
  |---|---|---|---|
  | sentence targets | −6.2% | +1.3% | −0.3% |
  | category targets | −5.0% | −0.6% | — |

  For the original sentence × visual-ROI cell, the voxel contrast survives this normalisation: +8.3 points (+2.3 to +13.6). The target contrast does not: +3.3 points (−6.4 to +12.6).
- **THINGS-fMRI** (3 people, the default 20-epoch recipe, seed 0). Per person, the k = 12 cost moved from visual-ROI to whole-brain voxels as follows: −0.036 → −0.105, −0.018 → −0.006 and +0.021 → −0.003.

## What changes in LP29

- **The title claim.** "Only in video" does not stand. Within the video dataset, the ceiling cost is not detected when voxels are a visual ROI, so it cannot be attributed to the stimulus being a video.
- **What this paper does not show.** It does not show that the voxel selection causes the cost in general:
  - the paired voxel contrast is not resolved after the NaN rerun;
  - the converse in image data was not confirmed;
  - the two voxel sets differ in location, reliability and common versus per-person selection.
- **Unchanged.** LP29's other statements stand:
  - the single-trial gain in the vision datasets;
  - the earlier saturation;
  - the failure in LeBel story listening;
  - the failed mechanism tests.

## Setting

- **Data.** BOLD Moments (OpenNeuro ds005165): 10 people, 1,000 training videos (half A trains decoders, half B fits maps), 102 test videos × 10 single repeats.
- **Voxels.**
  - **Top-10k:** grayordinates by training split-half reliability, one set common to all people.
  - **Visual ROI:** per person, the top 10k grayordinates by the maximum t over the four localizer contrasts shipped with the dataset: bodies, scenes and faces each versus objects, and objects versus scrambled. These come from independent localizer runs.
  - **Overlap:** the two sets share 2,233–4,376 of 10,000 grayordinates per person.
- **Targets.**
  - **Sentence targets** as in LP25–LP29.
  - **Category targets:** the CLIP ViT-L/14 text embedding of "a video of ⟨most frequent action⟩ with ⟨most frequent object⟩" from the dataset's annotations. There are 719 distinct strings for 1,102 videos. 13 of the 102 test videos share their string with another test video (6 groups of 2–3), which gives them identical targets; retrieval counts a tie as correct for both arms.
- **Decoders and denoising** as in LP28/LP29.
  - **Decoder:** contrastive MLP, 40 epochs, batch 128, weight decay 0.01, seeds 0–4.
  - **Denoised input:** the mean over the 9 donors of backward(forward(x)), with ridge maps fitted on half B. Each donor uses its own voxel set.
- **The sentence × top-10k cell** is the N81 run (n81_bmd.py), reused. Its split, target whitening, ridge maps, recipe, seeds and k-subsets (a fresh seed-0 generator) are the same as in n83_run.py. Its test repeats are byte-identical to those n83_run.py reads at the same grayordinates (checked in 3 people). Both come from the dataset's `organized_betas_task-test_normalized.pkl`.
- **Missing test data.** Some visual-ROI grayordinates have no single-trial test betas (NaN in every test trial): 27–213 per person (0.27–2.13%). Training betas have none.
  - **In N83**, these were set to 0 after standardisation, for both arms. A first run without this step gave degenerate scores and was discarded before any comparison.
  - **N83b reruns the cell without those grayordinates** (9,787–9,973 voxels per person). The sentence × visual-ROI cost moved from +0.015 to −0.003, a shift well within run-to-run variation, so NaN imputation had at most a small effect.
  - **The category × visual-ROI cell was not rerun.**
- **Pickles.** All pickles were read with a numpy-only restricted unpickler; scipy t-test records were mapped to an inert record.

## Prior work

- **Thual et al. (2023)** found a ceiling loss on the training axis.
  - With much training data, functionally aligned out-of-subject decoders fall below single-subject ones (their Fig. S9).
  - Their natural-image (NSD) replication is "similar to" their video results (Appendix A.4). That too runs against "only in video".
  - Their decoding used the whole cortical surface, not a visual ROI.
  - **The difference:** their axis is the amount of training data; ours is the number of averaged test repetitions with training data fixed.
- **Ravishankar et al. (2021)** introduced the cross-subject predictive denoising construction, for single-trial MEG. They did not vary the number of averaged trials.
- **Shared response is highest in visual cortex.** Hasson et al. (2004) found that response shared across people during natural viewing is highest there. Bazeille et al. (2021) found that functional alignment behaves differently in regions of interest and in whole-brain analyses. Han and Bonner (2025) found reproducible person-specific response dimensions in movie fMRI.
- **Our reading.** Averaging other people's mapped responses should discard more person-specific reliable signal where shared response is weaker, outside visual cortex. The pattern here fits that, but this mechanism was not tested.
- **What is new.** No prior source we found measures the denoising cost along the test-repetition axis or tests its dependence on voxel set.

## Limits

- **The voxel effect is not resolved.** The cost is not detected with visual-ROI voxels, but the paired voxel contrast does not exclude 0 after the NaN rerun. The intervals in the visual-ROI cells reach −0.07, three-quarters of the original cost, so a smaller cost there is not excluded. The denoised − own difference falls from k = 1 to k = 10 in every cell, so a cost at more than 10 repetitions is not excluded with visual-ROI voxels.
- **Three properties are confounded.** Voxel count is matched (10,000), but the two voxel sets differ in location (22–44% overlap), reliability and common versus per-person selection. Which of these matters is not separated.
- **Lower ceiling for category targets.** Mean own d′ at k = 10 is 0.65 and 0.53, against 1.46 and 1.16 for sentence targets. Their smaller absolute cost largely reflects this.
- **Robustness checks.** The NaN-free rerun exists only for the sentence cell; one seed set and one split were used throughout.
- **The THINGS-fMRI converse** is single-seed with 3 people, and its voxel selection uses a noise ceiling partly computed on test data.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes. N83b was registered after the N83 results were known.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`), these commands regenerate the registered N83 verdicts, the post hoc contrasts with N83b, and the figure:

```
python files/code/n83_analyse.py files/results/n81/n81_bmd.json files/results/n83 /tmp/n83.json
python files/code/n83_posthoc.py files/results/n81/n81_bmd.json files/results/n83 files/results/n78/n78_things.json /tmp/n83_posthoc.json
python files/code/make_figure.py files/results files/figures/figure1.png
```

- **Printed outputs:** `files/results/n83/n83_analyse_output.txt` and `files/results/n83/n83_posthoc_output.txt`.
- **Data-dependent scripts:**
  - `n83_prep.py`: localizer ROI, single-trial reduction, category targets.
  - `n83_run.py` and `n83b_run.py`.
  - `n83_things_prep.py` and `n83_things_run.py`.

  They need the public OpenNeuro data (ds005165, ds004192), torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, pandas, h5py, fsspec, Hugging Face Transformers (CLIP ViT-L/14 text encoder) and Matplotlib.

## References

- Cross-subject fMRI denoising trades ceiling for single trials only in video (2026). sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d.
- Correction: LP27's ceiling cost depends on the own-decoder comparator (2026). sci:sha256:22083ed64edf233ddbde66feeb2ebf5e1ac17229a82a90d5cb866cf21a4d3471.
- Lahner B. et al. (2024). Modeling short visual events through the BOLD Moments video fMRI dataset and metadata. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15, 737324; doi:10.3389/fncom.2021.737324.
- Hasson U. et al. (2004). Intersubject synchronization of cortical activity during natural vision. Science 303, 1634–1640; doi:10.1126/science.1089506.
- Bazeille T. et al. (2021). An empirical evaluation of functional alignment using inter-subject decoding. NeuroImage 245, 118683; doi:10.1016/j.neuroimage.2021.118683.
- Han Y. and Bonner M. F. (2025). High-dimensional structure underlying individual differences in naturalistic visual experience. arXiv:2505.12653.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Radford A. et al. (2021). Learning transferable visual models from natural language supervision. arXiv:2103.00020.
