# Cross-subject denoising makes fMRI decoders saturate sooner

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** A person's own fMRI decoder can be fed their responses after mapping them through other people's brains and back: recipient → each donor → recipient with ridge maps, averaged over donors. This cross-subject denoising makes the own decoder saturate sooner as test repetitions are averaged, in every person in four datasets: the saturation constant k₀ in d′ = A·√(k/(k + k₀)) falls in 5/5, 10/10, 5/5 and 3/3 people (23/23).
- **Single trials.** Denoising helps a single repetition in the three vision datasets: +0.36 d′ (BOLD Moments, 10/10), +0.07 (GOD, 5/5) and +0.19 (THINGS-fMRI, 3/3, registered before any of its data were read). In LeBel story listening it lowers d′ at every k (−0.34 at one hearing, 0/5), so there is no trade there; the cause was not identified.
- **Largest measured k.** The denoised decoder ends:
  - level with own in BOLD Moments (−0.02 at k = 10, 5/10 ahead; any ceiling loss there is an extrapolation of the fit);
  - borderline in GOD (−0.09 at k = 35, 3/5 below);
  - clearly below in THINGS-fMRI (−0.30 at k = 12, 3/3 below) and LeBel (−0.80 at k = 5).
- **Registered failures.** The registered hope that denoising would match the borrowed crowd's single-trial lead without its ceiling failed (H294 0/10, 2/5; H295 5/10, 2/5). So did a single-trial gain in LeBel (0/5).
- **No useful blend.** A blend of own and crowd outputs with a k-dependent weight was ahead of the better decoder at one repetition in 18/18 people, but not at every k (6/10, 3/5, 1/3). A plain 50/50 ensemble did as well or better in GOD and THINGS-fMRI (N73), so there the k-dependent weight adds nothing beyond ensembling. In BOLD Moments w(k) beat the 50/50 ensemble (+0.06), but not a fixed w = 0.8 chosen on the test curves.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Mean d′ against the number of averaged test repetitions (log axis).
- **(a–d)** Own decoder (blue), the same decoder on cross-subject-denoised input (black), the mean single mapped donor (orange, dashed, where available) and the crowd of mapped donors (green). In GOD the own decoders are 4-seed ensembles, matched to the 4-donor crowd. In LeBel the own decoder is a 3-seed ensemble and the crowd is 3 donors at seed 0.
- **(e)** Fitted k₀ per person: own input (x) against denoised input (y). The line marks equality.

## Setting

- **Data (public OpenNeuro).**
  - LeBel (ds003020): 5 new listeners (3.1 h of their own stories) and 3 donors (11 h); maps on 5 free stories (61 min); 5 single hearings of *wheretheressmoke*; language targets. Pipeline as in LP24/LP25.
  - BOLD Moments (ds005165): 10 people, 102 test videos × 10 repeats.
  - Generic Object Decoding (GOD, ds001246): 5 people, 50 test images × 35 repeats, zero-shot CLIP category targets.
  - THINGS-fMRI (ds004192, `ICA-betas`): 3 people, 100 test images × 12 repeats, CLIP concept targets.
    - Visual-ROI voxels (8.8–12.1 k per person) were fetched by HTTP range reads.
    - Betas were z-scored per voxel within session.
    - The test concepts also appear in training as other images, so the score partly measures concept recognition.
- **Halves.** In BOLD Moments, GOD and THINGS-fMRI, training items are split in half: half A trains each person's contrastive MLP decoder (seed 0); half B fits full dual-ridge maps between people (penalty by 5-fold CV).
- **Denoised input.** x̃ = mean over donors s of g_s(f_s(x)), where f_s maps the recipient into donor s and g_s maps back. The recipient's own decoder, trained on raw responses, reads x̃.
- **Test responses.** The mean of k single repeats.
- **Score.** Centred retrieval among the test items, d′ = √2·Φ⁻¹(score).

### Pre-registration (`files/prereg/`, each with its sha256 and a local `date -u` stamp; not externally timestamped)

| Registration | Time (2026-12-19, UTC) | Hypotheses | Result |
|---|---|---|---|
| N69 (BOLD Moments, GOD) | 14:17:39 | H294 denoised own beats the crowd at k = 1 in ≥ 8/10 and ≥ 4/5; H295 denoised own within 0.05 of own at the largest k in ≥ 8/10 and ≥ 4/5 | ✘ (0/10, 2/5); ✘ (5/10, 2/5) |
| N70 (THINGS-fMRI; before any response was read) | 15:00:59 | H296 single donor − own slope over log k negative 3/3; H297 single-donor k₀ < own k₀ 3/3; H298 denoised own > own at k = 1 and denoised k₀ < own k₀, 3/3; H299 denoised own ≤ own + 0.02 at k = 12 in ≥ 2/3 | ✔ 3/3; ✔ 3/3; ✔ 3/3 and 3/3; ✔ 3/3 |
| N70a (THINGS data handling, before any response was read) | 15:01:43 | ROI columns, per-session z-scoring, order | — |
| N71 (blend; BOLD Moments, GOD, THINGS-fMRI) | 15:47:19 | H300 blend ≥ max(own, crowd) at every k in ≥ 8/10, ≥ 4/5, ≥ 2/3; H301 the same within 0.02 | ✘ (6/10, 3/5, 1/3); ✘ (same counts) |
| N72 (LeBel) | 16:09:54 | H302 denoised own > own at k = 1 in ≥ 4/5; H303 denoised k₀ < own k₀ in ≥ 4/5; H304 denoised ≤ own + 0.02 at k = 5 in ≥ 4/5 | ✘ 0/5; ✔ 5/5; ✔ 5/5 |
| N73 (blend baselines; added in revision) | 16:47:09 | H305 the N71 weight beats w = 0.5 in mean d′ over k in ≥ 2/3 datasets; H306 an empirical-Bayes (GRIP-style) weight ≥ max(own, crowd) at every k in ≥ 14/18 people; H307 the empirical-Bayes weight beats w = 0.5 in ≥ 2/3 datasets | ✘ 1/3; ✘ 5/18; ✘ 1/3 |

- **Seen before.**
  - N69: the own, single-donor and crowd curves (LP25), and the output-reliability result (LP26).
  - N70 and N72: the N69 results. The trade predictions for THINGS-fMRI and LeBel were therefore written after seeing BOLD Moments and GOD.
  - N71: all curves; the blend had not been computed.
  - N73: N71's results.
- **Post hoc.** Bootstrap intervals, the comparisons with the single donor, the per-k blend counts, the A fits and the best fixed blend weight (an oracle chosen on the test curves; an upper bound only).
- **Deviation.** sub-03's THINGS metadata lack lSTS/rSTS columns. Under N70a's rule, these contribute no voxels for that person.

## Results

### Saturation and single trials

| Mean over people | k = 1: own / denoised / single donor / crowd | largest k: own / denoised / single donor / crowd | k₀ own → denoised (median) |
|---|---|---|---|
| LeBel (5), k ≤ 5 | 0.70 / 0.36 / — / 0.66 | 1.21 / 0.40 / — / 0.83 | 4.45 → 0.29 (5/5 smaller) |
| BOLD Moments (10), k ≤ 10 | 0.67 / 1.03 / 0.95 / 1.31 | 1.44 / 1.42 / 1.43 / 1.85 | 6.95 → 1.04 (10/10) |
| GOD (5, ensembles), k ≤ 35 | 0.67 / 0.74 / — / 0.79 | 1.32 / 1.23 / — / 1.25 | 3.59 → 1.88 (5/5) |
| THINGS-fMRI (3), k ≤ 12 | 0.71 / 0.90 / 0.83 / 0.91 | 1.63 / 1.32 / 1.35 / 1.39 | 7.76 → 1.42 (3/3) |

The sign counts carry the inference. The bootstrap intervals over people are descriptive; with 3–5 people they under-cover.

- **Denoised − own at k = 1:**
  - LeBel −0.34 (0/5 ahead; interval −0.45 to −0.23);
  - BOLD Moments +0.36 (10/10; +0.31 to +0.41);
  - GOD +0.07 (5/5; +0.04 to +0.10);
  - THINGS-fMRI per person +0.15, +0.19, +0.24 (3/3).
- **Denoised − own at the largest k:**
  - LeBel −0.80 (k = 5; 0/5);
  - BOLD Moments −0.02 (k = 10; 5/10 ahead; −0.10 to +0.07; level);
  - GOD −0.09 (k = 35; 2/5 ahead; −0.18 to 0.00; borderline);
  - THINGS-fMRI per person −0.41, −0.37, −0.13 (k = 12; 0/3).
- **Asymptote A.** The fitted A is lower in 5/5, 10/10, 4/5 and 3/3 people. In BOLD Moments the loss lies beyond the measured k ≤ 10, and in GOD it is borderline at the measured k, so the ceiling loss there rests mainly on the fitted A. In LeBel the denoised curve is nearly flat and much weaker (A 0.30–0.51 against own 1.46–1.99).
- **It behaves like a borrowed decoder** where single-donor curves exist (BOLD Moments, THINGS-fMRI). Against the mean single donor it is slightly ahead at k = 1 (+0.08, +0.07) and level at the largest k (−0.005, −0.02).
- **Output reliability.** Its outputs repeat much better across single repetitions, the LP26 signature of early saturation: median ρ₁ 0.50 in BOLD Moments against own 0.10. In THINGS-fMRI, own / single donor / denoised are 0.08 / 0.33 / 0.43, 0.08 / 0.36 / 0.50 and 0.05 / 0.26 / 0.33.
- **LeBel.** Denoising lowers d′ at every k, while the donors' own decoders still read the shared part better (crowd 0.66 at k = 1). We did not identify why. LeBel differs from the vision datasets in modality, units (autocorrelated TRs rather than item betas), targets, donor count and k range. The number of map samples does not order the gains (BOLD Moments 500 items +0.36, GOD 600 +0.07, THINGS-fMRI 4,320 +0.19, LeBel about 1,830 TRs −0.34).
- **Replication of LP25 in THINGS-fMRI (out of sample).** Single donors saturate sooner than own (k₀ 1.8–2.4 against 7.2–8.1; slope negative 3/3).

### Blends of own and crowd (N71, N73)

- **The k-dependent blend (N71).** Crowd weight w(k) = k₀/(k + k₀), with k₀ = (1 − ρ₁)/ρ₁ from the own decoder's output reliability.
  - This is label-free but transductive: it uses all repeated presentations of the test items, which a one-presentation user would not have.
  - At k = 1 the crowd weight is 0.78–0.95, so the k = 1 result is mostly the crowd.
  - Blend − better decoder, mean over people:
    - BOLD Moments +0.017, +0.027, +0.025, −0.001 (k = 1, 2, 5, 10);
    - GOD +0.031 at k = 1, rising to +0.063 at k = 3 and falling to −0.024 at k = 35;
    - THINGS-fMRI +0.015, +0.041, +0.070, +0.038, +0.015 (k = 1, 2, 3, 6, 12).
  - It is ahead at every k in 6/10, 3/5 and 1/3 (registered ✘).
- **Baselines (N73).** Mean d′ over k and people:

  | | own | crowd | w = 0.5 | w(k) | empirical Bayes | best fixed w (oracle) |
  |---|---|---|---|---|---|---|
  | BOLD Moments | 1.055 | 1.618 | 1.575 | 1.635 | 1.483 | 1.664 (w = 0.8) |
  | GOD | 1.075 | 1.097 | 1.176 | 1.168 | 1.166 | 1.176 (w = 0.5) |
  | THINGS-fMRI | 1.150 | 1.179 | 1.331 | 1.282 | 1.336 | 1.331 (w = 0.5) |

  - w(k) beats w = 0.5 only in BOLD Moments, where own is far weaker than the 9-donor crowd.
  - The empirical-Bayes weight is ≥ max(own, crowd) at every k in 5/18 people.
  - In the means, a plain 50/50 ensemble is ≥ max(own, crowd) at every k in GOD and THINGS-fMRI. Per person, it is ahead at every k in 3/5 and 1/3 (0/10 in BOLD Moments).
  - In short: average own and crowd when they are comparable at k = 1. The k-dependent weights add nothing beyond a 50/50 ensemble in GOD and THINGS-fMRI. In BOLD Moments w(k) beat 50/50 (+0.06), but not a fixed w = 0.8 chosen on the test curves.

## What this means

- **Denoising through other brains moves a decoder toward the borrowed curve.** In all four datasets it shortens the averaging curve. In the three vision datasets it bought single-trial accuracy; in story listening it did not, and the cause was not identified (map size and modality were not separated).
- **A ridge self-map did not reproduce the round trip (BOLD Moments, one penalty; LP25 `files/results/n60/n60_analyse_output.txt`, self_fix).**
  - A ridge self-map at the donors' penalty (LP25) lowered the own decoder's top without the single-trial gain (+0.03).
  - Passing the same responses through other people's brains bought the gain (+0.36) and, within the measured k ≤ 10, cost less (k = 10: −0.02 against −0.16 for the self-map). Its curve saturates sooner (k₀ 1.04 against 3.46).
  - This is consistent with, but does not establish, cross-person maps keeping a shared, repeatable part of the response.
- **The expected trade, now measured on the repetition axis.** A fixed cross-subject shrinkage tuned for single trials should help at small k and cost at large k: the bias–variance logic of group-regularised prediction (GRIP) and of alignment gains that shrink as a subject's own data grow (Thual et al. 2023). What is new here is the measurement across four datasets on the repetition axis.
- **Practical rule.** For single-presentation decoding in these vision datasets, cross-subject denoising or a crowd helps. With repetitions to average, the plain own decoder catches up:
  - level by k = 10 in BOLD Moments;
  - by k = 5–7 in GOD;
  - by k = 3–6 in THINGS-fMRI;
  - and leads at every k in LeBel.
  - Where own and crowd are comparable at one repetition, a plain average of the two is the simplest good choice.

## Prior work

- **Ravishankar, Toneva & Wehbe (2021).** Single-trial MEG denoised by predicting each person from others; decoding improved, with no averaging axis. We reproduce a single-trial gain in three vision datasets, add the behaviour under averaging, and find one dataset with no gain.
- **Cross-subject alignment into another subject's decoder.**
  - Ferrante et al. (2023): ridge alignment is best for this.
  - Thual et al. (2023): aligned out-of-subject decoders fall behind single-subject ones in high-data regimes, a ceiling cost on the training axis.
- **Test repetitions.** Banville et al. (2025): diminishing returns from averaging test repetitions, and from averaging cross-subject predictions.
- **Hyperalignment and individual tuning.** Hyperalignment models shared information carried in idiosyncratic topographies (Haxby et al. 2020). Individual fine-grained tuning is reliable and distinctive (Feilong et al. 2023). Our results are consistent with cross-person maps dropping part of that individual signal, but do not isolate it.
- **Shrinkage and ensembles across subjects.** GRIP (Lindquist et al. 2017) motivated the empirical-Bayes weight. Aggarwal et al. (2024) report across-subject ensembles that help mainly at few samples.
- **Our earlier results.** LP25 (borrowed decoders saturate sooner) and LP26 (output reliability ranks k₀).
- **Searches.** In five searches we found no study of cross-subject denoising measured on the repetition axis.

## Limits

- **One denoising construction.** Ridge maps through each donor and back, CV penalty, no partial mixing.
  - The own decoder is not retrained on denoised inputs. Part of the cost may be train/test mismatch (input-distribution shift) rather than lost individual information.
  - Plain shrinkage and information from other brains are not separated. LP26 put shrinkage at about a quarter of the ρ₁ gap, or 37% (26–45%) on the log-k₀ scale used here.
- **Few people.** 5, 10, 5 and 3; THINGS-fMRI is out of sample but has 3 people. Intervals over 3–5 people are descriptive.
- **Data budget.** The maps use half-B items the own decoder never saw.
- **Decoders and k.** Mostly contrastive MLPs at one seed. Few k values outside GOD; the BOLD Moments ceiling loss is an extrapolation and the GOD one borderline.
- **Repetitions span sessions.** Drift was small in GOD (LP26).

## Reproduce

From this folder (`pip install numpy scipy matplotlib`):

```
python files/code/summary_stats.py files/results
python files/code/n69_analyse.py files/results/n69/n69_bmd.json files/results/n57/n57_verdict.json files/results/n68/n68_69_god.json /tmp/n69.json
python files/code/n70_analyse.py files/results/n70/n70_run.json /tmp/n70.json
python files/code/n71_analyse.py files/results/n71/n71_bmd.json files/results/n71/n71_god.json files/results/n71/n71_things.json /tmp/n71.json
python files/code/n72_analyse.py files/results/n72/n72_lebel.json files/results/n58/n58_verdict.json /tmp/n72.json
python files/code/n73_analyse.py files/results/n73/n73_bmd.json files/results/n73/n73_god.json files/results/n73/n73_things.json /tmp/n73.json
python files/code/make_figure.py files/results files/figures/figure1.png
```

- **Printed outputs** are in `files/results/**/*_output.txt`.
- **Scripts that need the data:**
  - run scripts: `n69_bmd.py`, `n68_69_god.py` (also computes per-pair reliabilities for a separate study, N68), `n70_run.py`, `n71_*.py`, `n72_lebel.py` and `n73_*.py`;
  - preparation scripts: `n57_bmd_repeats.py`, `n61_god_prep.py`, `n61_targets.py`, `n70_things_prep.py`, `n70_targets.py`, `n50_prep.py`, `n54_extract.py` and `n59_extract.py`;
  - all read public OpenNeuro data; processed arrays are not shipped.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, pandas, h5py, fsspec, nibabel, Hugging Face Transformers (CLIP ViT-L/14 text encoder) and Matplotlib.

## References

- Borrowed fMRI decoders saturate sooner than own decoders under test averaging (2026). sci:sha256:0d9df04805ef34a940507b3a978e4f0463520c60667ddf57f17418914ede16f7.
- Output reliability ranks how fast fMRI decoders gain from averaged repetitions (2026). sci:sha256:fccefa33c9d61e824d49e4a93e10ffb44db91590af2ea162b85d08c812b52083.
- Ravishankar S., Toneva M., Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience; doi:10.3389/fncom.2021.737324.
- Ferrante M. et al. (2023). Through their eyes: multi-subject brain decoding with simple alignment techniques. arXiv:2309.00627.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Haxby J. V. et al. (2020). Hyperalignment: modeling shared information encoded in idiosyncratic cortical topographies. eLife 9, e56601; doi:10.7554/eLife.56601.
- Feilong M. et al. (2023). The individualized neural tuning model: precise and generalizable cartography of functional architecture in individual brains. Imaging Neuroscience; https://pmc.ncbi.nlm.nih.gov/articles/PMC11501089/.
- Lindquist M. A. et al. (2017). Group-regularized individual prediction: theory and application to pain. NeuroImage 145, 274–287; https://pmc.ncbi.nlm.nih.gov/articles/PMC5071107/.
- Aggarwal H., Al-Shikhley L., Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- LeBel A. et al. (2023), doi:10.1038/s41597-023-02437-z; Lahner B. et al. (2024), doi:10.1038/s41467-024-50310-3; Horikawa T., Kamitani Y. (2017), doi:10.1038/ncomms15037.
- Radford A. et al. (2021). Learning transferable visual models from natural language supervision. arXiv:2103.00020.
