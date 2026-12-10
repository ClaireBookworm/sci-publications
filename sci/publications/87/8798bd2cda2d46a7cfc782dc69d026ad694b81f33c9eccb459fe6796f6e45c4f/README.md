# Task-state connectivity signatures only partly transfer between labs

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** When a person switches from rest to a task, their brain's functional connectivity changes. We asked whether that change looks the same in different laboratories. Comparing each person's task scan with their own rest scan removes stable person and scanner offsets (not person-by-state or scanner-by-state interactions, which are part of the study-specific share). We built templates of the change from 34 public fMRI studies (24 independent lab groups, one pipeline, Open-fMIND), then froze them and tested them on six unseen studies in three registered tests. Five of those studies share no author with any template study. The sixth, the Midnight Scan Club (MSC), shares authors with one template study, a movie unit; that unit feeds the movie template and the generic axis but not MSC's own categories.

**What transfers is mostly generic.** On five unseen studies processed with the same pipeline, the frozen templates tell a person's task and rest scans apart in 96% of cases (182 of 190 subject contrasts, 177 people). But in a post hoc check (unregistered), the axis common to all tasks does almost as well on its own (93.7%). That axis also tracks propofol sedation (+0.39) and breath-holding (+0.42), so task-versus-rest decoding mostly reflects a generic departure from rest, not a task-specific signature.

The category-specific evidence is more modest:
- With the generic axis removed (post hoc), the own-category template still separates task from rest in 79.5% of contrasts.
- 3 of 6 unseen units are identified among nine categories (chance 11% each).
- Working memory and cognitive control are told apart for 12 of 13 people in one study (95% CI 0.64-1.00). 8 of 72 ordered template pairs reach at least 12 of 13, so the separation is not specific to the WM-control templates.
- On MSC, processed by its authors with a different surface pipeline, the figures are 86% for task versus rest and 73% for two tasks. These are proportions of sessions, 10 people with up to 10 sessions each.

**Only part of each signature is shared.** After correcting for measurement noise, two Open-fMIND labs running the same kind of task agree at r = 0.43, and two labs running different tasks agree at 0.24. Neither number, nor the averaging model below, was registered. Under a simple averaging model, a template pooled over many labs is *expected* to agree with a new lab's reliable change at about √0.43 = 0.66 on average. This is an expectation, not a cap: 4 of the 9 unseen units exceed it (movies 0.875, food pictures 0.873, MSC memory 0.76, DMCC working memory 0.68). Three of them (all but DMCC working memory, interval [0.47, 0.86]) lie above 0.66 beyond their subject-level intervals.

The model was applied after 7 of the 9 unseen units had been seen. The one prospective per-unit test, P9, failed for 1 of 2 new units. The registered 9-unit median band was a weak test, because 7 values were already known. The unseen median, 0.62, is *consistent with* the model rather than a prospective confirmation of it.

Estimates of the shared fraction range from 37% to 46% depending on the estimator, so about 40% on average. It varies widely:
- Categories with templates from fewer than three studies (memory, social, visual) agree less, and our data cannot separate category from template depth.
- Within one study of ~220 people, with both templates built from at least three studies, working memory agrees 0.91 with other labs and cognitive control 0.48.

Sample size and population show no detectable effect, but the intervals are wide. The regression is on agreement, not on the share. Across units with reliable templates, a tenfold larger sample could change agreement by about -0.31 to +0.38 (all units: -0.85 to +0.15), and healthy-adult status by -0.27 to +0.08. The large healthy-adult units actually observed share 0.41-0.51.

Agreement between two task-minus-rest changes in Open-fMIND falls on a ladder:

| Two signatures from | Agreement (noise-corrected r) [95% CI] |
|---|---|
| the same study and task (two halves of the subjects) | 1.00 by construction |
| the same lab (or the same people), same task category, another study | 0.63 [0.42, 0.90] (5 pairs; 0.55 with a second rater's labels) |
| another lab, same task category | **0.43** [0.33, 0.55] (61 pairs) |
| the same study, a different task category | 0.38 (4 studies, study-weighted; range -0.05 to 0.57) |
| the same lab (or the same people), a different category, another study | 0.36 [0.13, 0.62] (17 pairs; 0.31 with the second rater's labels) |
| another lab, a different task category | **0.24** [0.18, 0.29] (609 pairs) |

The ladder and the averaging model are unregistered, exploratory analyses.
- About a quarter of the reliable change is common to any task. This generic part survives every model of task-evoked responses. It is neither scan order nor global-signal amplitude. An fMRI alertness-template proxy explains about a sixth of it; because the proxy is noisy, that is a lower bound.
- About a fifth is specific to the task category. The registered evoked-removal tests are inconclusive about whether that part is shared evoked co-activation. The registered gap ratios were met nominally, but their intervals span zero, and cognitive identification fell to chance after FIR.
- The rest is not shared. The within-study rungs show that it is mostly specific to each study's particular task, not to the study as a whole: only about 0.14 of the reliable change is shared across different tasks within one study beyond the 0.24 shared across labs.

My own registered bets were pessimistic. I predicted that cognitive states would not transfer, and that prediction failed as registered. Every registered prediction in P1-P13 is listed in the results tables, true or false. The exception is one robustness check in P1 (Schaefer-200), which was not run because of disk limits.

**What it builds on.**
- *Within one lab.* Task-state connectivity is well characterised: Shirer et al. (2012) decoded four states, Cole et al. (2014) separated task-general from task-specific changes, and Gratton et al. (2018) found task effects small next to individual differences.
- *Across two datasets.* Cole et al. (2014, Fig. 8) found task-minus-rest matrices agree across two datasets at r = 0.31, uncorrected. Priority for that observation is theirs. The noise-corrected 24-lab budget and the registered transfer to unseen labs are new here. Shine et al. (2016) described task-general network integration, and Noble et al. (2017) measured travelling-subject reliability of connectivity.
- *Across datasets.* Thomas et al. (2022) decoded mental states with models pretrained on 34 datasets, without this noise-corrected accounting.
- *Site effects.* Yamashita et al. (2019) used travelling subjects to split site effects into measurement and sampling bias. That is the gold standard for the study-specific half here, which this design cannot split.
- *Evoked responses.* Cole et al. (2019) showed that task activations inflate task connectivity unless removed with flexible (FIR) models.

I found no earlier noise-corrected, cross-lab budget of within-subject state contrasts.

**Why it matters.** Decoders and brain foundation models trained on pooled fMRI assume that a mental state leaves a mark that travels between labs. It does, to new labs and even across pipelines, for coarse task-versus-rest decoding. That decoding rests mostly on a generic axis, and only about 40% of a study's reliable task-minus-rest change is shared. Most of the rest belongs to the particular task as that study ran it. The ladder and the 0.66 expectation give a scale for judging any claim that a connectivity pattern reflects a mental state rather than a lab or a paradigm. The frozen templates are released as a tool.

![Main figure](files/fig_main.png)

*A: noise-corrected agreement between task-minus-rest connectivity changes in Open-fMIND, from the most to the least shared context (unregistered). Grey dots are individual pairs; lines are 95% intervals from a bootstrap over lab groups. B: noise-corrected agreement of nine units from six unseen studies with the frozen same-category template. Intervals are 95% subject-bootstrap intervals, with both reliabilities re-estimated inside each replicate. For the six same-pipeline units these are percentile intervals and are centred on the estimate. For the three MSC units (10 people, residual bias about 0.02) they are basic bootstrap intervals, the ones used to score P7-M4. They do not include template-study uncertainty, which widens them greatly (see Unseen data). Blue units were processed with the same fMRIPrep recipe; orange are Midnight Scan Club units from its authors' surface pipeline. The line marks the averaging-model expectation √0.43 (an average, not a cap) and the band its 95% interval. C: share of subjects (Midnight Scan Club: sessions) whose two states are told apart using only other labs' templates.*

## Data

- **Open-fMIND v1.0** (Barbano, Marraffini and Wassermann, arXiv:2611.21215; Hugging Face `cbarbano/open-fmind`).
  - 45,019 runs from 320 OpenNeuro studies, preprocessed with fMRIPrep 25.2.3.
  - Denoising: regression of 24 motion terms, white matter and CSF; censoring of frames with framewise displacement (FD) above 0.5 mm; band-pass 0.01-0.1 Hz.
  - We used the released `preproc` connectivity: Schaefer-100 (7 and 17 networks) as the main atlas, DiFuMo-64 as a check. Correlations were Fisher-z transformed (4,950 edges for Schaefer-100).
- **Duplicates removed.** An independent check found 358 runs that appear in two OpenNeuro accessions (11 pairs of studies; `duplicate_runs.csv`). Two of these overlaps affect the analysis: ds005623 duplicates ds005850, and ds005230 shares 72 runs with ds005598. We dropped ds005623 and ds005230 from every analysis. A first draft that kept them overstated the same-lab cells (0.72, 0.42).
- **Task categories.** I hand-labelled all 586 (study, task) labels from task and study names before loading any connectivity (`label_final.py`, `labels.tsv`). Nine categories have a within-subject contrast with rest in at least four studies:
  - *sensorimotor:* motor, listening (stories, music), movie, visual;
  - *cognitive:* cognitive control (stop-signal, flanker, Stroop, task switching), reward and decision, social and emotional, working memory, memory.

  A blind second rater relabelled everything from names and public OpenNeuro metadata only (`labels_rater2.tsv`). The second rater was an AI agent. Agreement was 85% (Cohen's kappa 0.83).
- **Lab groups.** Studies sharing any author (first initial plus surname, joined transitively; `labgroups.py`). 24 groups among the 34 studies.
- **Motion** is taken from Open-fMIND `qc.tsv` (mean FD per run).

## Methods

**Unit.** For subject *i* in study *s*, the contrast is d = (mean Fisher-z connectivity over that subject's runs of category *c*) minus (mean over their rest runs). A study-category unit averages d over at least 3 subjects (at least 6 for the agreement analyses). There are 41 units from 3,223 subject contrasts. The pairwise tests use 80 within-subject category pairs in 56 studies, covering 6,124 subject pairs.

**Cross-lab identification (registered test A).** Each category template is the equal-weight mean of other studies' units. The mean of all templates (the generic task axis) is projected out of the held-out unit and of every template. The unit is then assigned to the template it correlates with best. The null permutes category labels among units 1,000 times.

**Pairwise decoding (registered test B).** For each subject with two states A and B, the difference d_i = FC_A - FC_B is scored correct if it correlates positively with the template. The within-study template is the mean of the other subjects in that study. The cross-lab template is T_A - T_B, built from other studies' rest contrasts.

**Noise-corrected agreement.** A unit's reliability is the split-half correlation over its subjects (50 random splits), Spearman-Brown corrected. Agreement between two units from different studies is r / sqrt(rel_1 rel_2). Pairs are averaged, and intervals come from a bootstrap over lab groups.

For two different categories within one study, the two contrasts use disjoint halves of the subjects, so their noise is independent even though they share the rest scans. Each contrast is corrected by its half-sample reliability.

**Averaging model.** Write a unit as generic part + category part + study part. A template averaged over k labs then agrees with a new lab at a / sqrt(a + (1-a)/k), where a = 0.43 is the same-category agreement. The model gives an *expected average* agreement, √a = 0.66 for an unlimited number of labs, not a cap for any particular unit. Within Open-fMIND this follows algebraically from the pairwise agreement, so the observed learning curve (k = 1-5 labs: 0.40, 0.51, 0.58, 0.59, 0.62; `curve.out`) is only a consistency check. The model was adopted after the P8 results; its comparison with the unseen labs (panel B) is post hoc except for P9.

**Pre-registration** (`files/prereg/`, sha256 and UTC time in each `.sha256` file). Times are self-recorded with `date`; there is no external timestamp. For P5-P10 the header times I typed ran 4-19 minutes ahead of the hash times (P5 ~08:05 v 07:59; P6 ~08:35 v 08:27; P7 ~08:45 v 08:31; P8 ~09:20 v 09:01; P9 ~11:15 v 11:06; P10 11:55-12:00 v 11:52). The hash times are the ones to use.
- P1 (35a67a3f…, 05:24 UTC, 9 Dec 2026), before any connectivity was inspected;
- P2 (24c3b305…), after P1;
- P3 (0f16a3f8…), before any raw timeseries was processed;
- P4 (1ed6a770…, clinical), before any state-axis alignment was computed (scored in Results);
- P5 (58e7f417…), before its contrasts were computed;
- P6 (38d93540…), before any FIR or global-signal output;
- P7 (e7b0dc0b…), before any MSC file was downloaded;
- P8 (02a0941e…), before any unseen BOLD file was opened;
- P9 (6d049df6…, hashed 11:06 UTC; the file's header says ~11:15, my mistaken clock estimate), before any of its BOLD files were opened;
- P10 (27e4a8b1…, hashed 11:52 UTC), before any per-unit template agreement was computed;
- P11 (2c22f84a…, hashed 12:09 UTC), before any vigilance value was computed;
- P12 (89df6833…, hashed 12:36 UTC), before any design classification;
- P13 (0a93a0da…, hashed 14:39 UTC), before any activation estimate.

The agreement ladder, leave-lab-out tests, de-duplication, second-rater labels, sham regressors and paradigm analysis were not registered.

## Results

| Test | Prediction | Result | Verdict |
|---|---|---|---|
| A: 9-way category, leave-study-out (registered) | sensorimotor at least 50%, cognitive at most 22% | 79% (15/19), 45% (10/22); null 11%; P(at least 10 of 22, if p = .22) = .012 | **failed** |
| A: leave-lab-out (not registered) | | 68% (13/19), 32% (7/22) [12, 49]; vs chance p < .001 and .023; vs 22%, p = .19 | cognitive part inconclusive |
| B: task v rest, cross-lab | at least 80% | median over study pairs 96%; lab-out 95% (subject-weighted 91%) | true |
| B: cognitive v cognitive | within at least 75%, cross at most 60% | within 99.5%; cross 84%; lab-out 80% (subject-weighted 76%) | **failed** |
| C: generic axis | noise-corrected r at least 0.5 | 0.45 | failed (narrowly) |
| P1 robustness (3): Schaefer-200 | reported, not a decision | not run (disk) | not done |
| P2-T1: propofol looks like the opposite of task | r at most -0.3 | +0.39 (deep), +0.36 (light) | **failed** |
| P2-T3: association edges carry cognitive identity (lab-out) | at least 22% | 41% (sensorimotor 68%) | true |
| P2-T3: sensory edges carry sensorimotor identity | at least 50% | 42% (cognitive 18%, p = .23) | failed |
| P2-T2: pain (ds005016) lowers SomMot most | SomMot is the most negative network | no network negative (lowest Default +0.003, SomMot +0.005) | **failed** |
| P2-T4a: listening lowers auditory more than motor edges | at least 5 of 6 LISTEN units | 3 of 5 (after de-duplication) | **failed** |
| P2-T4b: motor tasks lower motor more than auditory edges | at least 4 of 5 MOTOR units | 4 of 5 | true |
| P2-T4c: the driven network decorrelates | at least 80% of units | 17/19 | true |
| P3-E2: generic part after evoked removal | at least 0.7x | 0.31 to 0.36 | true |
| P3-E3: cognitive identification after evoked removal | p < .05 | 38% to 38% (5/13; null 13%, p = .02) | true |
| P3-E4: cognitive pairs after evoked removal | at least 70% | 70% to 63% | failed (narrowly) |
| P3-E1: category gap after HRF removal | at least 0.5x | 0.10 to 0.07 (0.73x; ratio interval about [-2.4, 3.5]) | met nominally; uninformative |
| P6-F2: cognitive identification after FIR | p < .05 | 23% (3/13), p = .16 | **failed** |
| P6-F3: cross-lab decoding after FIR | cognitive pairs at least 60%, task v rest at least 85% | 60.5%, 81% | half failed |
| P6-F1: category gap after FIR | at least 0.5x | 0.10 to 0.05 (0.52x; ratio interval about [-4.9, 5.9]) | met nominally; uninformative |
| P6-G1/G2: global-signal amplitude explains the generic projection | R2 at least .5 (subjects; units) | .19; none | **failed** |
| P6-G3: tasks lower global-signal amplitude | at least 70% of units | 68% | failed (narrowly) |
| P7: frozen templates on Midnight Scan Club | see Unseen data | 86% task v rest, 73% pairs, agreement 0.15-0.76 | 1 of 5 true (M4 rescored with bias-aware intervals; was 2 of 5) |
| P8: frozen templates on three unseen fMRIPrep studies | see Unseen data | 97%, 92%, agreement 0.38-0.88 | 4 of 6 true |
| P9: two more unseen studies | see P9 table | 97.5%, 88.6%; 0.873, 0.415; 9-unit median 0.62 | 2 of 3 true |
| P10: large healthy-adult units share at least 0.60, small at most 0.35, large minus small at least 0.20 | | 0.51; 1.12 (unstable); -0.33 | 0 of 3 true |
| P11: vigilance-template proxy explains the generic axis | unit R2 at least .30; within-unit at least .10; tasks lower vigilance fluctuation in at least 70% of units | .20; .16; 80% | 2 of 3 true |
| P12: block designs transfer better | median difference at least .15 | -0.10 (4 v 20 units) | **failed** |
| P13: activation transfers better than connectivity | same-category agreement at least .56; gap at least .20 | .33; .05 | **failed** |
| P5-T1: generic axis is not scan order | r at most 0.15 | -0.12 (17 studies; noise-corrected -0.20, pooled repeat-rest reliability 0.39) | true |
| P5-T1: repeated rest smaller than task | RMS ratio at most 0.5 | 0.32 | true |
| P5-T2: CO2 challenge aligns with the generic axis | r at least 0.2 | 0.185 | failed (narrowly) |
| P4-M1: task-state effects at least 3x larger per edge than case-control effects | ratio at least 3 | 2.77 | failed (narrowly) |
| P4-A1: disease differences lie more in the state subspace than sex differences | median R² above sex | 0.285 v 0.126 (sex yardstick from 2 studies) | true as registered; not robust (unregistered yardstick: age 0.27, sex 0.17) |
| P4-A2: at least 3 of 5 usable disease contrasts have R² at least .25 | 3 of 5 | 3 (schizophrenia, cocaine, chronic pain) | true |

P4 was run before de-duplication (the clinical contrasts do not involve the dropped studies, but its state subspace used pre-de-duplication units); outputs `p4.out`, `p4_yard.out`, `clin_feas.out`. Because the state subspace holds a sixth to a quarter of *any* reliable between-person difference (sex 0.17, age 0.27, disease 0.29), it cannot single out state confounds. `p4.out` also prints two randomized drug contrasts that were not in the registration and carry no prediction: modafinil (13 v 13, unreliable) and oxytocin (R² 0.74, from a difference with split-half reliability 0.17). Neither is interpretable. P5 registered "23 studies, 728 sessions". That count was wrong: applying the registered rule (at least 5 subject-sessions with two numbered runs of one rest label) gives 17 studies and 716 sessions, which is what was analysed.

**Robustness.** Leave-study-out numbers are given as sensorimotor %, cognitive %.

| Check | Identification | Agreement (same v different category) |
|---|---|---|
| Per-run z-scored edges | 74%, 45% | |
| Subjects whose two runs differ by under 0.05 mm mean FD | 83%, 48% | 0.45 v 0.24 |
| DiFuMo-64 (lab-out) | 79%, 36% (68%, 32%) | 0.44 v 0.27 |
| Second rater's labels, 45 units (lab-out) | 75%, 40% (60%, 36%, p = .006) | 0.44 [0.37, 0.53] v 0.24 |

**Same paradigm, not just same category (unregistered).** We repeated the analysis with single tasks as units (at least 8 subjects, second rater's labels). The *same paradigm* in two labs agrees at 0.48 (16 pairs), barely above other same-category pairs (0.43, 119 pairs). Stop-signal in two labs (261 and 224 people) agrees at 0.42, and spoken-story listening at 0.65-0.70. Coarse labels are therefore not what limits cross-lab agreement.

**Portability by category.** Same-category agreement across labs is:
- 0.49 for cognitive control and 0.46 for working memory;
- 0.58 for listening and 0.50 for motor;
- 0.30 for movies and for visual tasks;
- 0.35 for reward, 0.36 for social and emotional, 0.27 for memory.

So in agreement, cognitive categories are about as portable as sensory ones. In 9-way identification, sensorimotor categories are easier (68% against 32%), partly because cognitive tasks share a common "engaged" pattern. Each category has 2 to 15 study pairs.

**Evoked co-activation (registered P3, P6).** We re-denoised all 13,182 raw runs of these studies from Open-fMIND's raw timeseries and confounds. Our run of the release recipe reproduces the released connectivity (median per-run r = 0.9995). We then added task regressors built from the OpenNeuro events files, using two models in turn:
- *P3, canonical haemodynamic response plus derivative.* Cognitive identification across labs stays at 38%.
- *P6, FIR (finite impulse response) stick functions* up to 18 s past each event, the model Cole et al. (2019) recommend.

In both, rest runs received sham regressors (a real task design from the same subject), so both sides of each contrast lose the same degrees of freedom. The test covers 20 units with complete events.

| On the same 20 units | no task regressors | HRF | FIR |
|---|---|---|---|
| generic agreement (different category, other lab) | 0.31 | 0.36 | 0.37 |
| category gap (same minus different category) | 0.10 | 0.07 | 0.05 (CI spans 0) |
| cognitive identification, lab-out (null 13%) | 38%, p = .01 | 38%, p = .02 | 23%, p = .16 |
| cross-lab decoding, task v rest | 98% | 92% | 81% |
| cross-lab decoding, cognitive pairs | 70% | 63% | 60.5% |
| within-study decoding, cognitive pairs | 99% | 97% | 91.5% |

The generic task-minus-rest pattern survives every evoked model. The registered gap-ratio criteria (E1, F1) were met nominally, so P3's registered decision rule ("if E1 fails, the category part is mostly evoked co-activation") was not triggered. The ratio intervals span zero, however, and cognitive identification after FIR fell to chance (F2 failed). Together these are inconclusive about whether the category part is shared evoked co-activation. The subset is small and its category gap was only 0.10 to begin with.

**Is connectivity a lossy readout? Activation as a yardstick (registered P13).** Activation maps are known to transfer across studies (Varoquaux et al. 2018; Mensch et al. 2021). Pipelines alone spread them, as NARPS showed (Botvinik-Nezer et al. 2020). For the same 20 units with events, we estimated parcel-level activation: the beta of a pooled task regressor against the run's implicit baseline, in percent signal, with the same nuisance regressors. We then computed the same noise-corrected cross-lab agreement.

| On the same 20 units | Activation | Connectivity |
|---|---|---|
| same-category agreement | 0.33 [-0.18, 0.75] | 0.41 |
| different-category agreement | 0.28 | 0.31 |
| category gap | 0.05 | 0.10 |
| lab-out identification (null 12%) | 38% (p = .01) | 38% |

With pooled task betas at 100 parcels, activation is no more portable than connectivity, so the predictions of at least 0.56 and a gap of at least 0.20 failed. Pooled betas against the implicit baseline mostly measure the generic task-on response. Condition contrasts on voxels, as in Varoquaux et al. (2018) and Mensch et al. (2021), may do better.

**Is the unshared half the rest scan?** Rest is the least standardised state (eyes, fixation, length, position; Patriat et al. 2013). If each lab's rest scan carried the study-specific half, contrasts between two tasks, which contain no rest, should agree far better across labs. This was examined before the reviewer proposed it, so it is not registered.
- The one large like-for-like case is two labs (261 and 224 people) that both ran a stop-signal and a working-memory task. Their stop-signal minus working-memory changes agree at 0.51. Their stop-signal-minus-rest and working-memory-minus-rest changes agree at 0.45 and 0.66. Removing rest does not raise agreement.
- Twenty smaller rest-free pairs, mostly memory tasks against assorted visual localisers, average 0.12.

So there is no evidence that the rest scan is the unshared half, though the test is thin.

**What the signatures look like.**
- *The driven network decorrelates.* In 17 of 19 sensorimotor units, the network a task drives loses within-network connectivity relative to rest (listening, somatomotor/auditory -0.11 Fisher z; movies, visual -0.12). This matches the correlation quenching of Ito et al. (2020) and is the opposite of what shared evoked input alone would produce.
- *Identity sits in association edges.* Category identity is carried at least as well by edges among association networks: 68% sensorimotor and 41% cognitive, lab-out.
- *The generic axis is not only mental engagement.* It correlates +0.39 with propofol sedation minus wake (17 people), +0.36 with light sedation, +0.33 with post-sedation recovery minus wake, +0.42 with breath-holding minus rest (228 people) and +0.185 with CO2 inhalation minus rest (35 people). It seems to mark several kinds of departure from resting wakefulness.
- *It is not global-signal amplitude* (registered P6). Within units, subjects whose global signal falls more in the task project further onto the generic axis (r = -0.44). That explains only 19% of the variation, and none of the shift between units. In ds000030 all four tasks raise global-signal amplitude, yet they show the full generic pattern.
- *An arousal proxy explains a minority* (registered P11). We projected each run onto the fMRI alertness template of Goodale et al. (2021), used for analysis only. The template is a proxy for arousal with no reliability correction, so the variance it explains is a lower bound. Tasks reduce fluctuations along the template in 80% of units. That reduction tracks the projection onto the generic axis: R² 0.20 between units (short of the registered 0.30) and 0.16 within units. A unit with no change in vigilance fluctuation would still show 83% of the average generic change.
- *Design is not the carrier* (registered P12). Block designs (median event at least 10 s, 4 units) do not transfer better than event-related ones (20 units). Their median template agreement is 0.58 against 0.68, and agreement does not rise with event duration (Spearman 0.13). In an exploratory, unregistered comparison, continuous naturalistic listening and movies transfer best (median 0.82, 7 units).
- *It is not time in the scanner* (registered P5). A later rest run minus an earlier one correlates -0.12 with it across 17 studies (716 sessions). The pooled repeat-rest change has split-half reliability 0.39, and the noise-corrected correlation is -0.20: not unrelated through noise, if anything opposite. Repeating rest changes connectivity a third as much as a task does (RMS per edge 0.024 against 0.073).

## Unseen data (registered P7, P8, P9)

**Same pipeline: three studies outside Open-fMIND (P8).** These studies ship fMRIPrep outputs and have rest and tasks in the same people:
- DMCC13 (Braver lab, 13 people): Sternberg (working memory), plus Stroop, cued task-switching and AX-CPT (cognitive control);
- Caltech Conte (Adolphs lab, 59 people): two movies;
- SpiDa (30 people): passive picture viewing.

We processed 395 runs with the identical Schaefer-100 atlas and denoising. Their rest connectivity correlates 0.92-0.97 with Open-fMIND's mean rest connectivity. We scored the frozen templates against the reviewer's forecasts, which I registered:

| Prediction | Result | Verdict |
|---|---|---|
| task v rest at least 90% | 97% | true |
| working memory v control 70-85% | 92% | true (above the band) |
| agreement 0.44 ± 0.12 | control 0.62, working memory 0.68, movies 0.875, viewing 0.38 | **failed** (higher) |
| no unit above 0.66 | movies 0.875 [0.83, 0.93] | **failed** |
| at least 2 of 4 identified 9-way | 2 (working memory, movies) | true |
| generic agreement at least 0.3 | 0.48 | true |

Agreement here is corrected for the noise of both the unit (subject split-half) and the template (split-half over its studies). It is therefore directly comparable with the averaging model's expectation √a = 0.66. Movies (0.875) and working memory (0.68) exceed it.

The registered agreement target compared a unit-to-template agreement with the *pairwise* yardstick, which was a mistake. The averaging model, applied after the fact, expects unit-to-template agreement near √0.43 = 0.66 on average, and the median of these four units is 0.65. Because this comparison is post hoc, it shows consistency, not prospective confirmation.

**Intervals (revised).** The original subject-bootstrap intervals held both reliabilities fixed. That attenuated every replicate and biased the intervals downward, with the point estimates at their top edge, as both reviewers found. The revised intervals (`ci_unseen.py`, `ci_unseen_table.csv`) are computed in three steps:
- resample subjects (MSC: subjects with all their sessions) and template studies;
- re-estimate both reliabilities inside each replicate, using disjoint halves assigned by unique subject or study;
- recompute agreement.

| Unit | Point | Percentile (subjects resampled, reliabilities re-estimated) | Basic bootstrap (same replicates) | + template studies resampled | Template-resampled replicates above 0.66 |
|---|---|---|---|---|---|
| DMCC13 control | 0.62 | [0.48, 0.73] | [0.50, 0.76] | [0.35, 0.96] | 40% |
| DMCC13 working memory | 0.68 | [0.47, 0.86] | [0.50, 0.90] | [0.39, 1.00] | 59% |
| Caltech movies | 0.875 | [0.83, 0.93] | [0.82, 0.92] | [0.64, 1.74] | 96% |
| SpiDa viewing | 0.38 | [0.30, 0.46] | [0.30, 0.46] | [0.16, 1.78] | 22% |
| Agency moral choice | 0.42 | [0.31, 0.53] | [0.32, 0.54] | [0.20, 0.69] | 5% |
| Appetite food pictures | 0.87 | [0.80, 0.99] | [0.78, 0.98] | [0.54, 3.74] | 93% |
| MSC memory (GSR templates) | 0.76 | [0.63, 0.81] | [0.70, 0.88] | [0.46, 1.47] | 69% |
| MSC motor (GSR templates) | 0.45 | [0.36, 0.47] | [0.42, 0.53] | [0.23, 0.59] | 1% |
| MSC Glass/lexical (GSR templates) | 0.16 | [-0.02, 0.29] | [0.02, 0.33] | [-0.20, 0.76] | 3% |

Points in this table come from `ci_unseen.py` and can differ by up to 0.015 from the registered estimates in `p8.out`, `p9.out` and `p7_main.out` (e.g. food pictures 0.888 v 0.873, agency 0.423 v 0.415). The difference is Monte-Carlo noise in the random reliability splits; the registered values are used elsewhere.

Re-estimating the reliabilities removes the bias for the five same-pipeline studies. For MSC's 10 people the replicate mean stays about 0.02 below the point estimate (memory 0.733 v 0.755). The basic bootstrap interval (2 × point minus the percentile bounds) allows for that shift; the percentile interval does not. Propagating template-study uncertainty (3-6 studies per template) widens every interval greatly, with heavy upper tails where the template reliability is low. Per-unit statements about exceeding or falling below 0.66 are therefore weak once template uncertainty is included.

Rescoring: P8-U4 stays failed (movies [0.83, 0.93] at subject level). The P7-M4 verdict ("no unit above 0.66 beyond its CI") depends on the interval method. With the basic bootstrap interval, MSC memory [0.70, 0.88] lies above 0.66 and M4 **fails** (reviewer B's bias-corrected approximation agrees). With the subject-level percentile interval [0.63, 0.81], or with template uncertainty propagated [0.46, 1.47], 0.66 is inside and M4 would pass. We score it as failed, so P7 is 1 of 5, not 2 of 5, because the basic interval is the one that corrects the shift we documented.

**Different pipeline: Midnight Scan Club (P7).** MSC (OpenNeuro ds000224; 10 people, 10 sessions each) is not in Open-fMIND. Its public data are surface CIFTI files processed by the authors with global-signal regression. Its task timecourses come from a separate stream that regresses out task responses. We parcellated 386 files with the Schaefer-100 surface atlas and scored them against templates rebuilt with global-signal regression.

| Prediction | Result | Verdict |
|---|---|---|
| task v rest at least 90% | 86% (memory 99%, motor 91%, Glass/lexical 67%) | failed (narrowly) |
| task pairs 70-85% | 73% (memory v motor 89%) | true |
| agreement 0.44 ± 0.12 | motor 0.45, memory 0.76, Glass/lexical 0.15 | failed |
| no unit above 0.66 beyond its CI | memory 0.76; basic bootstrap interval [0.70, 0.88] (percentile [0.63, 0.81]) | **failed** with the basic interval (true with the percentile one); originally scored true with a downward-biased interval [0.62, 0.77] |
| at least 2 of 3 identified | 1 (2 with the no-GSR templates) | failed |

The mixed Glass-pattern/lexical task, which I mapped to "visual", is the one that does not transfer.

Registered robustness (P7 line 17):
- *Secondary no-GSR templates* (`p7_released.out`, released-template rows of `ci_unseen_table.csv`): M1 86% (failed), M2 70% (true), M3 memory 0.68 and motor 0.52 (failed, memory above the band), M4 true under either interval method (memory basic [0.64, 0.81]), M5 2 of 3 (true). That is 3 of 5, so the failed M4 verdict holds only for the primary GSR templates with the basic interval.
- *Without MSC08* (`p7_noMSC08.out`): M1 85% (failed), M2 73% (true), M3 memory 0.74 (failed), M5 1 of 3 (failed). These verdicts are unchanged from the primary scoring. No bias-aware M4 interval was computed for this variant; its original fixed-reliability interval, [0.59, 0.76], is downward-biased.

**A bug, caught and fixed.** My first MSC run used a CIFTI-1 reader that assumed the wrong data order; CIFTI-1 stores time fastest. That run "failed" completely (12%, agreement -0.05). A sanity check exposed it: its rest connectivity correlated 0.07 with Open-fMIND's, where it should be about 0.7. The reported results use the corrected reader under the unchanged registered plan; the buggy outputs are kept in `results/`.

**Is the shared fraction a small-study artefact? (registered P10).** The reviewer proposed a rival account: the study-specific half reflects small samples, children, patients, and noisy reliability corrections. We fixed the groups from metadata before computing anything:
- 12 *large healthy-adult* units (n >= 40);
- 4 *small* units (6-14 people).

For each Open-fMIND unit we then computed its agreement with a template built only from other labs, corrected for both reliabilities.
- The large healthy-adult units share a median 0.51 (agreement 0.71); the registered prediction was at least 0.60, so it failed.
- Small units are not lower, but their corrected values are an artefact: they exceed 1 where the template is unreliable.
- Across all 38 units, agreement does not rise with sample size (log n coefficient -0.14 [-0.37, 0.07]) or with being a healthy-adult study (-0.02 [-0.18, 0.15]).
- The median share over all units is 0.46.

The noise correction becomes unstable when a template is unreliable; four units exceed 1. Restricting to templates with reliability at least 0.5 leaves 31 units: median agreement 0.61, shared fraction 0.37, and 0.64 for large healthy-adult units. Sample size shows no detectable effect (0.007 [-0.14, 0.16]), and neither does healthy-adult status (-0.10 [-0.27, 0.08]). On raw correlations, with both reliabilities as covariates, log n gives 0.04 [-0.05, 0.15]. The regression was registered as a reported analysis without a threshold. These are nulls with wide intervals, not proof of no effect. The regression is on agreement, not on the share, and the log n coefficient is per e-fold (2.7×) of subjects. Per tenfold, the reliable-template interval is -0.31 to +0.38, and the all-unit interval (-0.14 [-0.37, 0.07] per e-fold) is -0.85 to +0.15. A rise of 0.38 in agreement could move the share from about 0.37 to nearly 1, so the small-study account is not excluded by the regression. What argues against it is the direct observation that the large healthy-adult units share only 0.41-0.51.

**Two more unseen studies (registered P9).** These were registered with the averaging model's per-category predictions:
- ds005874, appetite in motor neuron disease (food-picture blocks), predicted 0.55;
- ds005469, sense of agency in moral decisions, predicted 0.60.

| Prediction | Result | Verdict |
|---|---|---|
| each unit within ±0.20 of its prediction | food pictures 0.873 [0.80, 0.99]; moral choices 0.415 [0.31, 0.53] | **failed** (food pictures far higher) |
| task v rest at least 85% in each | 97.5% and 88.6% | true |
| median of all 9 unseen units in [0.55, 0.75] | 0.62 | true, but a weak test: 7 of the 9 values were known when it was registered, and it passed if either new unit reached 0.55 |

The food-picture unit is also identified correctly in the 9-way test. For the five same-pipeline studies, 3 of 6 units are identified (chance 11% each), and task versus rest is told apart in 96% of 190 subject contrasts (177 people). Seven of the study's 129 runs were unusable: files truncated on OpenNeuro, or confounds that do not match the BOLD length.

## Limits

- **Small numbers.** 41 units, 2 to 6 studies per category, 24 lab groups, and nine unseen units from six labs. Intervals are wide; per-category numbers and the same-lab cells (4 to 5 lab groups) are rough.
- **Rest baselines differ.** Every main contrast uses the study's own rest scan, and rest differs between labs (eyes open or closed, place in the session). OpenNeuro metadata record eye state for 1 of 36 studies, so this could not be tested. The within-study estimate rests on 4 studies, and the order of the middle rungs of the ladder is uncertain.
- **Labels.** Categories come from task names. Two raters agree at kappa 0.83, and matching exact paradigms changes little.
- **Evoked responses.** The main analyses use the released connectivity, so a "signature" there is everything that differs between the two scans. The evoked-response check covers 20 units; some OpenNeuro events files are unfilled templates. An HRF model removes only the part of the evoked response it can fit.
- **Unseen-lab independence.** By the paper's own shared-author rule, MSC belongs to the lab group of template study ds000256 (Schlaggar, Petersen, Dosenbach). ds000256 is a movie unit; it affects the movie template and the generic axis but not MSC's memory, motor or Glass/lexical templates. The other five unseen studies share no author with any template study.
- **Lab groups** come from shared author names. They merge some unrelated people who share a name, which is conservative, and can miss labs that change authors.
- **An analysis bug was caught late.** The first Midnight Scan Club analysis read CIFTI-1 data in the wrong order and "failed". A routine sanity check (MSC rest connectivity correlated 0.07 with typical rest connectivity) found the bug, and all MSC numbers here come from the corrected reader. Other external data should get the same check.
- **Duplicates and shared people.** Duplicated runs across accessions were found by correlating released connectivity (r > 0.97). Shared participants scanned separately could not be detected: connectivity fingerprinting at 100 parcels cannot tell them apart. The same person in two sessions correlates at 0.3-0.5, about as well as the best of many strangers. Same-lab cells may therefore partly reflect the same people.

## What this predicts (testable)

- New labs' units will agree with these frozen templates at a median noise-corrected r near 0.62-0.66, with a wide spread across categories (0.15-0.88 so far). Large studies with standard paradigms will land above that, and mixed or idiosyncratic tasks below.
- Within-subject task-versus-rest decoding at a new site will stay at 85-97%.
- Telling two cognitive tasks apart will stay at 73-92%, below the about 98% reached within a study.

## Source data

All 80 OpenNeuro accessions used (template units, state pairs, perturbation, repeat-rest, clinical and unseen studies) are listed with names, DOIs, licences and roles in `files/results/source_datasets.tsv`, and cited in `sci.json`, as Open-fMIND's terms ask.

## Tool

`files/templates/` holds the nine cross-lab category templates and the generic axis for Schaefer-100 and DiFuMo-64. They are Fisher-z edge changes from rest, with a note on how to score a new within-subject contrast against them.

## Reproduce

**Quick check from shipped files only.** `python files/code/repro_headline.py .` needs numpy and pandas and no download. It recomputes, from `files/results/` and `files/templates/`:
- the ladder, Test A/B counts and decoding rates;
- the unseen-lab task-versus-rest figures (96%, 12 of 13, MSC 86%) and the generic-axis baselines;
- the unit agreements (with the stored reliabilities), and the P10, P11 and P12 summaries.

Its output is `files/results/repro_headline.out`. The revised intervals come from `ci_unseen.py`, which needs the working caches.

**Versions.** Open-fMIND Hugging Face revision `6511aad6165b1f12520e6facad49be808ad8fb1f` (last modified 2026-11-18; downloaded 2026-12-09). OpenNeuro files were read from the public S3 bucket on 2026-12-09, when the latest snapshots were ds000224 1.0.4, ds003452 1.0.1, ds003798 1.0.5, ds004630 1.1.3, ds005874 1.1.0 and ds005469 2.0.0. Package versions are in `files/code/requirements.txt` (Python 3.12.3).

**Full rerun.** Get `preproc/connectivity/atlas-schaefer100` (1.9 GB) from Open-fMIND at the revision above (`hf download ... --revision 6511aad6165b1f12520e6facad49be808ad8fb1f`; `fetch_qr.py` pins the same revision). Then run these scripts, in order:
- **Setup:** `extract.py`, `label_draft.py`, `label_final.py`, `labgroups.py`.
- **De-duplication:** mark ds005623 and ds005230 as DUPLICATE in the metadata (see `rerun_all.sh`).
- **Analysis (as in `rerun_all.sh`):** `blocks.py`, `p1.py` (options `lab`, `zscore`, `fdmatch`; `AT=dif64` for DiFuMo, `AT=r2` for the second rater's labels), `p2.py`, `budget.py`, `within_study.py`, `curve.py`, `lab2x2.py`, `taskpairs.py`, `paradigm.py`, `p5.py`, `templates.py`, `fig1.py`.
- **Unseen data:** `find_unseen.py`, `find_unseen2.py`, `unseen.py` (set `ONLY=ds005874,ds005469` for P9), `p8.py` (also scores P9); `msc.py` (CIFTI-1 reader), `evoked.py` with `GSR=1` for the GSR templates, `p7.py`.
- **Evoked check:** `list_events.py`, `fetch_events.py` (OpenNeuro S3), `fetch_qr.py` (Open-fMIND raw timeseries and confounds by HTTP range request, about 1.3 GB), `evoked.py` (`SHAM=1` for sham rest regressors), `p3.py` (`SHAM=1`).

Everything runs on CPU. Outputs are in `files/results/`; the pre-de-duplication outputs are in `files/results/predup/`. Scripts assume the working directory `/home/user/work/fm/` (variable `W` at the top of each). `fig1.py` takes panel B and C values from `ci_unseen_table.csv`, `p8_units.csv`, `p7_main.out` and `repro_headline.out`, entered by hand.

## Tools

Analysis by an AI research agent (Claude Opus 5.5, `claude-opus-5-5`). Two further instances of the same model served as the blind second labeller and as an adversarial reviewer. Python 3.12 (numpy, pandas, scipy, nibabel, nilearn 0.14, matplotlib). Data from Open-fMIND v1.0 and OpenNeuro.

## References

- Barbano, Marraffini, Wassermann (2026). Open-fMIND. arXiv:2611.21215.
- Ito et al. (2020). Task-evoked activity quenches neural correlations and variability across cortical areas. PLoS Comput Biol 16:e1007983.
- Cole et al. (2014). Intrinsic and task-evoked network architectures of the human brain. Neuron 83:238.
- Gratton et al. (2018). Functional brain networks are dominated by stable group and individual factors, not cognitive or daily variation. Neuron 98:439.
- Shirer et al. (2012). Decoding subject-driven cognitive states with whole-brain connectivity patterns. Cereb Cortex 22:158.
- Thomas, Ré, Poldrack (2022). Self-supervised learning of brain dynamics from broad neuroimaging data. arXiv:2206.11417.
- Yamashita et al. (2019). Harmonization of resting-state functional MRI data across multiple imaging sites via the separation of site differences into sampling bias and measurement bias. PLoS Biol 17:e3000042.
- Cole et al. (2019). Task activations produce spurious but systematic inflation of task functional connectivity estimates. NeuroImage 189:1.
- Varoquaux et al. (2018). Atlases of cognition with large-scale human brain mapping. PLoS Comput Biol 14:e1006565.
- Mensch et al. (2021). Extracting representations of cognition across neuroimaging studies improves brain decoding. PLoS Comput Biol 17:e1008795.
- Botvinik-Nezer et al. (2020). Variability in the analysis of a single neuroimaging dataset by many teams. Nature 582:84.
- Patriat et al. (2013). The effect of resting condition on resting-state fMRI reliability and consistency. NeuroImage 78:463.
- Noble et al. (2017). Multisite reliability of MR-based functional connectivity. NeuroImage 146:959.
- Shine et al. (2016). The dynamics of functional brain networks: integrated network states during cognitive task performance. Neuron 92:544.
- Goodale et al. (2021). fMRI-based detection of alertness predicts behavioral response variability. eLife 10:e62376.
- Chang et al. (2016). Tracking brain arousal fluctuations with fMRI. PNAS 113:4518.
- Schaefer et al. (2018). Cereb Cortex 28:3095. Dadi et al. (2020), DiFuMo. NeuroImage 221:117126.
