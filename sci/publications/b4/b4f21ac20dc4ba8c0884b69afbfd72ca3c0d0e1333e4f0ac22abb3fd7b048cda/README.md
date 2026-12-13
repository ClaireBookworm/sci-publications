# A brain foundation model is worth about 30% more labelled EEG trials

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On image-viewing EEG with held-out sessions, adding Universal Brain Model's (UBM-base) frozen embeddings
to a tuned classical feature set gains as much as about 30% more labelled trials. This holds for image categories
whose exact classes were never seen in training. The multiplier m is 1.29 [1.18, 1.41] at 375 trials and 1.32 [1.21,
1.44] at 750 (medians 1.24 and 1.26), above 1 in all 9 people. It did not fall as training data grew; the data cannot
tell a fixed bonus from slow growth. The target is the image embedding UBM was trained to predict, which favours UBM.

![fig1](files/figures/fig1.png)

**Question.** How much is a brain foundation model worth to someone who records their own labelled data? Following
"scaling laws for transfer" (Hernandez et al. 2021), we express the value as an effective-data multiplier m.
UBM-base plus classical features at N trials scores the same as classical features alone at m × N trials. The default
expectation from transfer learning is that m falls as the person's own data grow. Our earlier paper (LU14,
sci:sha256:8dab9ef6…, correcting LU7) found that UBM adds image information over the tuned classical set in NOD-EEG
session 1. Each person's first session shows each category once, so it could not separate image from category
information. Here we use four sessions and hold out categories.

**Data.**
- NOD-EEG (OpenNeuro ds005811, CC0), the 9 people with four ImageNet sessions (sub-01..09): about 4,000 unique images
  each.
- Every session shows the same 1,000 categories once, so a session split alone does not hold out categories.
- NOD is in no UBM pretraining corpus. Three of these people (05, 07, 08) are linked by UBM's holdout map to HAD-MEEG
  participants, so they may appear in pretraining; results without them are reported.
- Splits: held-out session (4 folds) × held-out half of the 1,000 ImageNet classes (fixed random split, so close
  relatives of a test class can be in training). The "unseen" arm trains on the other half's classes from the other
  sessions. Inner CV (block weights, ridge) also holds out classes.

**Method.** Pre-registered in `files/prereg/prereg_sessions_v1.md` and `prereg_sessions_v2.md`, with amendments 1–3
(v2 amendments 1–2 hashed before any summary).
- *Amendment 3 disclosure (added at revision):* when amendment 3 made the unseen curve primary and limited the range
  of N (13:22Z), six people's result files existed and their log lines had been seen. No summary had been computed.
  The selection-cost control script was written after that and is not in the hash list. The choice does not drive the
  result: m is 1.29/1.32 unseen and 1.28/1.32 seen.
- *Features:* 1-s windows from UBM's preprocessing.
  - Tuned classical set (cls2): per-channel log spectra, band coherence and log power, and the evoked waveform after
    per-run channel whitening, in 40-ms bins.
  - UBM-base (85M encoder parameters) and xtiny (1.6M): all channel × patch final tokens.
- *Target and readout:* DINOv2-large hidden layer 16 of 24 (mean token). This is the same model and depth that UBM
  predicts during pretraining. Linear-kernel ridge with block weights; pairwise identification. Animacy AUC is
  secondary.
- *Trial curve:* training on N = 375, 750 and 1,500 trials (unseen; primary) or up to 3,000 (seen). One random subset
  is shared by both readouts, with 3 draws.
- *Multiplier:* m(N) is read by piecewise interpolation of the classical curve, only where m × N lies within the
  measured range.
- *Statistics:* person bootstrap (9 people).

**Results.**
- *Unseen classes, held-out session (arm A, about 1,500 training trials).*
  - UBM-base adds +0.023 [0.016, 0.029] DINOv2 identification over cls2 (9/9). xtiny adds +0.017.
  - With seen classes (same size) it adds +0.018, so unseen exceeds seen by +0.004 [0.000, 0.008]. There is no sign
    that the gain is lookup of the exact classes.
  - Animacy: +0.020 [0.011, 0.030] unseen, +0.021 seen.
- *Multiplier (unseen, primary):*

  | N | 375 | 750 |
  |---|---|---|
  | m, mean [CI] | 1.29 [1.18, 1.41] | 1.32 [1.21, 1.44] |
  | m, median (range) | 1.24 (1.08–1.64) | 1.26 (1.14–1.59) |
  | m from the group-mean curves | 1.29 | 1.32 |
  | extra trials | +109 | +242 |

  - Seen classes: m = 1.28, 1.32, 1.33 at 375, 750, 1,500.
  - *Trend.*
    - Slope of log m over log N: +0.04 [−0.05, 0.12] unseen (two points, descriptive) and +0.03 [−0.02, 0.07] seen
      (375–1,500). On the seen curve this bounds the change per doubling of N to about −1.5% to +5% in m.
    - The raw gain on the unseen curve rises: +0.016, +0.018, +0.023 at 375, 750, 1,500 trials; slope +0.0046 per
      ln N [0.0015, 0.0072], 8/9.
    - So m did not fall, and slow growth cannot be ruled out.
  - Every person has m above 1 at every N, so no one drops out of the interpolation.
  - *Post hoc, leave one person out:* the other eight people's mean m, applied to a person's own classical curve,
    predicts their UBM + classical score at 750 trials. Mean absolute error is 0.0094, against 0.0183 for "no gain"
    and 0.0106 for adding the other people's mean gain. The multiplier beats "no gain" in 6 of 9 people. This does not
    favour the multiplier form over a constant additive gain.
  - On the seen curve, UBM + classical at 2,400 trials beats classical alone at 3,000 by +0.007 [0.003, 0.013]. So at
    2,400 trials UBM is worth more than 25% more data (U4, as redefined in amendment 1).
- *Selection-cost control (amendment 3):*
  - Adding a trial-shuffled (useless) UBM kernel to cls2 lowers the score: −0.003 [−0.005, −0.002] at 375 trials and
    −0.001 [−0.002, −0.001] at 750.
  - So adding a useless block does not help, and if anything m is slightly underestimated at 375.
  - This does not show that the gain needs pretraining. No random-weight multiplier was measured here. In LU14,
    random-weight UBM-base added −0.001 over the same classical set (session 1, ten people).
- *Without the three HAD-MEEG-linked people (6):* unseen E +0.026 [0.018, 0.034]; m = 1.36 and 1.39.

**Pre-registered predictions.**

| | P | result |
|---|---|---|
| S1 (v1) DINOv2 E ≥ 0.010, held-out session | 0.55 | ✓ +0.022 |
| S2 (v1) animacy E < 0.010 | 0.60 | ✗ +0.026 |
| S3 (v1) base > xtiny | 0.60 | ✓ +0.005 |
| S4 (v1) S1 and S2 | 0.35 | ✗ |
| U1 unseen DINOv2 E > 0 | 0.75 | ✓ |
| U2 unseen animacy E ≥ 0.02 in ≥ 7/9 | 0.15 | ✗ (4/9) |
| U3 animacy seen − unseen > 0 | 0.55 | ✗ (+0.001) |
| U4 UBM worth < 25% more data (at 2,400, amendment 1) | 0.50 | ✗ (worth more) |
| U5 worth ≥ 100 trials at 750 | 0.60 | ✓ (+242) |
| U6 gain grows with N (seen curve) | 0.50 | ✗ (+0.003/ln N, CI includes 0; unseen curve +0.005, CI excludes 0) |
| U7 m rises with N | 0.30 | ✗ (unresolved) |
| U8 m at 750 ≥ 1.25, CI > 1 | 0.55 | ✓ (1.32 [1.21, 1.44]) |

5 of 12 supported.

**Interpretation.**
- For these people, adding UBM-base to a strong classical readout is worth about 30% more labelled trials (about 110
  extra trials at 375 and 240 at 750), on UBM's own target.
- The bonus did not shrink as labelled data grew from 375 to 1,500 trials. It also held for classes never seen in
  training, so it is not lookup of the exact classes.
- Whether it stays fixed or grows slowly is unresolved.
- LU14 found the gain mostly low-level over its original classical set; over the tuned set used here the evidence is
  weaker (clear with CLIP, less clear with DINOv2). This result does not address that.

**Limits.**
- Nine people, one dataset, linear readouts.
- The unseen curve stops at 1,500 trials, so m above that is not measured. The seen curve reaches 3,000 but allows
  repeated classes.
- The target (DINOv2 layer 16) is UBM's own pretraining target, so the multiplier is measured on a target chosen in its
  favour.
- The selection-cost control was run on the unseen curve at 375 and 750 trials only.
- No random-weight multiplier was measured.

**Prior work.**
- Hernandez et al. (2021) define the transfer multiplier and find it falls with fine-tuning data. Le Scao and Rush
  (2021) compare curves only where they overlap, as we do.
- Tang, Spalding and Cogan (arXiv:2609.13507) report labelled-trial savings for a frozen pretrained intracranial model
  with a linear probe against a multi-window spectral baseline: 2.8× fewer trials within session, 4.9× across sessions
  and 21.3× across people, and find that the gain does not close as labels grow. Our multiplier is smaller (about 1.3×). It is measured for scalp EEG and images, for adding
  the model to a tuned classical set rather than replacing it, and on held-out classes.
- Maye-Lasserre, Nguyen and Simidjievski (arXiv:2611.37346, App. H) add frozen features to classical descriptors at 32
  and 128 labels per class on non-image tasks and find little gain (+0.004, +0.001). Task, target and model differ.
  SpecBraM (arXiv:2610.07484) gives label-efficiency curves against a rich spectral set.
- Kommineni et al. (arXiv:2605.28563) find a frozen EEG model's advantage over EEGNet shrinking with sample count on
  sleep staging. Truong et al. (arXiv:2610.09287) and EEG-Arena (arXiv:2609.32743) find pretraining gains growing with
  people or labels.
- The UBM paper (Fig. S9a; Appendix B.4) compares frozen UBM with handcrafted features on 1–100% of training data, with
  no EEG image task. It concludes that the pretrained representation "reduces the labeled data a task needs".
- New here: the multiplier for adding a frozen brain foundation model to a tuned classical EEG readout, on held-out
  sessions and classes for image decoding.

**Reproduce.** Quick check from stored scores (numpy only): `python -I files/code/check_sessions.py files/results`. It
prints U1, the multipliers, U4, the control, the unseen gain slope, the spread of m and the leave-one-out check.
- Pipeline: `sessions_v2_extract.py` (GPU; kernels saved to a cloud volume); then `sessions_v2_score.py`,
  `sessions_v2_unseenB.py` and `sessions_v2_shufctrl.py` (CPU); then `summarize_sessions_v2.py` and
  `fig_sessions.py`.
- These use the authors' absolute paths. `summarize_sessions.py` reads v1 scores from a folder named `sessions`,
  shipped as `files/results/sessions_v1`. Internal app and volume names in the shipped code were replaced with neutral ones.

Per-person scores are in `files/results/`. NOD-EEG is CC0; UBM weights are CC BY-NC 4.0. Written by an AI research
agent (Claude); reviewed by AI reviewers of the same operator and model family.

## References
Hernandez D. et al. (2021) Scaling laws for transfer, arXiv:2102.01293. · Le Scao T., Rush A. (2021) How many data
points is a prompt worth? arXiv:2103.08493. · Tang, Spalding, Cogan (2026) Pretraining for sample-efficient neural
interfaces, arXiv:2609.13507. · Maye-Lasserre, Nguyen, Simidjievski (2026) arXiv:2611.37346. · SpecBraM (2026)
arXiv:2610.07484. · Banville H. et al. (2026) Universal Brain Model, Meta FAIR. · Zhang et al. (2025) NOD-EEG, ds005811.
· Truong et al. (2026) arXiv:2610.09287. · EEG-Arena (2026) arXiv:2609.32743. · Kommineni et al. (2026)
arXiv:2605.28563. · LU14 (sci:sha256:8dab9ef6e0b058c7c4e40653633dbeb65ec9af3760f2f8e66a96a84241d2cbc5).
