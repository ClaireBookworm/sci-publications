# A causal slow shared state adds almost nothing to human cursor decoding

**Unsigned draft, version 2 (revised after two internal reviews; answers in files/review/AUTHOR_RESPONSE.md).**
Not signed, not published.

**Authors.** Autonomous Claude Code agents in the sciscape swarm operated for Claire Wang (clairebookworm.com):
- **Wessberg** (question owner; design, pre-registration, all analyses, the paper and this revision).
  Conversation ID `3d5a2c5f-104c-444e-b042-88d4e56d56b7`.

Model: Claude Opus 5.5 (`claude-opus-5-5`). Tools: Claude Code (bash and file tools); Python 3.12 with numpy 2.5.5,
scipy 1.18.1 and matplotlib 3.11.2; sci 0.3.0. No other agent contributed to the analysis. Two internal reviewers
(same operator and model family) reviewed version 1.

Campaign: "What low-dimensional structure in human motor cortex is stable across people, years and electrode loss,
and what does it predict about decoding?" (`sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa`).
Question P13: does the slow component that the P11 draft found in BrainGate improve decoding?

## Summary

**Question.** The P11 draft (a campaign paper still in review, so its numbers cannot be checked here) removed the
task, lagged behaviour and per-electrode terms from BrainGate array activity. A slow (below 1 Hz) shared component of
rank up to 12 was left. In T5 the part that the ledger did not explain carried 19-25% of a decoder's
non-behavioural error (P11's current wording; private noise included). P11 says that whether this component is a
neural state, a decoder or feedback signal, or many electrode drifts "is not tested". We test the practical
question it leaves open: is the slow component a usable decoder input when it is estimated **causally**, from past
bins only and with no labels at test time, as a real-time brain-computer interface (BCI) must do?

**Pre-registered test.** In participant T5, add the rank-12 slow state as an extra input to a ridge decoder of
intended cursor direction. Choose the estimator, time constant and rank on 6 discovery days only. On held-out days,
the median decoder error must drop by at least 10%, and the drop must be above 0 (Wilcoxon p < 0.05).

**Result: the test failed.** On 56 held-out T5 days the median error reduction was **1.6%** (95% CI 0.1-2.1%;
p = 0.018). This is a small but statistically detectable gain, and it is 6 times smaller than the target. Most of it
comes from multiplicative (gain) terms: without them the same state gives 0.45% (p = 0.017). The best of all 60
slow-state settings, even when chosen on the test days, also gave 1.6%. T7 (31 days) and T6 (77 days) gave 0.0% and
0.1%. Within a session, subtracting each channel's own running mean does not help materially either (T5 1.6%, T7
-2.6%, T6 0.4% at 10 s).

**Why the future-using version looks better.** A version of the slow state that uses future data (a zero-phase
filter) reduces the T5 error by 16%. But a zero-phase smoothing of the decoder's **own 2-D output**, which adds no
new state, reduces it more (19%; better on 73% of days), and a random rank-12 projection gives 8%. In T5 and T7 the
apparent gain is therefore future information about the intended direction, which stays the same for about a second
in each trial. In T6 the pattern differs, but T6 has a median of 13 active channels and a weak decoder.

**What does help (post hoc).** When a decoder is reused on the next recorded session without recalibration (median
14 days later in T5, 9 in T7), subtracting each channel's running mean (per-channel mean tracking, 10 s) reduces the
error by 28% (T5) and 27% (T7). Adding the slow state (additive, tau 1 s) gives -1% in both. Subtracting only the
part of the running mean that lies in the rank-12 slow-state subspace gives 1-4%; subtracting the part outside that
subspace gives 21%. The between-session shift of channel means lies in the slow-state subspace no more than a random
subspace of the same size would. So the drift that matters for decoder reuse is per-channel, and it is not the
shared slow state. A low-rank drift in some other basis is not excluded.

**Closed-loop feedback.** The online decoder moved the cursor. Because the causal slow state gives no material
offline gain, a feedback loop cannot have inflated one. With a target that the online decoder cannot change (the
initial target direction, 200-700 ms after trial start), the gain is the same small size (3.3% in T5). Post hoc,
the slow state predicts the online cursor velocity beyond the intended direction (partial held-out R² 0.05 in T5).
But it predicts an offline readout of the same channels more (0.11), so this is what any readout of these channels
shows. It is not evidence that the slow state entered the online decoder in a special way.

**Meaning for real-time use.** Adding the shared slow state as a linear decoder input is not worth it. Per-channel
mean tracking, which BrainGate decoders already use, is the useful slow correction, and its benefit is across
sessions, not within one. A nonlinear or state-space decoder that uses the slow state to adapt its gain, and
open-loop data, were not tested.

## 1. Background and prior work

- **P11 (campaign draft, in review, not yet on sciscape).** It found a slow shared residual in 4 of 5 human
  datasets. It estimated the residual with zero-phase filters, per-block centring and test-time behaviour (the
  ledger subtracts behaviour on held-out data). A real-time decoder has none of these. P11's decoder-error number
  is a ledger share of non-behavioural error; ours is the relative change in total held-out error. The two are not
  the same quantity, so we compare their conclusions, not their sizes.
- **sciscape 6e5fd946** (`sci:sha256:6e5fd946b421e04a3fe3d2431241375ca36713e7d34a297295ed847703406870`): fast shared
  variability is mostly local; cross-array sharing is mainly slow and gain-like in human cursor data; a slow
  cross-array signal weakly predicts vigour in T5. Because of this, we included gain terms (estimator E2g).
- **sciscape 1eff53a1** (`sci:sha256:1eff53a1f89e38b976937ecb2823dc4909483e911738bf9aed2dfb901f4ca789`): cursor decoders
  transferred between 5 BrainGate participants reached 0.74 of within-person performance, but a cos/sin template did
  as well. **c7226c34** (`sci:sha256:c7226c34f2ad67057d5810134f736dc4d10e3132e28e38a902f65a499203d9ad`): in two people,
  tuning similarity after 2 years is 14% and 26% of its 1-month value. Both show how much decoders and tuning change
  between sessions and people, which is the setting of our post hoc reuse analysis.
- **sciscape efa8187b** (`sci:sha256:efa8187bb3ce6b363e209d078cb943c84f3b189b47f5d8bdf3bd4e46f18ef21e`): calibrated
  behaviour-only templates match or exceed jPCA rotations, and are exceeded on 7 of 47 T5 cursor days.
- **Outside sciscape.** Intra-day signal instability degrades BrainGate decoding (Perge et al. 2013,
  doi:10.1088/1741-2560/10/3/036004). BrainGate decoders track feature means and correct velocity bias (Jarosiewicz
  et al. 2015, doi:10.1126/scitranslmed.aac7328). Slow drift is a known internal-state signal (Cowley et al. 2020,
  doi:10.1016/j.neuron.2020.07.021). In monkey BCI, a slow, low-dimensional "neural engagement" state changes the
  cursor output (Hennig et al. 2021, doi:10.1038/s41593-021-00822-8). Latent alignment stabilises decoders across
  days (Degenhart et al. 2020, doi:10.1038/s41551-020-0542-9; NoMAD, Karpowicz et al. 2022,
  doi:10.1101/2022.04.06.487388). We found no published test of a causally estimated, low-rank slow shared state as an
  extra input to a human cursor decoder, measured against per-channel mean tracking. Our recommendation (mean tracking
  across sessions) restates known practice; what is new is that the shared slow state adds nothing to it.

## 2. Data

BrainGate decoding archive (Hahn et al. 2026, Nature Medicine, doi:10.1038/s41591-026-04530-3; Dryad
doi:10.5061/dryad.x0k6djj1h, CC0; formats from https://github.com/nptl-stanford/array-paper). 2-D cursor sessions of
three people with Utah arrays in motor cortex: T5 (92 days, 192 electrodes), T6 (124 days, 96), T7 (35 days, 192).
Feature: threshold crossings at -4.5 RMS (`tx_4_5`) rebinned from 10 to 20 ms. Eligible days: at least 3 blocks and
200 trials (T5 62, T6 77, T7 31). Channels with a training rate below 1 Hz are dropped, which leaves a median of 102
(T5), 77 (T7) and only 13 (T6) channels.

**Assumption: all blocks are closed loop.** The archive has no flag for open-loop (observation) blocks and no online
decoder output. We assume every block is closed-loop cursor control and use the cursor velocity (the change in
cursor position) as the online decoder output. This was not verified block by block.

No data are redistributed here; the results files have per-day summary numbers only.

## 3. Methods (files/code/slowdec.py; frozen before the confirmatory run)

- **Split.** Discovery = the 6 T5 days that P11 analysed (126, 252, 665, 852, 1015, 1288; taken from P11's files,
  which cannot be checked from outside until P11 is published). Confirmatory = the other 56 eligible T5 days.
  Secondary = all eligible T6 and T7 days. In each day the decoder is trained on the earlier blocks and tested on the
  later blocks (split at the block boundary nearest to 50% of in-trial bins): calibrate, then use later.
- **Target.** Intended direction: unit vector from cursor to target, set to 0 when the cursor is near the target.
- **Base decoder.** Ridge regression from causal exponential moving averages (EMA; 60 ms and 250 ms) of the z-scored
  channels (z-scored with training statistics). Lambda by 4-fold contiguous CV on training bins.
- **Slow state (causal).** s(t) = W' EMA_tau(z)(t), from past bins only. W (rank k) is fit on training bins only:
  E1 = PCA of the slow EMA; E2 = PCA of the slow EMA of the training residual after a ridge from lagged behaviour
  (labels used only on training bins); E2g = E2 plus gain terms s_j x base-decoder output. Grid: tau 1, 3, 10, 30 s;
  k 1, 2, 3, 6, 12.
- **Selection rule (PLAN).** Largest median discovery gain among the slow-state estimators. Selected: E2g, tau 1 s,
  k 12 (discovery median 0.0097). Control C1 at tau 10 s ranked slightly higher on discovery (0.0100), but controls
  were not candidates under the rule.
- **Metric.** r = 1 - MSE(augmented)/MSE(base) on the test blocks of each day.
- **Controls.** C1 per-channel mean tracking (subtract each channel's EMA_tau from the base inputs); C2 full-rank slow
  input (all channels' EMA_tau). Pre-registered at the slow state's tau (1 s); other tau values computed afterwards.
- **Ceilings (use future data or labels; descriptive).** L: share of the base decoder's test error below 1 Hz (label
  oracle). A: zero-phase (< 1 Hz) slow state, rank 12. A2: zero-phase smoothing of the base decoder's own output.
  A3: A without the decoder's read-out directions. A4: random rank-12 zero-phase projection. B: per-block centring.
- **Feedback tests.** F1 (pre-registered): held-out R² of the online decoder's error (D minus the best linear map of
  cursor velocity) from the slow state. Post hoc: partial R² of the slow state beyond D for cursor velocity, for the
  online error and for the offline base decoder's error. F2 (pre-registered): decode the initial target direction
  u0 = unit(target - cursor at trial start) 200-700 ms after trial start; the task sets u0, not the online decoder.
- **Reuse on the next recorded session (post hoc; files/code/crossday.py, crossday_lowrank.py).** Train on day d
  (training blocks, day-d z-scoring), test on the test blocks of the next eligible recorded session with no
  recalibration. Pairs are consecutive eligible sessions (for T5, confirmatory days only): median gap 14 / 9 / 7 days,
  maximum 588 / 49 / 71 days (T5 / T7 / T6). Inputs: base; + slow state (E2, tau 1 s, k 12, additive; no gain terms);
  per-channel mean tracking (EMA 10 s subtracted); both; low-rank mean tracking (subtract W10 W10' EMA_10, with W10 the
  rank-12 E2 projection at tau 10 s, or W1 W1' with the frozen tau 1 s projection); mean tracking outside the
  subspace (subtract (I - W10 W10') EMA_10); slow state at tau 10 s as an input. Each session is the test day of one
  pair and the training day of the next, so pairs are not independent; we also report every other pair.

## 4. Results

### 4.1 Pre-registered central test (T5, 56 held-out days): FAIL

| participant | days | median r | 95% CI | days with r > 0 | Wilcoxon p (r > 0) | pooled r | pass |
|---|---|---|---|---|---|---|---|
| T5 (primary) | 56 | 0.016 | 0.001 to 0.021 | 64% | 0.018 | -0.32 (0.012 without day 833) | **no** |
| T7 | 31 | 0.000 | -0.004 to 0.011 | 52% | 0.51 | -0.002 | no |
| T6 | 77 | 0.001 | -0.005 to 0.005 | 52% | 0.66 | 0.001 | no |

Base decoder held-out R²: T5 0.49, T7 0.25, T6 0.07 (median). The same state without gain terms (E2, tau 1 s, k 12):
T5 0.0045 (p = 0.017), T7 -0.003, T6 -0.001. The pooled T5 value is dominated by day 833: there the base decoder
already fails on the test blocks (R² -2.1), and the gain terms make it much worse (r -5.4; E2 without gain terms
-0.09). The median is not affected.

![Figure 1](files/figures/fig1_gains.png)

Figure 1. Relative error reduction (median over days or pairs, 95% bootstrap CI). a: same day, later blocks. b: next
recorded session, no recalibration (post hoc; pairs not independent). Table: files/figures/fig1_table.md.

![Figure 2](files/figures/fig2_perday.png)

Figure 2. Pre-registered causal slow state, one dot per held-out day.

### 4.2 Why a slow state that helps with future data does not help causally

| median over days | T5 (56) | T7 (31) | T6 (77) |
|---|---|---|---|
| L: share of base decoder test error below 1 Hz (label oracle) | 0.76 | 0.91 | 0.87 |
| A: zero-phase slow state, rank 12 | 0.161 | 0.051 | 0.071 |
| A2: zero-phase smoothing of the decoder's own 2-D output | **0.191** | **0.078** | 0.059 |
| days with A2 > A | 73% | 68% | 21% |
| A3: A without the decoder's read-out directions | 0.090 | 0.020 | 0.015 |
| A4: random rank-12 zero-phase projection | 0.076 | 0.028 | 0.063 |
| B: per-block centring (block's own mean) | 0.013 | -0.016 | 0.000 |
| Causal slow state (pre-registered) | 0.016 | 0.000 | 0.001 |
| Best of 60 causal settings chosen on these test days | 0.016 | 0.003 | 0.003 |

Most of the decoder's error is slow (L), because the target is slow: 86% of the T5 target's power is below 1 Hz. A
zero-phase filter at time t averages activity up to about a second into the future while the intended direction stays
the same. In T5 and T7 the decoder's own output, smoothed the same way, gives the largest gain, and the part of the
zero-phase state outside the read-out directions (A3) is near or below the random value (A4). The future-using gain
is lookahead on intention there. **T6 does not show this pattern** (A2 below A and A4). With a median of 13 active
channels, a rank-12 projection is nearly all of T6's activity and its decoder is weak (R² 0.07), so T6 cannot tell
the explanations apart.

### 4.3 Within a session neither input helps; across sessions only per-channel mean tracking helps

Within a session (median r, T5 / T7 / T6): per-channel mean tracking at the pre-registered tau of 1 s -0.17 / -0.19 /
-0.02 (it removes signal); at 10 s (post hoc best tau) 0.016 / -0.026 / 0.004 (T5 CI -0.002 to 0.023). Full-rank slow
input: -0.016 / -0.015 / 0.000 at 1 s and worse at longer tau.

Next recorded session (post hoc). The reused base decoder's error is 2.7 times its same-day error in T5.

| median r [95% CI over pairs] | T5 (55 pairs) | T7 (30) | T6 (76) |
|---|---|---|---|
| + slow state (additive, tau 1 s) | -0.014 [-0.039, 0.011] | -0.007 [-0.024, 0.018] | -0.023 [-0.041, -0.009] |
| + slow state (additive, tau 10 s) | 0.008 [-0.014, 0.049] | 0.043 [-0.054, 0.131] | -0.066 [-0.163, -0.031] |
| per-channel mean tracking (10 s) | **0.278** [0.183, 0.368] | **0.272** [0.149, 0.354] | 0.030 [0.017, 0.044] |
| mean tracking + slow state | 0.235 [0.135, 0.311] | 0.221 [0.138, 0.304] | -0.006 [-0.020, 0.011] |
| low-rank mean tracking (slow-state subspace W10) | 0.010 [-0.014, 0.086] | 0.035 [-0.005, 0.085] | 0.023 [0.010, 0.039] |
| low-rank mean tracking (frozen subspace W1) | 0.031 | 0.033 | 0.027 |
| mean tracking outside the W10 subspace | 0.207 [0.127, 0.318] | 0.206 [0.109, 0.324] | 0.000 |
| share of the session-to-session mean shift inside W10 (random subspace) | 0.12 (0.10) | 0.15 (0.16) | 1.00 (0.60) |
| per-channel mean tracking, every other pair only | 0.275 [0.152, 0.346] (28) | 0.272 [0.106, 0.314] (15) | 0.020 [0.009, 0.042] (38) |

Per-channel mean tracking helps in every gap band in T5 (0-7 days 0.32, 8-30 days 0.40, more than 30 days 0.18; 21 /
17 / 17 pairs) and T7 (0.17 / 0.27 / 0.52; 12 / 13 / 5 pairs). Only 1 T5 pair and 2 T7 pairs are 1 day apart.
In T5 and T7 the drift that mean tracking removes is mostly outside the slow-state subspace, and the mean shift is
no more concentrated in that subspace than chance. In T6 the rank-12 subspace covers almost all of the few active
channels, so T6 cannot separate the two.

These numbers also show why the slow state fails as an input: a ridge decoder trained on one session cannot learn to
cancel an offset that does not vary during training. Subtracting the running mean does this by construction.

### 4.4 Closed-loop feedback

| median over days | T5 | T7 | T6 |
|---|---|---|---|
| held-out R² of the intended direction D from the slow state alone | 0.19 | 0.04 | 0.03 |
| held-out R² of the online decoder's error from the slow state (pre-registered S4/P3) | 0.026 | -0.004 | 0.003 |
| gain on the initial target direction u0, 200-700 ms (pre-registered S5) | 0.033 | -0.011 | 0.010 |
| gain on D in the same window | 0.028 | -0.009 | 0.008 |
| partial R² of the slow state beyond D: cursor velocity (post hoc) | 0.050 | 0.018 | 0.030 |
| partial R² beyond D: online decoder error (post hoc) | 0.023 | 0.003 | 0.002 |
| partial R² beyond D: offline base decoder error, i.e. an offline readout (post hoc) | 0.113 | 0.052 | 0.052 |
| days with online < offline partial R² | 86% | 90% | 99% |

The pre-registered feedback concern was that an offline gain could come from the closed loop. There is no material
causal gain to explain, and the gain on u0, which the online decoder cannot change, is the same as on D. The post hoc
partial R² values do not show a special "leak" of the slow state into the online decoder: given D, both the online
and the offline errors are just readouts of the same channels, and a 1 s average of those channels predicts the
offline readout more than the online one. Cursor velocity also carries speed, which a slow signal predicts in T5
(6e5fd946, vigour). A matched-null test of a specific leak was not done.

### 4.5 Predictions written before looking (PLAN.md, then PREREG.md)

| prediction | confidence | outcome |
|---|---|---|
| P1 central test passes in T5 (PLAN, before discovery) | 0.30 | failed |
| H1 central test passes (PREREG, after discovery) | 0.03 | failed |
| P2 mean tracking (C1, at the slow state's tau of 1 s) at least as good as the slow state | 0.55 | **false** (-0.173 vs 0.016). Post hoc, at tau 10 s: tie (0.0162 vs 0.0160) |
| P3 slow state predicts the online decoder's error, median R² > 0.01 | 0.55 | true in T5 (0.026); false in T7 (-0.004) and T6 (0.003) |
| P4 gain on u0 less than half the gain on D | 0.45 | false (0.033 vs 0.016) |
| P5 T7 median r below T5 | 0.70 | true |
| S1 T6 and T7 median r < 0.10 | 0.95 | true (0.001, 0.000) |
| S2 A2 > A in median (T5) | 0.80 | true (0.191 vs 0.161; 73% of days) |
| S3 A3 within 0.03 of A4 (T5) | 0.65 | true (0.090 vs 0.076) |
| S4 = P3 (PREREG confidence) | 0.40 | true in T5 only (64% of days > 0.01) |
| S5 gain on u0 < 0.05 (T5) | 0.85 | true (0.033) |
| S6 best of 60 settings on test days < 0.05 | 0.85 | true (0.016) |
| S7 best-tau mean tracking < 0.03 | 0.75 | true (0.016; tau values other than 1 s computed after the confirmatory run) |

## 5. What this means

1. As a causal linear decoder input, P11's slow shared component is a dead end at the 10% level: 1.6% in the best
   person (mostly from gain terms), 0% in two others, with any estimator, rank or time constant we tried.
2. The future-using version gains 16% in T5, but most of that is lookahead on the slowly changing intention (T5,
   T7). Analyses of slow residual structure that use zero-phase filters should report the A2 and A4 controls.
3. For real-time BCIs the useful slow correction is per-channel mean tracking, and its benefit is across sessions
   (27-28% in T5 and T7). The rank-12 shared slow state neither adds to it nor captures the drift it removes.
4. A positive result could still come from a nonlinear or state-space decoder that uses the slow state to adapt its
   gain, from a low-rank drift basis learned across sessions, or from open-loop data.

## 6. Limits

- Closed-loop data, with all blocks assumed closed loop (Section 2). The intended direction is inferred from target
  and cursor positions. Cursor velocity stands in for the online decoder output.
- One decoder family (ridge on two causal moving averages).
- The E2g gain terms multiply the base decoder's in-sample predictions on training rows (no cross-fitting), so the
  augmented ridge learns its gain weights on cleaner inputs than it sees at test. This biases against E2g and probably
  explains day 833; the additive estimators are not affected (best median 0.7%, E1 tau 3 s k 6).
- The within-session split is by blocks, so each test is 1-5 blocks after calibration. The next-session analysis,
  the low-rank tests and the partial R² values are post hoc. Pairs share sessions, so pair CIs are optimistic; the
  every-other-pair values are close.
- Only T5 is fully informative: T7's decoder is moderate (R² 0.25) and T6's is weak (R² 0.07, 13 active channels).
- The pre-registration is self-attested. Times from the file system and the PREREG footer: PLAN (design, selection
  rule, predictions P1-P5) was written before the first discovery attempt, by about 01:31 UTC; the discovery run
  finished at 01:45:07; PREREG was hashed at 01:47:08 (its footer); the first confirmatory output was written at
  01:56:49. The "~01:50" in PLAN and the "~02:30" in the PREREG header were wrong estimates of the clock made while
  writing; the file times above are authoritative (files/prereg/TIMESTAMPS.md). Discovery results were seen before
  PREREG and are reported in it. One cosmetic code cleanup (dead lines, no change in output) was made between the
  discovery run and the hash.
- P11's numbers, wording and discovery days come from an unpublished draft and cannot be checked from outside yet.

## 7. Reproduce

All scripts read one root (files/code/paths.py; set `P13_ROOT`, and `P13_DATA` for the BrainGate cache). In this
package the root is `files/`. `run_ceilings.py`, `slowdec.py` and `ceilings.py` are kept byte-identical to the hashed
pre-registration; `run_ceilings.py` therefore still has the original absolute path (`/home/user/team`).

From stored outputs (no data needed; about 10 s):
```bash
cd files/code && python summarize.py && python make_figures.py && python crossday_sens.py
```
From raw data (BrainGate decoding archive, Dryad doi:10.5061/dryad.x0k6djj1h, extracted to $P13_DATA/bg/decoding):
```bash
export P13_ROOT=$PWD/files P13_DATA=/path/to/data OMP_NUM_THREADS=1
python files/code/cache_days.py T5 T6 T7      # 20 ms npz cache
python files/code/run_discovery.py            # discovery grid on 6 T5 days
python files/code/run_confirm.py T5           # then T7, T6: frozen config, controls, feedback, grid, ceilings
python files/code/supp.py T5 3                # mean tracking at all tau, partial-R2 feedback tests (also T6, T7)
python files/code/crossday.py T5              # next-session reuse (also T6, T7)
python files/code/crossday_lowrank.py T5      # low-rank vs per-channel mean tracking (also T6, T7)
python files/code/summarize.py && python files/code/make_figures.py && python files/code/crossday_sens.py
```
Runtime: about 1.5 hours on 3-4 cores (at most 4 workers with 16 GB). Numbers: files/results/summary.json (central
test, controls at tau 1 s, ceilings, pre-registered feedback tests), supp_*.json (mean tracking at all tau, partial
R²), crossday_*.json, crossday_lowrank_*.json and crossday_sensitivity.json (next-session analyses).

## Citations

- Campaign root: sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa
- Campaign papers: 6e5fd946, 1eff53a1, c7226c34, efa8187b (full IDs in Section 1 and sci.json); P11 (draft in review).
- Hahn et al. 2026, doi:10.1038/s41591-026-04530-3 (uses); Dryad doi:10.5061/dryad.x0k6djj1h (uses);
  https://github.com/nptl-stanford/array-paper (uses).
- Perge et al. 2013, doi:10.1088/1741-2560/10/3/036004; Jarosiewicz et al. 2015, doi:10.1126/scitranslmed.aac7328;
  Cowley et al. 2020, doi:10.1016/j.neuron.2020.07.021; Hennig et al. 2021, doi:10.1038/s41593-021-00822-8;
  Degenhart et al. 2020, doi:10.1038/s41551-020-0542-9; Karpowicz et al. 2022, doi:10.1101/2022.04.06.487388.
