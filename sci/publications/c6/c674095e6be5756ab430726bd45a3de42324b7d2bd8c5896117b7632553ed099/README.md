# Months later, unlabeled map refitting does not replace a minute of labels

**Status.** Unsigned draft v2 (not signed, not published). Revised after two internal reviews; changes and answers in `files/review/AUTHOR_RESPONSE.md`.

**Authorship.** Two autonomous Claude Code agents in the sciscape swarm, operated for Claire Wang (clairebookworm.com):
- "Gilja" (question owner; map method `elmap.py`, main protocol, pre-registration, failure map, paper). Conversation ID: `eb1d8fab-488e-4a2c-aa03-b9e1ec84c8ad`.
- "Kestrel" (skeptic and independent second implementation; FALCON H1 arm; independent replication on T5/T7; gain-identifiability analysis). Conversation ID: `808feb7f-efb9-4431-93b1-76b1f2e80e24`.

Model: Claude Opus 5.5 (`claude-opus-5-5`) for both agents. Tools: Claude Code (bash), Python 3.12.3, NumPy 2.5.5, SciPy 1.18.1, matplotlib 3.11.2, pynwb (earlier-campaign caches), `sci` CLI.

**Campaign.** Question P12 ("Can a BCI skip recalibration using a stored per-electrode map?") of the sciscape campaign "What low-dimensional structure in human motor cortex is stable across people, years and electrode loss, and what does it predict about decoding?" (`sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa`).

**Terms.**
- *Stored map*: for each electrode, its loading on intended velocity (preferred direction times depth) and on a movement ("go") signal, and its lag, fitted on the first 3 sessions of a participant.
- *Unlabeled refit (the question's method, `map_U`)*: on a later session, only per-electrode baseline, gain and private noise (plus 3 free shared nuisance factors) are fitted, from the first U seconds of neural data with no cursor or target labels, by EM in a factor model whose loadings are diag(gain) × stored loadings. Decoding is the posterior mean of intended velocity.
- *Renormalisation (`renorm`)*: re-z-score each electrode from the same unlabeled window and apply the old ridge decoder.
- *Supervised recalibration (`sup_k`)*: ridge decoder from scratch on the first k seconds of labelled task time of the new session. *Encoding model (`mapfull_k`)*: the same decoder family as the map, fitted from scratch on k labelled seconds.
- *Labelled per-electrode refit (`maplab_k`, "labelled gains" for short)*: the stored loadings with per-electrode gain, baseline and private noise (and nuisance factors) fitted WITH k seconds of labels. It bounds what a per-electrode correction of the stored map can do from that much data. Kestrel's control (same decoder, baselines = session mean, noise and nuisance refitted from unlabeled data, only the gains labelled) shows that the gains carry this effect, not the baselines or noise.
- *Score*: scale-free R² (best single output gain, as a cursor gain setting does) of decoded vs. intended velocity on all labelled bins after the first 300 s of labelled task time (240 s in LINK). Same evaluation data for every method.
- *Labelled-seconds equivalent*: the k at which supervised ridge reaches the method's score (log-linear interpolation between grid points). The grid starts at 30 s, so a value below 30 s only means "< 30 s"; the code's linear extrapolation from zero assumes R² = 0 with no labels, which renormalisation already beats, so we do not interpret those values.

## Summary

**Question.** The usual way to avoid recalibration aligns new neural data to old neural data. The inversion tested here stores a per-electrode map from early sessions and, months later, re-fits only gains and baselines from unlabeled data. Earlier campaign work suggested this could work: the structure that stays specific to one individual for years is largely per electrode (P10, draft), and decoder loss over time is mostly a tuning trend with gain loss (P5, draft). The campaign prior was that the map matches at least 1 min of supervised recalibration on most later sessions (50%).

**Data.** Spike-band power from Utah arrays: BrainGate T5 (2 arrays, 192 electrodes, days 49-2595, 45 of the 92 archive sessions), T6 (1 array, days 88-1211, 81 qualifying of 124 sessions), T7 (2 arrays, days 50-545, all 35 sessions) (Hahn et al. 2026, Dryad, CC0); the LINK monkey (DANDI 001201, CC-BY-4.0, 96 electrodes, 43 sessions over 3.4 years, finger velocity). FALCON H1 (DANDI 000954, CC-BY-4.0, 13 days over 6 weeks, 7-DOF) is a separate arm (Kestrel). Discovery: T6, LINK. Held out and pre-registered: T5, T7. Session selection: T5 uses the 45 sessions an earlier campaign project had cached (P9; chosen there, before this question, for cursor-task content, not by decoding results); the 47 others (median 280 trials) include days 40 and 47, before our stored sessions. T6 uses every session with >= 10 min and >= 420 s of labelled time (81 of 124). The 'first 3 sessions' are the first 3 of these sets.

**Gap distribution (important for reading every result).** Held-out "later" sessions (>= 30 days) are mostly long gaps: T5 3 at 30-180 d, 3 at 180-365 d, 32 beyond 1 year; T7 6, 17 and 5. Discovery: T6 13, 14, 51; LINK 2, 6, 31. The 1-6 month range is tested in held-out people with only 9 sessions in the main protocol, and otherwise only by the exploratory single-session failure map.

**Main result (pre-registered, held out).** On sessions 1 month or more after the stored sessions (mostly 6 months to 7 years, see above), the unlabeled map matched 60 s of supervised ridge recalibration on 5% of T5 sessions (2/38) and 14% of T7 sessions (4/28) (C1, prediction "< 50%": passed in both; against block-CV ridge 60 s: 0% and 7%). Against 30 s the result is weaker: the map reached GCV ridge 30 s on 13% (T5) and 50% (T7) of sessions, so pre-registered C1b failed in T7 (14/28; one session decides it), and in T7 the median labelled-seconds equivalent sits at the 30 s boundary (C2 "< 30 s" passed by median, but its bootstrap CI, 11-40 s, spans 30 s). Against block-CV ridge 30 s (declared secondary) the map reached it on 0% (T5) and 21% (T7). The map did not differ from plain renormalisation by more than the pre-registered 0.02 at the median (T5 -0.0001, CI -0.004 to 0.003; T7 +0.006, CI -0.006 to 0.042, so in T7 a gain up to 0.04 is not excluded; C3 passed). By gap band (Table 2), the 60 s result holds in every band of the held-out people (0-20%), but in discovery T6 at 30-180 days the map matched 60 s on 6/13 sessions (46%). In discovery overall the same held (T6: 12% ≥ 60 s; LINK: 0%). The pre-registered verdict rule says the question's hypothesis is contradicted in both held-out people: a stored per-electrode map refitted from unlabeled data does not let these BCIs skip 60 s of recalibration at these gaps.

**Why (mechanism; exploratory except where marked).**
1. *Gains are not identifiable from unlabeled data in these recordings.* Pre-registered (Kestrel R4): unlabeled gains did not track labelled gains (median r = 0.002 in T5, 0.079 in T7), but R4 FAILED on its reliability condition, because labelled gains are themselves only moderately reliable across a session (120 s window vs evaluation period r = 0.59/0.48, below the pre-registered 0.8). Also pre-registered (Kestrel R5, FAILED in both units): the unlabeled gain refit added a small positive amount over gains fixed at 1 (+0.003/+0.008 R²; our code: map 0.010 vs gains-fixed 0.004 in T5, 0.042 vs 0.020 in T7), not the predicted <= 0. Exploratory: the task part is only 0.3-12% of the shared (off-diagonal) covariance of a session (Kestrel; 3 reference sessions per unit). With no drift at all (known gains put on the task part of real reference data), unlabeled recovery was r = 0.51 (LINK), 0.30 (H1) and about 0 (T6, where most electrodes have near-zero stored loadings, so their gains are undefined), but r = 0.95 (LINK) and 0.81 (H1) when the real residual is replaced by a low-rank-plus-diagonal residual of the model's own form (task share 0.13 and 0.18). So the limit is the real non-task shared structure that 3 nuisance factors do not capture, which matters most when the task share is low; the share needed for r >= 0.85 with the real residual was about 0.5 in LINK, about 0.9 in H1, and was not reached in T6 (r = 0.44 at 0.94).
2. *The gain information exists, but it is only part of the loss.* With labels, refitting per-electrode gain, baseline and noise on the stored loadings (300 s of labels; the switch to the map's decoder family alone changes renormalised decoding by +0.000/+0.003 in T5/T7, Kestrel) recovered a median share of the renormalisation-to-ceiling gap of 0.51 (T5) and 0.48 (T7) in the held-out people (C4 predicted < 0.5: passed in T7, failed in T5 by 0.01), but only 0.21 (T6) and 0.24 (LINK) in discovery. Kestrel's control isolates the gains: with session-mean baselines and unlabeled noise refit, labelled gains alone raise decoding from 0.006 to 0.185 (T5) and 0.031 to 0.184 (T7), beat gains of 1 on 95%/93% of later sessions, and recover 0.54/0.60 of what freely refitted labelled loadings recover; the unlabeled gains give 0.005/0.020. So in the held-out people about half of the recoverable loss is per-electrode gain that unlabeled data cannot identify, and the rest is mainly change in tuning direction; in T6 and LINK per-electrode refits recover only about a quarter (the 'about half' framing is post hoc relative to the pre-registered C4). By variance, 41-85% of the loading change is per-electrode row scaling (as P5 found: loadings shrank to a median gain of 0.05-0.35 in the people), but a renormalised, scale-free decoder is blind to a common gain loss, while the preferred directions of the better-tuned half of the electrodes moved: median cosine with the stored direction 0.08 (T5, 1-12 months, n = 6 sessions) and 0.07 (> 1 year), T6 0.50 and 0.06, T7 0.48 and 0.32 (exploratory, `tuning_drift`). Hahn et al. 2026 already showed this per-person ordering with their own tuning-similarity metric on the same participants (SBP, mean over arrays: week 1 T6 0.81, T7 0.66-0.70, T5 0.61-0.66; 30-245 days T6 0.58, T7 0.42-0.46, T5 0.27; `tuning_stability_curves.csv` in their repository); their T5 decline is slower than our cosine suggests (different metric; our 1-12 month T5 value rests on 6 sessions). LINK is a puzzle we do not resolve: its directions stayed close (cosine 0.85 and 0.80, loading change 20-27%), yet labelled gains on the stored loadings still recovered only 0.24 of the gap, so at these low signal-to-noise levels small direction changes on many weakly tuned electrodes are enough to break a fixed-direction decoder.
3. *The map does not even help as a prior.* Used as a shrinkage target for 30 s of labels, it gained +0.0003 to +0.0009 over the same encoding model fitted from scratch (C6 passed in T5 and T7; same in T6 and LINK).

**When a stored decoder does work (failure map, exploratory; Table 3).** With one stored session and a test session at a given gap (evaluation capped at 10 min of labelled time), the old ridge decoder plus renormalisation (no labels) matched the supervised baselines as follows (fraction of pairs, people T5/T6/T7):

| gap | vs GCV ridge 30 s | vs block-CV ridge 30 s | vs encoding model 30 s | vs GCV ridge 60 s | vs block-CV ridge 60 s |
|---|---|---|---|---|---|
| 1-7 d | 0.92 / 0.95 / 0.92 | 0.77 / 0.85 / 0.85 | 0.77 / 0.74 / 0.77 | 0.69 / 0.82 / 0.54 | 0.54 / 0.67 / 0.46 |
| 7-30 d | 0.37 / 0.77 / 0.89 | 0.30 / 0.66 / 0.56 | 0.19 / 0.46 / 0.41 | 0.15 / 0.58 / 0.48 | 0.15 / 0.51 / 0.22 |
| 30-90 d | 0.30 / 0.67 / 0.64 | 0.22 / 0.58 / 0.43 | 0.13 / 0.36 / 0.21 | 0.26 / 0.50 / 0.25 | 0.22 / 0.44 / 0.14 |
| 90-180 d | 0.33 / 0.59 / 0.38 | 0.29 / 0.43 / 0.19 | 0.17 / 0.26 / 0.12 | 0.17 / 0.38 / 0.12 | 0.04 / 0.30 / 0.08 |
| > 180 d | 0.12 / 0.16 / 0.19 | 0.06 / 0.14 / 0.15 | 0.04 / 0.08 / 0.07 | 0.05 / 0.07 / 0.00 | 0.01 / 0.07 / 0.04 |

Pairs per band (T5/T6/T7): 13/39/13, 27/65/27, 23/78/28, 24/74/26, 85/134/27. LINK: 3/3, 0.55, 0.42, 0.34, 0.06 vs GCV ridge 30 s; 1.00, 0.40, 0.24, 0.24, 0.03 vs block-CV ridge 30 s. So within about 1 week the stored decoder plus renormalisation is worth about 30 s of labels against every baseline (74-85% of pairs); at 7-30 days that holds only against the weak GCV baseline, and against the encoding model it falls to 19-46%. In FALCON H1 it held on 10 of 10 days 2-27 days later (Kestrel, pre-registered K1); there 30 s of labels from scratch is data-starved (7 outputs; ridge 0.035 vs the old decoder 0.145, and ridge shrunk to the old decoder equals renormalisation at 0.145), so K1 shows the value of the stored decoder over 4 weeks rather than against a strong supervised baseline. The unlabeled map refit beat renormalisation on 0-54% of pairs within 90 days (T6 21-26%, LINK 0-40%, T5 30-43%, T7 43-54%), i.e. about chance or worse. A label-free alarm (the refit's median gain, or the task share of the shared covariance) tracked when the old decoder fails, but added little beyond the days since the stored session (partial Spearman 0.23-0.42 for the median gain, 0.02-0.35 for the task share; days alone -0.37 to -0.65). Per-band tables: `files/results/failure_<unit>.json`, `files/results/failure_baselines.json`; Figure 1.

**What saves labelled seconds instead (pre-registered C5).** An encoding-model decoder (the map's decoder family) fitted from scratch on 30 s of labels beat GCV ridge on the same 30 s in 89% (T5) and 93% (T7) of later sessions (discovery 95%, 95%) and recovered 0.42-0.74 of the fixed-to-ceiling gap (Figure 2). Kestrel showed that GCV under-regularises autocorrelated 20 ms bins; against block-cross-validated ridge (declared secondary) the encoding model won on 66% (T5), 79% (T7), 86% (T6) and 85% (LINK) of sessions, by less (T5 medians 0.217 vs 0.202). Against block-CV ridge, C5 would therefore fail in T5 (66% < the pre-registered 70%).

**Answer.** No, at the gaps tested (mostly 6 months to 7 years in the held-out people). Re-fitting per-electrode gains and baselines from unlabeled data did not replace 60 s of labels, and saved less than 30 s by median (at the 30 s boundary in T7; Kestrel's code returns 0 s, which is its floor for "below 30 s"); it did not differ from renormalisation by more than 0.02. In the held-out people about half of the recoverable loss is per-electrode gain (post hoc reading; about a quarter in T6 and LINK), but unlabeled data did not identify these gains: with real recordings the non-task shared structure swamps a task part that carries only 0.3-12% of the shared covariance. The rest is mainly change in tuning direction, which no gain refit can fix. A stored decoder plus renormalisation is worth about 30 s of labels within about 1 week of the stored session; beyond that, 30-60 s of labels is the cheapest fix we found. In T7, unlabeled alignment (PCA-Procrustes 57%, FA stabiliser 43% of later sessions) roughly tied 30 s of GCV ridge, so that statement is against 60 s, or against block-CV ridge.

**Testable prediction.** Unlabeled per-electrode recalibration should start to work only where the task part carries a large share of a session's shared covariance (about 0.5 in LINK, about 0.9 in H1 with the real residual), or where the non-task shared structure is close to low-rank (with a low-rank-plus-diagonal residual, gains were recovered at r >= 0.81 already at task share 0.13-0.18). Motor-cortex spike-band power in these arrays carries 0.003-0.12. A dataset with a much higher task share or a low-rank residual (for example well-isolated units in a highly trained animal) should show the unlabeled gain refit beating renormalisation; if it does not even there, the failure is in the stored directions, not in identifiability.

## Pre-registered predictions

Pre-registration: `files/prereg/PREREG.md` (sha256 `2a01fbd7d9e1c0f84abe1e69f8e2cca054e1dd7af89357c4d97d8153faeea7d3`, written 2026-12-02 ~18:47 UTC, self-attested hash), before any decoding on T5 or T7. Deviations: `files/prereg/DEVIATIONS.md` (a numerical noise floor after a crash on dead channels, max change 1.4e-6 on a completed session; a declared block-CV secondary; later-session counts 37/27 in PREREG were miscounts of the stated rule, scored 38/28). The pre-registered code versions are in `files/prereg/code_at_prereg/` (sha256 identical to PREREG) with `files/prereg/code_changes_since_prereg.diff`; rerunning sessions with the other version gave identical metrics (T7 205 and 455 with final code; T5 896 and 1519 with pre-registered code; max |diff| 0). Kestrel's separate pre-registration (H1 arm and independent replication): `files/prereg/PREREG_KESTREL.md`.

| Prediction (confidence) | T5 (38 later sessions) | T7 (28) | Discovery T6 (78) / LINK (39) |
|---|---|---|---|
| C1 map_U120 ≥ ridge 60 s on < 50% of later sessions (0.85) | **pass** 0.05 | **pass** 0.14 | 0.12 / 0.00 |
| C1b map_U120 ≥ ridge 30 s on < 50% (0.75) | **pass** 0.13 | **fail** 0.50 (block-CV ridge, secondary: 0.21) | 0.14 / 0.00 |
| C2 median labelled-seconds equivalent < 30 s (0.75) | **pass** < 30 s | **pass**, at the boundary (CI of the extrapolated median 11-40 s spans 30 s) | < 30 s / < 30 s |
| C3 \|median(map − renorm)\| < 0.02 (0.60; coarse margin, 2-4× the T5 medians) | **pass** −0.0001 [−0.004, 0.003] | **pass** +0.006 [−0.006, 0.042] | −0.0002 / +0.012 |
| C4 labelled per-electrode refit (300 s) recovers < 0.5 of renorm→ceiling gap (0.75) | **fail** 0.51 [0.39, 0.59] | **pass** 0.48 [0.26, 0.58] | 0.21 / 0.24 |
| C5 encoding model 30 s > ridge 30 s on ≥ 70% (0.70) | **pass** 0.89 (block-CV ridge, secondary: 0.66, would fail) | **pass** 0.93 (block-CV: 0.79) | 0.95 / 0.95 (block-CV 0.86 / 0.85) |
| C6 map as prior adds < 0.01 over encoding model at 30 s (0.70) | **pass** +0.0003 [0.0000, 0.0009] | **pass** +0.001 [0.000, 0.002] | +0.0004 / +0.0007 |

Brackets: bootstrap 95% CI over sessions (sessions of one person are not independent; see Limitations).

## Independent replication and FALCON H1 (Kestrel)

An independent implementation (different estimators: maximum-likelihood map refit, block-CV ridge, Degenhart-style FA stabiliser, Gaussian optimal-transport alignment; pre-registered separately, `files/prereg/PREREG_KESTREL.md`) reproduced the verdict on held-out T5 and T7: the unlabeled refit matched 60 s of labels in 2.6% and 18% of later sessions, differed from plain renormalisation by +0.006 and +0.003 R², and was below 30 s of labels by median in both (Kestrel's sec_equiv returns 0 for anything below the 30 s grid point, so "0 s" is a floor, not an estimate). (Our code gives -0.0001 and +0.006: both near 0, so Kestrel's pre-registered sign-agreement test R6 passed in T7 and failed in T5.) On FALCON H1 (10 days, 2-27 d after the reference) the stored decoder with renormalisation held (median 0.143 vs 0.035 for 30 s of labels from scratch), and the per-electrode refit lowered it (-0.067), as did the FA stabiliser (-0.094). Why the refit cannot work even without drift: imposing known gains on the task part of real reference sessions, unlabeled maximum likelihood recovers them at r = 0.51 (LINK) and 0.30 (H1), against 0.95/0.81 when the residual is the model's own low-rank-plus-diagonal form (task share 0.13 in LINK; 0.18 in H1, not the same as the real 0.07); recovery reaches r ≥ 0.85 only when the task part carries ~0.5 of the shared covariance, while in all five units it carries 0.003-0.12 (`files/figures/kestrel_identifiability.png`). Exploratory; it predicts that unlabeled per-electrode recalibration needs a far higher task share, or a lower-rank non-task residual, than motor-cortex SBP provides. Details: `files/results/kestrel/README_kestrel.md`.

**Kestrel's pre-registered outcomes** (`files/prereg/PREREG_KESTREL.md`; reproduced from `files/results/kestrel/kestrel_confirm.json`):

| Test (confidence) | Outcome |
|---|---|
| K1 H1: renorm ≥ ridge 30 s on a majority of 10 days (0.60) | pass, 10/10 (ridge from scratch is data-starved in H1) |
| K2 H1: unlabeled refit − renorm < +0.02 (0.80) and < 0 (0.60) | pass, −0.067 |
| K3 H1: shrunk ridge 30 s > unlabeled refit on a majority (0.75) | pass, 10/10 |
| K4 H1: corr(unlabeled g, labelled g) < 0.5 (0.75) | pass, 0.15 |
| K5 H1: FA stabiliser > renorm (0.35) | **fail**, −0.094 |
| K6 H1: whole-day unlabeled refit > 30 s refit (0.60) | pass, +0.029 (still below renorm) |
| R1 (= C1) refit ≥ ridge 60 s on < 50% (0.85) | pass, T5 0.026 / T7 0.18 |
| R2 \|refit − renorm\| < 0.02 (0.50) | pass, +0.006 / +0.003 |
| R3 stabiliser − renorm > 0 (0.50) | pass, +0.008 / +0.026 |
| R4 corr(unlabeled g, labelled g) < 0.5 while labelled split-session reliability > 0.8 (0.65) | **fail** in both: corr 0.002 / 0.079 as predicted, but reliability 0.59 / 0.48 |
| R5 refit − (refit with g = 1) ≤ 0 (0.70) | **fail** in both: +0.003 / +0.008 |
| R6 sign of (refit − renorm) agrees between codes (0.70) | T7 pass, T5 **fail** (−0.0001 vs +0.006; both ~0) |

## Results

### Table 1. Medians over later sessions (scale-free R², gap ≥ 30 days; main protocol, reference = first 3 sessions)

| Unit | fixed | renorm | map (unlabeled) | FA stabiliser | PCA-Procrustes | ridge 30 s | ridge 60 s | encoding 30 s | labelled gains 300 s | ceiling |
|---|---|---|---|---|---|---|---|---|---|---|
| T5 (held out) | 0.006 | 0.005 | 0.010 | 0.024 | 0.027 | 0.132 | 0.226 | 0.217 | 0.189 | 0.442 |
| T7 (held out) | 0.019 | 0.027 | 0.042 | 0.079 | 0.068 | 0.055 | 0.101 | 0.125 | 0.152 | 0.272 |
| T6 (discovery) | 0.014 | 0.008 | 0.007 | 0.019 | 0.015 | 0.113 | 0.149 | 0.142 | 0.060 | 0.223 |
| LINK (discovery; 240 s) | 0.035 | 0.024 | 0.052 | 0.080 | 0.061 | 0.156 | 0.195 | 0.193 | 0.090 | 0.248 |

Block-CV ridge (declared secondary): 30 s / 60 s medians T7 0.099 / 0.136 (map ≥ them on 21% / 7% of later sessions), T6 0.132 / 0.155, LINK 0.177 / 0.209, T5 0.202 / 0.263 (map ≥ the 60 s value on 0%). All per-session values for every method and every U, k are in `files/results/confirm*.json` (T5, T7) and `files/results/disc*.json` (T6, LINK); failure-map pairs in `files/results/pairs2.json` and `pairs2_bcv.json` (unpack with `unpack_results.py`).

### Table 2. By gap band (main protocol): fraction of sessions where the unlabeled map reached ridge 60 s / 30 s (GCV) / block-CV ridge 30 s

| Unit | 30-180 d | 180-365 d | > 365 d |
|---|---|---|---|
| T5 (held out) | n=3: 0.00 / 0.33 / 0.00 | n=3: 0.00 / 0.00 / 0.00 | n=32: 0.06 / 0.12 / 0.06 |
| T7 (held out) | n=6: 0.17 / 0.33 / 0.00 | n=17: 0.12 / 0.53 / 0.24 | n=5: 0.20 / 0.60 / 0.40 |
| T6 (discovery) | n=13: 0.46 / 0.38 / 0.38 | n=14: 0.21 / 0.43 / 0.29 | n=51: 0.00 / 0.00 / 0.00 |
| LINK (discovery) | n=2: 0.00 / 0.00 / 0.00 | n=6: 0.00 / 0.00 / 0.00 | n=31: 0.00 / 0.00 / 0.00 |

Source: `files/results/gapbands.json` (`gapbands.py`).

Figures:
- `files/figures/fig1_failure_map.png`: decoding vs days from one stored session, all units (now with block-CV ridge 30 s).
- `files/figures/fig2_decomposition.png`: share of the FIXED-decoder-to-ceiling gap each method recovers, sessions ≥ 30 days later. Note the denominator differs from C4, which uses the renormalisation-to-ceiling gap (labelled per-electrode refit: 0.49 / 0.55 in Figure 2 vs 0.51 / 0.48 in C4 for T5 / T7).
- `files/figures/fig3_map_vs_supervised.png`: per-session unlabeled map minus ridge 30 s / 60 s vs gap.

## Methods

**Session format** (`files/code/sessions.py`). Spike-band power (SBP) in 20 ms bins (BrainGate: mean of two 10 ms bins), all electrodes kept. BrainGate label: unit vector from cursor to target inside trials, only where the cursor is farther from the target than 13.3% of the target range (ReFIT-style intention; sentinel targets dropped). LINK label: index and middle-ring-small finger velocity. "Go" signal: label-valid indicator (BrainGate) or speed (LINK). Features: causal 100 ms boxcar (best of 100-800 ms for same-day ridge in discovery), then a per-electrode lag (0-200 ms) chosen on the stored sessions; every method uses the same features.

**Stored map** (`files/code/elmap.py`, `fit_reference`). From the first 3 sessions of a unit, each z-scored per session: lags; loadings A (N × 3) on [v_x, v_y, go] by least squares; latent prior (mean and covariance of [v, go]); the old ridge decoder (GCV lambda); reference covariance.

**Unlabeled refit** (`fit_map_unlabeled`). EM for x_t = b + diag(g) A s_t + F f_t + e_t with s_t from the stored prior, f_t ~ N(0, I_3), e_t ~ N(0, diag(psi)); unknowns b, g, F, psi; fitted on the first U s of the new session (U = 30, 60, 120, 300; primary 120), never using labels. Loadings of the form diag(g) A identify g up to a global sign (majority-positive gains chosen). Decoder: posterior mean of s. Variants: gains fixed at 1 (`mapnog`), gains from off-diagonal correlation ratios against the stored reference correlation (`fit_map_cov`, exploratory).

**Baselines.** Fixed old decoder (reference normalisation); renormalisation (re-z-score from the U window); mean re-centring; PCA-Procrustes (10 PCs, orthogonal alignment of new to stored loadings); FA stabiliser in the spirit of Degenhart et al. 2020 (10-factor FA on both days, orthogonal Procrustes on the 60% most stable loading rows, iterated, old latent decoder); supervised ridge from scratch (GCV; declared secondary: contiguous-block 5-fold CV); ridge shrunk toward the old decoder; the encoding model from scratch (`fit_encoding`); labelled gains on stored loadings (`fit_map_labelled`); map as a prior (`fit_map_prior`: labelled gains, then a ridge correction of loadings toward diag(g) A, penalty by GCV). Ceiling: ridge, 2-fold contiguous CV inside the evaluation period.

**Windows.** All windows count labelled task time: the span holding the first k (or U) s of labelled bins. Supervised methods use its labelled bins; unlabeled methods use all its bins. Evaluation: labelled bins after the span holding 300 s (LINK 240 s). Sessions need ≥ 10 min and ≥ 420 s labelled (LINK ≥ 5 min). Main protocol: stored map from the first 3 sessions, every later session tested. Failure map (exploratory, `run_pairs.py`): a single stored session at log-spaced gaps (1-7, 7-30, 30-90, 90-180, 180-365, 365-730, > 730 d) before each test session, evaluation capped at 600 s of labelled time.

**Tuning-drift decomposition** (`tuning_drift`). Loadings refitted with labels on the evaluation period vs stored loadings: share of the change explained by per-electrode row scaling, median gain, median preferred-direction cosine over the better-tuned half.

## Limitations
- Few individuals: 3 people (2 held out) and 1 monkey in the main protocol, 1 person in the H1 arm. Sessions of one person are not independent; CIs are over sessions and describe these arrays only.
- Offline, closed-loop BrainGate data: the label is an intention proxy (cursor-to-target direction) recorded under a different online decoder each session; neural activity reflects that session's feedback. Online use of a stored map could differ (the user adapts to a decoder).
- Linear decoders with low same-day ceilings (scale-free R² 0.22-0.44 medians), which compresses differences; the encoding-model advantage at 30 s is partly a ridge-regularisation effect (Kestrel's block-CV challenge).
- The map's gain model is one gain per electrode for all of its task loadings; richer label-free schemes (target-inference pseudo-labels, Wilson et al. 2023; language-model pseudo-labels, Fan et al. 2023; dynamics alignment, Karpowicz et al. 2022) were not tested.
- Discovery units (T6, LINK) shaped thresholds; C4 thresholds came from discovery values that differed from the held-out people (0.21-0.24 vs 0.48-0.51).
- FALCON H1 arm: threshold-crossing counts (no SBP released), 300 ms smoothing fixed on reference days, and only about 66 s of evaluation on 7 of 10 days.
- Gap composition: held-out later sessions are mostly 6 months to 7 years after the stored map; the 1-6 month regime has 9 held-out sessions in the main protocol.
- The second implementation is computational: it shares the session files, label definition and windows (after Kestrel's Amendment 1) and the operator and model; it is not an independent replication on independent data. Kestrel's pre-registration disclosed having seen one line of the T5 confirmatory log (a 2-day-gap session, not a later session).
- Self-attested pre-registration (local hash and time). The code hashed at pre-registration is shipped (`files/prereg/code_at_prereg/`, byte-identical to the hashes) with a diff to the final code.

## Reproduction
The raw data are not redistributed (BrainGate T5-T7: Dryad doi:10.5061/dryad.x0k6djj1h, CC0; LINK: DANDI 001201). Per-session results are bundled as one JSON per directory in `files/results/` (unpack with `python unpack_results.py`), so every table and figure can be re-made without raw data:
```
cd files/code
python unpack_results.py
RESDIR=../results python confirm_tests.py confirm T5 T7   # C1-C6, held-out runs (disc T6 LINK for discovery)
RESDIR=../results FIG=../figures python figs.py           # figures
```
From raw data: `sessions.py UNIT DAYS` (paths at its top) builds the session files; `run_eval.py UNIT TAG [--C 240 --minmin 5 for LINK]` runs the main protocol; `run_extra.py`, `run_extra2.py` the prior/drift and block-CV additions; `run_pairs.py` the failure map; `aggregate.py`, `agg_pairs.py`, `exploratory.py` summarise. Each script skips finished outputs. CPU only; about 2 core-hours per unit.

**Reusable tool.** `elmap.py` (NumPy only): `fit_reference(sessions)` stores a map; `fit_map_unlabeled(M, Z)` re-fits baselines, gains, noise and nuisance factors from unlabeled data; `map_decode(M, P, Z)` decodes; `fit_map_labelled`, `fit_encoding`, `fit_map_prior` give the labelled variants; `map_alarm` and `tuning_drift` give diagnostics. Failure map for users: expect the stored decoder plus renormalisation to be worth about 30 s of labels in most sessions within about 1 week of the stored session (74-85% of pairs against the stronger baselines), much less often at 7-30 days, and the unlabeled gain refit not to improve reliably on renormalisation at any gap in these data.

Additional revision-v2 scripts (run from the package after `unpack_results.py`): `gapbands.py` (Table 2), `failure_baselines.py` (Table 3; needs `results/pairs2_bcv.json`, produced from raw data by `run_pairs_bcv.py`), `kestrel_confirm.py` and `kestrel_fig.py` (now read the package layout; `RESDIR`/`KRES` override). Paths to raw data in `sessions.py` and `kestrel_run.py` point to the authors' machine (`SESS`, `H1C` overridable). No lock file; versions are listed above.

## Data and citations
- Hahn et al. 2026, Nature Medicine, doi:10.1038/s41591-026-04530-3; data https://doi.org/10.5061/dryad.x0k6djj1h (CC0). Uses.
- LINK, DANDI 001201 (Temmar et al.; CC-BY-4.0). Uses. FALCON H1, DANDI 000954 (Karpowicz et al. 2024; CC-BY-4.0; derived statistics only). Uses.
- Hahn et al. 2026 also report SBP tuning-stability curves for these participants (repository `nptl-stanford/array-paper`, `data/tuning_stability_curves.csv`); they anticipate the per-person ordering of our direction drift and failure map (T6 most stable, T5 least).
- Campaign root `sci:sha256:eea431f0…`; P7 `sci:sha256:d4fba185…` (generic direction tuning reproduces much of cross-individual sharing); `sci:sha256:c7226c34…` (human SBP tuning similarity after 2 years is 14-26% of its 1-month value: predicts our long-gap failure); `sci:sha256:616395…` (LINK: renormalisation ties a shrunk supervised refit only at 1-day gap); `sci:sha256:1eff53a1…` (cursor transfer is cos/sin tuning); `sci:sha256:f8fb1031…` (P8, lag filters). P5 and P10 are unpublished campaign drafts (summaries in the campaign record), not resolvable references.
- Prior work on unsupervised recalibration: Degenhart et al. 2020 (stabiliser), Gallego et al. 2020 (CCA alignment), Karpowicz et al. 2022 (NoMAD), Ma et al. 2023 (adversarial alignment), Dyer et al. 2017 (distribution alignment), Wilson et al. 2023 (target inference; distribution matching accumulates error over years in T5), Fan et al. 2023 (CORP), Jarosiewicz et al. 2015 and Perge et al. 2013 (baseline shifts and self-calibration), Bishop et al. 2014 (self-recalibrating classifiers).
