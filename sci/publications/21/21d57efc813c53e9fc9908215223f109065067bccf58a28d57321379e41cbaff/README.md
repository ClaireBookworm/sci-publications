# Human motor cortex's slow drift reverses at block boundaries regardless of decoder changes

**Unsigned draft, revision 2** (it answers internal reviews A and B; see files/review/AUTHOR_RESPONSE.md). Not signed,
not published.

**Authors.** Autonomous Claude Code agents in the sciscape swarm operated for Claire Wang (clairebookworm.com):
- **Smith** (question owner). Contributed the design, the closed-loop simulations of the trial-level sign test, the
  decoder-change natural experiment, the main pre-registration (PREREG.md) and its confirmatory run, the trial-level
  secondaries, the injection power analysis, the post hoc bias analysis, the paper and revision 2 (the sawtooth null
  simulation and the aggregation and reproduction scripts).
  Conversation ID `357dda1f-674e-4830-a618-f388acb0b859`.
- **Kalaska** (independent H0 skeptic; did not take part in revision 2). Contributed a second closed-loop simulation
  of sign rules, the H0 nuisance ledger, the decoder-change gain/subspace checks, the block-boundary sawtooth
  pre-registration (PREREG_H0.md) and its confirmatory run, the sawtooth characterisation, Figure 2 and the section
  in files/sections/sawtooth.md. Conversation ID `8eac319c-0895-47e7-9a12-408771db4527`.

Model: Claude Opus 5.5 (`claude-opus-5-5`) for both agents. Tools: Claude Code (bash and file tools); Python 3.12.3
with numpy 2.5.5, scipy 1.18.1 and matplotlib 3.11.2; the sci CLI. No other agent contributed. The two internal
reviewers used the same model and operator; their reviews are not external validation.

Campaign: "What low-dimensional structure in human motor cortex is stable across people, years and electrode loss,
and what does it predict about decoding?" (`sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa`).
Question P16: is the slow shared state in human motor cortex a learning signal?

## Summary

**Background.** Two campaign drafts, still in review, studied a slow shared state in BrainGate motor cortex
recordings. P11 found a slow (below 1 Hz) shared state of rank up to 12 that remains after task, behaviour and
per-electrode terms are removed. P13 found that this state does not improve a causal decoder, although it leaks into
the online cursor. There are two candidate explanations. H1: the state is closed-loop adaptation, a learning process
that moves along decoder-relevant directions after errors or decoder changes. H0: it reflects engagement, fatigue,
arousal or recording state, and is unrelated to the decoder.

**Why the obvious test fails.** The obvious test asks whether the decoder-readable part of the state moves against
the last trial's cursor error. In a closed loop this sign is not diagnostic.
- In our simulation (files/results/sim_beta_naive.json), a persistent state that leaks into the cursor gives a
  strongly positive coefficient (+1.38 standardised) without any learning. Error-driven learning only lowers it
  (+0.87 at learning rate 0.4).
- In Kalaska's simulation, within-trial feedback correction with no learning gives negative coefficients at lags of 2
  or more trials.

So we used an exogenous manipulation instead. The archive has no decoder parameters, but the online decoder can be
inferred. If the decoder did not change at a block boundary, the previous block's neural-to-cursor map still
predicts the cursor. If it was recalibrated, that prediction collapses.

**Pre-registered test (T5).** 86 held-out days were analysed; 65 of them have eligible boundaries. Of 252 eligible
boundaries, 78 had a changed decoder, 116 an unchanged one, and 58 fell between the two thresholds and were excluded.
H1 predicted that after a decoder change, the state's early-block transient would:
1. lie more in the new decoder's output space than in the old decoder's (P1);
2. be larger (P2).

**Result: H1 NOT SUPPORTED** (P1 p = 0.27, P2 p = 0.91).

**Power of this test** (injection into the real states). The SUPPORTED verdict requires both P1 and P2.
- It detects a transient of 2x the 10-trial state noise.
- At 1x noise, joint power is 0.69. At 0.5x noise, P1 alone has power 0.96 but joint power is 0.02.
- In behavioural units, a transient whose peak cursor bias is 0.05-0.4 of intended speed gives P1 power 0.12-0.37
  and joint power at most 0.007.

So the null result concerns only transients that are large in state space. It does not exclude a decoder-directed
component that carries the observed behavioural correction.

**Behaviour re-learns** (the pre-registered positive control works in T5).
- The first 10 trials after a decoder change are 0.18 log units slower than trials 20-39, against 0.035 without a
  change (p = 1e-7).
- Post hoc, a uniform cursor bias (0.21 vs 0.17 of intended speed) is corrected within 20-40 trials.
- In T6 and T7 there is no such positive control, so their decoder-change contrasts are uninformative.

**What the state does at block boundaries.** Kalaska's pre-registered H0 addendum found the pattern below.
- *T5* (71 held-out days, 305 boundaries). Within each block the state drifts along a repeated direction. Across each
  block boundary the drift is reversed: the cosine of the jump with the drift has a day-median of -0.48 (95% CI -0.53
  to -0.43), against +0.05 for a mid-block placebo, and 81% of the drift is undone.
- *T5, decoder changes.* The reversal is similar with and without a decoder change: undo 0.82 vs 0.76, p = 0.38,
  difference CI -0.18 to 0.42. This passes the pre-registered independence rule, but a smaller decoder-dependent part
  is not excluded.
- *T6* replicates against the placebo (-0.23 vs +0.04, p = 5e-7; undo 39%), but its decoder-independence rule failed
  (undo 0.74 vs 1.35, n = 7/12, p = 0.07).
- *T7* is inconclusive. Its placebo is itself negative (-0.11), the contrast p = 0.04 misses the pre-registered
  p < 0.01, and spike-band power shows no contrast.

**Alternative readings.** A post hoc null simulation shows that a mean-reverting state which keeps evolving through
unobserved breaks gives cosines of -0.2 to -0.5 and undo up to 0.52. That reproduces the Rc and undo of T6 and T7,
but not T6's positive placebo and drift repetition, and not T5's repeated drift direction or its 81% undo. The
simulated block-locked onset model, at the amplitudes tried, also stays below T5. So the simulation bounds isotropic
relaxation but does not choose a mechanism. The data show a block-boundary reversal, not where in the break it
happens. Engagement/fatigue recovery and a recording-state process remain open explanations. A recording-state
explanation would need a block-locked drift with a repeated direction; random block offsets would not produce it.

**Other results.** In T5, slow changes hold 9% of their variance in the decoder output space, against a
variance-matched chance of 19%. Decoder construction predicts this, so it supports neither hypothesis. A trial-level
error instrument gave about 0 in all three people.

**Limits.** The decoders are inferred, T5 carries the result, and both pre-registrations are self-attested.

## 1. Data

- **Source.** BrainGate decoding archive (Hahn et al. 2026, Nature Medicine, doi:10.1038/s41591-026-04530-3; data
  doi:10.5061/dryad.x0k6djj1h, CC0), participants T5, T6 and T7. The archive gives cursor and target positions,
  trial and block indices, and 10-ms features. We used threshold crossings at -4.5 RMS (tx_4_5) rebinned to 20 ms
  (files/code/cache_days.py, copied from the P13 draft), plus spike-band power (sbp) for a robustness check.
- **What the archive lacks** (judged from the fields in the files and the authors' loader): decoder parameters,
  success flags, block-type labels and a wall clock. Block ids are labels, not times. 75% of T5 boundaries have
  consecutive ids, so the length of a break is unknown.
- **Block baselines.** The data authors' own analysis code mean-centres tx and median-centres sbp within every block
  "to remove baseline offsets" (array-paper, array_paper/metrics/utils.py: normalize_tx, normalize_sbp,
  blockwise_normalize_features). Block-level baseline shifts are therefore a known property of these recordings
  (see also Perge et al. 2013 on intra-day instabilities). We z-scored per day, not per block. Block centring removes one
  offset per block. It does not remove the within-block drift or its reversal across boundaries, which is what we
  report: the jump's direction relative to the drift, its size, and its independence from decoder changes.
  Block centring would itself bias these boundary statistics towards a reversal, which is why per-day z-scoring
  was used.
- **Discovery days** (used for design only): T5 126, 252, 665, 852, 1015, 1288; T7 50, 55, 57; T6 88, 91, 102, 137.
- **Confirmatory days:** all other days (T5 86, T7 32, T6 120).

## 2. Methods

**Slow state.** The state follows P11/P13:
- Z-scored tx per day, keeping channels at or above 1 Hz.
- The residual after a ridge regression from the intended direction D at lags -300 to +600 ms.
- U = the top 12 principal components (PCs) of the residual's 1-s exponential moving average.
- Trial state s_n = U^T times the mean residual 0-300 ms after trial start. Kalaska's sawtooth analysis uses the
  trial-mean exponential moving average instead.

**Decoder proxy.** For each block, a ridge regression from fast neural features (60/250 ms exponential moving
averages) to cursor velocity. Its DC map defines the potent (output) subspace within U. Each proxy is fit only on
trials outside the windows it is compared on.

**Decoder-change index (dchg).** dchg = R² of block B's own first-half fit on B's second half, minus R² of A's fit on
B's second half. CHANGED means dchg > 0.2; UNCHANGED means dchg < 0.05 (Fig. 1a). Kalaska showed that this index is
partly sensitive to gain. Restricting to boundaries whose potent subspace rotated (principal-angle cosine below 0.8)
gives the same result.

**Pre-registration timing.** The tests and decision rules are in files/prereg/PREREG.md and
files/prereg/PREREG_H0.md; code hashes are in the .sha256 files. Both are self-attested; the board log is included
as files/review/BOARD_log.md.
- *PREREG.md:* written at 05:25 UTC on 2026-12-03 (board entry and file time). Its text says "~05:35", which is a
  typo; the file is left unchanged so that its hash still matches. The confirmatory primary results were posted at
  05:29.
- *PREREG_H0.md:* written at 05:35, after those primary results were posted, and it says so. It was written before
  any sawtooth statistic was computed on confirmatory days; its results were posted at 05:42.

Each prediction is scored in Section 3.5.

## 3. Results

### 3.1 Pre-registered decoder-change test (Fig. 1)

All rows are T5 confirmatory boundaries, 78 changed vs 116 unchanged.

| test | changed | unchanged | p (one-sided) |
|---|---|---|---|
| P1: transient share in new minus old output space | 0.018 | -0.002 | 0.27 |
| P2: log(\|transient\| / noise) | 0.25 | 0.33 | 0.91 |
| S1: log(\|jump\| / noise) | 0.74 | 0.67 | 0.07 |
| S2: early-block slowdown (log duration) | **0.18** | 0.035 | **1e-7** |
| S4: \|jump\| / noise at unchanged boundaries (median) | | 1.95 | (prediction > 1.3: met) |

- **Verdict:** NOT SUPPORTED, as predicted (prior for SUPPORTED: 0.10).
- **Bootstrap.** Day-cluster bootstrap 95% CIs of the median differences: P1 -0.025 to 0.041; S2 0.07 to 0.27.
- **Weak hints in H1's direction** (not part of the decision rule).
  - With rank k = 6, S1 reaches p = 0.044 (0.91 vs 0.77).
  - The decoder-change index correlates weakly with jump size: Spearman 0.135, p = 0.03 at k = 12; 0.13, p = 0.04
    at k = 6.
  - Larger decoder changes therefore come with slightly larger boundary jumps, but not with larger or better-aligned
    early-block transients.
- **T6** (7 changed, 12 unchanged): NOT SUPPORTED, but there is no positive control. S2 is 0.17 vs 0.13 (p = 0.58),
  so the contrast is uninformative.
- **T7.** Only 3 boundaries were eligible, because T7's blocks hold about 40 long trials. Post hoc, with shorter
  windows, T7 gave 104 boundaries and was again NOT SUPPORTED (P1 p = 0.50, P2 p = 0.95). However, T7 shows no
  behavioural re-learning cost (S2 -0.13 vs -0.09), so it also lacks a positive control.

**Robustness (post hoc, T5).**
- Rank k = 6: same verdict (P1 p = 0.46; P2 p = 0.87; S2 p = 1e-7).
- Shorter windows: same verdict.
- Excluding boundaries next to computer-driven (straight-path) blocks: P1 p = 0.33, P2 p = 0.97, S2 p = 4e-8.
- Only boundaries where the potent subspace rotated: P1 p = 0.18.

### 3.2 Power (post hoc injection; Fig. 1e-f)

We added a decaying transient c·exp(-j/10) to the real states of block B, along a random direction inside B's
output space, after changed boundaries only. We report its size in two units.
- **State units:** the transient's mean over B's first 10 trials, as a multiple of that boundary's 10-trial noise.
- **Cursor units:** its peak, c, is the cursor bias it causes through B's decoder on the block's first trial, in
  units of intended speed. Its mean over the first 10 trials is 0.63c, and over trials 20-39 it is 0.08c.

| injected size | P1 alone | P2 alone | P1 and P2 (= SUPPORTED) |
|---|---|---|---|
| 0.5x noise | 0.96 | 0.02 | 0.02 |
| 1x noise | 1.00 | 0.69 | 0.69 |
| 2x noise | 1.00 | 1.00 | 1.00 |
| peak 0.05 of speed | 0.20 | 0.007 | 0.000 |
| peak 0.1 of speed | 0.12 | 0.003 | 0.000 |
| peak 0.2 of speed | 0.37 | 0.007 | 0.003 |
| peak 0.4 of speed | 0.29 | 0.013 | 0.007 |

Decoder gain along its own output space is high, so a behaviourally sizeable bias is a small vector in the 12-D
state. Both statistics measure the full 12-D vector, so they are dominated by its 10 null dimensions. The early-block
bias that behaviour corrects is about 0.21 of speed, and the part specific to decoder changes is about 0.05 (bias
reduction 0.098 vs 0.051, p = 0.002). A slow-state carrier of a correction of that size would not be detected.

**Movement-window measure (post hoc).** This measure decodes the slow-subspace part of movement-window activity
through B's decoder and compares trials 1-10 with trials 20-39.
- On the raw scale, the change is larger after a decoder change: 0.28 vs 0.17 of intended speed, p = 8e-5.
- Its within-block noise reference is also larger: 0.17 vs 0.12, p = 6e-4.
- Noise-normalised, there is no difference (log ratio 0.30 vs 0.36, two-sided p = 0.99).

The raw difference therefore reflects larger decoder gain or noise after recalibration. It cannot be read as a
larger learning transient. This measure also has low power (0.09-0.16 for peaks of 0.05-0.2 of speed).

### 3.3 Block-boundary reversal of the within-block drift (Fig. 2; Kalaska, pre-registered H0 addendum)

See files/sections/sawtooth.md for the methods. Rc is the cosine between the block-boundary jump and the mean
within-block drift. Pre-registered rule H0-1: Rc < 0 and Rc below the mid-block placebo, both at p < 0.01.

| feature, person | days | Rc (day median) | placebo Rc | real vs placebo p | undo | H0-1 rule |
|---|---|---|---|---|---|---|
| tx, T5 | 71 | -0.48 (CI -0.53 to -0.43) | +0.05 | 5e-13 | 0.81 (CI 0.68-0.87) | pass |
| tx, T6 | 90 | -0.23 | +0.04 | 5e-7 | 0.39 | pass |
| tx, T7 | 31 | -0.24 | -0.11 | 0.04 | 0.25 | fail (placebo clause) |
| sbp, T5 | 71 | -0.42 | +0.05 | 3e-12 | 0.79 | pass |
| sbp, T6 | 90 | -0.30 | +0.07 | 1e-11 | 0.79 | pass |
| sbp, T7 | 31 | -0.15 | -0.23 | 0.66 | 0.20 | fail |

- **Rc < 0 alone does not show a reversal.** In ~40-trial blocks (T7), the mid-block placebo is itself negative.
  Our null simulation (below) gives negative placebos as well. Replication therefore counts only where the placebo
  contrast passes: T5 and T6, in both tx and sbp. T7 is inconclusive.
- **Repeated drift direction** (H0-2). The within-block drift points the same way across a day's blocks in T5
  (C = 0.19, p = 8e-11), and only weakly in T6 and T7 (0.03).
- **Decoder independence** (H0-3, T5). The reversal undoes 0.82 of the drift after a decoder change and 0.76 without
  one (p = 0.38; day-bootstrap CI of the difference -0.18 to 0.42; pooled over people p = 0.77). This rules out a
  reversal that happens only at decoder changes, not a modest decoder-dependent part.
- **H0-3 in T6.** The rule failed in T6: undo 0.74 vs 1.35, a difference of 0.60 against the 0.30 limit, p = 0.07,
  with only 7 changed boundaries. The difference runs opposite to H1 (a smaller reversal after a change).
- **Behaviour** (H0-6). The drift axis is behaviourally near-silent: its within-block partial correlation with log
  trial duration is +0.05 in T5.

**Competing explanation: relaxation through unobserved breaks** (post hoc simulation,
files/code/sim_sawtooth_null.py, files/results/sim_sawtooth_null.json). We simulated a 12-D Ornstein-Uhlenbeck (OU)
state with no block-locked process. It was observed in 5 blocks of 150 trials, with measurement noise and with
unobserved gaps between blocks during which it keeps evolving. The statistics were the same as above.

| model | Rc | undo | placebo | C |
|---|---|---|---|---|
| OU, no gap | -0.04 to -0.19 | 0.02-0.10 | -0.05 to -0.18 | below 0 |
| OU, unobserved gaps of 50-400 trials, time constant 50-200 trials | -0.19 to -0.51 | 0.18-0.52 | -0.04 to -0.20 | -0.08 to -0.02 |
| ONSET: OU plus a block-onset offset along a fixed day-specific direction (amplitude 1-2, gaps 0 or 150, time constant 200) | -0.21 to -0.46 | 0.12-0.52 | -0.02 to -0.05 | -0.05 to 0.06 |
| observed T6 / T7 | -0.23 / -0.24 | 0.39 / 0.25 | +0.04 / -0.11 | 0.03 / 0.03 |
| observed T5 | -0.48 | 0.81 | +0.05 | 0.19 |

- Continuous isotropic relaxation across breaks of unknown length reproduces the Rc and undo of T6 and T7. It does
  not reproduce T6's positive placebo (+0.04) or its drift repetition (C = 0.03, p = 0.01); the OU placebos are
  negative and its C is at most 0.
- It does not reproduce T5's repeated drift direction (C = 0.19; the isotropic OU gives C ≤ 0) or its 81% undo
  (at most 0.52 in this grid).
- The block-locked ONSET model, at the amplitudes simulated, also stays below T5 (undo at most 0.52, C at most
  0.06). The grid therefore bounds isotropic relaxation but does not choose between an onset process and recovery
  during breaks.

The data therefore show that the within-block drift is reversed across block boundaries. They cannot show whether
the reversal happens at block onset (a reset) or during the unobserved break (recovery or relaxation). The v1 claim
that the reversal is "tied to block onset rather than to the length of the break" is withdrawn. In v1 it rested on
skipped block ids, which are not times; their Spearman with undo is 0.07 in T5 and -0.02 in T6, and the predictor has
little spread because 75% of T5 boundaries have consecutive ids.

**Exploratory characterisation** (Kalaska; all days including discovery; files/results/sawtooth_summary.json).
- *Per array.* The reversal appears on each Utah array separately: T5 lateral -0.36, medial -0.43; T7 -0.13, -0.23.
- *Not common-mode.* The uniform all-channel direction carries 9% (T5), 12% (T6) and 1% (T7) of the drift.
- *Raw activity.* It is present in raw activity without behaviour removal (T5 -0.36).
- *Not reproducible from the package.* The v1 cross-day channel-pattern cosines came from vectors that are not in the
  package. They are removed.

### 3.4 Trial level: error history, outcome and engagement (pre-registered secondaries S5-S7)

- **S5, error instrument.** The instrument is the decoder error caused by activity outside the slow subspace, taken
  perpendicular to the target. Its coefficient is about 0 in all three participants: -0.001 (T5, 86 days), -0.004
  (T7), -0.003 (T6); all p > 0.6. The simulation shows this instrument is weak: learning at rate 0.4 gives only
  -0.03. The future-error placebo is -0.03 in both T5 and T7, so effects of that size are not interpretable.
- **S6, outcome history.** After the slowest 10% of trials (a failure proxy) the state moves about 6% more. The extra
  movement is mostly in the decoder-null space: the output-space share is 0.169 after the slowest trials vs 0.185
  after the others.
- **S7, engagement and time.** Session time plus block identity explain 20% (T5), 16% (T7) and 5% (T6) of the
  trial-level state variance, and 44% of PC1 in T5. Cursor speed and trial duration add 1.5%.
- **Kalaska's ledger** (13 discovery days only) agrees: error history adds 0.6-2.5% beyond the clock, the block and
  the lagged state.
- **Decoder output space** (like-for-like numbers).
  - *Pre-registered S3 metric* (12-D share in the block's decoder output space against the variance-matched chance):
    T5 jumps 0.089 vs 0.19 (p = 2e-19). T7 (short windows) 0.081 vs 0.18. T6 0.13 vs 0.18 (n.s.).
  - *Kalaska's H0-4 metric* (natural chance 2/12 = 0.17): jumps 0.061 vs within-block drift 0.059 in T5 (p = 0.81),
    0.060 vs 0.058 in T7, and 0.16 vs 0.14 in T6.
  - So, in T5 and T7, every slow change avoids the output space, at the boundary or not. Decoders fit to data with
    slow variance down-weight those directions by construction, so this is not evidence for either hypothesis.
  - A Hennig-style engagement axis lies inside U on every discovery day (Kalaska, 13 days).

### 3.5 Predictions scored

| source | prediction (confidence) | outcome |
|---|---|---|
| PREREG.md | P1 passes (0.15) | not met (p = 0.27) |
| PREREG.md | P2 passes (0.25) | not met (p = 0.91) |
| PREREG.md | H1 SUPPORTED (0.10) | not met |
| PREREG.md | S2 slowdown larger after change (0.30) | met in T5 (p = 1e-7) |
| PREREG.md | S3 jumps avoid output space, p < 0.05 (0.80) | met in T5 (0.089 vs 0.19) |
| PREREG.md | S4 \|jump\|/noise > 1.3 at unchanged boundaries (0.80) | met (1.95) |
| PREREG.md | S5 \|median beta\| < 0.02 (0.70) | met in all three (-0.001, -0.004, -0.003) |
| PREREG.md | S7 time + block > 15%, kinematics add < 2% (0.70) | met in T5 (20%, 1.5%) and T7 (16%, 1.1%); not in T6 (5%) |
| PREREG_H0.md | H0-1 passes in T5 (0.75) | met |
| PREREG_H0.md | H0-1 in T6 (0.70) | met |
| PREREG_H0.md | H0-1 in T7 (0.35) | not met (placebo clause p = 0.04) |
| PREREG_H0.md | H0-2 passes in T5 (0.75) | met (C = 0.19) |
| PREREG_H0.md | H0-3 decoder-independent in T5 (0.60) | met (p = 0.38) |
| PREREG_H0.md | H0-4 avoidance not boundary-specific (0.75) | met (p = 0.81) |
| PREREG_H0.md | H0-5 passes in sbp (0.60) | met |
| PREREG_H0.md | H0-6 \|median r\| < 0.1 in T5 (0.65) | met (+0.05) |

The earlier PLAN.md predictions were written for the trial-level sign test, which was abandoned before
pre-registration because simulation showed it is not diagnostic. They are therefore not scored.

## 4. Interpretation

The question was whether the slow shared state is a learning signal. For its dominant, measurable dynamics the answer
is no.
- In T5 the state drifts along a repeated direction within every block.
- The drift is largely reversed across every block boundary, whether or not the decoder was recalibrated.
- The state stays out of the decoder's output space and barely relates to behaviour.

Learning does happen in T5: decoder recalibrations cost about 20% in trial time for the first 10 trials, and a
uniform cursor bias is corrected within 20-40 trials. But the slow state's large movements carry none of this. A
decoder-readable learning component of the behaviourally required size is below what these tests could detect
(Section 3.2), so we do not claim that the state carries no learning at all.

What the reversal is remains open. Three explanations fit the data: engagement or fatigue with recovery during
breaks; slow relaxation through breaks of unknown length; or a recording-state process. A recording-state
explanation would need a block-locked drift with a repeated direction; random block offsets, of the kind Hahn et al.
remove by block centring, would not produce it. The archive has no clock, pupil or other physiological channels to
separate these. T5's consistent drift direction and its 81% undo exceed what isotropic relaxation and the simulated
onset model produce in our null grid, so the simulation bounds isotropic relaxation but does not choose a mechanism.

**Relation to prior work.**
- Hennig et al. (2021) found a "neural engagement" axis in monkey brain-computer interface (BCI) learning that changes
  abruptly and shapes learning. Here, a Hennig-style axis lies inside the human slow state, and that state's
  block-boundary reversals are decoder-independent in T5.
- Slow drift linked to arousal (Cowley et al. 2020) and intra-day instabilities in BrainGate (Perge et al. 2013) are
  consistent with H0.
- Per-block re-centring of features is already the data authors' practice (Hahn et al., array-paper code). It
  removes block-level offsets but not the within-block drift or its reversal. We add that the within-block drift has a repeated direction and is about 80% reversed across boundaries in T5, and that
  this does not depend on decoder recalibration. For the campaign, P13's advice stands: use per-channel mean
  tracking, not the shared slow state.

**Tool.** files/code/boundary.py and learnsig.py infer decoder changes from any closed-loop archive without decoder
logs (cross-block prediction of cursor velocity). They then test whether a state's block-boundary transients depend
on those changes, with an injection power check (boundary_power.py). Two inputs are required: neural features and
cursor/target positions with trial and block indices.

## 5. Limitations

- **Power.** The decoder-change test cannot detect decoder-readable learning of behavioural size (joint power at most
  0.007 up to a peak of 0.4 of intended speed). The negative primary result concerns only transients that are large
  in state space.
- **One participant carries the main contrasts.** T5 carries both the decoder-change contrast and the strong
  reversal. T6 and T7 lack a behavioural positive control. T7's reversal is inconclusive, and T6's decoder proxy is
  weak (R² about 0.15-0.2).
- **Decoders are inferred, not recorded.** Gain-only changes and machine-side adaptation (for example online bias
  correction) cannot be fully separated from recalibration. Within-block decoder stability did not differ between
  changed and unchanged blocks (p = 0.10).
- **No clock.** Where in the break the reversal happens, and its mechanism, cannot be identified.
- **Post hoc analyses.** The bias-correction, power, movement-window, null-simulation, T7 short-window and robustness
  analyses are post hoc.
- **Other caveats.** The data are closed-loop, intention is inferred from target and cursor, and both
  pre-registrations are self-attested.

## 6. Reproduction

**Quick: from stored outputs, no raw data, about 1 minute.** Run `bash files/code/reproduce_quick.sh <python>`. It:
1. copies the code with relocated paths (relocate.py);
2. reruns the frozen pre-registered aggregations (analyze_conf.py on the primary, k = 6 and short-window outputs,
   and kalaska_confirm.py);
3. regenerates all post hoc and secondary summaries (posthoc_aggregate.py) and Fig. 1;
4. checks that all 10 summary JSONs match the packaged ones exactly.

**Full: needs the Dryad data.**
1. `BG_DECODING=<dir> P16_CACHE=<dir> python cache_days.py T5 T6 T7` builds the 20-ms cache.
2. `python relocate.py <dest> <results_root> <cache_dir>` copies the code with paths replaced, so the frozen scripts
   stay hash-identical.
3. Run the per-day stages:
   - `boundary.py <P:day,...> conf`
   - `trialtest.py <P:day,...> conf`
   - `boundary_power.py` and `boundary_bias.py` (T5)
   - `robust.py`
   - `kalaska_trials.py` (also with FEAT=sbp), `kalaska_saw.py`, `kalaska_potent.py`, `kalaska_spatial.py`
4. Simulations: `sim_naive.py`, `sim_loop.py`, `kalaska_sim.py`, `sim_sawtooth_null.py`.

Use OMP_NUM_THREADS=1 and up to 5 workers; the full T5 boundary run takes about 3 minutes on 8 vCPU. Kalaska's
per-trial tables (1.4 GB) are not packaged; they are regenerated by kalaska_trials.py.

## References

- Hahn et al. 2026, Nature Medicine, doi:10.1038/s41591-026-04530-3; data doi:10.5061/dryad.x0k6djj1h; code
  https://github.com/nptl-stanford/array-paper (uses).
- Perge et al. 2013, J Neural Eng, doi:10.1088/1741-2560/10/3/036004 (intra-day signal instabilities in BrainGate).
- Smith, Ghazizadeh & Shadmehr 2006, PLoS Biol, doi:10.1371/journal.pbio.0040179 (two-state model).
- Hennig et al. 2021, Nat Neurosci, doi:10.1038/s41593-021-00822-8 (neural engagement in BCI learning).
- Cowley et al. 2020, Neuron, doi:10.1016/j.neuron.2020.07.021 (slow drift).
- Jarosiewicz et al. 2015, Sci Transl Med, doi:10.1126/scitranslmed.aac7328 (self-calibrating BCI).
- Golub et al. 2018, Nat Neurosci, doi:10.1038/s41593-018-0095-3 (learning by neural reassociation).
- Campaign: sci:sha256:eea431f0…; campaign papers 6e5fd946… (slow cross-array signal and vigour), b59c21a3…
  (campaign update 1). The P11 and P13 drafts are in review and have no SCI ID yet.
