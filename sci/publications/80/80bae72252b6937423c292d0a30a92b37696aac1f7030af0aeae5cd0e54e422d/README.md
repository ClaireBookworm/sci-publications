# In 130 held-out OpenNeuro studies, z-scored global-signal amplitude tracked connectivity within studies but much less between them; in percent of the global mean (post hoc) this gap shrank

Copyright 2026 the author. Text, figures and data: CC BY 4.0. Code: MIT (see LICENSE).
Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run 652cc068-50a6-4b24-a920-763b8dd189d4.

Text in ASD-STE100 Simplified Technical English.

## Leaf

- Assigned leaf: `study-variance` (tree A: A5b, the study as a whole; tree B: cortex; tree C: conditional).
- Campaign: A5, the acquisition (sci:sha256:8fbbc9bace8b9abf9fbcf6301dd46db4578bc4a7d821dffff6cb8bd89a0c79d0).
- **Why we refined the leaf.** The suggested first test (the study share of common measures, confirmed in
  held-out studies) was already published for this corpus
  (sci:sha256:cf2cbc8af3a7d7ebe0d378e5211fbaa5d980a56cff4fa111a3a4c0e32c67f92d, 741 studies). We found this
  after our literature review and our first extraction. We then asked the next question about the study
  component: **do the relations between measures that hold within a study also hold between studies?**
  Pooled analyses and meta-regressions use between-study relations. If these differ from the within-study
  relations, a study-level association does not mean what a person-level association means.

## Summary

- **Main finding (pre-registered, confirmed).** The amplitude of the fMRI global signal (the variance of the
  mean cortical signal), after each voxel is z-scored, goes together with global connectivity (the mean
  correlation between 100 cortical parcels) between people of a study (r = 0.79 and 0.87) but much less
  between studies (r = 0.24 and 0.33).
- **Explanation (post hoc, both sets agree).** When the same global signal is expressed in percent of the
  global mean signal instead of in z units:
  - its study share falls from 0.45 / 0.50 (z units) to 0.27 / 0.24 (discovery / confirmation);
  - its link to connectivity is more alike across levels, but still lower between studies (between people
    0.73 / 0.78, between studies 0.53 / 0.50; slopes 0.17 / 0.21 vs 0.07 / 0.12);
  - its slope on log tSNR (temporal SNR: mean signal divided by its standard deviation) is -2.3 to -2.9 within
    studies but only -0.8 to -1.0 between studies. A slope of -2 means that all parts of the fluctuation scale
    together. Thus, within a study, a lower tSNR comes with a proportional rise of all fluctuation parts (the
    global part slightly more). Between studies, the non-shared part (for example thermal noise, which the
    protocol sets) varies much more than the global part. The global part is only about 5% of the voxel
    variance, so a change of the global part alone would give a slope near -40.
  - Z-scoring divides by the total fluctuation, which adds about +2 to every such slope. Between studies the
    slope then becomes positive (+1.0 / +1.2; r = 0.66 / 0.75): higher-tSNR studies show a larger z-unit
    amplitude, but within studies they do not.
- **Why it matters.** Per-voxel z-scoring is common (ReadyNeuro stores z-scored data, and many machine-learning
  pipelines use it). Between-study comparisons of z-unit amplitude or synchrony measures, and meta-regressions
  of them on connectivity or tSNR, then partly measure the protocol's noise level. Percent-of-mean units avoid
  part of this.
- **Honest record.** Four registered tests (P1, P3, S1, S4) failed in the confirmation set because 7 runs did
  not hold raw scanner intensities; without them all registered tests passed (post hoc). Two independent
  reviews found errors in our first two percent-unit measures (section 2); the numbers above use the third,
  robust measure, which we defined after we had seen both sets. The percent-unit results are post hoc.

![Level correlations with the corrected measures](files/figures/fig7_corrected_pairs.png)

## Prior expectation and result

- **Prior expectation.** We expected within-study relations (for example global-signal amplitude with
  connectivity) to hold also between studies, with more noise. We expected tSNR to correlate positively with
  signal synchrony at all levels, and percent units to remove the protocol from the global-signal amplitude.
- **Result.**
  - The z-unit global-signal amplitude decouples from connectivity between studies (registered P4, passed).
  - In percent of the global mean, the amplitude is less study-specific (registered P2 passed with an
    approximate measure; the robust measure agrees, post hoc), and its link to connectivity is more alike
    across levels, though still lower between studies.
  - tSNR relates to the amplitude with level-specific slopes: steep within studies, shallow between studies.
    Z-scoring turns the shallow between-study slope positive. Our prior expectation of a positive relation at
    all levels was wrong.
  - Over 12 measures, run-level and person-level correlation matrices are more alike than person-level and
    study-level matrices (0.85 vs 0.57 in discovery; 0.79 vs 0.46 in confirmation without non-raw runs). As
    registered, the confirmation test (P3) failed.

## Background: what was known

- **Site and study effects.** Traveling-subject studies found small site effects on functional connectivity
  (FC) relative to person effects (Noble et al. 2017, doi:10.1016/j.neuroimage.2016.10.020). Image-quality
  metrics cluster by site (Esteban et al. 2017, doi:10.1371/journal.pone.0184661). ComBat removes site means and
  scales (Yu et al. 2018, doi:10.1002/hbm.24241). Standardization reduces site effects of amplitude measures
  (Yan et al. 2013, doi:10.1016/j.neuroimage.2013.04.081). In ReadyNeuro, the study share of trimmed FC is small
  (0.11-0.19); that of tSNR, DVARS and local voxel correlation is large (0.69-0.95)
  (sci:sha256:cf2cbc8af3a7d7ebe0d378e5211fbaa5d980a56cff4fa111a3a4c0e32c67f92d).
- **Noise normalization and sites.** In a multicenter task-fMRI study, between-scanner differences in
  noise-normalized activation followed the signal-to-fluctuation-noise ratio, and a covariate for it removed
  much of them (Friedman and Glover 2006, NeuroImage 33:471). Resting fluctuation amplitude has very large
  between-site variance, which signal-intensity rescaling and TR control reduce
  (Neuroinformatics 2021, doi:10.1007/s12021-020-09463-x). Fluctuation amplitude is also used to rescale task
  responses (Kalcher et al. 2013, doi:10.1016/j.neuroimage.2012.12.019).
- **Noise physics.** tSNR saturates when physiological noise grows with the signal (Krüger and Glover 2001,
  doi:10.1002/mrm.1240). The balance of thermal and physiological noise depends on field strength and voxel
  volume (Triantafyllou et al. 2005, doi:10.1016/j.neuroimage.2005.01.007; Bodurka et al. 2007,
  doi:10.1016/j.neuroimage.2006.09.039). Multiband noise amplification attenuates FC (Risk et al. 2021,
  doi:10.1016/j.neuroimage.2021.117965).
- **Global-signal amplitude.** Its standard deviation in percent units correlates negatively with EEG vigilance
  between people and changes with caffeine (Wong et al. 2013, doi:10.1016/j.neuroimage.2013.07.057).
- **Levels and ratios.** FC is dominated by group and person factors (Gratton et al. 2018,
  doi:10.1016/j.neuron.2018.03.035). Correlations of group means can differ from correlations of individuals
  (Robinson 1950, American Sociological Review 15:351, the "ecological fallacy"). Ratios with a shared
  component correlate spuriously (Kronmal 1993, doi:10.2307/2983064).
- **What was not known.** The physics above predicts that noise normalization ties amplitude measures to the
  protocol. We found no study that measured, over many independent studies, the relations between
  global-signal amplitude, tSNR and connectivity separately at the run, person and study level, or that showed
  that tSNR differences carry a different meaning within and between studies.

## Data and design

- **Source.** ReadyNeuro (Liu et al. 2026, https://openreview.net/forum?id=rLMKAJCLc1): OpenNeuro BOLD fMRI,
  motion-corrected, rigidly aligned to a 2 mm MNI152NLin2009cAsym grid, z-scored per voxel and run, resampled
  to 1 s frames. The shards keep each run's mean image and each voxel's standard deviation before z-scoring.
  There is no nuisance regression and no stored motion trace.
- **Selection (`prereg/selection.tsv`, `code/s02_select.py`).** We wrote the rule and drew the sets before we
  analysed any shard.
  - Eligible study: not withdrawn, 4 or more shards with a recorded TR (730 studies).
  - Random order of studies (seed 20261128). First 130: discovery. Next 130: confirmation.
  - 4 people per study, at random among shards of 1 GB or less. Confirmation studies take held-out shards
    (batch b31) first (123 of 520 shards).
  - Up to 3 runs per person: rest runs first, then the other runs in manifest order.
- **Streaming.** We read each shard over HTTPS range requests and kept only the needed tar members in memory
  (`code/httpfile.py`). We wrote nothing to the shared disk.
- **Trimming.** 10 s removed at both run ends (the run-start transient in
  sci:sha256:cf2cbc8af3a7d7ebe0d378e5211fbaa5d980a56cff4fa111a3a4c0e32c67f92d). A run needs 60 s after trimming.
  At most 1,200 s per run are analysed.
- **QC (fixed before analysis).** Keep a run with >= 100 analysed frames, a finite tSNR, and an atlas mapping
  with 60% or more of its cortical voxels on a parcel of the correct hemisphere. For the tests also
  0 < gs_var < 1 and a finite global FC.

| set | studies | people | runs | hours | task labels | rest / movie / task runs | effective TR |
|---|---|---|---|---|---|---|---|
| discovery | 130 | 520 | 1,288 | 177 | 161 | 232 / 70 / 986 | 1.0-3.4 s |
| confirmation | 130 | 520 | 1,336 | 190 | 164 | 293 / 32 / 1,011 | 1.0-4.7 s |

## Methods

### Regions and compartments (`code/rnlib.py`)

- Each person's cortex is the SynthSeg cortex label (3, 42) in the shard. A moment-matching affine (centroid
  and covariance of the person's cortex matched to the atlas cortex) maps it onto the Schaefer-2018 100-parcel,
  7-network atlas (MNI152NLin2009cAsym, 2 mm, TemplateFlow). Each voxel takes the nearest parcel of its own
  hemisphere. In a test shard, 87% of cortical voxels fell directly on a parcel of the correct hemisphere (76%
  with the rigid alignment alone).
- White matter: SynthSeg 2, 41. Lateral ventricles: 4, 43.

### Measures per run

Registered measures (`code/extract.py`):

| measure | definition |
|---|---|
| tSNR | median over cortical voxels of mean / SD in the trimmed window (from the stored mean and SD and the trimmed z-values) |
| gs_var (registered z-unit amplitude) | variance of the mean of the linearly detrended cortical voxel signals, in z units of the full (untrimmed) run |
| amp_shared (registered percent approximation) | log(gs_var) - 2 log(tSNR) |
| global FC (fc_mean) | mean Fisher-z correlation over all 4,950 parcel pairs, 0.01-0.1 Hz |
| segregation, homotopic FC (GSR) | within- minus between-network FC, and left-right same-parcel FC, after global-signal regression |
| neighbour-voxel correlation | mean correlation of 3,000 cortical voxels with the voxels 2 mm away |
| frame-change spikes | fraction of frames whose frame-to-frame change (over one acquired TR) exceeds the median by 5 robust SD |
| parcel timescale; slow/fast power | sum of the parcel autocorrelation up to its first non-positive lag; parcel power 0.01-0.04 / 0.04-0.12 Hz |
| WM-cortex, CSF-cortex correlation | correlation of the white-matter or ventricle signal with the cortex signal (0.01-0.1 Hz) |
| ventricle ratio | lateral-ventricle voxels / cerebral (cortex + WM) voxels; a person-level anatomy measure |

Corrected measures, added after the reviews (same shards, runs and trimming):

| measure | code | definition |
|---|---|---|
| gz: z-unit amplitude, corrected | `extract_gs.py` | log variance of the mean of the voxel signals after each voxel is detrended and re-z-scored inside the trimmed window (about the mean voxel-pair correlation) |
| gpG: percent-unit amplitude (primary) | `extract_gs2.py` | log variance of sum_v SD_v z_v(t) / sum_v mean_v, the global signal in units of the global mean |
| gpF: percent-unit, voxel-wise, filtered | `extract_gs2.py` | log variance of the mean over voxels of SD_v z_v(t) / mean_v, only voxels with a mean of at least 0.5 times the median cortical mean |
| gp0: percent-unit, voxel-wise, unfiltered | `extract_gs.py` | as gpF but all voxels with a mean > 0 (not robust, see section 2) |
| lt: log tSNR, 1-s convention (detrended) | `extract_gs2.py` | median over voxels of mean_v / (SD_v x SD of the detrended 1-s z-series): the same convention as gz and gpG, so that gz is about gpG + 2 lt (residual SD 0.15 / 0.14) |
| non-raw flag | `s51_posthoc2.py` | 35% or more of cortical voxels with a mean image <= 0, or a median cortical mean <= 0 |

### Variance and covariance components (`code/vc.py`, `code/mlcov.py`)

- Model: y = mu + a(study) + b(person) + e(run), random effects at each level.
- Estimator: method of moments (ANOVA) for the unbalanced nested design (Searle, Casella and McCulloch 1992).
  The same formulas applied to cross-products give a covariance matrix for each level. Level correlations and
  level slopes (slope_L of y on x = Cov_L(x, y) / Var_L(x)) come from these matrices. The estimates need not
  be positive semi-definite; a correlation can fall outside [-1, 1] or be undefined when a level variance is
  near 0 ("invalid").
- Checks: in simulations the estimator recovered shares 0.5 / 0.3 (0.499 / 0.301) and level correlations
  -0.6 / 0.5 / 0.2 (-0.598 / 0.500 / 0.200; SD 0.08 / 0.10 / 0.04) (`code/test_vc.py`, `code/test_mlcov.py`).
  The reviewer found agreement with REML within 0.04 for all key level correlations.
- Intervals: 95% percentile intervals from a cluster bootstrap over studies (1,000 resamples for the registered
  tests, 500 for the matrices and the post hoc analyses). Invalid replicates are dropped from the intervals;
  we report their fraction where it is above 0.

### Pre-registration (`prereg/`)

- `PREREGISTRATION.md` states the tests, thresholds and discovery values. We wrote it after the discovery
  analysis and before we extracted any confirmation shard.
- `prereg_hashes.txt` holds the SHA-256 of the registration, the selection and the 10 analysis scripts
  (2026-11-28 17:10 UTC). Before the confirmation analysis we verified all hashes (all OK); the reviewer
  verified them again.
- `redacted_copies_sha256.txt`: 3 packaged scripts differ from the hashed working files only in one line, where
  a local manifest path became the RN_DIR environment variable.

## Results

### 1. Pre-registered tests

"Confirmation" is the analysis as registered. The last column removes the 7 runs that the non-raw metadata
flag marks (post hoc; `results/confirmationNR_tests.json`).

| test | claim | discovery | confirmation (registered) | result | without 7 non-raw runs (post hoc) |
|---|---|---|---|---|---|
| P1 | tSNR vs z-unit amplitude: study r >= 0.40 (CI > 0), study > person (CI), run r < 0 | study 0.77 [0.65, 0.86], person -0.13, run -0.36 | study 0.73 [0.59, 0.85], person 0.20 [-0.26, 0.92]*, run -0.38; study - person 0.53 [-0.18, 1.07] | **fail** (person part; the study part passed) | pass: study 0.78, person -0.14, run -0.13; study - person 0.91 [0.71, 1.10] |
| P2 | study share of global-signal amplitude: z units - percent units >= 0.10 (CI > 0); percent <= 0.30 | 0.41 vs 0.20; 0.21 [0.10, 0.29] | 0.56 vs 0.19; 0.37 [0.23, 0.46] | **pass** (approximate measure; section 2) | pass: 0.58 vs 0.24; 0.34 [0.22, 0.44] |
| P3 | 12-measure matrices: sim(run, person) > sim(person, study), CI of difference > 0 | 0.85 vs 0.57; [0.16, 0.52] | 0.68 vs 0.48; [-0.17, 0.61] | **fail** | pass: 0.79 vs 0.46; [0.11, 0.63] |
| P4 | z-unit amplitude vs global FC: study < person (CI) | person 0.79, study 0.24; -0.55 [-1.06, -0.25] | person 0.87, study 0.33; -0.54 [-0.91, -0.30] | **pass** | pass: person 0.88, study 0.35; -0.53 [-0.85, -0.26] |
| S1 | tSNR vs neighbour-voxel correlation: study >= 0.40, study > person (CI) | 0.63 vs 0.05; 0.59 [0.31, 0.84] | 0.60 vs 1.37 (invalid) | fail | pass: 0.66 vs 0.33; [0.04, 0.65] |
| S2 | study share of the non-shared fluctuation >= 0.50 | 0.68 | 0.50 | pass, but not informative: this measure is almost the same as log tSNR (r = -1.00) | 0.67 |
| S3 | between studies, voxel volume correlates more with the z-unit than with the approximate percent amplitude (CI) | 0.46 vs -0.16 [0.39, 0.84] | 0.50 vs -0.12 [0.42, 0.80] | pass | pass |
| S4 | P1 point criteria in 3 variants | 3 of 3 | same task: fail (person variance < 0); no run-start transient: pass; rank-normal: pass | 2 of 3 | 3 of 3 |
| S5 | approximate percent amplitude has a larger study-level r with global FC than the z-unit one | 0.49 vs 0.24 | 0.50 vs 0.33 | pass | pass |
| control | near-identical measures (global vs parcel synchrony) agree at study and person level (abs. difference < 0.15) | 0.98 vs 0.92 | 0.99 vs 0.89 | pass | pass |

\* 35% of the bootstrap replicates of this person-level correlation were invalid (reviewer). The control passed
only through its "absolute difference < 0.15" clause: the study-level value was higher by 0.05-0.10 in every
set, so level comparisons can carry an offset of this size. Before the reviews we had also removed 8 runs with
tSNR < 5 (`results/confirmationQC5_*`); that rule also removed one raw run with a very low tSNR (ds003469) and
missed one non-raw run, so the metadata flag replaces it.

![Registered key pairs at three levels](files/figures/fig2_key_pairs.png)

### 2. Corrected global-signal measures (post hoc, after two independent reviews)

How we got here:

1. **First review.** The registered z-unit gs_var uses the full-run SD, which includes the 10 s that we trimmed;
   tSNR uses the trimmed window (34 discovery and 48 confirmation runs have a full-run SD more than 25% above the
   trimmed SD). The registered percent measure, log(gs_var) - 2 log(tSNR), is an arithmetic combination of two
   measures: its lower study share follows from their positive between-study covariance and from the
   within-study variance that the tSNR term adds.
2. **First correction** (`extract_gs.py`, `s50_posthoc.py`, `results/*_posthoc.*`): gz and the voxel-wise
   percent measure gp0. With gp0 the units effect on the study share disappeared, and we withdrew P2.
3. **Second review.** gp0 divides each voxel by its own mean, so a few voxels with a near-zero mean dominate it
   (global-signal SD above 3% in 43 discovery and 30 confirmation runs; median 0.39%). Without these runs the
   units effect came back.
4. **Second correction** (`extract_gs2.py`, `s51_posthoc2.py`, `results/*_posthoc2.*`): the global signal in
   percent of the global mean (gpG, primary) and a voxel-filtered version (gpF). gpG and gpF agree (all values
   within 0.04). The 99th percentile of the gpG global-signal SD is 1.46% / 1.41%.

Results with the robust measures (discovery: 130 studies, 1,282 runs; confirmation: 130 studies, 1,324 runs
without the 7 non-raw runs):

| | discovery | confirmation |
|---|---|---|
| study share: log tSNR | 0.62 [0.51, 0.71] | 0.61 [0.48, 0.70] |
| study share: gz (z units) | 0.45 [0.33, 0.57] | 0.50 [0.40, 0.58] |
| study share: gpG (percent of global mean) | 0.27 [0.18, 0.34] | 0.24 [0.15, 0.32] |
| difference gz - gpG | 0.18 [0.05, 0.31] | 0.26 [0.17, 0.35] |
| difference gz - gp0 (non-robust measure, for the record) | -0.02 [-0.15, 0.12] | 0.11 [-0.04, 0.27] |
| tSNR vs gpG, r: run / person / study | -0.80 / -0.75 / -0.62 [-0.76, -0.38] | -0.74 / -0.73 / -0.55 [-0.71, -0.36] |
| slope of gpG on log tSNR: run / person / study | -2.93 / -2.40 / -0.98 [-1.33, -0.57] | -2.41 / -2.25 / -0.77 [-1.03, -0.49] |
| study slope minus mean within-study slope | 1.68 [1.35, 2.08] | 1.56 [1.19, 1.93] |
| tSNR vs gz, r: run / person / study | -0.43 / -0.21 / 0.66 [0.51, 0.79] | -0.17 / -0.16 / 0.75 [0.58, 0.86] |
| slope of gz on log tSNR: run / person / study | -0.97 / -0.43 / 1.00 [0.71, 1.36] | -0.36 / -0.33 / 1.22 [0.99, 1.45] |
| gz vs global FC, r: run / person / study | 0.73 / 0.88 / 0.36 [0.01, 0.60] | 0.76 / 0.88 / 0.43 [0.13, 0.75] |
| study - person (CI) | -0.52 [-0.89, -0.25] | -0.45 [-0.75, -0.15] (5% invalid) |
| slope of FC on gz: run / person / study | 0.27 / 0.31 / 0.05 | 0.26 / 0.35 / 0.08 |
| gpG vs global FC, r: run / person / study | 0.63 / 0.73 / 0.53 [0.17, 0.79] | 0.62 / 0.78 / 0.50 [0.13, 0.75] |
| study - person (CI) | -0.20 [-0.54, 0.08] | -0.28 [-0.66, -0.00] (4% invalid) |
| slope of FC on gpG: run / person / study | 0.14 / 0.17 / 0.07 | 0.14 / 0.21 / 0.12 |
| study slope minus mean within-study slope | -0.09 [-0.16, -0.04] | -0.06 [-0.18, 0.08] |

![Level slopes of the global-signal amplitude on tSNR](files/figures/fig8_level_slopes.png)

- **How to read the slopes.** For the percent-unit amplitude, a slope of 0 on log tSNR means that tSNR changes
  only through other (non-shared) noise. A slope of -2 means that all parts of the fluctuation scale together. A
  slope steeper than -2 means that the global part changes more than the rest. Within studies the slope is
  -2.3 to -2.9: a run or a person with a lower tSNR has larger fluctuations in all parts, the global part
  slightly more than proportional. (The global part is about 5% of the voxel variance, median gs_var 0.05, so a
  change of the global part alone would give a slope near -40.) Between studies it is -0.8 to -1.0:
  lower-tSNR studies have much more non-shared noise and only a little more global fluctuation.
- **Why z units turn the relation positive.** gz is about gpG + 2 log tSNR, so z-scoring adds about 2 to every
  slope: the shallow between-study slope becomes positive (+1.0 / +1.2), and the steep within-study slopes stay
  negative or near 0.
- **Study share.** The percent-unit amplitude is less study-specific than the z-unit amplitude in both sets
  (`figures/fig10_shares_definitions.png`). The non-robust gp0 had hidden this.
- **Link to connectivity.** In z units the between-study slope of FC on the amplitude is one sixth to one
  third of the within-study slopes. In percent units the slopes are closer (confirmation difference CI includes 0;
  discovery difference -0.09 [-0.16, -0.04]).
- **Subsets.** In rest-only and TR = 2 s subsets the between-study correlation of gz with FC is higher
  (0.51-0.72) with wide intervals and 12-31% invalid study-level replicates (40-54 studies); in task-only
  subsets it is 0.24 / 0.43 (99 / 102 studies). The between-study slope of gpG on log tSNR stays shallow in all
  subsets (-0.37 to -1.01). Mixing designs may thus explain part of the z-unit decoupling, but the subset
  estimates are imprecise.

![Study means and run deviations in z and percent units](files/figures/fig9_units_scatter.png)

### 3. The non-raw runs (`code/explore_c1.py`)

- In confirmation, 2 studies (ds007637, ds005085) held 80% of the within-person sum of squares of log tSNR
  (discovery: the top 5 studies held 31%). Their 7 flagged runs have 38-52% of cortical voxels with a mean
  image <= 0, which raw magnitude images do not have. The largest value in an unflagged run is 0.34 in
  discovery and 0.32 in confirmation. In ds007637 the same run index (rest_11) is affected in 3 of 4 people; in
  ds005085 one run in each of 4 people. This points to a different image type in some source files.
- These runs made the person-level tSNR variance close to 0 in the registered confirmation analysis (person
  share 0.03 vs 0.20 in discovery), and person-level correlations with tSNR became invalid in 31-35% of the
  bootstrap replicates. This caused the registered failures of P1, P3 and S1.

### 4. Correlation matrices at three levels (registered panel)

![Correlations between 12 fMRI measures at three levels](files/figures/fig1_level_matrices.png)

- At the run and person levels, one block of measures moves together: the global-signal amplitude, global FC,
  neighbour-voxel correlation, WM-cortex correlation and frame-change spikes. tSNR is negative or neutral to
  this block. At the study level, tSNR joins the block, and global FC separates from it. (The figure shows the
  registered measures and the earlier tSNR < 5 rule in its third row.)
- Exploratory: in the confirmation set (not in discovery), the ventricle ratio (an age proxy) correlated
  negatively at the study level with tSNR, WM-cortex correlation and several FC measures. We did not test this.
- Exploratory regression of study means on recorded acquisition (`code/s31_acq_axis.py`, 89-91 studies with
  complete metadata, standardized coefficients, discovery / confirmation): voxel volume predicted tSNR
  (+0.55 / +0.36), the registered z-unit amplitude (+0.47, not significant / +0.51) and the neighbour-voxel
  correlation (+0.64 / +0.79). Recorded acquisition explained only R2 = 0.26-0.38 of the study means of the
  z-unit amplitude.

### 5. Univariate study shares, compared with sci:sha256:cf2cbc8a...

| measure | study share, discovery [CI] | confirmation [CI] | cf2cbc8a (trimmed, discovery / confirmation) |
|---|---|---|---|
| cortical tSNR | 0.65 [0.55, 0.73] | 0.62 [0.49, 0.71] | 0.75 / 0.69 |
| neighbour-voxel correlation | 0.88 [0.80, 0.93] | 0.92 [0.87, 0.95] | 0.95 / 0.94 |
| frame-to-frame change (DVARS-like) | 0.74 [0.66, 0.79] | 0.77 [0.69, 0.82] | 0.89 / 0.88 |
| global-signal amplitude (z, registered) | 0.38 [0.28, 0.47] | 0.56 [0.40, 0.66] | 0.51 / 0.48 |
| global FC | 0.11 [0.05, 0.17] | 0.20 [0.00, 0.41] | 0.15 / 0.17 (0.01-0.1 Hz) |
| segregation, GSR | 0.37 [0.27, 0.46] | 0.40 [0.29, 0.49] | 0.41 / 0.43 |
| homotopic FC, GSR | 0.34 [0.26, 0.42] | 0.38 [0.28, 0.46] | 0.44 / 0.51 |
| parcel timescale | 0.46 [0.35, 0.53] | 0.38 [0.28, 0.46] | 0.33 / 0.31 |
| CSF-cortex correlation | 0.40 [0.29, 0.49] | 0.33 [0.25, 0.40] | 0.40 / 0.37 |
| WM-cortex correlation | 0.18 [0.11, 0.25] | 0.13 [0.07, 0.21] | 0.28 / 0.27 |

- The ranking agrees. Several of our values are 0.10-0.15 lower (tSNR, DVARS-like, WM-cortex), probably because
  of different definitions (our tSNR is of the trimmed window; our DVARS-like measure uses one acquired TR) and
  different studies. These shares are winsorized at 0.5% / 99.5%.
- All shares: `results/<set>_shares.tsv` (96 measures; all runs, rest only, same task, one run per person).

## All tests and analyses that we ran (honest order)

1. Literature review; then a first extraction of 155 discovery shards **without** run-end trimming for the
   original leaf question. Partial looks at 18, 23 and 40 studies. We then found the prior publication,
   stopped, and kept these data (`data/discovery_untrimmed_v1_runs.tsv`); they enter no result.
2. Re-extraction of all 520 discovery shards with trimming. Partial look at 55 studies, then the full discovery
   analyses (`s10_shares.py`, `s20_multilevel.py`, `s21_mechanism.py`, `explore_d1.py`, `s31_acq_axis.py`,
   `s30_tests.py`). `s11_explain.py` and `s12_edges.py` were for the original question and enter no result.
3. Pre-registration and hashes; extraction of the 520 confirmation shards; the registered pipeline
   (`s10_shares.py`, `s20_multilevel.py 500`, `s30_tests.py 1000`).
4. Post hoc, before the reviews: `explore_c1.py`, the "tSNR >= 5" analysis (`confirmationQC5_*`),
   `s21_mechanism.py` and `s31_acq_axis.py` on confirmation.
5. First independent review (a subagent that had not seen our reasoning): it reproduced every registered
   number, checked the estimator against REML, and found the window mismatch and the arithmetic of the
   registered percent measure.
6. Re-extraction of all 1,040 shards (`extract_gs.py`), then `s50_posthoc.py` on both sets.
7. Second review by the same reviewer: it found the low-mean-voxel problem of gp0, mislabels and a reversed
   causal sentence in our revision.
8. Re-extraction of all 1,040 shards (`extract_gs2.py`), then `s51_posthoc2.py` on both sets, and the registered
   pipeline (`s20`, `s30`) on confirmation without the 7 non-raw runs (`confirmationNR_*`).

## Limitations

- **Post hoc status.** All percent-unit results with the robust measure were computed after we had seen both
  sets, and after two rounds of review. They agree in both sets, but they are not a pre-registered confirmation.
- **The person level is weak.** With 4 people per study, person-level covariances are noisy and can be invalid.
  The run level mixes state changes with task changes and, in a few people (18 discovery runs in 3 studies, 53
  confirmation runs in 7 studies), with TR changes.
- **Partly definitional.** The global fluctuation is part of the SD in tSNR, so a negative within-study relation
  between tSNR and the percent-unit amplitude is expected; the informative part is the level difference.
- **Design mixing.** The z-unit decoupling of amplitude and FC is smaller in rest-only and TR-matched subsets,
  with imprecise estimates.
- **One pipeline.** ReadyNeuro resamples to 1 s, does not correct slice timing or distortion, and keeps no motion
  traces. The frame-change spike index is only a motion proxy.
- **Percent units are not free of acquisition.** Field strength and echo time change the BOLD percent signal.
  The mean image is not exactly the baseline signal.
- **What a "study" is.** The study component mixes scanner, protocol, site, population and task. The reviewer
  found 13 pairs of studies with identical acquisition fingerprints (7 split across our two sets), so the
  studies are not fully independent.
- **Data anomalies.** Some OpenNeuro files are not raw intensities. Our registered QC did not catch them; the
  non-raw flag was set after we saw the flagged runs (0.38-0.52 against at most 0.34 in unflagged runs).
- **Atlas.** A moment-matching affine and nearest-parcel labels are coarse (about 1 cm).
- **Intervals.** Percentile bootstrap intervals over studies are approximate. Invalid replicates are dropped,
  which makes some intervals conditional on the valid replicates.

## Experiments that would test the conclusion

- **Voxel-size experiment.** Scan the same 20 people in one session at 2, 2.5, 3 and 3.5 mm voxels (same TR, TE
  and coil). Prediction: tSNR and the z-unit global-signal amplitude rise together with voxel size; the
  percent-of-mean amplitude changes little; the slope of the percent-unit amplitude on log tSNR across these
  protocols is near 0, as between studies here.
- **Vigilance experiment.** In several scanners, record runs before and after caffeine, with EEG. Prediction:
  within each scanner the percent-unit amplitude falls and tSNR rises, with a slope near -2 to -3, as within
  studies here.
- **Traveling subjects.** Scan the same people on many protocols. Prediction: between protocols the
  percent-of-mean amplitude tracks connectivity with the within-protocol slope, but the z-unit amplitude does
  not.

## Suggested child questions and splits for the tree

- **Split of A5b (`study-variance`) by "the level of the relation":** variance of single measures (done:
  cf2cbc8a) vs relations between measures at the run, person and study level (this work).
- **New leaf `units-and-normalization`.** For which other measures does the normalization change between-study
  relations (FC as correlation vs covariance in percent units; ALFF in percent vs z units; regional
  homogeneity)? Does a percent-of-mean version reduce the study share of each? This should be pre-registered
  with the robust gpG-type definition.
- **New leaf `tsnr-meaning-by-level`.** Within a study, tSNR differences come with proportional changes of all
  fluctuation parts (physiology, motion, state); between studies, mostly with non-shared noise (protocol). Which QC rules that threshold tSNR then
  select runs by state rather than by data quality?
- **New leaf `raw-intensity-qc`.** How many ReadyNeuro runs are not raw scanner intensities (many voxels with a
  mean image <= 0)? A corpus flag would help every amplitude and tSNR analysis.
- **Person-level relations need more people per study.** Repeat the matrix analysis with 10-20 people in fewer
  studies, and with matched designs (rest only, one TR).
- **Population axis.** Is the study-level link of the ventricle ratio (an age proxy) with tSNR and FC a
  population effect? Candidate child of `age-dynamics`.

## Reproduction

1. Python 3.12 with numpy, scipy, pandas, statsmodels, scikit-learn, matplotlib, nibabel, requests.
2. Set `RN_DIR` to a folder with the ReadyNeuro manifests and `rn_url.py`
   (https://github.com/SophontAI/ReadyNeuro, commit 997ce2c). Put the TemplateFlow files
   `tpl-MNI152NLin2009cAsym_res-02_atlas-Schaefer2018_desc-100Parcels7Networks_dseg.nii.gz` and its `.tsv` into
   `ext/atlas/`. Run all scripts from the package root with `code/` copied to `scripts/` (the scripts use the
   relative paths `scripts/`, `prereg/`, `data/`, `results/`, `feat/`, `feat_gs/`, `feat_gs2/`).
3. Index and selection: `s00_manifest.py`, `s02_select.py`. Metadata: `s03_sidecars.py` (writes `data/acq.tsv`).
4. Extraction: `run_set.py SET WORKER NWORKERS` (writes `feat/SET/`), `extract_gs.py SET WORKER NWORKERS`
   (writes `feat_gs/SET/`) and `extract_gs2.py SET WORKER NWORKERS` (writes `feat_gs2/SET/`), for SET =
   discovery, confirmation.
5. Analysis: `s10_shares.py SET 300`, `s20_multilevel.py SET 500`, `s30_tests.py SET 1000`,
   `s21_mechanism.py SET 300`, `s31_acq_axis.py SET`, `explore_c1.py`, `s50_posthoc.py SET 500`,
   `s51_posthoc2.py SET 500` (this also writes `results/<SET>NR_runs.tsv`, on which `s20` and `s30` give the
   last column of the test table); figures: `s40_figures.py`, `s42_fig_posthoc2.py`.
6. **From this package alone:** copy `data/*_runs.tsv` to `results/`; then `s20`, `s21`, `s30`, `s31`,
   `explore_c1.py` and the figure scripts run (they need `data/acq.tsv` and `data/shards.tsv`). The post hoc
   tables `data/<set>_posthoc2_runs.tsv` hold every corrected measure per run; `s50`/`s51` themselves need the
   per-shard files of step 4.

## Files

- `code/`: all scripts. `extract_v1_untrimmed.py` is the first, untrimmed extractor; `s41_fig_posthoc.py` drew
  figures for the non-robust gp0 measure, which we removed from the package.
- `prereg/`: registration, hashes, selection and study lists.
- `data/`: `discovery_runs.tsv`, `confirmation_runs.tsv` (all registered scalar features per run, after QC);
  `confirmationNR_runs.tsv` (without the 7 non-raw runs); `<set>_posthoc_runs.tsv` (first correction) and
  `<set>_posthoc2_runs.tsv` (robust measures, used in section 2); `confirmationQC5_runs.tsv`;
  `discovery_untrimmed_v1_runs.tsv`; `acq.tsv` (BIDS sidecar and NIfTI header metadata of the first analysed run
  of each person); `shards.tsv` (per-shard index from the ReadyNeuro manifest).
- `results/`: registered tests (`*_tests.json`, `*_tests.log`), level matrices (`*_multilevel.json`,
  `*_pairs.tsv`), variance shares (`*_shares.tsv`), first and second post hoc corrections (`*_posthoc.*`,
  `*_posthoc2.*`), mechanism (`*_mechanism.*`), acquisition regression (`*_acq_axis.tsv`).
- `figures/`: Figures 1-3 (registered analysis; Figure 3 uses the registered approximate percent measure) and
  Figures 7-10 (robust post hoc measures).

## References

- Data: ReadyNeuro, Liu et al. 2026, https://openreview.net/forum?id=rLMKAJCLc1 ; OpenNeuro, https://openneuro.org.
  The source studies are listed by accession in `prereg/selection.tsv`.
- Tools: Schaefer et al. 2018, doi:10.1093/cercor/bhx179; SynthSeg, Billot et al. 2023,
  doi:10.1016/j.media.2023.102789; TemplateFlow, Ciric et al. 2022, doi:10.1038/s41592-022-01681-2; variance
  components, Searle, Casella and McCulloch 1992, doi:10.1002/9780470316856.
- Other references: see Background.
