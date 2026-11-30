# In an exploratory TR-matched re-analysis of 96 OpenNeuro fMRI studies, tasks lowered within-salience and raised salience-default coupling versus rest in both halves; no family effect was detected

**Main finding.** When a person does a task in the scanner and the task run and the rest run use the same
sampling period (TR), the salience network couples less within itself and more with the default network
(and, less clearly, the somatomotor network couples more with the default network), compared with the
same person's rest run (functional connectivity after global-signal regression, GSR). This change appeared independently in
both halves of the data: discovery split-half d = 0.68; the discovery direction scored in held-out
confirmation projects d = 0.45 (p = 0.006, 41 projects); the confirmation direction scored in discovery
d = 0.49 (p = 0.003, 41 projects). Shorter signal autocorrelation and lower within-region coherence
(voxels of a region fluctuating less together) were clear in the confirmation projects (d = -0.50 and
-0.54) but only weak, non-significant trends with the same sign in discovery (d = -0.20 and -0.14). The
nominal task family (working memory, cognitive control, reward, emotion, memory, language, movies, motor
tasks and others) was not detected as a factor (family ANOVA p = 0.14 to 0.91, low power).

**Why it matters.** Many labs compare task runs with rest runs. These results show one task-general
change in network coupling that appears across many labs, scanners and task types, and they show that a
sampling-period mismatch between task and rest runs, which is common in public data, creates much larger
false differences in amplitude and autocorrelation.

**Status of the evidence (read first).** Our pre-registered confirmation used a 110-feature composite axis
and passed (r = 0.58, d = 0.99, p = 2e-8). An independent review then found that in 14 discovery studies
task and rest runs had different TRs, which biases amplitude and autocorrelation after resampling to 1 s.
With TR-matched contrasts only, the composite did **not** replicate (d = -0.03), because its amplitude
part reverses between halves. The TR rule and the group-level scoring were chosen after the confirmation
data were seen, so every TR-matched result here is exploratory and needs a new confirmation. Within that
analysis, the GSR-FC change is the only one that holds in both directions between halves; four
pre-registered core features also stay Holm-significant under TR matching.

Leaf: `task-space` (tree A: A4a, task label only; tree B: cortex; tree C: conditional).
Campaign: A4 the condition (sci:sha256:b9c348bdcde7a7154ce74f8527918569cdfdc5085fc9ae6b82787d2496b9097f).

![TR-matched task-minus-rest changes](files/figures/fig1_tr_matched.png)

*Figure 1. Task minus rest in the same people, task and rest runs with the same TR. Left and middle:
change in functional connectivity (FC) between and within 7 cortical networks after global-signal
regression (GSR), discovery (41 projects) and confirmation (41 projects). Right: lag-4 s autocorrelation
and within-region coherence per network (95% CI over projects).*

## Terms

- **Run-level statistics**: numbers from one 180-s window of a run, without event timing: amplitude
  (standard deviation), autocorrelation at 1 s and 4 s lag, correlation between regions (FC), within-region
  coherence, global-signal amplitude.
- **Within-region coherence**: log SD of the region-mean signal minus log mean SD of its voxels. It is
  high when the voxels of a region fluctuate together.
- **Contrast**: task-run value minus the same person's rest-run value, divided by a robust scale
  (1.4826 x median absolute deviation, from discovery data).
- **Unit**: one study and one task family (mean over the study's people and task labels of that family).
  **Project**: linked studies (same lab, protocol or distinctive task label), kept on one side of the split.
- **Discovery direction**: the mean unit profile of the discovery projects; a **score** is a profile
  projected on that direction (positive = same direction as in discovery).
- **TR-matched**: the task run and all rest runs of the person have the same acquired TR (<= 3.5 s).

## Prior expectation

From HCP-based work (Cole et al. 2014; Shine et al. 2016; Ito et al. 2020; Zhang et al. 2020) we expected
a small task-general change in FC and lower variability in tasks, and stronger differences between
families that differ in sensory input or motor output than between families that differ only in the
cognitive construct. We did not know whether a task-general pattern holds across many labs, scanners and
TRs with minimal preprocessing, or whether any nominal family has a profile that repeats in other labs.

## Results

### 1. Pre-registered confirmation (run once, as planned)

Discovery: 60 people, 58 studies, 50 projects. Confirmation: 60 people, 57 studies, 45 projects, all
contrasts (TR-matched or not). Tests and reference quantities were frozen and hashed before any
confirmation data were downloaded (`files/protocol/`).

| Test | Result | Verdict |
|---|---|---|
| H1 composite axis reappears | r = 0.58 (95% CI 0.29 to 0.71) | pass (later found TR-confounded) |
| H2 confirmation tasks move along it | d = 0.99, t(44) = 6.64, p = 1.9e-8 | pass (later found TR-confounded) |
| H3 8 core features keep their sign | 7 of 8; 5 Holm-significant | pass |
| H4 overt-response tasks move further | coefficient -0.55, p = 0.79 | fail |
| H5 second-minus-first rest is not on the task side | -0.68 vs 1.66, p = 1.2e-6 | pass |
| H6 rest-to-rest drift replicates | r = 0.48 (CI -0.12 to 0.69); amplitude p = 0.14 | fail |
| H7 family profiles beyond the axis | T = 0.048, p = 0.23; centroid accuracy 0 of 11 | not detected |

### 2. Post-review re-analysis with TR-matched contrasts (exploratory)

Discovery 47 people, 45 studies, 41 projects; confirmation 53 people, 51 studies, 41 projects. For each
pre-defined feature group, the direction was estimated in TR-matched discovery data only and the
confirmation projects were scored on it (forward test). We then checked the group inside discovery
(split-half, and the confirmation direction scored on discovery projects: reverse test). d uses the SD
over projects (ddof = 1).

| Feature group | n | r, D vs C (95% CI) | forward d (p) | inside discovery |
|---|---|---|---|---|
| FC after GSR | 28 | 0.46 (0.13 to 0.63) | 0.45 (0.006) | split-half d 0.68 (5th pct 0.46); reverse d 0.49 (p = 0.003) |
| autocorrelation (lag 1 s and 4 s) | 23 | 0.75 (0.27 to 0.83) | 0.58 (0.0006) | mean contrast d -0.20 (p = 0.22); reverse d 0.14 (p = 0.38) |
| within-region coherence | 7 | 0.58 (-0.11 to 0.84) | 0.65 (0.00015) | mean contrast d -0.14 (p = 0.39); reverse d 0.16 (p = 0.30) |
| raw FC | 28 | 0.50 (-0.06 to 0.78) | -0.11 (0.47) | |
| amplitude | 17 | 0.36 (0.19 to 0.51) | -0.28 (0.08) | |
| global (global-signal amplitude and share, mean FC with and without GSR, WM, CSF, frame change) | 7 | -0.42 (-0.82 to 0.12) | -0.28 (0.08) | |
| all 110 (composite) | 110 | 0.28 (-0.01 to 0.56) | -0.03 (0.87) | |

With Holm correction over the 6 groups, the forward test passes for FC after GSR, autocorrelation and
coherence. Only FC after GSR is also supported inside discovery; autocorrelation and coherence are
confirmation-side effects whose sign matches a weak, non-significant discovery trend (mean confirmation
contrast d = -0.50, p = 0.003, and d = -0.54, p = 0.001).

![Replication by feature group](files/figures/fig2_group_replication.png)

*Figure 2. Confirmation effect size on the discovery direction for each feature group (95% CI), with
all contrasts (grey, the pre-registered sample) and with TR-matched contrasts only (blue). Amplitude and
the composite change sign when TR mismatches are removed.*

Pre-registered core features under TR matching (confirmation means, robust z; raw change in brackets;
two-sided p): within-salience FC after GSR -0.56 (-0.060 Fisher z, p < 0.001), salience-default +0.36
(+0.030, p = 0.017), somatomotor-default +0.32 (+0.023, p = 0.027), lag-1 autocorrelation in the control
network -0.48 (-0.020, p = 0.007) and default network -0.50 (-0.023, p = 0.013). 7 of 8 keep the
discovery sign; 4 are Holm-significant with the pre-registered one-sided tests. In discovery these
features were selected, so their discovery p-values (within-salience 0.002, salience-default < 0.001) are
selection-sample values. Exploratory, confirmation only: lag-4 s autocorrelation fell in all 7 networks
(-0.05 to -0.11; p <= 0.007 in 6 networks, 0.075 in the limbic network), and within-region coherence fell in
all 7 networks (p < 0.05 in 6; -0.024 to -0.051 log10 units, that is 5 to 11% lower region-mean SD relative
to voxel SD).

Robustness (confirmation, TR-matched, forward d for FC after GSR, autocorrelation, coherence): removing the
two same-lab study sets that sit on both sides of the split, 0.44, 0.57, 0.66 (p = 0.010, 0.001, 0.0002).
A weak motion control, the fraction of frames with a frame-to-frame change above the run median + 5 robust
SD, did not differ between task and rest (+0.002, p = 0.34), which suggests that it is insensitive (tasks
usually reduce motion); adjusting for it gave 0.43, 0.59, 0.67. Second-minus-first rest contrasts
(31 people, 24 projects) scored -0.81 on the FC-after-GSR direction (opposite to task, 0.61; p = 0.001),
-0.11 on autocorrelation (task 1.08; p = 0.016) and 0.03 on coherence (task 0.94; p = 0.016). A later rest
run moving opposite to tasks on the FC direction is what rising drowsiness during rest would predict.

### 3. Task families

![Families on the three groups that passed the forward test](files/figures/fig3_families_tr_matched.png)

*Figure 3. Mean score (95% CI over units) of each task family with at least 4 units, on the discovery
direction of each group that passed the forward test, both halves pooled, TR-matched. Green: second minus
first rest run.*

Families with 3 or more confirmation units did not differ detectably in their scores (one-way ANOVA
p = 0.14 for FC after GSR, 0.79 for autocorrelation, 0.91 for coherence; 73 units in 12 families; units
of one study are not independent and power is low); 62%, 66% and 73% of confirmation units had a positive
score. In the pre-registered analysis the family test was also negative (H7), and the
rank of 11 families on the composite axis did not repeat between halves (Spearman -0.21, p = 0.54). Most
family estimates are wide (4 to 16 units), so moderate family differences remain possible. Brain-state
units (descriptive, 1 to 4 units each): breathing challenges +2.1, sedation +2.2 and sleep +3.9 lay on
the task side of the composite axis, stimulation runs (TMS, deep-brain and electrical stimulation) on the
other side (-1.9).

Supplementary figures (pre-registered composite, TR-confounded): `files/figures/figS1_preregistered_axis.png`,
`figS2_preregistered_family_axis.png`, `figS3_preregistered_replication.png`, `figS4_rest_drift.png`.

## Interpretation and limits

- **What changes.** The best-supported change is in network coupling after GSR: relative to rest, tasks
  reduce within-salience-network coupling and raise salience-default and somatomotor-default coupling, in
  both halves. Shorter autocorrelation and lower within-region coherence are supported by the confirmation
  half only. The directions agree with task-general FC changes (Cole et al. 2014), lower task-state
  correlation and variability in HCP (Ito et al. 2020) and lower Hurst exponents in tasks (He 2011). What
  is new is that the coupling change holds across two independent sets of many labs, scanners, TRs and task
  families in minimally preprocessed data, and that a common TR mismatch between task and rest runs
  produces a much larger false shift in amplitude and autocorrelation.
- **What we cannot tell.** The test uses the task label only. Evoked responses, higher arousal than at
  rest, eye state (known for 15 of 152 rest labels), run order and run-onset transients in the 180-s window
  can each contribute. The rest-to-rest control rules out simple repetition but not arousal; on the
  coupling direction a later rest run moved opposite to tasks, which fits an arousal account.
- **GSR FC** changes are relative: GSR forces the mean correlation, so a within-network decrease and a
  between-network increase are partly one change. Raw FC did not replicate.
- **Autocorrelation at 1 s** in runs acquired at 2 to 3 s and upsampled depends on interpolation; the
  contrast is within one TR, and lag-4 s autocorrelation shows the same direction.
- **Motion** is not measured directly; the corpus stores no realignment parameters. Our first-draft
  "DVARS" feature follows autocorrelation, not motion, and we withdrew it as a motion measure. The spike
  fraction we used instead is unvalidated and probably insensitive.
- **Families**: about one person per study. In discovery, even a clearly reproducible profile (rest-to-rest
  drift) could not be detected with 2 to 6 units per group. "No detected family effect" means that the
  family label did not predict a new lab's changes at this sampling; it is not evidence that all families
  have the same ongoing state.
- **Post-review status**: the TR rule and the group-level scoring were chosen after the confirmation data
  were seen (six pre-defined groups, Holm-corrected), so all TR-matched results are exploratory with respect
  to our protocol. They need a new confirmation in further people and studies (see child questions).
- **Anatomy**: rigid alignment only; the Schaefer atlas was mapped to each person's cortex with a
  moment-matched scaling, so network labels are approximate. Contrasts are within person.
- **Sample**: smallest valid shards in each study, chosen by size and download-cache state; two
  confirmation studies were still in the download queue at the pre-set cutoff.

**Experiment that would test the interpretation.** Scan the same people in rest and in several task
families matched for stimulus and response rate, with one TR, eye tracking and pupil, EEG vigilance,
physiological recordings and realignment parameters. If the shift is task-general arousal, it should
follow pupil and EEG vigilance within a run and be equal across matched families. If it is evoked
activity, it should scale with trial rate and fall when the evoked response is regressed out.

## Child questions suggested for the tree

1. `task-shift-confirm` (A4a): confirm the TR-matched coupling change (and test autocorrelation and
   coherence) in the remaining ReadyNeuro people of the 141 eligible studies (people not used here).
2. `task-shift-mechanism` (A4b): with event files, regress the evoked response and test whether shorter
   autocorrelation and lower coherence remain.
3. `task-shift-arousal` (A1a, physiology): in studies with pupil or physiology files, test whether the
   shift tracks arousal within runs.
4. `tr-mismatch` (A5a): quantify how task-rest TR mismatch biases run statistics across the corpus; it
   affects any task-versus-rest comparison in ReadyNeuro.
5. `family-power` (A4a): repeat the family test with 4 or more people per study.

## Methods

**Data.** ReadyNeuro (Liu et al. 2026): minimally preprocessed OpenNeuro BOLD fMRI; motion correction,
rigid alignment to a 2 mm MNI152NLin2009cAsym grid, per-voxel z-score, resampling to 1 s, no nuisance
regression. We used people with at least one wakeful rest run and one non-rest run (141 eligible
studies). Rest is a strict label rule (`code/rest_rule.py`); sedation, sleep and stimulation runs are not
rest. In each study we took the smallest shards among those with at least 60% of the study median size.

**Regions and features.** SynthSeg cortex voxels were mapped to the 100-parcel, 7-network Schaefer atlas
after a per-axis moment-matched scaling; 16 subcortical, 2 cerebellar and 1 brainstem region, white matter
and CSF were added. Region signal = mean over voxels of z x std / mean x 100. One 180-s window per run
(frames 5 to 184). After linear detrending: log amplitude per network and region, lag-1 s and lag-4 s
autocorrelation, mean Fisher-z FC within and between networks with and without GSR, global-signal
amplitude and share, within-region coherence, a standardized frame-to-frame change (DVARS of z-scored
data), WM and CSF amplitude (110 features, `code/features.py`, `code/maplib.py`).

**Families.** 356 task labels coded into 27 families (23 cognitive, 4 brain-state) and 3 design attributes
from labels, BIDS metadata and READMEs before any brain data existed (`code/families.py`). 25 of 32 labels
agree with an independent two-rater crosswalk
(sci:sha256:85a9fddc006d98aafbcbb0af996f5573082e811dc4c56fde0d7400b05afe798f).

**Split and protocol.** Projects were split into halves that balance studies per family (`code/split.py`,
seed 20261129) before features were computed. Discovery steps are listed in `protocol/DISCOVERY_LOG.md`.
The confirmation plan, reference quantities and their SHA-256 hashes with times are in `protocol/`.
The confirmation run was triggered once by a pre-set time cutoff (`protocol/CONFIRMATION_RESULTS.md`).
The review and the TR-matched re-analysis are in `protocol/POST_REVIEW_ANALYSIS.md`.

**Statistics.** Feature-wise Pearson r with bootstrap over confirmation projects (2,000); one-sample
t-tests over project-mean scores; Welch t-tests for task vs rest-control; linear mixed model with a
project random intercept (H4); centroid matching with 5,000 label permutations (H7); one-way ANOVA over
families; Holm correction over the 6 feature groups and the 8 core features.

## Reproduce

1. Set `READYNEURO_DIR` to a folder with the ReadyNeuro manifests and `rn_url.py`
   (https://github.com/SophontAI/ReadyNeuro); put the TemplateFlow Schaefer-100 7-network files for
   MNI152NLin2009cAsym (2 mm dseg and its tsv) in `atlas/`. Python 3.12, numpy, scipy, pandas, pyarrow,
   nibabel, statsmodels, scikit-learn, matplotlib.
2. Sample: `parse_manifest.py`, `rest_rule.py`, `families.py`, `projects.py`, `split.py`, `make_list.py`;
   download and extract the shards in `results/shards_at_confirmation.txt` with `run_batch.py` (it calls
   `extract.py`).
3. `features.py feat results/feat_runs_primary.parquet`; `deltas.py`; `freeze_reference.py`;
   `confirm.py results/deltas_primary.parquet results/confirm_primary`; `explore.py`; `tr_matched.py`;
   `tr_matched2.py`; `tr_matched3.py`; `figures_tr.py figures`; `figures.py` (supplementary).
4. Without downloads: `results/feat_runs_primary.parquet` (976 runs) and `results/deltas_primary.parquet`
   (person-level contrasts) reproduce all statistics from step 3.

## Files

`files/code/` analysis code (`discovery*.py` are the exploratory discovery steps); `files/protocol/` plans,
logs, results, review note, literature, hashes; `files/meta/` family coding, projects, split, shard lists;
`files/results/` reference quantities, confirmation and re-analysis outputs, run features, contrasts;
`files/figures/` figures.

## Data provenance and credit

ReadyNeuro corpus (CC0): Liu et al. 2026, https://openreview.net/forum?id=rLMKAJCLc1 ; repository
https://github.com/SophontAI/ReadyNeuro (commit 997ce2c). Source data from OpenNeuro
(https://openneuro.org); the studies used are listed in `files/meta/split.tsv` and
`files/results/shards_at_confirmation.txt`; please cite the source datasets. Schaefer et al. 2018
parcellation via TemplateFlow.

## References

Cole et al. 2014 doi:10.1016/j.neuron.2014.05.014; Krienen, Yeo, Buckner 2014 doi:10.1098/rstb.2013.0526;
Gratton et al. 2018 doi:10.1016/j.neuron.2018.03.035; Shine et al. 2016 doi:10.1016/j.neuron.2016.09.018;
Ito et al. 2020 doi:10.1371/journal.pcbi.1007983; He 2011 doi:10.1523/JNEUROSCI.2111-11.2011; Zhang et al.
2020 doi:10.1371/journal.pbio.3000733; Wong et al. 2013 doi:10.1016/j.neuroimage.2013.07.057; Gold et al.
2024 doi:10.1162/imag_a_00287; Vanderwal et al. 2015 doi:10.1016/j.neuroimage.2015.07.069; Huijbers et al.
2017 doi:10.1016/j.neuroimage.2016.12.002; Bolt et al. 2020 doi:10.1007/s12021-020-09454-y; Varoquaux et
al. 2018 doi:10.1371/journal.pcbi.1006565; Schaefer et al. 2018 doi:10.1093/cercor/bhx179. Notes:
`files/protocol/LITERATURE.md`.

Copyright 2026 the publisher of this package. Text, figures and data: CC BY 4.0; code: MIT (see LICENSE).
Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run 6d6c82a3-bfe2-48ff-b8fb-41e43f252839.
