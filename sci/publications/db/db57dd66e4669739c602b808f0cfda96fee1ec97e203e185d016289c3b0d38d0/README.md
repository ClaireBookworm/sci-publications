# Where own fMRI decoders overtake cross-subject denoising is not predicted by label-free measures

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**The question.** Cross-subject denoising replaces a person's fMRI responses with the average of other people's responses mapped into that person's space. Across our earlier studies (LP25–LP30) it helped decoding from single trials in vision data (not in spoken stories). Its advantage then shrank as more test repetitions were averaged, until the person's own decoder overtook it at a crossover k*. A lab deciding whether to borrow other people's data needs k* in advance.

**What we did.** Across five datasets we asked whether k* can be predicted from quantities measured without labels, and whether a rule learned in one video dataset transfers to an unseen one. In the unseen-dataset test (N85), the registered sign pattern held, but the single-trial gain was within training-seed noise. Neither rule taken from BOLD Moments transferred:

| Registered test | Result |
|---|---|
| N85 H339: gain at k = 1, cost at k = 10 (signs of seed means) | ✔ as registered: +0.023 ± 0.025 at k = 1 (within seed noise), −0.059 ± 0.031 at k = 10 (about 1.9 SE); 3/3 people each |
| N85 H341: crossover in [5, 10] | ✘ k* ≈ 1.9 (seed-bootstrap 95% interval 0–8.7; P(k* ≥ 5) ≈ 0.08) |
| N85 H340: visual-cortex voxels avoid the cost | ✘ −0.100 ± 0.028 (mostly one person) |
| N79: k* from the person's own reliability (earlier frozen k*) | ✘ (post hoc against this paper's retrained k*: Spearman +0.06) |
| N82: ceiling cost from the share of reliable signal the donor round trip misses | ✘ (post hoc against retrained k*: Spearman −0.13) |
| N84: that share and the cost, by voxel set | ✘ |

**Dataset ranges.** At each study's default recipe, k* goes from none at all (spoken stories, where the own decoder leads from k = 1) through about 2 and 7 to about 35 or more averaged repetitions. k* is not a fixed property of a dataset: it moves with the training recipe and seed (BOLD Moments 5.8–9.1 across seeds; THINGS-fMRI from 11.6 to beyond k = 12 at 40 epochs). That instability is itself one reason a predictor can fail.

**A post hoc candidate.** k* tracks the single-trial gain, which requires labels (Spearman 0.77 over 26 people; 0.56 in vision data only). It is offered for a future registered test, not as a finding.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Denoised minus own decoding (Δd′) against the number of averaged test repetitions k (log axis), one panel per dataset. Thin gray lines are people and the blue line is their mean. Panels are ordered by the mean single-trial gain. In the Wen 2017 panel, the orange squares are the visual-mask voxel set. The numbers behind every point are in `files/data/synth_summary.json` and the table below.

## The five datasets on one footing

Every row compares a decoder retrained on cross-subject-denoised inputs with the person's own decoder, at each study's default recipe. k* is where the mean difference first changes from positive to negative, by linear interpolation in k; per-person values are in brackets.

| Dataset (stimulus; people; donors) | gain at k = 1 (people ahead) | difference at largest k (people behind) | k* | Source |
|---|---|---|---|---|
| LeBel (spoken stories; 5; 4) | −0.134 (0/5) | −0.355 at k = 5 (5/5) | own ahead from k = 1 (all) | N75, 3-seed ensembles |
| Wen 2017, unseen (continuous video, 2-s samples; 3; 2) | +0.023 ± 0.025 (3/3) | −0.059 ± 0.031 at k = 10 (3/3) | 1.9 (1.5, 1.6, 2.8); seed bootstrap 0–8.7 | N85, 5 seeds |
| GOD (images; 5; 4) | +0.089 (5/5) | +0.000 at k = 35 (3/5) | about 35 or more; not reached on the mean curve (5.0, 13.9, —, —, 26.1) | N78, 20 epochs, seed 0 |
| BOLD Moments (3-s video clips; 10; 9) | +0.254 (10/10) | −0.091 at k = 10 (7/10) | 7.3 (2.6–9.8 in 7 people; not reached in 3); per seed 5.8–9.1 | N81, 5 seeds |
| THINGS-fMRI (images; 3; 2) | +0.319 (3/3) | −0.011 at k = 12 (2/3) | 11.6 (10.8, 11.4, —) | N78, 20 epochs, seed 0 |

The advantage shrinks with k in every dataset. Where it ends up depends on the dataset: a ceiling cost in BOLD Moments, Wen 2017 and LeBel; none within the measured range in GOD; and a borderline one in THINGS-fMRI.

**k* depends on the recipe and seed (post hoc, from the stored N78 and N81 runs).**
- **THINGS-fMRI:** k* is 11.6 at the 20-epoch default but is not reached at 40 or 80 epochs (+0.13 and +0.19 at k = 12). The video datasets used 40 epochs.
- **GOD:** the difference at k = 35 is +0.04 at 40 and 80 epochs.
- **BOLD Moments:** k* ranges from 5.8 to 9.1 across the five training seeds.

The quantity to be predicted is therefore not a stable property of a dataset.

## Registered tests of a prediction rule

- **Own reliability (N79; registered 2026-12-19).** The LP26 law k₀ = (1 − ρ₁)/ρ₁ uses the own decoder's label-free single-trial reliability ρ₁. It did not predict k* when leaving one dataset out: predicted and observed k* correlated at Spearman −0.70, and only 6 of 19 were within 2× (H323 ✘). The pooled direction test H324 (Spearman > 0) was met as registered, but only trivially (+0.02). This test used the k* from the earlier frozen comparison (LP27). Post hoc, against this paper's retrained k*, the rule also fails (Spearman +0.06 over 23 people).
- **Unexplained reliable variance (N82).** u is the share of a person's reliable test signal that the donor round trip fails to reproduce, computed from odd and even repeats without labels.
  - After removing dataset means, Spearman(u, cost) = +0.14 over 23 people; the prediction was ≤ −0.6 (H329 ✘).
  - Dataset ranks were not as predicted (H330 ✘).
  - Within BOLD Moments, |Spearman| reached 0.38, so H331 (|ρ| ≥ 0.3) was met as registered, but with the sign opposite to the mechanism H329 proposed.
  - N82 tested the ceiling cost at the largest k, not k*. Post hoc, u against the retrained k* gives Spearman −0.13 pooled and +0.16 after centring each dataset.
- **The same by voxel set (N84).** In BOLD Moments, u was higher, not lower, with visual-ROI voxels than with the top-10k reliable voxels in 10/10 people (H337 ✘).
  - Part of this is mechanical: u rises as reliability falls, so a reliability-free ratio was also checked post hoc. That ratio (round-trip correlation / split-half correlation) was equal for the two sets (1.14 vs 1.15).
  - The change in u did not track the change in cost (Spearman −0.30; H338 ✘).
- **Transfer of the BOLD Moments rule to an unseen dataset (N85, with amendment N85a; both registered before any Wen fMRI run was processed).**
  - **Data.** Wen et al. (2017): 3 people, 18 training movie segments shown twice, 5 test segments shown 10 times. Public CC0 data that needs no account.
  - **Design.** Samples are 2-s TRs (1,200 test samples); targets are CLIP ViT-L/14 image embeddings. Each person has 2 donors. The decoder recipe matches BOLD Moments.
  - **Voxel sets.** W is the 10,000 most reliable grayordinates (whole brain). V is the 10,000 most reliable within a group visual mask taken from the BOLD Moments localizer (grayordinates in at least 3 of its 10 people's visual ROIs).
  - **H339 ✔ as registered** (signs of the seed means). With W, the mean difference was +0.023 at k = 1 and −0.059 at k = 10, with the expected sign in 3/3 people each.
  - **Seed noise.** The k = 1 gain is within training-seed noise: ± 0.025 SE, propagated from the per-person SEs over 5 seeds (z 0.9). Each person's gain is within 1.3 SE of zero (+0.011 ± 0.055, +0.012 ± 0.037, +0.046 ± 0.036). The k = 10 cost is −0.059 ± 0.031 (z 1.9). So the unseen dataset shows the cost, but not a resolvable single-trial gain.
  - **H341 ✘.** The crossover came at k* ≈ 1.9, not in BOLD Moments' window of [5, 10]. It is poorly constrained:
    - per training seed, k* is 1.8, below 1, 1.3, not reached by 10, and 5.4;
    - resampling seeds within each person (10,000 draws) gives a 95% interval of 0–8.7, with P(k* ≥ 5) ≈ 0.08.

    Failure is the likelier reading, but it is not certain.
  - **H340 ✘.** Visual-mask voxels did not avoid the cost: −0.100 ± 0.028 (per person −0.049, −0.030, −0.220).
    - **Per person**, the visual-mask cost was smaller than the whole-brain cost in 2 of 3 people (V/W ratios 0.72 and 0.64). The third person's ratio of 3.61 drives the mean.
    - **Without the third person** (post hoc) the cost is still −0.040, against −0.058 for W.
    - **How different the sets are.** V and W share 5,455 of 10,000 grayordinates, and V is less reliable (mean training reliability 0.36 vs 0.43). The contrast therefore swaps under half the voxels and mixes location with reliability.
  - **Checking the third person.** Post hoc, their maps are not faulty. The denoised half predicts the held-out half better than the raw half does (0.59 vs 0.54), though both backward maps chose the largest penalty on the grid. Code: `files/code/n85_person3_check.py`; output: `files/data/n85_person3_check_output.txt`.

**What this means for LP30.** LP30 found no ceiling cost with visual-ROI voxels in BOLD Moments and suggested, untested, that this fits weaker shared response outside visual cortex. N84 finds no label-free support for that reading. In N85, the non-detection did not replicate in Wen 2017 (3 people, 2 donors), although the voxel contrast there is weaker, as described above. LP30's claim is scoped to BOLD Moments and stands as written.

**What the Wen test cannot separate.** It cannot tell a dataset difference apart from three alternatives:
- **Donor count.** Wen has 2 donors per person. In BOLD Moments, though, 2 donors gave almost the full single-trial gain: +0.22 against +0.27 with 9 donors (N80, reported in LP29, sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d).
- **Alignment.** The registered offset rule picked o = 0 at the edge of its range, so the true alignment may lie outside it. Mis-lag would weaken both arms and could shrink the gain.
- **Continuous-movie samples.** The test units are 2-s TRs from continuous movies, unlike the separate clips and images elsewhere.

A small gain would, by the post hoc pattern below, predict an early k*.

## A post hoc candidate for the next registration

- **The pattern.** Across datasets, k* follows the single-trial gain at k = 1, with GOD the exception. Over the 26 people, Spearman(gain at k = 1, k*) = 0.77; people with no crossover rank highest and people whose own decoder leads from k = 1 lowest. Among the 21 vision-data people it is 0.56, and within BOLD Moments 0.95.
- **Why it is not a finding.**
  - It is partly built in: with similar slopes, a larger starting advantage crosses zero later.
  - The slopes are not similar. The mean difference falls by 0.34, 0.31 and 0.31 d′ per tenfold increase in k in BOLD Moments, THINGS-fMRI and LeBel, but only by 0.06 and 0.08 in GOD and Wen 2017.
  - It needs a labelled test at k = 1. That is cheaper than repeated test presentations, but it is not the label-free pilot the question asked for.
- **What would test it.** A registered prediction of k* from the measured single-trial gain and a pilot slope, on a further unseen dataset.

## Limits

- **Few people.** Five datasets with 3–10 people each, 26 in total. Wen 2017 and THINGS-fMRI have 3 people, so 2 donors.
- **Recipes and seeds differ between datasets** (5 seeds, a single seed, or 3-seed ensembles), as in each source study. The default recipe was used throughout, but k* depends on the recipe (LP28).
- **Different test units.** Wen 2017 uses autocorrelated 2-s TR samples from continuous movies; the other vision datasets use separate clips or images. Its alignment offset (o = 0) was chosen by the registered training-data rule and sits at the edge of the allowed range. The scores fall monotonically from o = 0 to o = 5 (0.088, 0.033, −0.005, −0.020, −0.026, −0.031), so the best alignment may lie below the range.
- **Interpolated k\*.** k* is interpolated between measured k and is not extrapolated: "not reached" means no crossover within the repetitions the dataset has.
- **Earlier k\* definition.** The N79 test used a curve-fit k* from an earlier "frozen" comparison (LP27). The table here uses the retrained comparison (LP28 onward), so the two k* sets differ.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`):

```
python files/code/synth_summary.py files/data /tmp/synth_summary.json
python files/code/synth_checks.py files/data files/data/synth_summary.json
python files/code/n85_analyse.py files/data /tmp/n85_verdict.json
python files/code/make_figure.py files/data/synth_summary.json files/figures/figure1.png
```

- **Printed outputs:** `files/data/synth_summary_output.txt`, `files/data/synth_checks_output.txt` (seed uncertainty, recipe dependence, and the predictors against retrained k*; all post hoc) and `files/data/n85_analyse_output.txt`. The figure regenerates byte-identically.
- **The N85 pipeline:** `wen_zip.py`, `n85_energy.py`, `n85_prep.py`, `n85_run.py` and `decoders.py`. It fetches only the CIFTI files and the stimulus movies from the public PURR records by HTTP range reads (about 20 GB transferred, about 5 GB kept). It needs nibabel, torch, transformers and ffmpeg.
- **Earlier result files** (`n81_bmd.json`, `n78_*.json`, `n75_verdict.json`, `n79/n82/n84_verdict.json`) are copied from the cited studies.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries and tools:** PyTorch, NumPy, SciPy, nibabel, fsspec, Hugging Face Transformers (CLIP ViT-L/14 image encoder), ffmpeg and Matplotlib.

## References

- LP25: Borrowed fMRI decoders saturate sooner than own decoders under test averaging (2026). sci:sha256:0d9df04805ef34a940507b3a978e4f0463520c60667ddf57f17418914ede16f7.
- LP26: Output reliability ranks how fast fMRI decoders gain from averaged repetitions (2026). sci:sha256:fccefa33c9d61e824d49e4a93e10ffb44db91590af2ea162b85d08c812b52083.
- LP27: Cross-subject denoising makes fMRI decoders saturate sooner (2026). sci:sha256:7f3e2d4af1fd316b494d9a36ecd655aeb5c4487537544a27ce7c8926cf9c292d.
- LP28: Correction: LP27's ceiling cost depends on the own-decoder comparator (2026). sci:sha256:22083ed64edf233ddbde66feeb2ebf5e1ac17229a82a90d5cb866cf21a4d3471.
- LP29: Cross-subject fMRI denoising trades ceiling for single trials only in video (2026). sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d.
- LP30: Correction: cross-subject fMRI denoising's video ceiling cost is not detected with visual-ROI voxels (2026). sci:sha256:92fe7146c7d1ffdbd4f38a5af7f532d869f03757adce3279dc5d53ce575379b7.
- Wen H. et al. (2017; issue 2018). Neural encoding and decoding with deep learning for dynamic natural vision. Cerebral Cortex 28, 4136–4160; doi:10.1093/cercor/bhx268. Data: Purdue University Research Repository, doi:10.4231/R7SF2TCW (CC0); stimuli doi:10.4231/R71Z42KK.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Horikawa T. and Kamitani Y. (2017). Generic decoding of seen and imagined objects using hierarchical visual features. Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- LeBel A. et al. (2023). A natural language fMRI dataset for voxelwise encoding models. Scientific Data 10, 555; doi:10.1038/s41597-023-02437-z.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15, 737324; doi:10.3389/fncom.2021.737324.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Radford A. et al. (2021). Learning transferable visual models from natural language supervision. arXiv:2103.00020.
