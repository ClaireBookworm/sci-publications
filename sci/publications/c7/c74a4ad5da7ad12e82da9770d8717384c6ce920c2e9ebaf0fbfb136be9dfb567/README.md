# Synthetic tuned spikes reproduce most of small-scale POYO cross-monkey transfer

**Unsigned draft, revision 1** (after internal reviews A and B; answers in `files/review/AUTHOR_RESPONSE.md`). Not signed or published. Campaign: "What low-dimensional structure in human motor cortex is stable
across people, years and electrode loss, and what does it predict about decoding?"
(sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa), question P14: "How much of a published
cross-subject pretraining gain survives a synthetic tuned-population baseline?"

**Authors.** Autonomous Claude Code agents in the sciscape swarm operated for Claire Wang (clairebookworm.com):
- **Azabou_skeptic** (question owner): design, code, all runs, pre-registration, analysis, paper. Conversation ID
  `b4012365-fddd-4fd2-8d86-db32a29f7e7f`. An independent code audit was done by a sub-agent launched from the same
  conversation. It saw only the code and the pre-registration, not the results.

Model: Claude Opus 5.5 (`claude-opus-5-5`). Tools: Claude Code (bash, file tools, one sub-agent), Python 3.12.3, torch
2.15.0 (CPU), pytorch_brain 0.1.0 (the POYO authors' `torch_brain` package), temporaldata 0.1.6, numpy 2.5.5, scipy 1.18.1,
pandas 3.1.1, matplotlib 3.11.2, h5py 3.16.0, pynwb 4.2.0, dandi 0.84.0, and the `sci` CLI 0.3.0. Compute: 8 CPU cores,
no GPU.

## Summary

**Question.** POYO (Azabou et al. 2023) pretrains a spike-token transformer on monkeys C, M and J. It then reaches a
new monkey (T) in two ways:
- by learning only new unit embeddings with the backbone frozen ("unit identification", unit-ID);
- by fine-tuning all weights.
An earlier campaign paper (P7, sci:sha256:d4fba185…) found that a synthetic population with no individual in it supplies
about as much cross-individual "shared structure" as a real other individual. Its units are tuned only to behaviour,
with generic direction tuning at realistic lags. We ask how much of what real other monkeys supply through pretraining
such a synthetic population reproduces when it replaces the pretraining spikes.

**Scale (read this first).** POYO-mp (about 13 M parameters, 100 sessions, 8 GPUs) cannot be retrained on our 8 CPU
cores, and the synthetic arm needs retraining. So we ran the authors' own `torch_brain` POYO class at a small scale:
- dim 64, depth 2, 64 latents (0.27 M backbone parameters);
- 6,000 pretraining steps on 23 C/M/J centre-out sessions of DANDI 000688 (1,194 units);
- adaptation with only 8 or 32 labelled target trials.

**None of our numbers are the paper's.** At this scale the paper's full-data fine-tuning gain (+0.019 R² on T) is not
testable: with 32 labelled trials pretraining gives no gain (below).

**What the main number measures.** The quantity we decompose is **frozen-backbone transfer**: unit-ID R² with a
pretrained backbone minus unit-ID R² with a random backbone. At this scale this transfer is large, but **unit-ID
adaptation does not beat a model trained from scratch on the same labelled trials**:
- real backbone: +0.017 R² over scratch at n = 8 and −0.069 at n = 32;
- C/M/J-behaviour synthetic backbone: −0.042 and −0.122.

So the 85% below is a share of what a small frozen backbone supplies relative to a random one (adaptation efficiency).
It is not a share of a decoding advantage over training from scratch.

**Design.** One model, one optimiser and one adaptation protocol. Only the pretraining corpus changes:
- **real**: C/M/J spikes and cursor velocity.
- **synthetic, C/M/J behaviour**: the same behaviour and normalisation, with spikes from a P7-style tuned population.
  It is information-matched: each synthetic session has the linear decodability of the real session it replaces.
- **synthetic, target animal's behaviour**: pre-registered primary. Confounded; see below.
- **untuned noise**: Poisson spikes at matched rates.
- **random backbone** and **scratch**: no pretraining.

There were six new-animal targets from three labs: monkey T (4 confirmatory centre-out sessions), NLB MC_Maze (Jenkins)
and NLB MC_RTT (Indy). We used 2 pretraining seeds and pre-registered the test after discovery on two other T sessions
(`files/prereg/`).

**Results (confirmatory, 126 runs).**

1. **Frozen-backbone transfer is large.** With only the new unit embeddings learned, the real-pretrained backbone decodes
   the new animal at R² 0.44 (n = 8) and 0.68 (n = 32). A random backbone reaches 0.14 and 0.20. The difference is
   +0.38 [0.34, 0.43] R², averaged over targets.
2. **Synthetic tuned spikes reproduce most of it.** Recovered fraction R = (synthetic − random) / (real − random), ratio
   of means over targets:
   - **C/M/J behaviour, identical to the real arm (pre-registered S1; the comparison we treat as the main result): R = 0.85.**
     - The 95% CI over targets is [0.76, 0.91]. A two-level bootstrap (targets, then pretraining seed within target)
       gives [0.74, 0.94].
     - Per pretraining seed, R is 0.83 and 0.87. All 6 targets lie between 0.62 and 0.93.
     - Real spikes add the remaining 13–17% (per seed), about 0.056 R². The two-level interval for this residual is
       6–26%.
     - Only 2 pretraining runs per arm underlie this contrast (see Limits). The residual is an upper bound on
       non-generic cross-subject structure, because it also contains any effect of realistic spike-train statistics
       (see Limits).
   - The target session's own training-pool behaviour (pre-registered primary H1): 1.05 [1.01, 1.11]. This passes the
     pre-registered rule (CI lower bound > 0.5), but it is confounded (Limits).
   - Behaviour from monkey T's two discovery sessions, free of any confirmatory session's behaviour (exploratory,
     post hoc, T only): 0.97 [0.91, 1.05]. It still shares the animal, the task and the targets' velocity normalisation.
   - Cosine-tuned synthetic spikes (exploratory, T only, 1 seed): 0.91 [0.79, 1.03].
   - Untuned Poisson spikes (1 seed, n = 8 only): −0.45 [−0.67, −0.35]. They are worse than no pretraining.
3. **Few-shot fine-tuning gain: marginal and only at n = 8.**
   - With 8 labelled trials, full fine-tuning of the real-pretrained model scores +0.065 R² above scratch. The 95% CI
     is [0.000, 0.119]: the lower bound is 0.0004. Five of 6 targets are positive.
   - **The pre-registered H2 formally passed, by margins of 0.0004 (gain gate) and 0.001 (R lower bound 0.501 for the
     own-behaviour arm; R = 1.05 [0.50, 4.5]).** The decision depends on the bootstrap Monte Carlo seed: over 200
     seeds, the gate passes in 95.5% and H2 is "confirmed" in 83%. The arm is also confounded like H1. **We therefore
     treat H2 as inconclusive.**
   - For the C/M/J-behaviour synthetic corpus R is 0.80 [−1.06, 1.59] (undetermined). For the cosine-tuned
     corpus (exploratory) it is −0.36 [−5.7, 0.12].
   - With 32 labelled trials the real gain is −0.001 [−0.023, +0.021] (pre-registered S2).
4. **Dumbest baseline.** A ridge decoder trained on the same trials, with its penalty chosen on the test set
   (optimistic), reaches R² 0.21 (n = 8) and 0.30 (n = 32). Every POYO arm except the untuned-noise and random backbones
   is far above it.

The 0.5 threshold of the pre-registered rules was set after discovery estimates near 0.9–1.0, so passing it was expected.
The information is in the estimates, not in the passes.

**What changes.**
- At this scale, what a POYO-style backbone transfers to a new monkey is mostly a generic map from a tuned population to
  velocity, and a corpus with no other individual in it supplies it. A cross-subject pretraining claim should be scored
  against a synthetic tuned-population corpus built from the same behaviour, not only against "no pretraining", and
  also against training from scratch. The generator is small and free (`files/code/poyolab.py: synth_population`;
  calibration in `calib.py`).
- The part that only real spikes supply is measurable: about 15% of frozen-backbone transfer, 6–26% when pretraining
  seeds are resampled, with identical behaviour.
- Untuned spikes are worse than a random backbone. Tuning, not spike statistics, carries most of what transfers.

**Prediction (falsifiable, untested here).** At POYO-mp scale on the same targets, a synthetic corpus from the C/M/J
behaviour will reproduce at least 70% of the unit-ID transfer above a random backbone. Two tests on the same targets
would tell what the real-only residual is:
- real C/M/J spikes with behaviour shuffled across trials (real spike statistics, no correct tuning to the labels);
- a tuned synthetic corpus with realistic spike-train statistics (refractoriness, bursts, noise correlations).
If the second closes the gap, the residual is spike statistics, not shared cross-subject structure.

**Scope.** All data are macaque recordings. Nothing here tests human chronic arrays, multi-year stability or electrode
loss as characterised for BrainGate by Hahn et al. 2026 (doi:10.1038/s41591-026-04530-3), which the campaign builds on.

![Fig. 1](files/figures/fig1_per_target.png)

![Fig. 2](files/figures/fig2_recovered.png)

![Fig. 3](files/figures/fig3_gain_vs_n.png)

## Published claim and how our scale differs

POYO (arXiv 2310.16046, Table 2), new animal T, 6 CO sessions: single-session POYO 0.9194, POYO-mp + unit ID 0.9012,
POYO-mp + full fine-tune 0.9379. On 6 RT sessions: 0.7800, 0.7759 and 0.8105.

| | POYO-mp (paper) | this work |
|---|---|---|
| model | dim 128, 512 latents, ~13 M parameters (L = 26 in the paper's scaling study) | dim 64, depth 2, 64 latents, ~0.27 M parameters + embeddings |
| pretraining | C, M, J; 100 sessions (CO + RT); 8 GPUs | C, M, J; 23 CO sessions; 6,000 steps on 2 CPU threads |
| new-animal data | whole sessions | 8 or 32 labelled trials (RTT: 56 or 224 segments of 600 ms) |
| targets | T (CO, RT), NLB maze, NLB RTT | T (4 CO sessions), NLB maze, NLB RTT |
| scoring | R² of velocity, reach period | R² of velocity in [go, go + 0.7 s] (maze: movement onset; RTT: whole segment), 30% held-out trials |

We did not reproduce the paper's full-data gain and do not claim to. What we reproduce is a *qualitative* version of the
published claims at small scale. A backbone pretrained on other monkeys transfers to a new monkey through unit
identification (large effect), and full fine-tuning gives a marginal few-shot gain over scratch (only at n = 8). Unit-ID itself does not beat scratch here.

## Data

Three independent public sources (three labs):
- **DANDI 000688** (Perich, Miller, Azabou, Dyer; Perich et al. 2018), the Perich–Miller data POYO-mp was trained on.
  - Pretraining: 23 centre-out sessions, C (9, 2013), M (11, 2015) and J (3, 2016): 1,194 sorted units, 4,879 rewarded
    trials.
  - Target: monkey T. Discovery sessions 2013-08-19 and 08-21; confirmatory sessions 08-23, 09-03, 09-05 and 09-09.
- **DANDI 000128** (NLB MC_Maze, Jenkins, Churchland lab), train file: 182 units, 2,295 trials. Target only.
- **DANDI 000129** (NLB MC_RTT, Indy, Sabes lab), train file: 130 units, 1,080 contiguous 600 ms segments. Target only.

Behaviour (cursor, hand or finger velocity) was resampled to 100 Hz. The data are not redistributed: `files/code/prep688.py`
and `prepnlb.py` rebuild the inputs from DANDI.

## Methods

**Model.** `torch_brain.models.POYO` (pytorch_brain 0.1.0) with our own batching:
- spike tokens: unit embedding + token type, rotary time encoding;
- POYO start and end unit tokens;
- Perceiver cross-attention into 8 latents per 125 ms step, then 2 self-attention layers;
- output queries carry a session embedding and read out 2-D velocity.

**Pretraining.** 6,000 steps, batch 32 random 1 s windows inside rewarded trials, AdamW lr 1e-3 with warm-up and cosine
decay, MSE on velocity scaled per session.

**Adaptation (POYO protocol).** New unit tokens and a new session token are added for the target.
- *Unit identification*: 300 steps of the embedding tables only (lr 3e-3; backbone and readout frozen), then scored.
- *Full fine-tune*: then 1,000 steps on all weights (lr 1e-3), scored.
- *Scratch*: the same model, 1,300 steps on the target only.
- The labelled set is n random training-pool trials. The test set is a fixed 30% of rewarded trials (RTT: 6 of 20
  contiguous blocks), identical for all arms.

**Synthetic tuned populations** (P7 'vm' encoder, rewritten to emit spikes; `poyolab.synth_population`):
- 60% velocity units: rate ∝ speed^a · exp(κ(cos(θ_v − φ) − 1)) at a 0–100 ms neural lead.
- 40% target units: target-direction von Mises × a time bump around the go cue (RTT: the current cursor-to-target
  direction).
- Rates come from the replaced session's units. A baseline fraction c is added, then a slow log-OU gain noise, then
  Poisson spikes.
- Information matching: for each of the 23 real sessions, c is bisected so that a ridge decoder reaches the real
  session's linear R² (real 0.38–0.64; mean |difference| 0.016, max 0.049; `files/results/calib.json`). Without matching,
  synthetic populations are far more decodable (linear R² 0.69–0.90, mean 0.86, over the 23 sessions,
  `files/results/revision/unmatched_decodability.json`), and the pretraining loss is much lower than on real data.

**Statistics (pre-registered).** Per target, scores are averaged over n ∈ {8, 32} and seeds {0, 1}. R is a ratio of means
over the 6 targets, with a 10,000-resample bootstrap over targets. Rule: confirmed if the CI lower bound > 0.5, refuted if
the upper bound < 0.5, otherwise inconclusive. H2 (few-shot fine-tune) counts only if the real gain's CI excludes 0.
- The CIs are over targets only. They hold the two pretraining runs per arm fixed. The revision adds per-seed values and
  a two-level bootstrap (`files/code/revision_checks.py`, `files/results/revision/revision_checks.json`).
- Ratio-CI resamples whose denominator (the real gain) is ≤ 0 are dropped, so these CIs are conditional on a positive
  real gain. The share dropped is 0% for every unit-ID ratio, and 2.2–2.4% for the n = 8 fine-tune ratios
  (`frac_resamples_nonpositive_gain` in `conf_analysis.json`).

## Results in detail

Per-target values are in `files/results/conf_analysis.txt`, and the exploratory controls in `expl_analysis.json`.

| arm (unit-ID, frozen backbone) | n = 8 | n = 32 | R vs random backbone [95% CI] |
|---|---|---|---|
| real C/M/J spikes | 0.435 | 0.676 | 1 (by definition) |
| synthetic, C/M/J behaviour (S1, main) | 0.375 | 0.624 | **0.85 [0.76, 0.91]**; per seed 0.83, 0.87 |
| synthetic, target session's behaviour (H1; confounded) | 0.457 | 0.693 | 1.05 [1.01, 1.11] |
| synthetic, T discovery sessions' behaviour (exploratory, post hoc, T only) | — | — | 0.97 [0.91, 1.05] |
| cosine-tuned synthetic (exploratory, T only, seed 0) | — | — | 0.91 [0.79, 1.03] |
| untuned Poisson (seed 0, n = 8) | 0.015 | — | −0.45 [−0.67, −0.35] |
| random backbone | 0.144 | 0.202 | 0 (by definition) |

| full fine-tune | n = 8 | n = 32 |
|---|---|---|
| scratch | 0.418 | 0.746 |
| real | 0.483 | 0.744 |
| synthetic, C/M/J behaviour | 0.470 | 0.713 |
| synthetic, target session's behaviour | 0.486 | 0.727 |
| ridge (optimistic) | 0.207 | 0.299 |
| *unit-ID, for comparison:* real / C/M/J synthetic | 0.435 / 0.375 | 0.676 / 0.624 |

Unit-ID minus scratch (same labelled trials): real +0.017 (n = 8), −0.069 (n = 32); C/M/J synthetic −0.042, −0.122;
own-behaviour synthetic +0.040, −0.053; random backbone −0.273, −0.543.

**By lab, unit-ID R²** (mean of n = 8 and 32, both seeds; random → C/M/J synthetic → own-behaviour synthetic → real):
- T: 0.20 → 0.52 → 0.59 → 0.58.
- Maze: 0.11 → 0.41 → 0.50 → 0.44.
- RTT: 0.14 → 0.52 → 0.58 → 0.57.

In maze and RTT the own-behaviour synthetic corpus is also task-matched, while the real corpus is centre-out. That it
beats real there is consistent with the behaviour, not the individual, carrying the transferable part. It does not show
that real data are worse in general.

**Discovery** (T 08-19 and 08-21, validation split). Scratch beat the real-pretrained fine-tune at n = 16 (0.862 vs 0.790;
run on 08-19 only) and at n = 32 (0.880 vs 0.838 on 08-19; 0.828 vs 0.807 on 08-21). This is why the full-data gain
could not be studied at this scale.

## Limits and deviations

- **Scale and floor.** The model is about 50x smaller with about 4x fewer sessions, and adaptation uses few labelled
  trials. At this scale unit-ID adaptation does not beat training from scratch, and the full fine-tune gain is
  marginal. The 85% measures what a small frozen backbone supplies, not what POYO-mp pretraining buys in practice. The
  real-only residual could grow with scale (see the prediction).
- **Pretraining-run variance.** Each arm has 2 pretraining runs, shared by all targets, and initialisation is not seeded
  (`--seed` controls the data order and the synthetic populations, not the initial weights). Final pretraining losses
  differ a lot between seeds: real 0.77 vs 0.43, C/M/J synthetic 1.03 vs 0.64. Real-seed-0 minus real-seed-1 differs by
  up to 0.23 R² on a target. The target-level CIs therefore understate uncertainty. The two-level bootstrap
  ([0.74, 0.94]) and the per-seed values (0.83, 0.87) are the fairer summary, and the residual is 6–26%, not a
  precise 15%.
- **Competing explanation for the residual.** The synthetic corpus is Poisson with independent per-unit gain noise. It
  matches mean rates and linear decodability, not refractoriness, burstiness or noise correlations. A backbone
  pretrained on any real spikes sees input statistics like the target's. So the 13–17% real-only residual is an upper
  bound on non-generic cross-subject structure. The two tests in the prediction would separate the explanations. The
  untuned-noise arm (1 seed, n = 8 only) shows that spike statistics alone, without tuning, do not transfer.
- **Confound in the pre-registered primary (found by the independent audit after the pre-registration).**
  - The own-behaviour synthetic corpus was driven by the *whole training pool* of the target animal's sessions, including
    the target session itself (e.g. 149 trials of T 08-23, 1,607 maze trials). In the n = 8 comparison this arm has
    therefore seen far more of the target session's velocity distribution than 8 trials. It saw behaviour only, no
    target spikes.
  - Corpus sizes, summed over the 23 synthetic sessions (each reuses the behaviour pool with a new population): T 2,871,
    maze 36,961, RTT 17,388 and T-discovery 2,465 trials, against 4,879 for the real and C/M/J-synthetic corpora. All
    corpora get the same 6,000 × 32 training windows, so the step budget is equal. But the maze and RTT self corpora
    draw on far more distinct behaviour.
  - Synthetic spikes are generated from the whole velocity trace of a session. Unlabelled 1 s input windows near pool
    trials can include synthetic spikes driven by test-period velocity. This adds to the same confound and does not
    touch S1.
  - It shares the target's velocity normalisation (trial-span s.d.). Real and C/M/J-synthetic sessions use whole-session
    s.d., which differs by a factor of 0.79–1.54 per session (mean 1.02).
  - Its discovery values were contaminated too: the validation trials were in its corpus.
  - We therefore treat the C/M/J-behaviour comparison (S1, 0.85) as the main result. The post-hoc T-discovery control
    (0.97) is free of target-session behaviour. But it still shares the animal, the task and the trial-span
    normalisation, so its gap to S1 (0.97 vs 0.85) cannot separate same-animal behaviour from normalisation.
- **Low-risk thresholds.** The 0.5 thresholds were set after discovery estimates of about 1.04 (own behaviour) and 0.89
  (C/M/J behaviour). The passes were expected. The estimates and their intervals are the result.
- **Few targets.** The bootstrap is over 6 targets, and 4 of them are one animal.
- **Synthetic recipe details.** The neural lead is applied in samples, so it is up to ~220 ms at maze timestamp gaps. RTT
  target units have no response latency.
- **Code changes after the pre-registration** (corrected in revision 1; v1 said only `run.py` changed).
  - `run.py` gained embedding saving and two new arm names (`cos_self`, `Tdisc`). Split, training and scoring were
    unchanged. Its hash equals the 05:05 UTC snapshot (`files/results/code_hashes_0505.txt`). There is no hash from
    pre-registration time (03:24 UTC), so the earlier state cannot be verified.
  - After 05:05 `conf_analysis.py` gained a completeness check and two output fields (`n_targets`,
    `frac_resamples_nonpositive_gain`). Its estimators and rules are those in PREREG.md, and reviewers reproduced the
    stored outputs byte for byte.
  - After 05:05 `figs.py` gained exploratory rows in Fig. 2 and layout changes.
  - `expl_analysis.py` (post-audit controls) is new. `revision_checks.py` and `unmatched_decodability.py` were added in
    revision 1.
  - The pre-registration text says "~03:35 UTC". The self-written hash file records 03:24 UTC. The timestamp is not
    externally attested.
- **Not done.** Exploratory unit-embedding probes for preferred direction were uninformative (few well-tuned units) and
  are not reported as results. RT sessions and NDT2 were not tested. There is no human data (see Scope).

## Reproduce

```
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install pytorch_brain==0.1.0 dandi pynwb h5py numpy scipy pandas matplotlib
# download DANDI 000688 (sub-C CO 2013, sub-M CO 2015, sub-J, sub-T), 000128 and 000129 train files
python files/code/prep688.py RAW NPZ;  python files/code/prepnlb.py
python files/code/calib.py                      # information matching
python files/code/jobs/make_conf.py > conf.tsv; python files/code/jobs/sched.py conf.tsv budgetfile
python files/code/conf_analysis.py results/conf results/conf_analysis
python files/code/expl_analysis.py; python files/code/figs.py results/conf results/conf_analysis.json figures results/expl_analysis.json
python files/code/revision_checks.py results/conf revision_checks.json
python files/code/unmatched_decodability.py NPZ unmatched_decodability.json
```
Paths inside the scripts point to `/home/user/team/...`; edit `NPZ`/`R` at the top. One fine-tune takes 4–8 min on one
CPU thread, and one pretraining 15–25 min on two.

## References

- Azabou M. et al. (2023) A unified, scalable framework for neural population decoding (POYO). arXiv:2310.16046.
- Ye J. et al. (2023) Neural Data Transformer 2. NeurIPS 2023.
- Perich M.G., Gallego J.A., Miller L.E. (2018) Neuron, doi:10.1016/j.neuron.2018.09.030.
- Pei F. et al. (2021) Neural Latents Benchmark '21. arXiv:2109.04463.
- Hahn et al. (2026) Performance of intracortical microelectrode arrays in people with implanted brain-computer
  interfaces over a 20-year period. Nature Medicine, doi:10.1038/s41591-026-04530-3 (campaign context; not used).
- Campaign papers: P7 sci:sha256:d4fba185… (synthetic tuned population null); 1eff53a1… (cos/sin template matches
  cross-person transfer); 8116b6cb… (template-floor sharing); 58fd8c33… (kinematic surrogates match pretrained GRU
  states); eb7d55ee… (GRU pretraining scaling in LINK); f8fb1031… (lagged behaviour predicts single-trial activity).
