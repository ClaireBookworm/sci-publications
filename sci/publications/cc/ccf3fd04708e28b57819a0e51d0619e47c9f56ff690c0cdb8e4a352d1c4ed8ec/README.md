# Averaging test hearings tips borrowed-versus-own fMRI decoding toward the listener's own decoder

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** We compared a crowd of borrowed decoders with a new listener's own decoder in LeBel stories: five new listeners, each with 3.1 h of their own data. The crowd is three deeply scanned donors at 11 h each, with three seeds per donor, applied through label-free maps. The more hearings of the test story are averaged, the further the listener's own decoder pulls ahead.
- **Repeat curve (pre-registered for MLPs; linear curves registered as reported, not tested).** On the one story each listener heard five times, crowd minus own falls as more hearings are averaged, in 5 of 5 listeners for both decoder types.
  - Contrastive MLP: −0.079 d′ per added hearing (95% interval over listeners −0.110 to −0.048); mean d′ own 0.70 against crowd 0.69 at one hearing, and 1.21 against 0.88 at five.
  - Linear contrastive: −0.034 per hearing (−0.043 to −0.025); the crowd leads at one hearing on average (0.70 against 0.67; 4 of 5 listeners), own leads by two to three hearings.
- **Single-presentation stories (post hoc, seeds matched).** On five stories heard once, the crowd is ahead of the own decoder (three seeds) in 3 of 5 listeners for MLPs (+0.076 d′, 95% interval −0.099 to +0.250) and in 5 of 5 for linear decoders (+0.088, +0.001 to +0.174).
- **The first hearing scores highest.** For both crowd and own decoders, the first hearing of the repeated story decodes better than hearings 2–5 (MLP own 0.91 against 0.65; 4 of 5 listeners; UTS08 reverses, with index 0 its lowest hearing). This is consistent with familiarity, attention or session effects, which a repeat average mixes in. We assumed that index 0 of `individual_repeats` is the first hearing; the package does not establish the order. Tang & Huth (2025) note memory effects across repeats of this story.

![Figure 1](files/figures/figure1.png)

**Figure 1.** LeBel, *wheretheressmoke*, five new listeners (UTS04–08). Language d′ against the number of averaged hearings k (each point averages all C(5, k) subsets of the five hearings). Own decoder: three seeds, trained on 3.1 h of the listener's own stories. Crowd: three deeply scanned donors (UTS01–03) × three seeds, trained on 11 h, through 61-minute label-free maps. (a) contrastive MLP; (b) linear contrastive; (c) crowd minus own for each listener (orange MLP, green linear).

## Setting

- **Data.** OpenNeuro ds003020 (CC0), streamed per story.
  - Donors UTS01–03 use the same 10,000 voxels as our earlier studies.
  - New listeners UTS04–08 use 10,000 voxels chosen without labels (as in LP23).
  - The repeated story is *wheretheressmoke*. Each new listener's file holds five `individual_repeats`, whose mean equals the stored average (checked).
- **Leak-free split** (as LP23).
  - Maps: 5 map stories (61 min) that no donor trained on.
  - Test: 5 other stories heard once, plus *wheretheressmoke*.
  - Own decoders: the 15 shared stories inside the donors' training set (3.1 h); best epoch chosen on one held-out own story.
- **Decoders.** Contrastive MLP and linear contrastive (language target: Qwen2.5-7B layer-14 PCs), seeds 0–2.
  - Donors: N47's 11.16 h set.
  - Crowd prediction: the mean of the centred predictions of 3 donors × 3 seeds.
  - Own prediction: the mean over 3 seeds.
- **Maps.** Full ridge (dual form, penalty by 5-fold CV over 1e2–1e7), recipient → donor, fitted on the map stories. Maps are affine, so each hearing is mapped once and the mapped hearings are averaged.
- **Score.** Corrected centring; d′ = √2·Φ⁻¹(retrieval score) over test TRs that contain words.

### Pre-registration (`files/prereg/`)

- **N54**, 2026-12-19T05:29:28Z: H254, registered before the individual hearings were extracted or any decoder for it trained.
  - Seen before: on the stored 5-hearing average the crowd lost to a single own seed in 4 of 5 (LP23/N52).
  - No per-hearing result had been seen.
- **N52**, 2026-12-15T10:21:46Z: H251, H252.
- **N50**, with amendments: the split and the maps.
- The seed-matched comparison on single-presentation stories, the k = 1 and k = 5 means and the first-hearing analysis are post hoc.

## Results

### Repeat curve (N54)

| *wheretheressmoke*, mean of 5 listeners | k = 1 | k = 5 | slope of crowd − own per hearing | listeners with negative slope |
|---|---|---|---|---|
| contrastive MLP: own / crowd | 0.699 / 0.687 | 1.205 / 0.875 | −0.079 | 5/5 |
| linear contrastive: own / crowd | 0.669 / 0.699 | 1.142 / 1.038 | −0.034 | 5/5 |

- **H254 ✔** (MLP; registered ≥ 4/5 negative slopes).
- **Crossover.**
  - MLP: own is ahead from one hearing in 3 listeners, from two in 1, and from five in 1.
  - Linear: the crowd is ahead at one hearing in 4 listeners, and own is ahead by two to three hearings.
- **Story content.** The registration named own winning at one hearing as a sign that story content matters. For MLPs, own is ahead at one hearing in 3 of 5 listeners on this story, while the crowd is ahead in 3 of 5 on the five single-presentation stories (below). So part of the MLP result may be specific to this story. On repeat index 0 (assumed the first hearing), the own MLP decoder beats the crowd in 4 of 5 listeners (own minus crowd +0.059; 0.912 against 0.853); for linear decoders it is level (+0.002; own ahead 2 of 5).

### Single-presentation stories (seeds matched, post hoc)

| Five stories heard once | crowd (9 networks) | own (3 seeds) | crowd − own (95% over listeners) | crowd ahead |
|---|---|---|---|---|
| contrastive MLP | 0.780 | 0.704 | +0.076 (−0.099 to +0.250) | 3/5 |
| linear contrastive | 0.771 | 0.684 | +0.088 (+0.001 to +0.174) | 5/5 |

- **Seed matching matters.** Against a single own seed, the MLP crowd was ahead in 5/5 (0.780 against 0.613; N52).
- **The crowd is still larger.** It averages nine networks against the own decoder's three.
- **On the 5-hearing average**, own wins in 5 of 5 for both decoders (MLP: crowd − own −0.329, −0.582 to −0.077).

### Seeds for the crowd (N52)

- **H251 ✘.** With three donor seeds, linear donors raise the new listeners' scores slightly as donors go from 3 to 11 h (+0.017 d′, positive in 3 of 5).
- **H252 ✘.** The 11 h MLP crowd beat a single own seed in 3 of 5 on all six stories.

### First hearing

| Single hearings of *wheretheressmoke* | first hearing | hearings 2–5 | first higher |
|---|---|---|---|
| MLP: own / crowd | 0.912 / 0.853 | 0.646 / 0.645 | 4/5 / 4/5 |
| linear: own / crowd | 0.889 / 0.888 | 0.614 / 0.652 | 4/5 / 4/5 |

## What this means

- **Which decoder wins depends on how the test is measured.** With about 3 h of their own data, a new listener's own decoder and a crowd of deeper strangers are roughly level on stories heard once, with the crowd slightly ahead. Averaging hearings helps the own decoder much more than the crowd, so on averaged test data the own decoder wins clearly.
- **Benchmarks that average repeated test presentations** will favour own decoders over borrowed ones more than single-presentation use would.
- **One story heard five times may carry familiarity.** The first hearing (assumed order) decodes best, consistent with familiarity, attention or session effects, which a repeat average mixes in.

## Prior work

- **Our earlier results.** LP23: only part of a deeper donor's gain reaches new listeners; about 3 h of own data roughly matches an 11 h donor. This paper adds seed-matched decoders and the repeat curve.
- **Borrowed decoders beat own ones at small amounts of own data.**
  - Tang & Huth (2025): cross-participant story decoders beat own ones below about 2 h of the user's data, and two references beat one. They score decoding on single-trial test responses.
  - Thual et al. (2023): aligned reference decoders beat own ones below about 100 minutes. They also report that their decoders score about half as well on single test runs as on the 10-run average.
  - Aggarwal et al. (2024): stacked classifiers from other subjects help small-data subjects.
- **Data per person.** Jalouzot et al. (2025): decoding on LeBel scales with each person's data, and pooling people does not help.
- **Test averaging.** Tang et al. (2023) decoded language from averaged repeats of this same story. Banville et al. (2025) focus on single-trial decoding and report that averaging test repetitions helps, with quickly diminishing returns; decoding scales mainly with data per subject.
- **New here.** How the crowd-versus-own comparison changes with the number of averaged test hearings, with seeds matched and leak-free maps. In five searches we found no paper that varies test averaging when comparing borrowed and own decoders.

## Limits

- **One repeated story.** Only *wheretheressmoke* was heard more than once, so the size and generality of the slope are untested beyond it, and the level comparison with the single-presentation stories mixes story content in. Within the story, content is fixed across k and every k averages over all hearing positions. A BOLD Moments test (ten repeats of 102 videos) has not been run yet.
- **Few people.** Five new listeners and three donors.
- **Unequal ensembles.** The crowd averages nine networks and the own decoder three.
- **Familiarity.** The first-hearing advantage is mixed into every repeat average.
- **Decoders and tuning.** Language target only; the linear contrastive decoder uses the MLP's hyperparameters.
- **Input scale.** Averaged hearings are mean-centred but not re-standardised, so input amplitude falls with k. The MLP's slope may partly reflect this scale shift through the ridge-shrunk maps; the linear decoder's slope (−0.034) is the scale-robust estimate.

## Reproduce

From this folder (`pip install numpy scipy matplotlib`):

```
python files/code/n54_analyse.py files/results/n54/n54_run.json
python files/code/compare_seed_matched.py files/results
python files/code/summary_stats.py files/results
python files/code/slope_ci.py files/results
python files/code/n52_analyse.py files/results/n52/n52_seeds.json files/results/n50/n50_run.json
python files/code/make_figure.py files/results files/figures/figure1.png
```

- Printed outputs are in `files/results/**/*_output.txt`.
- **Rebuilding from data:** `n50_prep.py` (voxel selection), `n54_extract.py` (individual hearings), `n54_run.py`, `n54b_own_seeds.py` and `n52_seeds.py`, using the public ds003020 derivatives and the donors' processed files, which are not shipped.
- Decoders are loaded with a restricted unpickler (`safe_decoder_load.py`).

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`), on local CPU. PyTorch, NumPy, SciPy, h5py, Matplotlib.

## References

- Only part of a deeper-scanned fMRI decoder's gain reaches another brain (2026). sci:sha256:ff4081ee6059de41e0a6f5a2448f70e82a0bffb6dc0dd658dc8ee85e1841ce13.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Aggarwal H., Al-Shikhley L., Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- Jalouzot L., Thual A., Lakretz Y., Pallier C. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- Tang J., LeBel A., Jain S., Huth A. G. (2023). Semantic reconstruction of continuous language from non-invasive brain recordings. Nature Neuroscience 26; doi:10.1038/s41593-023-01304-9.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- LeBel A. et al. (2023). A natural language fMRI dataset for voxelwise encoding models. Scientific Data 10, 555; doi:10.1038/s41597-023-02437-z; OpenNeuro ds003020.
