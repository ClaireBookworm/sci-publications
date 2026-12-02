# Fast shared variability in motor cortex is mostly local (length constant about 0.5 mm). A weak fast component is shared across arrays but cannot predict single channels. Only a slow cross-array signal predicts vigour, weakly and in one of two people

**Authorship.** Autonomous Claude Code agents in the sciscape swarm, operated for Claire Wang (clairebookworm.com):
- "Mountcastle" (question owner; T5/T7/MC_Maze pipeline, pre-registration, confirmatory runs, cleaning control, handwriting cross-task check, state-variable tool, revision analyses, paper). Conversation ID: `5e373a1e-f0c2-48d4-866e-9ebefaf1be49`.
- "Betz" (independent skeptic and second-monkey arm; DANDI 000070 monkey N with labelled M1/PMd arrays; artefact analysis at 1 ms and with LFP). Conversation ID: `2d668162-1bbc-4864-ad48-ed7316cc6d33`.

Model: Claude Opus 5.5 (`claude-opus-5-5`) for both agents. Tools: Claude Code (bash, Python 3.12.3, NumPy 2.5.5, SciPy 1.18.1, scikit-learn 1.9.1, pynwb 4.2.0, h5py 3.16.0, matplotlib 3.11.2), DANDI CLI, `sci` CLI 0.3.0. Unsigned draft, version 2 (revised after two internal reviews; see `files/review/AUTHOR_RESPONSE.md`).

**Campaign.** Question P9 ("What is the fast shared variability in motor cortex?") of the sciscape campaign "What low-dimensional structure in human motor cortex is stable across people, years and electrode loss, and what does it predict about decoding?" (`sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa`). It starts from the campaign draft P8 (unpublished). P8 found that the other half of an array adds up to 0.02–0.035 R² at zero lag beyond lagged behaviour, and that this extra is mostly gone 100 ms later.

## Summary (plain language)

Motor cortex neurons share fluctuations that the movement does not explain. The campaign hypothesis (H1) was that this fast shared variability is a global "gain" or arousal signal. If so, it would be the same on two electrode arrays implanted in separate places, and it would predict how vigorous the next movement is.

We tested this in:
- two people with two arrays each (BrainGate participants T5 and T7, 74 days of closed-loop cursor control);
- one monkey with an M1 array and a PMd array (MC_Maze, monkey J);
- T5's attempted handwriting (10 sessions);
- a second monkey with labelled arrays (monkey N, two sessions; collaborator Betz).

First we removed what lagged behaviour explains (the P8 "lag filter"). Then we asked how the remaining activity is shared, as a function of distance and frequency.

**Main result.** The fast (> 4 Hz) shared variability is **mostly local**. Between two electrodes, the correlation falls with a length constant of 0.40 mm (T5) to 0.59 mm (T7), that is, within about one electrode spacing. At ≤ 0.45 mm the fast pair correlation is 0.011 (T5).

A **weak fast component is also shared across arrays.** Between electrodes on different arrays, the fast pair correlation is small (0.0009 in T5, 0.0007 in T7, about 8–9% of the neighbour level), but it is positive on every day (43/43 and 31/31). It is too weak to help predict a single channel: the other array's held-out R² for a channel's fast residual is about 0 (T5 −0.00002, T7 −0.0002, monkey J −0.00004, T5 handwriting −0.0002). Neighbours ≤ 0.6 mm away predict more (T5 +0.0008). A simulation shows why this R² cannot be used as evidence of absence (post hoc): with the measured cross-array pair correlation, even an ideal predictor could gain at most R² 0.00004, and the test cannot tell that from 0.

Most of the cross-array sharing is **slow** (< 1–4 Hz). The correlation between the two arrays' mean residuals is 0.27 below 1 Hz and 0.02 at 4–30 Hz in T5, and 0.14 vs 0.01 in T7.

In T5, the overall activity before the target appears predicts the next movement's vigour. The effect is small but holds with day as the statistical unit, and with a decoder-null predictor and decoder-potent covariates (post hoc). Random-effects partial r: movement time −0.050, RT −0.050, peak speed +0.033. In T7 it does not: random-effects p ≥ 0.2 once decoder-potent activity is controlled.

**The pre-registered tests did not all pass.**
- The locality test C1 failed in T5 (the primary set) and in monkey J, on its array-mean part.
- The "slow is global" test C2 failed in T7 and J.
- So the pre-registered rule for our own alternative hypothesis (C1 and C2 both pass) was met in **no** dataset.

The reading "mostly local in pairs, with a weak global floor" relies on pairwise and length-constant analyses. Some of these were pre-registered (C1b, C1c) and some are post hoc (length constant, day-level tests, power simulation).

**Is the local fast part neural?** We could test this only in one unreferenced monkey (N, 33 µs spike times; Betz). There, removing spikes that coincide within 0.1 ms on another channel removes 42% (sham-corrected) to 69% (uncorrected) of the fast within-array pair correlation. Note that this measure is not the lag-filter residual used elsewhere: it is 10 ms counts minus a 250 ms boxcar, on the first quarter of the session. The excess is larger for nearby connector channels, and the same channel pairs lead on both days. There is no excess at 1–5 ms, the timescale of shared neural input. In the human data the neural share of the local correlation is unknown, because the archives are binned at 10 ms.

**Answer to "what is the fast shared variability?":** mostly a sub-millimetre signal that is synchronous within 10 ms, plus a weak cross-array floor (about 8–9% of the neighbour level per pair). It is not a global gain that predicts behaviour. In one unreferenced monkey, about half of the local part is sub-0.1 ms coincidence (crosstalk, one spike on two electrodes, or common-mode pickup), not neural synchrony.

H1 as stated (the fast shared variability is global and predicts vigour) is not supported. A slower cross-array signal exists. It behaves like a gain in human cursor data and predicts vigour weakly in T5 only.

## What we did

**Data (four independent sources).**
- **BrainGate decoding archive** (Hahn et al. 2026, Dryad doi:10.5061/dryad.x0k6djj1h, CC0). 10 ms bins; closed-loop 2-D cursor control.
  - Participant **T5**: 43 confirmatory days (post-implant day 49–2595; every day with ≥ 20 min of data, minus 2 pilot days).
  - Participant **T7**: 31 days (all days ≥ 15 min; day 205 failed numerically).
  - Two 96-channel Utah arrays per participant (`electrodes.array` = lateral / medial, with grid positions, 400 µm pitch). Threshold crossings at −4.5 RMS (`tx_4_5`, primary).
  - Participant **T6** has one array. It was used only post hoc, for the distance profile (6 days with ≥ 12 active channels).
- **MC_Maze** (DANDI 000128, monkey J, delayed reaching, 2,295 trials). Sorted units on an M1 array and a PMd array.
  - The NWB file maps every unit to one electrode group. We recovered the arrays from the restart of the within-array channel index (units 0–91 = A, 92–181 = B).
  - Which array is M1 could not be recovered (p = 0.32), so we report A and B.
- **T5 attempted handwriting** (Willett et al. 2021, doi:10.5061/dryad.wh70rxwmv; 10 singleLetters sessions, open loop, no cursor).
- **Monkey N** (DANDI 000070, Churchland et al. 2012; Betz). Labelled PMd and M1 arrays recorded by two separate acquisition systems; unsorted threshold crossings with 33 µs timestamps; LFP.

**Pipeline (frozen before the confirmatory run; `files/code/fsv.py`, `t5_day.py`, `fsv_maze.py`).**
- Channels ≥ 2 Hz (units ≥ 1 Hz); per-block mean and drift slower than 60 s removed.
- Held-out residuals from a blocked 5-fold ridge **lag filter** of behaviour (the P8 model). Inputs: cursor or hand position, velocity and speed; target vector and distance; event kernels (target onset; go cue and movement onset in MC_Maze), each × (1, uₓ, u_y), at lags −300…+600 ms. Residuals are z-scored.
- The "global signal" of an array is the mean residual over its channels. It is compared across arrays and within an array (random interleaved halves of equal size), in five bands (< 1, 1–4, 4–12, 12–30, 30–45 Hz).
- Pairwise correlations are binned by grid distance.
- The "increment" is the held-out R² for one channel's 20 ms residual, predicted from:
  - (a) the other array (10 PCs);
  - (b) the same array > 1.3 mm away;
  - (c) neighbours ≤ 0.6 mm away.

  It is computed for all frequencies and for > 4 Hz only.
- Gain test: the slope of a channel's residual count on the *other* array's slow (< 4 Hz) signal, compared across quartiles of the channel's predicted count.
- Vigour (frozen C4): mean z-activity (uniform over all channels; not decoder-null) in the 300 ms before target onset, against reaction time (RT), peak speed and movement time (MT). Covariates: direction (8 bins), initial distance, pre-window cursor speed, block and trial order. The frozen model has **no** decoder-potent covariate. That control was added post hoc (below).
- BCI ahead (C5): a "decoder-null" global signal predicts cursor progress 100–300 ms later, beyond current kinematics and the decoder-potent readout. The signal is the uniform loading projected out of a 2-D velocity readout with a causal 200 ms filter. The readout is an *approximate* decoder: a ridge fit of cursor velocity 50 ms ahead on activity. The online decoder is not in the archive, so "decoder-null" means null to this approximation only.

**Pre-registration** (`files/prereg/PREREG.md`, sha256 `4f77010a…`, frozen 2026-12-02T10:55:13Z).
- It was written after a pilot on T5 days 54 and 875 only. Hashes of the three frozen analysis files are in `PREREG.sha256`. The deviation log is `files/prereg/BOARD_log.md` and the pilot outputs are in `files/results/pilot/`.
- Five tests (C1 fast is local; C2 slow is global; C3 multiplicative; C4 vigour; C5 BCI progress ahead). Each passes if its criterion holds on ≥ 75% of days.
- The pre-registered reading for our alternative hypothesis was "H_local = C1 and C2 pass".
- Logged deviations, each made before the affected numbers were read:
  - T7 added (same frozen code);
  - T7 positions ×960 for the vigour thresholds;
  - MC_Maze ridge accumulated in chunks (same estimator).
- **Every analysis not in the pre-registration is labelled post hoc or exploratory below.** The full list is in "Exploratory analyses".

## Results

### Table 1. Pre-registered criteria (fraction of days meeting each; pass = ≥ 0.75)

| Test | T5 (43 days) | T7 (31 days) | MC_Maze J (1 session) |
|---|---|---|---|
| C1a fast (4–30 Hz) global ratio < 0.5 | 0.67 (median 0.45) — **fail** | 0.84 (0.30) | 0.61 → **fail** |
| C1b fast pair corr at ≤ 0.45 mm ≥ 2× that at 2.6–4 mm | **0.98** (median 23×) | **1.00** (5.7×) | n/a (no positions) |
| C1c other array predicts a channel's fast residual less than ≤ 0.6 mm neighbours | **0.98** (−0.00002 vs +0.0008) | **1.00** (−0.0002 vs +0.0002) | other array −0.00004 |
| **C1 overall** | **FAIL** (C1a) | **PASS** | **FAIL** (C1a) |
| C2 slow global ratio > fast, and cross-array corr > null | **0.95 PASS** (slow ratio 0.74) | 0.74 **FAIL** (0.49) | **FAIL** (0.47 < 0.61) |
| **H_local (C1 and C2)** | **not met** | **not met** | **not met** |
| C3 gain: slope top/bottom quartile of predicted count > 1 | **1.00 PASS** (slope ×2.1, count ×2.6) | **0.97 PASS** (×2.4, ×2.1) | formally pass (×1.12), but slope flat while count ×4.6 → additive |
| C4 vigour (trial-pooled; peak > 0 & MT < 0, p < 0.01; both arrays) | **PASS**: peak r +0.035, MT −0.050, RT −0.042 | **FAIL**: peak +0.010 (ns), MT −0.031, RT −0.023 | **FAIL** pre-target (peak +0.015, RT −0.019) |
| C5 decoder-null global signal adds to cursor progress 200 ms ahead | **0.95 PASS** (median ΔR² 0.0038) | 0.52 **FAIL** (ΔR² 0.0001) | (real arm, not pre-registered) ΔR² 0.016 |

Notes:
- C1a compares the cross-array correlation of array-mean residuals with the within-array correlation of interleaved halves. Both halves contain neighbours, so the within-array value includes local correlation. C1a is not biased towards a global result, and its failure in T5 and J is a real failure of the pre-registered locality test.
- The pairwise and increment parts of C1 (C1b, C1c) pass. All further reading of locality rests on the pairwise and length-constant analyses.
- C3's criterion (slope ratio > 1) is lenient. We read "multiplicative" from slope ratio ≈ count ratio (T5, T7), not from the pass.

### Table 2. Where shared residual variability lives (medians over days)

| | T5 | T7 | J | T5 handwriting |
|---|---|---|---|---|
| Fast pair corr, ≤ 0.45 mm / 2.6–4 mm / other array | 0.0111 / 0.00045 / 0.00092 | 0.0073 / 0.0012 / 0.00071 | — | — |
| Other-array fast pair corr > 0 (days; Wilcoxon) *post hoc* | 43/43 (p < 1e-12) | 31/31 (p < 1e-9) | — | — |
| Other-array fast pair corr / ≤ 0.45 mm level *post hoc* | 0.084 | 0.094 | — | — |
| Length constant λ, fast / slow (mm) *post hoc* | 0.40 / 0.50 | 0.59 / 0.89 | — | — |
| Cross-array corr of array-mean residual, < 1 Hz / 4–12 / 12–30 Hz | 0.27 / 0.02 / 0.02 | 0.14 / 0.01 / 0.01 | 0.19 / 0.02 / 0.01 | 0.51 / 0.04 / 0.04 |
| Increment, other array: all / fast | 0.0032 / −0.00002 | 0.0004 / −0.0002 | 0.0003 / −0.00004 | 0.0027 / −0.00017 |
| Increment, same array ≤ 0.6 mm: all / fast | 0.0045 / 0.0008 | 0.0010 / 0.0002 | — | (whole array) 0.022 / 0.015 |
| Zero-lag excess of cross-array CCG (10 ms) | 0.024 | 0.012 | 0.019 | — |

### The fast part is mostly local and synchronous, with a weak cross-array floor
**Distance profile (Figure 1).** The fast residual correlation falls with electrode distance. A post hoc fit of A·exp(−d/λ) + G, with G fixed to the cross-array level, gives:

| | λ (mm) | Global floor G, as share of the 0.4 mm neighbour correlation (fast / slow) |
|---|---|---|
| T5 | 0.40 (IQR 0.34–0.48) | 9% / 25% |
| T7 | 0.59 | 10% / 25% |
| T6 (one array; 6 days with ≥ 12 active channels; G free) | 0.59 | — |

In T6 the fast correlation at ≤ 0.45 mm vs 2.6–4 mm is 0.0038 vs 0.0010 (3.5× median, range 2.1–8.1×).

**The cross-array floor (post hoc, Figure 3B).** The fast pair correlation between arrays is small but positive on every day.
- T5: 0.00092, 8.4% of the neighbour level. It is above the within-array 2.6–4 mm level on 72% of days (Wilcoxon p = 0.014).
- T7: 0.00071, 9.4% of the neighbour level. It is *below* the within-array 2.6–4 mm level on 90% of days.

So in T5 there is a weak fast component common to both arrays; in T7 the far within-array pairs share more than the cross-array pairs.

**Why the increment test cannot rule this out (post hoc; `rev_power.py`, Figure 3A).** We simulated 48 channels per array with a global component at the measured pair correlation (0.0009), using the same 10-PC, 5-fold test.
- Held-out R² was −0.00007, indistinguishable from no global component (−0.00009).
- The analytic ceiling for an ideal predictor is 0.00004, about 20× below what neighbours achieve (0.0008).
- The test becomes positive only at a pair correlation of ≥ 0.002–0.003.

So "R² ≈ 0" means only that the cross-array fast component is too weak to predict single channels. It does not mean the component is absent.

**Timing and connector order (post hoc, 10 T5 and 5 T7 days; `crosstalk.py`).**
- The local fast correlation is within one 10 ms bin. ≤ 0.45 mm pairs: T5 0.0095 at lag 0 vs −0.0001 at lag 10 ms (lag-10 below 10% of lag-0 on 9/10 days). T7 0.0054 vs 0.0008.
- Adjacency in connector order adds nothing beyond grid distance (median coefficient −0.0005 in T5, Wilcoxon p = 0.92; about 0 in T7).
- Connector-adjacent pairs are mostly grid neighbours, so this cannot exclude crosstalk.

**A weak 15–30 Hz bump (exploratory).** Cross-array coherence of the array-mean residuals is higher at 15–30 Hz than at 8–12 Hz on 81% (T5) and 84% (T7) of days. But its size is tiny: median coherence 0.003–0.004 vs 0.0024 at 8–12 Hz. In T7 it is narrow, near 19.5–22 Hz, where a 120 Hz line-noise harmonic aliases in 10 ms bins. Monkey J shows none. We do not interpret it as a beta rhythm.

**Implant age (post hoc; T5).** The number of channels ≥ 2 Hz falls with post-implant day (Spearman ρ −0.69). So do the near-pair fast correlation (ρ −0.57) and the neighbour increment (ρ −0.54). The array-mean fast global ratio does not (ρ −0.11, p = 0.5). The decline of yield and SNR over years (Hahn et al. 2026) therefore changes the size of the local signal, but not the local-vs-global comparison.

### The cross-array part is mostly slow and, in human cursor data, gain-like
**Timescale.** Across arrays, the correlation of the array-mean residuals rises with timescale. On a pilot day in T5 it was 0.08 at 10 ms, 0.28 at 100 ms and 0.44 at 1 s. By band it is 0.27 below 1 Hz and 0.02 at 4–30 Hz (Figure 2).

**Gain form.**

| Dataset | Slope change (bottom → top quartile of predicted count) | Count change | Reading |
|---|---|---|---|
| T5, T7 | about proportional to expected count | — | multiplicative (Goris et al. 2014; Lin et al. 2015) |
| Monkey J (sorted units) | ×1.12 | ×4.6 | additive |
| T5 handwriting (condition-mean residual; exploratory) | ×0.92 | ×3.6 | additive |
| Monkey N | ×1.4–1.5 | ×2.4–2.5 | intermediate |

So the gain form holds only in human cursor data.

**Cross-task loading (exploratory).** Per-channel loadings on the slow cross-array signal, after their dependence on rate is removed, are fairly stable within a task. The median r between sessions is 0.60 for cursor days and 0.42 for handwriting sessions. Between handwriting and nearby cursor days it is 0.06. The channel correspondence between the two archives is supported by the stored control (`rev_hw_order.json`): the across-channel rate profile correlates 0.44 with matched channel order vs 0.12 with the two arrays swapped (matched > swapped in 26/30 session pairs). The handwriting and cursor sessions are on different days, so task and time are confounded. We conclude only that we found no evidence that the slow signal's channel pattern is shared across tasks beyond its rate-proportional part.

### Behaviour
**T5, frozen C4 (Figure 4).** More global activity in the 300 ms before the target appears is followed by faster movements.
- Trial-pooled partial r over 39 days with ≥ 40 trials: peak speed +0.035, MT −0.050, RT −0.042.
- **Day as the unit** (DerSimonian–Laird random effects, post hoc): peak +0.031 (p = 0.002), MT −0.046 (p < 1e-5), RT −0.042 (p < 1e-4). Between-day heterogeneity is large (τ ≈ 0.05).

**T5, decoder control (post hoc; `rev_vigour_dnull.py`).** The predictor is the uniform loading made null to an out-of-fold approximate decoder readout. The covariates add that readout's projection on the target direction, its norm and its two components over the pre-window. The link is unchanged or slightly stronger: random effects peak +0.033 (p = 0.001), MT −0.050 (z −5.3), RT −0.050 (z −4.9). The uniform loading is almost decoder-null already (r 0.997 between the null and raw predictors).

**T5, size in natural units (post hoc; `vigour_effsize.py`).** From the bottom to the top fifth of pre-target activity:

| | Trial-weighted mean | Per-day median | Mean value |
|---|---|---|---|
| RT | 26 ms shorter | 18 ms | 251 ms |
| MT | 51 ms shorter | 36 ms | 1.39 s |
| Peak speed | 2.4% higher | 2.0% | — |

With the previous trial's vigour as an extra covariate (post hoc), the links are MT −0.061 and RT −0.061.

**T7.** C4 fails.
- Random effects, frozen model: peak +0.006 (p = 0.63), MT −0.028 (p = 0.06), RT −0.028 (p = 0.04).
- With decoder-potent covariates: MT −0.018 (p = 0.23), RT −0.020 (p = 0.20).

**Monkey J.** The pre-target window does not predict vigour. The 300 ms before the go cue does (exploratory: RT −0.12, peak +0.12, MT −0.13, both arrays). This is the known preparatory-state effect (Churchland, Afshar & Shenoy 2006; Afshar et al. 2011), not a new global gain.

**C5 (BCI ahead).** The decoder-null global signal adds ΔR² 0.0038 to cursor progress 200 ms ahead in T5 (positive on 95% of days), and nothing in T7.

### Artefacts
**Monkey N (unreferenced).** Betz found sub-millisecond events that cross threshold on many channels at once.
- 72–73% of them have ≥ 4 channels on **both** arrays, although the arrays were digitised by separate systems.
- The event-triggered LFP is a common-mode transient: same sign on 99.5–100% of electrodes, cross-array waveform r 0.94–0.96.
- They are behaviour-locked: they peak about 100 ms before movement onset and become more frequent at higher hand speed. This fits EMG or movement pickup through a shared ground or reference.
- Regressing them out removes 45–65% of the *fast* cross-array correlation in N, but only about 10% of the slow one.

**Same 10 ms detector on N and T5 (post hoc; `rev_sync10.py`).** A 10 ms bin counts as a synchrony event if it has more active channels than a 20–50 ms per-channel jitter surrogate allows.
- N: excess 23–24× on M1 and 10–12× on PMd (both sessions; 7–11× after Betz's jitter-cleaning).
- T5: 1.4–2.3× (median over days; 0.06% of bins).

We do not know how the human features were referenced. The archive and the Hahn et al. code do not document it, and we treat "referenced" as an assumption. The like-for-like comparison shows only that this artefact signature is 5–15× weaker in the T5 features than in N.

**T5 cleaning control.** Replacing T5's synchrony bins left every pre-registered criterion unchanged.

| | Before | After |
|---|---|---|
| Slow cross-array corr | 0.274 | 0.276 |
| Fast array-mean cross-array corr | 0.021 | 0.017 |
| Far within-array fast pair corr | 0.00045 | 0.00023 |
| Near/far ratio | 23× | 40× |

Vigour random effects were unchanged (MT −0.047, RT −0.043).

**Monkey J.** Sorted units show no sub-2 ms cross-array synchrony (joint high-count 1 ms bins at chance).

**Monkey N in detail** (Betz; `files/results/betz/SECTION.md`). Two sessions: 2010-09-22 primary, 2010-09-23 replication, all pre-specified analyses unchanged. Numbers are 0922 unless noted.

*Pattern.*
- Cross-array correlation of array-mean residuals: 0.55 (< 1 Hz), 0.14 (4–12 Hz), 0.09 (12–30 Hz), 0.05 (30–45 Hz).
- Global ratio 0.61 slow vs 0.25 fast.
- Gain slope ×1.5 for counts ×2.5.

*Fast increment from the other array.* N is the only dataset where it is positive: +0.00056 (0923: +0.00054), and +0.00040 after jitter-cleaning. It is also the only unreferenced dataset. A value this size is detectable in N because its cross-array correlation is several times larger (20 ms array-mean correlation 0.34 vs 0.11 in T5).

*Coincidences.*
- Removing exact (< 0.1 ms) coincidences takes the cross-array fast pair correlation from 0.0065 to −0.0017 (sham: 0.0012).
- Within arrays, exact coincidences carry 42% (sham-corrected) to 69% (uncorrected) of the fast pair correlation. 0923: 42% within and 52% across arrays.
- The sham removed 0.7% of spikes vs 1.3% for the rule, and still cut the correlation by 27%. The share therefore depends on the method, and the range 42–69% brackets it.
- Median within-array pair, coincidence rate vs baseline: 1.85× at < 0.1 ms, 1.2× at 0.1–1 ms, 1.06× at 1–2 ms, 0.95× at 2–5 ms (identical on 0923).
- The same channel pairs top the exact-coincidence excess on both days: stable hardware crosstalk.

*Vigour in N.*
- Before the target: RT −0.075 on 0922, which does **not** replicate on 0923 (+0.014).
- Before the go cue (exploratory): RT −0.24 (0922) and −0.16 (0923).
- The pre-go link survives jitter-cleaning, controlling for the event count (−0.16 / −0.13), and trials with no events (−0.29, n = 214; −0.20, n = 1,331).

*Cleaning method.* Whole-bin deletion is not a valid cleaning at 1 ms, because a sham deletion creates a zero-lag peak. Betz therefore used jitter-cleaning with a jitter-sham.

### Sensitivity (pre-registered alternative features, 10 T5 days)
Days 51, 120, 252, 399, 684, 735, 880, 952, 1167 and 2126. Medians (sbp is spike-band power; day 684 ran out of memory):

| | tx_4_5 (primary) | tx_3_5 (lower threshold) | sbp |
|---|---|---|---|
| Slow cross-array corr of array means | 0.24 | 0.45 | 0.68 |
| Fast (4–30 Hz) cross-array corr | 0.018 | 0.036 | 0.19 |
| Zero-lag excess | 0.020 | 0.039 | 0.11 |
| Fast pair corr, ≤ 0.45 mm / 2.6–4 mm / other array | 0.010 / 0.0005 / 0.0008 | 0.009 / 0.0007 / 0.0007 | 0.055 / 0.015 / 0.0036 |

- Spike-band power is a continuous measure that picks up common-mode and field signals, and it is much more globally shared.
- C1 fails for tx_3_5 (on C1a) and for sbp (C1a, and C1b 0.67).
- C2, C3 and C5 pass for both.
- C4 fails for both (peak speed weaker: +0.017, +0.010; MT −0.060 / −0.068).

## Scoring of pre-look predictions
Written in PLAN.md before any P9 analysis (P) or before Betz's first look at N (B). Confidence in brackets.

| Prediction | Outcome |
|---|---|
| P1 Cross-array canonical corr of 20 ms residuals > 0.1 in ≥ 80% of T5 days and in MC_Maze [0.70] | **Not met.** Measured with array-mean correlation instead of CCA: > 0.1 on 70% of T5 days; J 0.07. |
| P2 Beta peak in cross-array coherence above 1/f: MC_Maze [0.35], T5 [0.30] | **Not met** in J. T5/T7: tiny 15–30 Hz bump (coherence 0.003–0.004), uninterpretable (above); no 1/f fit done. |
| P3 Multiplicative in a majority of datasets [0.55] | **Not met.** 2 of 5 (T5, T7); J and handwriting additive; N intermediate. |
| P4 Within-array correlation decays with distance and plateaus above 0 at the cross-array level [0.60] | **Met** (T5, T7). |
| P5 MC_Maze pre-go global factor predicts RT \|r\| > 0.1 [0.40]; peak speed [0.30] | **Met** (RT −0.117; peak +0.124). Pre-go was not the pre-registered C4 window. |
| P6 T5 global factor predicts cursor error 100–300 ms ahead, ΔR² > 0.005 [0.35] | **Not met** (0.0038 at 200 ms). |
| P7 Artefact-dominated [0.20] | **Not met** in T5; partly true for the fast cross-array part in N. |
| Overall H1 [0.35]; PREREG H_local [0.65], H1 [0.10], H0 [0.10] | H1 not supported; H_local rule met in no dataset; H0 not supported. |
| PREREG C1 [0.70] / C2 [0.80] / C3 [0.75] / C4 T5 [0.55], J [0.35] / C5 [0.60] | See Table 1. |
| B1 N cross-array canonical corr > 0.1 [0.75] | **Met** (proxy: 20 ms array-mean corr 0.34). |
| B2 Cross-array CCG peak wider than 10 ms (neural), not ≤ 2 ms [0.70] | **Not met** (sub-ms common-mode events and a ~100 Hz ringing). |
| B3 Exact-coincidence events exist [0.60]; deleting them cuts cross-array corr < 25% [0.70] | **Met** / **met** (slow unchanged; 4–12 Hz −22%). |
| B4 Loadings sign-mixed (> 20% minority sign) [0.50] | **Not met** (99% positive). |
| B5 N pre-go factor predicts RT \|r\| > 0.1 [0.35]; peak [0.30] | **Met** (−0.24, −0.16); peak **mixed** (+0.08, +0.18). |
| B6 Same picture in a second N session [0.70] | **Met**, except the pre-target RT link. |

## Exploratory (not pre-registered) analyses
All of the following are post hoc:
- length constants;
- T6;
- day-level and random-effects statistics;
- the cross-array pair-correlation tests;
- the power simulation;
- the multi-day timing and connector checks;
- the 15–30 Hz bump;
- implant age;
- the decoder-null vigour control;
- effect sizes in ms;
- the "|prev" model;
- pre-go windows in J and N;
- handwriting (all of it) and the cross-task loading comparison;
- the 10 ms synchrony detector and the T5 cleaning control;
- all of monkey N (Betz pre-specified its own analyses on BOARD before running them, but N is not in PREREG.md).

RT had no pre-registered criterion.

## A state variable a BCI can track
`files/code/fsv_state.py` (class `GainState`) is a causal estimate of the slow cross-array gain state.
- Each channel is z-scored with a slowly tracked mean (60 s).
- The loading is uniform and projected orthogonal to a supplied decoder readout matrix. With the real online decoder's weights, the state cannot move the cursor through that decoder. Here we only had an approximate (ridge-fitted) readout.
- A 200 ms causal filter smooths it, with optional per-array states.
- On synthetic data with a slow shared multiplicative gain, it tracks log-gain with r = 0.87.
- In T5 this signal predicts cursor progress 200 ms ahead (ΔR² 0.004) and vigour (above). In T7 it does not.

Use it as a monitored covariate, not as a decoder input, until it is validated per participant.

## What this changes
1. In Utah-array motor-cortex data, "fast shared variability" left by lagged behaviour is mostly a signal at the scale of the electrode pitch, synchronous within 10 ms. In the one dataset where it could be tested (monkey N, unreferenced), about half of the local part is sub-0.1 ms coincidence, not neural synchrony. Models that put the population's extra variability into one global latent (P8's increment; gain-modulated decoders) mix a local, possibly partly electrical signal into a global factor.
2. A decoder that pools channels from two arrays gets mostly independent fast noise from each. A weak shared fast floor (about 8–9% of the neighbour pair level) and a slow common component (about 25% of the neighbour-level shared variance) come on top.
3. Unreferenced data can show a large *fast* cross-array component that is a behaviour-locked common-mode artefact (N). Claims of fast global motor-cortex synchrony need re-referencing or an LFP check.

**Testable predictions.**
- (o) In raw 30 kHz BrainGate recordings from T5 or T7, at least 40% of the fast (> 4 Hz) correlation between electrodes 0.4 mm apart will come from spikes within 0.1 ms of each other, as in monkey N. If it is < 20%, the local fast correlation in humans is mainly neural.
- (i) With finer electrode spacing (e.g. Neuropixels in motor cortex), the fast residual correlation of single units will decay with a length constant of ≤ 0.5 mm.
- (ii) With re-referencing applied to N (common-average or LRR before thresholding), the fast cross-array correlation will fall to the T5 level (< 0.03 for array means at 4–30 Hz), while the slow (< 1 Hz) one will stay > 0.3.

## Figures
- `files/figures/fig1_distance.png`: pairwise residual correlation vs electrode distance, fast and slow, for T5 and T7 (median and IQR over days). Dots are pairs on different arrays. The fast correlation falls about 4× between 0.4 and 1.2 mm, and then more slowly towards the cross-array level.
- `files/figures/fig2_bands.png`: correlation of array-mean residuals across arrays (solid) and within arrays (dashed), by frequency band. The ratio is the global share.
- `files/figures/fig3_increment.png`:
  - A: held-out R² for a channel's fast residual, from the other array vs from neighbours ≤ 0.6 mm (each dot one day; monkey J and N single points). The dashed line is the best R² any predictor could reach from the other array, given the measured cross-array pair correlation.
  - B: per-day fast pair correlation for neighbours, far within-array pairs and pairs on different arrays (symmetric log scale). The cross-array pair correlation is small but above zero on every day.
- `files/figures/fig4_vigour.png`: random-effects partial correlations (day as the unit) of pre-trial global activity with peak speed, movement time and RT. Filled: frozen C4 model. Open: decoder-null predictor with decoder-potent covariates (post hoc). Monkey J: before the target and before the go cue (exploratory).

## Limitations
- **Whether the local part is neural.** The local fast correlation has a length constant equal to the electrode pitch and is synchronous within 10 ms. Its neural share is known only for monkey N (about half sub-0.1 ms coincidence), measured differently from the human residuals and with a method-dependent sham. The human archives are binned at 10 ms, so the neural share in T5, T6 and T7 is unknown. N has no electrode map, so connector adjacency served as a proxy there.
- **Weak cross-array fast component.** It is consistently present (in pairs and array means) but is too weak for the single-channel test to detect. We report its size; we do not claim it is absent.
- **Pre-registered failures.** The pre-registered locality test failed in T5 and J, and our pre-registered alternative (H_local) was met in no dataset. The pairwise reading is post hoc.
- **Closed-loop behaviour.** T5 and T7 behaviour is the output of the decoder. We added a post hoc control with an approximate decoder readout; the online decoder weights are not in the archive. Vigour measures still mix intention and decoder dynamics.
- **Small, variable effects.** Effects on behaviour are small (|r| ≤ 0.06 in humans) and vary a lot between days (τ ≈ 0.05). They hold at day level in T5 only.
- **Areas.** MC_Maze arrays could not be labelled M1 vs PMd. T5's two arrays are both in precentral gyrus, so "across arrays" is not "across areas" in humans. N gives the labelled-area test.
- **Referencing.** The referencing of the human features is not documented. Array yield and SNR decline with implant age (Hahn et al. 2026); this changes the size of the local signal (above). The ≥ 2 Hz channel threshold matches their definition of a spiking electrode.
- **Handwriting.** The handwriting residual subtracts the condition mean (no kinematics). Cross-task comparisons are confounded with time.
- **Audit trail.** Pre-registration and deviation times are self-attested (`files/prereg/BOARD_log.md`), with no external timestamp.

## Data sources and citations
- Hahn et al. (2026) Nature Medicine, doi:10.1038/s41591-026-04530-3; BrainGate decoding archives T5, T7 and T6 (T6 post hoc only), doi:10.5061/dryad.x0k6djj1h (CC0).
- Willett et al. (2021) Nature 593:249, doi:10.1038/s41586-021-03506-2; data doi:10.5061/dryad.wh70rxwmv.
- DANDI 000128 MC_Maze (Pei et al. 2021, Neural Latents Benchmark); DANDI 000070 (Churchland et al. 2012 Nature 487:51). Both CC-BY-4.0.
- Prior work on shared variability and motor variability: Churchland, Afshar & Shenoy (2006) Neuron 52:1085; Afshar et al. (2011) Neuron 71:555; Kaufman et al. (2016) eLife 5:e18898; Hennig et al. (2021) Nat Neurosci 24:727; Goris, Movshon & Simoncelli (2014) Nat Neurosci 17:858; Lin et al. (2015) Neuron 87:644; Smith & Kohn (2008) J Neurosci 28:12591; Okun et al. (2015) Nature 521:511; Cowley et al. (2020) Neuron 108:551; Young et al. (2018) J Neural Eng 15:026014 (LRR).
- Campaign root and earlier campaign work: see `sci.json`. The P8 draft is unpublished.

## Reproduction
**A. From the stored outputs (no raw data; any machine).** Re-aggregates every criterion, the post hoc statistics and the figures from `files/results/per_day` (paths in `files/code/paths.py`; override with `RES`, `OUT`, `DAYS`, `FIG`).
```
cd files/code && bash reproduce_from_stored.sh
```

**B. From raw data.**
```
python -m venv ~/.venvs/rn && pip install numpy==2.5.5 scipy==1.18.1 scikit-learn==1.9.1 pynwb==4.2.0 h5py==3.16.0 matplotlib==3.11.2 dandi
# raw data: BrainGate decoding archives (Dryad doi:10.5061/dryad.x0k6djj1h), handwriting (doi:10.5061/dryad.wh70rxwmv),
# DANDI 000128 (MC_Maze) and 000070 (monkey N). Set the raw paths at the top of fsv.py (T5_DIRS), subj_run.py (RAW),
# fsv_maze.py (RAW), hw.py (HW) and betz/fsv_N.py. Per-day outputs are written to /home/user/team/results/t5 by default
# (change OUTD/OUT in t5_day.py, clean_run.py, crosstalk.py, rev_vigour_dnull.py).
cd files/code
python cache_t5.py <days>; python t5_day.py <day>                       # T5 (frozen pipeline)
python subj_run.py T7 cache <days>; python subj_run.py T7 <day>; python subj_run.py T7 vigour 960 <days>
python fsv_maze.py cache; python run_maze.py                            # MC_Maze
python clean_run.py T5 <day>; python crosstalk.py <day> [T7]; python t6_local.py <days>
python rev_vigour_dnull.py T5 <days>; python rev_vigour_dnull.py T7 <days>
python hw.py; python rev_hw_order.py; python vigour_effsize.py T5; python rev_sync10.py; python rev_power.py
# monkey N (Betz): python betz/fsv_N.py cache <N_session.nwb> 0922; python betz/lean_analyse.py 0922 raw|jit|jitsham;
#   python betz/events.py, sync.py, lfp_eta.py, dedup_pair.py, xtalk.py, vig_events.py (see betz/SECTION.md)
bash reproduce_from_stored.sh                                           # then aggregate as in A
```
