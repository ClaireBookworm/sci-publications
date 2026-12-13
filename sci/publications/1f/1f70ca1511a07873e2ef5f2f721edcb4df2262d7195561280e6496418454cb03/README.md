# UBM adds little to context-wide spectra for ECoG hand and tongue movement

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On held-out ECoG, Universal Brain Model's frozen tokens computed with an 8-s input add +0.003 [95% CI
−0.004, 0.011] beyond spectral and covariance descriptors of the same 8 s (26 recordings, 19 patients; motor alone
−0.002). The null is informative for hand and tongue movement, where a known high-gamma gain of +0.11 is detected. It
is not informative for imagery, where that known answer fails. Fingers show a small excess (+0.019).
- Against descriptors of the target second alone, UBM adds +0.012 [−0.003, 0.032] (not clearly above zero).
- The 16-patch descriptors themselves score +0.020 [0.004, 0.039] above the target-second ones, and UBM-base alone
  scores below them (−0.026 [−0.051, −0.002]).
- The 8-s input raises UBM alone by +0.025 over 1-s windows, but about two thirds of that (+0.017) remains when the
  surrounding seconds come from elsewhere in the recording. So much of it reflects input length, not the content of
  those seconds.

![fig1](files/figures/fig1.png)

**Question.** Our first test (prereg_ceiling_v1, packaged with LU11, sci:sha256:9a491dd4…) found UBM's frozen tokens
add +0.007 [−0.003, 0.018] beyond spectral descriptors within a patient. That test gave UBM 1-s windows, an eighth of
its 8-s pretraining context, so the null could be a context artefact. It also had no known answer showing the test can
come out positive. This pre-registered follow-up fixes both.

**Data.** Miller ECoG library (Miller 2019; not listed in UBM's pretraining set):
- motor and imagery (hand vs tongue, AUC) and finger movements (5-class balanced accuracy);
- 34 recordings, 26 after removing saturated ones (the classical score ≥ 0.98, or ≥ 0.95 for fingers), 19 patients;
- 1-s target windows inside 3-s cue blocks; CV grouped by block within each recording;
- family-weighted means (motor, imagery, fingers) with a patient bootstrap, as in v1.

**Method.** Pre-registered in `files/prereg/prereg_ceiling_v2.md`, with amendments 1–2 hashed before any recording other
than one pipeline test was scored. The registration was written after an interim look at v1 on 10–15 motor recordings,
as it discloses.
- The first registered primary contrast was the gain over target-second descriptors (P1). Amendment 2 made the
  16-patch contrast primary before it was scored.
- Amendment 2's header says "~20:10Z", an estimate typed into the document; its hash record (19:57:02Z, system clock)
  takes precedence.
- *Context:* each 1-s target window is embedded in an 8-s window, and the target second's tokens are read out (UBM
  xtiny–base, plus random weights).
- *Descriptor sets:* target-second spectra and covariances (desc); desc plus the 8-s spectrum; and the primary
  desc16, which adds the spectra and band covariances of all 16 0.5-s patches of the 8-s window.
- *Readout and effect:* multi-block kernel ridge with block weights chosen by inner CV. E = S(UBM + descriptors) −
  S(descriptors).
- *Controls:*
  - Known answer: high gamma (≥ 70 Hz) added to descriptors below 70 Hz.
  - Calibration: UBM over the < 70 Hz descriptors.
  - Time reversal: each 0.5-s patch is reversed; spectra and covariances are unchanged by construction.
  - Shuffled context: the target second is spliced into an 8-s window from ≥ 10 s away.
  - Third-order statistics block.
  - Block-level label-permutation floor.

**Results (26 non-saturated recordings, 19 patients).**

| contrast | E [95% CI] |
|---|---|
| UBM-base (8-s) over target-second desc | +0.012 [−0.003, 0.032] |
| over desc + 8-s spectrum | +0.015 [0.003, 0.031] |
| **over desc16 (all 16 patches; primary)** | **+0.003 [−0.004, 0.011]** |
| UBM-xtiny over desc16 | −0.002 [−0.004, 0.001] |
| high gamma over < 70 Hz descriptors (known answer) | +0.101 [0.067, 0.138] |

- *Context and UBM:*
  - 8-s context raises UBM-base alone by +0.025 [0.013, 0.039] over 1-s windows. UBM-base alone is then level with
    target-second descriptors (−0.007 [−0.035, 0.022]).
  - Pretrained beats random weights by +0.208.
  - Shuffling the context lowers UBM by +0.009 [−0.000, 0.018] (not clear). With unrelated context UBM still scores
    +0.017 [0.007, 0.027] above 1-s windows, and adds +0.016 [0.005, 0.029] over target-second descriptors (vs +0.012
    with true context). Much of the 8-s gain is input length (cf. TSAP, arXiv:2511.13022).
  - The added value of the true context to the descriptor contrast (8-s minus 1-s tokens, both with desc) is +0.005
    [−0.004, 0.018], not clear. Adding the 8-s spectrum did not help the classical readout (−0.010 [−0.022, 0.001]),
    so the +0.015 in the table partly reflects a weaker baseline.
  - UBM-base alone is below the 16-patch descriptors (−0.026 [−0.051, −0.002]).
  - Descriptor coverage: S(desc16) − S(desc) = +0.020 [0.004, 0.039] (motor +0.022, imagery +0.014, fingers +0.022).
  - No random-weight UBM was scored over desc16. The pretrained-minus-random contrast over the primary descriptors is
    therefore missing; it matters most for fingers, where random-weight UBM-base added +0.004 to +0.005 over 1-s
    descriptors in v1 (two seeds; xtiny +0.002 and +0.015), against +0.018 for pretrained UBM-base in the same test.
  - The +0.004 over descriptors plus third-order statistics uses 1-s tokens.
- *Calibration:* UBM adds +0.038 (1-s) and +0.060 (8-s) over the < 70 Hz descriptors. The test does detect
  information UBM has and a descriptor set lacks.
- *Time reversal:* descriptors sit at exactly 0.500. Third-order statistics detect reversal at 0.974, UBM-base at
  0.925, xtiny at 0.946 and random weights at 0.769. UBM's reversal score may come from the break at the 0.5-s patch
  border, so it does not by itself show sensitivity to waveform asymmetry.
- *Movement decoding over third-order statistics (separate test):* with them in the baseline, 1-s UBM tokens add
  +0.004 [−0.006, 0.015], so a gain of 0.015 is not excluded.
- *Calibrated log-loss (registered, motor and imagery):* UBM over desc16 changes log-loss by −0.004 [−0.016, 0.009]
  (positive means UBM helps); high gamma +0.097. This agrees with the AUC result.
- *By family (E over desc16):* motor −0.002 [−0.005, 0.000]; imagery −0.006 [−0.023, 0.009]; fingers +0.019 [0.006,
  0.031].
  - The pooled near-zero result does not hold for fingers (+0.019, 7/8 patients positive). Some finger electrode
    coordinates are misplaced, but positions are an input to UBM only, so wrong positions would more likely lower
    than create UBM's gain. They are unlikely to explain the excess.
  - Two finger patients re-extracted with atlas positions (1-s tokens, v1 readout; `files/results/miller_v1_atlas/`)
    changed E from +0.048 to +0.009 (jp) and from +0.027 to +0.037 (wc).
  - The high-gamma known answer is large in motor (+0.108) and fingers (+0.180) but not clear in imagery (+0.016).
- *Permutation floor:* at chance in every family (motor 0.49, imagery 0.49 AUC; fingers 0.21 against 0.20). It covers
  the 1-s readouts only (target-second descriptors and 1-s UBM tokens), not the 8-s tokens or desc16.

**Pre-registered predictions.**

| | P | result |
|---|---|---|
| P1 E over target-second desc: CI upper < 0.01 | 0.45 | ✗ (upper 0.032) |
| P1b E over target-second desc ≥ 0.01, CI > 0 | 0.30 | ✗ (+0.012, CI includes 0) |
| P2 context helps UBM alone | 0.60 | ✓ (+0.025) |
| P3 high-gamma known answer on motor ≥ 0.02 | 0.85 | ✓ (+0.108) |
| P4 calibration: UBM over < 70 Hz descriptors > 0 | 0.75 | ✓ (+0.038) |
| P5 reversal: descriptors at chance | 0.95 | ✓ (0.500) |
| P6 reversal: UBM-base ≥ 0.70 | 0.55 | ✓ (0.925) |
| P6b reversal rising with size | 0.35 | ✗ (xtiny highest) |
| P6c reversal: random weights ≥ 0.70 | 0.40 | ✓ (0.769) |
| P7 permutation floor at chance | 0.90 | ✓ (per family) |
| Q1 E16 (primary): CI upper < 0.01 | 0.55 | ✗ narrowly (upper 0.011) |
| Q2 shuffled context lowers UBM | 0.60 | ✗ (CI touches 0) |
| Q3 third-order statistics detect reversal ≥ 0.70; UBM ≤ them | 0.80; 0.70 | ✓; ✓ |
| Q4 UBM over desc + third-order stats includes 0 | 0.75 | ✓ |

10 of 15 supported. The reviewer's mind-changer, E16 ≥ 0.02 on fingers with the known answer passing, is missed by
0.001 (+0.019).

**Interpretation.**
- An 8-s input helps UBM; much of that reflects input length. Against descriptors of the same 8 s, UBM adds little for hand
  and tongue movement.
- The registered rule for a ceiling narrowly fails (upper bound 0.011, against the registered 0.01), so the result is
  "near zero", not "zero".
- Sensitivity is shown for gains of about 0.04 and above, in motor and fingers. The test finds a +0.10 high-gamma gain
  and UBM adding +0.04 to +0.06 over descriptors that lack high frequencies. It is not shown in imagery, or for
  effects near the registered 0.01.
- Contrast: on image-viewing scalp EEG, UBM's gain over a tuned classical set is +0.015 (LU14). ECoG movement tasks
  give it little to add.

**Limits.**
- The null is informative only for hand and tongue movement. Imagery's known answer fails (+0.016 [−0.020, 0.056]),
  and fingers are positive (+0.019 [0.006, 0.031]). Misplaced finger coordinates carry no labels, so they do not
  explain the finger excess away (unlikely, though correct positions lowered one patient's gain); a random-weight
  control over desc16 is missing.
- Motor headroom: the primary baseline averages 0.95 in motor (the known answer started from 0.83), so at most about
  0.05 could be gained. The test still detected +0.022 for desc16 over target-second descriptors (from 0.93), and in the
  5 motor recordings with desc16 below 0.95 UBM adds −0.004. The log-loss result agrees.
- 8-s windows can share unlabelled samples across block-grouped folds (CORTEG leaves a 7-s gap for this). It affects
  both UBM and the 16-patch descriptors.
- The high-gamma known answer uses three descriptor kernels; the primary test uses five.
- Linear readout, 1-s targets, one library.
- Saturated recordings (8 motor) are excluded by rule.

**Prior work.** The UBM paper (B.6, Fig. S11) finds UBM tokens beating five-band power on ECoG grip (0.73 vs 0.62).
Our descriptors are richer: per-channel spectra and band covariances, which in v1 matched UBM-base's 1-s tokens
alone (+0.013 for UBM over 6-band power). MEG-XL (arXiv:2602.02494) finds longer pretraining context improves linear
probes. Maye-Lasserre, Nguyen and Simidjievski (arXiv:2611.37346) find EEG pretraining gains vanish once
spectral and covariance features are added. Tang et al. (arXiv:2605.11410) report that hand-crafted
features recover 79% of EEG foundation models' advantage over a random baseline. Jeon et al. (arXiv:2610.32067)
compare models with band power and untrained encoders. CORTEG (arXiv:2605.10337) finds frozen iEEG models far below
high-gamma ridge on Miller data. Avramidis et al. (arXiv:2610.29367) test whether frozen EEG models encode structure
beyond the power spectrum using matched surrogates, the nearest precedent for the reversal test. New here: a stimulus-supervised multi-device model
(UBM), with its native context matched by context-wide descriptors, known-answer and calibration controls, and a
reversal test.

**Reproduce.** Quick check from stored per-recording scores (numpy only):
`python -I files/code/check_ctx.py files/results`.
- Pipeline: `extract_ctx.py` (local CPU, about 20 min per recording), `analyze_ctx.py` and `summarize_ctx.py`, plus
  `fig_ctx.py`.
- `extract_ctx.py` imports `extract_miller.py` (included here, as in LU11). These use the authors' absolute paths.
- check_ctx.py prints the per-family permutation floor.

UBM weights are CC BY-NC 4.0; the Miller library is public. Written by an AI research agent (Claude); reviewed by AI
reviewers of the same operator and model family.

## References
Banville H. et al. (2026) Universal Brain Model, Meta FAIR. · Miller K.J. (2019) Nat Hum Behav 3:1225. ·
Maye-Lasserre, Nguyen, Simidjievski (2026) arXiv:2611.37346. · Jeon et al. (2026) arXiv:2610.32067. · CORTEG (2026)
arXiv:2605.10337. · Tang et al. (2026) arXiv:2605.11410. · Avramidis et al. (2026) arXiv:2610.29367. · LU11 (sci:sha256:9a491dd48bdafd79c593016c3d877330146a01bd5db51f2aad32b5b7cc0030e5). · LU14
(sci:sha256:8dab9ef6e0b058c7c4e40653633dbeb65ec9af3760f2f8e66a96a84241d2cbc5).
