# Borrowed fMRI decoders saturate sooner than own decoders under test averaging

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** A new person can decode their brain activity with their own decoder, or with decoders trained on other people and applied through a label-free map. We varied how many test repetitions are averaged (k) and fitted each decoder's curve with d′ = A·√(k/(k + k₀)).
- **Earlier saturation.** In three fMRI datasets (stories, videos, images), the borrowed decoder's saturation constant k₀ is smaller than the person's own: its gains level off after fewer repetitions, although it keeps rising. "Borrowed" means a single mapped donor in BOLD Moments and GOD, and a 3-donor crowd in LeBel.
  - So averaging moves the comparison toward the own decoder in every person tested: 5/5 (LeBel, re-tested from LP24 with matched ensembles), 10/10 and 5/5 (pre-registered in each dataset).
- **Controls.** We registered predictions that these would change k₀. Most of them failed (table below), so we read them as controls:
  - within a 2× change, bigger maps lift the borrowed curve without delaying its saturation;
  - more own data raises the own curve without changing its k₀;
  - voxels with a lower shared share do not steepen it.
  - **Shrinkage is a partial explanation.** Passing the own decoder's input through a ridge self-map at the donors' penalty closes about half of the log-k₀ gap (median 46%), but little of the 0.28 d′ single-trial gap (0.03 on average; 0.25 remains).
- **Extrapolation.** In the dataset with 35 repetitions, curves fitted on k ≤ 10 predict every decoder's score at k = 35 within 0.075 d′.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Mean d′ against the number of averaged test repetitions (log axis).
- **(a)** LeBel stories, 5 new listeners, language target, contrastive MLPs. The own decoder (3.1 h, 3 seeds) is compared with a crowd of 3 donors (11 h, seed 0) through maps fitted on 5 stories (solid) or 10 stories (dashed).
- **(b)** BOLD Moments, 10 people, video-caption target. Own decoder; the mean single mapped donor with maps on 500 videos (solid) or 250 (dashed); the 9-donor crowd.
- **(c)** Generic Object Decoding, 5 people, zero-shot category target. Own decoder, mean single mapped donor and 4-donor crowd. The dotted lines are fits on k ≤ 10 only, extended to k = 35 (shaded).
- **(d)** k₀ per person: own decoder (x) against borrowed (y). LeBel uses the crowd (its pipeline has no single-donor curve); BOLD Moments and GOD use the single donor. The line marks equality.

## Setting

| | LeBel (ds003020) | BOLD Moments (ds005165) | GOD (ds001246) |
|---|---|---|---|
| Stimuli, target | stories; Qwen2.5-7B L14 word features | 3-s videos; text-caption embedding | images; CLIP ViT-L/14 text embedding of the WordNet category name (50 unseen categories, zero-shot) |
| People | 5 recipients (UTS04–08) + 3 donors (UTS01–03) | 10, each recipient and donor | 5, each recipient and donor |
| Own decoder | 3.1 h of own stories, 3 seeds | half A of 1,000 training videos, seed 0 | half A of 1,200 training images, seed 0 |
| Donor decoders | 11 h, seed 0 | half A, seed 0 | half A, seed 0 |
| Maps (recipient → donor, full ridge) | 5 free stories (61 min) | half B (500 videos) | half B (600 images) |
| Repeated test | *wheretheressmoke*, 5 single hearings | 102 videos × 10 | 50 images × 35 |
| k | 1–5, all subsets | 1, 2, 5, 10 | 1, 2, 3, 5, 7, 10, 15, 20, 35 |

- **Decoders.** Contrastive MLPs throughout (the main text); LeBel also has linear contrastive decoders (reported below).
- **Score.** Centred retrieval among the test items, d′ = √2·Φ⁻¹(score). Maps are affine, so each repeat is mapped once and the mapped repeats are averaged.
- **Pipelines.** LeBel and BOLD Moments use the pipelines of our earlier studies (LP24, LP20).
- **GOD preparation (new).**
  - SPM-preprocessed runs from OpenNeuro.
  - Voxels: the union of the dataset's visual-cortex ROI masks. The masks were checked against a shifted control: split-half reliability 0.24–0.39 inside against 0.05–0.12 outside.
  - Samples: 9-s blocks shifted by 3 s; one-back repeats dropped.
  - No ImageNet images are used.
- **Single trials.** Single-repeat data come from the datasets' own files: LeBel `individual_repeats` and BOLD Moments single-trial betas. In each, the mean of the repeats equals the stored test average (checked; r = 1.0).
- **"Borrowed"** means one mapped donor network, which is matched in size to the own decoder. The crowd averages several donors and is reported alongside.

### Pre-registration (`files/prereg/`, each with its sha256 and `date -u` stamp)

| Registration | Time (2026-12-19, UTC) | Hypotheses | Result |
|---|---|---|---|
| N56 (LeBel, matched ensembles) | 06:17:47 | H256 slope (crowd − own) negative ≥ 4/5; H257 matched crowd ahead on single-presentation stories ≥ 4/5 | ✔ 5/5 (re-test of LP24's slope); ✘ 2/5 (2/5, 2/5, 4/5 by seed) |
| N57 (BOLD Moments) | 06:55:22 | H258 single donor − own slope over log k negative ≥ 8/10; H259 borrowed k₀ < own k₀/2 ≥ 8/10 | ✔ 10/10; ✔ 10/10 |
| N57a (amendment, before any output) | 08:43:53 | H260 dataset contrast (shallower slope *and* k₀ ratio above LeBel's); H261 500- vs 250-video maps raise borrowed d′ at k = 10 ≥ 8/10; H262 and raise k₀ ≥ 7/10 | ✘ (slope ✔, ratio 0.158 vs 0.17 ✘); ✔ 10/10; ✘ 0/10 |
| N58 (LeBel map size, voxel groups) | 08:55:38 | H263 slope steeper in low-shared voxels ≥ 4/5; H264 10-story maps raise crowd at k = 5 ≥ 4/5; H265 crowd k₀ not larger ≥ 4/5 | ✘ 0/5; ✔ 4/5; ✘ 2/5 |
| N59 (LeBel donor depth) | 09:10:07 | H266 own k₀ smaller at 11 h than 3 h, 3/3; H267 11 h own k₀ > 1.66, 3/3 | ✘ 2/3; ✔ 3/3 |
| N60 (BOLD Moments self-map) | 10:44:39 | H268 self-mapped own k₀ < own/2 ≥ 8/10; H269 self-mapped own ≥ single donor at k = 1 ≥ 8/10 | ✘ 0/10; ✘ 0/10 |
| N61 (GOD) | 11:25:28 | H272 slope negative ≥ 4/5; H273 borrowed k₀ < own/2 ≥ 4/5; H274 k ≤ 10 fits predict k = 35 within 0.10 ≥ 8/10; H275 sign of own − crowd at 35 ≥ 4/5; H276 own k₀ within ×1.5 of Spearman-Brown ≥ 4/5 | ✔ 5/5; ✘ 2/5; ✔ 10/10; ✔ 4/5; ✘ 0/5 |
| N62 (reliability law) | 11:05:36 | H270 Spearman-Brown k₀ ranks fitted own k₀, ρ ≥ 0.7 across 18 people; H271 within BOLD Moments ρ ≥ 0.6 | ✘ 0.14; ✔ 0.745 |

- **Seen before each registration.**
  - LP24 had shown the LeBel slope.
  - N62 was registered after the fitted k₀ values were known, but before any reliability was computed.
  - N61 was registered after only the GOD mask check.
- **Post hoc.** Everything not in the table: the crowd comparisons in BOLD Moments and GOD, bootstrap intervals, and rank correlations in GOD.

## Results

### The repeat curve in three datasets

| Mean over people | k = 1 | largest k | borrowed − own slope over log k (95% over people) | negative | k₀ own / borrowed (median) |
|---|---|---|---|---|---|
| LeBel, own / crowd (3 donors) | 0.699 / 0.656 | k = 5: 1.205 / 0.827 | −0.208 (−0.257 to −0.159) | 5/5 | 4.45 / 0.77 |
| BOLD Moments, own / single donor | 0.666 / 0.948 | k = 10: 1.439 / 1.428 | −0.128 (−0.160 to −0.097) | 10/10 | 6.95 / 1.57 |
| GOD, own / single donor | 0.589 / 0.628 | k = 35: 1.254 / 1.109 | −0.059 (−0.081 to −0.038) | 5/5 | 4.40 / 2.85 |

- **Saturation.** The borrowed k₀ is smaller than the own k₀ in every person (Figure 1d). The ratio is 0.15–0.41 in BOLD Moments and 0.46–0.77 in GOD.
  - The registered "less than half" (H273) held in only 2/5 GOD people.
  - So the ratio differs between datasets, while its direction does not.
- **Who wins, single trials.** At one repetition, the matched single donor leads clearly in BOLD Moments (+0.28, 10/10 ahead) and is level in GOD (+0.04, 3/5; −0.010 to +0.088).
  - The crowds lead in both (post hoc): BOLD Moments +0.65 (10/10), GOD +0.20 (5/5).
- **Who wins, averages.** At the largest k:
  - BOLD Moments: own and single donor are level (−0.01, 5/10). The 9-donor crowd narrows its lead but stays ahead (+0.65 at k = 1, +0.41 at k = 10; 10/10).
  - GOD: own leads the single donor (−0.15; donor ahead 1/5), and own and crowd are level (−0.005; crowd ahead 2/5).
- **LeBel.** Crowd and own are level at one hearing (−0.04) and own leads at five. Linear contrastive decoders show the same, more weakly: slope −0.102 (−0.115 to −0.090), 5/5; k₀ own 4.77, crowd 2.69.
- **Extrapolation (GOD).** Fits on k ≤ 10 predict d′ at k = 35 within 0.075 for all 15 curves (mean error 0.022), and the sign of own − crowd at k = 35 in 4/5 people.

### What does not explain the early saturation

- **Map size.** Bigger maps lift the borrowed curve by about the same amount at every k; they do not delay it.
  - BOLD Moments, 500- vs 250-video maps: +0.097 at k = 1 and +0.087 at k = 10 (10/10); asymptote A +0.073; k₀ *falls* by 0.35.
  - LeBel, 10- vs 5-story maps: crowd +0.08 at k = 5 (4/5); slope −0.204 vs −0.208; crowd k₀ 0.75 vs 0.77 (median).
    - The registered H265 ("k₀ not larger in ≥ 4/5") failed, 2/5.
    - k₀ changed by ≤ 0.11 except in one listener (1.25 → 0.79).
  - Within a 2× change in map size, map error therefore costs level rather than saturation. The test has little power to detect a k₀ change.
- **Map shrinkage (self-map).** In BOLD Moments, the own decoder was fed its own responses after a recipient → recipient ridge map on half B.
  - With the cross-validated penalty, the curve is unchanged: k₀ 6.22 against 6.95.
  - With the donors' (much larger) penalty, median k₀ falls to 3.46, still 2.2× the borrowed 1.57. It falls because the top of the curve drops (k = 10: 1.28 against 1.44).
    - This meets the registered H268 criterion (below half of own) in 6/10 people.
    - It closes a median 46% (22–66%) of the log-k₀ gap between own and borrowed.
    - Shrinkage is therefore a partial explanation of the earlier saturation.
  - The single-trial score closes little of the 0.28 d′ single-trial gap (0.03 on average; 0.25 remains: −0.278 to −0.225).
- **Depth.** For the LeBel donors' own decoders on their own 10 hearings, going from 3 h to 11 h raises A (1.59→2.55, 1.49→2.04, 2.17→2.64) but not k₀ (3.88→4.07, 2.33→2.17, 1.90→1.62).
- **Shared share of the voxels.** In LeBel, own and crowd were restricted to the 5,000 union voxels with the highest or lowest shared score (R² onto the donors' shared components over the map stories).
  - Low-shared voxels give a *shallower* MLP slope (−0.159 against −0.222; 0/5 steeper).
  - Relative to the own level, the two are equal.

### The own decoder's k₀ tracks the person's reliability

- **The law.** Spearman-Brown predicts k₀ = (1 − ρ₁)/ρ₁ from ρ₁, the single-repeat reliability (per-voxel correlation between two repeats, averaged over voxels). It uses no decoder and no free parameter.
- **Within datasets, the rank holds:**
  - BOLD Moments: Spearman 0.745, n = 10, registered.
  - LeBel: 0.76, n = 8 (5 recipients with 5 hearings and 3 donors with 10), not registered.
  - GOD: 0.90, n = 5, post hoc.
- **The scale holds only in BOLD Moments:** median predicted/fitted 1.01, against 3.6 in LeBel and 5.5 in GOD.
  - The BOLD Moments vertices were chosen by reliability; the LeBel and GOD voxel sets were not.
  - Pooled across datasets, the registered rank test fails (0.14).

## What this means

- **Repetition averaging is not neutral.** Averaging favours the own decoder because the borrowed route saturates sooner, in story, video and image data. So single-presentation use and repeat-averaged benchmarks can rank them differently: here, the BOLD Moments single donor and the GOD crowd. A large enough crowd (BOLD Moments, 9 donors) can stay ahead throughout.
- **Report the curve, not a point.** The two parameters A and k₀ are enough to predict the 35-repetition score from 10 repetitions here, so they also tell where, if anywhere, an own decoder's curve crosses a borrowed one.
- **Level and saturation behave differently.** In these data, how much a person has been scanned and how big the map is (within 2×) move the level. The saturation of a person's own decoder follows that person's measurement reliability by rank (registered in BOLD Moments; post hoc and small in LeBel and GOD), in absolute terms only where voxels were selected for reliability. Map shrinkage accounts for part of the borrowed decoder's earlier saturation.

## Prior work

- **Our earlier results.**
  - LP24: the LeBel repeat curve (registered there; here it is re-scored with matched 3-against-3 ensembles and over log k).
  - LP20: the BOLD Moments transfer pipeline.
  - This paper adds BOLD Moments single trials, GOD, the four controls, the extrapolation test and the reliability law.
- **Borrowed decoders win at small own data on single trials.**
  - Tang & Huth (2025): LeBel participants, cross-participant converters, single-trial evaluation.
  - Thual et al. (2023): aligned references beat own decoders at small data; test repetitions help.
  - Aggarwal et al. (2024): across-subject ensembles.
  - What is new here is that the advantage shrinks or reverses with averaging, at a rate set by k₀.
- **Averaging repetitions and diminishing returns.**
  - Banville et al. (2025) report diminishing returns, for subject-specific models.
  - The curve's form is the trial-averaged noise ceiling used for the Natural Scenes Dataset (Allen et al. 2022: NC_n = ncsnr²/(ncsnr² + 1/n), i.e. k₀ = 1/ncsnr²), and it follows from Spearman-Brown.
  - What we did not find in prior work is its use to predict a decoder's k₀, or a comparison of k₀ between own and borrowed decoders.
- **Cross-subject denoising.** Ravishankar, Toneva & Wehbe (2021) denoise single-trial MEG through cross-subject mapping. Our self-map control tests the shrinkage part of that explanation.
- **Borrowed decoders and drift.** A NeurIPS 2026 study reports that decoders pooled from other mice degrade more slowly over weeks than a mouse's own, which overfits individual quirks. That is the same contrast on the drift axis.
- **Searches.** In searches for repetition averaging × own versus borrowed decoders (arXiv, bioRxiv, NeurIPS/ICLR 2026, GitHub) we found no paper that varies test averaging while comparing borrowed and own decoders.

## Limits

- **The borrowed route uses more of the recipient's data.** In BOLD Moments and GOD, the maps use the recipient's half-B items, which the own decoder never saw. Its single-trial lead may partly reflect this; the self-map shows that shrinkage alone does not produce it. In LeBel, the map stories are also not in the own training set.
- **k₀ is fitted from few points.** There are 4 k-values in BOLD Moments and 5 hearings in LeBel. Only GOD (35 repetitions) pins k₀ down, and there the borrowed/own ratio (about 0.5) was larger than registered.
- **Small samples.** 5 people in LeBel and GOD; 3 LeBel donors; one repeated story in LeBel.
- **Repetition order and familiarity.** First hearings decode best in LeBel (LP24); array order is taken as presentation order in BOLD Moments.
- **Decoders.** Mostly contrastive MLPs at one seed (LeBel: 3 own seeds; linear decoders only in LeBel). GOD's target is a category-name text embedding, scored 50-way and zero-shot.
- **Mechanism, partly open.** Ridge-map shrinkage at the donors' penalty accounts for about half of the log-k₀ gap in BOLD Moments, though little of the 0.28 d′ single-trial gap (0.03 on average; 0.25 remains).
- **The reliability law** holds by rank. Its scale depends on the voxel set, and the cross-dataset rank test failed.

## Reproduce

From this folder (`pip install numpy scipy matplotlib`):

```
python files/code/summary_stats.py files/results          # every number above
python files/code/make_figure.py files/results files/figures/figure1.png
python files/code/n57_analyse.py files/results/n57/n57_bmd_repeats.json /tmp/v500.json
python files/code/n57_analyse.py files/results/n57/n57_bmd_repeats_map250.json /tmp/v250.json
python files/code/n57a_analyse.py /tmp/v500.json /tmp/v250.json files/results/n57/n57_bmd_repeats.json files/results/n57/n57_bmd_repeats_map250.json /tmp/n57a.json
python files/code/n58_analyse.py files/results/n58/n58_run.json files/results/n56/n56_matched.json /tmp/n58.json
python files/code/n59_analyse.py files/results/n59/n59_run.json /tmp/n59.json
python files/code/n60_analyse.py files/results/n60/n60_selfmap.json files/results/n57/n57_verdict.json /tmp/n60.json
python files/code/n56_analyse.py files/results/n56/n56_matched.json /tmp/n56.json
```

- **Printed outputs** are in `files/results/**/*_output.txt`.
- **Scripts that need the data:**
  - the LeBel run scripts `n54_run.py` and `n56_matched.py`;
  - `n61_analyse.py` (the H276 reliability) and `n62_reliability.py`;
  - the run scripts `n57_bmd_repeats.py`, `n58_run.py`, `n59_run.py`, `n60_bmd_selfmap.py` and `n61_run.py`;
  - the preparation scripts `n50_prep.py`, `n54_extract.py`, `n59_extract.py`, `n61_god_prep.py` and `n61_targets.py`.
- **Data.** All read public OpenNeuro data (ds003020, ds005165, ds001246) and our processed arrays, which are not shipped.
- **Untrusted files.** Pickled single-trial files are read with a numpy-only restricted unpickler (`safe_pickle.py`); saved decoders are loaded with `safe_decoder_load.py`.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, h5py, NLTK (WordNet 3.0), Hugging Face Transformers (CLIP ViT-L/14 text encoder) and Matplotlib.

## References

- Averaging test hearings tips borrowed-versus-own fMRI decoding toward the listener's own decoder (2026). sci:sha256:ccf3fd04708e28b57819a0e51d0619e47c9f56ff690c0cdb8e4a352d1c4ed8ec.
- Whose fMRI decoder you borrow matters less than mapping it (2026). sci:sha256:3a8e676a03d8020dee2b745fdcae0a1db6163d15a56c2f08bfafdcefd1fe368f.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Aggarwal H., Al-Shikhley L., Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Ravishankar S., Toneva M., Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience; doi:10.3389/fncom.2021.737324.
- Cortical decoders trained on other individuals age slower than your own (2026). NeurIPS 2026; https://neurips.cc/virtual/2026/157337.
- LeBel A. et al. (2023). A natural language fMRI dataset for voxelwise encoding models. Scientific Data 10, 555; doi:10.1038/s41597-023-02437-z.
- Lahner B. et al. (2024). Modeling short visual events through the BOLD Moments video fMRI dataset and metadata. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Horikawa T., Kamitani Y. (2017). Generic decoding of seen and imagined objects using hierarchical visual features. Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Allen E. J. et al. (2022). A massive 7T fMRI dataset to bridge cognitive neuroscience and artificial intelligence. Nature Neuroscience 25, 116–126; doi:10.1038/s41593-021-00962-x.
- Radford A. et al. (2021). Learning transferable visual models from natural language supervision. arXiv:2103.00020.
