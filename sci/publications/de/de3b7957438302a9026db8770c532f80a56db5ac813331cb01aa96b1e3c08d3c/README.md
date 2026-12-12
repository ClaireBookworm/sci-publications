# Psychiatric burden moves mainly GrimAge's smoking surrogate, social disadvantage also its proteins

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

GrimAge is the most widely used second-generation epigenetic clock in studies of stress, trauma,
psychiatric illness and social disadvantage. It combines DNA-methylation (DNAm) surrogates of seven
plasma proteins with a DNAm estimate of smoking pack-years (Lu et al. 2019). Because GrimAge is an
**exactly linear** function of these eight components, any exposure effect on it splits, in years and
with no adjustment, into a pack-years part and a protein part. For each exposure we report the share
carried by the pack-years term, with a bootstrap 95% CI, against two references:
- the **proportional baseline**, the share expected if the exposure moved GrimAge in proportion to each
  part's variance;
- **calibration exposures**: tobacco (share near 1) and BMI (at the baseline, with a significant protein part).

We applied the split in four sets of cohorts:
- every open blood methylation cohort we could find with a **psychosocial exposure** (stress, trauma,
  PTSD, depression, childhood abuse or psychiatric burden) and age: the Grady Trauma Project (450K
  n = 422; EPIC n = 795) and the Max Planck Institute of Psychiatry BeCOME/OPTIMA sample (EPIC
  n = 420);
- the public NHANES 1999–2002 DNAm file (n = 2,532, aged 50+), for socioeconomic position;
- four further NHANES exposures, pre-registered before we opened them.

**Psychiatric burden behaves like tobacco.**
- In MPIP, Yusupov et al. 2023 reported that psychiatric burden accelerates GrimAge. The effect reproduces with
  the authors' covariates (*p* = 2 × 10⁻⁶).
- Its pack-years share is 0.94 [0.75, 1.40], against a baseline of 0.52. That matches tobacco
  (0.96 [0.83, 1.12]) and cotinine (0.83 [0.80, 0.87]).
- The protein part is +0.05 years (upper 95% bound 0.27, against a total of 0.80). Tobacco itself moves the
  protein part a little (cotinine: 17% of its effect), so "mainly", not "only".
- **In the same cohort, the burden share exceeds the BMI share** (paired-bootstrap difference 0.46
  [0.06, 1.25]).
- The authors' smoking class keeps 89% of the effect. A smoking score built from CpGs outside
  DunedinPoAm removes 76% of the burden → DunedinPoAm effect.
- **Grady points the same way, imprecisely.**
  - Trauma count (as in Katrinli 2020) and current stress have shares of 0.89 [0.46, 1.91] and
    0.81 [0.53, 1.45]. Both CIs include the baseline (0.58–0.65).
  - Across all 12 psychosocial pairs, the protein part never reaches significance (smallest
    *p* = 0.18), but the Grady bounds are loose (up to 0.37 years).

**Social disadvantage moves both parts: the pack-years part largely through measured smoking, the protein part partly through adiposity.**
- **At baseline (exploratory: education and income were analysed after an internal review had reported
  them).** In NHANES, low education and low income raise GrimAge with shares of 0.61 and 0.63, at the
  baseline (0.62) and below cotinine's share (paired difference 0.21 [0.10, 0.33]).
- **Part of it is smoking.** Adjusting for serum cotinine removes almost all of the pack-years part
  (0.42 → 0.06 years for education). The protein part remains (0.25 → 0.18 years, *p* = 0.0006).
- **Adiposity accounts for part of the rest.** Among cotinine-verified never-smokers the protein part
  is still significant (*p* = 0.004 and 0.021). Adding BMI and diagnosed diabetes (pre-registered v09)
  shrinks it in the same sample (`v10_attenuation.csv`). The BMI-only versions had been seen before
  pre-registration (education *p* = 0.037, income 0.20).

  | Exposure | Protein part removed by BMI + diabetes [95% CI] | *p* after adjustment |
  |---|---|---|
  | Education | 38% [17%, 113%] | 0.07 (GrimAge2: 37% [20%, 76%], *p* = 0.013) |
  | Income | 64% [25%, 295%] | 0.43 |
  | Food insecurity | 31% | — (GrimAge2 still *p* = 0.017) |

- **In all participants,** BMI removes only 14–18% of the protein part that remains after cotinine, and
  that part stays significant (*p* = 0.003 and 0.001).
- **Former smoking may contribute.** In all participants, a protein part remains after cotinine and BMI
  (*p* = 0.003). It may partly reflect former smoking, which cotinine does not measure.

**The pre-registered NHANES exposures are either tobacco-like or at the baseline** (v09; Figure 1B).

| Exposure | Pack-years share [95% CI] | Position | Prediction |
|---|---|---|---|
| Not married | 0.82 [0.68, 0.99] | toward tobacco | held |
| Heavy alcohol | 0.76 [0.67, 0.86] | toward tobacco | held |
| Food insecurity | 0.63 | at baseline | failed (predicted < 0.5) |
| Physical inactivity | 0.61 | at baseline | failed (predicted < 0.5) |

- **Heavy alcohol in never-smokers.** Its pack-years term is still significant (0.21 yr, *p* = 0.005;
  share 0.73 [0.35, 2.26] against a never-smoker baseline of 0.36). The "smoking" surrogate may therefore
  not be pure tobacco, but the never-smoker definition (cotinine < 1 ng/mL) admits second-hand smoke,
  which may be commoner among heavy drinkers.
- Of nine v09 predictions, six held, two failed and one is ambiguous.

**What is new, against prior work.**
- Earlier component analyses in schizophrenia and major depression found pack-years the main but not
  the only driver (Higgins-Chen 2020; Protsenko 2021; Shirai 2024). Studies of childhood adversity and
  PTSD also reported protein surrogates (Joshi 2023; Na 2022; Shindo 2023).
- This paper adds:
  - the exact weighted split in years, with CIs, a proportional baseline, calibration rows and paired
    contrasts;
  - its application to every open psychosocial GEO cohort;
  - the reproduction and localisation of the Yusupov result;
  - smoking scores built from CpGs outside the clock;
  - a pre-registered NHANES fingerprint separating tobacco-like exposures from those at the baseline.
- The psychiatric and socioeconomic results come from different populations. The within-cohort paired
  contrasts (burden vs BMI; cotinine vs education) are the direct comparisons.


**GrimAge2.** GrimAge2 adds DNAm surrogates of CRP and HbA1c but reuses the same pack-years surrogate,
so its pack-years result is not independent of GrimAge's. The new test is whether the two added terms
carry psychosocial effects (pre-registered v08). They do not:
- **No pair reaches FDR < 0.05 on either term.** The only nominal one is Grady current stress → CRP
  term, +0.17 years, *p* = 0.028.
- **The MPIP null rules out a BMI-sized route.** Burden moves the CRP term by +0.02 years
  [−0.11, +0.14]. In the same cohort BMI moves it by +0.36 years per SD (*p* < 10⁻⁷), so a CRP route of
  BMI's size would have been seen.
- **These are nulls on DNAm surrogates, not on inflammation.** The GrimAge2 CRP surrogate explains
  about 17% of plasma CRP (Li et al. 2026).

**Two further results.**
- **Age clocks.** Horvath, Hannum and PhenoAge give 3 nominal hits in 42 exposure–cohort tests, none
  significant after FDR. This includes a buccal cohort of children (GSE94734) and agrees with the
  PGC-PTSD meta-analysis (Wolf 2018).
  - **Zannas et al. 2015 in its own deposit:** depending on covariates, the cumulative-stress → Horvath
    estimate is 0.08–0.24 (published 0.18–0.34). It is not significant with cells, age and sex (0.13,
    *p* = 0.10), and nominally significant with their lifestyle adjustment (0.23, *p* = 0.02). This
    re-analyses the same data; it is not a replication.
- **DNAmTL in Grady.** Lifetime stress shortens the DNAm telomere estimate (DNAmTL) at FDR < 0.05 on
  450K, and current stress moves EpiTOC2 (FDR 0.008). Most of the DNAmTL and Zhang-score signal is
  naive-to-memory T-cell composition plus smoking: tests with *p* < 0.05 fall from 14 of 18 with six
  cell types, to 8 with a smoking score added, to 3 with 12 cell types and the smoking score.
  - The three survivors are cumulative stress, personal stress and childhood abuse → DNAmTL. They are
    nominal (*p* ≈ 0.01; FDR ≈ 0.06) and do not appear in the children.

![Figure 1](files/figures/fig1.png)

**Figure 1. (A)** Effect of each exposure on three age clocks, in SD of age acceleration per exposure
SD with 95% CI. Models adjust for age, sex and blood-cell fractions; the children's model also adjusts
for ancestry, plate and an immune fraction. **(B)** Share of the GrimAge effect carried by the
pack-years term, with 95% bootstrap CI. The black tick is the proportional baseline, the share expected
if the exposure moved GrimAge in proportion to each part's variance. Grey rows are calibration
exposures (tobacco, cotinine, BMI), red rows psychosocial exposures in GEO, and blue rows NHANES exposures
(* = pre-registered v09, opened after pre-registration). **(C)** Grady exposures on DNAmTL and the Zhang mortality score under three
adjustments; each line is one exposure × score × platform.

## Cohorts

| Dataset (accession) | n, tissue, array | Exposures | Published claim re-analysed |
|---|---|---|---|
| Grady Trauma Project (GSE72680) | 422 blood, 450K | cumulative, personal, current and network stress; CTQ; PTSD (PSS); depression (BDI); substance-use scales | Zannas 2015; Katrinli 2020 |
| Grady Trauma Project (GSE132203) | 795 blood, EPIC; 87 people also on 450K | childhood abuse (CTQ, yes/no); PTSD (CAPS/PSS); trauma count (TEI) | Katrinli 2020 |
| MPIP BeCOME + OPTIMA (GSE222468) | 420 blood, EPIC; deposit restricted to 1,922 clock CpGs | psychiatric burden; CTQ; childhood abuse; EpiSmokEr class; BMI; genotype MDS | Yusupov 2023 |
| Children, 9–13 y (GSE94734) | 178 buccal, 450K | family income; parental education; family adversity | — (age clocks and DNAmTL only) |
| NHANES 1999–2002, aged 50+ (public DNMEPI file) | 2,532 blood, EPIC (clock values and components only) | education; income-to-poverty ratio; food security; leisure-time activity; marital status; alcohol; serum cotinine; BMI; diabetes | — (education/income exploratory; four exposures pre-registered, v09) |
| *Excluded:* drug-naive MDD vs controls (GSE201287) | 80 blood, 450K | MDD | Diagnosis confounded with array batch and age |

- **Search.** 14 NCBI E-utilities queries returned 129 series (`files/results/geo_search_queries.txt`,
  `geo_search_hits.json`). GSE89218 (PTSD in veterans) has no age in its deposit and was excluded.
- **Ancestry.** Grady is mostly African American; MPIP and the children are mostly European. Clocks
  are less accurate in people with substantial African ancestry (Cruz-González 2026). Within-cohort
  contrasts are less affected than cross-cohort ones.

## Prior work

**Component analyses**
- Lu 2019 and Lu 2022 define GrimAge and GrimAge2.
- In schizophrenia, smoking accounts for 47–82% of the GrimAge effect (Higgins-Chen 2020); a
  meta-analysis of components puts DNAmPACKYRS first, with protein surrogates also significant
  (Shirai 2024).
- In major depression, the GrimAge difference sits in DNAmPACKYRS and DNAmCystatinC (Protsenko 2021),
  whereas protein surrogates were significant in untreated depression (Shindo 2023).
- Childhood adversity relates to PAI-1, B2M and pack-years (Joshi 2023, CLSA); PTSD relates to TIMP-1,
  B2M and GDF-15 (Na 2022).
- In NHANES, all GrimAge2 components mediate SES → mortality, with pack-years the strongest single one
  (Shen 2026).

**Same cohorts**
- Zannas 2015, Katrinli 2020 and McKenna 2021 (Grady); Yusupov 2023 (MPIP).

**Wider literature**
- First-generation clocks are mostly null for trauma (Wolf 2018; Russell 2026 meta-analysis).
- Stressful life events relate to GrimAge and DNAmTL (Skinner 2023, WHI). Life events relate to
  GrimAge, with familial confounding in discordant twins (Gonggrijp 2024).
- In Grady, Katrinli 2020 also reported that current and lifetime PTSD diagnoses relate to GrimAge.
  Our PTSD symptom scales do not reach significance.
- The SES gradient in epigenetic aging is partly accounted for by smoking, alcohol and obesity
  (Fiorito 2019). A 2026 meta-analysis of SES and race/ethnicity found the newest clocks most sensitive
  (Willems 2026).
- In the same NHANES DNAm data, never-married men have higher GrimAge acceleration (Cui 2025), and
  physical activity, alcohol and adiposity relate to GrimAge2 (Chen 2025).
- In HRS, the food insecurity → GrimAge association halves after adjustment for BMI, smoking, alcohol
  and activity (Tamargo & Cruz-Almeida 2024).
- Further GrimAge studies of depression and stress: Protsenko, Wolkowitz & Yaffe 2023 (review); Yang
  2020; Goering 2026 (MIDUS, including alcohol).
- None of these splits GrimAge into its terms.
- Smoking partly mediates these associations (Harvanek & Sinha 2026 review).
- Stress → smoking → clock can be a causal path (HCHS/SOL 2025).
- Heritability of clock acceleration: Hannon 2018; Kuznetsov 2025.

The present paper contributes the exact, uncertainty-quantified split across all open psychosocial
cohorts and the contrast with SES. It does not claim to be the first to examine GrimAge components.

## Tools and code

- `files/code/v5_decomp.py` and `v8_grim2.py` perform the decompositions for GrimAge and GrimAge2.
- `v10_fingerprint.py` runs the pre-registered NHANES exposures, the never-smoker and BMI/diabetes
  falsifier, paired-bootstrap contrasts and the survey-weighted sensitivity check.
- `v9_shares.py` computes shares, bootstrap CIs, baselines, calibration rows and the NHANES
  analysis. The NHANES public files are DNMEPI, DEMO, BMX, LAB06/L06_B and SMQ; pass their folder as
  the first argument.
- `files/results/replication_table_long.csv` is the replication table: 262 rows of cohort × exposure ×
  clock × adjustment. Its "DNAm smoking" adjustment uses CpGs that overlap GrimAge's pack-years inputs,
  so it is partly mechanical for GrimAge; use the decomposition there instead.
- `claim_retest.py` is a diagnostic checklist for any clock × exposure claim, not a validated
  classifier.
- **Environment:** Python 3.12, numpy, pandas, statsmodels and scipy. biolearn 0.9.1, which pulls in
  torch, is needed only for re-scoring clocks.
- **Run from `files/` on the shipped tables:** `v5_table.py`, `v5_decomp.py`, `v5_e3.py`,
  `v6_f1.py EPIC|450K`, `v6_fig.py`, `zannas_spec_grid.py` and `claim_retest.py`.
- **Need GEO- or NHANES-derived inputs, with paths stated in each script** (the clock-scoring helper
  `clocks.py` is shipped): `g20_score.py`, `g20_grid.py`,
  `v3_*`, `v4_grady.py`, `v6_deconv450.py`, `v7_children_tl.py`, `v8_grim2.py` (needs the GEO beta matrices;
  its component outputs `grim2_components_*.csv` are shipped), `v9_shares.py`, `v10_fingerprint.py`,
  `v10b_attenuation.py`, `exploratory_checks.py`,
  `v5_poam_outside.py` and `poam_decomp.py`.

## Methods (brief)

**Clocks and components**
- Coefficients come from biolearn 0.9.1: Horvath, Hannum, PhenoAge, SkinBlood, Lin, GrimAge and
  GrimAge2 (with components and second-stage Cox weights), DunedinPACE, DunedinPoAm38, Zhang_10
  (a mortality score), DNAmTL and EpiTOC2.
- **CpG coverage.** In MPIP's partial deposit, 1,029 of 1,030 GrimAge CpGs and all GrimAge2 component
  CpGs are present except one PAI-1 CpG (210/211). In Grady, every component has 92–100% of its CpGs.
  biolearn imputes missing CpGs with reference means, which can only shrink component variance.

**Decomposition**
- Each component contributes w_k × component × sd_age/sd_cox years.
- Reconstructed GrimAge and GrimAge2 match biolearn's values (Grady, MPIP) and the published NHANES
  values with r = 1.00000.
- **Share** = pack-years coefficient ÷ total coefficient, with 1,000 bootstrap resamples.
- **Proportional baseline** = slope of the covariate-residualised pack-years term on the residualised
  total.
- The 12 pairs share participants and exposures within a cohort, so they are correlated tests;
  FDR is reported but is conservative only approximately.

**Models**
- The outcome is the clock residual on age and age², standardised, or the GrimAge term in years. The
  exposure is z-scored.
- **Covariates:** age, age², sex and blood cells (deposited Houseman fractions, or a 12-cell Salas
  deconvolution with 233 of 240 reference CpGs on EPIC and 109 on 450K, which is every reference CpG on
  that array).
- MPIP adds study, BMI and genotype MDS1–2. Unlike Yusupov's GrimAge model, ours also includes sex; the
  reproduction (*p* = 2 × 10⁻⁶) used their covariates.
- NHANES adds race/ethnicity and five DNAm cell fractions. The primary analysis is unweighted. A
  sensitivity run uses WLS with the WTDN4YR sampling weights (`v10_fingerprint.csv`, weighted rows).
  These are not design-based (strata/PSU) standard errors, and only all-participant rows were weighted.
  Shares shift by at most about 0.1 and the protein-part conclusions are unchanged for those rows.
- NHANES exposure definitions:
  - **Heavy alcohol** compares heavy with non-heavy past-year drinkers (ALQ130 is asked only of
    past-year drinkers, so abstainers are excluded; n = 1,293).
  - **Not married** is widowed, divorced or separated vs married or partnered; never-married people are
    excluded.
  - **Food insecurity** is the household food-security category (1–4).
  - **Inactivity** is no leisure-time moderate or vigorous activity in the past 30 days. Age is top-coded
  at 85, the same coded age GrimAge uses. Never-smokers are
  defined as fewer than 100 lifetime cigarettes and serum cotinine below 1 ng/mL.

**Smoking scores**
- *Overlapping:* −mean β at cg05575921, cg21566642, cg01940273, cg05951221 and cg03636183.
- *Non-overlapping:* 19 published smoking CpGs that are not GrimAge or DunedinPACE inputs, oriented by
  self-reported tobacco in Grady 450K.
- *PoAm-outside:* cg01940273 and cg03636183.

**Zannas re-analysis**
- Nine specifications are in `files/results/zannas_spec_grid.csv`, including array chip as a
  technical-batch covariate (0.12, *p* = 0.14; lifestyle + chip 0.24, *p* = 0.023).
- Zannas's replication sample, an MPIP panic-disorder cohort of 124 people, is not openly deposited and
  could not be re-analysed.

**Pre-registrations**
- Eight files are in `files/prereg/` (v02–v09), each with a SHA-256 hash.
- The "UTC" lines are self-declared and were not timestamped by a third party; v08 states only "before
  scoring".
- Analysis by Claude (Anthropic models `claude-opus-4-8` and `claude-opus-5-5`).

## Deviations from pre-registration, blindness and exploratory analyses

**v02**
- The six deposited cell fractions replaced the planned 12-cell deconvolution; the 12-cell arm was run
  later, in v06.
- Cells-only and cells-plus-smoking models are both reported.
- The P5 metric changed.
- GPAge71 was dropped.
- The planned ~119 shared people became 87 confident pairs.
- P3 was not blind.

**v05 (partly unblind)**
- The decomposition pre-registration was written after the component patterns of 3 of its 4 contributing
  effects had been seen: MPIP burden, Grady current stress and Grady PTSD.
- The earlier blind component test (v04 D2) failed, because GDF15 moved with current stress
  (*p* = 0.018).

**v09**
- Pre-registered before opening the NHANES food-security, physical-activity, alcohol and diabetes files and
  marital status. Education and income, cotinine and BMI had been seen, as had the BMI-only never-smoker
  versions of Q6 and Q7 (*p* = 0.037 and 0.20). Q8 and Q9, the paired contrasts, used seen data and are
  not blind.
- v09's model line names both GrimAge v1 and GrimAge2, so Q6 (holds on v1, fails on GrimAge2) is scored
  ambiguous.

**v08**
- It followed every GrimAge result. H1 and H3 largely follow from v05, because the pack-years
  surrogate is shared; H2 and H4, which test the CRP and HbA1c terms, are the new tests.

**Exploratory analyses (not pre-registered)**
- the age-clock vs mortality-score split and the age-acceleration scaling;
- share CIs, baselines and calibration rows;
- the NHANES analysis (run after an internal review had reported it);
- the Zannas specification grid;
- the AHRR and never-smoker analyses in MPIP (`exploratory_checks.txt`):
  - among methylation-defined non-smokers (AHRR ≥ 0.80, n = 339), burden → GrimAge is 0.086
    (*p* = 0.005), about 55% of the full effect, and still carried by pack-years;
  - among EpiSmokEr never-smokers, burden → DNAmPACKYRS has *p* = 0.0015;
- the cannabis check in Grady;
- the EPIC subset excluding the 87 shared people (6 of 21 nominal hits, none FDR);
- the DunedinPoAm CpG split: its two smoking CpGs carry 61% of the burden effect;
- the sex calibration.

## Pre-registered predictions: 38 made, 22 held, 14 failed, 2 ambiguous

| | Prediction | Outcome |
|---|---|---|
| v02 P1 | No Grady exposure is significant in ≥ half the clocks | Held (at most 2 of 13 with the pre-registered cells + smoking model; 5 of 13 with cells only) |
| v02 P2 | No 450K hit replicates on EPIC | **Failed** (PTSD → DNAmTL and abuse → Zhang replicate) |
| v02 P3 | Zannas stress → Horvath *P* ≥ 0.05 | **Ambiguous**, and not blind. It holds as written (cells *P* = 0.30; + age + sex *P* = 0.10), but Zannas's own lifestyle model gives *p* = 0.02, and cells + age + sex + tobacco gives *p* = 0.013 (n = 212) |
| v02 P4 | Surviving hits are mortality clocks and attenuate ≥ 50% with smoking | **Failed** |
| v02 P5 | Fixed-age spread ≥ 10× the largest effect | **Failed** (about 6.5–8×) |
| v03 A1 | Yusupov burden → GrimAge reproduces | Held |
| v03 A2 | A DNAm smoking score removes ≥ 50% | Held (85%), but partly mechanical; superseded by v05 |
| v03 A3 | PoAm reproduces, and the score removes ≥ 50% | Held (76%, using CpGs outside PoAm) |
| v03 A4 | CTQ → no age-clock hit, even nominal | **Failed** (Hannum *p* = 0.048, younger direction) |
| v03 A5 | Burden × abuse interaction *p* ≥ 0.0125 | Held (0.020; 0.25 with the score) |
| v03 A6 | Horvath fixed-age SD ≥ 5 yr in MPIP | **Failed** (4.4 yr) |
| v03 B1 | Children's SES/adversity → no FDR hit | Held |
| v03 C1 | MDD → no FDR hit | **Failed** (the cohort is batch-confounded) |
| v04 D1 | Self-reported smoking removes less than half of what the score removes | **Failed** (Grady's quantitative scale: 51% vs 61%) |
| v04 D2 | Current stress → GrimAge only through pack-years | **Failed** (GDF15 *p* = 0.018; not significant after Bonferroni) |
| v04 D3 | PTSD and depression → no other GrimAge component | Held |
| v05 E1 | Pack-years carries ≥ 70% of GrimAge effects with *p* < 0.10 | Held on point estimates (median 91%), but partly unblind; Grady CIs include the baseline |
| v05 E2 | Protein part: no FDR < 0.05 | Held (0 of 12), but partly unblind |
| v05 E3 | Non-GrimAge smoking score removes ≥ 50% of Grady GrimAge hits | Held (55% and 74%) |
| v05 E4 | Age clocks ≤ 3 of 42 nominal | Held (3 of 42) |
| v06 F1 | ≤ 2 of 18 DNAmTL/Zhang tests survive 12 cells + smoking | **Failed** (3 of 18) |
| v06 F2 | Registered adversity exposures (cumulative/personal stress, CTQ/abuse, trauma count) → fewer naive T cells, *p* < 0.05 on at least one platform | Held, narrowly (trauma count → naive CD4 on EPIC, *p* = 0.033; CTQ → naive CD8, *p* = 0.050; others null) |
| v06 F3 | Age clocks stay ≤ 3 nominal with 12 cells | **Failed** (5 of 27 in Grady; 4 point younger) |
| v07 G1 | Children: adversity → DNAmTL older | **Failed** (β = −0.08, *p* = 0.18) |
| v07 G2 | Children: no DNAmTL FDR hit | Held |
| v08 H1 | GrimAge2 protein part (incl. CRP, HbA1c): no FDR < 0.05 | Held (0 of 12); largely implied by v05 |
| v08 H2 | MPIP burden → CRP term positive, *p* < 0.05 | **Failed** (*p* = 0.80) |
| v08 H3 | Pack-years carries ≥ 70% of GrimAge2 effects with *p* < 0.10 | Held on point estimates (median 79%); largely implied by v05 (shared surrogate) |
| v08 H4 | No CRP or HbA1c term at FDR < 0.05 | Held |
| v09 Q1 | NHANES food insecurity: p < 0.05 and share < 0.5 | **Failed** (share 0.63 [0.40, 0.86]) |
| v09 Q2 | Physical inactivity: p < 0.05 and share < 0.5 | **Failed** (0.61 [0.49, 0.72]) |
| v09 Q3 | Not married: p < 0.05 and share > 0.7 | Held (0.82 [0.68, 0.99]) |
| v09 Q4 | Heavy alcohol: p < 0.05 and share ≥ 0.6 | Held (0.76 [0.67, 0.86]) |
| v09 Q5 | Never-smokers: food-insecurity protein part (GrimAge2) p < 0.05 | Held (*p* = 0.001) |
| v09 Q6 | Never-smokers + BMI + diabetes: low-education protein part p ≥ 0.05 | **Ambiguous**: v09's model names both clocks; holds on GrimAge v1 (*p* = 0.07, 38% removed) and fails on GrimAge2 (*p* = 0.013) |
| v09 Q7 | Same, low income | Held (*p* = 0.43) |
| v09 Q8 | MPIP paired share(burden) − share(BMI) CI excludes 0 | Held (0.46 [0.06, 1.25]); not blind |
| v09 Q9 | NHANES paired share(cotinine) − share(low education) CI excludes 0 | Held (0.21 [0.10, 0.33]); not blind |

## Limitations

- **Open psychosocial methylation data are scarce.** Only two blood studies (three array datasets) are
  available. Grady shares are imprecise, so the tobacco-like pattern is established in one cohort
  (MPIP).
- **Mediation, not confounding.** If adversity causes smoking, then stress → smoking → GrimAge is a real
  causal path. The claim is that these effects are not a smoking-independent aging signal.
- **The pack-years surrogate is not pure tobacco.** It rises with burden in EpiSmokEr never-smokers.
  Misclassification, second-hand or cannabis smoke, or other influences on smoking CpGs are possible.
  Marijuana use accounts for about a quarter of stress → pack-years in the Grady substance subsample.
- **Different populations.** Psychiatric burden (MPIP) and socioeconomic position (NHANES) were never
  measured together. The paired contrasts are within cohort (burden vs BMI; cotinine vs education). A
  cohort with both exposures, cotinine and BMI is needed to compare them directly. Education and income
  in NHANES were analysed after an internal review had reported them; the four other NHANES exposures
  were pre-registered.
- **A share at baseline does not mean "not smoking".** Cotinine itself moves the protein part (about
  0.40 years). Measured smoking accounts for most of the SES gradient's pack-years part; the residual
  protein part shrinks by about a third (education) to two-thirds (income) with BMI and diabetes in
  never-smokers, and survives cotinine and BMI in all participants. It may partly reflect former smoking.
- **Cross-sectional only.**

## What a reader should do

Before reading "exposure X aged people by N GrimAge-years" as physiological aging, split GrimAge into
its terms and place the pack-years share against the proportional baseline, tobacco and BMI
(`v9_shares.py`, `v10_fingerprint.py`). In the open data we tested:
- psychiatric burden sat with tobacco;
- marital status and heavy drinking leaned that way;
- education, income, food insecurity and inactivity sat at the baseline, with a protein part that is
  only partly explained by BMI and diabetes.
