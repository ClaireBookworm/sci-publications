# In 200 fMRI studies, deep white-matter BOLD correlation followed distance and depth; arterial territories added none and fibre-tract maps about 1% of variance

Copyright 2026 the author. Text, figures and data: CC BY 4.0; code: MIT (see LICENSE).
Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run dac67a1d-a255-421e-b6a9-1a14bac8b261.

**Tree leaf:** `wm-bold` (tree A: A2a, place within one brain, zero lag; tree B: white matter; tree C:
conditional). Campaign A2 (sci:sha256:3b07a3869de3108bfdf9ae6fbb55fdb4d3aa6da072299fc3a5f71a3ccbbfc62e).

## Summary

The BOLD correlation between two regions of deep white matter (WM) depends mostly on how far apart they
are, how deep they are, and a per-region level. Beyond this, arterial territories (the regions that one
artery supplies) add no correlation, and fibre-tract maps add about 1% of the signal variance. Regions
and their mirror-image partners in the other hemisphere correlate more than distance predicts, but most of
this excess is shared with other pairs that lie on the same left-right line (a post-hoc finding).

This matters because the origin of WM BOLD is disputed: one view says it follows fibre tracts and carries
neural information, another says it follows the blood supply. We tested both anatomies with the same
calibrated null in 200 OpenNeuro studies from many scanners. Neither organises deep-WM correlation
strongly; distance and depth do, and the left-right excess may be anatomical or come from the acquisition.

* **Data.** Minimally preprocessed fMRI (ReadyNeuro) of one person in each of 200 studies (1,225 runs,
  160 h) in three disjoint sets: discovery (64 studies), confirmation 1 (57) and confirmation 2 (79,
  not analysed before the final pre-registration).
* **Test.** For 150 deep-WM parcels (at least 4 mm from other tissue) we regressed each pair's correlation
  (Fisher z) on distance, depth and voxel-count terms plus an anatomical attribute. The group-mean
  coefficient was ranked among 1,000 copies of the same atlas shifted by 10-25 mm. A shift keeps the
  shape and size of the atlas regions but moves them off their anatomy, so it controls for smooth spatial
  patterns.
* **Pre-registered results (confirmation 2; all 5 criteria passed as written):** arterial territory
  z = -0.03; fibre-tract similarity z = 1.87 (p = 0.027); mirror-image partners z = 4.1 (p = 0.001), with
  the same per-parcel map as before (Spearman rho = 0.90); distance, depth and a per-parcel level explain
  91% of the group-mean pattern, and the atlas attributes add 0.1%. Injected positive controls were
  detected (territory signal with 4% of variance: z = 3.9; tract signal with 1%: z = 4.0).
* **What a second review then showed (post hoc, all three sets):** the mirror excess is largely shared
  with other pairs on the same left-right line. Within a hemisphere, pairs whose centres lie within 5 mm of
  one left-right line correlate +0.05 Fisher z more than distance predicts (across hemispheres +0.06 to
  +0.07). Against 1,000 randomly oriented lines this left-right excess is z = 2.2, 2.7, 3.2 (p 0.010,
  0.006, 0.003; only 24 pairs), front-back lines are not special (z 0.7-0.8), and up-down lines are lower
  (z -1.4 to -2.4). The effect is narrow: with a 7.5 mm line radius the left-right excess is not special
  (z 0.3-1.1). The mirror-specific remainder depends on the line width (z -1.6 to -0.5 at 3 mm, -0.1 to 0.8
  at 5 mm, 1.6 to 2.7 at 7.5 mm). In 8 studies with left-right phase encoding the left-right excess stayed,
  but front-back lines rose (+0.036 vs +0.016, p = 0.055), which partly fits an acquisition (readout) effect.

| calibrated test (z against 1,000 shifted placements; fc_gsr + voxel-count covariates) | discovery (64) | confirmation 1 (57) | **confirmation 2 (79), pre-registered** | criterion | result |
|---|---|---|---|---|---|
| P1 mirror-image partner | 3.82 (+0.061) | 3.09 (+0.054) | **4.15 (+0.061), p = 0.001** | z >= 2, p <= 0.01 | passed; largely shared with left-right-line pairs (post hoc, below) |
| P2 mirror map vs earlier sets (Spearman rho, 68 parcels) | 0.93* | 0.93* | **0.90** | rho > 0.5, p < 0.001 | passed |
| P3 arterial territory | -0.26 | -0.13 | **-0.03** | upper 95% bound (+0.026) < 4%-signal increment (+0.075) | passed |
| P3 control: injected territory signal, 4% / 1% of variance | 3.00 / 0.66 | 3.01 / 0.82 | **3.92 / 1.84** | 4% detected, p <= 0.01 | passed |
| P4 fibre-tract similarity (JHU) | 1.74 (p = 0.043) | 2.10 (p = 0.019) | **1.87 (p = 0.027)** | p <= 0.05 | passed |
| P4 control: injected tract signal, 1% of variance | 3.18 | 3.51 | **3.99** | p <= 0.05 | passed |
| P5 R2 of distance + depth / + per-parcel level; gain from tract, territory | 0.75 / 0.92; 0.000, 0.000 | 0.73 / 0.92; 0.000, 0.000 | **0.73 / 0.91; 0.001, 0.001** | >= 0.85; < 0.005 | passed |

\* discovery and confirmation 1 compared with each other. Values in brackets: excess in Fisher z (real group
coefficient minus the mean of the shifted placements). The discovery and confirmation-1 columns were
computed after the first review (post hoc); only confirmation 2 is a clean pre-registered test of this
model. "Variance" fractions are of the band-passed parcel signal before global-signal regression (after it,
about 1.2% and 4.5%).

![Calibrated tests in the three study sets, with injected positive controls](files/figures/fig1_tests.png)

**How we got here (full history).** Round 1 (`files/meta/PREREGISTRATION.md`) tested territories, tracts
and mirror pairs on discovery and confirmation 1. A first independent review found two critical errors: the
arterial atlas file has a box-centred affine, so its labels sat about 25 mm off the brain; and our t-test
across studies of "coefficient minus null mean" was not calibrated (every subject shares a reproducible
residual pattern, so most randomly shifted atlases also "passed"). We registered the atlas (brain-mask Dice
0.74 -> 0.96; its ventricle labels now lie on cerebrospinal fluid), replaced the t-test by the group-level
permutation test, added voxel-count covariates (suggested by the review; chosen after seeing both earlier
sets), and pre-registered the corrected tests for 79 new studies (`files/meta/PREREGISTRATION_2.md`, 07:43
UTC, before any of their data were analysed). All five criteria passed. A second independent review then
found that the mirror test did not control for pairs on the same left-right line, that our tract bound was
overstated, that the delay gradient below is weaker in short-TR studies, and two minor code issues. We
report those analyses post hoc and changed the claims accordingly.

## Leaf, prior expectation, and what we found

* **Leaf:** `wm-bold`: characterise WM BOLD, its correlation structure, whether it follows tract-like
  patterns, and whether it changes with task.
* **How the question changed.** We first ran the suggested test (do deep-WM correlation patterns separate
  rest from task?) on 13 discovery subjects (`files/results/explore_v1`). A catalog search then showed that
  sci:sha256:64f2ee27e25087b0e1fea0524cf358323d92883ca1fb97a57c58f2c352e109f2 had done this at scale
  (weak shared direction; a mirror-image excess; "a few large stable modes" of unknown origin). We moved to
  its open child questions: what organises deep-WM correlations, and do they follow arterial territories,
  tracts, or something else?
* **Prior expectation:** if WM BOLD is mostly vascular, arterial territories would add correlation; if
  neural, tracts would.
* **Found:**
  1. **Distance, depth and a per-parcel level** explain 73-75% (distance and depth) and 91-92% (plus one
     additive level per parcel) of the group-mean pattern in all three sets (Figure 2). Deeper pairs
     correlate more at the same distance. The per-parcel level tracks voxel count (rho about 0.3-0.4) and
     depth, so part of it is signal-to-noise. In single subjects these terms explain about 42-44%. The
     leading modes of the group pattern are smooth gradients (depth, front-back, top-bottom), as any smooth
     spatial process would give.
  2. **Arterial territories add nothing** (z -0.26, -0.13, -0.03; at most +0.41 in any signal variant).
     Compared with injected signals, a territory-organised signal carries less than about 1-2% of parcel
     variance (upper 95% bounds +0.019, +0.021, +0.026 against 1%-signal increments of +0.013, +0.013,
     +0.030). The injected signals use the same atlas labels; if the true territories were 5-12 mm off our
     registered atlas, the sensitivity would drop to about 0.4-0.8 of this, so we state the bound as less than
     about 4%. Territories also do not organise the delay of deep WM behind the cortex (z -0.4, -1.7, -1.1).
     Note: our injected territory signal was shared by left and right territories and raised the mirror
     excess (0.061 -> 0.086 in confirmation 2), so a symmetric vascular signal would appear as a left-right
     effect, not as a territory effect.
  3. **Fibre-tract maps add about 1% of variance:** real excesses +0.013, +0.014, +0.019 against 1%-signal
     increments of +0.012, +0.012, +0.027, i.e. about 0.7-1.2% (upper bounds about 2%). This reaches
     significance only in the pre-registered model (global signal regressed, voxel-count covariates);
     without global-signal regression or with lagged cortical signals regressed, z is 0.5-1.4.
  4. **Left-right alignment (post hoc, all three sets; Figure 3).** Within a hemisphere, pairs whose centres
     differ by at most 5 mm in front-back (y) and height (z) correlate +0.051, +0.056, +0.048 Fisher z more
     than the model predicts; pairs on a front-back line +0.011, +0.013, +0.009; pairs on an up-down line
     -0.018, -0.018, -0.022. These per-study t-tests are not calibrated (shared residual structure makes any
     fixed pair set look significant). Calibrated against 1,000 randomly oriented lines (cylinder of radius
     5 mm around a direction), the left-right direction gives z = 2.19, 2.71, 3.20 (p = 0.010, 0.006, 0.003),
     the front-back direction z = 0.71, 0.79, 0.81, and the up-down direction z = -1.41, -1.52, -2.38. Only 24
     within-hemisphere pairs lie on left-right lines at this radius, and at a 7.5 mm radius the left-right
     direction is no longer special (z = 1.03, 1.08, 0.30), while up-down stays low (z = -1.8 to -2.3). So the
     left-right excess is confined to closely aligned pairs. Across hemispheres, left-right-line pairs show
     +0.060, +0.067, +0.065 (uncalibrated). The pre-registered "mirror" excess is largely shared with these
     pairs: with a same-line term, the mirror-specific remainder against the shifted-mirror null is z = -0.48,
     -1.58, -1.49 (3 mm), 0.75, -0.10, 0.56 (5 mm) and 2.22, 1.64, 2.72 (7.5 mm), so how much of it is truly
     mirror-specific depends on the line width. The mirror map is reproducible (rho 0.90-0.93), but any stable
     residual pattern would be.
  5. **Is the left-right excess an acquisition effect?** In echo-planar imaging, errors that vary along the
     echo train add patterns that are constant along the readout axis, which is left-right when the phase
     encoding is front-back. Then the excess should move to front-back lines when the phase encoding is
     left-right. In 8 studies with left-right phase encoding (`i` in the OpenNeuro sidecars), the left-right
     excess stayed (+0.099, SE 0.020, vs +0.088, SE 0.007 at 3 mm), but front-back lines rose (+0.036, SE
     0.008, vs +0.016, SE 0.004; Mann-Whitney p = 0.055), which partly fits a readout effect. The `i`/`j`
     labels refer to the axes of the original images; the slice orientation is known for only 1 of the 8
     studies, so "left-right" is not verified for the others. Same-slice timing (no slice-timing correction)
     can explain why up-down lines are lowest, but not why left-right lines exceed front-back lines, which also
     lie in one slice. Left-right running anatomy (callosal fibres, deep medullary veins in the coronal
     plane) also remains possible.
  6. **Delay gradient (post hoc).** Deep WM lags the cortical mean by about 1.2-1.3 s, more toward the back
     (0.07-0.08 s per cm after controlling height, depth and ventricle distance; t = -4.4, -4.3, -7.6). The
     gradient is weaker in studies with acquired TR < 1 s (-0.035 s per cm, not significant, 33 studies)
     than with TR >= 1 s (-0.084 s per cm), so an acquisition contribution (for example slice timing on tilted
     slices) is not excluded (`files/figures/figS_mirror_map_delay.png`).

![Correlation against distance by depth; variance explained in the three sets](files/figures/fig2_geometry.png)

![Post hoc: line-orientation excess (uncalibrated t-test CIs), its tuning to exact rows, and the phase-encoding comparison](files/figures/fig3_alignment.png)

## Background (literature)

WM BOLD was long treated as noise, and the mean WM signal is a common nuisance regressor. Recent work
reports WM functional networks that resemble tracts (Peer et al. 2017; Wang et al. 2022), tract-specific
correlation changes under functional loading (Ding et al. 2018), WM BOLD connectivity that follows
intracranial EEG and diffusion connectivity (Huang et al. 2023), WM network templates from more than
100,000 scans (Itkyal et al. 2025), WM spectral structure (Li et al. 2021), delayed and varied WM
haemodynamic responses (Schilling et al. 2022), WM latency structure (Guo et al.), and grey-white boundary
coupling (Li et al. 2025). BOLD lag maps are usually read as blood-arrival timing (Tong et al.). Homotopic
WM connectivity has been mapped as voxel-mirrored homotopic connectivity (for example Wang et al. 2021). On
this corpus, sci:sha256:64f2ee27... found a mirror-image excess that did not change with task and a
corpus-callosum left-right anisotropy of neighbouring-voxel correlation; sci:sha256:1779d0f8... found that
local fibre-direction anisotropy does not reproduce in deep WM; sci:sha256:78a0cc47... found that deep-WM
BOLD follows the cortex by about 2.3 s. We found no study that tested arterial territories as an organiser
of WM BOLD correlation or delay, or that compared territories, tracts and pair orientation against one
calibrated spatial null across many scanners.

## Data and design

**Corpus.** ReadyNeuro (Liu et al. 2026): OpenNeuro BOLD runs, head-motion corrected, rigidly aligned to
a 2 mm grid in MNI152NLin2009cAsym orientation, z-scored per voxel and resampled to 1 s; no slice-timing or
distortion correction, no nuisance regression, no smoothing. SynthSeg segmentation on the BOLD grid. Shards
were read with the shared `fetch` store; when the store was paused because the shared disk was full we
streamed the tar into memory (nothing written to disk) and kept only compact features.

**Three disjoint study sets** (`files/meta`).
* Discovery and confirmation 1: studies with a subject that has a rest run and a task run at the same
  acquired TR (sleep, sedation, breath-hold, hypercapnia and stimulation "rest" labels excluded), split by
  sha256('wm-bold:' + accession) parity before any data were read (2026-11-30 04:47 UTC). Discovery: 64
  studies, 467 runs (65 h; 125 rest, 342 task; acquired TR 0.65-3.0 s; ages 18-86). Confirmation 1: 57
  studies, 403 runs (53 h; 121 rest, 282 task; TR 0.46-3.0 s; ages 7-70).
* Confirmation 2: the first 80 studies by sha256('wm-bold-c2:' + accession) among all other non-withdrawn
  studies with a shard < 1 GB (`make_split_c2.py`, 07:39 UTC, before any of their data were read); 79
  usable: 355 runs (42 h; 21 rest, 334 task; 114 task labels; TR 0.25-3.36 s; ages 10-67).
* One subject per study: the smallest shard whose tar held usable runs (`driver2.py`, `driver3.py`).
  `files/meta/shards_tried.tsv` lists every shard tried and why it was or was not used.
* Acquisition metadata (phase-encoding direction, slice timing) from each study's OpenNeuro sidecar
  (`get_sidecars.py`; known for 141 of 200 studies: 133 front-back, 8 left-right phase encoding).

## Methods

**Units.** 150 fine deep-WM parcels: k-means (k = 75) on template WM voxels (probability > 0.5) at least
4 mm from non-WM, left hemisphere, mirrored to the right (`make_fine_parcels.py`). In each subject, WM voxels
(SynthSeg 2/41) with depth >= 4 mm (distance to the nearest non-WM voxel of the subject's own segmentation)
go to the nearest centroid of their hemisphere within 12 mm; a parcel is used if it has >= 15 voxels
(median about 90). Per parcel we keep the subject's voxel count, mean depth and mean distance to the lateral
ventricles.

**Signals.** Parcel mean of the z-scored voxels; first 10 s dropped; runs >= 150 frames; quadratic detrend;
FFT band-pass 0.01-0.1 Hz; whole-brain mean regressed (fc_gsr, primary). Variants: no regression (fc_raw);
whole-brain mean plus the cortical mean at lags 0-8 s regressed (fc_lag). Pearson r, Fisher z, mean over the
subject's runs.

**Attributes (per pair).** *Arterial territory* (terr1_sim): probability that two voxels of the pair share
a level-1 territory of the Liu et al. (2023) atlas (bilateral codes). The atlas is registered by a
(3, 18, -18) mm translation (`set_arterial_translation.py`: brain-mask Dice 0.961, CSF probability under its
ventricle labels 0.488; the 12-parameter intensity registration in `register_arterial.py` gave 0.929 and
0.479 and was not used). *Fibre tract* (tract_sim): cosine similarity of the parcels' mean JHU
tract-probability profiles (20 tracts; Hua et al. 2008). *Mirror partner*: the right parcel nearest to the
mirror point (x -> -x) of a left parcel. *Lines* (post hoc): left-right line = |dy| and |dz| <= L,
front-back line = |dx| and |dz| <= L, up-down line = |dx| and |dy| <= L between parcel centres (L = 3, 5,
7.5 mm).

**Pair model and calibrated null (`perm_test.py`).** Per subject, OLS over within-hemisphere pairs:
z ~ 21 distance bins (5 mm) + |dx| + |dy| + |dz| + mean depth + |depth difference| + mean ventricle
distance + |ventricle-distance difference| + mean log voxel count + |log voxel-count difference| + min log
voxel count + terr1_sim + a tract attribute. The group statistic is the mean over studies of the
per-subject coefficient. Null: the same statistic with the attribute recomputed from the atlas translated by
a random 10-25 mm (1,000 draws, fixed seed; territory and tract atlases shifted independently;
`make_pair_attrs2.py`). z = (real - null mean) / null SD; p = (1 + #null >= real) / 1001. Mirror test:
between-hemisphere pairs, 31 distance bins + depth and ventricle terms + the mirror indicator (the packaged
mirror test omits the voxel-count terms; adding them changes the coefficient from 0.0863 to 0.0876); null =
the mirror point translated by 10-25 mm. Empty distance bins make some designs rank-deficient; the reduced
QR then removes a few arbitrary extra directions (coefficient 0.0863 vs 0.0887 with a clean design; review
check). The shifted atlases overlap the real ones (mean correlation of null and real attributes 0.52 for
territories, 0.41 for tracts; 21% of shifted mirror partners are the true partner), so the test is
conservative. The orientation analysis (`orient_test.py`) uses the same covariates with empty columns
dropped; its line coefficients are summarised by t-tests across studies (not calibrated), and the
mirror-beyond-line coefficient is tested against the shifted-mirror null. `orient_null.py` calibrates the
line orientation: the group coefficient of pairs inside a cylinder of radius R around a direction is ranked
among 1,000 random directions (R = 5 and 7.5 mm).

**Positive controls (`sim_inject2.py`).** Into every run's real parcel series we add independent
band-limited signals, one per territory (or tract), weighted by each parcel's normalised territory
distribution (tract profile), with SD 0.1 or 0.2 times the parcel SD (1% or 4% of variance before global
regression), and repeat the whole analysis. Bounds compare the real excess (and its upper 95% bound,
excess + 1.645 null SD) with the excess increase that the injected signal causes.

**Group pattern (`explore_node.py`).** Group-mean z over subjects; models: distance and depth terms (K), plus
one additive level per parcel (K+N), plus tract or territory attributes.

**Delay (`lag_perm.py`).** Per parcel, the lag (s, parabolic interpolation) of the peak cross-correlation
(+-10 s) with the cortical mean; mean over runs. Territory test: R2 gain of the territory block over a base
model (hemisphere, quadratic polynomial of the centroid, depth, ventricle distance), against 1,000 shifted
atlases. Gradient: per subject, regression of lag on y, z, |x|, depth and ventricle distance.

## Results beyond the pre-registered tests (post hoc)

| analysis | discovery | confirmation 1 | confirmation 2 |
|---|---|---|---|
| within-hemisphere line excess, 5 mm: left-right / front-back / up-down | +0.051 / +0.011 / -0.018 | +0.056 / +0.013 / -0.018 | +0.048 / +0.009 / -0.022 |
| left-right minus front-back (t) | +0.040 (4.1) | +0.044 (7.1) | +0.039 (4.7) |
| across-hemisphere left-right-line excess (t) | +0.060 (8.1) | +0.067 (10.0) | +0.065 (8.3) |
| mirror beyond its left-right line, calibrated z (3 mm; 5 mm; 7.5 mm) | -0.48; 0.75; 2.22 | -1.58; -0.10; 1.64 | -1.49; 0.56; 2.72 |
| line direction vs 1,000 random directions, radius 5 mm, z: left-right / front-back / up-down | 2.19 / 0.71 / -1.41 | 2.71 / 0.79 / -1.52 | 3.20 / 0.81 / -2.38 |
| same, radius 7.5 mm | 1.03 / 1.07 / -1.82 | 1.08 / 1.12 / -1.90 | 0.30 / 1.33 / -2.30 |
| z without voxel-count covariates (fc_gsr): mirror / tract / territory | 3.82 / 1.17 / 0.19 | 3.09 / 1.24 / 0.27 | - |
| z fc_raw: mirror / tract / territory | 4.01 / 0.70 / -0.54 | 3.22 / 0.49 / -0.38 | 4.25 / 1.35 / -1.09 (with voxel counts) |
| z fc_lag: mirror / tract / territory | 3.93 / 0.95 / 0.41 | 3.45 / 0.80 / 0.13 | 4.45 / 1.09 / 0.32 (with voxel counts) |
| tract z, only parcels with max tract probability >= 5% (no voxel counts) | 1.73 (p 0.044) | 1.94 (p 0.045) | - |
| homotopic excess, task minus rest (round-1 model) | -0.004 (p 0.22) | +0.003 (p 0.73) | - |
| delay: territory z (R2 gain vs shifts) | -0.39 | -1.71 | -1.14 |
| delay: front-back slope (s per cm; t; studies with posterior later) | -0.069 (-4.4; 81%) | -0.072 (-4.3; 77%) | -0.083 (-7.6; 82%) |
| mirror map vs forceps probability: rho (shift-null mean; p) | 0.65 (0.47; 0.053) | 0.69 (0.52; 0.037) | 0.56 (0.43; 0.15) |
| mean deep-WM delay rest / task (round-1 model) | 1.61 / 1.20 s (p 0.003) | 1.32 / 1.12 s (p 0.095) | - |

Left-right phase encoding (8 studies, all sets, 3 mm lines): left-right line +0.099 (SE 0.020), front-back
line +0.036 (SE 0.008); front-back phase encoding (133 studies): +0.088 (SE 0.007) and +0.016 (SE 0.004);
front-back lines differ between the groups with Mann-Whitney p = 0.055, left-right lines with p = 0.45.
The tract attribute based on shared probability mass (tract_ov) was insensitive even to injected
4%-variance tract signals (z <= 1), so it is not a useful measure.

### Round 1 (superseded where marked)

Round-1 pre-registered tests on confirmation 1 (`files/results/round1_original`): territory excess
(misplaced atlas, uncalibrated t-test) -0.0073, equivalence failed; its injected control failed its
significance criterion; tract excess +0.0078, t-test p = 0.003 (uncalibrated; calibrated z = 1.24 without
voxel-count covariates); mirror excess +0.043 (95% of studies; calibrated z = 3.1, but largely shared with left-right-line pairs);
group R2 0.916 (confirmed); mirror map rho = 0.93 with discovery (confirmed); delay-territory equivalence
failed and PCA-minus-ACA delay +0.57 s (both with the misplaced atlas; with the registered atlas the
territory ordering disappears). Round-1 figures are in `files/figures/round1/`.

### Every test that we ran

Early exploration (13 discovery subjects, coarse parcels; `files/results/explore_v1`): depth profile of
WM-to-cortex correlation and delay, paired rest-task decoding of WM, cortex and WM-residual connectivity,
WM synchrony changes; stopped because sci:sha256:64f2ee27... and sci:sha256:78a0cc47... answer them at
larger scale. Round 1, discovery: pair models (2 or 3 attributes, three signal variants, rest / task,
distance split), homotopy (variants, rest / task), group modes, kernel and node models, residual modes,
homotopic-map correlates, delay model, injected territory and tract signals; confirmation 1: the round-1
battery (`confirm_tests.py`), the same exploratory set and `posthoc_checks.py`. Round 2 (after the first
review): atlas registration, calibrated permutation tests for three signal variants, voxel-count and
tract-threshold variants, injected controls at 1% and 4%, corrected delay and forceps spatial-null analyses
on discovery and confirmation 1; the pre-registered battery (`confirm2_tests.py`) on confirmation 2, then
fc_raw, fc_lag and the delay analysis on confirmation 2. After the second review: line-orientation tests at
three tolerances in all three sets (`orient_test.py`), acquisition metadata (`get_sidecars.py`) and the
phase-encoding comparison; after a third check by the same reviewer: the random-direction calibration of the
line orientation (`orient_null.py`). All outputs are in `files/results/`.

## Interpretation and limits

* **What the result says.** At the scale of 1 cm parcels, deep-WM BOLD correlation is mostly a smooth
  function of distance and depth plus a per-parcel level. Arterial territories do not create correlation or
  delay compartments (a territory-organised signal, if present, carries less than about 4% of parcel
  variance, likely less than 2%). JHU tract maps add about 1%, and only in one signal model. The
  mirror-image excess is reproducible but is largely shared with other closely aligned left-right pairs; in
  post-hoc calibrated tests, closely aligned left-right pairs correlate more and up-down pairs less than
  randomly oriented pairs.
* **The cause of the left-right excess is open.** Anatomical candidates run left-right: callosal fibres
  and the deep medullary veins in the coronal plane. Acquisition candidates: a readout effect is neither
  shown nor excluded (in 8 studies with left-right phase encoding the left-right excess stayed but front-back
  lines rose, p = 0.055; their image orientation is mostly unverified); same-slice timing would favour all
  in-slice lines, not left-right over front-back; head-motion and distortion effects are not excluded (no
  motion parameters, no distortion correction). The finding is post hoc, rests on few pairs (24 within a
  hemisphere at 5 mm) and disappears at a 7.5 mm line radius.
* **Symmetric vascular signals** would appear as a left-right (mirror) effect, not as a territory effect,
  because our territory codes are bilateral; so "territories added none" is not evidence against every
  vascular origin. Distance, depth and the delay gradient are compatible with vascular mechanisms.
* **The per-parcel level** tracks voxel count and depth; it is a description, not a mechanism.
* **Delay gradient** is weaker in short-TR studies, so acquisition may contribute; it was not pre-registered.
* **Alignment.** Brains are aligned rigidly; atlases are mapped by coordinates without nonlinear warping
  (JHU in FSL MNI space; the arterial atlas by a translation). Misalignment lowers the sensitivity to real
  atlas effects (see the territory bound).
* **Not corrected:** slice timing, EPI distortion, head motion, physiology.
* **Choices made after seeing data:** the voxel-count covariates were chosen after the two earlier sets were
  analysed; the orientation analysis came after all three sets were analysed.
* One subject per study; coarse parcels (about 90 voxels); within-hemisphere territory and tract tests only.

**Experiment that would test the conclusion.** Acquire resting BOLD in the same people twice, once with
front-back and once with left-right phase encoding, and with axial and sagittal slices, with cardiac and
respiratory recordings and diffusion tractography. If the left-right anisotropy is anatomical, it stays
left-right in all four acquisitions and is reduced after callosotomy; if it is an acquisition effect, it
rotates with the readout or slice axis. A breath-hold or CO2 challenge and one-sided carotid stenosis
would test vascular contributions; tractography-defined streamline density would test whether a tract
effect larger than our bound exists.

## New child questions and tree splits suggested

1. **`wm-lr-anisotropy`** (child of `wm-bold`): do closely aligned left-right deep-WM pairs (and mirror
   pairs) correlate more because of anatomy or acquisition? Use finer parcels or voxels, a calibrated
   direction null, and test against slice orientation (from image headers), phase-encoding direction,
   multiband factor and head motion across all corpus studies.
2. **`wm-delay-gradient`**: why does deep WM lag more at the back (0.07-0.08 s per cm), and why is the
   gradient weaker at short TR? Compare with arterial transit-time maps; test whether tasks shorten the
   delay (round 1: -0.41 s, then -0.20 s).
3. **`wm-tractography-coupling`**: does streamline density (not atlas profiles) predict deep-WM correlation
   beyond distance, against the same shift null?
4. **`wm-residual-structure`**: a reproducible pairwise pattern remains after distance, depth and parcel
   level (split-half r about 0.45); the left-right alignment explains part; venous territories and
   subcortical neighbours are other candidates.
5. A methods split for all of tree A2: **spatial-null calibration** (group-level permutation over atlas
   placements, not per-subject t-tests) for any atlas-attribute test.

## Files and reproduction

* `files/code/`: all code. Order: `make_split.py`, `make_split_c2.py` -> `get_atlases.sh` (third-party
  atlases into files/atlas) -> `make_wm_parcels.py`, `make_fine_parcels.py` (parcels are included) ->
  `set_arterial_translation.py` (`register_arterial.py` is the search that chose it) -> `make_pair_attrs2.py`
  (1,000-shift nulls, about 45 MB, not included) -> `driver2.py` / `driver3.py` (fetch or stream each shard;
  `extract.py`) -> `pairs_fc.py` -> `confirm2_tests.py` (round-2 battery), `perm_test.py`, `lag_perm.py`,
  `orient_test.py`, `orient_null.py`, `get_sidecars.py` -> `figures2.py`, `figures3.py`. Round 1: `make_pair_attrs.py`,
  `pair_model.py`, `homotopy.py`, `lag_model.py`, `confirm_tests.py`, `posthoc_checks.py`, `run_explore.sh`,
  `figures.py`. Early exploration: `driver.py`, `run_features.py`, `explore_depth.py`, `decode.py`,
  `explore_sync.py`. Set `READYNEURO_DIR` to a folder with the ReadyNeuro `rn_url.py` and manifests. Packaged
  scripts differ from the hashed versions only in this path setting (and, in `pair_model.py`, in loading
  cortical weights only when they are requested).
* `files/data/{disc,conf,c2}_pairs.npz`: per run, fc_gsr Fisher z for the 11,175 parcel pairs (float16),
  per-parcel delay and zero-lag correlation with the cortex; `*_runs.tsv` run metadata; `*_parcel.npz` per
  subject parcel voxel counts, depth and ventricle distance; `*_homotopy_map.npy`. With these and the
  regenerated `pair_attrs2.npz`, `ADD_NVOX=1 python perm_test.py ../data/c2 fc_gsr out.json` reproduces the
  pre-registered real-data tests, and `orient_test.py` the orientation tables. fc_raw / fc_lag matrices and
  the injected controls need the per-run features (re-extraction; not included because of the size limit).
* `files/atlas/`: parcels (`fine_parcels.npz`, `wm_centroids.npy`), the arterial-atlas registration
  (`arterial_to_mni_affine.npy`), real pair attributes and the shift vectors (`pair_attrs2_real.npz`,
  `pair_attrs_round1_real.npz`), and `third_party_sha256.txt`. Third-party atlases are not redistributed:
  TemplateFlow (MNI152NLin2009cAsym res-02 WM/CSF probability, brain mask, T2w, Schaefer-2018 100 parcels);
  FSL JHU atlases (labels, tract max-probability and probability maps); the Liu et al. arterial atlas and its
  b0 template (ADS repository github.com/Chin-Fu-Liu/Acute-stroke_Detection_Segmentation, data/template;
  CC BY-SA 4.0). The per-parcel labels and profiles in the atlas files are derived from these atlases; the
  original atlas terms (CC BY-SA 4.0 for the arterial atlas, the FSL licence for the JHU atlases) apply to
  those derived values in addition to the package licence.
* `files/results/round2_corrected/`: calibrated tests (`*_battery2.json` = pre-registered battery;
  `*_perm.json` = primary model; `*_perm_fc_gsr.json`, `_fc_raw`, `_fc_lag` = without voxel-count
  covariates unless named `_nvox`; `*_sim2_*` and `disc_sim_*` = injected controls; `*_lag_perm.json` =
  delay and forceps analyses). `files/results/orientation/`: line-orientation tests and acquisition
  metadata. `files/results/round1_original/`: round-1 outputs. `files/results/explore_v1/`: early
  exploration.
* `files/meta/`: study splits, every shard tried, both pre-registrations and their hashes.
