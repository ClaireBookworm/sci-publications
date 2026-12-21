# A cross-repetition self-map matches the single-trial gain from cross-subject fMRI denoising

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**The method.** In cross-subject denoising, a person's response pattern is passed through ridge maps into each other person's space and back, and the round trips are averaged. A decoder retrained on such inputs decodes single trials better than the person's own decoder (LP28–LP32). In BOLD Moments the gain at one test presentation is +0.25 d′.

**The question.** Where does the gain come from?
- **Other people's data.**
- **Projection or shrinkage onto the person's own patterns.** The round trip's output always lies in their span.
- **A map target whose noise is independent of the input.** Another person supplies one; so does another repetition of the same person.

**What we found (registered tests N88, N88b, N89).**
- **Other scans give the gain too (N89).** In BOLD Moments a same-person ridge map from training repetition 1 to the mean of repetitions 2–3 recovered 93% of the donor gain at single trials, without the donors' ceiling cost (Figure 1).

  | BOLD Moments, gain over own (95% person-bootstrap CI) | k = 1 | k = 10 |
  |---|---|---|
  | cross-repetition self-map | +0.236 (+0.19 to +0.29), 10/10 people | +0.026 |
  | donor route | +0.254 | −0.091 |
  | self-map − donor route (paired) | −0.018 (−0.08 to +0.05) | +0.117 (+0.04 to +0.20) |

  Registered H352 (recovery of at least 50%) held.
- **Same-pattern self-maps give little of it (N88, N88b).** Ridge self-maps fitted from a person's half-B patterns (patterns from a held-out half of the training items, the half the maps are fitted on) onto the same patterns did not reproduce the gain in any of four datasets at any of four penalties (α = 1e2, 1e3, 1e4, and the donor maps' own α). The best was 38%, a tie between THINGS-fMRI at α = 1e4 and GOD at α = 1e2. Every paired donor-minus-self contrast at k = 1 excludes 0.

**Reading.** The active ingredient is fitting the map against a target whose noise is independent of the input. Other people provide such a target, and so do a person's own repeated presentations of the training items. Projection or shrinkage onto one's own patterns does not. This sharpens our earlier draft's conclusion, which said the gain "needs other people's data"; the cross-repetition result shows that wording was wrong.

![Figure 1](files/figures/figure1.png)

**Figure 1.** BOLD Moments, 10 people: gain over the own decoder (Δd′) against the number of averaged test repetitions k (log axis), for decoders retrained on inputs passed through each map. Solid lines are maps with a noise-independent target: donors (9 other people) and the person's own other repetitions. Dashed lines are same-pattern self-maps at α = 1e2 (the CV choice), 1e4, and the donor-matched α (1e4–1e5). Lines are means over people (5-seed averages); bars are person-bootstrap 95% CIs.

![Figure 2](files/figures/figure2.png)

**Figure 2.** Same-pattern self-maps in all four datasets, compared with the donor route: gain over the own decoder at single trials (a) and at each dataset's largest k (b). Bars are means over people; markers are people.

## Same-pattern self-maps in four datasets (N88, N88b)

| Dataset (betas; pipeline) | people, donors | test repetitions |
|---|---|---|
| BOLD Moments (GLMsingle betas, version B; N83 cell sentence × top-10k) | 10, 9 | 10 |
| GOD (SPM-preprocessed volumes, block means; N78, 20 epochs) | 5, 4 | 35 |
| THINGS-fMRI (released single-trial betas after ICA denoising; N78, 20 epochs) | 3, 2 | 12 |
| NOD (released per-run GLM betas; N87, W) | 9, 8 | 10 |

**Pipelines.** Each dataset uses its original data preparation (executed unchanged) and its original recipe. Seeds 0–4 are used everywhere. Every decoder, including the own decoder, is trained on half-A training items, and all maps are fitted on half-B items. An own decoder trained on all training items was not compared here. The self-map is x → x·Xᵀ(K + αI)⁻¹X, where X holds the person's own half-B patterns.

**What the penalties mean.**
- **The CV arm is not a tuned denoiser.** Its cross-validation scores reconstruction of the input itself, an objective that always favours the smallest α, and it chose the grid floor α = 1e2 for all 27 people. It is therefore an essentially unshrunk projection onto the person's half-B span.
- **Fixed penalties.** N88b added α = 1e3 and 1e4.
- **The "donor-matched" arm** copies only the median backward-map α (1e3–1e5). The donor route also has forward maps and averages 2–9 round trips, so its effective shrinkage differs.

**Gain over the own decoder at k = 1** (mean over people), with the share of the donor gain in brackets:

| Dataset | donors | α = 1e2 (CV) | α = 1e3 | α = 1e4 | donor-matched α |
|---|---|---|---|---|---|
| BOLD Moments | +0.254 | +0.015 (6%) | +0.015 (6%) | +0.000 (0%) | −0.055 |
| GOD | +0.065 | +0.025 (38%) | −0.011 | −0.124 | −0.059 |
| THINGS-fMRI | +0.314 | +0.021 (7%) | +0.053 (17%) | +0.120 (38%) | +0.089 (28%) |
| NOD | +0.031 | −0.005 | −0.015 | −0.029 | −0.038 |

**Registered verdicts** (registered criterion, then the observed count):
- **H348.** Self-CV recovers < 25% in at least 3/4 datasets: held in 3/4.
- **H349.** Self-matched recovers < 50% in at least 3/4: held in 4/4.
- **H350.** In NOD at k = 10, the self-matched gain is under half the donor gain: held. Donors +0.081, self-matched −0.122 (self-CV −0.013 is reported, but was not part of H350).
- **H351.** At α = 1e3 and at α = 1e4, at most one dataset reaches 50%: held, with none reaching it. No script scores H351 directly; it is read from the shares in `files/data/n88_checks_output.txt`.

**Paired contrasts, donor minus self-map at k = 1** (person bootstrap, 95% CI; THINGS-fMRI has only 3 people):

| Dataset | donor gain | donor − self (α = 1e2) | donor − self-matched |
|---|---|---|---|
| BOLD Moments | +0.254 (+0.21 to +0.30) | +0.239 (+0.19 to +0.28) | +0.309 (+0.26 to +0.36) |
| GOD | +0.065 (+0.03 to +0.10) | +0.040 (+0.02 to +0.06) | +0.123 (+0.05 to +0.20) |
| THINGS-fMRI | +0.314 (+0.27 to +0.38) | +0.293 (+0.24 to +0.36) | +0.225 (+0.19 to +0.25) |
| NOD | +0.031 (+0.01 to +0.06) | +0.036 (+0.01 to +0.06) | +0.069 (+0.05 to +0.09) |

**At the largest k (not registered).**
- **Near-identity projection** (α = 1e2) had a smaller ceiling cost than the donor route in 3/4 datasets: BOLD Moments −0.045 vs −0.091; GOD +0.018 vs −0.037; THINGS-fMRI +0.052 vs −0.008.
- **Moderate self-shrinkage** helped in THINGS-fMRI at α = 1e3 and 1e4 (+0.08 and +0.14 vs −0.01).
- **Heavy self-shrinkage** cost −0.12 to −0.31.

These are descriptions, not tests.

## Cross-repetition self-map (N89; check-in 2026-12-21 00:02, point 1)

- **Data.** BOLD Moments is the only one of the four datasets with repeated training items (1,000 videos × 3). The per-repetition GLMsingle training betas (OpenNeuro ds005165, public) were read with a numpy-only restricted unpickler and reduced to the same 10,000 grayordinates. Their mean reproduces the stored training betas (r = 1.0).
- **Map and recipe.**
  - **Map:** dual ridge from repetition 1 to the mean of repetitions 2–3 on half-B items, chosen by the same 5-fold CV as the donor maps. Unlike the same-pattern case, this CV target has independent noise. It chose α = 1e5 (the grid top) for all 10 people, so a larger α was not explored.
  - **Application:** as in N88. The decoder is retrained on mapped half-A inputs (3-repetition means) and tested on mapped test averages, with the same recipe and seeds. The own arm reproduced N88 exactly.

| BOLD Moments (10 people) | k = 1 | k = 2 | k = 5 | k = 10 |
|---|---|---|---|---|
| cross-repetition self-map, gain over own | +0.236 (10/10) | +0.243 | +0.145 | +0.026 (8/10) |
| donor route (N88), gain over own | +0.254 | +0.227 | +0.076 | −0.091 |
| self-map − donors, paired (95% CI; k > 1 reported, not registered) | −0.018 (−0.08, +0.05) | +0.015 (−0.06, +0.09) | +0.070 (−0.01, +0.15) | +0.117 (+0.04, +0.20) |

- **H352 ✔.** The registered prediction was recovery of at least 50% at k = 1. The share was 0.93 (person-bootstrap 95% CI 0.71 to 1.21). This is not an equivalence test, and a shortfall of about 30% is not excluded.
- **Group-mean match only.** Per person, the two routes' k = 1 gains correlate weakly (r = +0.13, n = 10).
- **Ensemble size is not required.** The check-in's other rival was that the donor route averages 8–9 maps. The cross-repetition arm uses one map and matches it at k = 1, so averaging many maps is not needed for the gain in BOLD Moments.

## Prior work

- **LP25 (borrowed decoders, BOLD Moments).** A donor-penalty self-map closed only 0.03 of the 0.28 d′ single-trial gap, though about half (46%) of the gap on the log-k₀ scale.
- **LP26.** A self-map carried about a quarter of the output-reliability gap (37% on the log-k₀ scale).
- **What is new here:**
  - retrained decoders rather than borrowed ones;
  - four datasets;
  - penalties across the whole range;
  - the registered cross-repetition test.
- **Li, Saxe & Anzellotti (2019)** compared fMRI denoising methods on the premise that noise is correlated within a person but not between people, which is the property the cross-repetition target also has.
- **Ravishankar et al. (2021)** introduced the cross-subject construction for MEG, without a same-subject control.
- **The principle is Noise2Noise.** Training a denoiser against an independent noisy copy of the same signal is the Noise2Noise principle (Lehtinen et al. 2018), and this result is an instance of it in fMRI decoding. Repetition-based signal/noise separation is also established in neural data: cross-validated PCA (Stringer et al. 2019) and GSN (Kay et al. 2025).
- **Repetition-as-target denoising** is used in structural and diffusion MRI (Rep2Rep, 2025; Noise2Average). We found no fMRI decoding study separating cross-subject from cross-repetition denoising.
- **The betas already include single-trial denoising** in BOLD Moments (GLMsingle; Prince et al. 2022) and THINGS-fMRI (ICA denoising). The gains here are on top of it, not instead of it.

## Limits

- **One dataset for the cross-repetition result.** It is tested only in BOLD Moments, the only dataset here with repeated training items, with 10 people and one recipe. Its CV penalty sat at the grid top.
- **Other same-subject denoisers not tested.** PCA truncation, cross-validated PCA or GSN-style signal/noise separation, bagged self-maps and stimulus-feature kernels were not tried.
- **Two things change between the map types.** The cross-repetition map takes single-repetition patterns as input; the same-pattern maps use 3-repetition means as both input and target. Input noise level and target-noise independence therefore change together. A single-repetition same-pattern map (repetition 1 → repetition 1), which would separate them, was not run.
- **Few people in some datasets** (3 in THINGS-fMRI). The penalty arms bracket the donor route only roughly.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`):

```
python files/code/n88_analyse.py files/data files/data/n81_bmd.json files/data files/data/n87_W.json /tmp/n88_verdict.json
python files/code/n88_checks.py files/data
python files/code/n89_analyse.py files/data/n89_bmd.json files/data/n88_bmd.json /tmp/n89_verdict.json
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
python files/code/make_figure_bars.py files/data /tmp/figure2.png && cmp /tmp/figure2.png files/figures/figure2.png
```

- **Printed outputs:** `files/data/n88_analyse_output.txt`, `n88_checks_output.txt`, `n89_analyse_output.txt`, and the N89 prep log `n89_prep_output.txt` (per-person check that the repetition mean reproduces the stored betas). `safe_pickle.py` is the restricted unpickler that `n89_prep.py` uses.
- **The runs.**
  - N88 and N88b: `n88_run.py` with `n88_lib.py` (`N88B=1` for the sweep).
  - N89: `n89_prep.py` and `n89_run.py`.
  - They execute the data preparation of the shipped `n83_run.py`, `n78_god.py`, `n78_things.py` and `n87_run.py`. They need the public datasets' prepared arrays (OpenNeuro ds005165, ds001246, ds004192, ds004496), torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP25: Borrowed fMRI decoders saturate sooner than own decoders under test averaging (2026). sci:sha256:0d9df04805ef34a940507b3a978e4f0463520c60667ddf57f17418914ede16f7.
- LP26: Output reliability ranks how fast fMRI decoders gain from averaged repetitions (2026). sci:sha256:fccefa33c9d61e824d49e4a93e10ffb44db91590af2ea162b85d08c812b52083.
- LP28: Correction: LP27's ceiling cost depends on the own-decoder comparator (2026). sci:sha256:22083ed64edf233ddbde66feeb2ebf5e1ac17229a82a90d5cb866cf21a4d3471.
- LP29: Cross-subject fMRI denoising trades ceiling for single trials only in video (2026). sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d.
- LP31: Where own fMRI decoders overtake cross-subject denoising is not predicted by label-free measures (2026). sci:sha256:db57dd66e4669739c602b808f0cfda96fee1ec97e203e185d016289c3b0d38d0.
- LP32: Cross-subject denoising stays ahead of own fMRI decoders over ten repetitions in NOD (2026). sci:sha256:64c72cb0afec384f144d34920185fbd81200a709b767daf631d8f3cc192cb152.
- Li Y., Saxe R. and Anzellotti S. (2019). Intersubject MVPD: empirical comparison of fMRI denoising methods for connectivity analysis. PLOS ONE 14; doi:10.1371/journal.pone.0222914.
- Prince J. S. et al. (2022). Improving the accuracy of single-trial fMRI response estimates using GLMsingle. eLife 11, e77599; doi:10.7554/eLife.77599.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15, 737324; doi:10.3389/fncom.2021.737324.
- Self-supervised noise adaptive MRI denoising via repetition to repetition (Rep2Rep) learning (2025). arXiv:2504.17698.
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
- Li Z. et al. Noise2Average: an iterative residual learning strategy for image denoising without clean data. Oxford University Research Archive, https://ora.ox.ac.uk/objects/uuid:2035a9c7-5ede-4228-8007-c597b438d6a6.
- Stringer C. et al. (2019). High-dimensional geometry of population responses in visual cortex. Nature 571, 361–365; doi:10.1038/s41586-019-1346-5.
- Kay K. et al. (2025). Disentangling signal and noise in neural responses through generative modeling. PLOS Computational Biology; doi:10.1371/journal.pcbi.1012092.
- Haxby J. V. et al. (2011). Neuron 72, 404–416; doi:10.1016/j.neuron.2011.08.026.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Horikawa T. and Kamitani Y. (2017). Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- Gong Z. et al. (2023). Natural Object Dataset. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
