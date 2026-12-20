# Cross-subject fMRI denoising trades ceiling for single trials only in video

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** Cross-subject denoising feeds a person's own fMRI decoder their responses mapped through other people's brains and back. Averaging test repetitions has diminishing returns (Banville et al. 2025); this close-out of our line (LP25–LP28) asks how denoising changes those returns, with each decoder trained on its own input type at matched recipes.
- **Single trials.** Denoising raises single-trial accuracy in all three vision datasets: BOLD Moments +0.25 d′ (10/10), GOD +0.09 (5/5), THINGS-fMRI +0.32 (3/3).
- **Ceiling cost only in video, among the vision datasets.** A ceiling cost appears only in the video dataset, BOLD Moments, under every recipe tested:
  - −0.07 to −0.17 at 10 repetitions across six recipes (seed 0, the most extreme of five seeds);
  - −0.09 averaged over 5 seeds (95% interval −0.17 to −0.01, 7/10; marginal, because single seeds of the same condition give −0.03 to −0.17, all five negative).
- **Images.** In the two image datasets the sign at the largest measured k depends on the recipe and leans toward a gain: GOD +0.00 to +0.04; THINGS-fMRI −0.02 to +0.24.
- **Story listening.** In LeBel, denoising hurts at every k (−0.13 at one hearing, −0.36 at five, 0/5): a failure, not a trade.
- **Earlier saturation.** Denoising lowers the saturation constant k₀ of d′ = A·√(k/(k+k₀)) in every person (registered), almost mechanically, because outputs become more repeatable (LP26).
- **No measure predicts it.** None of the three registered measures predicts the cost:
  - donor count;
  - our measure u of reliable variance the donors cannot reproduce, which was meant to test the idea that idiosyncratic movie variance drives a video-only cost (Han & Bonner 2025);
  - own reliability for the crossover of the own and *frozen*-denoised curves.
  These rule out the measures, not mechanisms in general.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Per person, denoised − own decoder (each trained on its own input type with the same recipe):
- **(a)** at one test repetition;
- **(b)** at the largest number of averaged repetitions.

Bars are means. The comparisons are:
- LeBel: 3-seed ensembles (N75);
- BOLD Moments: 5-seed averages (N81);
- GOD and THINGS-fMRI: seed 0, 20 epochs (N78), the default recipe of their original pipelines (N61, N70).

## Results by dataset

Denoised − own, mean (95% person-bootstrap interval; descriptive for n = 3–5).

| Dataset (stimuli, people) | k = 1 gain | largest-k cost | POST HOC cost at matched own reliability¹ | k₀ smaller |
|---|---|---|---|---|
| LeBel (stories, 5) | −0.13 (−0.19 to −0.08), 0/5 ahead | −0.36 (−0.46 to −0.25), k = 5, 5/5 behind | −0.47 | 5/5 |
| BOLD Moments (videos, 10) | +0.25 (+0.21 to +0.30), 10/10 | −0.09 (−0.17 to −0.01; interval from the registered N81 analysis), k = 10, 7/10 | −0.18 | 10/10 |
| GOD (images, 5) | +0.09 (+0.05 to +0.12), 5/5 | +0.00 (−0.03 to +0.03), k = 35, 3/5 | +0.05 | 5/5 |
| THINGS-fMRI (images, 3) | +0.32 (+0.27 to +0.36), 3/3 | −0.01 (−0.04 to +0.02), k = 12, 2/3 | −0.03 | 3/3 |

¹ The k at which the own decoder's fit reaches 0.8 of its asymptote (k = 1.78·k₀). For BOLD Moments and LeBel this lies beyond the measured k, so it is an extrapolation. It rules out one rival: that the cost only reflects where each dataset's k range happens to end. The ordering of datasets is unchanged.

- **Strength of the evidence.** The LeBel cost is robust but sits on a nearly flat, much weaker denoised curve. The BOLD Moments cost is marginal: the interval excludes zero narrowly, and a paired t-test gives p = 0.07 (LP28).
- **Single seed.** GOD and THINGS-fMRI are single-seed. With 5 and 3 people they cannot show absence, only no consistent cost.
- **Recipe choice.** The 20-epoch cell is each image dataset's default recipe. Across all six registered N78 cells, the largest-k difference is:
  - GOD: +0.00 to +0.04;
  - THINGS-fMRI: −0.02 to +0.24 (a gain at 40–80 epochs);
  - BOLD Moments (seed 0): −0.07 to −0.17.
  The k = 1 gain is +0.05 to +0.09 in GOD and +0.31 to +0.34 in THINGS-fMRI.
- **Matched own reliability (post hoc).** At matched own reliability, THINGS-fMRI shows a small consistent cost (−0.034, −0.050 to −0.007, 3/3), and GOD a gain (+0.048). "Absent" refers only to the largest measured k.

## Measures tested (all registered; primary predictions H323, H325 and H329 failed)

| Study | Candidate | Prediction | Result |
|---|---|---|---|
| N80 | Number of donors (BOLD Moments, 1/2/4/9 donors, 3 draws; seed 0) | the cost grows with donor count; 2 donors cost nothing | ✘: the cost is −0.21, −0.19, −0.17 and −0.17 with 1, 2, 4 and 9 donors, flat within seed noise (N81 seed SD 0.11). N80's 9-donor −0.17 is one seed (seed 0, the most extreme of five); N81's −0.09 averages 5 seeds |
| N82 | u, the reliable variance (split-half) the donor round trip cannot reproduce | Spearman(u, cost) ≤ −0.6 across 23 people with dataset means removed; mean u ordered LeBel > BOLD Moments > GOD ≥ THINGS-fMRI | ✘: +0.14; ✘: order THINGS-fMRI > LeBel > GOD > BOLD Moments; H331 met its magnitude rule within BOLD Moments (ρ = +0.38, n = 10, p ≈ 0.28) but with the opposite sign |
| N79 | The own decoder's label-free reliability predicts the crossover k\* of the own and **frozen**-denoised curves (LP27's curves, not the retrained ones; leave one dataset out) | Spearman > 0.6 and within 2× in ≥ 70% | ✘: −0.70; 6/19 |
| N74–N78 | Train/test mismatch (frozen decoder fed denoised input) | retraining on denoised inputs removes the cost | partly: it removes LP27's GOD and THINGS-fMRI losses, not those in BOLD Moments or LeBel |
| N73 (LP27) | A k-dependent blend weight | the blend beats both decoders at every k | ✘: a 50/50 ensemble does as well |

## Pre-registration (`files/prereg/`; local `date -u` stamps with sha256, not externally timestamped)

| Study (2026-12-19 UTC) | Verdicts |
|---|---|
| N74 (18:52) retrained on denoised inputs, BOLD Moments and THINGS-fMRI | H308 ✔, H309 ✔ (13/13), H310 ✘ |
| N75 (19:20) the same, GOD and LeBel | H311 ✘ (2/5), H312 ✘ (0/5), H313 ✔ (10/10) |
| N76 (19:57) positive control and tuning | H314 ✘ (3/10), H315 ✘, H316 ✔ (18/18) |
| N77 (20:51) both arms tuned | H317 ✘, H318 ✔, H319 ✔ (17/18) |
| N78 (21:26) matched recipes, 6 cells | H320 ✔, H321 ✘, H322 ✔ |
| N79 (21:27) k\* from own reliability | H323 ✘, H324 ✔ (trivially: 0.03) |
| N80 (22:27) donor count | H325 ✘, H326 ✘ |
| N81 (23:19) 5 seeds, BOLD Moments | H327 ✔, H328 ✔ |
| N82 (23:41) unexplained reliable variance | H329 ✘, H330 ✘, H331 ✔ by magnitude (sign opposite; n = 10, null) |

- **What was known at registration.** Each registration lists what had been seen. Costs and curves were known before N79 and N82; the quantities u and k\* had not been computed.
- **Post hoc.** The matched-reliability cost and the bootstrap intervals in the results table.

## How this changes LP25–LP28

- **LP25** (borrowed decoders saturate sooner): stands.
- **LP26** (output reliability ranks k₀): stands. It also makes the earlier saturation under denoising nearly mechanical.
- **LP27** (denoising makes decoders saturate sooner): its title stands. Its ceiling losses in GOD and THINGS-fMRI hold only for a frozen decoder (LP28).
- **LP28** (correction): the BOLD Moments cost is marginal at 5 seeds.
- **This paper** adds LeBel at matched recipes and the three failed mechanism tests.

## Limits

- **Unknown cause.** Many things change together across the four datasets, so the dataset pattern has no identified cause. Untested covariates:
  - modality (audio, video, image), unit (TR versus item), test-set size, voxel count and target type;
  - training length;
  - mapping data (LeBel 61 min of stories; BOLD Moments 500 videos; GOD 600 images; THINGS-fMRI 4,320 images);
  - donors per recipient (LeBel 3, BOLD Moments 9, GOD 4, THINGS-fMRI 2).
- **One construction.** Ridge round trip, CV penalty, contrastive MLP decoders.
- **Single seeds.** Single-seed in GOD and THINGS-fMRI, and few people outside BOLD Moments.
- **Untested leakage.** THINGS-fMRI test concepts recur in training.
- **Transductive quantities.** u and own reliability use repeated test presentations.

## Prior work

- **Banville et al. (2025):** diminishing returns from averaging test repetitions, and gains from averaging across subjects.
- **Ravishankar, Toneva & Wehbe (2021):** cross-subject predictive denoising of single-trial MEG, the same construction.
- **Thual et al. (2023):** alignment helps new subjects at low data, and its advantage shrinks in high-data regimes.
- **Haxby et al. (2020) and Feilong et al. (2023):** shared and individual information in hyperalignment.
- **Bouthillier et al. (2021):** training-run variance.
- **Han & Bonner (2025):** individual-specific movie responses span many latent dimensions. This is a candidate mechanism for a video-only cost; our u (N82) was meant to test it and did not predict the cost.
- **Novelty.** We found no paper that measures the ceiling cost of cross-subject denoising per dataset on the repetition axis.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`):

```
python files/code/closeout_stats.py files/results
python files/code/make_figure.py files/results files/figures/figure1.png
python files/code/n80_analyse.py files/results/n80/n80_bmd.json /tmp/n80.json
python files/code/n81_analyse.py files/results/n81/n81_bmd.json /tmp/n81.json
python files/code/n82_analyse.py files/results/n82 files/results/n81/n81_verdict.json files/results/n78/n78_god.json files/results/n78/n78_things.json files/results/n75/n75_verdict.json /tmp/n82.json
python files/code/n79_analyse.py files/results/n72/n72_verdict.json files/results/n69/n69_verdict.json files/results/n70/n70_verdict.json files/results/n64/n64_verdict.json files/results/n68/n68_69_god.json /tmp/n79.json
python files/code/n78_analyse.py files/results/n78/n78_bmd.json files/results/n78/n78_god.json files/results/n78/n78_things.json /tmp/n78.json
```

- **Printed outputs** are in `files/results/**/*_output.txt`.
- **All run and preparation scripts for N74–N82 are shipped** (`files/code/n7*.py`, `n8*.py` and the preparation scripts they rely on). They need the public OpenNeuro data (ds003020, ds005165, ds001246, ds004192) and torch.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, pandas, h5py, nibabel and Matplotlib.

## References

- Borrowed fMRI decoders saturate sooner than own decoders under test averaging (2026). sci:sha256:0d9df04805ef34a940507b3a978e4f0463520c60667ddf57f17418914ede16f7.
- Output reliability ranks how fast fMRI decoders gain from averaged repetitions (2026). sci:sha256:fccefa33c9d61e824d49e4a93e10ffb44db91590af2ea162b85d08c812b52083.
- Cross-subject denoising makes fMRI decoders saturate sooner (2026). sci:sha256:7f3e2d4af1fd316b494d9a36ecd655aeb5c4487537544a27ce7c8926cf9c292d.
- Correction: LP27's ceiling cost depends on the own-decoder comparator (2026). sci:sha256:22083ed64edf233ddbde66feeb2ebf5e1ac17229a82a90d5cb866cf21a4d3471.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Ravishankar S., Toneva M., Wehbe L. (2021). Frontiers in Computational Neuroscience; doi:10.3389/fncom.2021.737324.
- Thual A. et al. (2023). arXiv:2312.06467.
- Haxby J. V. et al. (2020). eLife 9, e56601; doi:10.7554/eLife.56601.
- Feilong M. et al. (2023). Imaging Neuroscience; https://pmc.ncbi.nlm.nih.gov/articles/PMC11501089/.
- Han C., Bonner M. F. (2026). High-dimensional structure underlying individual differences in naturalistic visual experience. Current Biology 36, 723–733; doi:10.1016/j.cub.2025.12.039 (arXiv:2505.12653).
- Bouthillier X. et al. (2021). Accounting for variance in machine learning benchmarks. arXiv:2103.03098.
- LeBel A. et al. (2023), doi:10.1038/s41597-023-02437-z; Lahner B. et al. (2024), doi:10.1038/s41467-024-50310-3; Horikawa T., Kamitani Y. (2017), doi:10.1038/ncomms15037; Hebart M. N. et al. (2023), doi:10.7554/eLife.82580.
