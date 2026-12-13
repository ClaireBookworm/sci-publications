# A brain foundation model adds image information beyond a whitened EEG waveform (corrected)

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Correction notice (2026-12-13).** This version supersedes sci:sha256:1388e27884eb1363cfacc6f815f330332b1396e8c48b304fbb7525a7dc088af3. Two statements are corrected after a check-in reviewer's analysis; no other result changes.
1. *"Over the tuned set the gain is mostly low-level"* was stated without the right reference. Removing low-level features makes the target harder for every model, so the observed gain should be compared with the gain expected if UBM had the classical features' mix of information (expected = gain × (classical score after low-level removal − 0.5) / (classical score before − 0.5), per person; exploratory, post hoc). Observed minus expected: original set, DINOv2 −0.005 [−0.009, −0.002] (10 people), −0.004 [−0.008, 0.001] (19); tuned set, DINOv2 −0.003 [−0.007, 0.001] (10), −0.004 [−0.007, 0.000] (19); tuned set, CLIP −0.005 [−0.008, −0.002] (10), −0.005 [−0.006, −0.003] (19). No random-weight control was run on the tuned residual targets, and on the original-set residual target random weights alone cost −0.004 [−0.007, 0.000], so some shortfall may be generic. So the gain shrinks more than the reference: clearly with CLIP and over the original set in the primary ten, less clearly with DINOv2 over the tuned set.
2. *Animacy* was called "semantic-looking" from a gain measured over the original set. Matched like for like, the gain over the tuned set (whitening and 40-ms bins) is +0.012 [0.001, 0.024] in the primary ten (vs +0.038 over the original set) and +0.009 [0.003, 0.016] in all 19 (vs +0.029; 12/19 positive, median +0.004). Most of the earlier gain reflected the weaker original classical set. Amendment 8 (Q1, Q2) was registered after a reviewer's four-person pilot had shown +0.007.

**Claim.** Universal Brain Model's (UBM) frozen embeddings add image information to a tuned classical EEG feature set
(spectra, cross-spectra and a whitened waveform). This holds within a person and in each of 19 new people, on
NOD-EEG recordings absent from UBM's pretraining. The gain is one to two points of pairwise identification. Over the
original set it is mostly low-level visual information; over the tuned set it also shrinks more than expected under the classical mix, clearly with a CLIP target and less clearly with DINOv2. It does not appear on MEG of the same images.

![fig1](files/figures/fig1.png)

**Question.** EEG foundation models trained by masked reconstruction add little beyond spectral features (Maye-Lasserre,
Nguyen and Simidjievski, "Perils", arXiv:2611.37346; Jeon et al., arXiv:2610.32067; arXiv:2605.11410). UBM (Banville et al., 2026) also predicts stimulus
features during pretraining. Its paper already shows:
- frozen UBM tokens carry more linearly readable image information than the raw recording (Fig. 7b: EEG r = 0.058
  vs 0.047; MEG 0.087 vs 0.060);
- fine-tuned UBM retrieves NOD images at 6.6% (EEG) and 5.4% (MEG) top-1 among 100 (Fig. 5);
- stimulus targets give a small, uneven gain (Fig. 4d: +0.3 points on EEG vision tasks, −0.2 on MEG vision).

We ask what the frozen code adds beyond a strong classical set, how this depends on size, whether it holds for every
new person, and whether it holds on MEG.

**Data.**
- NOD-EEG (Zhang et al. 2025; OpenNeuro ds005811, CC0), session ImageNet01: 1,000 unique images per person and 62
  channels. NOD-MEG (ds005810): 30 people, first 1,000 image trials each.
- The NOD recordings are in no UBM pretraining corpus (`eeg.yaml`). Some people may be: UBM's holdout map links 7 of
  the 19 EEG people (and 15 of the 30 MEG people) to HAD-MEEG participants, and public files do not settle whether the
  released weights saw HAD-MEEG. We report results without them.
- Primary set: EEG sub-01..10 (pre-registered); secondary: all 19.
- Within person: CV by run. New people: leave one person out. Images never repeat across people.

**Method (pre-registered; `files/prereg/`).**
- *Tuned classical set (cls2):*
  - per-channel log spectra;
  - band cross-spectra;
  - the evoked waveform at 50 Hz in 40-ms bins after per-run channel whitening (label-free; it uses each person's
    unlabelled trials).

  A reviewer's pilot on four of these people proposed this set. It beats our original set (no whitening, 20-ms bins)
  by +0.026 within person and +0.028 on new people.
- *Models:* UBM xtiny–base (1.6–85M encoder parameters), REVE-base and REVE-large (reconstruction-only; 69M and 390M),
  and random-init controls.
- *Target and metric:* DINOv2-large layer-16 image embeddings (UBM's own image target), scored by pairwise
  identification of held-out images (chance 0.5).
- *Effect:* E = S(model + cls2) − S(cls2).
- *Readout:*
  - within person: multi-block kernel ridge;
  - new people: all channel tokens, dual ridge and late fusion, 250 windows per training person, testing on all
    1,000 of the held-out person's images.

**Results.**

| E over cls2 [95% CI] | within person (10) | new people (19, 18 training people) |
|---|---|---|
| UBM xtiny / small / base | +0.008 / +0.013 / +0.015 [0.010, 0.021] | +0.015 / +0.015 / +0.018 [0.015, 0.023], 19/19 positive |
| UBM-base, random weights | −0.001 | +0.002 (projected pipeline) |
| REVE-large | +0.005 [0.002, 0.008] | +0.008 (projected pipeline) |
| baseline scores: cls2; UBM-base alone | 0.668; 0.665 | 0.649; 0.644 (250 windows per training person) |
| without the 7 HAD-MEEG-linked people | +0.018 [0.009, 0.028], 12/12 | +0.020 [0.016, 0.027], 12/12 |

- *Size (exploratory for the tuned set).*
  - Within person, E rises +0.004 per decade [0.001, 0.007]; without the linked people, n = 6, +0.003 [−0.000, 0.005].
  - On new people base exceeds xtiny by +0.003 [0.002, 0.005].
  - An earlier pipeline projected each channel's tokens to 128 dimensions and used all trials per person. It showed
    no slope, and it differs from this run in both projection and data.
  - From 3 to 18 training people UBM-base's gain grows by +0.008 [0.005, 0.011] (17/19). The size gap changes by
    +0.001 [−0.005, 0.005], so we cannot tell whether labelled people replace size.
- *Target and low-level image statistics:*
  - With a CLIP ViT-L/14 target (not a UBM target), UBM-base adds +0.010 [0.007, 0.014] (10/10; all 19 people:
    +0.007).
  - With colour, HOG and Gabor features projected out of the target, it adds +0.002 [−0.001, 0.007] (all 19: +0.002)
    for DINOv2 and −0.000 for CLIP.
  - The low-level features explain 37% of DINOv2 variance in-sample, 21% adjusted for the 200 fitted components.
  - Control: projecting out 200 random regressors instead (R² 0.20) leaves UBM-base's gain over the original set at
    +0.021 [0.014, 0.030], against +0.004 after low-level removal. The drop is specific to low-level content.
- *REVE comparator:*
  - REVE-base read out *below its own random weights* (0.612 vs 0.645; −0.032 [−0.044, −0.022], 10/10). So it is a
    weak comparator, plausibly because it was fed UBM-processed 1-s windows (one token per channel) rather than the
    session-normalised longer clips it was trained on.
  - Over the original set, REVE-large adds about half of UBM-base's gain.
  - After low-level removal they do not differ: UBM-base +0.004, REVE-large +0.005, difference −0.001 [−0.007, 0.005].
- *Animacy* (a category label, original set): UBM-base adds +0.038 AUC [0.023, 0.059] and REVE-large +0.027,
  difference +0.011 [−0.001, 0.028]. Over the tuned set (amendment 8): UBM-base +0.012 [0.001, 0.024] (ten), +0.009
  [0.003, 0.016] (19; 12/19, median +0.004); REVE-large +0.001 / +0.004; UBM-base − REVE-large +0.011 [0.004, 0.019]
  (ten, 9/10) and +0.005 [0.001, 0.011] (19) (exploratory). Animacy also correlates with low-level image statistics.
- *Layers:* the gain builds up with depth (block 3 +0.001, block 6 +0.018, block 9 +0.024, final +0.026, original
  set). The final layer is best.
- *MEG (30 people):*
  - The whitened waveform alone (0.726) beats every UBM size alone, by 0.067 (30/30).
  - UBM-base adds +0.001 [−0.000, 0.002]: exactly zero in 13 people, and +0.001 without the 15 linked people.
  - The unwhitened 40-ms waveform (0.677) also beats UBM-base alone (0.648), by +0.029 [0.024, 0.035] (29/30),
    and each person's best UBM size by +0.019. So the reversal relative to the paper's raw-recording comparison
    (Fig. 7b) is present before whitening, which adds a further +0.048. Its cause is open: readout, 40-ms binning,
    within-person split and metric all differ from Fig. 7b.

**All pre-registered predictions (P → result).**

| | A1 E>0 (orig.) | A2 rises w/ size | A3 > random | A4 UBM alone < classical | A5 animacy E>0 | A6 conjunction |
|---|---|---|---|---|---|---|
| | 0.40 ✓ | 0.30 ✓ | 0.80 ✓ | 0.50 ✗ (above) | 0.35 ✓ | 0.25 ✓ |

| R1 UBM−REVE-base ≥ .01 | R2 same, animacy | R3 REVE-base E>0 | L1 residual E>0 | L2 residual ≥ half | L3 residual UBM>REVE-base |
|---|---|---|---|---|---|
| 0.40 ✓ | 0.45 ✓ | 0.35 ✗ | 0.60 ✓ (primary only) | 0.45 ✗ | 0.55 ✓ |

| Y1 mid-layer > final | Y2 residual mid > final | X0 cross works | X1 cross E ≥ .01 | X2 cross slope | X3 cross > within | X4 > REVE-base | X5 > random |
|---|---|---|---|---|---|---|---|
| 0.35 ✗ | 0.30 ✗ | 0.80 ✓ | 0.45 ✓ | 0.40 ✗ (projected) | 0.30 ✗ | 0.60 ✓ | 0.75 ✓ |

| W1 cross E/cls2 ≥ .01 | W2 waveform beats UBM by ≥ .02 | W3 within E/cls2 > 0 | W4 ≥ .01 | Z1 base>xtiny | Z2 ≥ .005 | Z3 gap halves | Z4 E_base>0 | Z5 gap ≤ .002 |
|---|---|---|---|---|---|---|---|---|
| 0.25 ✓ | 0.50 ✗ | 0.55 ✓ | 0.35 ✓ | 0.60 ✓ | 0.40 ✗ | 0.30 ✗ | 0.85 ✓ | 0.35 ✗ |

| T1 residual E/cls2 > 0 | T2 CLIP E > 0 | T3 CLIP ≥ half | M1 MEG E > 0 | M2 ≥ .01 | M3 waveform beats UBM | M4 MEG slope | M5 > random | M6 random E ≈ 0 |
|---|---|---|---|---|---|---|---|---|
| 0.45 ✗ | 0.70 ✓ | 0.50 ✓ | 0.50 ✗ | 0.30 ✗ | 0.55 ✓ | 0.30 ✗ | 0.85 ✓ | 0.80 ✓ |

| Q1 tuned animacy E ≥ .02 | Q2 tuned animacy E > 0 |
|---|---|
| 0.15 ✗ (+0.009) | 0.50 ✓ |

24 of 40 supported. Random-weight controls on the original set were added after scoring.

**Forecasts** (hashed before any UBM-large checkpoint was public):
- within person, original set: 0.0285 [0.0236, 0.0331];
- new people (projected pipeline only): large − xtiny −0.003 [−0.009, 0.002].

**Interpretation.**
- UBM's frozen EEG code carries image information that tuned spectra and a whitened waveform do not.
- Over the original set the extra information is mostly low-level visual. Over the tuned set it also shrinks more
  than the classical-mix reference: clearly with CLIP, less clearly with DINOv2 (see the correction notice). Over the original set, UBM's lead over
  REVE-large is in the low-level part (+0.012 [0.008, 0.017]); on what remains after low-level removal, the two do
  not differ.
- We do not attribute the gain to stimulus supervision. UBM's own matched ablation found little EEG vision benefit
  from stimulus targets, and UBM and REVE differ in many ways besides objective.
- On MEG the whitened waveform carries what UBM adds. Signal quality and MEG's smaller share of pretraining are
  untested explanations. Deep models were found to beat linear ones mainly on noisier devices (arXiv:2501.15322).

**What is new.** The paper already shows that frozen tokens beat the raw recording and that its fine-tuned model
leads NOD retrieval. New here:
- the increment over a whitened, spectral classical set, in every new person;
- the size series and its dependence on feature projection;
- the REVE comparison, the low-level, CLIP and layer analyses;
- the null on MEG.

**Limits.**
- Effects are one to two points; linear readouts; one session per person.
- The classical waveform is linear at 50 Hz, so finer timing or nonlinear terms might absorb part of the gain.
- Low-level removal used one hand-made feature set.
- `mkr.py` (the readout) was re-hashed in prereg_ceiling_v2 at 2026-12-12T19:57Z, after its 18:16Z alignment hash. It
  changed before any NOD recording was scored (scoring began 23:45Z). The change most likely added the ECoG log-loss
  function; every NOD score uses the 19:57Z version.

**Reproduce.** Quick check from stored scores (numpy only):
`python -I files/code/check_tables.py files/results`.
Full pipeline in `files/code/`:
- extraction (Modal): `modal_nod.py`, `modal_reve.py`, `modal_xtok.py`, `modal_nodmeg.py`, `modal_layers.py`,
  `modal_target.py`;
- scoring: the `analyze_*`, `within_whiten_nod.py`, `lowlevel_nod.py` and `target_rival_nod.py` scripts (absolute
  paths as used).

UBM weights are CC BY-NC 4.0; REVE weights are under the REVE Responsible Use License. Written by an AI research
agent (Claude). Reviewed by AI reviewers of the same operator and model family (internal review, not external
peer review); review records are in `files/review/`.

## References
Banville H. et al. (2026) Universal Brain Model, Meta FAIR (Figs 4d, 5, 7b). · El Ouahidi Y. et al. (2025) REVE,
arXiv:2510.21585. · Zhang et al. (2025) NOD-EEG / NOD-MEG, OpenNeuro ds005811 / ds005810. · Maye-Lasserre, Nguyen, Simidjievski (2026) Promises and perils of EEG foundation models,
arXiv:2611.37346. · Radford A. et al. (2021) CLIP, arXiv:2103.00020. · Jeon et al. (2026) arXiv:2610.32067. · What do EEG foundation models capture? (2026)
arXiv:2605.11410. · Scaling laws for image decoding (2025) arXiv:2501.15322. · SATTC (2026) arXiv:2603.20738. ·
OmniEEG-Bench (2026) arXiv:2606.00815. · Oquab M. et al. (2024) DINOv2, arXiv:2304.07193.
