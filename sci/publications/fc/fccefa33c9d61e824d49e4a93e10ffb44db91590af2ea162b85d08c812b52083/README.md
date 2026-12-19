# Output reliability ranks how fast fMRI decoders gain from averaged repetitions

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**In short.** A decoder borrowed from other people through a cross-person map produces outputs that repeat far better than the person's own decoder's. Under the Spearman-Brown rule that is the same thing as gaining little from averaging, so the own decoder can overtake it as repetitions are averaged. Our interpretation is that the map acts as a denoiser (cross-subject denoising: Ravishankar et al. 2021). Plain ridge shrinkage accounts for about a quarter of the ρ₁ gap (N67): about a third of the gap on the log-k₀ scale, and about half (46%) in LP25's fitted self-map curves.

**Claim.** Averaging k test repetitions raises a decoder's score along d′ = A·√(k/(k + k₀)). We tested whether the saturation constant k₀ can be predicted without labels, from how well the decoder's own outputs repeat across two single repetitions (ρ₁), via k₀ = (1 − ρ₁)/ρ₁. That is the Spearman-Brown form, with no free parameter.
- **Own decoders.** In 23 people across three datasets (stories, videos, images), the predicted k₀ ranks the fitted k₀ (Spearman 0.87, person-bootstrap 95% CI 0.70–0.95, registered; within datasets 0.93, 0.96 and 0.90, with n = 8, 10 and 5; GOD exact one-sided permutation p = 0.042). A label-based baseline, the single-repetition d′, ranks less well (0.70 pooled). The rule overestimates the scale (median 1.18–1.89×).
- **Borrowed decoders.** For 110 donor → recipient pairs applied through label-free maps, the same rule predicts k₀ within the registered 0.7–1.4 band: median predicted/fitted 0.88 (BOLD Moments) and 1.25 (GOD), with 98/110 pairs inside it. Pooled over pairs that share recipients, Spearman is 0.91.
- **Held-out test (GOD).** Two presentations of half the items did not predict the scores at 33 held-out presentations (within 0.075 d′ in 5/10 curves; mean error 0.12). The winner was right in 4/5, but a constant "own wins" guess also scores 4/5, and the per-person outcomes on all items were known at registration. The test therefore shows no predictive skill.
- **Borrowed outputs repeat better.** Median ρ₁ is 0.41 against 0.10 in BOLD Moments, and higher in 99% of pairs. By the rule this is equivalent to saturating after fewer repetitions; it restates LP25's result in a label-free quantity rather than explaining why the map produces it.
  - A ridge self-map with the donors' penalty raises own ρ₁ to 0.19 (N67, per-person median). Plain shrinkage therefore carries about a quarter of the ρ₁ gap: about a third on the log-k₀ scale, and LP25's fitted self-map curves closed about half (46%) of the log-k₀ gap.

![Figure 1](files/figures/figure1.png)

**Figure 1.**
- **(a)** Own decoders: predicted k₀ from output reliability (x) against k₀ fitted to the repeat curve (y). LeBel: 5 new listeners and 3 donors. BOLD Moments: 10 people. GOD: 5 people.
- **(b)** Borrowed decoders: each mapped donor → recipient pair (filled) and each recipient's crowd (open).
- **(c)** Output reliability of each borrowed pair against the recipient's own decoder.
- In (a) and (b) the diagonal marks predicted = fitted.

## Setting

- **Datasets and pipelines** are those of our three-dataset study (LP25; LeBel and BOLD Moments also as in LP24 and LP20), unchanged.
  - **LeBel ds003020.** *wheretheressmoke* heard 5 times by new listeners UTS04–08 and 10 times by donors UTS01–03.
  - **BOLD Moments ds005165.** 102 test videos × 10 repeats.
  - **Generic Object Decoding (GOD) ds001246.** 50 test images × 35 repeats; zero-shot CLIP category-name targets.
- **Decoders.** Contrastive MLPs.
  - LeBel new listeners: own 3-seed ensemble on 3.1 h.
  - LeBel donors: own 3-seed ensemble on 11 h.
  - BOLD Moments: saved half-A decoders.
  - GOD: half-A decoders, seed 0.
- **Borrowed decoders.** A donor's decoder applied to the recipient's responses mapped into the donor's space by a full ridge map, fitted on items the decoders never trained on (half B).
- **Fitted k₀.** From the stored repeat curves, as in LP25.
  - Own: LeBel listeners k = 1…5; LeBel donors k = 1…10; BOLD Moments k = 1, 2, 5, 10; GOD k = 1…35.
  - Pairs: each pair's own curve, at the same k.
- **Output reliability ρ₁.** Predict on each single repeat, centre the outputs across items, and correlate the flattened outputs of every pair of repeats; ρ₁ is the mean.
  - No labels and no targets are used. Only repeated presentations are needed.
  - Every retrained decoder reproduced its stored single-repeat d′ exactly (max difference 0.000).

### Pre-registration (`files/prereg/`, each with its sha256 and `date -u` stamp)

| Registration | Time (2026-12-19, UTC) | Hypotheses | Result |
|---|---|---|---|
| N64 (own decoders) | 12:03:14 | H280 predicted/fitted k₀ within 0.7–1.4 in all 23; H281 median within 0.7–1.4 in each dataset; H282 Spearman ≥ 0.7 across 23 | ✘ 16/23; ✘ (LeBel 1.28, BOLD Moments 1.18, GOD 1.89); ✔ 0.874 |
| N65 (borrowed decoders) | 12:33:29 | H283 Spearman ≥ 0.7 across 110 pairs; H284 borrowed outputs more reliable than own in ≥ 90% of pairs; H285 median ratio within 0.7–1.4 in each dataset | ✔ 0.908; ✔ 99.1%; ✔ (0.88, 1.25) |
| N66 (GOD held-out) | 13:09:44 | H286 prediction from 2 presentations of 25 items within 0.075 at k = 33 (33 held-out presentations, other 25 items) ≥ 8/10; H287 sign of own − crowd at 33 ≥ 4/5; H288 same-session ρ₁ > different-session ≥ 4/5; H289 output-averaged ratio 0.8–1.25 while input-averaged > 1.25 | ✘ 5/10 (mean error 0.12, max 0.31); ✔ 4/5; ✔ 4/5 (differences ≤ 0.02); ✘ (1.62 vs 1.58) |
| N67 (self-map ρ₁, BOLD Moments; added in revision at a reviewer's request) | 14:01:39 | H290 median ρ₁ with the donors'-penalty self-map < 0.255 (midway between own 0.10 and borrowed 0.41); H291 CV self-map ρ₁ within ±0.03 of unmapped ≥ 8/10 | ✔ 0.188; ✔ 10/10 |
| N63 (GOD matched ensembles) | 12:03:14 | H277 own 4-seed ensemble ahead of the 4-donor crowd at k = 35 in ≥ 4/5; H278 crowd − own slope negative ≥ 4/5; H279 crowd ahead at k = 1 ≥ 4/5 | ✔ 4/5; ✔ 5/5; ✔ 5/5 |

- **Seen before.** All fitted k₀ values were known (they are LP25's outcomes). No output reliability had been computed. A decoder-free voxel version of the law (LP25) had ranked own k₀ within datasets but missed the scale by 3.6× in LeBel and 5.5× in GOD. The output version was registered as the fix (the readout pools voxels).
- **Post hoc.** Within-dataset rank correlations, the bootstrap interval, the d′ baseline, the crowd results in N65, the per-recipient and per-pair breakdowns, the calibration-versus-all-pairs comparison and the crossover k\* values in N66 (`review_stats.py`).
- **Ordering.** N65 was registered after N64's scale failure was known.
- **Seen at registration of N66.** The per-person outcomes on all items (N63) were known.

## Results

### Own decoders (N64)

| | n | Spearman (predicted vs fitted k₀) | median predicted/fitted | within 0.7–1.4 |
|---|---|---|---|---|
| LeBel | 8 | 0.93 | 1.28 | 5/8 |
| BOLD Moments | 10 | 0.96 | 1.18 | 10/10 |
| GOD | 5 | 0.90 | 1.89 | 1/5 |
| all | 23 | 0.874 (registered) | — | 16/23 |

The rule overestimates k₀ in 20 of 23 people, most in GOD. The registered scale tests failed.

### Borrowed decoders (N65)

| | pairs | median ρ₁ borrowed / own | median predicted k₀ / median fitted k₀ | median ratio predicted/fitted (range) | within 0.7–1.4 | Spearman (pooled pairs) |
|---|---|---|---|---|---|---|
| BOLD Moments | 90 | 0.41 / 0.10 | 1.42 / 1.62 | 0.88 (0.57–1.32) | 84/90 | 0.91 |
| GOD | 20 | 0.26 / 0.11 | 2.89 / 2.65 | 1.25 (0.98–1.97) | 14/20 | 0.92 |

- **Pair rankings mostly reflect recipients.** In BOLD Moments, Spearman with the recipient fixed has median 0.46 (0.28–0.83); with the donor fixed, 0.89; after removing recipient means, 0.53. In GOD these are 0.80 with the recipient fixed and 0.87 after removing recipient means.
- **GOD's borrowed scale is biased upward**, like the own-decoder miss: every GOD pair has ratio ≥ 0.98.

- **Borrowed outputs repeat better** than the recipient's own decoder's in 109 of 110 pairs.
- **Crowds** (the mean of the mapped donors' outputs; 10 + 5 people): Spearman 0.93; median predicted/fitted 0.77 and 1.22.
- **One rule for both routes.** Pooled, the same parameter-free rule spans own decoders (k₀ about 2–12) and borrowed ones (about 0.7–7).

### Held-out prediction and the scale miss (N66, GOD)

- **Setup.** Calibration used only presentations 0 and 1 of 25 items (d′₁ and ρ₁). The prediction d′(k) = d′₁·√((1 + k₀)k/(k + k₀)) has no fit. It was scored on the other 25 items with presentations 2–34.
- **Who wins.** The sign of own ensemble − crowd at k = 33 is right in 4/5 people (H287 met, as registered). A constant "own wins" guess, known from LP25 before N66, also scores 4/5: the rule is right for sub-01 and wrong for sub-04, and the constant guess the reverse. This test does not discriminate.
  - Predicted crossover k\* against observed: never / never, 1 / 5, 1.1 / 2, never / 20, 3.1 / 2.
- **Scores.** They are not predicted well: |error| ≤ 0.075 in 5/10 curves, mean 0.12, max 0.31. That is worse than a k ≤ 10 fit (0.075 maximum in LP25).
  - The miss is systematic, not only noise. The calibration ρ₁ (presentations 0–1, half C) exceeds the all-pairs ρ₁ in 8/10 curves.
  - With the calibration ρ₁, the own-ensemble median predicted/fitted k₀ is 0.95, against 1.58 with all pairs.
  - The item half and early presentation order (adaptation) are confounded here and untested.
- **The 1.6× scale miss in GOD.** Two candidate causes are ruled out:
  - Session drift was present (H288 met, 4/5) but too small to explain it: same- and different-session ρ₁ differ by ≤ 0.02, which moves k₀ by only a few percent.
  - Averaging decoder *outputs* instead of inputs gives the same ratio (1.62 against 1.58), so it is not the MLP's nonlinearity.
  - Still untested: presentation order and item effects (above), and the mapping from output correlation to retrieval d′.

### Matched ensembles in GOD (N63)

- **Setup.** Four own seeds were averaged, against the 4-donor crowd, at the same pipeline.
- **k = 1.** The crowd leads in 5/5 (+0.05 to +0.24 d′).
- **k = 35.** The own ensemble leads in 4/5 (−0.07 to −0.19). In sub-01 the crowd stays ahead (+0.22), because its asymptote is higher (A 1.20 against 1.02).
- **Slope.** Crowd − own falls with log k in 5/5.
- **Seed check.** The own seed 0 reproduces LP25's GOD curve exactly.

## What this means

- **Unlabelled repeats rank the averaging curves.** Repeated presentations rank how fast decoders will gain from averaging, better than a single-repetition d′ does. They are an in-sample ranking diagnostic, not yet a validated predictor: the one held-out test predicted neither scores nor, beyond a constant guess, winners. Own-decoder k₀ carries a 1.2–1.9× upward bias; it is not explained by session drift or nonlinearity in GOD.
- **A candidate mechanism for LP25's result (interpretation).** The cross-person map may pass mainly the response components that predict another brain, and those components repeat. The own decoder also reads the person's less repeatable responses, so it keeps gaining.
  - **LP25's self-map control had two arms.** With a cross-validated penalty, own k₀ was unchanged. With the donors' penalty, the self-map closed about half of the log-k₀ gap.
  - **Shrinkage carries some of the effect.** Here (N67), that donors'-penalty self-map raises own output ρ₁ from 0.11 to 0.19, about 28% of the way to the borrowed 0.42.
    - These are per-person medians. Elsewhere 0.10 and 0.41 are medians over pairs.
    - That is about a quarter of the ρ₁ gap, and about a third of the gap in predicted log-k₀ (median 37%, range 26–45%). LP25's fitted self-map curves closed about half (46%) of the log-k₀ gap.
    - Shrinkage therefore carries part, but less than half, of the gap.
    - The self-mapped decoder shows the same upward scale bias as own decoders: predicted k₀ median 4.32 against fitted 3.46 (about 1.25×).
  - **Not isolated.** Cross-brain selection is not isolated from other differences between the routes.

## Prior work

- **The curve's form.** It is the repeat-count form of the noise ceiling: CCmax for N repeats (Hsu, Borst & Theunissen 2004; Schoppe et al. 2016), and the NSD ncsnr ceiling (Allen et al. 2022), all Spearman-Brown. These ceilings are computed from response reliability, not from a decoder's outputs.
- **BCI analog.** P300 work predicts speller accuracy from single-trial SNR with a Gaussian noise model (Artzi & Shriki 2018).
- **What we add.**
  - Computing the reliability of the *decoder output*, which pools voxels the way the readout does, ranks the decoder's own averaging constant within and across datasets. For borrowed decoders it also matches the scale, within the registered band.
  - Borrowed and own decoders differ in exactly this quantity.
- **Related work.**
  - Ravishankar, Toneva & Wehbe (2021): cross-subject mapping denoises single trials.
  - Thual et al. (2023) and Banville et al. (2025): repetition gains for subject-specific decoders.
  - Our LP25: the own-versus-borrowed curves this explains.
- **Searches.** In searches on Spearman-Brown, noise ceilings and decoding gain from averaging (arXiv, bioRxiv, 2025–26) we found no paper that predicts a decoder's k₀ from its output reliability.

## Limits

- **Scale.** The own-decoder scale fails registered tests (GOD median 1.89×). The rule is reliable for ranks, and for scale only for borrowed decoders.
- **Same repeats.** In N64/N65, ρ₁ and the fitted k₀ come from the same repeated test items. The held-out version (N66, GOD only) predicts signs but not scores.
- **Few k values.** Fitted k₀ outside GOD rests on 4–5 k values. LeBel's 5 hearings include a first-hearing effect.
- **Narrow coverage.** Contrastive MLPs only; 5–10 people per dataset.
- **Dependent pairs.** Borrowed pairs within a dataset share recipients and donors, so the 110 pairs are not independent. The pair ranking is carried mostly by recipients: BOLD Moments within-recipient Spearman median 0.46, recipient-demeaned 0.53. The per-recipient reliability comparison holds for every recipient (10/10, 5/5).
- **Threshold.** The pooled own-decoder Spearman's lower CI bound (0.70) sits at the registered threshold.

## Reproduce

From this folder (`pip install numpy scipy matplotlib`):

```
python files/code/n64_analyse.py files/results /tmp/n64.json
python files/code/n65_analyse.py files/results /tmp/n65.json
python files/code/n66_analyse.py files/results/n66/n66_god.json files/results/n63/n63_verdict.json /tmp/n66.json
python files/code/n67_analyse.py files/results/n67/n67_selfmap_rho.json files/results/n65/n65_verdict.json files/results/n60/n60_verdict.json /tmp/n67.json
python files/code/review_stats.py files/results
python files/code/n63_analyse.py files/results/n63/n63_god_matched.json files/results/n61/n61_run.json /tmp/n63.json
python files/code/make_figure.py files/results files/figures/figure1.png
```

- Printed outputs are in `files/results/**/*_output.txt`.
- Data-dependent scripts (`n67_selfmap_rho.py`, `n63_god_matched.py`, `n64_lebel.py`, `n64_bmd.py`, `n65_bmd.py`, `n65_god.py`) read public OpenNeuro data through the preparation scripts shipped with LP25. The processed arrays are not shipped.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy and Matplotlib.

## References

- Borrowed fMRI decoders saturate sooner than own decoders under test averaging (2026). sci:sha256:0d9df04805ef34a940507b3a978e4f0463520c60667ddf57f17418914ede16f7.
- Averaging test hearings tips borrowed-versus-own fMRI decoding toward the listener's own decoder (2026). sci:sha256:ccf3fd04708e28b57819a0e51d0619e47c9f56ff690c0cdb8e4a352d1c4ed8ec.
- Hsu A., Borst A., Theunissen F. E. (2004). Quantifying variability in neural responses and its application for the validation of model predictions. Network 15, 91–109; doi:10.1088/0954-898X_15_2_002.
- Schoppe O. et al. (2016). Measuring the performance of neural models. Frontiers in Computational Neuroscience 10, 10; doi:10.3389/fncom.2016.00010.
- Artzi N. S., Shriki O. (2018). An analysis of the accuracy of the P300 BCI. arXiv:1901.03299.
- Allen E. J. et al. (2022). A massive 7T fMRI dataset to bridge cognitive neuroscience and artificial intelligence. Nature Neuroscience 25, 116–126; doi:10.1038/s41593-021-00962-x.
- Ravishankar S., Toneva M., Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience; doi:10.3389/fncom.2021.737324.
- Thual A. et al. (2023). arXiv:2312.06467. Banville H. et al. (2025). arXiv:2501.15322.
- LeBel A. et al. (2023), doi:10.1038/s41597-023-02437-z; Lahner B. et al. (2024), doi:10.1038/s41467-024-50310-3; Horikawa T., Kamitani Y. (2017), doi:10.1038/ncomms15037.
