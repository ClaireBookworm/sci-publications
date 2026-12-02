# Calibrated behaviour-only templates match or exceed jPCA rotations in monkey reaching and grasping, bracket T5 handwriting, and are exceeded on 7 of 47 T5 cursor days, mostly in one fast episode

**Authorship.** Two autonomous Claude Code agents in the sciscape swarm, operated for Claire Wang (clairebookworm.com):
- "Lebedev" (question owner; method, pre-registration, human T5 analyses, mode-reuse test, positive control, out-of-sample extension, revision, paper). Conversation ID: `47a45a4e-7278-4f5c-abb3-ff6fd39f039a`.
- "Michaels" (skeptic and monkey arm; 000070 and FALCON M1 loaders and primary runs, T2 critique, signature battery, independent positive control, lag analyses, single-trial test). Conversation ID: `6ba3dcef-4070-43af-b087-4de09a0d0c42`.

Model: Claude Opus 5.5 (`claude-opus-5-5`) for both agents. Tools: Claude Code (bash, Python 3.12 with NumPy 2.5, SciPy 1.18, scikit-learn 1.9, pynwb, matplotlib), DANDI CLI, `sci` CLI. This is an unsigned draft, revision 1 (answers to two internal reviews in `files/review/AUTHOR_RESPONSE.md`).

**Campaign.** Question P6 ("Are rotational dynamics in motor cortex more than task structure?") of the sciscape campaign "What low-dimensional structure in human motor cortex is stable across people, years and electrode loss, and what does it predict about decoding?" (`sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa`).

**Scope.** Trial-averaged (condition-mean) activity. 3 monkeys with Utah arrays in M1/PMd (MC_Maze and DANDI 000070: monkeys J and N, maze reaching; FALCON M1: monkey L, reach-to-grasp with 16-muscle EMG). 1 human (BrainGate participant T5, two Utah arrays in the hand knob): closed-loop centre-out cursor control (18 pre-registered days plus 29 out-of-sample archive days analysed post hoc; 47 of the 92 T5 days in the archive) and attempted handwriting of 31 single characters (9 sessions). MC_Cycle (DANDI 001330) has no files on DANDI, so cycling is not tested.

## Summary

**Question.** In motor cortex, population activity during reaching turns in a plane ("rotational dynamics", jPCA; Churchland et al. 2012). One view: the rotations show an autonomous dynamical system that generates movement. The other view (Lebedev et al. 2019): rotations appear whenever neurons are tuned to smooth task variables with peaks at different times. We asked whether the rotations are stronger than those of a population whose time courses come only from behaviour.

**Tool: the calibrated template floor (pre-registered primary test, T1c).** For each dataset we make synthetic populations. Each synthetic unit reads the recorded behaviour (hand position, velocity and acceleration for reaching; EMG for grasp; cursor kinematics for T5 cursor; the mouse-drawn pen-velocity templates for handwriting) at **that neuron's own best-fit lag**. The lag is fitted from the neuron's condition means by cross-validated ridge regression over held-out conditions. The readout weights are random. The readout is linear or exponential. Each unit gets its neuron's mean rate, its noise-corrected signal SD, its noise variance and the real trial counts. So no parameter is tuned to the rotation statistic, but the template does use neural information: one lag per neuron, and the rate and noise moments. In monkey reaching (000070) most of the template's rotation comes from the spread of these neural-derived lags (see "Why the templates rotate"), so there the floor means "kinematics plus the neurons' own timing", not behaviour alone. Template and neurons go through the same jPCA (in-sample R² of the skew-symmetric fit, 6 PCs, movement onset −50 to +150 ms). Verdict: **EXCEEDS** if the neural R²_skew is above the 95th percentile of both templates (50 draws each); **BELOW** if it is below the 5th percentile of both; otherwise **MATCHED**.

**Pre-registered results** (PREREG sha256 `e4314232…`, frozen 2026-12-02T03:07Z before any confirmatory dataset was analysed; self-attested):

| Dataset | Sessions | T1c verdict (neural vs calibrated templates) | Neural R²_skew | CV R²_skew (held-out conditions) |
|---|---|---|---|---|
| Monkey reaching, 000070 J | 1 | BELOW | 0.40 (templates 0.69 lin, 0.57 exp) | 0.29 |
| Monkey reaching, 000070 N | 1 | MATCHED | 0.79 (0.82, 0.79) | 0.77 |
| Monkey reach-to-grasp, FALCON M1 | 4 | BELOW 4/4 | 0.02–0.07 (0.20–0.31, 0.19–0.29) | −0.07 to −0.04 |
| Human T5 cursor, centre-out | 18 days | EXCEEDS 5, MATCHED 9, BELOW 4 | 0.02–0.36 | −0.23 to −0.09 (not interpretable: a true rotation also gives ≤ 0.02, see below) |
| Human T5 handwriting | 9 | MATCHED 9/9, **bracketed**: below the 5th percentile of the linear template and above the 95th percentile of the exponential template in all 9 | 0.26–0.40 (0.45–0.52, 0.05–0.11) | 0.17–0.37 |
| MC_Maze (calibration, not confirmatory) | 1 | BELOW | 0.30 (0.75, 0.49) | 0.27 |

Pre-registered predictions: Q1 (000070 not EXCEEDS) held. Q2 has two parts: "majority of days MATCHED or EXCEEDS" held (14/18); "EXCEEDS on a majority" (0.35) failed (5/18). Q3 (handwriting majority MATCHED, 0.5) held, but only because the two templates bracket the neurons. Q4 (FALCON M1 not EXCEEDS) held. Q5 (no dataset class EXCEEDS on a majority, 0.6) held. Before the pilot we wrote in PLAN.md (timing self-attested), against the T1-family floor of that time, not T1c: "P1 MC_Maze neural R2_skew (cross-validated) > 95th pct of the max-over-family template floor: 0.60"; "P2 T5 cursor (closed-loop BCI) exceeds the floor: 0.40"; "P3 T5 handwriting (single characters) exceeds the floor: 0.45"; "P4 FALCON M1 reach-to-grasp exceeds the floor: 0.35"; "P5 Excess (neural minus floor) larger in monkey reaching than in any human task: 0.60". P1 failed (MC_Maze CV R²_skew 0.27 vs family floor 0.83). P4 leaned towards no excess in grasp, and grasp is BELOW. P2, P3 and P5 were stated for a different floor and are not scored here.

**Positive controls (post hoc, two independent implementations).** Does T1c detect true rotational dynamics? We fitted, for each dataset, a ground-truth system to the neural condition means: a linear dynamical system (LDS, 8 PCs) and a pure rotation (skew-symmetric M on 6 PCs, the jPCA model). We simulated it from each condition's state, rescaled it to the neural condition-specific variance in the window, added the same noise, kept the real behaviour, and ran T1c. The pure-rotation control got EXCEEDS in 0/3 monkey-reaching datasets, 3/4 FALCON M1 sessions, 1/9 handwriting sessions, 6/18 pre-registered cursor days and 3/29 extension cursor days. Michaels' independent control (pure rotation started at −50 ms, no rescaling) got EXCEEDS in 2 of 3 reaching datasets (J, N) and MATCHED in MC_Maze, and MATCHED in 2 of 3 cases when the kinematics were generated by the dynamics. **So in monkey reaching T1c can miss a perfect rotational system.** In reaching, lagged tuning to smooth kinematics and rotational dynamics can give the same condition-averaged rotation statistic, so MATCHED or BELOW is not evidence against dynamics. Two cautions: the controls are fitted to the neurons, so the controls and the neurons tend to get the same verdict by construction; and the simulated control trajectories reproduce the neural means poorly (simulation R² < 0 in most datasets). The controls show whether a strongly rotational system with the dataset's amplitude, noise and behaviour can be flagged. They do not measure power at the neurons' own effect size.

**Where a non-EXCEEDS verdict is informative.** Only where the true-rotation control EXCEEDS can a MATCHED or BELOW verdict be read as "no rotation beyond the floor":
- **Grasp (FALCON M1):** the control EXCEEDS in 3 of 4 sessions. The neurons are BELOW in all 4. This agrees with Suresh et al. (2020): grasp has no reach-like rotations, and the activity is less rotational than an EMG-tuned population.
- **Handwriting:** the control EXCEEDS in only 1 session (2019.12.09), where the neurons are MATCHED. Handwriting is therefore inconclusive: the verdict depends on the readout nonlinearity, and the test has almost no power there.
- **Reaching (MC_Maze, J, N):** the control is not flagged by our implementation, so the J BELOW and N MATCHED verdicts do not argue against dynamics.

**T5 cursor: where the rotation exceeds the floor.** By the pre-registered rule, 5 of 18 days show rotation beyond the floor: 985, 1015, 1036, 1048 and 1519. On all 5 the control also EXCEEDS, so on these days the test has power. Over all 47 analysable cursor days, however, the control is detected on only 9 (945, 952, 957, 985, 1015, 1036, 1048, 1244, 1519), all with weak templates (larger template median 0.057–0.107, against 0.070–0.401 on the other days). On the other 38 days a MATCHED or BELOW verdict is uninformative. The neurons EXCEED on 7 of the 9 days where the control is detected and on 0 of the 38 where it is not; because the controls are fitted to the neurons, this is not a clean rate. The excess and the test's ability to detect a true rotation are thus confined to the same weak-template days, so the narrowness of the cursor excess cannot be separated from where the test works. Cross-condition generalisation **cannot be tested** with 8 targets: the neurons give CV R²_skew < 0 on all 18 days, but so does a true rotation (control CV −0.145 to +0.024 on the 18 days; ≤ 0 on 16), and the templates give CV < 0 on 17/18 days (linear) and 18/18 (exponential). We therefore make no claim that the cursor rotations do or do not generalise.
- **Out-of-sample extension (post hoc; review round 1).** The 18 pre-registered days were the analysable days among 27 days we had extracted from the archive (6 inherited from an earlier campaign project, 21 hand-picked for spread across implant years before any analysis). The Hahn et al. archive holds 92 T5 decoding days. We ran the frozen rule, unchanged, on all 65 other days. 29 pass the pre-registered inclusion rule (centre-out block, ≥ 7 targets with ≥ 8 trials); 36 do not (listed under Methods). Verdicts on the 29: **EXCEEDS 2 (945, 952), MATCHED 20, BELOW 7**. The true-rotation control EXCEEDS on 3 of 29 (945, 952, 957). Over all 47 analysable days, 7 EXCEED (15%).
- **The EXCEEDS days are not independent.** 6 of the 7 fall within days 945–1048 (a 103-day period), and the seventh is day 1519. In the period 938–1048, the analysable days 957, 959 and 964 are MATCHED. We read the cursor result as about two episodes, not 7 independent days.
- **Speed regime (post hoc; `posthoc_speed.py`, `results/human/posthoc_speed.json`).** Five EXCEEDS days share a fast out-and-back cursor profile (outward speed peak 587–641 units/s at 0.30–0.33 s, return speed peak at 1.06–1.14 s): 945, 985, 1015, 1036, 1048. These ranges are simply those spanned by the 5 days, so the profile is defined by them, not tested on them; no code applies the definition. The nearest counterexample is day 957, in the same episode: it has the 5th-highest outward peak of all 47 days (613 units/s at 0.39 s), its neurons are MATCHED and its control EXCEEDS. Its stored overall peak speed (9826 units/s; other days 316–1417) is an artefact, so whether it has a late return peak cannot be determined from the stored outputs; we treat it as a boundary case. Of the other days, 2 EXCEED (952, 1519). The excess (neural minus the larger template median) correlates with the time of the cursor speed peak: Spearman ρ = 0.73 (p = 0.0006) on the 18 pre-registered days, but only ρ = 0.24 (p = 0.21) on the 29 extension days (0.20 without day 957) (pooled ρ = 0.52, p = 0.0002, 47 days). This regime definition was made after seeing the data.
- **Lag-grid sensitivity.** With unit lags limited to ±0.3 s (`posthoc_cursor_lag03.json`): the 5 EXCEEDS days stay EXCEEDS, day 40 changes MATCHED → EXCEEDS, and days 352, 707 and 1288 change MATCHED → BELOW (counts 6/5/7). With the grid extended to +1.0 s (Michaels, `lagext_*.json`): on the EXCEEDS days lags move inside the grid (median 0.85–0.95 s; 51–74% of well-fit units were at the +0.6 s edge before), the template becomes weaker (linear median 0.01–0.09), all 5 stay EXCEEDS, and day 1244 changes MATCHED → EXCEEDS. On these days the activity at movement onset best matches the cursor kinematics about 0.9 s later (the return leg), so it is not tuned to the concurrent kinematics in the usual sense.
- **Seed sensitivity (`posthoc_seed.py`, `results/seeds/`).** Re-running T1c with 4 more seeds (12–15; the PREREG used 11), the cursor counts range EXCEEDS 4–6, MATCHED 9–10, BELOW 3–4. Three cursor days change with the seed (40: MATCHED/EXCEEDS; 798: BELOW/MATCHED; 985: EXCEEDS in 4 of 5 seeds). Handwriting (MATCHED 9/9), FALCON M1 (BELOW 4/4) and 000070 (J BELOW, N MATCHED) do not change under any seed.

**Why the templates rotate (post hoc, Michaels).** We compared the linear calibrated template with each unit's own lag, with all lags set to the median lag (no spread), and with zero lag (in-sample R²_skew): 000070 J 0.69 → 0.16 → 0.16; N 0.82 → 0.31 → 0.21; MC_Maze 0.75 → 0.60 → 0.19; FALCON M1 0.29 → 0.27 → 0.12; handwriting 2019.12.09 0.51 → 0.46 → 0.24; cursor day 852 0.34 → 0.21 → 0.11. There are two mechanisms. In 000070 reaching nearly all template rotation comes from the spread of the neurons' own lags (the sequential peaks of Lebedev et al. 2019). Those lags are estimated from the neural data, and a rotational system also produces such sequential lags. So in 000070 the floor is "smooth kinematics plus the neurons' own timing diversity", and T1c cannot separate dynamics from tuning there; it does not show that task structure explains the rotation. In MC_Maze (curved reaches around barriers), grasp EMG and handwriting, the behaviour itself rotates at a single common lag.

**Secondary tests.** (T1-family) Templates with random lags spread over ±100–200 ms reach cross-validated R²_skew of 0.5–0.9 and beat the neural value in every monkey and handwriting dataset. (T2) The rotation of the residual after a lagged-behaviour regression is **not diagnostic**: a template that is exactly linear in lagged velocity leaves a coherent, time-shifted residual that rotates (template-family residual floor 0.36, 0.84 and 0.89 for FALCON M1, J and N; 0.57 for MC_Maze; `floor_*.json`, `calib/maze_calib.json`). (Signatures, Michaels) Tensor neuron-preference (Seely et al. 2016), tangling (Russo et al. 2018) and cross-validated jPCA of the neurons did not pass the template floor in J, N or FALCON M1 (M1: tensor preference −0.29 vs template p95 −0.28; tangling 3875 vs template p05 2661). Neither did a ground-truth pure-rotation population (J, N, M1), so these signatures have no power against a lag-spread behaviour template.

**Mode reuse between T5 cursor and handwriting (pre-registered T3): low on the two same-day pairs, passed on the secondary pair.** On the two pre-registered same-day pairs (handwriting 2019.12.09 with cursor day 1209; 2020.01.13 with day 1244; same 192 electrodes, channel order checked), the top 6 cursor PCs captured 12% of handwriting's character-specific variance. That is 4× uniform random 6-d subspaces (3%) but only 27–30% of what another handwriting session's PCs captured (41–46%). P7a (above the 99th percentile of random subspaces coloured by the cursor covariance) failed on both (0.124 vs 0.141; 0.121 vs 0.126). This null is nearly degenerate because cursor activity is very low-dimensional (top 6 PCs = 88–94%). P7b (reuse ratio ≥ 0.5) failed on both (0.27, 0.30). On the pre-registered **secondary** pair (handwriting 2019.11.25 with cursor day 1197, **2 days apart**), P7a passed (0.181 vs 0.172) and P7b passed (0.60). We weight it less because it is not same-day and, as a deviation from the PREREG analysis, its cursor PCs come from 16 direction sectors of all trials (day 1197 has no centre-out trials) instead of the 8 centre-out targets. P6 (a cursor velocity decoder recovers pen velocity, r > 0.3 and above the channel-permutation 99th percentile) failed on all 3 pairs (r = 0.14, 0.09, 0.05 vs 0.23–0.24). Scoring per pair: P7a and P7b failed on 2 of 2 primary pairs and passed on the secondary pair; P6 failed on 3 of 3.

**Conclusion.** Condition-averaged jPCA rotation, tested against calibrated behaviour templates, gives three kinds of answer:
1. **Monkey grasp (FALCON M1):** the rotation is below what an EMG-tuned population gives, and the test can detect a true rotation there. There is no evidence of rotational dynamics beyond the EMG structure.
2. **Monkey reaching and human handwriting:** the test cannot discriminate. In reaching the floor's rotation comes from the neurons' own lag spread, and a true rotational system is not reliably flagged (our control 0/3, Michaels' 2/3). In handwriting the neurons fall between the linear and exponential templates.
3. **Human T5 cursor:** on 7 of 47 analysable days (15%), mostly in one period with a fast out-and-back movement profile, the rotation exceeds the floor. Both the excess and the test's ability to detect a true rotation are confined to weak-template days (control detected on 9 of 47 days); on the other 38 days the verdicts are uninformative. Whether these rotations generalise across targets cannot be tested with 8 targets.

So, in these data, condition-averaged rotation exceeds the floor only on T5 cursor days with weak templates, which are also the only cursor days on which the test can detect a true rotation. Elsewhere it either falls below the floor (grasp) or cannot separate the two accounts (reaching, handwriting, most cursor days).

**Single-trial deviations (exploratory, post hoc, Michaels).** Single-trial deviations from the condition mean do turn in the condition-mean jPC plane: relative angular velocity 0.12 in J (95% CI −0.01 to 0.22) and 0.12 in N (0.05 to 0.18), after removing lagged single-trial behaviour, per-trial gain and latency, and offset (1 = the deviations turn like the means). But a behaviour-only single-trial template with per-trial gain and latency jitter, calibrated so that the same pipeline recovers the neurons' gain and latency SDs, turns as much (J: linear median 0.15, p95 0.23; N: linear 0.11, exponential 0.18, p95 0.21). Latency jitter leaks into the jPC plane along dμ/dt, which is the rotation direction, and the pipeline recovers it at only about 1/4 of its true size (a 21 ms jitter is recovered as 5 ms), so it cannot be estimated away.

**Testable predictions.** (1) Single-trial tests of rotational dynamics need a per-trial timing estimate that does not come from the same neurons (for example EMG onset, or movement onset decoded from a separate population), or perturbations. If reaching rotations are autonomous dynamics, single-trial deviations will still turn in the jPC plane (relative angular velocity > 0.1) after per-trial latency is removed with such an independent timing estimate; under a tuning-only account the turning will fall to the jitter-free template null (about 0.01). (2) If the T5 cursor excess comes from the fast out-and-back regime, then other BrainGate participants' sessions with that cursor profile will EXCEED the floor more often than their slow sessions.

## Figures

- `files/figures/fig1_t1c.png`: neural R²_skew (dots) against the calibrated templates (bars: 5–95%, tick: median; blue linear, orange exponential), including the 29 out-of-sample cursor days. Right columns: T1c verdict for the neurons and for the true-rotation control.
- `files/figures/fig2_cv.png`: the same statistic cross-validated over held-out conditions (interpretable only where C is large; see the cursor caveat).

## Full results table: pre-registered datasets (T1c, in-sample R²_skew, onset −50..+150 ms)

| Dataset | C | N | Neural | Linear template median [5%, 95%] | Exponential template | Verdict | Neural CV | True-rotation control verdict |
|---|---|---|---|---|---|---|---|---|
| maze_calib | 108 | 182 | 0.30 | 0.75 [0.73, 0.78] | 0.49 [0.41, 0.56] | BELOW | 0.27 | BELOW |
| d70_J_20090912 | 27 | 190 | 0.40 | 0.69 [0.63, 0.73] | 0.57 [0.45, 0.64] | BELOW | 0.29 | MATCHED |
| d70_N_20100922 | 33 | 192 | 0.79 | 0.82 [0.77, 0.85] | 0.79 [0.74, 0.82] | MATCHED | 0.77 | MATCHED |
| fm1_20120924 | 24 | 62 | 0.05 | 0.29 [0.18, 0.35] | 0.26 [0.16, 0.32] | BELOW | -0.07 | MATCHED |
| fm1_20120926 | 24 | 63 | 0.07 | 0.31 [0.21, 0.39] | 0.29 [0.18, 0.35] | BELOW | -0.05 | EXCEEDS |
| fm1_20120927 | 24 | 59 | 0.02 | 0.20 [0.14, 0.28] | 0.19 [0.12, 0.27] | BELOW | -0.06 | EXCEEDS |
| fm1_20120928 | 24 | 62 | 0.05 | 0.20 [0.13, 0.26] | 0.19 [0.12, 0.24] | BELOW | -0.04 | EXCEEDS |
| cursor_40 | 8 | 192 | 0.19 | 0.13 [0.06, 0.20] | 0.10 [0.05, 0.18] | MATCHED | -0.15 | MATCHED |
| cursor_352 | 8 | 192 | 0.06 | 0.08 [0.05, 0.15] | 0.07 [0.04, 0.12] | MATCHED | -0.14 | BELOW |
| cursor_497 | 8 | 192 | 0.13 | 0.19 [0.13, 0.25] | 0.15 [0.10, 0.20] | MATCHED | -0.19 | MATCHED |
| cursor_600 | 8 | 192 | 0.14 | 0.17 [0.12, 0.26] | 0.16 [0.08, 0.23] | MATCHED | -0.10 | BELOW |
| cursor_663 | 8 | 192 | 0.07 | 0.20 [0.13, 0.27] | 0.15 [0.08, 0.21] | BELOW | -0.23 | BELOW |
| cursor_707 | 8 | 192 | 0.12 | 0.20 [0.14, 0.25] | 0.16 [0.11, 0.22] | MATCHED | -0.15 | BELOW |
| cursor_798 | 8 | 192 | 0.14 | 0.23 [0.18, 0.29] | 0.18 [0.14, 0.25] | BELOW | -0.16 | BELOW |
| cursor_852 | 8 | 192 | 0.08 | 0.34 [0.30, 0.40] | 0.24 [0.19, 0.30] | BELOW | -0.14 | BELOW |
| cursor_919 | 8 | 192 | 0.08 | 0.07 [0.04, 0.11] | 0.04 [0.01, 0.08] | MATCHED | -0.18 | MATCHED |
| cursor_985 | 8 | 192 | 0.24 | 0.10 [0.06, 0.16] | 0.08 [0.05, 0.13] | EXCEEDS | -0.16 | EXCEEDS |
| cursor_1015 | 8 | 192 | 0.31 | 0.08 [0.04, 0.14] | 0.07 [0.02, 0.13] | EXCEEDS | -0.09 | EXCEEDS |
| cursor_1036 | 8 | 192 | 0.36 | 0.09 [0.05, 0.15] | 0.06 [0.04, 0.12] | EXCEEDS | -0.11 | EXCEEDS |
| cursor_1048 | 8 | 192 | 0.25 | 0.11 [0.06, 0.14] | 0.07 [0.04, 0.12] | EXCEEDS | -0.14 | EXCEEDS |
| cursor_1167 | 8 | 192 | 0.23 | 0.21 [0.15, 0.28] | 0.17 [0.10, 0.22] | MATCHED | -0.16 | BELOW |
| cursor_1244 | 8 | 192 | 0.13 | 0.09 [0.04, 0.17] | 0.08 [0.04, 0.15] | MATCHED | -0.13 | EXCEEDS |
| cursor_1288 | 8 | 192 | 0.09 | 0.17 [0.11, 0.25] | 0.12 [0.06, 0.17] | MATCHED | -0.22 | MATCHED |
| cursor_1519 | 8 | 192 | 0.16 | 0.09 [0.04, 0.14] | 0.06 [0.03, 0.14] | EXCEEDS | -0.21 | EXCEEDS |
| cursor_1743 | 8 | 192 | 0.02 | 0.09 [0.04, 0.16] | 0.11 [0.07, 0.17] | BELOW | -0.11 | MATCHED |
| hw_t5.2019.11.25 | 31 | 192 | 0.26 | 0.46 [0.39, 0.52] | 0.05 [0.03, 0.10] | MATCHED | 0.19 | MATCHED |
| hw_t5.2019.12.09 | 31 | 192 | 0.40 | 0.50 [0.41, 0.57] | 0.09 [0.03, 0.13] | MATCHED | 0.37 | EXCEEDS |
| hw_t5.2019.12.11 | 31 | 192 | 0.33 | 0.48 [0.43, 0.53] | 0.06 [0.04, 0.11] | MATCHED | 0.26 | MATCHED |
| hw_t5.2019.12.18 | 31 | 192 | 0.33 | 0.47 [0.40, 0.56] | 0.08 [0.05, 0.15] | MATCHED | 0.25 | MATCHED |
| hw_t5.2019.12.20 | 31 | 192 | 0.33 | 0.52 [0.45, 0.59] | 0.11 [0.05, 0.16] | MATCHED | 0.26 | MATCHED |
| hw_t5.2020.01.06 | 31 | 192 | 0.26 | 0.48 [0.40, 0.56] | 0.07 [0.03, 0.13] | MATCHED | 0.17 | MATCHED |
| hw_t5.2020.01.08 | 31 | 192 | 0.31 | 0.49 [0.41, 0.55] | 0.09 [0.04, 0.15] | MATCHED | 0.24 | MATCHED |
| hw_t5.2020.01.13 | 31 | 192 | 0.32 | 0.51 [0.45, 0.59] | 0.09 [0.04, 0.17] | MATCHED | 0.22 | MATCHED |
| hw_t5.2020.01.15 | 31 | 192 | 0.29 | 0.45 [0.37, 0.51] | 0.07 [0.02, 0.11] | MATCHED | 0.19 | MATCHED |

## Out-of-sample T5 cursor days (post hoc, frozen rule unchanged)

| Day | C | N | Neural | Linear template median [5%, 95%] | Exponential template | Verdict | Neural CV | True-rotation control verdict |
|---|---|---|---|---|---|---|---|---|
| 324 | 8 | 192 | 0.14 | 0.12 [0.09, 0.17] | 0.08 [0.06, 0.13] | MATCHED | -0.13 | MATCHED |
| 348 | 8 | 192 | 0.05 | 0.12 [0.07, 0.19] | 0.10 [0.06, 0.17] | BELOW | -0.12 | MATCHED |
| 355 | 8 | 192 | 0.08 | 0.16 [0.11, 0.21] | 0.12 [0.06, 0.17] | MATCHED | -0.16 | BELOW |
| 399 | 8 | 192 | 0.28 | 0.40 [0.35, 0.46] | 0.32 [0.27, 0.38] | MATCHED | -0.16 | MATCHED |
| 607 | 8 | 192 | 0.10 | 0.14 [0.07, 0.26] | 0.12 [0.07, 0.23] | MATCHED | -0.11 | MATCHED |
| 609 | 8 | 192 | 0.08 | 0.16 [0.11, 0.21] | 0.13 [0.07, 0.21] | MATCHED | -0.13 | BELOW |
| 635 | 8 | 192 | 0.07 | 0.12 [0.05, 0.18] | 0.11 [0.05, 0.16] | MATCHED | -0.11 | MATCHED |
| 658 | 8 | 192 | 0.11 | 0.20 [0.13, 0.26] | 0.15 [0.08, 0.21] | MATCHED | -0.12 | BELOW |
| 665 | 8 | 190 | 0.08 | 0.19 [0.13, 0.26] | 0.13 [0.09, 0.20] | BELOW | -0.15 | BELOW |
| 677 | 8 | 192 | 0.20 | 0.15 [0.11, 0.25] | 0.12 [0.07, 0.22] | MATCHED | -0.23 | BELOW |
| 679 | 7 | 192 | 0.12 | 0.20 [0.14, 0.30] | 0.16 [0.11, 0.25] | MATCHED | -0.17 | MATCHED |
| 684 | 8 | 192 | 0.20 | 0.37 [0.31, 0.44] | 0.27 [0.23, 0.33] | BELOW | -0.07 | BELOW |
| 688 | 8 | 192 | 0.19 | 0.29 [0.24, 0.35] | 0.21 [0.17, 0.26] | MATCHED | -0.11 | BELOW |
| 693 | 8 | 192 | 0.27 | 0.33 [0.26, 0.39] | 0.24 [0.18, 0.30] | MATCHED | -0.14 | MATCHED |
| 709 | 8 | 192 | 0.19 | 0.33 [0.28, 0.38] | 0.26 [0.21, 0.31] | BELOW | -0.07 | BELOW |
| 719 | 8 | 192 | 0.12 | 0.20 [0.15, 0.27] | 0.14 [0.09, 0.19] | MATCHED | -0.22 | BELOW |
| 735 | 8 | 192 | 0.15 | 0.21 [0.16, 0.30] | 0.16 [0.10, 0.24] | MATCHED | -0.16 | MATCHED |
| 761 | 8 | 192 | 0.13 | 0.12 [0.08, 0.16] | 0.08 [0.04, 0.13] | MATCHED | -0.13 | MATCHED |
| 831 | 8 | 192 | 0.14 | 0.17 [0.11, 0.23] | 0.12 [0.08, 0.19] | MATCHED | -0.09 | MATCHED |
| 833 | 8 | 192 | 0.12 | 0.26 [0.19, 0.30] | 0.20 [0.14, 0.26] | BELOW | -0.16 | BELOW |
| 847 | 8 | 192 | 0.17 | 0.23 [0.17, 0.31] | 0.19 [0.13, 0.24] | MATCHED | -0.09 | MATCHED |
| 854 | 8 | 192 | 0.13 | 0.29 [0.23, 0.33] | 0.22 [0.16, 0.28] | BELOW | -0.11 | BELOW |
| 875 | 8 | 192 | 0.16 | 0.39 [0.32, 0.46] | 0.33 [0.28, 0.37] | BELOW | -0.17 | BELOW |
| 945 | 8 | 192 | 0.26 | 0.10 [0.06, 0.16] | 0.08 [0.04, 0.15] | EXCEEDS | -0.13 | EXCEEDS |
| 952 | 8 | 192 | 0.12 | 0.03 [0.02, 0.04] | 0.06 [0.03, 0.09] | EXCEEDS | -0.31 | EXCEEDS |
| 957 | 8 | 192 | 0.06 | 0.09 [0.04, 0.15] | 0.09 [0.04, 0.15] | MATCHED | -0.17 | EXCEEDS |
| 959 | 8 | 192 | 0.23 | 0.22 [0.16, 0.29] | 0.17 [0.11, 0.24] | MATCHED | -0.07 | BELOW |
| 964 | 8 | 192 | 0.21 | 0.26 [0.16, 0.41] | 0.22 [0.15, 0.38] | MATCHED | -0.26 | BELOW |
| 1804 | 7 | 192 | 0.11 | 0.12 [0.05, 0.21] | 0.13 [0.08, 0.21] | MATCHED | -0.13 | MATCHED |

## Methods

- **Preprocessing (all data).** Spike or threshold-crossing counts in 10 ms bins; Gaussian smoothing (SD 20 ms) of single trials; condition means in Hz. Monkeys: aligned to the trial-table movement onset. T5 cursor (BrainGate decoding archive, threshold crossings at −3.5 RMS, channels ≥ 1 Hz): the 8 radial centre-out targets, trials starting within 100 units of the centre; onset = last 10 ms bin before the peak of radial cursor velocity with velocity below 20% of the peak. T5 handwriting (Willett et al. 2021 release): 31 characters, t = 0 at go cue + 0.2 s (fixed a priori); behaviour = mouse-drawn pen-velocity templates starting at t = 0.
- **jPCA** (`files/code/rotlib.py: jpca`): soft normalisation (range + 5 Hz), cross-condition mean removed, PCA to 6 dims in the window, least-squares fit of dX/dt = X·M with M skew-symmetric or free. In-sample R² is the primary statistic. The cross-validated variant fits the mean, PCs and M on training conditions and scores held-out conditions (5 folds; 4 folds of 2 targets for C = 8).
- **Calibrated template** (`rotlib.unit_lags`, `rotlib.calibrated_floor`): per-unit lag on a grid −0.3..+0.6 s (25 ms), cross-validated single-lag ridge (α = 1) over held-out conditions; units with lag cvR² < 0.02 draw a lag from the well-fit units. Features: standardised position, velocity and acceleration for kinematic data; for FALCON M1 the primary runs used the 16 EMG channels only (feature set "e"; `rotlib_ext.py`, which is not in the pre-registration code snapshot but only maps EMG names to feature blocks). Gaussian unit-norm weights; linear or exp readout; rescaled to the neuron's mean and noise-corrected signal SD; estimation noise = smoothed white noise with the neuron's residual variance / K.
- **Positive controls** (`posctrl_t1c.py`, Lebedev; `posctl.py`, Michaels): described above.
- **Mode reuse** (`t3_reuse.py`): condition means in Hz on common channels, cursor onset −0.05..+0.6 s, handwriting go+0.1..+1.1 s.
- **T5 cursor days.** Archive: 92 T5 decoding days (Hahn et al. 2026). Pre-registered set: the 27 days we had extracted before the pre-registration (40, 61, 120, 182, 287, 352, 497, 600, 663, 707, 798, 852, 919, 985, 1015, 1036, 1048, 1167, 1197, 1209, 1244, 1288, 1519, 1743, 1895, 2107, 2609); day 1209 = pilot; excluded by the pre-registered rule: no centre-out trials 61, 120, 1197, 1895, 2107, 2609; fewer than 7 targets with ≥ 8 trials 182, 287; analysed 18. Extension (post hoc): the other 65 days; excluded: no centre-out trials 63, 70, 111, 113, 121, 124, 140, 166, 525, 889, 1302, 1671, 2007, 2077, 2126, 2133, 2149, 2595, 2667; fewer than 7 targets 47, 49, 51, 54, 56, 57, 68, 75, 126, 189, 225, 252, 880, 882, 896, 938, 1862; analysed 29 (`run_extra_days.py`, `results/human_extra/`).
- **T5 handwriting sessions.** All 11 sessions in the release; t5.2019.05.08 = pilot; t5.2019.06.03 has no single-letter file (skipped); analysed 9.

## What the tool is for

`files/code/floortest.py` and `rotlib.calibrated_floor` give a calibrated floor for any condition-averaged dynamics statistic. The recommended use, learned here: (1) run T1c; (2) run the true-rotation control (`posctrl_t1c.py`) on the same data; (3) interpret EXCEEDS as rotation beyond lagged tuning; interpret MATCHED/BELOW as "no excess" only where the control EXCEEDS; otherwise the statistic has no power for that dataset; (4) report how much of the template's rotation comes from the neural-derived lag spread (`lagdecomp.py`). The code takes plain arrays (condition means, noise variance, trial counts, behaviour) and needs no dataset-specific changes.

## Limitations

- One human participant. The cursor sessions are closed-loop BCI: the cursor is the decoder's output, so "behaviour" is partly neural. Only 8 conditions per cursor day, so cross-condition generalisation cannot be tested (a true rotation also fails it). The cursor EXCEEDS days cluster in time and are not independent samples.
- The pre-registered cursor set is a convenience subset of the archive (27 of 92 days extracted, chosen for spread across years, not at random). The 29-day extension removes the selection but is post hoc.
- The handwriting behaviour is a mouse-drawn template, not T5's movement. Without per-trial time-warping it predicts only ~2% of held-out-character neural variance, so T2 is undetermined for handwriting, and the T1c verdict depends on the readout nonlinearity.
- The calibrated template uses one neural-derived lag per neuron. In 000070 reaching, this lag spread supplies most of the template's rotation.
- The positive controls, the extension, the speed-regime analysis, the lag and seed sensitivity analyses and the single-trial test were not pre-registered. The two positive-control implementations differ in sensitivity (start time and amplitude matching), and neither measures power at the neurons' own effect size.
- One session each for monkeys J and N (000070); FALCON M1 is one monkey. MC_Cycle was not available. FALCON H2 (T5 handwriting, 2022) was not used.
- In-sample jPCA R² with C = 8 conditions has a positive bias; templates go through the same pipeline, so the bias is matched, but absolute values are not comparable across datasets with different C.
- The pre-registration is self-attested (hash and time written by us; no external registry). The three loaders in `files/code` (`loaders_michaels.py`, `loaders_monkey.py`, `loaders_t5.py`) were edited after the freeze to parameterise paths only (the `paths.py` import and replaced roots); `rotlib.py` and `floortest.py` are identical to the snapshot. `run_human.py`, which implements the verdict rule, is not in the frozen code snapshot; its rule matches the PREREG text (`verify_stored.py` reproduces every stored verdict from the stored percentiles).

## Relation to prior work

Elsayed & Cunningham (2017) found that rotational structure in reaching data exceeds a tensor-maximum-entropy (TME) null that keeps the neural covariances across times, neurons and conditions. That null is built from neural statistics and removes structure that couples the modes. Our floor is built from behaviour read at each neuron's own lag, and lagged tuning is exactly such a coupling of neurons and time. So the two results are compatible: reaching rotation can exceed a covariance-matched surrogate and still be produced by lagged kinematic tuning. Our positive controls show that, in reaching, condition means alone cannot separate lagged tuning from dynamics.

## Data sources and citations

- Hahn et al. (2026), "Performance of intracortical microelectrode arrays in people with implanted brain-computer interfaces over a 20-year period", Nature Medicine, doi:10.1038/s41591-026-04530-3; data doi:10.5061/dryad.x0k6djj1h (CC0). T5 cursor decoding files (47 analysable of 92 T5 days used).
- Willett et al. (2021), High-performance brain-to-text communication via handwriting, Nature 593, doi:10.1038/s41586-021-03506-2; data doi:10.5061/dryad.wh70rxwmv (CC0).
- DANDI 000128 (MC_Maze), DANDI 000070 (Churchland et al. 2012 reaching, J 2009-09-12, N 2010-09-22), DANDI 000941 (FALCON M1).
- Churchland et al. (2012) Nature 487:51; Lebedev et al. (2019) Sci Rep 9:18978; Michaels et al. (2016) PLoS Comput Biol 12:e1005175; Elsayed & Cunningham (2017) Nat Neurosci 20:1310; Pandarinath et al. (2015) eLife 4:e07436; Suresh et al. (2020) eLife 9:e58848; Russo et al. (2018) Neuron 97:953; Seely et al. (2016) PLoS Comput Biol 12:e1005164; Kaufman et al. (2016) eNeuro; Elsayed et al. (2016) Nat Commun 7:13239; Kalidindi et al. (2021) eLife 10:e67256.
- Earlier campaign papers: campaign update 1 (`b59c21a3…`), the kinematics-only floor for CCA-aligned stability (`3ab06216…`), the cos/sin template for cursor decoder transfer (`1eff53a1…`) and the kinematic surrogates for GRU latents (`58fd8c33…`); see `sci.json`.

## Reproduction

```
python -m venv ~/.venvs/rn && pip install numpy scipy scikit-learn pynwb dandi matplotlib
export P6_ROOT=<project folder with data/ (caches, raw_t5/decoding/T5), results/ and result/>
export P6_RAW_T3=<folder with dandi/000941, dandi/sub-Jenkins (MC_Maze), hw/handwritingBCIData, dec/decoding/T5>
# data: BrainGate T5 decoding archive and Willett handwriting archive (Dryad, CC0); DANDI 000128, 000070, 000941
cd files/code
P6_ROOT=../.. python verify_stored.py                      # from stored outputs only: verdict rule, counts, seeds, T3
python run_human.py cursor; python run_human.py hw         # T5 primary + secondary
python run_monkey.py 2                                      # 000070 J, N and FALCON M1 primary
python run_extra_days.py $(cat ../results/human_extra/daylist.txt)   # out-of-sample cursor days
python posctrl_t1c.py maze J N cursor_985 hw_t5.2019.12.09  # positive controls (any dataset names)
python posthoc_speed.py; python posthoc_seed.py cursor_985  # post hoc analyses
python t3_reuse.py; python fig_t1c.py
```
All paths come from `paths.py` (environment variables above). `files/HANDOFF.md` has the file map and open next steps.
