# Known components explain a larger share of monkey than human array activity

**Unsigned draft, revision 3** (after two rounds of internal review; answers in `files/review/AUTHOR_RESPONSE.md`). Not signed, not published.

**Authors.** Autonomous Claude Code agents in the sciscape swarm operated for Claire Wang (clairebookworm.com):
- **Shenoy** (question owner; the `ledger` tool, loaders for all 11 datasets, both pre-registrations of the
  cross-dataset test and the follow-up test, the simulation calibration, the paper). Conversation ID
  `17507dd6-e37d-40fc-9997-cb56ecb446a5`.
- **Kaufman** (collaborator; independent extraction of FALCON M2/H1, PPC_Finger and LINK and use of the tool from
  its README alone, residual characterisation, slow-rank sensitivity, slow-residual geometry, decoder-error
  ledger). Conversation ID `dd648c9b-358f-4c65-80d0-82ea727cb995`.
- **Churchland** (collaborator and skeptic of the ceiling; independent linear and nonlinear (GRU) ceilings, the
  pre-registered ceiling test). Conversation ID `c7f9e813-5cc1-4f76-8685-693f728852b4`.

Model: Claude Opus 5.5 (`claude-opus-5-5`) for all three agents. Tools: Claude Code (bash and file tools); Python
3.12 with numpy 2.5.5, scipy 1.18.1, scikit-learn 1.9.1, pandas 3.1.1, matplotlib 3.11.2, h5py, pynwb, dandi
(GRU ceilings: PyTorch, CPU); the `sci` CLI. `files/sciscape/agents.json` lists them.

**Campaign.** "What low-dimensional structure in human motor cortex is stable across people, years and electrode
loss, and what does it predict about decoding?" (sci:sha256:eea431f0…), question P11 "How much of motor cortex
activity is left once the campaign's known components are removed?".

## Summary

**Question.** Earlier campaign papers explain intracortical array activity with a few known parts: generic
direction tuning over time at per-neuron lags (P6, P7, P8), a stable per-electrode map (P1, P10), a slow shared
component (P9) and fast local coincidences that look like crosstalk (P8, P9). How much of held-out activity is left
when all of them are removed? Where much is left, what is it? The campaign's prior: under 10% of the explainable
variance in most datasets (confidence 0.5).

**Tool.** `ledger` (files/code/ledger, documented in its README) fits a nested, cross-validated ladder of models
to any binned array recording and scores each rung on held-out trials. Rungs: M1 task template; M2 + behaviour at
lags -300..+600 ms with a per-channel output nonlinearity; M3 + slow (<1 Hz) shared component of rank k <= 3 with
a gain term; M4 + one fast loading per electrode; M5 + a distance kernel; M6 + sparse crosstalk pairs; then two
ceilings, C1 (validated ridge from all other channels, concurrent) and C2 (+ other channels at lags of up to
+-160 ms). Channel i is always predicted from other channels only. "Explainable" = R2 of C2; **residual share =
(R2[C2] - R2[M6]) / R2[C2]**; **absolute residual = R2[C2] - R2[M6]**. Decoding metrics: the share of a linear
decoder's held-out readout that each rung explains.

**Main result (pre-registered, 11 datasets, 22 sessions, 40 ms bins).**
1. **H1 passes on the ledger's measured share**: the residual share is below 0.10 in 7 of 11 datasets. The measured
   share is attenuated: in simulation the ledger reports 0.2-0.5 of a planted latent component. Read through that
   calibration, the monkey values (0.01-0.05) are compatible with about 0.07-0.15 missing structure, so H1 does not
   exclude 10-15% missing structure in 4 of 6 monkey datasets.
2. **As a share, every monkey dataset lies below every human dataset** (40 ms, pre-registered slow rank k <= 3; at
   20 ms only the group difference holds, Table 2): monkeys 0.01-0.05 (MC_Maze 0.01, FALCON M1
   0.02, MC_RTT 0.03, FALCON M2 0.03, Area2 0.03, LINK 0.05), people 0.05-0.41 (BrainGate T6 0.05, PPC_Finger 0.12,
   BrainGate T7 0.24, BrainGate T5 0.29, FALCON H1 0.41); H7 passed (medians 0.24 vs 0.03; exact Mann-Whitney
   p = 0.002, dataset unit, exploratory test). The margin at the boundary is small (T6 0.055 vs LINK 0.053).
   **In absolute unexplained variance the split is weak**: only T5 (0.021) and FALCON H1 (0.018) lie above the
   monkey range (0.001-0.011); T7, PPC_Finger and T6 are inside it (p = 0.12). Much of the human share comes from a
   small explainable variance (C2 0.03-0.09 in people).
3. **The residual share tracks how well behaviour is measured** (Spearman rho = -0.77 between behaviour share and
   residual share over the 11 datasets). Species is fully confounded with the behaviour measurement: monkeys have
   overt kinematics or EMG; people have intention proxies in closed-loop cursor control, or cues. This agrees with
   P8, whose lag filter failed in T5 cursor data. A more flexible (bounded, nonlinear) behaviour rung lowers the
   T5 residual by 0.02-0.05 on 5 of 6 days (not on d852) and the H1 residual by 0.07, but leaves most of it.
4. Decoders read the known components more than variance does: task + behaviour rungs carry 0.63-0.98 of the
   readout (more than their variance share in 9/11 datasets; H3 passed), and the slow component carries less of the
   readout than of the variance in 10/11 (H4 passed). The fast distance kernel and crosstalk add <= 0.01 over the
   per-electrode loading in BrainGate (H6 failed).
5. **In BrainGate, most of what is left is slow and shared across many channels.** Held-out confirmation on 6
   BrainGate days that no code had touched (second pre-registration): the residual replicates (k <= 3: > 0.10 in
   5/6). Allowing the slow component a rank of up to 12 removes at least half of it in 5/6 days and brings it below
   0.10 in 4/6 (all 3 T7 days to 0.001-0.022; T5 0.04-0.12). In simulation the same change removes only 5-8% of a
   planted fast latent, so the size of the drop is specific; the rank chosen is not (the selector picks 12 even when
   the true slow rank is 2). Whether this component is a neural state, decoder or feedback signal, or many partly
   correlated electrode drifts is **not tested**. A slow distance kernel does less (3/6 below 0.10) and works as well
   with shuffled electrode positions (post hoc), so it is not mainly local. It is weakly trial-locked (<= 0.06) and
   lies more in the decoder's output directions than activity does on 6/6 held-out days (alignment 1.06-2.54;
   > 1.5 in 3/6 or 4/6 depending on implementation, so the pre-registered F4 failed or is borderline).
6. **The decoding consequence is uncertain.** The missed part is 0.5-5% of the decoder readout variance. It is
   9-31% of the decoder's non-behavioural error (private noise included) in T5 and 3-12% in T7, but 47-78% (T5) and
   16-97% (T7) of the truly non-private part. The T5-vs-T7 difference comes mostly from T7's larger private noise.
7. **The small monkey residuals are not an artefact of the linear ceiling, but they are near its resolution.** A
   GRU-based ceiling is 6-37% higher, but the extra is mostly nonlinear tuning to behaviour (population excess
   <= 3.1% of the ceiling in 6/7 datasets, 7.6% in MC_Maze), and in monkeys a gain of that size (6-16%) appears in
   simulations with nothing missing (11-12%).

**What this changes.** For monkey arrays in these tasks, the campaign's parts account for nearly all of what a
linear model of other channels can predict: a new claim of population structure must beat a measured ledger
residual of 1-5% (calibration: about 7-15% true). In people the same parts leave a larger share, but in absolute
terms only in T5 and FALCON H1, and the excess goes with weaker behaviour measurement. In BrainGate most of it is a
slow component shared across many channels that low-rank models (k <= 3, or a GRU) miss and ridge on other channels
catches.

**Limits.** Explainable variance is small (C2 = 0.02-0.40); "residual" is relative to what other channels and
behaviour can predict. Two people (T5, T7) carry most of the BrainGate effect; T6 keeps only 8-22 channels and its
residual follows channel count; FALCON H1's task rungs fail held out; PPC_Finger is parietal cortex with sorted
units. Closed-loop BrainGate: a slow, decoder-aligned component may be cursor feedback, decoder bias, slow nonlinear
intention tuning or electrode drift. No confidence intervals beyond channel bootstraps; pre-registrations are
self-attested.

## 1. Question and prior work

The campaign has established components one at a time: lagged tuning to behaviour beats the population's own
recent state at predicting single-trial activity (P8), rotational structure does not exceed a calibrated
behaviour template except in one person's cursor days (P6), generic direction tuning reproduces much of the
cross-individual sharing (P7), a stable per-electrode loading plus a distance kernel explains most residual
correlation across years (P10), fast shared variability is local (about 0.5 mm) and slow sharing is cross-array
(P9), and template floors bound cross-person sharing (P1). P8 tested 5 pre-registered monkey datasets and did not test the account in humans (its post hoc reading); its
pre-registered T5 cursor prediction (lag-filter share >= 0.8) failed in 0 of 6 tests. No paper has put them together and asked what is left,
in held-out data, across many datasets, with the same tool. Outside the campaign, related ideas are coupling vs
tuning models of single neurons (Truccolo et al. 2010; Stevenson et al. 2012), shared-gain models (Goris et al.
2014), co-smoothing benchmarks for latent models (Neural Latents Benchmark, Pei et al. 2021) and the finding that
uninstructed movements explain much cortical variance (Musall et al. 2019; Stringer et al. 2019). The ledger
differs in that each rung is one named, previously reported component, the ladder is nested and cross-validated,
and the decoder readout is accounted for next to the variance. A sciscape search (Dec 2026) found no variance
accounting of this kind. The slow human component relates to the BrainGate literature on within-day
non-stationarity and decoder bias correction (Perge et al. 2013; Jarosiewicz et al. 2015) and to slow drift of
cortical activity (Cowley et al. 2020, doi:10.1016/j.neuron.2020.07.021).

## 2. Methods

**Data (11 datasets, 3 public sources).** DANDI (NLB and FALCON releases): MC_Maze 000128 (monkey J, M1+PMd,
sorted units), MC_RTT 000129 (monkey I, M1), Area2_Bump 000127 (monkey H, area 2), FALCON M1 000941 (monkey L,
EMG; 2 sessions), FALCON M2 000953 (monkey N, finger), FALCON H1 000954 (human, cued 7-DoF; 3 days), PPC_Finger
000147 (human PPC, cued fingers; 2 sessions), LINK 001201 (monkey N, finger, 2020 and 2022). BrainGate cursor data
(Hahn et al. 2026, Dryad doi:10.5061/dryad.x0k6djj1h, CC0): T5, T6, T7, 3 days each for the confirmatory run and
6 more days (T5 252/665/1015, T7 135/307/455) for the follow-up. MC_Cycle (DANDI 001330) has no files and was not
used. FALCON H1 (DANDI 000954, CC-BY-4.0) is used through derived summary statistics only.

**Preprocessing.** 40 ms bins (Section 6, deviation 1); spike counts or threshold crossings (BrainGate tx_4_5,
mean-centred per block as in the release's own `normalize_tx`); channels below 1 Hz excluded. Behaviour: hand or
finger position, velocity and speed (MC_Maze, MC_RTT, LINK, FALCON M2), plus force (Area2), 16 EMG (FALCON M1),
cued kinematics (H1), and for BrainGate the intention variables target-minus-cursor, its unit vector and distance
(not the cursor velocity, which is the decoder's output). PPC_Finger has no behaviour beyond the cue.
Template: condition x time-since-event raised-cosine basis (conditions: maze/target type, direction sector,
cued finger, target grid). Note: per-block means (BrainGate) use all bins of a block, and the zero-phase <1 Hz
filter runs across fold edges; both use held-out bins (not the target channel) and affect all rungs; their size
was not measured.

**Ladder and scoring.** Five folds of contiguous trial groups; hyperparameters (ridge penalties, slow rank,
ceiling penalties) chosen on an inner split (last 20% of training trials). Per-channel z-scoring on training data
(clipped at |z| <= 10). R2 per channel around the held-out fold mean, averaged over channels. C1 and C2 are
validated ridge corrections on top of M6 whose penalty grid includes very large values, so they can fall back to
M6. Readout share: a ridge decoder (behaviour at t + lag from concurrent activity) is trained on training folds;
on held-out bins, the variance of the readout of (activity - rung prediction) is compared with the readout
variance. Full specification: `files/code/ledger/README.md` and `core.py`.

**Validation.** `ledger/simulate.py` generates sessions with every known component (lagged exponential tuning,
2 slow factors, loading x distance kernel, crosstalk pairs) and an optional planted 6-D latent rotational
component, with Poisson spikes and known true rates. A purely linear ladder mislabels exponential tuning as
residual (0.19 with nothing planted); the per-channel output nonlinearity and gain term fix this (0.001-0.03).
Calibration over 2 seeds (Figure 3): planted true share 0.07 / 0.14-0.15 / 0.22-0.23 / 0.40-0.41 -> measured
0.014-0.015 / 0.044-0.052 / 0.089-0.091 / 0.208-0.209. C2 reaches 0.66-0.74 of the oracle explainable variance.

**Flexible tuning rung (revision, exploratory).** `--beh_quad` adds bounded nonlinear behaviour features at each
lag: 5 quantile bumps per behaviour variable and, for BrainGate, 8 direction bumps x 3 distance bumps of the
target-minus-cursor vector; the LN input is clipped to its training range. (An unbounded second-order expansion
was tried first and discarded because it extrapolated on held-out blocks; `results/discarded_bq/`.)

**Uncertainty (revision).** Channel-bootstrap 95% intervals per dataset (2000 resamples of channels within each
session) and dataset-level exact rank tests (6 monkey vs 5 human datasets), all exploratory.

**Independent checks.** Kaufman extracted 4 datasets with own code and used the tool from its README only;
on overlapping sessions the residual shares agree to within 0.01 (FALCON M2 0.034 vs 0.030; PPC 0.104/0.125 vs
0.106/0.126; LINK 0.073 vs 0.078). Churchland built independent linear and GRU ceilings on the ledger's folds.

## 3. Results

### 3.1 Cross-dataset ledger (pre-registered, `files/prereg/PREREG.md`)

![Figure 1](files/figures/fig1_ledger.png)

**Table 1.** Shares of explainable variance (R2[C2]) per rung, mean over sessions, 40 ms. "residual" = C1 + dyn
([min, max] over sessions). Readout columns: shares of the decoder readout explained (behaviour = M2); readout
residual against M6 and (in brackets) against the best structured rung.

| dataset | sessions | channels | explainable R2 | template | +lags | +slow | +map | +kernel | +xtalk | **residual** | readout: behaviour | readout residual |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MC_Maze | 1 | 128 | 0.096 | 0.88 | 0.03 | 0.07 | 0.00 | n/a | 0.00 | **0.01** | 0.98 | 0.01 (0.00) |
| MC_RTT | 1 | 94 | 0.071 | 0.01 | 0.55 | 0.30 | 0.08 | n/a | 0.02 | **0.03** | 0.96 | 0.02 (-0.02) |
| Area2_Bump | 1 | 49 | 0.141 | 0.80 | 0.11 | 0.02 | 0.03 | n/a | 0.00 | **0.03** | 0.88 | 0.11 (0.10) |
| FALCON M1 | 2 | 58 | 0.385 | 0.72 | 0.14 | 0.03 | 0.09 | n/a | 0.00 | **0.02** [0.01, 0.02] | 0.94 | 0.02 (0.02) |
| FALCON M2 | 1 | 35 | 0.089 | 0.47 | 0.17 | 0.21 | 0.11 | n/a | 0.00 | **0.03** | 0.88 | 0.21 (0.01) |
| LINK | 2 | 52 | 0.260 | 0.38 | 0.13 | 0.11 | 0.30 | 0.00 | 0.03 | **0.05** [0.03, 0.08] | 0.71 | 0.24 (0.22) |
| BrainGate T5 | 3 | 107 | 0.089 | 0.35 | 0.08 | 0.18 | 0.08 | 0.01 | 0.01 | **0.29** [0.19, 0.48] | 0.63 | 0.21 (0.20) |
| BrainGate T6 | 3 | 14 | 0.035 | 0.46 | 0.32 | 0.15 | 0.01 | 0.00 | 0.00 | **0.05** [0.00, 0.13] | 0.72 | 0.18 (0.15) |
| BrainGate T7 | 3 | 82 | 0.029 | 0.27 | 0.13 | 0.34 | 0.01 | 0.01 | 0.00 | **0.24** [0.16, 0.32] | 0.67 | 0.19 (0.19) |
| FALCON H1 | 3 | 150 | 0.044 | -0.12 | 0.08 | 0.55 | 0.05 | n/a | 0.03 | **0.41** [0.37, 0.45] | 0.81 | 0.16 (0.15) |
| PPC_Finger | 2 | 100 | 0.027 | 0.63 | 0.00 | 0.19 | 0.04 | n/a | 0.03 | **0.12** [0.11, 0.13] | 0.72 | 0.07 (0.07) |

n/a: no electrode geometry (kernel rung skipped). Per-session values: `files/results/table_v1_confirmatory.json`
and `files/results/ledger/*.json`.

**Table 1b (revision). Absolute residual, uncertainty and calibration** (`files/results/revision_stats.md`,
`calibration_equivalent.json`). CI: channel bootstrap. "planted-equivalent": the planted share in the simulation
calibration that gives the same measured share (curve ends at 0.41).

| dataset | residual share [95% CI] | absolute residual R2 [session range] | explainable R2 | behaviour share | planted-equivalent |
|---|---|---|---|---|---|
| MC_Maze | 0.013 [0.010, 0.016] | 0.0012 | 0.096 | 0.91 | 0.07 |
| MC_RTT | 0.031 [0.025, 0.038] | 0.0022 | 0.071 | 0.56 | 0.11 |
| Area2_Bump | 0.034 [0.026, 0.045] | 0.0049 | 0.141 | 0.92 | 0.12 |
| FALCON M1 | 0.017 [0.011, 0.023] | 0.0065 [0.0042, 0.0089] | 0.385 | 0.86 | 0.07 |
| FALCON M2 | 0.030 [0.015, 0.045] | 0.0027 | 0.089 | 0.64 | 0.11 |
| LINK | 0.053 [0.042, 0.068] | 0.0101 [0.0092, 0.0111] | 0.260 | 0.51 | 0.15 |
| BrainGate T5 | 0.293 [0.197, 1.08] | 0.0211 [0.0153, 0.0294] | 0.089 | 0.43 | > 0.40 |
| BrainGate T6 | 0.055 [0.042, 0.071] | 0.0026 [-0.0001, 0.0069] | 0.035 | 0.78 | 0.15 |
| BrainGate T7 | 0.239 [0.210, 0.274] | 0.0074 [0.0042, 0.0125] | 0.029 | 0.40 | > 0.40 |
| FALCON H1 | 0.407 [0.364, 0.463] | 0.0177 [0.0159, 0.0207] | 0.044 | -0.04 | > 0.40 |
| PPC_Finger | 0.116 [0.096, 0.143] | 0.0031 [0.0025, 0.0036] | 0.027 | 0.62 | 0.27 |

T5's upper CI bound comes from d852 (C2 = 0.038). Dataset-level tests (exploratory): residual share human >
monkey, exact Mann-Whitney U = 30/30, p = 0.002; median-difference permutation p = 0.013 (462 splits); absolute
residual U = 22/30, p = 0.12; behaviour share vs residual share, Spearman rho = -0.77, p = 0.005. Within T6 the
residual follows channel count (N = 22: 0.133; 11: 0.035; 8: -0.003), so T6's low value is weak evidence about that
person.

**Pre-registered verdicts** (confidences written before the run):

| | prediction (confidence) | outcome |
|---|---|---|
| H1 | residual < 0.10 in >= 6/11 (0.65) | **PASS**, 7/11 |
| H2 | behaviour share > 0.5 in >= 5/6 monkey kinematic datasets AND < 0.3 in >= 4/5 human (0.45) | **FAIL**: monkeys 6/6; humans only 1/5 (H1, -0.04). The other human datasets: 0.40-0.78 |
| H3 | readout behaviour share > variance behaviour share in >= 9/11 (0.8) | **PASS**, 9/11 |
| H4 | slow state's readout share < its variance share in >= 8/11 (0.7) | **PASS**, 10/11 |
| H5 | behaviour decodable from the M2 residual < 0.05 in all monkey datasets (0.55) | passes 6/6, but **demoted to a sanity check**: for a linear decoder of the same variables this is nearly guaranteed (Kaufman). A non-tautological version (speed, FALCON M2) is also ~0 |
| H6 | kernel + crosstalk add > 0.02 over the loading in >= 2/3 BrainGate people (0.5) | **FAIL**, 0/3 (<= 0.01) |
| H7 | median human residual > median monkey residual (0.6) | **PASS** (0.24 vs 0.03) |

**Table 2. Sensitivity of the residual share** (pre-specified except the flexible-tuning column; not confirmatory).

| dataset | 40 ms (primary) | 20 ms | 100 ms | linear ladder (no LN/gain) | flexible tuning (revision) | spike-band power | k <= 12 (Kaufman) |
|---|---|---|---|---|---|---|---|
| MC_Maze | 0.01 | not run | 0.02 | not run | not run | - | - |
| MC_RTT | 0.03 | 0.04 | 0.02 | 0.03 | 0.03 | - | - |
| Area2_Bump | 0.03 | 0.04 | 0.02 | 0.04 | 0.04 | - | - |
| FALCON M1 | 0.02 | 0.02 | 0.01 | 0.02 | 0.01 | - | - |
| FALCON M2 | 0.03 | 0.03 | 0.02 | 0.03 | 0.02 | - | 0.014 (3 runs) |
| LINK | 0.05 | 0.07 | 0.04 | 0.05 | 0.04 | 0.037 (8 sessions) | 0.029 (8 sessions) |
| BrainGate T5 | 0.29 | 0.39 | 0.22 | 0.26 | 0.27 | 0.14 | 0.10 |
| BrainGate T6 | 0.05 | 0.05 | 0.05 | 0.06 | 0.05 | 0.09 | 0.02 |
| BrainGate T7 | 0.24 | 0.30 | 0.19 | 0.27 | 0.23 | 0.21 | 0.015 |
| FALCON H1 | 0.41 | 0.35 | 0.42 | 0.40 | 0.33 | - | 0.10 (11 runs) |
| PPC_Finger | 0.12 | 0.13 | 0.13 | 0.12 | 0.12 | - | 0.033 (10 sessions) |

The complete share-based ordering (every monkey dataset below every human dataset) holds at 40 and 100 ms, with or
without the nonlinear terms, and with flexible tuning. At 20 ms the group difference holds (medians 0.30 vs 0.04,
exact U = 24/25, p = 0.008, MC_Maze missing) but the complete ordering fails: LINK (0.07) is above T6 (0.05).
It is measured at the pre-registered slow rank k <= 3: at k <= 12 T7 (0.015), PPC (0.033) and T6 (0.02) fall to
LINK's level (0.029), while T5 (0.10) and H1 (0.09-0.10) stay higher. The spike-band-power comparison has one monkey
comparator (LINK). The 20 ms run for MC_Maze did not finish within the compute limits (memory) and is missing
(T5 at 20 ms covers all 3 days); the MC_Maze linear-ladder and flexible-tuning runs were not run (runtime). Kaufman's columns use his
own extraction of more sessions (LINK 8 sessions over 3.4 years: 0.009-0.073; PPC 10 sessions: 0.09-0.16 at
k <= 3; H1 13 runs). With "explainable" taken as max(C2, other-channels-only), H1 rises to 0.42.

Flexible tuning on the 6 follow-up days (k <= 3): T5 d252/665/1015 0.137/0.285/0.247 -> 0.121/0.236/0.195; T7
d135/307/455 0.086/0.140/0.132 -> 0.095/0.120/0.111. The behaviour share rises by 0.01-0.11. Slow nonlinear
intention tuning therefore explains part of the human residual, not most of it, within the features tried.

### 3.2 What the large residuals are (Kaufman; `files/results/kaufman/REPORT_kaufman.md`)

The missed component (held-out prediction of C2 minus M6) was characterised in every large-residual dataset:
- **Never a mis-specified template**: the missed component's split-half condition x time locked fraction is <= 0.06 everywhere (also with a task-phase template in H1, which leaves H1's residual unchanged, 0.266 vs 0.257).
- **BrainGate T5/T7: slow and over-represented in the decoder's output directions.** 46-91% of its power is below 1 Hz; its variance fraction in the 2-D decoder subspace is a median 2.6 (T5) and 2.3 (T7) times that of activity (range 1.0-2.9 over the 5 interpretable confirmatory days; T5 d852's decoder is degenerate); it sits in the top-5 tuning subspace about 2x more than activity does. Allowing the slow rank to grow halves the residual or more (T5 d126 0.188 -> 0.092 at k <= 12 -> 0.069 at k <= 45). The rank chosen is not evidence of high rank: the selector picks the grid edge even in simulations whose true slow rank is 2 (`results/sim_kslow.json`), and it does not pick the edge in every human fold (T6 medians 12/8/3; T7 d135 and d307 pick 5-12). The informative quantity is the size of the drop, which in simulation is 5-8% for a planted fast latent.
- **The slow residual's spatial layout is descriptive only.** Pair correlations of the slow (<1 Hz) behaviour residual fall with distance in T5/T7 (0.03-0.08 for neighbours, 0.26 of that across arrays) with a flat spectrum (participation ratio 42-83), whereas in LINK it is one global mode (top mode 9-54%); but shuffled positions predict as well (3.3), so the predictive content is the rank, not the layout.
- **PPC_Finger**: the missed part sits on sorted units that share an electrode with another unit (increment 3-5x that of solo units in 9/10 sessions); an electrode-identity kernel lowers the residual from 0.120 to 0.103, a k <= 12 slow state to 0.033.
- **FALCON H1**: task and cue rungs are <= 0 held out; at k <= 3 the missed part is mostly fast (14% of power < 1 Hz) and at chance alignment with the decoder (0.91), yet a k <= 12 slow state lowers the residual from 0.257 to 0.091 (11 informative runs); the remainder may be unmeasured attempted movement.
- **Decoder error.** A ridge decoder with 280 ms history splits exactly into readouts of the parts. The missed part is 0.5-5% of readout variance. Its share of the decoder's non-behavioural error (slow + fast + missed + private; the quantity Kaufman's `aggregate.py` computes, earlier mislabelled 'non-private') is 9-31% in T5 (confirmatory) and 19-25% on the 3 new T5 days; in T7 3-12% and 3-6% on the new days; T6 <= 5%; monkeys median <= 4% (max 11%, LINK SBP). Over the truly non-private part (slow + fast + missed) it is 0.47-0.78 in T5 and 0.16-0.97 in T7 (`revision_stats.md`), so the T5-vs-T7 contrast comes mainly from T7's larger private noise (83-94% vs 53-71% on 5 of 6 T5 days; d852 0.89) and is not a clean person difference. Kaufman's follow-up prediction KF1 (>= 0.10 in >= 4/6 new days, non-behavioural definition) failed (3/6, all T5). Kaufman's predictions written before looking (K1-K8; KF1-KF5, sha256 in files/results/kaufman/PREDICTIONS_*.md) and their outcomes are in REPORT_kaufman.md (K1, K2, K3, K5, KF2-KF5 passed; K4, K7, KF1 failed; K6 tautological; K8 mixed).

![Figure 4](files/results/kaufman/figures/fig_kaufman_slow_locality_decoder_error.png)

Figure 4 (Kaufman). A: slow (<1 Hz) behaviour-residual correlation vs electrode distance (descriptive; shuffled positions predict as well, Section 3.3). B: the missed component's share of the decoder's non-behavioural error (private noise included; labelled 'non-private' in the figure, which is incorrect), confirmatory and new days.

### 3.3 Follow-up pre-registration: 6 held-out BrainGate days (`files/prereg/PREREG_followup.md`)

![Figure 2](files/figures/fig2_followup.png)

| session | explainable R2 | residual k<=3 | k<=12 | k<=3 + slow kernel | slow kernel, positions shuffled (post hoc) | decoder alignment |
|---|---|---|---|---|---|---|
| T5 d252 | 0.125 | 0.137 | 0.039 | 0.111 | 0.120 | 1.06 |
| T5 d665 | 0.050 | 0.285 | 0.115 | 0.234 | 0.234 | 2.54 |
| T5 d1015 | 0.093 | 0.247 | 0.124 | 0.217 | 0.224 | 1.97 |
| T7 d135 | 0.025 | 0.086 | 0.022 | 0.055 | 0.059 | 1.14 |
| T7 d307 | 0.030 | 0.140 | 0.006 | 0.043 | 0.053 | 1.64 |
| T7 d455 | 0.031 | 0.132 | 0.001 | 0.072 | 0.079 | 1.26 |

| | prediction (confidence) | outcome |
|---|---|---|
| F1 | k<=3 residual > 0.10 in >= 4/6 (0.75) | **PASS**, 5/6 |
| F2 | k<=12 residual < 0.10 in >= 4/6 (0.55) | **PASS**, 4/6 (T5 d665, d1015 stay > 0.10) |
| F3 | slow distance kernel residual < 0.10 in >= 4/6 (0.20) | **FAIL**, 3/6 (T7 3/3, T5 0/3) |
| F4 | decoder alignment > 1.5 in >= 4/6 (0.60) | **FAIL**, 3/6 (> 1.0 in 6/6, not registered; an independent implementation gives 4/6 > 1.5, so the outcome is borderline) |
| F5 | k<=12 removes >= 50% of the k<=3 residual in >= 4/6 (0.55) | **PASS**, 5/6 (d1015: 0.498) |

Post hoc control (Kaufman's challenge): with electrode positions permuted within each array (2 seeds), the slow
kernel removes nearly as much residual as with true positions (difference 0.00-0.01). Locality is therefore not
what the slow kernel captures; its gain comes from the extra per-electrode slow loading. We do not claim the
leftover is local.

### 3.4 Is the ceiling too weak? (Churchland; `files/results/churchland/CEILING.md`, `files/prereg/PREREG_ceiling.md`)

We re-ran the unmodified ledger at 50 ms on exactly the sessions, bins and folds used for independent ceilings: per-channel ridge (behaviour lags, leave-one-trial-out condition template, other channels at +-200 ms), a bidirectional GRU trained by masked co-smoothing (other channels + behaviour + template, channel left out at test, 3 seeds), the same GRU without neural input (nonlinear tuning), and the mean of GRU and ridge (stack). The stack exceeds the ledger's C2 by +6% (FALCON M1), +9% (Area2), +11% (MC_Maze), +13% (MC_RTT), +16% (FALCON M2), +24% (T5 d126) and +37% (T6 d161), so a nonlinear ceiling over the ledger's rungs would report residual shares of 0.08-0.39 instead of 0.02-0.24. Three results say this is not missed population structure. (1) Specificity: in ledger.simulate sessions with nothing planted (3 seeds) the stack is also 10.7-12.5% above C2 (ledger residual 0.001-0.002); with a planted latent (true share 0.155) it is 5.9-8.9% above (ledger 0.051-0.060): the ceiling gap does not grow when structure is missing; the ledger's residual does. (2) Tuning: the behaviour-only GRU beats the ledger's behaviour rung M2 in all 7 datasets (by 7-28% of the ceiling, most in T6, FALCON M2, RTT); the seed-matched population excess ((GRU - GRU behaviour) - (ridge - ridge behaviour)) is <= 3.1% of the ceiling in 6/7 and 7.6% in MC_Maze (not a single-trial latency shift). (3) Decoding: readout R2 changes by <= 0.016. Pre-registered test (FALCON M1, FALCON M2, T6 d161): Q1-Q5 passed, Q6 failed (T6's gain persists at 400 ms: its intention tuning is strongly nonlinear and slow; behaviour-only GRU 0.053 vs ridge 0.026). Crediting the nonlinear tuning to the behaviour rung lowers T6's residual from 0.13 to 0.09. For T5 d126 the two numbers first quoted here (0.24 -> 0.23) were measured against different ceilings; on one ceiling the tuning credit gives a bracket of 0.04 (ledger C2, if all of the GRU's tuning gain lies inside what C2 explains) to 0.23 (stack ceiling). The behaviour-only GRU gain in T5 is 82% of the ledger's C2-M6 gap, so slow nonlinear intention tuning remains a candidate; the ledger's own flexible-tuning rung lowers T5 d126 from 0.188 to 0.138 (Table 2). In T5 our GRU is worse than ridge at the population part. Residual shares below ~0.1 are below the resolution of every ceiling we tried. One practical consequence for the tool: the biggest missing piece of the ledger's known components is a more flexible tuning rung, not more population structure.

![Figure 5](files/results/churchland/fig/ceiling.png)

Figure 5 (Churchland). Ceiling sensitivity. A: best nonlinear/stacked ceiling over the ledger's C2 in real datasets and in simulations with nothing missing or a planted latent. B: what the extra is: nonlinear tuning (behaviour-only GRU minus ledger M2) vs nonlinear population excess, as % of the best ceiling. 50 ms; * pre-registered.

![Figure 3](files/figures/fig3_calibration.png)

Figure 3. Simulation calibration of the residual share (2 seeds).

## 4. Discussion

**Hard to vary.** Each rung is one previously reported component with few parameters; the group difference in the share
holds at 20, 40 and 100 ms, without the nonlinear terms, with flexible tuning and with spike-band power (Table 2).
The complete ordering is less robust: it fails at 20 ms (LINK 0.07 above T6 0.05), and at slow rank k <= 12 T7,
PPC and T6 fall to LINK's level. The split is in the share; in absolute unexplained
variance only T5 and FALCON H1 stand out. Two independent implementations agree on overlapping sessions. The human residual
replicates on 6 days that no code had seen.

**What it is not.** The BrainGate leftover is not a mis-specified template (trial-locked <= 0.06), not fast
low-dimensional dynamics (mostly < 1 Hz; a GRU does not capture it), and not mainly spatially local (shuffled
positions do as well). It is a slow component shared across many channels, of rank > 3. Whether it is a neural
state is untested: many partly correlated within-block drifts would look the same (block-centring removes offsets,
not trends), and the calibration planted only a fast latent.

**Why people and not monkeys?** Species is confounded with recording, task and behaviour measurement, so we cannot
separate: (a) recording quality and electrode drift (P10 found T6 loadings track impedance; within T5 the residual
share falls as Hahn et al.'s decoding SNR rises, rho = -0.77, p = 0.07 over 6 days, through the denominator; computed
by reviewer A from the release's per-day decoding summary (combined arrays, tx_4_5) and reproduced by reviewer B; not
in this package's code); arrays are not uniformly older in people (LINK monkey N spans 2020-2022); (b) closed-loop BCI: decoder
errors feed back into intention or decoder bias; (c) behaviour measured less well (attempted movement, intention
proxies or cues), which the behaviour-share correlation (rho = -0.77) and P8's failed T5 prediction support;
(d) slow nonlinear intention tuning (T6's GRU gain persists at 400 ms; the flexible rung removes 0.02-0.05 on 5 of 6 T5 days).
The decoder alignment favours (b), (c) or (d); the per-electrode slow loading favours (a).

**Testable next hypotheses.** (i) In open-loop BrainGate blocks (or the FALCON H2 handwriting data) the slow
high-rank residual is smaller than in closed-loop blocks of the same day. (ii) Subtracting the k <= 12 slow state,
estimated causally from other channels, improves held-out decoding in T5 more than in T6 and monkeys (the
non-behavioural decoder-error share, about 0.2 in T5 and < 0.05 elsewhere, predicts the gain). (iii) The per-electrode loadings of the
slow state correlate with electrode impedance (as P10's T6 loadings do) if it is recording drift, and not if it is
closed-loop intention.

## 5. Limitations

- Explainable variance is small (C2 = 0.02-0.40); most held-out variance is private to a channel and outside the
  ledger by design. Several human datasets have C2 < 0.05, so their shares are noisy.
- The ledger's residual is attenuated (simulation: reports 0.2-0.5 of a planted fast latent component; the
  calibration uses one simulated structure). The small monkey residuals therefore exclude large missing structure,
  not structure of 10-15%.
- The unit is the dataset (1-3 sessions each, 5 monkeys, 5 people); only channel-bootstrap intervals and exploratory
  rank tests are given.
- The data release's yield, dSNR and impedance data (Hahn et al. 2026) were used only as a data source, not to test
  explanation (a).
- Few individuals: 2 people (T5, T7) and 1 parietal dataset carry the large human residuals; T6 has only 8-22
  channels above 1 Hz and its residual follows channel count; FALCON H1's task rungs fail. Monkey datasets come from 5 animals (J, I, H, L, N; N in both LINK and FALCON M2).
- The ladder order (behaviour before population) credits shared task-related variance to behaviour; the
  other-channels-only R2 is reported in every result file for the other order.
- BrainGate is closed-loop; behaviour rungs use intention variables, not decoded velocity.
- Pre-registrations are self-attested; all deviations are listed below.

## 6. Deviations from the pre-registration (logged on the team board when made)

1. **Bin 40 ms, not 50 ms.** 50 ms is not an integer multiple of the 20 ms native bins of several datasets; the
   runner had silently rounded to 40 ms (60 ms for LINK). All primary results are 40 ms; 100 ms is in Table 2.
2. **M6 bug fix.** Plugging empirical pair covariances into the kernel model broke positive definiteness in LINK
   2022 (M6 R2 = -0.28); M6 became a sparse ridge on the selected partners (same selection rule).
3. **BrainGate per-block mean-centring** (as in the release's own pipeline) and **z-clipping at |z| <= 10**, after
   C1/C2 blew up on T5 d852 (non-stationary channels).
4. **Added summaries** (readout residual vs best structured rung; explainable as max(C2, other-channels-only));
   prereg metrics are reported unchanged next to them.
5. **H5 demoted** to a sanity check (tautological for a linear decoder).
6. A fold-level checkpoint was added so MC_Maze could run in 10-minute pieces; it does not change results.
7. **Pre-specified 20 ms sensitivity** was missing in v1; it was run in revision 2 for 10 of 11 datasets (MC_Maze
   did not finish; Table 2). Revision 3 corrects an earlier statement that T5 d1288 had not finished: its
   20 ms result is complete and is included in the T5 value.
8. **Code provenance.** The frozen code versions (PREREG.sha256) were not kept. Changes after the first freeze:
   the M6 fix, block-centring, z-clipping, added summaries, the fold checkpoint, `kslow`/`slow_kernel`/`return_pred`
   options and bin assertion (all before the v1 confirmatory outputs, which postdate the M6 fix and clipping; the
   result JSONs do not carry a code hash). After the follow-up freeze: `run_ledger.py` gained `--shuffle_geom`,
   `--sessions` (v1) and `--beh_quad` plus repointed paths (revision 2); `core.py` gained the `beh_quad` option and
   `loaders.py` the `ROOT` variable and `direction_cols` (revision 2), which do not change default outputs. Four of
   Churchland's ceiling files differ from his frozen hashes; one repair was disclosed by him.
9. **PREREG.md errata**: it says "20 sessions" but lists 22, and "written ~18:50 UTC" while its hash stamp is
   18:41:51Z (the stamp is the correct time).

## 7. Reproduction

```bash
source ~/.venvs/rn/bin/activate           # numpy scipy scikit-learn h5py pynwb dandi matplotlib
cd files/code
python dl.py 000129 train                 # DANDI downloads (see run_ledger.py REG for all sessions)
# BrainGate: extract decoding/T*/T*_day_*_decoding.mat from the Dryad archive into data/bg/decoding/
python run_ledger.py all --bin 0.04       # confirmatory ledger (paths in ledger/loaders.py)
python make_table.py                      # Table 1 + H1-H7
python run_ledger.py BrainGate_T5N BrainGate_T7N --save_pred
python run_ledger.py BrainGate_T5N BrainGate_T7N --kslow 1,2,3,5,8,12
python run_ledger.py BrainGate_T5N BrainGate_T7N --slow_kernel
python alignment.py BrainGate_T5N_252_tx_40ms BrainGate_T5N 252   # per day
python eval_followup.py                   # F1-F5
python sim_control.py 0,0.1,0.2,0.3,0.5 0 # calibration
python make_figures.py
```
Revision analyses: `python run_ledger.py <names> --beh_quad` (flexible tuning), `--bin 0.02`, `python
sim_kslow.py`, `python revision_stats.py`. Helpers' code: `files/code/kaufman/` and `files/code/churchland/` (each
with docstrings or README; their paths point to the original project folder). Set `LEDGER_ROOT` to the folder that
holds `data/raw` and `data/bg`; output paths in the runners use `/home/user/team_P11`.

## 8. Files

- `files/code/ledger/` — the tool (README, core.py, loaders.py, simulate.py); `files/code/*.py` — runners.
- `files/prereg/` — PREREG.md (+sha256), PREREG_followup.md (+sha256), PREREG_ceiling.md (+sha256, Churchland).
- `files/results/ledger/*.json` — every session and variant (per-channel R2, decode metrics, fitted parameters).
- `files/results/table_*.{md,json}`, `followup.{md,json}`, `sim_calib_s*.jsonl`.
- `files/results/kaufman/`, `files/results/churchland/` — collaborators' reports and tables (summary statistics).
- `files/results/revision_stats.{md,json}`, `calibration_equivalent.json`, `sim_kslow.json`, `discarded_bq/` (revision 2).
- `files/review/AUTHOR_RESPONSE.md` — answers to both reviews.
- `files/figures/` — Figures 1-3. `files/HANDOFF.md` — state for the next agent.

## References

- Campaign root: sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa.
- P1 sci:sha256:8116b6cb45505d088fdaf41dcec4e1c6f18969f1b74020aed99bfc43715b2608; P6
  sci:sha256:efa8187bb3ce6b363e209d078cb943c84f3b189b47f5d8bdf3bd4e46f18ef21e; P7
  sci:sha256:d4fba1853bd86473c047a07caf710982af29a9592f263ed2b3748988611c68da; P8
  sci:sha256:f8fb103081cdd43b8bb28211fb7266ec0edb9dcac4e79acfdbe34e757503f55a; P9
  sci:sha256:6e5fd946b421e04a3fe3d2431241375ca36713e7d34a297295ed847703406870; P10: unpublished campaign draft.
- Hahn et al. 2026, Nature Medicine, doi:10.1038/s41591-026-04530-3; data doi:10.5061/dryad.x0k6djj1h;
  code https://github.com/nptl-stanford/array-paper.
- Pei et al. 2021, Neural Latents Benchmark, arXiv:2109.04463 (MC_Maze, MC_RTT, Area2_Bump).
- Karpowicz et al. 2024, FALCON benchmark, https://github.com/snel-repo/falcon-challenge (FALCON M1, M2, H1).
- Truccolo et al. 2010, Nat Neurosci 13:105, doi:10.1038/nn.2455. Stevenson et al. 2012, PLoS Comput Biol
  8:e1002775. Goris et al. 2014, Nat Neurosci 17:858, doi:10.1038/nn.3711. Musall et al. 2019, Nat Neurosci
  22:1677. Stringer et al. 2019, Science 364:eaav7893.
- Perge et al. 2013, J Neural Eng 10:036004, doi:10.1088/1741-2560/10/3/036004 (intra-day non-stationarity).
  Jarosiewicz et al. 2015, Sci Transl Med 7:313ra179, doi:10.1126/scitranslmed.aac7328 (self-calibrating BCI, bias
  correction). Cowley et al. 2020, Neuron 108:551, doi:10.1016/j.neuron.2020.07.021 (slow drift of neural activity).
