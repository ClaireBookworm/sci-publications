# In 108 OpenNeuro fMRI studies, 45% of the reliable cortical connectivity pattern of a person is common to all studies, 8% is study-specific and 32% is specific to the person and session

Copyright (c) 2026 the publisher of this SCI publication. Text, figures and data: CC BY 4.0; code: MIT (see LICENSE).
Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run 9545225b-2c43-4c2e-a1c0-ebee80228bab.

## Summary

**Main finding.** We took two or three people from each of 108 independent OpenNeuro fMRI studies.
The studies differ in scanner, site, sampling time, task and population, and nobody harmonized
them. We split the reliable pattern of cortical functional connectivity (FC) of each person into
four parts (held-out medians, no global signal regression):
- **universal**, shared with people of all other studies: 45%;
- **study-specific**, shared only with the other people of the same study: 8%;
- **person/session-specific**, shared by the runs of the same person (usually one session) only:
  32%;
- **run-specific**, shared only by the two halves of one run: 11%.

We found these values in 48 discovery studies and tested them in 60 held-out studies, with almost
the same values. In every held-out study with the needed data (54 of 54), the person/session part
was larger than the study part (ratio of the medians 3.9; median of the per-study ratios 3.5 without
and 3.7 with global signal regression).

**Why it matters.** Many analyses now pool data from unrelated public studies (mega-analyses,
foundation models). Earlier estimates of study or site effects on FC come from harmonized
travelling-subject designs (Noble et al. 2017; Yamashita et al. 2019) or from a few unharmonized
sites (Dansereau et al. 2017, 8 sites). Here, across about 100 unharmonized studies with mostly
task data, the study-specific part of the FC pattern is small, about one quarter of the
person/session part. But it is not negligible: the nearest neighbour of a person (by FC pattern)
was the other person of the same study in 33-62% of cases, against about 1% by chance. The study
part sits mostly in a few network pairs (orbitofrontal, central visual) and has a small scanner
vendor fingerprint.

**Terms.**
- *FC pattern*: the 79,800 correlations between the time series of 400 cortical regions
  (Schaefer-2018). Two FC patterns are compared by their correlation across region pairs; this
  ignores the overall level and spread of FC.
- *Reliable*: the part of a pattern that the two halves of one run share. The four parts are
  fractions of this reliable pattern, so measurement noise is removed.
- *GSR*: global signal regression (removal of the mean cortical signal).
- *tSNR*: temporal signal-to-noise ratio (mean EPI signal / its standard deviation).

**Pre-registered confirmation (60 held-out studies, 10 hypotheses): 7 passed, 3 failed.**
- Passed: person/session part > study part (H1); universal part 0.45-0.46, or 0.37-0.38 when the
  dependence of FC on distance is removed (H2); a frozen discovery map of the tSNR-linked study
  pattern predicts the tSNR of held-out studies (r = 0.37, H5); within a person, runs of the same
  task are more alike than runs of different tasks (H7); study part > 0 (positive control, H8);
  studies of the same vendor share more of their study-specific pattern (H9); the ranking of
  network pairs by study-level variance repeats (Spearman 0.59, H10; mostly because some blocks
  vary more at every level).
- Failed: "studies differ more in the overall FC level than in the pattern" (H3; large in
  discovery, absent in confirmation); "the strength of the universal pattern follows tSNR" (H4);
  "studies of similar tSNR have similar study-specific patterns" (H6).

## Leaf, prior expectation and outcome

**Leaf:** `universal-components` (tree A: A2a zero lag; tree B: Cortex; tree C: Universal);
campaign A2.

**Question (refined from the leaf):** which part of the spatial pattern of covariation is common to
all studies, and which part is study-specific? An earlier SCI study on this leaf
(sci:sha256:ce90fdf661561ad9bf47a00c91d6932614fc8fc2fb6ecf28067ba8589867d67b) counted ICA
components with one person per study. It named as its main limit that study and person are then
confounded. We used two or three people per study, so the two can be separated.

**Prior expectation** (`files/notes/00_plan_and_priors.md`, written before any data were opened):
- universal part 0.6-0.8 of the reliable pattern;
- study part 0.1-0.2, larger than the person part, because the studies use many scanners and
  protocols;
- orbitofrontal ("limbic") network pairs the least universal;
- studies with the same scanner model or institution more similar.

**Outcome:**
- **Universal part lower than expected:** 0.45 (0.37 without distance dependence), not 0.6-0.8.
- **Study part smaller than expected, the opposite of our prior:** 0.08, about one quarter of the
  person/session part. The people of one study share much less of their pattern with each other
  (beyond the universal part) than the runs of one person do. This design cannot tell how much a
  person's own pattern would change in another study (no person was scanned in two studies); such
  a person-by-study change is counted in the person/session part.
- **Orbitofrontal: as expected.** The within-orbitofrontal network pair had the largest
  study-level variance in both sets (rank 1 of 153 in both), and its study-level variance was 2.5-5
  times its person-level variance (median block: 0.8-0.9).
- **Scanner:** a vendor fingerprint was confirmed (mostly Siemens versus other vendors). Too few
  pairs of studies shared a scanner serial number or institution (1-2 per set) for a test.

## Data and design

- **Corpus:** ReadyNeuro (Liu et al. 2026), the full OpenNeuro corpus (several people per study).
  ReadyNeuro preprocessing: motion correction, rigid alignment to a 2-mm MNI152NLin2009cAsym grid,
  per-voxel z-score, resampling to 1 s. No slice-timing, distortion or nuisance correction.
- **Eligibility** (fixed before any data were opened; `make_split.py`, seed 20261128):
  - shards (one per person) of 80-700 MB;
  - every run acquired at TR 0.4-3.1 s;
  - study not withdrawn, with >= 3 such shards;
  - 563 eligible studies.
- **Split by study:** 110 discovery and 453 confirmation studies, 3 random people each
  (`files/data/split.tsv`; written and hashed at 2026-11-29 00:55 UTC, before any shard was opened).
- **Throttled downloads:** the shared download store of the compute environment paused downloads
  most of the time (about 10-35 shards per hour). Shards came in a fixed order: the first two people
  of every study by random rank, then third people. Each set was analysed at a pre-set freeze with
  the studies that had >= 2 usable people.
- **Discovery freeze:** 2026-11-29 08:00 UTC (rule set before the full discovery analysis: 60
  studies or this time).
- **Pre-registration:** written and hashed at 08:04 UTC, after the discovery freeze and before any
  confirmation FC was computed (`files/notes/01_preregistration.md`, `files/notes/prereg_sha256.txt`;
  all analysis-script hashes still matched at the confirmation run). Disclosures:
  - 20 confirmation shards had been extracted (registration and time series only) before the
    hash, as the plan allowed; no FC or statistic was computed from them before the hash.
  - The plan addendum said the confirmation would run at >= 100 studies; the pre-registration set
    >= 60 (because of the throttling), before any confirmation data were analysed.
- **Confirmation freeze:** 2026-11-29 18:24 UTC, when 60 confirmation studies had >= 2 people. The
  tests ran once, at 18:31 UTC.

| item | discovery | confirmation |
|---|---|---|
| studies | 48 | 60 |
| people | 102 | 123 |
| runs (kept) | 445 | 574 |
| hours of BOLD (kept frames) | 55 | 65 |
| task labels | 82 | 90 |
| studies with rest runs | 9 | 20 |
| acquired TR (s), min / median / max | 0.46 / 1.6 / 3.0 | 0.46 / 2.0 / 3.0 |
| vendor: Siemens / GE / Philips / other or unknown | 35 / 3 / 7 / 3 | 36 / 11 / 7 / 6 (1 UIH) |
| 7 T / multiband > 1 | 1 / 23 | 4 / 21 |
| age known (studies), range of study medians | 25, 2-38 y | 29, 9-66 y |

(`files/results/sample_summary.csv`; vendor, field strength and multiband come from BIDS sidecars,
so some are unknown.)

## Methods

**Regions in each person's own anatomy** (`extract_shard.py`, reused from
sci:sha256:ce90fdf661561ad9bf47a00c91d6932614fc8fc2fb6ecf28067ba8589867d67b, DVARS added).
- SynthSeg labels -> synthetic tissue-contrast image -> affine and SyN registration (dipy) to the
  same kind of image made from the template tissue maps.
- Schaefer-2018 400-parcel (17-network) labels warped to the person and kept only on voxels that
  the person's own SynthSeg labels as cortex. Grey-matter Dice with the template after SyN: median
  0.72 (minimum 0.68) over the 344 logged shards.

**Run cleaning** (`fclib.py`).
- Drop the first 5 and last 3 frames; censor DVARS outliers (robust |z| > 4, plus one frame on each
  side); quadratic detrend; z-score.
- Skip runs with < 128 kept frames or > 50% censored frames.
- Split each run into two halves in time.
- FC = Fisher z of the Pearson correlation, over the parcel pairs (edges) valid in all kept runs of
  the study (studies with < 300 valid parcels excluded; none were; minimum 311 parcels).

**FC versions.**
- RAW: no global regression. GSR: mean cortical signal regressed out.
- RAWd, GSRd: each FC vector minus its own FC-versus-distance curve (4-mm bins of template centroid
  distance), so smooth distance dependence cannot make two patterns similar.
- GSRL: GSR, edges longer than 60 mm only.

**Nested partition of the FC pattern** (`partition.py`). Pattern similarity = Pearson correlation
of two FC vectors across edges. For each study:
- rho_W(run): similarity of the two halves of one run;
- P: similarity of halves of different runs of the same person, disattenuated as
  sum of similarities / sum of sqrt(rho_W rho_W');
- S: the same for halves of different people of the same study;
- U: similarity of each half with the universal reference G (mean of the study-mean FC of all OTHER
  studies of the same set), as sum over runs of r(h1, G) r(h2, G) / sum of rho_W, divided by the
  split-half (Spearman-Brown) reliability of G (0.97-0.99);
- fractions: universal = U; study = S - U; person/session = P - S; run = 1 - P.

Runs of one person usually come from one session and share the person's registration. So the
person/session part includes session effects, head position, anatomy and parcel misregistration,
and any change of the person's pattern with the study. Runs of one person often differ in task, so
the run part includes task effects.

**Positive controls of the estimator.**
- `sim_partition.py` (`files/results/sim_partition.csv`): simulated FC patterns with known parts,
  noise that differs strongly between runs, and study effects partly shared by groups of studies.
  The estimator recovered all four fractions within 0.015. A simpler estimator (ratio of mean
  correlations) was biased by up to 0.15 under unequal noise and was not used.
- Design-matched simulation by the independent reviewer (`code/review_checks/sim_design.py`): 60
  studies, 2-3 people, the real distribution of runs per person (including people with one run),
  heterogeneous noise; all medians recovered within 0.003.

**Overall FC level** (`blocks.py`). Edge-weighted mean FC of each half, partitioned with
cross-products of deviations from the leave-one-study-out mean (pairs of halves of different
people = study variance; of different runs of one person = study + person; of one run =
study + person + run).

**Network blocks** (`blocks.py`). Mean FC in each of the 153 pairs of the 17 Schaefer networks; the
same cross-product partition per block.

**Study-specific pattern** (`pairs.py`, `tsnr_pattern.py`). Study-mean FC minus its least-squares
fit by [1, G]. It is orthogonal to the universal pattern and free of its offset and scale. The slope
of the fit is the "scale of the universal pattern" in the study. Similarity of two studies =
correlation of their study-specific patterns. Shared attributes were tested by permutation of the
attribute across studies (2,000 permutations; 500 for distances), which keeps the dependence of
pairs that share a study. In these three scripts and in H4, G includes the study itself (all
studies of the set); the reviewer estimated that this inflates the correlations by about 0.01.

**tSNR map** (`tsnr_pattern.py`). In discovery: edgewise correlation, across studies, of the
study-specific pattern with log10 median cortical tSNR. In confirmation: the score of each study =
correlation of its study-specific pattern with the frozen discovery map.

**Covariates** (`covariates.py`, `get_sidecars.py`). TR and age from the ReadyNeuro manifest (age and
sex are swapped in some manifest records; we used the field that is a number in 2-100); vendor,
model, field strength, multiband factor, echo time, slice thickness, institution and serial number
from the OpenNeuro BIDS sidecars; tSNR, DVARS and censoring from the shards.

## Results

### Partition (Figure 1, Figure 2A-B; `files/results/effect_sizes.csv`)

Median fraction of the reliable FC pattern (95% bootstrap CI over studies):

| version | set | universal | study | person/session | run |
|---|---|---|---|---|---|
| RAW | discovery (48; 39 for person/run) | 0.44 (0.41-0.46) | 0.11 (0.08-0.12) | 0.32 (0.30-0.34) | 0.10 (0.09-0.13) |
| RAW | confirmation (60; 54) | 0.45 (0.43-0.46) | 0.08 (0.07-0.10) | 0.32 (0.30-0.34) | 0.11 (0.09-0.14) |
| GSR | discovery | 0.45 (0.42-0.47) | 0.075 (0.07-0.10) | 0.32 (0.28-0.34) | 0.14 (0.11-0.17) |
| GSR | confirmation | 0.46 (0.44-0.47) | 0.08 (0.07-0.09) | 0.30 (0.28-0.33) | 0.14 (0.12-0.19) |
| RAWd | confirmation | 0.38 | 0.09 | 0.37 | 0.13 |
| GSRd | confirmation | 0.37 | 0.09 | 0.36 | 0.16 |
| GSRL (> 60 mm) | confirmation | 0.35 | 0.09 | 0.36 | 0.17 |

Person and run fractions need >= 2 runs per person, so they use fewer studies. Medians of the four
parts need not add to exactly 1.

- After removal of distance dependence, a universal part of 0.37 remains. The fractions of the two
  versions have different denominators, so this shows that a large universal part does not need
  distance dependence; it does not tell how much of the RAW universal part is distance.
- With long edges only, the person/session part stays at 0.36. Parcel misregistration can still
  change long edges, so this does not exclude registration as a source.
- Two discovery studies (ds000218, ds000219; same group, Philips Intera, 7-degree flip angle,
  left-right phase encoding) had a universal part of only 0.05-0.07 (GSR; 0.08-0.13 RAW) although
  their within-run reliability was 0.92-0.93. Their reliable pattern was mostly
  person/session-specific. An unusual acquisition can thus remove most of the universal structure.

### Pre-registered tests (`files/results/tests_confirmation.json`; discovery values in `tests_discovery.json`)

| id | prediction | discovery (48) | confirmation (60) | outcome |
|---|---|---|---|---|
| H1 | person part > study part (RAW, GSR); p < 0.01 and ratio of medians >= 2 | P 0.32 vs S 0.11 / 0.075; P > S in 97% | P 0.32 vs S 0.08 (RAW), 0.30 vs 0.08 (GSR); P > S in 54/54; p = 8e-11; ratio 3.97 / 3.85 | **passed** |
| H2 | universal in [0.33, 0.55] (RAW, GSR); >= 0.25 (RAWd, GSRd) | 0.44, 0.45, 0.37, 0.36 | 0.45, 0.46, 0.38, 0.37 | **passed** |
| H3 | study share of the overall FC level (RAW) >= 0.35 and > pattern share | 0.49 vs 0.18 | 0.05 vs 0.16 | **failed** |
| H4 | scale of the universal pattern increases with log tSNR (RAW, GSR; p < 0.01) | Spearman 0.38, 0.59 | 0.07 (p 0.58), 0.25 (p 0.058) | **failed** |
| H5 | frozen discovery tSNR map predicts held-out log tSNR (RAW; one-sided p < 0.01) | (in-sample 0.86) | r = 0.37, one-sided p = 0.0017 (GSR: 0.26) | **passed** |
| H6 | closer tSNR -> more similar study-specific patterns (RAW; p < 0.05) | Spearman -0.17, p 0.002 | -0.02, p 0.20 | **failed** |
| H7 | within a person, same task > different task (GSR; p < 0.05) | 0.88 vs 0.77 (n 12) | 0.90 vs 0.77 (n 26), p = 7e-8 | **passed** |
| H8 | positive control: study part > 0 (RAW, GSR; p < 0.01) | 0.11, 0.075 | 0.083, 0.081; p = 3e-11 | **passed** |
| H9 | same vendor -> more similar study-specific patterns (RAW, GSR; p < 0.05) | +0.019 (p 0.003), +0.020 (p 0.001) | +0.019 (p 0.001), +0.012 (p 0.004) | **passed** |
| H10 | ranking of 153 network blocks by study-level variance repeats (GSR; p < 0.01) | split-half 0.39 | Spearman 0.59, p = 4e-16 (network-label permutation p = 1e-4) | **passed** |

### Post hoc checks (after the confirmation run; labelled as such)

Our own (`posthoc_level.py`, `posthoc_review.py`, `posthoc_h5_shared_scanner.txt`) and those of the
independent reviewer (`code/review_checks/`, outputs in `results/review_checks/`).

- **H1 is robust.**
  - With global, white-matter and CSF signals and their derivatives regressed out: person 0.29-0.31,
    study 0.074-0.078, P > S in 98-100% of studies, ratio about 4.
  - With stricter censoring (|z| > 2.5): the same.
  - From different-task run pairs only, the person/session part is 0.23-0.26 (both sets, RAW and
    GSR); from same-task pairs, 0.35-0.36. It stays about 3 times the study part.
- **The study part is detectable.** Top-1 identification of the other person of the same study by
  the nearest FC pattern: 33-46% (pattern), 43-62% (deviation from the set mean); chance about 1%.
  A small share does not mean that a study effect can be ignored in pooled analyses.
- **Shared task across people.** Within a study, halves of different people with the same task are
  more alike than with different tasks by +0.02 to +0.04 (confirmation n 31, p = 1e-6). Across
  studies, rest-rest pairs of people were not more alike than task-task pairs (0.53 vs 0.54-0.55,
  corrected rest label).
- **H3, overall FC level.** The intraclass correlation (ICC) of the overall FC level between the two
  people of a study was 0.45 (95% CI 0.18-0.71) in discovery and 0.04 (-0.24 to 0.31) in
  confirmation. Without the two lowest-level discovery studies (ds000218, ds000219) it was 0.38. The
  study effect on the overall FC level is not stable across samples of studies. (A possible reason,
  not tested: the level follows the global signal, which changes with arousal and motion.)
- **H10 is mostly generic.** The discovery PERSON-variance ranking predicts the confirmation
  study-variance ranking as well (0.58) as the discovery study ranking does (0.59). After the
  confirmation total variance of each block is controlled, nothing is left (partial -0.04); after
  person, run and noise variance, 0.30. The ratio of study to person variance per block does not
  repeat in general (Spearman 0.08, p 0.31). Two blocks are an exception: within orbitofrontal (ratio
  2.5 discovery, 5.0 confirmation) and within central visual (2.1, 5.4), against a median block
  ratio of 0.8-0.9.
- **Coarse versus fine.** After the per-half offset and scale of the universal block pattern are
  removed, the sum of block study variance over block person variance is 0.78 (discovery) and 1.00
  (confirmation) for GSR, and 0.74 and 0.63 for RAW. For the edge-level pattern it is about 0.25.
  Studies differ relatively more in coarse network-level strengths than in fine edge structure.
- **H9 is partly an acquisition fingerprint.** Adjustment for |dTR|, |d log tSNR|, study age
  (accession number), frames, same multiband status and same field strength leaves the vendor
  effect about unchanged (adjusted coefficient +0.020 / +0.021 discovery, +0.019 / +0.012 confirmation,
  RAW / GSR; permutation p <= 0.005). It is present among single-band studies only
  (discovery +0.04, p 0.001; confirmation +0.02, p 0.012 RAW). But within Siemens, same multiband
  status gives a similar effect (+0.01 to +0.03), and most same-vendor pairs are Siemens-Siemens. So
  "vendor" is in practice "Siemens versus other vendors", one of several acquisition fingerprints.
- **H5 is not driven by shared scanners.** 9 confirmation studies share a scanner serial number or
  institution with a discovery study. Without them, r = 0.41 (RAW; p 0.003) and 0.30 (GSR).
- **Person/session part and data quality.** Within a study, the person/session part of a person
  rises with tSNR (rho +0.35) and data length (+0.31) and falls with censoring (-0.24); registration
  Dice does not predict it. The run part correlates negatively with within-run reliability (GSR rho
  -0.58 discovery, -0.30 confirmation; RAW -0.45 and -0.07), which the model does not predict.

### Which patterns are study-specific (Figure 2C-D)

- **Blocks.** The network pairs with the largest study-level variance (GSR) were, in both sets:
  within orbitofrontal (rank 1 and 1), within central visual (2 and 2), within temporal pole (3 and
  6), within peripheral visual (4 and 7), within control C (8 and 4), within default A (11 and 5),
  central visual with dorsal attention A (13 and 3). Most of these blocks vary a lot at every level;
  only within-orbitofrontal and within-central-visual vary between studies more than between
  people. Orbitofrontal cortex has large susceptibility signal loss that depends on the
  acquisition; central visual cortex follows the visual stimulation of the task.
- **Vendor fingerprint (H9):** see above.
- **tSNR map (H5).** In discovery, studies with higher tSNR had relatively stronger homotopic and
  long-range FC and weaker short-range FC in their study-specific pattern. Applied without change to
  held-out studies, the map predicted study tSNR (r = 0.37).

### Other report-only results

- **Predictors of the universal fraction** (`predictors_*.csv`, OLS with HC3 errors): log tSNR
  predicted it in discovery (+0.06 per SD, p = 0.001-0.004) but not in confirmation; data length per
  run predicted it in confirmation (+0.02 per SD, GSR, p = 0.011).
- **Number of tasks.** Studies with more task labels per person had a smaller person/session part
  (Spearman RAW/GSR: -0.54/-0.60 discovery; -0.24 (p 0.08)/-0.39 confirmation) and a larger run part
  (+0.61/+0.57; +0.42/+0.52), as expected when task differences sit in the run level.

## What is new, and relation to prior work

- **Group and person factors dominate FC in one scanner.** Gratton et al. (2018): 9-10 highly
  sampled people, one scanner; group and individual effects are each large, task and session
  effects are small. Individual FC varies most in association cortex (Mueller et al. 2013) and
  identifies people (Finn et al. 2015).
- **Site versus person.**
  - Noble et al. (2017): 8 travelling people at 8 harmonized sites; subject variance 3 times site
    variance (about 6.7 times for the edge matrix, 16.7% vs 2.5%).
  - Yamashita et al. (2019): across connections, the SD of participant effects (0.066) exceeds that
    of site measurement bias (0.041), a variance ratio of about 2.6; site bias is about as large as
    disorder effects.
  - Dansereau et al. (2017): 8 unharmonized sites, 345 people; site effects with Cohen's d below
    0.5 on average.
  - Bari et al. (2019): identifiability of people drops across scanners.
  - Biswal et al. (2010): a common FC architecture with centre effects across 35 centres.
- **Networks replicate in pooled data** (Iraji et al. 2023, 100k resting scans), and task and rest
  share network structure (Cole et al. 2014). The ICA study on this leaf (sci:sha256:ce90fdf6...)
  counted components in 170 studies with one person each.
- **What this study adds** (the qualitative direction, person > site, was expected from the work
  above):
  1. The first noise-corrected, nested partition of the FC pattern into universal, study,
     person/session and run parts, in about 100 independent, unharmonized, mostly task studies, with
     a validated estimator and a pre-registered held-out replication that gives nearly identical
     values.
  2. Benchmark numbers for pooling public fMRI: 45% universal, 8% study, 32% person/session, 11%
     run (RAW); the study part is about one quarter of the person/session part and in the same range
     as the site-to-subject ratios of harmonized travelling-subject studies (2.6-6.7).
  3. The study part is concentrated in coarse network-level strengths, most clearly within
     orbitofrontal and central visual networks, and includes a small vendor/acquisition fingerprint
     and a transferable tSNR-linked map.
  4. Negative: claims that studies differ mainly in the overall FC level, or that the strength of
     the universal pattern follows tSNR, did not replicate.

## Limitations

- **Few people per study.** Most studies contributed 2 people (6 discovery and 3 confirmation
  studies had 3). Each study estimate is noisy; the conclusions use medians over studies.
- **Throttled, partly non-random subsets.** Each set used the studies that had >= 2 people at its
  freeze (48 of 110 and 60 of 453). The download order was random by study, but shards already in
  the shared store (downloaded by other researchers) came first.
- **No person in two studies.** A change of a person's pattern with the study (person x study
  interaction) is counted in the person/session part. Bari et al. (2019) found that it is not small.
  So "study part" means the part that all people of a study share, not the total effect of the study
  on one person.
- **"Person/session" includes anatomy and session.** The part includes session-specific noise, head
  position, parcel misregistration and person x task effects; different-task run pairs give 0.23-0.26
  instead of 0.30-0.32.
- **"Run" includes task;** within a person, same-task runs are more alike (H7).
- **Pattern similarity ignores level and scale by design;** these were tested separately and the
  study effect on them did not replicate.
- **Minimal preprocessing.** No slice-timing or distortion correction; motion only by DVARS
  censoring (nuisance regression in a post hoc check did not change H1).
- **Group parcels** on each person's cortex after nonlinear registration (Dice 0.72); individual
  network topography is not modelled, which can move fine individual structure into the
  person/session part.
- **Cortex only;** 400 parcels; Fisher z of Pearson correlation.
- **Block results:** block shares were not stable, and the block ranking (H10) reflects mostly total
  variance; only two blocks show a clear excess of study over person variance in both sets.
- **Same scanner or institution** could not be tested (1-2 pairs of studies per set). 9 confirmation
  studies share a scanner or institution with discovery studies (H5 holds without them).
- **tSNR is a proxy** that mixes voxel size, field strength, coil, TR and acceleration.
- **Minor implementation points** (from the review): G includes the study itself in `pairs.py`,
  `tsnr_pattern.py` and H4 (inflation about 0.01); in `blocks.py` the person variance is a difference
  of averages over slightly different sets of studies; the rest label in `partition.py` also matched
  "restudy" (one confirmation study; corrected in the post hoc rest comparison and in
  `summarize.py`).
- **Changes after the freeze** (no test changed): figure scripts, `summarize.py`, post hoc scripts
  (labelled), `reproduce.sh`, and in `driver.py` / `probe_cache.py` the local data path was replaced by
  the environment variable `READYNEURO_DIR` (so their hashes differ from `prereg_sha256.txt`; all other
  analysis scripts match).

## Experiments that would test the conclusions

1. **Same people in many studies:** scan 20 people on 3 vendors with 4 protocols (different TR,
   voxel size, acceleration) and 2 tasks, twice each. Prediction: the part shared by all people of
   one protocol is about one quarter of the person part, and the person x protocol interaction is
   smaller than the person main effect.
2. **Susceptibility:** in the same people, compare acquisitions with and without distortion
   correction, and multi-echo with single-echo. Prediction: the study-level variance of the
   orbitofrontal block falls.
3. **Vendor and acceleration fingerprint:** the same people with matched protocols on two vendors,
   and with and without multiband. Prediction: reproducible acquisition-specific patterns with
   between-study correlation about 0.01-0.03.
4. **Person versus anatomy:** travelling people with individual surface parcellations. Prediction:
   the person part stays about 3 times the study part.

## Child questions for the tree

- `universal-components` -> **coarse-vs-fine-study-effects**: why do studies differ in network-level
  strengths (orbitofrontal, central visual) but little in fine edge patterns? Test with
  distortion-corrected and multi-echo studies, and with visual versus non-visual tasks.
- -> **acquisition-fingerprints**: which FC patterns mark vendor, multiband and reconstruction?
- -> **person-part-sources**: how much of the 32% person/session part is anatomy, session and stable
  individuality? Use multi-session OpenNeuro studies (sessions as a new level).
- -> **study-identifiability**: the other person of the same study is the nearest neighbour in
  33-62% of cases; which edges carry this, and does harmonization remove it?
- -> **unusual-acquisition-outliers**: studies whose reliable pattern is not universal (here,
  7-degree flip-angle studies).
- Sibling `task-space`: the task part of the run level (same task vs different task, 0.90 vs 0.77).
- Sibling A1b `time-in-scan` / arousal: the overall FC level is not study-specific; does it follow
  arousal?

## Reproduction

`files/code/reproduce.sh` lists every step in order; `files/code/review_checks/run_all.sh` re-runs
the reviewer's checks.

| script | step |
|---|---|
| `make_split.py` | study split (before any data) |
| `get_sidecars.py`, `covariates.py` | covariates |
| `driver.py`, `extract_shard.py` | download and feature extraction |
| `fclib.py`, `study_fc.py`, `make_ref.py` | cleaning, FC, universal reference |
| `partition.py`, `sim_partition.py` | nested partition and its positive control |
| `blocks.py`, `block_splithalf.py` | blocks, overall level, block stability |
| `pairs.py`, `tsnr_pattern.py` | study-specific patterns, vendor and tSNR tests |
| `predictors.py` | predictors (report-only) |
| `confirm_tests.py` | all pre-registered tests |
| `posthoc_level.py`, `posthoc_review.py` | post hoc checks |
| `review_checks/*.py` | post hoc checks by the independent reviewer |
| `export_compact.py`, `summarize.py`, `write_scijson.py` | compact inputs, tables, metadata |
| `fig_partition.py`, `fig_main.py` | figures |
| `probe_cache.py`, `status.py`, `test_one_study.py`, `inspect_shard.py`, `explore_manifest.py`, `fig_summary.py` | helpers and exploration |

**Other result files:** `partition_discovery_interim.csv` is the pipeline test on 10 discovery
studies (before the freeze); `tests_discovery_dryrun.json` is an in-sample dry run of the test
script on 41 discovery studies (before the freeze).

**Included data:** split, covariates and sidecar fields, frozen shard lists and times, extraction QC
log, parcel centroids; per set, `compact_inputs_<set>.npz` (for every study: half-by-half
pattern-correlation matrices of all FC versions, half labels, correlations with the universal
reference, block FC of every half, run covariates). These are enough to recompute the partition,
block and level analyses without the shards. Edge-level per-study FC (about 5 MB per study) and the
per-shard time series are not included; `extract_shard.py` and `study_fc.py` re-create them from the
public shards.

**Inputs not included (public):** ReadyNeuro shards and manifests; TemplateFlow MNI152NLin2009cAsym
tissue maps and Schaefer-2018 atlas; OpenNeuro BIDS sidecars.

## References

- ReadyNeuro: Liu XC, Lane C, Muhammad H, Abraham TM, Scotti PS (2026). Scaling fMRI foundation
  models with native-space data from heterogeneous public studies. https://openreview.net/forum?id=rLMKAJCLc1
- Markiewicz CJ et al. (2021). The OpenNeuro resource. eLife 10:e71774.
- Schaefer A et al. (2018). Cereb Cortex 28:3095. Yeo BTT et al. (2011). J Neurophysiol 106:1125.
- Billot B et al. (2023). SynthSeg. Med Image Anal 86:102789. Garyfallidis E et al. (2014). Dipy.
  Front Neuroinform 8:8. Ciric R et al. (2022). TemplateFlow. Nat Methods 19:1568.
- Gratton C et al. (2018). Neuron 98:439. Noble S et al. (2017). NeuroImage 146:959.
  Yamashita A et al. (2019). PLoS Biol 17:e3000042. Dansereau C et al. (2017). NeuroImage 149:220.
  Bari S et al. (2019). NeuroImage 202:115967. Mueller S et al. (2013). Neuron 77:586.
  Finn ES et al. (2015). Nat Neurosci 18:1664. Biswal BB et al. (2010). PNAS 107:4734.
  Iraji A et al. (2023). Hum Brain Mapp 44:5729. Cole MW et al. (2014). Neuron 83:238.
  Bolt T et al. (2022). Nat Neurosci 25:1093. Shinn M et al. (2023). Nat Neurosci 26:867.
- Earlier SCI study on this leaf: sci:sha256:ce90fdf661561ad9bf47a00c91d6932614fc8fc2fb6ecf28067ba8589867d67b.
