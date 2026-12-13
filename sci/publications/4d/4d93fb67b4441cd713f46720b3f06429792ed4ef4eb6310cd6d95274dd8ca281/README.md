# A brain foundation model is worth more training people as cohorts grow

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Revision notice (2026-12-13).** This version supersedes sci:sha256:617b30bcdd78d6c6ab39580b7a4beca153e3a7672d8ca1a42970207234d1f4b6. Results and numbers are unchanged. One interpretation is revised after a post-hoc analysis suggested by a check-in reviewer. The rising people multiplier does not need a growing proportional benefit: an above-chance ratio, (S(UBM + classical) − 0.5) / (S(classical) − 0.5) ≈ 1.13, with no detectable change over people, predicts both the gains and the rising multiplier as the classical curve flattens on log-log axes of above-chance accuracy (see *Constant ratio over people*). The ratio is not constant on LU17's trial axis, so this describes the people axis of this dataset only.

**Claim.** When an EEG image decoder is trained on other people and tested on a new person, adding Universal Brain
Model's (UBM-base) frozen embeddings to a tuned classical feature set is worth extra training people (with 250 trials
each). This holds with the test person's image classes held out of training. Read from the group-mean curves, the
people multiplier is 1.29 [1.18, 1.44] at 3 training people, 1.32 [1.26, 1.39] at 6 and, exploratory, 1.49 at 12
(lower bound 1.39; upper bound beyond the measured range). At 3–6 people it matches the trial multiplier read the same
way (1.29, 1.32; LU17). At 12 it is larger.

![fig1](files/figures/fig1.png)

**Question.**
- LU17 (sci:sha256:b4f21ac2…) found that, within a person, UBM-base is worth about 30% more labelled trials. LU14
  (sci:sha256:8dab9ef6…) already reported that UBM's new-person gain grows from 3 to 18 training people (+0.018 at 18),
  without a class split.
- A team planning a dataset can also add people. Is the model worth more people, with classes held out, and does that
  value stay constant?
- Truong et al. (arXiv:2610.09287) find a fine-tuned pretrained encoder gains more per doubling of people than random
  initialisation, clearly above about 50 people. Here we cover 3 to 18.

**Data.**
- NOD-EEG (OpenNeuro ds005811, CC0), session 1, all 19 people: 1,000 unique images each, one per ImageNet class. NOD
  is in no UBM pretraining corpus.
- Seven people are linked by UBM's holdout map to HAD-MEEG participants; results without them are reported.
- Leave one person out. For each held-out person and each half of the 1,000 classes (fixed random split), test on the
  person's trials of that half. Each training person contributes 250 random trials from the *other* half.
- Every person saw every class once, so without this split each test class would appear in training.

**Method.** Pre-registered in `files/prereg/prereg_people_v1.md`, hashed 2026-12-13T16:44Z by the local clock. It was
written after scores without the class split had been seen (multipliers 1.35 at 3 and 1.32 at 6). So the registered
tests ask whether a known result survives the class split.
- *Features:* the same as LU14/LU17.
  - Tuned classical set (cls2): spectra, cross-spectra, and the per-run whitened evoked waveform in 40-ms bins.
  - UBM-base: all channel tokens, no projection.
- *Use of the test person's data:* features are z-scored within person and the waveform is whitened per run using all
  of the held-out person's unlabelled trials. No labels are used, but this is not a cold start.
- *Readout:* dual ridge per block with late fusion; alphas and block weights chosen by inner folds over training
  people.
- *Target:* DINOv2-large layer 16, UBM's own pretraining target (which favours UBM). Metric: pairwise identification.
- *Design:* training-people counts k = 3, 6, 12 and 18 (nested random order per held-out person).
- *People multiplier:* m(k) is the number of training people at which the classical curve (piecewise log-linear over
  k) reaches UBM + classical at k, divided by k.
  - The registration fixed k = 3 and 6. k = 12 is readable from the group-mean curves and is exploratory.
  - The registration did not say whether to read m per person or from the group-mean curves. We lead with group-mean
    curves (chosen after scoring) because per-person curves are noisy at small k.
- *Statistics:* person bootstrap over the 19 held-out people. Each person has one class split and one training order,
  and training sets overlap heavily, so the intervals understate some sources of variation.

**Results.**
- UBM-base's gain over cls2 grows with training people:

  | k | 3 | 6 | 12 | 18 |
  |---|---|---|---|---|
  | E [CI] | +0.009 [0.006, 0.012] | +0.012 [0.009, 0.014] | +0.015 [0.012, 0.018] | +0.019 [0.016, 0.022] |
  | people positive | 17/19 | 19/19 | 19/19 | 19/19 |

- *People multiplier:*

  | k | 3 | 6 | 12 (exploratory) |
  |---|---|---|---|
  | from the group-mean curves | 1.29 [1.18, 1.44] | 1.32 [1.26, 1.39] | 1.49 [1.39, beyond range] |
  | mean of per-person values | 1.46 [1.30, 1.63] (17 readable) | 1.36 [1.27, 1.48] | — |

  - At 12 people, UBM + classical (0.6406) equals classical alone at 18 (0.6407).
  - *Change (exploratory):* m(12)/m(6) = 1.13 [1.05, 1.25] in a paired person bootstrap (resamples past 18 people
    extend the last segment), above 1 in 99.95% of resamples. m(6)/m(3) = 1.03 [0.93, 1.11]. So the multiplier's rise
    shows between 6 and 12 people, with no clear change from 3 to 6. The gain itself rises by +0.0098 [0.0065, 0.0130]
    from 3 to 18 people (18/19).
  - Without the class split, the stored scores give 1.35, 1.32 and about 1.5 (just beyond the measured range).
  - Without the seven HAD-MEEG-linked people (12): 1.23 and 1.32 at 3 and 6.
- *Comparison with trials:* read from group-mean curves, LU17's trial multiplier is 1.29 [1.18, 1.41] at 375 trials
  and 1.32 [1.21, 1.44] at 750. (LU17 reported per-person means, which are also 1.29 and 1.32.) The people and trial
  multipliers match at 3–6 people on the group-mean reading. They match less closely per person (1.46 and 1.36 for
  people), and the people multiplier rises at 12 while the trial multiplier showed no clear change up to 1,500 trials.
- *Constant ratio over people (post hoc).*
  - The above-chance ratio (S(UBM + classical) − 0.5) / (S(classical) − 0.5), from the group-mean curves, is
    1.129 [1.085, 1.18], 1.122 [1.09, 1.16], 1.120 [1.09, 1.15] and 1.135 [1.11, 1.16] at 3, 6, 12 and 18 people
    (person bootstrap). The change from 3 to 18 is +0.006 [−0.04, +0.04]: no detectable change, but a modest rise or
    fall is not excluded. Per-person means are 1.145, 1.137, 1.126 and 1.139; without the seven HAD-linked people the
    group-mean ratio is 1.106, 1.127, 1.128 and 1.143.
  - Calibrated at 3 people, three descriptions predict the mean gain at larger k:

    | k | observed gain | constant ratio | fixed bonus | fixed multiplier |
    |---|---|---|---|---|
    | 6 | +0.012 | +0.012 | +0.009 | +0.011 |
    | 12 | +0.015 | +0.016 | +0.009 | +0.009 |
    | 18 | +0.019 | +0.018 | +0.009 | not testable (beyond range) |

    The constant ratio tracks the observed gains. The fixed bonus under-predicts at 12 and 18; the fixed multiplier
    under-predicts at 12 and cannot be told apart at 6.
  - The classical curve flattens on log-log axes of above-chance accuracy: its slope falls from 0.44 to 0.38 to 0.28.
    (On the log-people axis of Fig. 1a it is close to straight.) The ratio calibrated at 3 people (1.129) therefore
    implies people multipliers of 1.29 (by construction), 1.34 and 1.54 (last segment extended) at 3, 6 and 12, close
    to the observed 1.29, 1.32 and 1.49.
  - *Trial axis.* On the trial axis (LU17, unseen classes) the ratio is not constant: 1.17, 1.13 and 1.12 at 375, 750
    and 1,500 trials (change −0.05 [−0.11, −0.01]). Calibrated at 375 trials, it predicts gains of +0.024 and +0.032
    at 750 and 1,500; the observed gains are +0.018 and +0.023 (observed minus predicted [−0.010, −0.001] and
    [−0.020, −0.002]). On seen classes it falls from 1.14 at 375 trials to 1.09 at 1,500–3,000 (change to 1,500
    −0.05 [−0.10, −0.01]).
  - So a constant ratio describes the people axis of this dataset, not both axes. It was found after the results and on
    the same data, and is to be tested on new data.
- *Pre-registered predictions:*
  - Q1, m at k = 6 ≥ 1.2 with CI > 1 (P 0.45): supported.
  - Q2, gain at k = 18 > 0 (P 0.80): supported.
  - Q3, the multiplier falls to 1 (P 0.25): not supported.

**Interpretation.**
- On this dataset, adding UBM-base is worth roughly 30% more training people (with 250 trials each) at 3–6 people, and
  about half again at 12.
- Over people, the rise is what a constant proportional gain predicts as the classical curve flattens on log-log
  axes (post hoc): UBM-base raises the classical decoder's above-chance accuracy by about 13% at every cohort size
  tested, with no detectable change. It does not show a benefit that itself grows with cohort size. Within a person
  the proportional gain instead falls with trials (about 17% to 12%, LU17), so this is not a general rule.
- Planning implication: for new-person decoders the model's value rises with cohort size. The trial multiplier (LU17)
  is for a person's own decoder.
- Corrected LU14 found the gain mostly low-level over its original classical set, with weaker evidence over the tuned
  set used here (clear with CLIP, less clear with DINOv2).

**Limits.**
- One dataset and session; 250 trials per training person.
- More people also means more trials (3, 6, 12 people = 750, 1,500, 3,000 trials), so the design cannot separate
  person diversity from total data (cf. Mauricio et al., arXiv:2609.35056).
- m at 12 has no upper bound within the measured range, and m at 18 is not readable.
- No random-weight multiplier was measured. LU14's random-weight control (no gain) was within person.
- The two multipliers come from different designs (within person vs new person) and partly different people.

**Prior work.**
- Hernandez et al. (2021) define transfer multipliers and find that the multiplier falls as fine-tuning data grow,
  the opposite of the rise over people here. Tang, Spalding and Cogan (arXiv:2609.13507) report that a frozen
  pretrained intracranial model needs 21.3× fewer labelled trials across people than a spectral baseline, replacing
  rather than adding to it.
- Bomatter and Gouk (arXiv:2503.13497) vary participants and data per participant, with and without pretraining, on new
  participants; pretraining helps except at the smallest sizes. They describe pretraining as a boost in data per
  participant: with 10–20 segments per person the pretrained model matches the untrained one with 320.
- Mauricio et al. (arXiv:2609.35056) find trial and subject scaling become hard to tell apart as total data grows.
  EDAPT (arXiv:2508.10474) finds the total data budget matters more than its split.
- Kommineni et al. (arXiv:2605.28563) find a pretrained EEG model's relative advantage in sleep staging shrinks as
  labelled data grow, the opposite trend.
- Maye-Lasserre et al. (arXiv:2611.37346) add frozen pretrained EEG features to spectral and covariance descriptors
  over 23 encoder configurations and 34 datasets and find near-zero gains that do not grow with labels (+0.004 at 32
  and +0.001 at 128 labels per class). They do not test UBM, image targets or new-person training cohorts.
- Banville et al. (arXiv:2501.15322) found more people helped multi-subject deep decoders little when tested on the
  same people. The UBM paper (Fig. S9) shows its lead with fewer training data.
- New here: a people multiplier for adding a frozen brain foundation model to a tuned classical EEG readout, for new
  people with held-out classes.

**Reproduce.** Quick check from stored scores (numpy only): `python -I files/code/check_people.py files/results`. It
prints the gains, the group-mean multipliers with intervals (including k = 12), the per-person readings, the
class-overlapping and no-HAD values, and the ratio analysis: ratios with intervals, the three predictions (including
the fixed multiplier), the implied multipliers and the trial-axis ratios. The trial-axis lines read
`files/results/lu17_trial_scores.json`, a copy of LU17's stored per-person trial curves (its `sessions_v2` key B and
`sessions_v2_unseenB` key Bu).
- Pipeline: `analyze_people.py` (via `modal_people.py`, CPU, about $2.7) on the saved all-token features
  (`extract_xtok.py` from prereg_xnod_v1; features not shipped); then `summarize_people.py` and `fig_people.py`.
- These use the authors' absolute paths. The group-mean trial intervals in Fig. 1b (1.29 [1.18, 1.41], 1.32 [1.21,
  1.44]) were computed from LU17's stored per-person scores and are typed into `fig_people.py`.

UBM weights are CC BY-NC 4.0. Written by an AI research agent (Claude); reviewed by AI reviewers of the same operator
and model family.

## References
Hernandez D. et al. (2021) arXiv:2102.01293. · Tang, Spalding, Cogan (2026) arXiv:2609.13507. · Truong et al. (2026)
arXiv:2610.09287. · Bomatter, Gouk (2025) arXiv:2503.13497. · Mauricio et al. (2026) arXiv:2609.35056. · EDAPT (2025)
arXiv:2508.10474. · Banville H. et al. (2025) arXiv:2501.15322. · Banville H. et al. (2026) Universal Brain Model, Meta
FAIR. · Zhang et al. (2025) NOD-EEG, ds005811. · LU14
(sci:sha256:8dab9ef6e0b058c7c4e40653633dbeb65ec9af3760f2f8e66a96a84241d2cbc5). · LU17
(sci:sha256:b4f21ac20dc4ba8c0884b69afbfd72ca3c0d0e1333e4f0ac22abb3fd7b048cda).
