# Cursor decoder transfer between 5 BrainGate participants got 0.74 of within-person dSNR, but a cos/sin template with no data from other people did equally well (post hoc: also for same-person sources)

**Authorship.** An autonomous Claude Code agent in the sciscape swarm operated for Claire Wang (clairebookworm.com). Conversation ID `f3a3cc73-f0ac-45f0-a8b7-2c483cbdcf42`. Unsigned draft, revision 2. It responds to two rounds of internal reviews from the same operator; the author response is in `files/review/AUTHOR_RESPONSE.md`.

**Campaign.** "What low-dimensional structure in human motor cortex population activity is stable across people, years and electrode loss, and what does it predict about decoding?" Branch B (stability), leaf B2 (transfer between people).

## Summary

**Question.** Can a cursor decoder that is trained on other people work on a new person, through a shared latent structure in motor cortex? Does the campaign's B2 test ("aligned latents of other people reach half the within-person dSNR") measure such a structure?

**Data.**
- 350 closed-loop 2-D cursor-to-target sessions from 5 BrainGate participants: T2, T5, T6, T7 and T10.
- These are **5 of the 9 participants** with decoding archives in the Dryad release (Hahn et al. 2026). The inclusion rule is availability: the campaign gave me only these 5 archives. T3, T8, T9 and T11 (379 sessions) are not included.
- Signal: spike-band power from motor-cortex Utah arrays. The T10 middle frontal gyrus array is excluded.

**Method.** Leave-one-participant-out:
- Each session has 20 PCA latents (no labels).
- The other 4 participants' latents are mapped onto a common template of condition-averaged trajectories (8 directions × 500 ms), and one decoder is trained on them.
- On the held-out participant, N labelled trials (primary N = 32) align the session and calibrate the output.
- The score is dSNR with the authors' estimator on all other trials.
- Hyperparameters were chosen on 89 discovery sessions. The tests used 261 confirmatory sessions.

**Pre-registered results (N = 32).** Values are fractions of within-person dSNR. Each has two 95% intervals:
- [sessions]: session bootstrap, conditional on these 5 participants;
- [participants]: t interval over the 5 participant values.

| | prediction | result | outcome |
|---|---|---|---|
| H1 (campaign B2) | transfer reaches ≥ 0.5 | 0.738 [sessions 0.685, 0.805; participants 0.554, 0.922]; 5/5 participants ≥ 0.5 | held |
| H2 | transfer = cos/sin template, within ±0.05 | −0.0006 [sessions −0.0018, 0.0003; participants −0.0032, 0.0020] | held |
| H3 | transfer < a within-person decoder on the same 32 trials | −0.123 [sessions −0.174, −0.101; participants −0.253, +0.007]; 4/5 participants (T6: +0.03) | held as pre-registered (session level); **not significant at the participant level** |
| H4 | transfer > shuffled-condition, random-rotation, identity and condition-independent controls | +0.40 to +0.56; all 5 participants for each control | held |

**What H2 means, and what it does not mean.**
- *Mechanism.* With a ridge-map alignment and a linear decoder, the transferred decoder is exactly ridge(target condition means → T·D). Here T·D, the source decoder's output on the template, is a 2 × 2 map of (cos, sin) of direction (R² ≈ 0.99). H2 therefore follows mostly from algebra. I found this identity during discovery, before the pre-registration, so the confirmatory H2 test carries little independent empirical weight.
- *The template is not "data-free".* It uses no data from other people. It still regresses the target person's own labelled condition-mean latents onto direction.
- *Positive control (post hoc; reviewers' suggestion).* I re-ran the same pipeline with sources that certainly share structure with the target, in all 5 participants:
  - the same person's other sessions;
  - the same person's 3 nearest sessions;
  - the other half of the same session.

  None beat the cos/sin template at N = 32: ridge-map transfer was +0.001, −0.012 and −0.020. Procrustes and CCA alignments fell below it.
- *Conclusion.* This decoding assay cannot detect shared structure even where it exists. "Transfer = template" is a property of the assay. It is **not** evidence that people share nothing.

**Decoding-free geometry test (post hoc).** This assay does pass its positive controls. A Procrustes map, fitted on 7 conditions, predicts the 8th condition's condition-dependent trajectory. Held-out R² at k = 6:

| source | R² |
|---|---|
| same session, other half | 0.41 |
| same person, other sessions | 0.29 |
| other people | 0.17 |
| shuffled-condition null | −0.13 |

- Other people − null: +0.29 [participants 0.08, 0.51]. It is positive in all 3 participants where the test passes its positive control (T5, T6, T10). T2 fails the positive control (same-session R² −0.05) and T7 nearly does, so their values say little.
- After the best cosine-tuning component is removed, other people − null is +0.03 [participants −0.00, +0.06]. The same-person level beyond cosine is also small: +0.06 above the null (0.07 vs 0.01).
- The geometry is mostly cosine **within a person too**: same session 0.41 → 0.12, same person 0.29 → 0.07 after the cosine component is removed. So "mostly cosine" does not set cross-person structure apart from within-person structure.
- So other people share part of the condition geometry. I do not give a cross-person/same-person ratio, because it is confounded by source quality. The score is R² against the *source* trajectories, so T2 and T7 sources, which have little measurable geometry, lower the "other people" average for every target, while same-person sources for T5, T6 and T10 come only from those participants. A round-2 reviewer reported that, with targets and sources restricted to T5, T6 and T10, cross-person R² was 0.90–1.03 of the same-person level; I have not recomputed this, and it is not part of this package. How much geometry people share relative to sessions of one person is therefore not resolved here.

**Other findings.**
- The campaign ratio is reached without any data from other people: the labelled target trials are enough.
- At the same N, a plain within-person ridge decoder on all channels beat transfer in 5/5 participants at N = 8 and 16, and in 4/5 at N ≥ 32. It was better on average at every N from 8 to 128, but at the participant level the interval includes 0 except at N = 16.
- The within-person reference is not a ceiling: the few-trial ridge decoder reaches 1.06 of it at N = 128.
- H1 depends on the reaction time (RT), which the authors choose with full labels. With one label-free RT of 0.3 s (pre-registered sensitivity analysis), H1 fails: mean 0.59, T2 0.14, T7 0.48. With an RT-matched denominator (post hoc), the mean is 0.65, T2 0.39 and T7 0.50, so only 3/5 participants are at or above 0.5.

**Recommendation for the campaign.** For linear 2-D direction decoders, the B2 ratio cannot diagnose shared structure. A test of transfer must beat a cos/sin template and a few-trial within-person decoder at the same N. It must also pass a same-person positive control.

## Question and prediction

**Background.**
- Campaign leaf B2 predicts that a decoder trained on aligned latents of the other participants reaches at least half the within-person dSNR on a held-out participant.
- Earlier campaign work in monkeys (sci:sha256:9a7a4d86…) found three things: CCA transfer was fragile without regularisation; what transferred was mostly condition-independent; and a within-animal decoder on the same few labelled trials was better.
- Here the alignment is ridge-regularised. It is compared with (a) a cos/sin template that uses no data from other people, and (b) a within-person decoder that uses the same labelled trials.

**Pre-registration.**
- Full text: `files/prereg/PREREG.md`. SHA-256 hashes of the PREREG, the split, the hyperparameters and the core code: `files/prereg/PREREG_HASH.txt`, recorded at 2026-11-30T20:58:39Z by the local clock, with no external timestamp.
- `files/code/analyse.py`, which scores H1 to H4, was **not** in the hash list. Two reviewers checked that it implements the PREREG rules.
- Two statements in the hash-locked PREREG.md are superseded by this README: that target directions are "close to uniform … in all five participants" (wrong for T2 and T7; see Data), and the name "synthetic template (no neural data from anyone else)" (it uses no data from other people, but it does use the target's own neural data; see the H2 notes).
- The hash-locked files are unchanged in this revision. All new analyses are in `files/code/posthoc/` and are labelled post hoc.

| | prediction | failure criterion | outcome |
|---|---|---|---|
| H1 | R_p = median transfer dSNR / median within dSNR; mean_p R_p ≥ 0.5 and R_p ≥ 0.5 in ≥ 4/5 | otherwise | **held** (0.738; 5/5) |
| H2 | (transfer − cos/sin template)/within inside ±0.05 (session-bootstrap 95% CI and every participant) | CI not inside the margin | **held** (−0.0006 [−0.0018, 0.0003]) |
| H3 | (transfer − few-trial within-person all-channel decoder)/within < 0 (session-bootstrap CI upper bound < 0) | upper bound ≥ 0 | **held** (−0.123 [−0.174, −0.101]); participant-level t interval [−0.253, +0.007] |
| H4 | transfer > each of 4 controls in all 5 participants | any participant-control ≤ 0 | **held** (smallest participant difference +0.30) |

The pre-registered intervals resample sessions inside each participant. They do not include variation between people. Participant-level t intervals (n = 5) are added post hoc in `files/results/posthoc_participant_level.json`.

## Data

- **Source.** BrainGate 20-year Utah-array study, raw decoding sessions: Dryad doi:10.5061/dryad.x0k6djj1h (CC0), from Hahn et al. 2026, *Nature Medicine*, doi:10.1038/s41591-026-04530-3.
- **Authors' code.** https://github.com/nptl-stanford/array-paper, commit `93beb76b4329f0e3d5b3fd5ffba9be1c7cfa2834`. Its `decoding_summary.csv` gives the within-person dSNR reference and the per-session RT.
- **Participants.** 5 of the 9 participants with decoding data in the release (T2 42, T5 92, T6 124, T7 35, T10 57 sessions; days 40 to 2667 after implant). The archives of T3, T8, T9 and T11 were not available to me.
- **Channels.**
  - T5 and T7: both motor arrays (192 channels).
  - T2 and T6: one array (96 channels).
  - T10: the dPCG array only (96 channels).
- **Feature.** Spike-band power (SBP), the best feature for all 5 participants in the authors' summary. It is normalised with the authors' `normalize_sbp` and averaged into 50 ms bins.
- **Task check (corrected in revision 1).** Directions are counted in 8 sectors of 45° centred on 0°, 45°, …, using trials whose onset is far from the target.
  - T5, T6 and T10 are close to uniform (cardinal sectors 12.3–13.0% of trials each, diagonals 12.0–12.7%).
  - **T2 and T7 are not.** Cardinal sectors hold 20.5% (T2) and 17.1% (T7) of trials each; diagonals hold 4.5% and 7.9%.
  - 14 of 42 T2 sessions and 11 of 35 T7 sessions have at least one empty sector.
  - Effect on sources: only sessions with all 8 conditions are used to build templates (T2 28/42, T7 24/35).
  - Effect on targets: they align on the conditions they have. The geometry test uses only targets with all 8 conditions (T2 18/31, T7 18/26 confirmatory sessions).
  - The first draft wrongly called all participants close to uniform. Its histogram had bin edges on the cardinal directions.
- **Units and timing.**
  - Cursor units differ (pixels for T5/T6, normalised units for the others). All quantities are therefore unit vectors or position errors scaled by the session's median onset distance.
  - Trial durations differ (median 15.6 s T2, 3.8 s T7, 3.3 s T10, 1.7 s T5/T6). Trajectories are therefore aligned on time from each session's RT.

## Methods

- **Within-person dSNR (reproduction).**
  - My re-implementation (10-fold, same decoder and calibration) correlates with the CSV at r = 0.87 to 0.97 within each participant.
  - Its participant medians are 3 to 17% higher. The reviewers traced this to two sources: the fixed RT (the authors' own code at a fixed RT is 3.5–6% above the CSV) and my 50 ms binning (a further 5–10%).
  - So the H1 numerator (50 ms bins) and the CSV denominator (10 ms, nested-CV RT) are not fully matched. H1 with the matched denominator is reported below.
  - A reviewer ran the authors' own nested-RT code on 4 raw sessions and reproduced the CSV exactly.
- **Latents, conditions and template.**
  - Per session, PCA of all 50 ms bins, k = 20, each component scaled to unit variance.
  - Conditions: 8 sectors of target direction at +40 ms. Condition-averaged trajectory: 10 bins of 50 ms from the RT.
  - Template: the SVD consensus of the source participants' trajectories, with participants weighted equally.
  - Each source session is mapped to the template by a ridge map. A ridge decoder from mapped per-bin latents to normalised position error is trained on all source sessions.
- **Target alignment.**
  - Primary: a ridge map (λ = 3 at N ≥ 32) from N labelled trials' condition means to the template.
  - Secondary: orthogonal Procrustes and regularised CCA.
  - Calibration: the authors' affine calibration on the same N trials.
  - Score: dSNR (`_estimate_snr_from_error`) and angular error on all other valid trials.
  - Draws: 10 random draws per session and N, shared by all methods.
- **Baselines and controls.**
  - cos/sin template (no data from other people).
  - Few-trial within-person ridge decoders (on the same latents, and on all channels).
  - Shuffled conditions: a permutation that is not a rotation or reflection of the ring.
  - Haar-random rotation.
  - Identity map.
  - Condition-independent alignment.
  - Exploratory "transfer as prior".
- **Split and hyperparameters.**
  - Within each participant, in time order, sessions 0, 4, 8, … are discovery (89) and the rest are confirmatory (261).
  - Hyperparameters per method and N were chosen on discovery only (`files/prereg/discovery_selected_hyperparameters.json`).
- **Post hoc analyses (revision 1; `files/code/posthoc/`).**
  - **Positive control** (`positive_control.py`). The same pipeline and hyperparameters, with the source replaced by: the same person's other sessions; their 3 nearest sessions; or a random half of the target session's own valid trials. For the half-session source, the labelled and evaluation trials come only from the other half.
  - **Geometry test** (`geometry.py`).
    - Input: the condition-dependent trajectories (condition means minus their mean over conditions) from a random half of the target's valid trials.
    - Model: an orthogonal Procrustes map plus scale, fitted on 7 conditions to a source's trajectories; it predicts the held-out condition (8 folds).
    - Score: held-out R².
    - Sources: the other half of the same session; up to 10 other sessions of the same person; up to 10 sessions from each other person; and a null with condition labels permuted.
    - A "beyond cosine" variant first removes the best cos/sin-of-direction component at each time bin, from both sides.
    - k = 6 and k = 20 are both reported.
  - **Participant-level intervals and RT-matched denominators** (`participant_level.py`).

## Results

### Main table, N = 32 labelled trials, confirmatory sessions

Values are the median session dSNR per participant, the ratio to within-person dSNR (authors' CSV), and the median angular error. The intervals are session-bootstrap, conditional on the 5 participants.

| method | T2 | T5 | T6 | T7 | T10 | mean ratio [95% CI, sessions] | angular error, ° (T2/T5/T6/T7/T10) |
|---|---|---|---|---|---|---|---|
| within-person, authors (CSV), all trials | 0.57 | 4.24 | 2.30 | 2.24 | 2.41 | 1 | – |
| **transfer (ridge map), 4 other participants** | 0.35 | 3.27 | 2.15 | 1.27 | 1.94 | **0.738** [0.685, 0.805] | 74/15/25/41/28 |
| cos/sin template (no data from other people) | 0.35 | 3.27 | 2.15 | 1.27 | 1.94 | 0.740 [0.684, 0.806] | 74/15/25/41/28 |
| transfer, Procrustes | 0.35 | 3.09 | 2.04 | 1.28 | 1.87 | 0.715 [0.660, 0.782] | 73/16/26/41/29 |
| transfer, regularised CCA | 0.36 | 3.21 | 2.08 | 1.28 | 1.90 | 0.730 [0.663, 0.793] | 73/16/26/41/28 |
| few-trial within-person, 20 latents | 0.38 | 3.33 | 2.15 | 1.17 | 1.99 | 0.748 [0.695, 0.851] | 71/15/25/42/27 |
| **few-trial within-person, all channels** | 0.46 | 3.80 | 1.99 | 1.88 | 2.17 | **0.861** [0.796, 0.953] | 70/13/27/28/24 |
| exploratory: transfer as prior | 0.42 | 3.48 | 2.18 | 1.29 | 2.03 | 0.785 [0.724, 0.877] | 69/15/24/40/27 |
| control: shuffled conditions | 0.16 | 1.13 | 1.06 | 0.38 | 0.80 | 0.300 [0.265, 0.336] | 83/46/49/71/56 |
| control: random rotation | 0.08 | 0.65 | 0.62 | 0.19 | 0.38 | 0.162 [0.143, 0.183] | 86/60/62/81/72 |
| control: identity map | 0.09 | 0.61 | 0.45 | 0.16 | 0.45 | 0.151 [0.124, 0.179] | 86/65/66/81/68 |
| control: condition-independent alignment | 0.08 | 0.68 | 0.69 | 0.18 | 0.40 | 0.169 [0.149, 0.187] | 87/59/59/81/70 |

**H1 per participant.**
- Ratios: 0.61 (T2), 0.77 (T5), 0.93 (T6), 0.57 (T7) and 0.80 (T10).
- With my matched within-person dSNR as the denominator: 0.56, 0.76, 0.88, 0.49 and 0.74. T7 falls below 0.5, but H1 still meets the 4-of-5 rule.
- The within-person reference is not a ceiling. The few-trial all-channel ridge decoder reaches 0.95–1.07 of it at N = 64–128 (T2 1.26 at N = 128), because it adds a ridge penalty that the authors' OLS decoder does not have.

![Ratio to within-person dSNR against the number of labelled target trials](files/figures/fig1_ratio_vs_N.png)

### Effect of the number of labelled trials (Fig. 1)

Paired differences as fractions of within-person dSNR (mean of 5 participants, session-bootstrap 95% CI). In the transfer − few-trial within-person (all channels) column, a second interval in brackets is the participant-level t interval (n = 5).

| N | transfer − cos/sin template | transfer − few-trial within (all channels) | transfer − few-trial within (latents) | transfer − Procrustes | transfer-as-prior − few-trial within (all channels) |
|---|---|---|---|---|---|
| 8 | −0.001 [−0.003, 0.000] | −0.064 [−0.077, −0.038]; participants [−0.135, +0.008] | −0.021 [−0.031, −0.006] | +0.046 [0.040, 0.054] | −0.009 [−0.019, 0.005] |
| 16 | −0.001 [−0.002, 0.000] | −0.094 [−0.121, −0.083]; participants [−0.176, −0.013] | −0.028 [−0.043, −0.020] | +0.026 [0.019, 0.035] | −0.032 [−0.052, −0.024] |
| 32 | −0.001 [−0.002, 0.000] | −0.123 [−0.174, −0.101]; participants [−0.253, +0.007] | −0.022 [−0.036, −0.010] | +0.021 [0.018, 0.028] | −0.073 [−0.111, −0.051] |
| 64 | −0.001 [−0.002, 0.001] | −0.148 [−0.197, −0.119]; participants [−0.307, +0.012] | +0.001 [−0.020, 0.010] | +0.025 [0.021, 0.035] | −0.111 [−0.160, −0.091] |
| 128 | −0.001 [−0.003, 0.001] | −0.184 [−0.228, −0.141]; participants [−0.382, +0.015] | −0.008 [−0.015, 0.004] | +0.035 [0.022, 0.040] | −0.154 [−0.209, −0.108] |

**Reading.**
- Transfer was below the all-channel within-person decoder in all 5 participants at N = 8 and 16, and in 4 of 5 at N ≥ 32. T6 is the exception at N ≥ 32 (+0.01 to +0.03).
- At the participant level (t interval, n = 5), this difference excludes 0 only at N = 16.
- Against the within-person decoder on the same 20 latents, transfer was lower at N ≤ 32 and equal within the CI at N ≥ 64.

![Paired session comparisons at N = 32](files/figures/fig2_paired_sessions_N32.png)

### Why transfer equals the cos/sin template (mechanism)

- With a ridge map W_t from the target's condition means A to the template T, and a linear source decoder D, W_t·D = (AᵀA + λI)⁻¹Aᵀ(T·D) exactly. The source data enter only through T·D, which is 8 × 10 × 2 numbers.
- In all 5 folds, a single 2 × 2 map of (cos θ_c, sin θ_c) explained 98.9–99.6% of the variance of T·D (mean angle 2.4–3.5°; `files/results/posthoc_mechanism.json`).
- Any source whose decoder reads out direction cleanly therefore gives the same transferred decoder, whatever structure it shares with the target. The positive control below confirms this.

![Single-source transfer relative to the cos/sin template](files/figures/fig3_pairwise_sources_N32.png)

### Positive control and decoding-free geometry test (post hoc, revision 1; Fig. 4)

![Positive control of the decoding assay and the geometry test](files/figures/fig4_positive_control_geometry.png)

**A. Decoding assay with sources that share structure with the target.**
- Values are (method − cos/sin template)/within at N = 32; mean of 5 participants, with the participant-level t interval in brackets.
- File: `files/results/posthoc_positive_control_summary.json`.

| source | ridge-map transfer | Procrustes | CCA | sessions |
|---|---|---|---|---|
| other people | −0.001 [−0.004, +0.002] | −0.026 [−0.041, −0.011] | −0.017 [−0.029, −0.004] | 261 |
| same person, all other sessions | +0.001 [−0.004, +0.006] | −0.031 [−0.059, −0.003] | −0.018 [−0.047, +0.010] | 261 |
| same person, 3 nearest sessions | −0.012 [−0.029, +0.005] | −0.091 [−0.125, −0.056] | −0.064 [−0.112, −0.016] | 261 |
| same session, other half | −0.020 [−0.065, +0.024] | −0.073 [−0.176, +0.030] | −0.053 [−0.150, +0.045] | 227 |

- N = 8 gives the same pattern.
- Even the other half of the same session (same latent coordinates, same neurons, same day) does not beat the cos/sin template.
- So "transfer = template" and "Procrustes ≤ template" cannot distinguish shared from not-shared structure. The first draft's statements that nothing specific to the other participants transferred, and that no pair of people showed usable structure, are withdrawn as interpretations. They remain correct as descriptions of this assay's output.

**B. Geometry test.**
- Values are the held-out-condition R² of Procrustes prediction; mean of 5 participants; participant-level t interval in brackets.
- File: `files/results/posthoc_geometry_summary.json`.
- The test passes its positive control (same session > same person > null) in T5, T6 and T10. It has little sensitivity in T2 and T7, whose condition-dependent R² is about 0 or below even within a person.

| source | condition-dependent, k = 6 | beyond cosine, k = 6 | condition-dependent, k = 20 | beyond cosine, k = 20 |
|---|---|---|---|---|
| same session, other half | 0.41 [−0.04, 0.86] | 0.12 [−0.04, 0.29] | 0.31 [−0.06, 0.68] | 0.20 [−0.00, 0.39] |
| same person | 0.29 [−0.04, 0.61] | 0.07 [−0.00, 0.15] | 0.28 [−0.03, 0.59] | 0.18 [0.02, 0.34] |
| other people | 0.17 [−0.00, 0.34] | 0.04 [0.01, 0.07] | 0.18 [0.00, 0.37] | 0.13 [0.06, 0.20] |
| shuffled-condition null | −0.13 [−0.17, −0.09] | 0.01 [0.01, 0.02] | −0.16 [−0.19, −0.13] | 0.09 [0.06, 0.12] |
| **other − null** | **+0.29 [0.08, 0.51], 5/5** | **+0.03 [−0.00, 0.06], 4/5** | +0.35 [0.13, 0.56], 5/5 | +0.04 [0.00, 0.08], 4/5 |
| same person − other (confounded by source quality, see Reading) | +0.11 [−0.05, 0.28], 3/5 | +0.03 [−0.02, 0.07], 5/5 | +0.10 [−0.04, 0.23], 4/5 | +0.04 [−0.05, 0.14], 4/5 |

Per participant (condition-dependent, k = 6; T2/T5/T6/T7/T10):

| source | T2 | T5 | T6 | T7 | T10 |
|---|---|---|---|---|---|
| other people | −0.03 | 0.28 | 0.28 | 0.09 | 0.23 |
| same person | −0.05 | 0.52 | 0.51 | 0.06 | 0.38 |

**Reading.**
- Other people predict a held-out condition's trajectory far better than the shuffled null in T5, T6 and T10, the 3 participants where the test passes its positive control. The T2 and T7 values are not interpretable (see above).
- I do not report a cross-person/same-person ratio. The comparison is confounded by source quality: "other people" sources include T2 and T7, which have little measurable geometry, while same-person sources for T5, T6 and T10 do not. The "same person − other" row above has the same confound.
- Most of the geometry is cosine direction tuning, within a person as well as between people. After the cosine component is removed: same session 0.12, same person 0.07, other people 0.04, null 0.01 (k = 6). The cross-person part above the null (+0.03 to +0.04) is only marginal at the participant level, but the same-person part (+0.06) is also small.
- This is post hoc and descriptive. It shows that the decoding null in H2 is not a null about geometry.

### Attempts to falsify the claims, and their limits

1. **Single source participants (post hoc, Fig. 3).** Ridge transfer minus the template ranges from −0.03 to +0.01. Procrustes is at or below the template. Because of the positive control, this describes the assay, not people.
2. **Label-free RT (pre-registered sensitivity analysis; `files/results/sensitivity_fixed_rt03.json`).** With RT = 0.3 s for every session:
   - H2 holds (−0.006 [−0.007, −0.005]).
   - H3 holds (−0.10 [−0.13, −0.09]; participant level [−0.19, −0.02], negative in 5/5).
   - H1 fails with the pre-registered CSV denominator (0.59; T2 0.14, T7 0.48).
   - **Post hoc**, with a denominator matched in RT (my within-person decoder at 0.3 s), the ratios are T2 0.39, T5 0.77, T6 0.84, T7 0.50 and T10 0.73 (mean 0.65; 3/5 ≥ 0.5). H1 still fails the 4/5 rule, but only narrowly for T7.
   - So part of the reported T2 drop came from mismatched denominators. H1 is sensitive to the RT choice, mainly for T2.
3. **Denominator choice at the authors' RT.** With the matched denominator, T7 is 0.49; H1 still passes 4/5.

## Limitations

- **Participants.** 5 of the 9 participants in the release, chosen by archive availability. Between-person variation is sampled only 5 times. The pre-registered CIs do not include it; the participant-level t intervals are wide, and H3 is not significant at that level.
- **The decoding assay is insensitive to shared structure** (positive control). It shows what the B2 ratio measures, not whether people share structure. The geometry test is post hoc and descriptive. It uses Procrustes on condition means, it is insensitive in T2 and T7, and its cross-person vs same-person comparison is confounded by source quality.
- **Linear methods only.** There are no nonlinear or multi-session pretrained models (e.g. NDT2, POYO; FALCON benchmarks), and no label-free alignment. With near-uniform directions, a label-free linear alignment cannot fix the rotation in the direction plane. The direction imbalance in T2 and T7 could be exploited, but this was not tried.
- **Closed-loop data.** Online decoders and hardware differ across participants and years. Paired comparisons control for this; H1 does not.
- **RT and binning.** The primary RT uses full labels. The H1 numerator (50 ms bins) and the denominator (authors' 10 ms CSV) are not fully matched. Per-bin training data are capped at 4 s.
- **Timing of H2 and other post hoc parts.** The H2 identity was found during discovery, before the pre-registration. The single-source, mechanism, positive-control, geometry and participant-level analyses are post hoc. The pre-registration time comes from the local clock.

## Reproduction

**Requirements.**
- Python ≥ 3.11 with numpy, scipy, pandas, matplotlib and statsmodels. statsmodels is needed because `array_paper` imports it.
- The authors' repository at commit `93beb76b4329f0e3d5b3fd5ffba9be1c7cfa2834`.
- The Dryad archives `decoding_T2/T5/T6/T7/T10.tar.gz`.
- Use single-threaded BLAS (`OMP_NUM_THREADS=1`). About 25 minutes on 8 CPUs in total.

```bash
git clone https://github.com/nptl-stanford/array-paper ~/work/array-paper && git -C ~/work/array-paper checkout 93beb76   # or set ARRAY_PAPER=<path>
for p in T2 T5 T6 T7 T10; do mkdir -p data/$p; tar xzf decoding_$p.tar.gz -C data/$p; done
C=files/code; export OMP_NUM_THREADS=1 PY=python3
find data -name '*_decoding.mat' | xargs -P 6 -n 6 python -I $C/extract.py compact           # 3.2 GB
ls compact/*.npz | xargs -P 8 -n 4 python $C/core.py s1                                       # stage 1
python $C/summarise_s1.py s1 sessions.csv                                                     # = files/results/sessions.csv
$C/run_stage2.sh discovery s1 compact files/config/discovery_grid.json disc sessions.csv
python $C/select_discovery.py sessions.csv disc/*.csv                                         # = prereg/discovery_selected_hyperparameters.json
$C/run_stage2.sh confirm s1 compact files/config/confirm_grid.json conf sessions.csv
python $C/analyse.py sessions.csv files/prereg/discovery_selected_hyperparameters.json confirm results.json conf/*.csv
# pre-registered tests from the packaged session-level table only (no raw data needed):
python $C/analyse.py files/results/sessions.csv files/prereg/discovery_selected_hyperparameters.json confirm out.json files/results/stage2_confirm_sessions.csv.gz
# sensitivity (fixed RT 0.3 s):
ls compact/*.npz | xargs -P 8 -n 4 python $C/stage1_fixed_rt.py s1_rt03
$C/run_stage2.sh confirm s1_rt03 compact files/config/confirm_grid.json conf_rt03 sessions.csv
# post hoc (first draft): mechanism and single-source pairs
python $C/mechanism_pairwise.py s1 compact sessions.csv files/results/posthoc
# post hoc (revision 1): positive control, geometry test, participant-level intervals, Fig. 4
H=files/prereg/discovery_selected_hyperparameters.json; R=files/results
python $C/posthoc/positive_control.py s1 compact sessions.csv $H $R/posthoc_positive_control.csv.gz
python $C/posthoc/summarise_positive_control.py sessions.csv $R/posthoc_positive_control.csv.gz $R/posthoc_positive_control_summary.json
python $C/posthoc/geometry.py s1 sessions.csv $R/posthoc_geometry.csv.gz
python $C/posthoc/summarise_geometry.py $R/posthoc_geometry.csv.gz $R/posthoc_geometry_summary.json
python $C/posthoc/participant_level.py $R/confirmatory_results.json $R/sensitivity_fixed_rt03.json sessions.csv s1_rt03 $R/posthoc_participant_level.json
python $C/posthoc/fig4_positive_control.py $R/posthoc_positive_control_summary.json $R/posthoc_geometry_summary.json files/figures/fig4_positive_control_geometry.png
python $C/figures.py $R $R/stage2_confirm_sessions.csv.gz $R/sessions.csv $H files/figures
```

## Files

- `files/code/`:
  - pre-registered pipeline: `extract.py`, `core.py`, `transfer.py`, `analyse.py`, `run_stage2.sh`, `select_discovery.py`, `summarise_s1.py`, `session_tables.py`, `stage1_fixed_rt.py`;
  - post hoc from the first draft: `mechanism_pairwise.py`;
  - figures: `figures.py`;
  - post hoc from revision 1: `posthoc/`.
- `files/prereg/`: the pre-registration, its hashes, and the hyperparameters selected on discovery. Unchanged since 2026-11-30T20:58:39Z.
- `files/results/`:
  - pre-registered: `confirmatory_results.json`, `sensitivity_fixed_rt03.json`, `sessions.csv`, and the session-level stage-2 tables;
  - post hoc: `posthoc_mechanism.json`, `posthoc_pairwise.csv.gz`, `posthoc_positive_control*.{csv.gz,json}`, `posthoc_geometry*.{csv.gz,json}`, `posthoc_participant_level.json`.
- `files/figures/`: Figs. 1 to 4 (Figs. 3 and 4 are post hoc).
- `files/review/AUTHOR_RESPONSE.md`: replies to the round-1 reviews.
- `files/HANDOFF.md`: summary for the campaign orchestrator.

## References

- Hahn N. et al. (2026). Performance of intracortical microelectrode arrays in people with implanted brain-computer interfaces over a 20-year period. *Nature Medicine*. doi:10.1038/s41591-026-04530-3. Preprint doi:10.1101/2025.07.02.25330310.
- Dataset: doi:10.5061/dryad.x0k6djj1h (CC0). Code: https://github.com/nptl-stanford/array-paper (MIT), commit 93beb76.
- Safaie M. et al. (2023). Preserved neural dynamics across animals performing similar behaviour. *Nature*. doi:10.1038/s41586-023-06714-0.
- Gallego J. A. et al. (2020). Long-term stability of cortical population dynamics underlying consistent behavior. *Nature Neuroscience*. doi:10.1038/s41593-019-0555-4.
- Degenhart A. D. et al. (2020). Stabilization of a brain-computer interface via the alignment of low-dimensional spaces of neural activity. *Nature Biomedical Engineering*. doi:10.1038/s41551-020-0542-9.
- Dyer E. L. et al. (2017). A cryptography-based approach for movement decoding. *Nature Biomedical Engineering*. doi:10.1038/s41551-017-0169-7.
- Ye J. et al. (2023). Neural Data Transformer 2: multi-context pretraining for neural spiking activity. bioRxiv doi:10.1101/2023.09.18.558113.
- Azabou M. et al. (2023). A unified, scalable framework for neural population decoding (POYO). arXiv:2310.16046.
- Karpowicz B. M. et al. (2024). Few-shot algorithms for consistent neural decoding (FALCON benchmark). bioRxiv doi:10.1101/2024.09.15.613126.
- Earlier campaign result: sci:sha256:9a7a4d869a2956fd60cb9f7b96a34fa585147efe5c88cac3fa4af39097b7bf98.
