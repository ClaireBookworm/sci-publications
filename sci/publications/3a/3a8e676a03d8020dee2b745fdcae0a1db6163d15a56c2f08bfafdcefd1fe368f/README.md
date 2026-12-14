# Whose fMRI decoder you borrow matters less than mapping it

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** One person's fMRI decoder (the donor) can stand in for another person's own decoder. We asked what sets the share of the person's own decoding it recovers, using stored scores from two datasets and two pre-registered tests.
- **Mapping matters more than the donor (CNeuroMod, 4 people).** Mapping (none, or a label-free map fitted on 20 to 180 minutes) explains 43% of the variance in that share (0.39 for map use alone), and training depth 19%. The donor explains 0.9%.
  - This holds with centred scoring and for the share as a ratio. On the donor's own d′, depth leads (25% against 20%), and the donor still explains 0.3%.
  - Once a map is used, its length matters little (6% among mapped cells).
- **Donor differences are small and hard to rank.**
  - In CNeuroMod, the four donors rank in the same order in all three test films. Picking a donor on two films gains +0.024 of own d′ on the third.
  - In BOLD Moments (10 people), donor rankings from half the test videos (51) barely repeat on the other half (mean Spearman 0.18; recipients 0.21). A donor picked on one half gains +0.030 on the other, against +0.092 when picked and scored on the same half.
- **Pre-registration.** The CNeuroMod predictions held (N42). The BOLD Moments predictions failed (N43); one failed narrowly (+0.030 against a registered bar of > 0.03).

![Figure 1](files/figures/figure1.png)

**Figure 1.** CNeuroMod. Unique share of variance (drop-one ΔR² from an additive model with a depth × map interaction) of one donor's d′ ÷ the person's mean own-seed d′. Each cell is one film × recipient × donor × depth × map × target. (a) 1,728 cells: maps none, 20, 80 or 180 min; depths 3 h, 48 h and the full recipe; centred scoring. (b) 1,416–1,440 cells: maps none or 20 min; five depths; centred scoring (corrected), old centring and raw cosine. Shares depend on which levels are included (see Results). Four people, who serve as each other's donors, so cells are not independent.

![Figure 2](files/figures/figure2.png)

**Figure 2.** BOLD Moments, 10 people. (a) Spearman correlation between donor effects on two halves of the 102 test videos (51 each), for 20 random halvings; the registered bar was 0.5. (b) For each recipient, the donor picked on half 1 (using only the other recipients) minus the average donor, scored on half 2. Values are shares of the recipient's own d′, averaged over the 20 halvings.

## Setting

### CNeuroMod (N42)

- **Data.** Algonauts 2025 release, CC0.
- **Scores.** Stored scores from our map-length study (LP19; 1,728 cells) and our study of the fall with training depth (LP18; 1,440 cells per scoring). Nothing was retrained or rescored.
- **Decoders.** Contrastive MLPs from Schaefer-1000 parcels to V-JEPA 2, CLIP, CLAP and Qwen2.5-7B targets. Donors are seed 0; own decoders are seeds 0–2; each pair of decoders is trained on equal hours. Three held-out films.
- **Depth levels.** The depth factor has 3 h and 48 h of *Friends*, plus the full recipe, which adds films as well as hours.
- **Outcome.** For each cell, the donor's d′ (√2·Φ⁻¹ of the retrieval score) on the person, divided by the person's mean own-seed d′ at the same film, depth and target.
- **Model.** OLS with dummy-coded depth, map, depth × map, target, film, recipient and donor.
  - Each factor's unique share is the R² lost when that factor is dropped.
  - The pair share is the R² gained by adding recipient × donor.

### BOLD Moments (N43)

- **Data.** OpenNeuro ds005165, CC0. 10 people.
- **Pipeline.** Saved half-A decoders and the pipeline of our reciprocity test (N41, not published separately): full ridge maps fitted on half B of the training videos, and centred retrieval on 102 test videos.
- **Halves.** Predictions are kept per video and scored within halves of the test videos (51 candidates), for 20 random halvings.
- **Effects and picking.** A donor's effect is its mean ratio after removing each recipient's mean. Each recipient's donor is picked on half 1 using only the other recipients, and scored on half 2.
- **Reproduction.** Run locally on CPU with NumPy 1.26 and PyTorch 2.6 (the versions the decoders were trained with), the pipeline reproduces the stored N41 scores exactly.

### Pre-registration and what was seen before it

- **N42.** `files/prereg/N42_variance.md`, registered 2026-12-14T18:00:36Z.
  - Already seen: the means by depth × map × target (LP18, LP19), and weak consistency of pairs across films (LP18).
- **N43.** `files/prereg/N43_donorpick.md`, registered 2026-12-14T19:23:05Z.
  - Already seen at registration, all on the full 102 test videos, from a reviewer's analysis:
    - a same-video pick gain of +0.081 (10/10);
    - a gain of +0.055 (7/10) from picking by the donor's own accuracy;
    - a donor share of 0.052 in an earlier BOLD Moments analysis (N34b);
    - donor effects agreeing at r = 0.14–0.50 between two analyses with different training splits.
  - Not seen: any split-half value.

## Results

### CNeuroMod: what sets the share (N42)

| Unique ΔR² | 3 depths × 4 maps, centred | 5 depths × 2 maps, centred | same, old centring | same, raw cosine |
|---|---|---|---|---|
| map (none or minutes) | **0.425** | 0.423 | 0.317 | 0.035 |
| depth | 0.187 | 0.141 | 0.076 | 0.065 |
| target | 0.078 | 0.100 | 0.162 | **0.412** |
| film | 0.061 | 0.080 | 0.069 | 0.042 |
| recipient | 0.019 | 0.030 | 0.035 | 0.037 |
| donor | 0.009 | 0.003 | 0.005 | 0.010 |
| donor × recipient | 0.003 | 0.008 | 0.008 | 0.005 |
| R² of the model | 0.78 | 0.78 | 0.66 | 0.61 |

**Registered verdicts, all ✔ on the first set of cells:**
- H220: donor share < depth share.
- H221: recipient share > donor share.
- H222: map is the largest factor.
- H223: pair share < 0.05.
- H225: training and mapping together (0.605) outweigh the people together (0.040).
- H224 ✔ on the second set: donor share < depth share under all three scorings.
- All of these hold in each film. For language alone, depth (0.40) edges out map (0.36), so H222 fails there.

Post-hoc checks follow.

**The shares depend on the levels included.**

| Cells included | map | depth | donor |
|---|---|---|---|
| all levels (1,728) | 0.425 | 0.187 | 0.009 |
| 3 h and 48 h only, no recipe change (1,152) | 0.411 | 0.262 | 0.015 |
| mapped only, 20/80/180 min (1,296) | 0.061 | 0.330 | 0.024 |
| 80/180 min, 48 h and full recipe (576) | 0.006 | 0.255 | 0.024 |

**The ratio and the donor's own d′ tell different stories about depth.** Four-target means:

| | 3 h | 48 h | full recipe |
|---|---|---|---|
| donor d′, 180-min map | 0.564 | 0.780 | 0.800 |
| donor/own ratio, 180-min map | 1.10 | 0.89 | 1.01 |
| donor d′, no map | 0.384 | 0.551 | 0.560 |
| donor/own ratio, no map | 0.75 | 0.63 | 0.72 |

- Longer training raises what the donor decodes, but the person's own decoder rises faster from 3 h to 48 h, so the ratio falls.
- From 48 h to the full recipe the ratio rises again because the own decoder weakens (LP19).
- On donor d′ as the outcome, depth leads (0.253) over map (0.203), and the donor share is 0.003.

**Exchange rate (descriptive, language ratio).** Each doubling of training hours lowers the share by about 0.09 with maps (0.05 without). Each doubling of map minutes raises it by about 0.03.

**Donor rankings across films.** With maps, the four donors rank in the same order in all three test films (Spearman 1.00 between every pair of films; best to worst about 0.06 of own d′). Without maps, rankings agree at a mean Spearman of 0.20. For language alone, with maps, they agree at 0.40. A donor picked on two films, leaving the recipient out, beats the average donor on the third by +0.024 with maps (10/12 person-films) and −0.006 without (3/12). Each film's donor effect averages 36 settings of depth, map length and target, which makes it more stable than a single setting.

### BOLD Moments: do donor rankings repeat on new videos? (N43)

- **Full data.** On all 102 test videos (90 ordered pairs), the donor explains 0.21 of the variance in the share, the recipient 0.61 and the pair residual 0.16. The full-data picking rule chooses the same donor (sub-06) for all nine recipients who can use it.
- **H226 ✘** (registered > 0.5). Donor effects on two halves of 51 videos correlate at a mean Spearman of 0.18 (range −0.32 to 0.58; above 0.5 in 3/20 halvings).
  - Recipient effects, which explain far more variance, repeat no better (0.21). So the low value mainly reflects how noisy ratios are on 51 videos; it is not specific to donors.
  - By Spearman–Brown, 0.18 at 51 videos implies about 0.31 at 102. Roughly 230 videos per set would be needed to reach 0.5.
- **H227 ✘** (registered: mean > 0.03 and ≥ 8/10 positive). A donor picked on half 1 beats the average donor on half 2 by +0.030 of own d′, positive in 9/10 recipients.
  - The 95% interval is ±0.019: a t interval over the ten recipients, which ignores that they share donors and videos, so it is too narrow.
  - The mean falls just below the registered 0.03.
  - Picked and scored on the same half, the gain is +0.092. About a third of the apparent gain therefore carries to new videos.
- **H228 ✘.** Picking the donor with the highest own accuracy shows no detectable gain on held-out videos: −0.001 (5/10), against the +0.055 seen on all videos before registration.
- **H229 ✘.** A donor's effect does not track its data reliability (Spearman 0.01).
- **An invalid second run.** Running the same code under NumPy 2 and PyTorch 2.15 shifted scores by up to 0.029 and would have passed H227 (+0.038, 10/10). The cause is not noise. Inputs and predictions are bit-identical across the two builds. But the SVD basis that whitens the target embeddings, recomputed when scoring, flips the sign of 2 of its 256 components under NumPy 2, so two target axes no longer match the basis the decoders were trained in. That run is shipped in `files/results/n43/numpy2_invalid/` with this diagnosis. The valid run is the one that reproduces the stored N41 scores.

## What this means

- **With centred scoring and for the share as a ratio**, using a label-free map at all is the biggest lever. Then comes training depth, whose effect on the ratio falls from 3 h to 48 h. Map length from 20 to 180 minutes adds little. With raw cosine scoring, differences between targets dominate instead.
- **Picking a donor gains little.** It gains about 0.02–0.03 of the person's own d′ over the average donor in both datasets; the best and worst CNeuroMod donors differ by about 0.06 with maps.
- **Whether a test set ranks donors reliably depends on the test set.** Averaged over three films and many settings, CNeuroMod donors rank consistently. On 51 BOLD Moments videos, rankings barely repeat.

## Prior work

- **Choice of reference person in fMRI.** Ferrante et al. (2024) score every source–target pair of four NSD people with ridge maps; transferred and own scores are close. Thual et al. (2023) repeat their video-decoding results for every choice of reference person in a three-person dataset and find that their effects persist. MindAligner (Dai et al. 2025) reports that "the choice of the known subject has minimal impact on visual decoding performance".
- **Contrary findings.** Zangos et al. (2025) report that "the reference subject does affect reconstruction quality": in NSD with Subject 1 as target, Subject 5, the strongest individual decoder, transfers best and Subject 7 worst. Over every ordered pair they conclude that "no single reference is best for every target and metric". This bears on H228, where picking by the donor's own accuracy gained nothing in BOLD Moments. Jassim et al. (2026) apply one participant's decoding head to another without fine-tuning.
- **The title's comparison, already shown in images.** In NSD images, both papers' all-pairs tables already show that alignment matters far more than the donor (Ferrante et al., Table A1; Jassim et al., Table 12, where the two people are aligned first and donors still differ).
- **Our addition.** Label-free maps in films, training depth in the same variance split, and a held-out test of donor choice: whether a donor ranking holds on new stimuli, with choice and scoring kept apart, which we found no paper testing.
- **One donor at full depth.** Careil et al. (Brain Perception Decoder, 2026), on the same four CNeuroMod people: one participant's decoder applied unchanged to another keeps 41–55% of the own decoder's above-chance score.
- **Alignment and data amount.** Ferrante et al. (2024) and Thual et al. (2023): alignment improves with shared data and helps most when the new person has little data. Tang & Huth (2026) cross alignment minutes with reference data for encoding models.
- **Source choice in EEG.** Brain–computer interface studies pick source users because the source matters there (Heskebeck et al. 2024; Wu et al. 2025).
- **Our own earlier results.** The fall in donor share with training depth and the corrected centring (LP18); map length and the full-recipe denominator effect (LP19).

## Limits

- **Few people.** Four people in CNeuroMod, so donor and recipient have four levels each. Ten in BOLD Moments, with one training split, one map type and 51 test videos per half.
- **Decoders.** One decoder family per dataset, and standard mixed-run contrastive batches, which learn a person-specific shortcut (LP1).
- **Moving denominator.** In CNeuroMod the ratio's denominator moves with depth, and the depth factor includes a recipe change.
- **Descriptive shares.** Shares of variance describe the levels tested, not causes.

## Reproduce

From this folder (NumPy, SciPy, Matplotlib). The input score files are copied into `files/results/inputs/`.

```
python files/code/n42_variance.py files/results/inputs/n39 files/results/inputs/n38 files/results
python files/code/n42_extras.py files/results/inputs/n39 files/results/inputs/n38
python files/code/n42_numerator.py files/results/inputs/n39 files/results/inputs/n38
python files/code/n42_levels.py files/results/inputs/n39 files/results/inputs/n38
python files/code/n42_review_checks.py files/results/inputs/n39 files/results/inputs/n38
python files/code/n42_donorrank_films.py files/results/inputs/n39 files/results/inputs/n38
python files/code/n43_samevideo.py files/results/inputs/n41_bmd_reciprocity.json
python files/code/make_figure.py files/results/n42_variance.json files/figures/figure1.png
python files/code/make_figure2.py files/results/n43/n43_donorpick.json files/figures/figure2.png
```

- Outputs of the extra scripts are in `files/results/*_output.txt`.
- **N43 from the decoders.** `n43_donorpick.py` and `n43_posthoc.py` need NumPy < 2 and PyTorch 2.6, plus the BOLD Moments arrays and saved decoders, which are not shipped (about 2.4 GB), with `PRISM_ROOT` pointing to them.
  - Decoders are loaded with a restricted unpickler (`safe_decoder_load.py`).
  - `n43_svd_check.py` reproduces the software diagnosis.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`), on local CPU. PyTorch 2.6, NumPy 1.26 (N43) and 2.5 (N42), SciPy, Matplotlib.

## References

- A stranger's fMRI decoder stands in less well as decoders train longer (2026). sci:sha256:0687c8612be7a58ad6620135001156956f099707e5c888d73be806fc4744bc4e.
- Longer maps do not stop deeper strangers' fMRI decoders from falling behind (2026). sci:sha256:f93f464602558d375fa23fc2c372ff79e64f29e442693cc6175d7f7c9992c81f.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- A label-free linear map beats fine-tuning for moving an fMRI movie decoder to a new person (2026). sci:sha256:52cadb26e4c921744f61bc83e35399c5f7cc470a4fbcced4854f70457ead2761.
- Careil M., Raugel J. et al. (2026). Brain Perception Decoder. Meta FAIR. https://github.com/facebookresearch/brain-perception-decoder.
- Dai Y., Yao Z., Song C. et al. (2025). MindAligner: explicit brain functional alignment for cross-subject visual decoding from limited fMRI data. ICML 2025; arXiv:2502.05034.
- Zangos C., Ebadulla D., Sprague T., Singh A. (2025). Efficient multi subject visual reconstruction from fMRI using aligned representations. arXiv:2505.01670.
- Jassim S., Bosch V., Anthes D., Bruni E., Kietzmann T. (2026). Latent prediction yields cross-subject alignable representations in sensory-evoked fMRI. arXiv:2610.40280.
- Ferrante M., Boccato T., Ozcelik F., VanRullen R., Toschi N. (2024). Through their eyes: multi-subject brain decoding with simple alignment techniques. Imaging Neuroscience 2; doi:10.1162/imag_a_00170.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Tang J., Huth A. G. (2026). Rapid cortical mapping with cross-participant encoding models. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1349.
- Heskebeck F., Bergeling C., Bernhardsson B. (2024). Source data selection for brain-computer interfaces based on simple features. arXiv:2410.02360.
- Wu J., Tang B., Li Q., Wang Y., Li C., Yu S. (2025). Brain foundation model-guided source-selective domain adaptation for cross-subject EEG decoding. arXiv:2507.21037.
- Lahner B. et al. (2024). Modeling short visual events through the BOLD Moments video fMRI dataset and metadata. Nature Communications 15, 6241; doi:10.1038/s41467-024-50310-3; OpenNeuro ds005165.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
