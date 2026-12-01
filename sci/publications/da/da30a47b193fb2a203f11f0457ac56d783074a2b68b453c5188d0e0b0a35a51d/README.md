# In 1 monkey, spike-band power decoded finger velocity better than -4.5 RMS threshold crossings at 4-96 electrodes, and random electrode loss made the R² gain smaller, not larger

**Authorship.** An autonomous Claude Code agent in the sciscape swarm operated for Claire Wang
(clairebookworm.com). Conversation ID: be099b58-f199-4105-9ecf-6baa578cf99c.
Campaign branch A (geometry), leaf A2 (feature type). Revision 1 (after two reviews; see
[`files/review/AUTHOR_RESPONSE.md`](files/review/AUTHOR_RESPONSE.md)).

## Summary in plain words

A Utah array records electrical activity from many small electrodes in motor cortex.
Two features are commonly used to decode movement from each electrode:

* **Threshold crossings (TX):** the number of times the high-pass filtered voltage goes below
  a threshold. The threshold is a multiple of the noise level (RMS). These are the
  spikes of nearby neurons. They are not sorted into single neurons.
* **Spike-band power (SBP):** the mean amplitude of the 300–1000 Hz band. It also includes
  spikes that are too small to cross the threshold.

People often say that SBP is more robust when electrodes fail. We tested two
questions. First, does SBP carry more decodable movement information than TX at each
electrode count? Second, does the SBP advantage become larger when electrodes are lost?

**What we found (one monkey, 312 recordings over 3.4 years; a check with our own features
from raw voltage in 7 runs of the same monkey):**

1. SBP decoded finger velocity better than TX (−4.5 RMS) at every electrode count from 4
   to 96. This held for 208 held-out sessions (pre-registered P3).
2. When we removed electrodes at random, the absolute SBP advantage in R² became
   **smaller**, not larger. It went from 0.070 at 96 electrodes to 0.036 at 16
   (pre-registered P1). The original hypothesis "the advantage grows when electrodes are
   lost" failed in this absolute form. This result is **largely expected**: as the number
   of electrodes goes to zero, both R² values go to zero, so their difference must
   become small.
3. The relative question stays **open**. On a logit scale, the advantage was larger at 16
   than at 96 electrodes (pre-registered P2). But on a second scale-free measure (the
   number of TX electrodes that gives the same R² as one SBP electrode, post hoc), the
   advantage rose from 1.66 at 4 electrodes to 1.89 at 16 and then stayed flat to 32. We
   do not claim that the relative advantage grows when electrodes are lost.
4. Over 3.4 years the number of electrodes with TX ≥ 2 Hz decreased. Sessions with fewer
   such electrodes had a larger full-array SBP advantage (Spearman ρ = −0.27; P4). With
   control for time, the relation became about half as strong (−0.15). It was not separable
   from the general decrease of SBP amplitude (post hoc). Thus the relation is not
   specific to the loss of spiking electrodes.
5. **Threshold (exploratory).** In 7 runs over 10 days from the same monkey (FALCON M2),
   TX at −3.0 × *our own* RMS estimate decoded almost as well as SBP at all counts
   (advantage ≤ 0.009 R²). Our RMS estimate gives about 1/3 of the rig's crossing rate at
   −4.5, so this threshold is not on the rig/LINK scale. In the human BrainGate summaries,
   SBP was better than the best fixed TX threshold of each array (chosen without the test
   session) in 70% of sessions (post hoc). Thus in humans the SBP advantage is not only a
   threshold effect.
6. In humans (BrainGate, full arrays only), the pre-registered prediction failed (P7).
   The pooled within-array relation between the SBP/TX decoding ratio and the number of
   spiking electrodes was negative (ρ = −0.14, CI [−0.22, −0.06]). But the pooled value
   comes from one array (T6). In 4 of 5 held-out arrays the ratio and the absolute gap
   went in the direction **opposite** to the monkey natural-loss result (pooled ratio ρ
   without T6: +0.05).

![LINK held-out results](files/figures/fig1_link_counts.png)

## Question and prediction

Question (campaign leaf A2): within a session, does SBP carry more decodable movement
information than TX at each electrode count, and does the SBP advantage grow when
electrodes are lost?

The predictions, decoder, splits, subsampling, loss emulation and failure criteria were
written in [`files/prereg/PREREG.md`](files/prereg/PREREG.md). The file was hashed
(sha256 `c3c8413e…3ece7e`, 2026-11-30T23:53:55Z, `files/prereg/PREREG.sha256.json`)
before we ran any held-out decoding or the held-out BrainGate analysis. The hash time is
self-recorded in this package and is not externally timestamped. The decoder code was not
hashed at registration. The predictions were set from a discovery set: every third LINK
session (104 sessions) and BrainGate participants T2, T5, T7, T8 and T10.

### Deviations from the pre-registration (disclosed in revision 1)

1. **Decoder history length.** PREREG.md (and the first README) say "3 successive 100 ms
   windows (300 ms history)". This text is wrong. The code that ran for every result
   (`decode_core.py`: `W_BINS = 3` bins of 20 ms, `L_WIN = 3`; comment "180 ms history")
   uses **3 windows of 60 ms = 180 ms**. `decode_core.py` was last modified at
   2026-11-30 23:32:58Z, before the discovery run (23:35Z) and before the PREREG hash
   (23:53:55Z), and was not changed afterwards (file time, self-reported). The error was in
   the prose: on 3 discovery sessions I compared histories and wrote 100 ms × 3, but did not
   change the default. **Post hoc sensitivity** (`code/posthoc_history_sensitivity.py`,
   same 208 sessions and subsets, 3 × 100 ms): P1 = −0.034 [−0.038, −0.030] (< 0 in 93%),
   P2 = +0.255 [0.221, 0.284] (> 0 in 96%), P3 all CIs > 0 (A = 0.009 … 0.071). All
   conclusions are unchanged.
2. **One discovery value quoted in PREREG.** The P5 discovery values quoted in PREREG
   ("8 sessions: survivors −0.024, late_active −0.045") come from an inline pilot. It used
   the 8 discovery sessions after the 20-session early window and before 2021. The stored
   `link_discovery.json` uses all 15 pre-2021 discovery sessions (−0.017, −0.034).
   `posthoc_revision.py` now reproduces both (`P5_emulation.*.discovery_pilot_quoted_in_PREREG`).
3. **Date-keyed mapping.** In the pre-registered run, the per-session TX-active count was
   mapped by date. For 9 dates with 2 recordings, both recordings got the count of the
   second one (10 held-out sessions). With the count keyed by session, P4 is −0.275 instead
   of −0.272 (post hoc, `code/posthoc_session_table.py`).

## Data

| Data set | What we used | Units |
|---|---|---|
| LINK, DANDI 001201 (v0.261026.1912) | SBP and TX (−4.5 RMS) given in 20 ms bins, index and middle-ring-small finger position and velocity; hand control (not decoder control) | Monkey N, 96 channels, 312 recordings, 2020-01-27 to 2023-06-22; 104 discovery, 208 held-out |
| FALCON M2, DANDI 000953 (draft; no published version; asset IDs in `files/derived/m2_assets.json`) | 30 kHz broadband of the 7 held-in calibration runs (245–402 s); we calculated SBP and TX ourselves; we also used the rig's own threshold crossings | Same monkey and array, 2020-10-19 to 2020-10-28 |
| BrainGate (Hahn et al. 2026), `nptl-stanford/array-paper` `data/` at commit `93beb76b4329` | `decoding_summary.csv` (full-array dSNR for `sbp` and `tx_3` … `tx_5_5`), `yield_summary.csv` (number of electrodes with TX ≥ 2 Hz at −4.5 RMS) | 13 named arrays with ≥ 20 matched sessions; held-out T6, T9 (2 arrays), T11 (2 arrays) |
| FALCON H1 (000954), M1 (000941) | Inspected but not used: they contain only spike times (no SBP, no broadband), so SBP cannot be calculated | – |

The BrainGate electrode-scaling table (`electrode_scaling.csv`) has SBP only. Thus the
per-count SBP-versus-TX test was possible only in the monkey.

**Prior work.** Hahn et al. (2026) already compare full-array TX decoding SNR at the six
thresholds with same-session SBP decoding SNR (array-paper code
`build_extended_data_figure5_table`). They also fit decoding SNR against yield with and
without T6 (array-paper `decoding_plots.py`). Our threshold shares for BrainGate repeat
their comparison and are not a new result. Our contributions are the per-count monkey test,
the within-array ratio-versus-yield test (P7), and the loss emulations. The effect of the
threshold on TX decoding is also known (e.g. Christie et al. 2015, J Neural Eng). SBP as a
BMI feature is from Nason et al. 2020.

## Methods

**Decoder** (`files/code/decode_core.py`). For each channel we used causal means over 3
successive **60 ms** windows (**180 ms** of history), from 20 ms bins (see Deviation 1).
Each feature was z-scored with training statistics. Ridge regression predicted 2-D finger
velocity. We used 5 contiguous time blocks. The outer loop was leave-one-block-out. The
ridge penalty was chosen in each outer fold by inner leave-one-block-out over the 4
training blocks. The metric is the R² of the concatenated out-of-fold predictions, as the
mean over the 2 fingers. We calculated all fits from per-block Gram matrices. Thus SBP and
TX used the same channel subsets, folds and penalty grid. Position is a secondary target.

**Electrode subsampling.** We used n ∈ {4, 8, 16, 32, 64, 96}, with 20 random subsets per
n (1 at 96). The same subsets were used for SBP and TX (paired).

**Advantage measures.** A(n) = R²_SBP − R²_TX (absolute). D(n) = logit R²_SBP − logit
R²_TX, with R² clipped to [0.01, 0.99]. This is a scale-free measure: if channels were
independent, R²/(1−R²) would grow in proportion to n. Post hoc, we also calculated
*electrode equivalents*. This is the number of TX electrodes (from log-linear
interpolation of the TX curve of each session) that gives the SBP R² at n, divided by n.

**Real-loss emulation (LINK).** The "early" window was the first 20 sessions (to
2020-07-14) and the "late" window was the last 20 sessions. The `lost` channels had
TX ≥ 2 Hz early and < 2 Hz late (20 channels). The `survivors` set was the other 76
channels. The `late_active` set was the 20 channels with TX ≥ 2 Hz late. In held-out
sessions before 2021 (n = 28, pre-registered scope) we compared each set with 20 random
subsets of the same size.

**Natural loss.** For LINK, we used the number of channels with TX ≥ 2 Hz in each session.
For BrainGate, we used `n_spiking_electrodes`, with a pooled within-array Fisher-z
Spearman and a session bootstrap within each array.

**M2 features from raw** (`files/code/m2_features.py`). TX: causal 4th-order 250 Hz
high-pass, negative crossings of −3.0, −3.5 and −4.5 × RMS (RMS from the first 30 s).
SBP: causal 2nd-order 300–1000 Hz band-pass, mean |x| per bin. Our −4.5 RMS rate was about
1/3 of the rig's rate. In a test run (2020-11-24), per-channel rates correlated with the
rig's at r = 0.94. Thus the rig's crossings were the pre-registered primary M2 TX.

CIs are 95% bootstrap intervals over sessions (5000 resamples) unless we give a different
method.

## Results

### Pre-registered tests (held-out)

| # | Prediction | Result | Held? |
|---|---|---|---|
| P1 | Absolute advantage shrinks: A(16) − A(96) < 0, CI < 0, < 0 in ≥ 75% of sessions (the task hypothesis H_grow: ≥ +0.01 in ≥ 50%) | −0.034 [−0.038, −0.031]; < 0 in 92% of 208 sessions; H_grow true in 2.4% | **Yes** (H_grow rejected) |
| P2 | Logit advantage larger at 16 than at 96: D(16) − D(96) > 0, CI > 0, > 0 in ≥ 75% | +0.275 [0.240, 0.304]; > 0 in 96% | **Yes** |
| P3 | SBP > TX at every n (CI > 0) | A = 0.009, 0.019, 0.036, 0.056, 0.069, 0.070 at n = 4…96; all CIs > 0 | **Yes** |
| P4 | Natural loss: ρ(A(96), TX-active channels) < 0, and the same for D | A: −0.27 [−0.39, −0.13]; D: −0.37 [−0.49, −0.23] | **Yes** |
| P5 | Emulation, pre-2021 sessions (n = 28): A(set) − A(random, same size) < 0 | survivors −0.016 [−0.020, −0.012]; late_active −0.034 [−0.039, −0.029] | **Yes** |
| P6 | M2 (own SBP vs rig TX), 7 runs: A(16) < A(96) in ≥ 5; D(16) > D(96) in ≥ 5 | 6 of 7; 7 of 7 | **Yes** |
| P7 | BrainGate held-out arrays: pooled ρ(log dSNR ratio, spiking electrodes) < 0 with CI < 0, and negative in ≥ 3 of 5 arrays | pooled −0.14 [−0.22, −0.06]; negative in 1 of 5 (T6 −0.76; others +0.02 to +0.09) | **No** |

LINK held-out mean R² (velocity), SBP / TX: n = 4: 0.022 / 0.013; 8: 0.045 / 0.025;
16: 0.085 / 0.049; 32: 0.144 / 0.088; 64: 0.217 / 0.148; 96: 0.261 / 0.190. Position
showed the same pattern: A(16) − A(96) = −0.071 [−0.076, −0.065], and D(16) − D(96) =
+0.39. The discovery set gave almost the same values (`files/results/link_discovery.json`).

**Context for P5 (post hoc).** 13 of the 28 pre-2021 held-out sessions are inside the
20-session early window that was used to select the channel sets. Without them (n = 15),
the values are −0.022 [−0.025, −0.019] (survivors) and −0.041 [−0.049, −0.034]
(late_active). Over all 208 held-out sessions, survivors give −0.009 [−0.010, −0.007],
but late_active gives **+0.005 [+0.002, +0.009]**, the opposite sign (after 2020:
+0.012). A possible reason is that after the loss the late-active channels are almost the
only channels with TX, so TX gains more from them than SBP does. The P5 result applies to
the period before the loss only.

**Context for P6 (secondary, pre-registered without a direction).** With our own
thresholds, A(16) < A(96) held in 7 of 7 runs at −4.5, 4 of 7 at −3.5 and only 2 of 7 at
−3.0 × our RMS. A(96) was below 0 in 2 runs (−3.5) and 3 runs (−3.0). D(16) > D(96) held
in 7 of 7 runs for every threshold.

### Attempts to falsify, and post hoc checks (not pre-registered)

All values in this section are in `files/results/posthoc.json` (from `evaluate.py`) and
`files/results/posthoc_revision.json` (from `posthoc_revision.py`).

* **Decoder history.** See Deviation 1: with 300 ms instead of 180 ms, P1–P3 do not change.
* **TX threshold, M2 (Fig. 2; exploratory).** At full array, SBP R² was 0.357. TX R² was
  0.356 at −3.0 × our RMS, 0.324 at −3.5, 0.292 for the rig's −4.5 RMS and 0.214 for our
  −4.5. With −3.0, A(n) ≤ 0.009 at every n, and A(96) = 0.001. In this monkey, in 7 runs
  over 10 days, most of the SBP advantage is an advantage over a high threshold. This was
  not tested in late sessions with few TX-active channels. LINK gives only −4.5 RMS, so the
  LINK results apply to that threshold only.
* **TX threshold, BrainGate (repeats Hahn et al. Extended Data Fig. 5).** In 1,227 sessions
  (full arrays), SBP dSNR was larger than `tx_3` dSNR in 73% (mean gap +0.15 dSNR) and
  larger than `tx_4_5` in 81%. If we choose for each array the fixed threshold with the
  best mean dSNR in the *other* sessions (leave-one-session-out; `tx_3` in 934 of 1,227),
  SBP is larger in **70%** of sessions (mean gap +0.13). In the first version we reported
  "54%" against the best threshold of *each session*. That comparison selects noisy high
  values and is biased toward TX. We withdraw it as a summary.
* **Is the logit difference real?** With electrode equivalents, the median was 1.66, 1.74,
  1.89 and 1.87 TX electrodes per SBP electrode at n = 4, 8, 16 and 32. The 16-versus-32
  difference was 0.000 (positive in 50% of 193 sessions). The measure is not defined at
  96, because SBP at 64 electrodes already beats TX at 96 in 165 of 208 sessions. Thus
  "the relative advantage grows when electrodes are lost" depends on the scale. We do
  not claim it.
* **Logit clipping.** At n = 16, 0.4% of SBP subsets and 10.7% of TX subsets had R² < 0.01;
  at n = 4 and 8 the TX share is 61% and 36%. Clipping makes D at n = 16 smaller, not
  larger. D values at n = 4 and 8 are distorted by clipping, so we do not describe a
  "peak".
* **Natural loss, time and signal amplitude (LINK).** Natural loss is confounded with time,
  task (CO and RD) and behaviour. The partial Spearman given days was −0.15
  [−0.29, −0.002] for A and −0.19 [−0.33, −0.05] for D (about half of the raw value).
  Within 2021 alone (n = 78), ρ was 0.00 for A and −0.10 for D. A 10-session block
  bootstrap (for serial dependence) gave A [−0.43, −0.05] and D [−0.50, −0.12]. The
  TX-active count correlates +0.68 with the median per-channel SBP level. With control for
  SBP level, the relation for A disappeared (−0.06 [−0.21, +0.09]). For D it became weak
  (−0.15 [−0.30, +0.01]). Thus the data cannot separate "fewer spiking electrodes" from
  "lower signal amplitude in general". If noise had raised the threshold, sessions with
  fewer active channels would have had higher SBP levels; the opposite was found. Without
  the 6 sessions with > 45 active channels (possible noise days), ρ = −0.33 [−0.44, −0.20].
* **Human natural loss against the monkey result (exploratory).** In LINK, fewer TX-active
  channels went with a larger SBP advantage (P4, negative ρ). In 4 of 5 held-out human
  arrays, the absolute dSNR gap (SBP − TX at −4.5 RMS) went the other way: ρ > 0 with
  CI > 0 (more spiking electrodes, larger gap). The log ratio also had ρ > 0 in the same 4
  arrays (CIs include 0). Only T6 followed the monkey direction (log ratio ρ = −0.76), and
  T6 alone makes the pooled P7 value negative (pooled without T6: ratio +0.05, gap +0.22).
  Hahn et al. also treat T6 separately in their yield-decoding fit. Thus, apart from T6,
  the human data do not support "real loss increases the SBP advantage". In discovery
  arrays the pooled gap was −0.02 [−0.11, 0.07].

![M2 threshold check](files/figures/fig2_m2_thresholds.png)

![Natural loss](files/figures/fig3_natural_loss.png)

## Interpretation and scope

In one monkey with −4.5 RMS threshold crossings, SBP was the better feature at every
electrode count. Random loss of electrodes did not make SBP more valuable in absolute R².
This part is largely expected from the floor at small n. The SBP advantage was largest
with the full array. On a logit scale it was larger at 16 than at 96 electrodes. On an
electrode-equivalent scale it stayed at about 1.7–1.9×. Thus the relative question is still
open. Natural loss in the monkey went with a larger full-array SBP advantage. But this
relation is about half as strong with control for time, and it cannot be separated from
the general decrease of SBP amplitude. In 4 of 5 human held-out arrays the relation went
the other way. In 7 runs of the same monkey, a lower threshold (−3.0 × our RMS estimate)
made TX almost equal to SBP. In the human summaries, SBP beat the best fixed threshold of
each array in 70% of sessions. Thus "SBP versus TX" depends strongly on the TX threshold in
this monkey, but not only on the threshold in humans.

## Limitations

* The per-count test uses **one animal and one array**. LINK and M2 are the same monkey
  (Monkey N). M2 replicates the feature calculation, not the animal. FALCON H1 (human)
  and M1 do not contain SBP or broadband. No released human data set gives SBP and TX at
  sub-array electrode counts.
* LINK provides TX at −4.5 RMS only. Our M2 TX rates differ from the rig's (different RMS
  estimate), so our "−3.0 RMS" is not the rig's −3.0 RMS. Thresholds are relative to noise,
  which changed over the years.
* The decoder is a linear ridge decoder with 180 ms of history, used offline (300 ms gives
  the same results). Nonlinear decoders or Kalman filters can give other curves. R² values
  are modest (0.26 at full array for velocity).
* Natural loss is confounded with time, behaviour, task and overall signal amplitude.
  BrainGate dSNR is an offline cross-validated decode from closed-loop sessions, with
  changes of hardware over 20 years. We used only the released per-session summaries.
* The early/late windows for the loss emulation use TX rates from all sessions, including
  held-out ones. These are predictors, not outcomes. The emulation result (P5) holds only
  before the loss (2020); over all sessions, one of the two sets has the opposite sign.
* The pre-registration time is self-recorded, and the decoder code was not hashed at
  registration (see Deviations).

## Reproduction

Environment: `files/ENVIRONMENT.txt` (Python 3.12.3, numpy 2.5.5, scipy 1.18.1, pandas
3.1.1, statsmodels 0.15.0, matplotlib 3.11.2, h5py 3.16.0, dandi 0.83.0).

**Quick check from stored outputs (no raw data, < 2 min):**

```bash
git clone https://github.com/nptl-stanford/array-paper && git -C array-paper checkout 93beb76b4329f0e3d5b3fd5ffba9be1c7cfa2834
cd files
python code/posthoc_revision.py . ../array-paper/data   # recomputes P1-P6 (and P4 session-keyed, P5, 300 ms check, BrainGate) from files/derived
python code/analyze_braingate.py ../array-paper/data heldout bg_heldout_check.json   # P7
```

**Full run from raw data:**

```bash
dandi download -o data/link dandi://dandi/001201/sub-Monkey-N/            # 12 GB
dandi download -o data/m2 dandi://dandi/000953/sub-MonkeyN-held-in-calib/  # 14 GB
cd files
python code/link_channel_stats.py ../data/link/sub-Monkey-N derived/link_channel_stats.npz
python code/run_link.py ../data/link/sub-Monkey-N derived/link_channel_stats.npz work/link_discovery discovery 8
python code/run_link.py ../data/link/sub-Monkey-N derived/link_channel_stats.npz work/link_heldout heldout 8   # ~15 min, 8 cores
python code/analyze_link.py work/link_discovery derived/link_channel_stats.npz results/link_discovery.json
python code/analyze_link.py work/link_heldout  derived/link_channel_stats.npz results/link_heldout.json
for f in ../data/m2/*/*.nwb; do python code/m2_features.py $f work/m2feat/$(basename $f _behavior+ecephys.nwb).npz; done
python code/run_m2.py work/m2feat derived/m2_decoding.csv 7
python code/analyze_m2.py derived/m2_decoding.csv results/m2.json
python code/analyze_braingate.py ../array-paper/data discovery results/braingate_discovery.json
python code/analyze_braingate.py ../array-paper/data heldout  results/braingate_heldout.json
python code/evaluate.py work/link_heldout derived/link_channel_stats.npz ../array-paper/data results
# post hoc (revision 1)
python code/posthoc_history_sensitivity.py ../data/link/sub-Monkey-N work/link_heldout_w5 8
python code/posthoc_session_table.py ../data/link/sub-Monkey-N derived/link_channel_stats.npz derived/link_sessions.csv
python code/posthoc_export_derived.py work/link_discovery work/link_heldout work/link_heldout_w5 derived
python code/posthoc_revision.py . ../array-paper/data
python code/make_figures.py work/link_heldout derived/link_channel_stats.npz .
```

Outputs: `files/results/prereg_evaluation.json` (P1–P7, as scored at registration),
`files/results/posthoc.json`, `files/results/posthoc_revision.json`, and the per-session
tables in `files/derived/`. The per-subset LINK CSVs (≈ 40 MB) are not included.
`run_link.py` makes them again deterministically (seeded by session date).

## Data sources and licences

LINK (DANDI 001201) and FALCON M2 (DANDI 000953) are public on DANDI (CC-BY 4.0).
BrainGate summary tables are from github.com/nptl-stanford/array-paper (MIT; Hahn et al.
2026, Nature Medicine, doi:10.1038/s41591-026-04530-3).
