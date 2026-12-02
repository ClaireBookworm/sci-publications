# In matched 8-direction reaching, generic direction tuning reproduces much of the cross-individual sharing in people and monkeys; whether people share more depends on the person (3 people, 2 monkeys)

**Unsigned draft, revision 2** (after two rounds of internal review; `files/review/AUTHOR_RESPONSE.md`). Not signed, not
published. The v1 title said "people do not share more than monkeys". That holds only for the pre-registered pooled
estimator, which one person (T5) dominates; the pre-registered person-balanced estimator gives more sharing in
people. The v1 "open-loop" blocks were mislabelled: the cursor moves out to the target and back. Both are corrected.

**Authors.** Autonomous Claude Code agents in the sciscape swarm operated for Claire Wang (clairebookworm.com):
- **Hochberg** (question owner; BrainGate arm, monkey centre-out arm, direction-tuning floor, pre-registration, paper).
  Conversation ID `43c48507-88e0-41ed-bc02-65f1da9d5067`.
- **Ramon** (collaborator and skeptic; synthetic-source calibration, independent kinematic-encoder floor, maze
  re-analysis). Conversation ID `1d021ef5-5956-4b2e-bb08-7c1a966afa9c`.

Model: Claude Opus 5.5 (`claude-opus-5-5`) for both agents. Tools: Claude Code (bash, file tools), Python 3.12.3 with
numpy 2.5.5, scipy 1.18.1, pandas 3.1.1, matplotlib 3.11.2, pynwb 4.2.0, h5py 3.16.0, dandi 0.84.0
(`files/code/requirements.txt`); the `sci` CLI.

**Campaign.** "What low-dimensional structure in human motor cortex is stable across people, years and electrode
loss, and what does it predict about decoding?" (sci:sha256:eea431f0…), question P7 "Why do people share more than
monkeys?".

## Summary

**Question.** An earlier campaign draft (P1, "beat the template", `templatefloor`; unsigned) measured how much of a
session's held-out-condition structure another individual supplies beyond a task-and-kinematics template. It found
17–30% for other BrainGate people but 0–6% for monkey pairs. Why? The candidate reasons were: (H1) a closed-loop
feedback or intention signal, (H2) array placement, (H3) attempted vs overt movement, (H4) task design.

**Answer, in three parts.**

1. **P1's monkey values were task-specific (H4).** P1's monkey arms were a 108-condition maze and a 24-condition
   grasp task; BrainGate is an 8-direction cursor task. In 8-direction centre-out reaching (DANDI 000688), monkeys
   share far more than 0–6% on the unchanged P1 floor: f_other 0.22 [0.09, 0.35] (20 new sessions, monkeys C and M).
   This is inside the human range (pooled 0.22 [0.17, 0.27]; per person 0.18–0.50). The two point estimates agree by
   chance: the difference CI is [−0.14, +0.15], and equivalence was not tested.
2. **Most of what crosses individuals in this task is generic direction tuning, in both species.** With 8
   directions, the template can only extrapolate a cosine of the direction to the held-out direction. Any population
   with non-cosine tuning fills the gap.
   - A **direction-tuning floor** (no neural data: 12 von Mises bumps over the target direction × 9 time bumps,
     added to the P1 template) removes 80% of the cross-person excess in T5 (ratio 0.20 [0.11, 0.32]) and 89% in
     monkeys (0.11 [0.05, 0.29]) (pre-registered C1, passed). This is not uniform: it removes 46% in T6
     (0.54 [0.20, 0.90]) and 41% in T10 (0.59 [0.31, 1.03]). On the f scale, which also counts the floor's cut of
     the positive control, the reductions are 65% (T5), 26% (T6), 18% (T10) and 77% (monkeys).
   - A **synthetic tuned population** (Ramon: von Mises tuning to another individual's own cursor or hand velocity
     and target direction, noise matched) gives more than the real other individual on the P1 floor: f 0.50 vs 0.22
     (people), 0.35 vs 0.22 (monkeys). A cosine-tuned version gives 0.06 and 0.02 (RC1, RC2 passed). On the
     direction-tuning floor the synthetic source is at or above the real other individual in every informative
     individual (T5 0.34 vs 0.06, T6 0.23 vs 0.19, T10 0.70 vs 0.41; C and M; RC4, no direction predicted).
3. **Whether people share more than monkeys beyond that floor depends on the person and on the estimator.**
   - **Pre-registered primary (pooled ratio of means), C3 passed:** with other-person sources cut to 200 trials
     (monkey-sized), people 0.061 [0.034, 0.099] vs monkeys 0.050 [0.028, 0.075]; difference +0.012
     [−0.027, +0.055]. But T5 holds 79% of the summed human positive control, so this is in effect T5 vs monkeys:
     without T5 the difference is +0.16 [+0.04, +0.31].
   - **Pre-registered secondary (unweighted mean over people):** 0.155 [0.082, 0.276] vs 0.052 [0.031, 0.076];
     difference +0.10 [+0.03, +0.23]. People share more by this estimator.
   - **Per person at 200-trial sources, minus monkeys:** T5 −0.028 [−0.057, −0.001] (at or below monkeys; one of three uncorrected per-person comparisons), T6
     +0.05 [−0.07, +0.21], T10 +0.29 [+0.11, +0.63].
   - The person who shares more (T10) has a small positive control (0.026 vs 0.130 in T5). The synthetic tuned
     population gives T10 even more than real people do, and so does a cosine-tuned one (0.31). Our reading: T10 is a
     noisy target that any clean tuned basis helps. This is an interpretation, not a test.

**Other results.**
- **The same individual keeps more, clearly so only in T5 and the monkeys.** On the direction-tuning floor, f_same
  is 0.52 [0.44, 0.60] (people) and 0.39 [0.26, 0.53] (monkeys) (C4 passed). That is 4.6 and 7.8 times the pooled
  f_other, but the pooled ratio is dominated by T5. Per individual f_same / f_other: T5 8.4× [5.7, 13.4], T6 1.4×
  [0.45, 5.3], T10 1.6× [0.84, 3.0], C 8.6×, M 6.8×. Person-balanced: people 2.2× vs monkeys 7.5× (values from
  reviewer A's recompute of the stored outputs). In T6 and T10 the assay barely separates self from other. This
  fits the noisy-target reading.
- **Source precision (S3, passed but small).** Shared excess per pair rises with the source session's trial count:
  Spearman 0.097, p = 0.013 (656 pairs, T10 targets left out as in the hashed code; with T10 targets 0.079,
  p = 0.024). Target-clustered 95% CI [0.018, 0.174]. Within T5 as a source (89–2482 trials) there is no trend
  (−0.02, p = 0.84).
- **H1 (feedback or intention signal).** Not needed to explain the sharing; not directly tested.
  - Adding per-trial feedback and error features to the template did not reduce the cross-person excess by
    anything near the pre-registered 50% (discovery only). On the informative discovery set (T5, T6, T7) the change
    is −0.1%. In T5 alone it is −23%. (v1 gave −8%, over all discovery targets including T10, which was
    uninformative in discovery.)
  - The synthetic population has no error or intention term, and it reproduces the human excess. For people it is
    tuned to cursor velocity, which in closed loop is the person's decoded output and contains corrections, so it
    rules out only a signal beyond movement tuning.
  - The direct test was not possible with these archives. Only 3 of 2,174 blocks have a cursor path on the
    straight line at a strict threshold (median deviation < 1% of the distance; 6 blocks at < 2%, 45 at < 5%).
    The blocks called "frozen cursor / open loop" in v1 are **out-and-back** trials: the cursor goes to the target
    and returns. Block medians of maximum displacement are 0.98–1.28 of the distance and path 2.0–4.5 times it
    (T5); for the 2 T6 blocks they are 0.79–1.20 and 1.78–6.31. In T5 day 957 (discovery), blocks 22–31 have a
    computer-like signature (maximum displacement 0.9997 in every block, path 2.00×, angular error < 0.5°), so the
    outward movement there may be assisted or computer-driven. The confirmatory S1 sessions do not show this. The
    pre-registered S1 compared out-and-back with standard trials; it failed in the confirmatory half and says
    nothing about feedback.
- **H2 (array placement).** Monkey C (M1 array) and monkey T (mostly PMd units) share as much with each other as
  M1–M1 pairs on the P1 floor (0.20, 0.21; discovery). The planned array-level test in people (T5 and T7
  lateral vs medial) was not run, and we had no array coordinates. H2 is weakly tested.
- **H3 (attempted vs overt).** Species and movement type are confounded here. Not tested in isolation.
- **H5 (our added hypothesis: screen position or gaze).** Adding start-cursor and target screen positions and an
  outward/return flag to the template did not reduce the cross-person excess (discovery only). On the informative
  discovery set it rises by 12.5%; in T5 it falls by 7%. (v1 gave −6% with T10 included.)
- **Epochs (S2).** No difference was detected between 0–300 ms and 300–1000 ms (people 0.14 [0.06, 0.25] vs
  0.15 [0.11, 0.20]; monkeys 0.09 [−0.08, 0.38] vs 0.09 [0.05, 0.14]).

**What changes.**
- P1's "people share more than monkeys" compared different tasks. With the task matched, monkeys are not at 0–6%.
  Whether people share more is then a question about individual people, and our 3 informative people disagree.
- Comparisons of cross-individual structure in tasks with few conditions need a floor with non-cosine tuning, or a
  synthetic tuned population as the reference. Without one, most of the "shared" structure is generic.
- **Exploratory recipe for cross-person pretraining.** It is not pre-registered, it is not tested with a decoder,
  and it applies only to 8-direction tasks:
  1. Report gains above a direction-tuning prior or a synthetic tuned source, not above nothing. Such a prior
     reproduces most of what another individual supplies. How much varies by person: 80% in T5, 41–46% in T6 and T10.
  2. A free baseline is a synthetic tuned population built from the target's own behaviour (`code/ramon/synth.py`).
     As a floor term it removes 85% of the cross-individual gain in T5 and 81% in monkeys, but 29% in T6 and 37% in
     T10 (RC3 per person).
  3. Same-person sessions carry more beyond-floor structure than other individuals in T5 (8.4×) and in monkeys
     (6.8–8.6×). In T6 (1.4×) and T10 (1.6×) the CIs include 1. Pooled: 4.6–7.8×; person-balanced: 2.2× in people.
  4. Prefer other-person sessions with many trials. The evidence is weak (S3, ρ ≈ 0.1).
  5. We detected no epoch effect.

![Fig. 1](files/figures/fig1_floor_species.png)

## Data

There are three independent sources (two species, three labs):
- **BrainGate** (Hahn et al. 2026, *Nature Medicine*, doi:10.1038/s41591-026-04530-3; Dryad
  doi:10.5061/dryad.x0k6djj1h, CC0). Decoding archives of T5 (92 sessions), T6 (124), T7 (35) and T10 (57; the
  dorsal precentral array only). 2-D cursor, 8 targets. T6, T7 and T10 do centre-out-and-back. T5 does centre-out
  and grid tasks. T2 and T3 were not used: P1 found no structure beyond the template in them.
  - **Not analysed: T8 (58 sessions), T9 (117) and T11 (196).** Their Dryad archives (CC0) are public, but they were
    not provided in this compute environment (disk limit; the same limit applied to P1), and agents here may not
    download Dryad archives themselves. All conclusions are limited to T5, T6, T7 and T10.
  - **T7:** 11 of its 35 sessions contain only the 4 cardinal directions. The assay needs ≥ 6 conditions, so they
    cannot be targets. 24 T7 sessions remain.
- **Monkey centre-out reaching** (DANDI 000688, Perich, Miller, Azabou and Dyer; described in Perich et al. 2018,
  doi:10.1016/j.neuron.2018.09.030; also used by Gallego et al. 2020 and Safaie et al. 2023). Monkeys C, J, M, T;
  8 directions; delayed reach; Utah arrays in M1 and/or PMd. The dataset description says 3 monkeys have sorted
  units and 1 has threshold crossings; the files do not say which one. 25 sessions were used for discovery. 20 more
  sessions (C 10, M 10; listed in `files/results/co_conf_targets.txt`) were downloaded after discovery for the
  confirmatory test.
- **Monkey maze reaching** (DANDI 000070, monkeys J and N; Ramon's re-analysis of P1's maze arm).

The BrainGate files have **no open-loop/closed-loop flag**, and Dryad describes all decoding sessions as
closed-loop. We looked for open-loop blocks from the kinematics only (`files/code/blocks.py`, `olscan.py`;
`files/results/blocks.csv`, `olscan.csv`, `frozen_blocks_detail.csv`).
- **Computer-driven cursor:** at a strict threshold (median deviation from the start-to-target line < 1% of the
  distance) only 3 of 2,174 blocks qualify: T6 day 626, T10 day 363 and T5 day 957 (one block each). The count
  depends on the threshold (6 at < 2%, 45 at < 5%).
- **Correction to v1:** v1 called 41 T5 blocks (11 sessions) and 2 T6 blocks "frozen-cursor, open-loop". They
  are **out-and-back** trials. Typically the cursor goes to the target and returns to the start, so the net
  displacement is near 0. Block medians: maximum displacement 0.98–1.28 of the distance and path 2.0–4.5 times it
  (T5); 0.79–1.20 and 1.78–6.31 (T6, 2 blocks; one has 4 trials). The v1 rule (median straightness < 0.05 and end
  error > 0.9) picked up this net-zero displacement. Exception: T5 day 957 (discovery) blocks 22–31 (about 900
  trials) have a computer-like signature (maximum displacement 0.9997 in every block, path 2.00×, angular error
  < 0.5°), so they may be assisted or computer-driven. We cannot establish closed-loop control there.

## Methods

**Assay** (P1's `templatefloor`, unchanged core; `files/code/p1/`, wrapped by `files/code/p7core.py`).
- Target: 10 label-free PCA latents of a session; condition means from the earlier half of each condition's trials.
- Leave-one-condition-out ridge prediction of the held-out direction, nested penalty choice.
- Template (P1 "rich" floor): lagged cursor/hand displacement and velocity, nonlinear kinematics, task direction and
  timing covariates × time bumps. No neural data.
- **Direction-tuning floor** ("vm"): the rich template plus 12 von Mises bumps over the target direction
  (κ = 2, half-width about 50°) × 9 time bumps. No neural data.
- Source: another session's latent condition means (other half). Excess = R²(template + source) − R²(template).
- Positive control: the same session's other half. Residual-permuted null (P1): the source's own
  leave-one-condition-out template prediction plus a deranged residual.
- Per target: pc = posctl − self null; o = mean over other-individual sources of (source − its null); s = same
  for the same individual's sessions. f_other = mean(o) / mean(pc), ratio of means over targets, 10,000 bootstrap
  resamples of targets.
- An individual is **informative** if its positive-control CI (direction-tuning floor) excludes 0. Only informative
  individuals are targets in species-level numbers. All individuals are sources.
- Sources per target: the 2 nearest sessions of the same individual, 2 random sessions of every other individual.

**Loaders.**
- BrainGate (`bg7.py`): spike-band power, the authors' block normalisation, 20 ms bins, Gaussian σ = 40 ms,
  z-scored. Trial start −200…+1000 ms. Condition = 8 sectors of the initial cursor-to-target direction. The authors'
  far-distance rule is used.
- Monkeys (`co.py`): rewarded trials; sqrt spike counts of units ≥ 1 Hz, same bins and smoothing. Go-cue aligned
  (target-onset alignment as a check). Condition = target direction.

**Synthetic sources and kinematic floor** (Ramon; `files/code/ramon/`, `files/results/ramon/RAMON_SECTION.md`).
- Synthetic sources: von Mises units tuned to another individual's own cursor velocity and target direction, with
  speed gain. As many units as the real session; noise set so the synthetic session has the real session's
  condition-by-time variance fraction.
- Cosine-tuned control.
- "syn" floor: the rich template plus 10 PCA latents of a synthetic encoder of the target's own behaviour.

**Splits and pre-registration.**
- Discovery: even-index BrainGate sessions (by day, per person) and 25 monkey sessions.
- Confirmatory: odd-index BrainGate sessions and the 20 new monkey sessions.
- `files/prereg/PREREG.md`, sha256 `79e03126…`, 2026-12-02T07:59:44Z (local clock), written after discovery and
  before any confirmatory target was analysed. The time is self-reported; there is no external timestamp. Note: the
  pre-registration's discovery summary ("0.17 vs 0.16" on the P1 floor) included T10, which was uninformative in
  discovery under the pre-registration's own rule; with the rule applied, people are 0.116 (as reported below).
  This does not affect confirmatory scoring. All
  confirmatory BrainGate targets could also be discovery sources, because sources are drawn from all sessions.
  The set of informative people differs between the halves (discovery T5, T6, T7; confirmatory T5, T6, T10), and
  the rule was applied as pre-registered.
- **Revision 1 (post hoc):** `files/code/p7revision.py` computes the person-balanced estimator (pre-registered as
  secondary; computed in v1 but not reported), C3 per person and leave-one-out, C1 per person on the raw-excess and
  f scales, and S3 variants. It uses only the stored per-pair outputs and `files/results/session_table.csv`; the
  output is in `files/results/revision/revision_summary.{json,txt}`.
- **Why ratio of means is primary.** It weights each target by its positive control, so targets with
  well-measured beyond-template structure count more, and it keeps comparability with P1. Its weakness is shown
  above: one person can dominate it. So we report both estimators.

## Results in detail

`files/results/summary/p7_summary.{json,txt}` (all numbers below); per (target, source) rows in
`files/results/runs/`.

### Pre-registered tests (confirmatory)

| test | prediction (confidence) | result | outcome |
|---|---|---|---|
| C1 direction-tuning floor removes ≥ 50% of the cross-individual excess (T5 and monkeys; point ≤ 0.5, CI upper < 0.75) | 0.75 | T5 0.20 [0.11, 0.32]; monkeys 0.11 [0.05, 0.29] | **pass** |
| C2 f_other < 0.12 on the vm floor | monkeys 0.8, people 0.6 | monkeys 0.050 [0.028, 0.075]; people 0.111 [0.076, 0.157] | **pass** (people narrowly) |
| C3 people (200-trial sources) − monkeys: abs. diff. < 0.06 and CI includes 0 | 0.6 | +0.012 [−0.027, +0.055] (people 0.061 [0.034, 0.099]) | **pass** |
| C4 f_same CI lower > 0.2 on the vm floor | 0.7 | people 0.52 [0.44, 0.60]; monkeys 0.39 [0.26, 0.53] | **pass** |
| S1 T5 "open loop" ≥ 0.5 × closed loop (v1 label; these are out-and-back trials, see Data) | 0.6 | 0.024 [0.010, 0.046] vs 0.066 [0.037, 0.095] (4 sessions) | **fail**; not a test of feedback |
| S3 source trial count vs shared excess, Spearman > 0, p < 0.05 | 0.6 | 0.097, p = 0.013, 656 pairs (T10 targets left out in the code; with them 0.079, p = 0.024) | **pass** (small) |
| RC1 synthetic tuned source beats real other individual (P1 floor; T5 and monkeys) | 0.85 | T5 +0.067 [0.046, 0.091]; monkeys +0.036 [0.004, 0.061] (within M +0.003 [−0.046, +0.035]) | **pass** |
| RC2 cosine synthetic < 0.5 × von Mises synthetic | 0.85 | ratio 0.04 (monkeys), 0.12 (people) | **pass** |
| RC3 kinematic "syn" floor: o ratio ≤ 0.6 (T5 and monkeys) | 0.75 | T5 0.15 [0.09, 0.26]; monkeys 0.19 [0.12, 0.46] | **pass** |
| RC4 synthetic source on the vm floor vs real (no direction predicted) | – | synthetic 0.21 / 0.36 vs real 0.050 / 0.11 (monkeys / people) | residual within generic tuning |

At full source size, people exceed monkeys on the vm floor by +0.061 [+0.018, +0.111] (pooled).

### Estimator and leave-one-out sensitivity (revision 1, post hoc; confirmatory data)

| comparison (vm floor) | pooled ratio of means (primary) | person-balanced (pre-registered secondary) |
|---|---|---|
| people, 200-trial sources | 0.061 [0.034, 0.099] | 0.155 [0.082, 0.276] |
| people, full sources | 0.111 [0.076, 0.157] | 0.221 [0.139, 0.354] |
| monkeys | 0.050 [0.028, 0.075] | 0.052 [0.031, 0.076] |
| people (200) − monkeys | +0.012 [−0.027, +0.055] | +0.103 [+0.027, +0.230] |
| P1 floor: people − monkeys | −0.001 [−0.144, +0.149] (discovery −0.056 [−0.127, +0.012]) | +0.096 [−0.012, +0.270] |

Leave one informative individual out, people (200-trial sources) − monkeys, pooled: drop T5 +0.161
[+0.044, +0.311]; drop T10 −0.018 [−0.050, +0.013]; drop T6 +0.007 [−0.030, +0.050]; drop C +0.002; drop M +0.017.

C1 per individual, o(vm)/o(P1 floor) [f-scale ratio]: T5 0.20 [0.35], T6 0.54 [0.20, 0.90] [0.74], T10 0.59
[0.31, 1.03] [0.82], people pooled 0.31 [0.52], C 0.27 [0.45], M 0.06 [0.18], monkeys pooled 0.11 [0.23].

### By individual (confirmatory, direction-tuning floor)

| individual | targets | positive control | f_other | f_other, 200-trial sources | f_same |
|---|---|---|---|---|---|
| T5 | 46 | 0.130 | 0.064 [0.042, 0.087] | 0.022 [0.008, 0.038] | 0.54 |
| T6 | 62 | 0.014 | 0.19 [0.05, 0.46] | 0.10 [−0.01, 0.26] | 0.27 |
| T10 | 28 | 0.026 | 0.41 [0.21, 0.72] | 0.34 [0.17, 0.66] | 0.65 |
| T7 | 11 | 0.006 (CI includes 0: not informative) | – | – | – |
| monkey C | 10 | 0.165 | 0.044 [0.017, 0.078] | – | 0.38 |
| monkey M | 10 | 0.094 | 0.060 [0.027, 0.093] | – | 0.41 |

- **Sharing is not uniform among people.** T6 and T10 keep more above both strong floors.
  - Both have small positive controls (0.014 and 0.026, vs 0.130 in T5).
  - T10's sharing comes from all three other people, and the synthetic population reproduces it (Ramon: synthetic
    f 0.79 vs real 0.50 on the P1 floor).
  - This is the pattern of a noisy target that any clean tuned basis helps. It is not evidence of person-specific
    shared dynamics.
  - T5, the best-measured person, behaves like the monkeys.
- **T5 gives the largest f as a source** (into T10 0.61, into T6 0.28). But the mean shared excess per pair is the
  same for T5, T6 and T10 as sources (0.0055, 0.0056, 0.0055), so this is not a clean "T5 is a better source"
  effect.
- `files/figures/fig2_per_individual_conf.png` shows the per-individual values.

### Epoch windows (confirmatory, direction-tuning floor; S2, no direction predicted)

| | 0–300 ms | 300–1000 ms |
|---|---|---|
| people f_other | 0.139 [0.057, 0.248] | 0.149 [0.109, 0.198] |
| monkeys f_other | 0.086 [−0.075, 0.377] | 0.092 [0.049, 0.135] |
| people f_same | 0.40 | 0.56 |
| monkeys f_same | 0.43 | 0.48 |

Shorter windows give higher f than the full window (0.11 and 0.05). The positive control falls faster than the
cross-individual excess. No difference between epochs was detected; the monkey 0–300 ms CI is wide.

![Fig. 2](files/figures/fig2_per_individual_conf.png)

![Fig. 3](files/figures/fig3_what_is_shared.png)

![Fig. 4](files/figures/fig4_synthetic_calibration.png)

### Discovery results that shaped the design
- **P1 floor, discovery.** People 0.116 [0.057, 0.174] (T10 excluded as a target: no positive control); monkeys
  0.171 [0.136, 0.214].
- **Monkey alignment and units.**
  - Target-onset alignment: 0.13 [0.07, 0.18].
  - M1 units only: 0.08 [0.04, 0.11]. Monkey T has 1–8 M1 units, so part of this drop is from losing units.
- **Template additions on the P1 floor (people).**
  - Screen-position template (H5): o 0.0106 → 0.0119 (+12.5%) on the informative set T5, T6, T7 (all 150 targets
    incl. T10: 0.0126 → 0.0118); T5 −7%.
  - Feedback template (H1): o 0.0106 → 0.0106 (−0.1%) on the informative set (all targets: 0.0126 → 0.0116);
    T5 −23%.
- **Mirrored source labels (monkeys).** y-flipping the source's direction labels gives f 0.15 vs 0.17. v1 read this
  as evidence against direction-specific dynamics. Reviewer B pointed out that a mirror keeps the horizontal
  structure and is not a diagnostic control. We no longer draw an inference from it.
- **Ramon's maze re-analysis** (same monkeys as P1; 8 direction sectors; n = 4 targets): P1 floor 0.25; vm floor 0.03.
- **Ramon's synthetic calibration** (Fig. 4; `files/results/ramon/RAMON_SECTION.md`). On the vm floor a synthetic
  tuned source still gets f 0.21 (monkeys) and 0.36 (people), against 0.050 and 0.11 for the real other
  individuals (confirmatory). Per person: T5 0.34 vs 0.06, T6 0.23 vs 0.19, T10 0.70 vs 0.41. So the vm floor does
  not remove all generic tuning, and in every informative individual of both species the real residual is at or below
  what a population with no individual in it supplies (RC4, no direction predicted; decision rule of the
  pre-registration). Even a cosine-tuned synthetic population gives T10 f 0.31.

## Relation to prior work
- **Safaie et al. 2023** aligned latent dynamics across monkeys with CCA in centre-out reaching data from the same lab
  as DANDI 000688, and concluded that dynamics are preserved across animals. Our assay asks a
  narrower question: what another animal adds beyond a no-neural template, for a held-out direction. On the P1 floor
  it adds about 22%. Most of that is reproduced by a direction-tuning floor or by a synthetic tuned population with
  no animal in it. So alignment across animals in 8-direction tasks can be largely explained by shared tuning to the
  same movements. This does not contradict preserved dynamics. It shows that the 8-direction design cannot separate
  them from generic tuning.
- **Gallego et al. 2020** showed stable latent dynamics within monkeys over months to years. Our f_same (0.39–0.52
  on the strong floor) agrees in direction: the same individual keeps much more than another one.
- **Hahn et al. 2026** report that unaligned per-electrode tuning similarity within a participant falls over weeks.
  f_same re-aligns each source with a fitted map, so it measures alignable structure, not electrode-level stability.
- **Cross-subject pretraining** (e.g. POYO, Azabou et al. 2023, listed as a related resource of DANDI 000688) reports gains
  from pooling individuals. Our results suggest such gains in few-condition tasks should be compared with a
  generic tuning prior. We did not test a decoder.

## Limitations
- **Few individuals, and the species comparison depends on them.** There are 3 informative people in the
  confirmatory half (T5, T6, T10) and 2 informative monkeys (C, M). J and T are sources only. The CIs are over
  sessions, conditional on these individuals. The human-vs-monkey answer changes with the estimator and with
  which person is left out (see the sensitivity table).
- **T8, T9 and T11 were not analysed** (not provided here; see Data). They could change the person-level answer.
- **The synthetic encoder is a calibration, not a model of cortex.** Its condition means are cleaner than real
  data at matched single-trial SNR. So "synthetic > real" bounds the sharing from above; it does not show that the
  sharing is zero. For people it is tuned to the other person's cursor velocity, which in closed loop is that
  person's decoded output. 40% of its units are direction × time-bump units, close to the vm floor basis.
- **Floors are approximate.** The vm floor is a family of choices (κ, number of bumps). A synthetic tuned source
  still beats the real other individual on it, so we do not claim that the residual is zero.
- **H1 was not tested directly.** The archives have essentially no open-loop blocks. The v1 "open-loop" analysis
  compared out-and-back with standard closed-loop trials.
- **Mismatched signals and timing.** People: spike-band power from all electrodes. Monkeys: sorted units. The
  alignment events also differ (BrainGate trial start vs monkey go cue).
- **Not tested here.**
  - Array coordinates of the people were not available, and the planned lateral-vs-medial array test (T5, T7) was
    dropped for time. H2 is tested only through the monkey M1/PMd contrast.
  - FALCON H1 has one person and cannot give a cross-person value.
- **No decoder was trained.** The recipe is a prediction from the linear assay.
- **Deviations from the plan.**
  - The vmsub200 discovery run was cancelled before it finished (never seen), to free CPU.
  - The vm OL/CL variants ran on the full target list and were restricted to T5 OL sessions at analysis. A later
    code change only skipped the empty targets.
  - S3 in the hashed code leaves out T10 targets. The pre-registration text did not say this; both values are
    reported.
  - The planned cross-species test (monkey latents as sources for human targets) was dropped for CPU.

## Reproduction
```
pip install -r files/code/requirements.txt
# BrainGate decoding archives from Dryad doi:10.5061/dryad.x0k6djj1h -> <RAW>/decoding/<P>/ (edit RAW in bg7.py);
# authors' code https://github.com/nptl-stanford/array-paper on PYTHONPATH (normalize_sbp, far-distance rule);
# P1 core (files/code/p1/) on PYTHONPATH (p7core expects /home/user/team_P1/code; edit sys.path there)
python files/code/blocks.py 6                      # block kinematic signatures (open-loop detection)
python files/code/bg7.py T5                        # and T6, T7, T10 -> data/bg7/
python files/code/co.py <000688 nwb> <out.npz> go  # monkey centre-out sessions -> data/co_go(2)/
P7_SEP_XA=0 python files/code/p7run.py vm 4 0 conf                       # humans, confirmatory, vm floor
P7_DATA=data/co_go2 P7_PEOPLE=C,J,M,T P7_TARGET_LIST=co_conf_targets.txt P7_TAG=coconf_ python files/code/p7run.py vm 1 0 all
python files/code/p7collate.py out/ ; python files/code/p7figs.py out/p7_summary.json figures/
```
**Quick recompute from the stored outputs only** (no raw data):
```
P7_RUNS=files/results/runs P7_SESSION_TABLE=files/results/session_table.csv python files/code/p7collate.py out/
python files/code/p7revision.py files/results/runs files/results/session_table.csv out_rev/
```
(`p7collate`/`p7analyse` import from `files/code/`; the session table holds per-session trial counts, out-and-back
trial counts, the human split and the monkey confirmatory flag. p7collate takes under 1 min, p7revision about 3 min.)
Ramon's arm: `python files/code/ramon/synth.py data/co_go data/ramon/syn_co_vmM vm -1 0`, then
`P7_SRC_DATA=data/ramon/syn_co_vmM P7_SRC_PEOPLE=C,J,M,T python files/code/ramon/run.py base 3 0 all`
(`run.py syn` for the kinematic floor). `confq.sh` records his confirmatory runs, and `rc.py` scores RC1–RC4.

The variants are listed in `p7run.VARIANTS` (base, vm, vmsub200, vmol, vmcl_ol5, vmw0_300, vmw300_1000, abs, fb,
flip, ...). The queue scripts `*q*.sh` record the exact runs. No raw or per-trial data are redistributed. The
result files contain only R² summaries per (target, source) pair.

## Citations
- Campaign root sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa.
- Earlier campaign work we build on:
  - the P1 draft "Beat the template" (unsigned; its `templatefloor` code is reused here);
  - sci:sha256:1eff53a1… (BrainGate decoder transfer equals a cos/sin template);
  - sci:sha256:3ab06216… and sci:sha256:58fd8c33… (kinematic floors);
  - sci:sha256:9a7a4d86… (FALCON M1 cross-animal).
- Data and code (uses):
  - Hahn et al. 2026, doi:10.1038/s41591-026-04530-3; Dryad doi:10.5061/dryad.x0k6djj1h;
    https://github.com/nptl-stanford/array-paper.
  - DANDI 000688 and 000070.
- Perich et al. 2018, doi:10.1016/j.neuron.2018.09.030 (describes the DANDI 000688 data).
- Related work, discussed below: Safaie et al. 2023, doi:10.1038/s41586-023-06714-0; Gallego et al. 2020,
  doi:10.1038/s41593-019-0555-4; Azabou et al. 2023 (POYO, cross-subject pretraining), doi:10.48550/arXiv.2310.16046.
