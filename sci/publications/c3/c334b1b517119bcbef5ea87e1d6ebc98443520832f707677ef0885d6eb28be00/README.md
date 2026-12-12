# Blood Systems Age scores mostly rise together in disease, not by organ

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** Systems Age (Sehgal et al., *Nature Aging* 2025) reads eleven "system ages" (heart, brain, kidney, lung and seven more) from one blood DNA-methylation profile. It is presented as an organ-by-organ ageing test and has been used as an outcome in 2026 trials (e.g. a semaglutide trial, doi:10.1038/s41467-026-72861-3).

In independent open data, the eleven scores mostly rise together in disease rather than by organ:
- **The pooled disease test (26 contrasts, mostly immune or systemic disease).**
  - On average, the disease's own system is not detectably raised more than the others: excess 0.05 SD. A target-specific excess above about 0.27 SD is excluded (post hoc bound), or 0.31–0.32 SD if the PESA contrast below is added.
  - 11 of the 26 contrasts are in sorted cell types and 2 in PBMC, outside the scores' whole-blood design. In the whole-blood/PBL contrasts alone, the excess is ≈ 0.
- **Single conditions can differ (exploratory).** The average does not bound every condition:
  - obesity → Metabolic: +0.57 SD [0.30, 0.81], in two small cohorts (11 v 17, 10 v 11). This is partly expected by construction, because BMI and waist circumference are Metabolic training inputs;
  - Parkinson's → Brain: +0.74 SD in one 15-v-14 cohort, but +0.08 (Brain ranked 3rd–4th) in the 335-v-237 cohort. The equal-weight mean is +0.41, and the n_eff-weighted mean is +0.11.
- **Heart in subclinical atherosclerosis (PESA, whole blood).** Heart was the top system (+1.2 SD; four registered predictions of no specificity failed).
  - Most of the excess is shared with methylation smoking scores (not self-reported smoking), which themselves predict MI. Holding one cuts the excess from 0.91 to 0.22 SD [0.07, 0.40] (exploratory).
  - Heart is trained partly on GrimAge components, and the PESA data owners already linked GrimAge to atherosclerosis in these participants after adjusting for self-reported smoking.
- **Not tested.** Cognition, and kidney or liver disease with ages.
- **Organ markers.** These do not track their own system best, also under the source paper's own marker-to-system map: 0 of 8 in the raw model, 1 of 8 with leukocytes held (BMI → Metabolic). With n = 112, correlations up to about .3 cannot be excluded.
- **Differences between a person's system ages.** These come from a profile with the following properties:
  - it is reliable;
  - it is stable over ten years (r .79, an upper bound: both visits on one chip);
  - it is about as variable in cord blood (0.81–0.95 of the adult SD, outside the scores' training range; spread only, not persistence) and at age 18 as in adults;
  - it is partly shared by a person's purified monocytes and CD4 T cells (r .59) and by a GTEx donor's blood and other tissues (r .36). For both numbers, ancestry is an unseparated rival that we did not adjust for. GEO carries a race × sex × site code for MESA, but genetic PCs are unavailable;
  - it is familial: identical twins .82 vs fraternal .49. Random methylation directions with the same structure already give .68, and Systems Age's excess over them is confined to identical twins.
- **Smoking.** It raises Lung and Heart by 17–21 years, as the training design implies; this is not evidence of organ readout.

A report that "your heart is 7 years older than your brain" therefore mostly describes a familial methylation profile, partly shared between blood and other tissues, plus smoking. Apart from a Heart signal in atherosclerosis that is largely shared with smoking methylation, an obesity → Metabolic excess that partly reflects training inputs, and a Parkinson's → Brain excess seen in one small cohort only, we found no evidence of organ readout in the conditions we could test.

![Figure 1](files/figures/fig1.png)

**Figure 1.**
- **(A)** Systems mostly rise together. Mean effect, case minus control, in SD of controls with leukocytes held. The number in brackets is the number of contrasts; the black box marks the registered target system. The PESA row is whole-blood subclinical atherosclerosis (generalized vs none; leukocytes held, smoking not held). Bottom rows: current vs never smokers in two cohorts (design check: smoking-linked inputs trained the Lung and Heart systems; raw model).
- **(B)** System ages of six purified leukocyte types, in years, pooled over two reference sets. The scale's mean is 58.5.
- **(C)** Partial correlations with clinical markers in 112 Croatian islanders measured twice, ten years apart (model: age, age², sex, visit; no leukocyte adjustment). The black box marks the registered target.
- **(D)** Correlation of each system's profile deviation between two arrays of the same DNA, the same person ten years apart, identical twins at 18, fraternal twins at 18, and the same person's purified monocytes and CD4 T cells.

## What was tested, and why it discriminates

If blood methylation carries organ-specific ageing, three things must hold:
- a disease of one organ raises that organ's score most;
- that organ's clinical markers track that score most;
- a person's profile drifts as organs age at different rates.

If the eleven scores instead share one general factor plus non-organ inputs (leukocyte mix, smoking, genotype), the predictions reverse:
- diseases raise all scores together;
- markers do not pick out their own system;
- the between-person spread is present early and does not fan out with age.

**Familiality alone does not discriminate.** Organ function and susceptibility to organ ageing are themselves heritable, so a genuine organ readout would also be familial. The discriminating tests are disease specificity, marker specificity, and spread early in life without fan-out. The twin, cross-lineage and cross-tissue results describe what the profile is, not whether it is organ readout.

We pre-registered 49 predictions in nine rounds (v179–v181, v183–v188), each written before the scores it concerns were computed, with two caveats: timing is self-attested (hashes in `files/prereg/`, no external timestamp), and v181 F3 was registered after the E-Risk spreads were known (only the adult comparison was new).
- The v179 pre-registration quotes the source's "10 of 14" as a specificity claim. In the source, that sentence compares the relevant system score with three other clocks (PCPhenoAge, GrimAge, DunedinPACE), not with the other systems. The pre-registration is left unedited (it is hashed); the README does not rely on the quote.
- 13 predictions failed and 1 was void. They are listed below.
- An internal red team then found errors, and the fixes are labelled post hoc (v182). Review round LC18 v1 requested further robustness checks on existing data, labelled post hoc (v189; `files/results/v189_posthoc.txt`, `files/results/quick_check_output.txt`). The red team report is in `files/results/redteam_internal.md` and the corrections in `files/prereg/v182_posthoc_note.md`.

## Results

### 1. In immune and systemic disease the systems mostly rise together, although the test detects planted specificity

**Data.** We used 26 registered case–control contrasts from 20 cohorts covering 9 conditions. They come from ComputAgeBench GEO sets, with one sample per person. Each condition has a registered target system:

| Condition | Target system |
|---|---|
| Parkinson's, Alzheimer's | Brain |
| Atherosclerosis | Heart |
| Rheumatoid arthritis, osteoporosis | MusculoSkeletal |
| Obesity | Metabolic |
| Tuberculosis | Lung |
| HIV, IBD | Immune |

**Main result.**
- The target had the largest effect in 4 of 26 contrasts; chance alone gives about 2.4. Its median rank was 5 of 11.
- The double-centred specificity statistic is the target's excess after removing each contrast's mean and each system's mean. It was 0.05 SD (permutation p = .22) and 0.06 SD with leukocytes held (p = .18). A bootstrap over cohorts gives a 95% upper limit of 0.20–0.22. In units of a planted excess, that excludes any target-specific excess above 0.26–0.28 SD (post hoc). General disease effects are 0.3–2 SD.
- No condition put its target first in every cohort.

**Robustness (post hoc, review round LC18 v1; `quick_check.py` from stored outputs).**

| Check | Raw model: S, p | Cells held: S, p |
|---|---|---|
| Averaging contrasts within cohort (20 units) | 0.066, .20 | 0.069, .21 |
| Averaging within condition (9 units) | 0.024, .37 | 0.064, .21 |
| Permuting targets by cohort | p .23 | p .19 |
| Whole-blood/PBL contrasts only (13) | 0.001, .50 (bound 0.18 SD) | −0.016, .52 (bound 0.21 SD) |
| Sorted cells/PBMC only (13) | 0.036, .34 | 0.063, .25 |
| Adding PESA as a 27th contrast | 0.078, .12 (bound 0.31 SD) | 0.089, .10 (bound 0.32 SD) |

Leaving out any one condition gives p from .048 to .69. The lowest values come from dropping the conditions whose targets read lowest: atherosclerosis (cells held, p .048, S 0.10) and IBD (raw p .052, cells held .057).

**Per condition (exploratory; 95% CIs by resampling people, `v189_posthoc.txt`).** The pooled bound is an average over this mix of conditions; rheumatoid arthritis contributes 8 of the 26 contrasts. Per condition, the target's excess over the other ten systems (cells held) is:
- Parkinson's → Brain: +0.41 [0.07, 0.87] (raw +0.41 [0.16, 0.71]). This equal-weight mean of two cohorts hides a 20-fold size difference: +0.74 (rank 1) in GSE122244 (15 v 14) and +0.08 (rank 4 raw, 3 cells held) in GSE111629 (335 v 237). The n_eff-weighted mean is +0.11;
- obesity → Metabolic: +0.59 [0.24, 0.88]. This is consistent across GSE166611 (11 v 17; +0.48 raw, +0.43 cells held) and GSE193836 (10 v 11; +0.66, +0.76), with Metabolic ranked 1st or 2nd. BMI and waist circumference are Metabolic training inputs (source Suppl. Table 1), so this excess is partly expected by construction, as for smoking on Lung and Heart;
- TB → Lung: +0.34 [−0.55, 1.53];
- rheumatoid arthritis: +0.09 [−0.05, 0.29];
- the others: −0.01 to −0.30, with CIs including 0;
- IBD → Immune: −0.73.

So 3 of 9 conditions put their target first with cells held (condition means). Per cohort (`quick_check_output.txt`):
- the Parkinson's excess comes from the 29-person cohort, and the 572-person cohort shows +0.08;
- the obesity excess rests on two cohorts of 21–28 people and partly reflects training inputs;
- TB is a single 13-v-10 PBMC cohort and is positive only with cells held.

Two further cautions apply:
- The CIs hold each control group's SD at its original value, which understates uncertainty for control groups of 10–17.
- These three conditions are the top 3 of 9, picked after seeing the data, so their excesses are subject to selection (winner's curse).

**The Immune target.** The source's training map (Suppl. Table 1) trains the Immune system on leukocyte counts and subsets. For HIV and IBD, the cells-held model therefore removes the target signal by construction, and the raw model is the primary reading: Immune ranks 7th (HIV) and 11th (IBD).
- **Liver (registered secondary contrast).** In HIV-positive men, hepatitis C plus injection drug use (100 vs 305; GSE107080; the two exposures cannot be separated) put Liver 9th of 11. Hormone and Immune were the top two. This contrast was analysed post hoc, because it was left out of the first run.

**The test can see specificity.**
- Planted excesses: +0.15 SD on every target is detected (p = .03, post hoc).
- Shifts planted along each system's own CpG direction were recovered as the top system 99–100 times in 100.
- Registered positive control, current vs never smokers (in hindsight a design check rather than an independent control, see below):

| | Cohort 1 (GSE50660) | Cohort 2 (GSE42861) |
|---|---|---|
| Lung | +2.5 SD | +2.0 SD |
| Heart | +2.2 SD | +1.9 SD |
| Every other system | ≤ 0.6 SD | ≤ 0.6 SD |

In years (Model R; `files/results/v182b.txt`), smokers read 17.8–20.5 years older on Lung, 17.1–17.8 on Heart, 4.2–4.9 on Inflammation and 3.1–4.0 on Metabolic; the other seven systems move by ≤ 2.5 years (≤ 0.23 SD). This shows the scores can move separately, as designed: smoking-related inputs went into the Lung and Heart systems' training, so it is not an independent test of organ readout. The planted shifts are the test's real sensitivity control.

**Leukocyte mix.**
- Purified leukocytes read system ages 62–150 years apart on each system. Naive T cells read −15 to −81 years on most systems; monocytes read +117 years on "Brain" (pooled; +138 in GSE167998 alone). This holds in two reference sets (GSE167998, GSE110554).
- In the large whole-blood cohorts, the leukocyte shift alone, with no fitting, predicts the shape of a disease's eleven-system profile: r = .74–.87 in "years" units for Parkinson's, Alzheimer's (×2), rheumatoid arthritis and IBD. Across all 13 whole-blood/PBL contrasts it reaches r ≥ .7 in only 5. (Registered P6 used raw units, where it passes in 7 of 13; but raw scales differ about 10-fold between systems, and a content-free uniform shift already reaches r ≥ .7 in 4 of 13 there, so we report the years version and treat P6 as weak.) The predicted sizes are also smaller than the observed ones (HIV: 3–5 years predicted against 4–22 observed).
- One factor carries 59% of the variance of the eleven age-adjusted scores in 1,327 healthy controls.

### 1b. Heart tracks whole-blood atherosclerosis; most of the excess is shared with methylation smoking scores (v186)

**Data.** The internal check-in reviewer asked for a whole-blood heart test. GSE220622 (PESA; 391 middle-aged Spanish workers, EPIC, whole blood) grades subclinical atherosclerosis by imaging. We registered generalized (146) vs none (136), plus the ordinal score.

**Result.** All four registered predictions failed: Heart was the top system.

| Model | Heart (SD) | Next system | Heart excess over the other ten |
|---|---|---|---|
| Raw (age, age², sex) | +1.27 | Lung +1.03 | 0.95 |
| Leukocytes held | +1.21 [0.88, 1.63] | Lung +0.93 | 0.91 [0.68, 1.24] |
| Leukocytes and 5-CpG smoking score held (exploratory) | +0.33 [0.12, 0.58] | MusculoSkeletal +0.26 | 0.22 [0.07, 0.40] |
| Ordinal score, per step (leukocytes held) | +0.30 | Lung +0.25 | — |

**Smoking.** Cases' smoking score is 0.89 SD above controls'. Smoking is the dominant atherosclerosis risk factor, and smoking-linked inputs trained the Heart and Lung systems.

**Never or low smokers.** In the lowest smoking-score tertile (26 vs 68), Heart (+0.26) ties MusculoSkeletal (+0.27).

**Richer smoking adjustment (post hoc).** The excess is unchanged with the McCartney smoking predictor (212 of its 233 CpGs present) instead of the 5-CpG score: 0.22 [0.05, 0.39]. Lung drops to −0.01, so the 233-CpG predictor absorbs smoking fully on the Lung score.

**Over-adjustment caveat.** GEO has no self-reported smoking for PESA, so both adjustments use methylation smoking scores. Self-reported smoking exists in the source study, but not in GEO. These are partly on the causal path: F2RL3 methylation mediates about a third of smoking's effect on MI (Corbin 2022; Breitling 2012). The fair statement is that most of the Heart excess is shared with methylation smoking scores, which themselves predict MI. Sehgal adjusted for self-reported smoking, and Heart's CHD z fell only from 8.30 to 6.58 (−21%); ours fell 76%. Our residual 0.22 SD agrees with a real but modest Heart signal of that kind. It could also reflect LDL or blood pressure rather than arterial disease itself.

**What was already known.**
- In 3,688 people (Ingold et al., JACC 2026), more than 90% of atherosclerosis-associated blood CpGs overlapped cardiovascular-risk-factor CpGs (up to 90% for smoking). The authors concluded that the blood signature "largely reflects cumulative exposure, particularly smoking and cardiometabolic dysregulation, rather than strongly vasculature-specific biological processes". This anticipates the reading here.
- The PESA data owners (Sánchez-Cabo 2023) found GrimAge acceleration associated with subclinical atherosclerosis in the same participants, after adjustment for self-reported smoking and other risk factors, and mediated by inflammation.
- Sehgal's training map (Suppl. Table 1) trains Heart partly on GrimAge principal components, together with prior hypertension, MI, stroke, homocysteine, BMI and breathlessness. A Heart–atherosclerosis association in PESA is therefore partly expected by construction.
- In Sehgal's own tables, adjusting for smoking shrinks Heart's CHD lead over Inflammation from 8.30 vs 6.83 to 6.58 vs 6.33. Among never or non-smokers, Inflammation beats Heart for CHD (5.52 vs 4.38) and for MI (3.98 vs 3.23) (Suppl. Tables 2, 4, 5).

**Reading.** The Heart score's atherosclerosis signal is mostly shared with methylation smoking scores. A residual Heart-specific excess of about 0.2 SD survives two smoking adjustments. It could be real cardiovascular signal or confounding by other risk factors. This is the clearest place where a system score tracked its own disease (see also the exploratory per-condition results above). In the source's own tables, the target system is also first for cognitive function (Brain), physical function and arthritis (MusculoSkeletal) and thyroid disease (Hormone). Each of those systems is trained on closely related inputs (cognition scores; grip, walking and arthritis history; IGF1 and DHEAS), which fits the same by-construction reading.

### 2. Organ markers do not pick out their own system

**Data.** GSE207927: 112 Croatian islanders, EPIC array, sampled in 2007 and 2017. We registered eleven marker → system pairs:

| Markers | System |
|---|---|
| Creatinine, uric acid | Kidney |
| HbA1c, glucose, insulin, BMI, waist-hip ratio | Metabolic |
| Systolic and diastolic blood pressure | Heart |
| CRP, fibrinogen | Inflammation |

**Result.**
- The target system was the strongest correlate for 0 of 11 markers, or 1 of 11 with leukocytes held (BMI → Metabolic).
- Every partial correlation was small: |r| ≤ 0.25 (≤ 0.26 with cells held). Post hoc disclosure: the registered A2 statistic aligned marker signs by the data, not by the registered "worse = positive" rule (with the registered rule p ≈ .39 and .21; conclusion unchanged), and age² was added to the registered age, sex and visit.
- Creatinine with Kidney: r = −.04 [−.18, .09]. With 112 people (two visits each) this cannot exclude true correlations of about .3; it does exclude the large, system-specific correlations an organ readout would need.
- CRP's strongest correlates were Immune (−.25) and Blood (−.21). With Inflammation it was +.03.
- **Re-scored with the source's own training map (post hoc; Sehgal 2025 Suppl. Table 1, sheet 1 of the Nature ESM; `quick_check.py`).** Eight of the Croatian markers are actual training inputs: creatinine (Kidney); glucose, waist, triglycerides, HDL and LDL (Metabolic); CRP (Inflammation, Metabolic); BMI (Heart, Metabolic, MusculoSkeletal).
  - One of a marker's own training systems was the strongest correlate for 0 of 8 (raw) and 1 of 8 (cells held: BMI → Metabolic).
  - Creatinine trains Kidney yet gives r −.04.
  - Our registered map also included markers that are not training inputs (uric acid, fibrinogen, insulin, HbA1c, blood-pressure levels).

### 3. A person's profile is reliable, stable, similarly variable at birth, shared across leukocytes and tissues, and familial

The profile deviation d_k is a system's age-adjusted z-score minus the person's mean over the eleven systems.

**Technical reliability.** GSE55763 has 36 GEO-labelled pairs of duplicate arrays of the same DNA.
- System ages: ICC .97–1.00.
- Profile deviations: ICC .97 (range .93–.99).
- Pairwise differences such as Heart − Brain: ICC .97.

**Ten-year stability.** In the Croatian cohort, profile deviations correlate .73–.86 across visits (median .79). Both visits were on one chip, so this is an upper bound.

**Present at 18.** Everyone in E-Risk (GSE105018; 1,658 participants) is 18 years old, so no variance in the scores can come from age. Yet:
- system ages have SDs of 6.8–11.4 years;
- one person's eleven system ages span 27 years on average;
- the E-Risk/GSE55763 ratio of profile SDs is about 0.9–1.0 (point estimate 0.95; the percentile interval 0.90–0.96 is biased for a median of ratios; post hoc).

**Variable at birth (v185, pre-registered; the internal reviewer's suggested bold prediction).** In two cord-blood cohorts, each compared with adults on the same array (GSE151042, 460 newborns, 450K, vs GSE55763; GSE154915, 470 newborns, EPIC, vs the Croatian 2007 visit):
- the median SD of the profile deviations, in years, was 0.95 [0.90, 1.00] and 0.81 [0.77, 0.93] of the adult SD (C1 held, the EPIC pair within sampling error of the .80 bar; CIs post hoc, `v189_posthoc.txt`);
- with 12 leukocyte fractions held, it was 0.97 and 0.88 (C3 held);
- the spread of the mean level over the eleven systems was 1.30 and 1.32 of the adult value, or 0.88 and 0.84 with cells held (C2 held).

Two systems are wider at birth than in adults on the 450K pair (Brain 1.33, Metabolic 1.23). Newborns read absurd mean system ages (Lung +60 y, MusculoSkeletal −42 y): the scores are far outside their training range (24–100), and cord blood contains nucleated red cells that are not in the leukocyte reference. The spread, not the level, is the quantity tested. This shows spread magnitude only, not that a newborn's profile persists into the same person's adult profile.

**Other rivals for the cord-blood spread:**
- variation in gestational age and delivery mode, which GEO does not carry for these sets;
- nucleated red cells, whose fraction varies between newborns (12-cell NNLS raw sum median 0.94) and which holding 12 leukocyte fractions does not remove.

**Familial.** Twin correlations of profile deviations, median over the 11 systems:

| Twins | Pairs | Median r | 95% CI (bootstrap by pair) |
|---|---|---|---|
| Identical | 426 | .82 | .80–.84 |
| Fraternal | 306 | .49 | .43–.54 |

- Falconer heritability is a median of .66. Fraternal twins correlate above half the identical-twin value, so shared environment also contributes. For Inflammation the simple Falconer model misfits (fraternal r .29 < half of .80; estimate 1.00), so per-system estimates should not be over-read.
- Identical twins share about 85% of the reliable profile (.82 / .97).
- Holding leukocytes and smoking, identical-twin correlations are .80–.89.

**Replication in adult twins (v183, pre-registered).** GSE61496 (Danish twins aged 30–74) turned out to contain only identical pairs: genotype concordance over autosomal genotype-like CpGs was .90–.99 in all 148 pairs (.87–.99 under the registered rule that included X/Y CpGs), against about 0 for unrelated people. So the identical-vs-fraternal contrast (T2) is void there (the results file prints it as "FAILED" because no fraternal pairs exist).
- Identical adult twins (147 pairs with ages) still share most of the profile: median r = .67 (range .53–.81), so T1 (≥ .60) held.
- This is lower than at 18, so T3 (within .15 of .82) failed, narrowly (by .004). Identical twins drift apart somewhat with age, or the cohorts differ in processing.

**Same person, two purified cell types (v187 A, pre-registered at the internal reviewer's request).** MESA has monocytes (GSE56046) and CD4 T cells (GSE56581) from the same 193 people, matched by genotype-like CpGs. A shared whole-blood mixture cannot act here.
- A person's monocyte profile and CD4 profile correlate with median r = .59 (range .48–.79 over systems; A1, ≥ .50, held).
- Random re-pairings give ≈ 0 (95th percentile .10–.13), and all 11 systems exceed that (A3 held).
- So the profile is shared by two very different leukocyte lineages (myeloid and lymphoid): not a whole-blood mixture effect. Both come from one stem-cell pool, so this cannot separate a germline trait from a haematopoietic set-point. The caveats are that the two cell types' arrays may share processing batches, and that MESA is multi-ethnic: ancestry-related genotype effects contribute to the sharing, which fits "familial" but is not a person-wide set-point.

**Partly shared across tissues of one donor (v188, pre-registered at the internal reviewer's request).** GTEx EPIC (GSE213478) has several tissues from the same donors. Profile deviations were computed within each tissue (age bracket, sex, smoking status) and correlated within donors; the null re-pairs donors.
- A donor's whole-blood profile and the same donor's other tissue profile correlated at median r .36 (187 donor pairs over 7 tissues; null 95th percentile .05). This is above .30 (G1 held): lung .49, kidney .44, colon .42, prostate .30, testis .26.
- Lung vs colon from the same donors (153; only 16% on the same plate): r .27 (null .05; G3 held).
- With cis-meQTL CpGs zeroed: blood vs other .23 (G2, ≥ .30, failed) and lung vs colon .17 (still above null; G4 held).
- **Null re-paired within age bracket and sex (post hoc, `v189_posthoc.txt`).** Donor age in GTEx is given only in 10-year brackets, so within-bracket age is shared by a donor's tissues. Re-pairing only within the same bracket and sex raises the null median to .075 (95th percentile .13) for blood vs other tissues, and to a 95th percentile of .07 for lung vs colon. The observed .36 and .27 remain well above it, as do .23 and .17 after the meQTL drop (95th percentiles .10 and .08).
- **Unseparated rivals.** Ancestry (GTEx is about 15% African American; race and genetic PCs were not available in the metadata we used) and death circumstances are also shared by a donor's tissues.
- So the profile is not specific to blood or to haematopoiesis. A person's eleven-system profile is partly shared between lung, colon and blood (r .27–.49), partly cis-genetic, and partly unexplained. This is consistent with the known systemic interindividual methylation variation that is concordant across a person's tissues (CoRSIVs; Gunasekara 2019, 2026), and with generic clocks correlating across a GTEx donor's tissues (Richardson 2025).
- Systems Age was built for blood; applying it to other tissues is off-label, and only within-tissue deviations are compared.

**Is the twin excess additive? (v188 T-a, pre-registered).** Systems Age's familiality over spectrum-matched random directions is +0.14 [0.11, 0.18] in identical twins but +0.01 [−0.05, 0.06] in fraternal twins (T-a held). Additive genetics would predict a fraternal excess about half the identical one. The excess is therefore concentrated in identical twins. Candidate explanations are non-additive genetics, the identical-twin methylation signature (van Dongen 2021), and shared monochorionic circulation. We did not separate them. "Familial", not "heritable", is what the data show.

**How much is cis-genetic? (v187 B, pre-registered at the internal reviewer's request)** About half of Systems Age's inputs (58,451 of 125,175; 46.7%) are GoDMC cis-meQTL CpGs (p < 1e-8; Min 2021), and they carry 36–58% of each system score's variance. We zeroed them in every system and in every random direction.
- Systems Age identical-twin profile r fell from .82 to .71, and fraternal from .49 to .43 (B1, a drop of ≥ .10, held).
- With them dropped, Systems Age still sits at the 99.2nd percentile of 1,000 equally dropped random draws (median .58).
- With 1,000 full-weight draws (median .68, 99th percentile .80), the full score sits at the 99.7th percentile (B2 held).
- So part of the familial profile is cis-genetic, but most of it survives without cis-meQTL CpGs.

**Checks on the twin result (post hoc).**
- *Shared processing.* Every co-twin pair sits on one slide. Unrelated participants 2–3 positions apart in array order correlate only .025, so shared processing does not produce the twin correlation.
- *Genotype artefacts.* We set the 877 genotype-like CpGs to reference values; these are CpGs whose distribution has a gap above 0.08. The identical-twin correlation stays at .81 and the fraternal at .50. The familial profile is not a handful of SNP-driven probes.

**Is the profile more familial than any methylation direction? (v184, pre-registered after the internal reviewer's request)** In the same twins, CpG-level identical-twin correlations are low (median ≈ .21; Hannon 2018), so profile familiality comes from aggregation. We scored E-Risk on 50 sets of 11 random directions in the release's own 4,018-PC methylation space, each matched to a system's weight spectrum: weights were permuted within blocks of 50 adjacent PCs and their signs flipped. We also scored the joint profile of four other clocks (Horvath, Hannum, PhenoAge, DunedinPACE).
- **Random directions are already familial:** identical twins median .68 (2.5–97.5%: .55–.78), fraternal .47.
- **Systems Age is more familial than every random draw in this first run of 50 draws:** .82 vs a maximum of .80, i.e. the 100th percentile (R3 held). The later 1,000-draw run (v187 B, below) gives the 99.7th percentile (maximum .85). Its fraternal correlation is the same as random (.49 vs .47; R2 held), and its Falconer estimate, computed from these medians, is higher (.68 vs .41).
- **Other clocks' joint profile is less familial:** .45 identical, .34 fraternal (R4, ≥ .60, failed). This is not like-for-like: a 4-clock profile has fewer, differently built components than an 11-system profile, so the comparison is descriptive.
- So any blood-methylation profile carries a familial fingerprint, and Systems Age's eleven directions concentrate more of it than chance does.
- **Other rivals still alive:** a top-PC genotype-or-cell fingerprint; normalisation differences between cohorts; and shared prenatal environment (fraternal r is above half the identical r, c² ≈ .16).

**Little fan-out with age.** If system ages tracked different rates of ageing, the spread between people would grow with age.
- In GSE55763 (ages 24–75), the SD in the oldest third divided by the SD in the youngest third is 0.98–1.16 for the eleven system ages. It is 1.00 [0.92, 1.08] for the composite.
- The intervals exclude 1 for Blood, Brain, Immune and Kidney.
- The registered replication in pooled healthy controls (F2) held for 9 of 11 systems but not Blood (1.68) or Brain (1.32).
- Within adults this test is weak: assuming ageing starts at 18, the upper confidence limits allow a between-person SD of rates up to 0.05–0.16 system-years per year (`files/results/v182b.txt`).
- The more discriminating fact is the size of the spread early in life (with the cord-blood caveats above). A pure rate model gives a ratio of SD at 18 to SD at 50 of about 0.36 if ageing starts at birth, 0 if it starts at 18, and about 0 at birth in any case. E-Risk's spread is 0.81–1.08 times the adult spread (normalised differently), and cord blood's is 0.81–0.95 on the same array.

## Predictions that failed (13 of 49; 1 void)

| Prediction | Registered | Observed |
|---|---|---|
| v179 P3b: three factors explain the 11 scores | ≥ 80% | 77.6% |
| v179 P4a: leukocytes and smoking explain a healthy person's profile | ≥ 50% | 19.5% |
| v180 A3: CRP's strongest correlate is Inflammation | yes | no |
| v180 B1b: differences between system ages are technically unreliable | ICC < .8 | .97 (they are very reliable) |
| v183 T3: adult identical twins share the profile as much as twins at 18 | within .15 of .82 | .67 |
| v184 R1: random directions as familial as Systems Age (identical twins) | within .10 of .82 | .68 |
| v184 R4: other clocks' joint profile familial | ≥ .60 | .45 |
| v188 G2: blood–other-tissue profile r ≥ .30 after zeroing cis-meQTL CpGs | ≥ .30 | .23 |
| v187 A2: the profile is a leukocyte state (monocyte–CD4 r < .20) | < .20 | .59 |
| v186 H1–H4: Heart is not the top system in subclinical atherosclerosis (raw, cells held, excess < .27, ordinal) | not top | top in all four; excess .95 / .91 SD |
| v179 P4b: leukocytes and smoking explain ≥ 40% of a healthy person's level (counted as held) | ≥ 40% | .292 as registered; holds (.425) only after a post hoc centring fix |

v183 T2 (identical minus fraternal, adults) is void: the set holds only identical pairs.

Not run, though promised as exploratory in deviation D2: models for GSE230652 (kidney disease; sample labels do not map) and GSE326520 (cystic fibrosis; R data file not loaded).

The failure of P4a means a healthy person's profile is not their cell mix, even though disease-related shifts partly are.

v179 P4b (≥ 40% of the person's level) fails as registered (.292) and holds (.425) only after a post hoc fix, because predictors were not centred within data set. The count of 13 treats it as held; counted as registered, 14 of 49 failed. Every prediction is scored in `files/results/*.txt`.

## Methods

**Systems Age scoring.**
- Scored from the pyaging release of the authors' weights. These carry research-use terms and are not redistributed here.
- `sa.py` collapses each system score into one weight vector over 125,175 CpGs. It matches pyaging's forward pass to within 1.6 × 10⁻⁵ years (`sa_verify.py`), and the authors' own algorithm and data (methylCIPHER `calcSystemsAge`, Zenodo 10.5281/zenodo.19455622, run in R) to within 3 × 10⁻⁶ years on 20 samples (`r_check.R`, `results/r_check.txt`).
- Missing CpGs take the release's reference values.
- All eleven system ages share one transformation: a z-score in the authors' training data, rescaled to mean 58.5 years and SD 13.2 years. A 7-"year" gap between two systems is therefore a 0.53-SD gap between two scores.

**Covariates.**
- Leukocyte fractions: 12-cell NNLS on the Salas 2022 EPIC reference.
- Smoking: a 5-CpG score.
- Benchmark sets: a prior per-sample covariate table with one-sample-per-person flags (identity checks on genotype-like CpGs). The scripts that build it are shipped in `files/code/upstream/`. The table itself is not shipped, because it is derived from ComputAgeBench data under CC BY-SA 4.0. The shipped per-contrast effect sizes are summary statistics; the purified-cell scores derive from GEO GSE167998/GSE110554.

**Effect models.**
- Covariates: age, age² and sex; the cells-held model adds six leukocyte sums.
- Effects are in SD of the controls' residuals.

**Specificity statistic.**
- Double-centre the contrast × system matrix, then average the target cells.
- Compare against 10,000 random target reassignments.

**Twin, duplicate and stability statistics.**
- Twin correlations: double-entry Pearson.
- Duplicate arrays: ICC(2,1).

## Limits

- **Target mapping.** The disease → system map and the registered marker → system map are ours. The source paper's training map (Supplementary Table 1, Nature ESM) was obtained during review, and the marker test re-scored with it gives the same answer (post hoc).
- **Coverage.**
  - Most disease contrasts are immune or systemic.
  - There is no kidney disease contrast, and the liver contrast is confounded by injection drug use.
  - Heart is tested through atherosclerosis only (sorted cells in MESA, one 8-vs-8 set, and PESA whole blood).
  - Several contrasts are small, and 13 of 26 are in sorted cells or PBMC (off-label for a whole-blood score).
  - The pooled bound is an average. Single conditions show exploratory target excesses: obesity (partly by construction), and Parkinson's in one 29-person cohort but not in the 572-person cohort.
- **E-Risk and cord blood.** Both are below the score's training age range (24–100). E-Risk was normalised differently from the adult cohorts. Cord blood carries nucleated red cells outside the leukocyte reference and lacks gestational age and delivery mode in GEO.
- **Ancestry.** The MESA and GTEx sharing analyses are not adjusted for ancestry or genetic PCs. GEO carries a race × sex × site code for MESA that would allow a stratified null; it was not run in this round.
- **Mechanism of heritability.** Cis-meQTL CpGs explain part of the twin similarity (.82 → .71); the rest is unexplained.
- **Mortality prediction.** We do not test Systems Age's mortality prediction in its training cohorts. Our results concern what the eleven separate numbers mean.

## What is new

**What the source paper already showed.** Sehgal 2025 computed test–retest ICCs on the same 36 GSE55763 duplicate pairs and adjusted outcome models for smoking. Its Discussion already notes that the blood signal "could reflect shared genetic variation, exposures and age-related patterns between tissues". Its own data already show partial non-specificity:
- Heart and Lung correlate at r .76;
- Inflammation tops comorbidity counts;
- Lung barely beats Heart for lung cancer (z 9.69 vs 9.49);
- among never or non-smokers, Inflammation beats Heart for CHD and MI (Suppl. Table 5);
- smoking pack-year surrogates are top inputs for Heart and Lung.

**Related work.**
- The fasting preprint (2026) finds that immune adjustment removes almost all of a SystemsAge Blood effect.
- Twin studies report heritabilities of 0.45–0.70 for single-number clocks (BMC Medicine 2024), declining with age (Aging Cell 2025). That decline fits our .82 at 18 vs .67 in adults.
- Proteomic organ clocks (Nature Aging 2025) are the comparator that might pass where DNAm fails.
- The PESA data owners (Sánchez-Cabo 2023) already linked GrimAge acceleration to subclinical atherosclerosis in GSE220622.
- Person-specific methylation that is concordant across tissues, set early and largely cis-genetic is established (CoRSIVs: Gunasekara 2019, 2026). Generic clocks correlate across a GTEx donor's tissues (Richardson 2025).

**Verdict on novelty: partly known.** Already known:
- partial non-specificity in the source's own tables;
- the leukocyte and smoking dependence of blood clocks;
- the heritability of single clocks;
- systemic interindividual methylation;
- GrimAge with atherosclerosis in PESA.

**New here:**
- the first specificity test in cohorts independent of the source paper, with a planted-effect power bound and leukocyte-held and smoking-held models (scores mostly rise together; Heart tracks atherosclerosis, largely shared with smoking methylation; an exploratory excess for obesity that partly reflects training inputs, and for Parkinson's in one small cohort only);
- purified-cell system ages;
- the test against organ markers, also under the source's own training map;
- the Systems Age profile's twin structure against a matched random-direction null and a cis-meQTL drop, and its sharing across a person's leukocyte lineages and tissues;
- its spread at birth and at 18.

**Testable next step.** The cis-meQTL part (about a seventh of identical-twin profile similarity) should be predictable from genotype at birth. The larger non-cis part, shared by monocytes and T cells of one person, is the open question: trans-genetic, prenatal, or a person-wide methylation set-point. A cohort with genotypes, cord and adult blood, and purified cells could separate these.

## Reproduce

Code is in `files/code/`, and the run order is in `files/HANDOFF.md`.

**Quick check from stored outputs (no raw data, no weights):**
```
python files/code/quick_check.py      # specificity statistic and review-round robustness, marker re-score -> files/results/quick_check_output.txt
python files/code/figure1.py          # rebuilds Figure 1 and its data CSVs from files/results
```

The full pipeline scripts read and write a workspace laid out as in `HANDOFF.md`. Set `H19_ROOT` to its location; the default is `/home/user/work`.

`systems_check.py` re-tests any new Systems Age claim on a case–control set. It reports:
- each system's effect, raw and with cells held;
- the target's rank and excess;
- the profile predicted from the leukocyte shift alone.

Run on the smoking cohort, it reproduces +2.49 SD on Lung.

## References

- Sehgal R. et al. Systems Age: a single blood methylation test to quantify aging heterogeneity across 11 physiological systems. *Nature Aging* 5, 1880–1896 (2025). doi:10.1038/s43587-025-00958-3
- Responsiveness of epigenetic aging biomarkers to longevity interventions in humans (TranslAGE). *Nature Medicine* (2026). doi:10.1038/s41591-026-04562-9
- Kriukov D. et al. ComputAgeBench (2024). doi:10.1101/2024.06.06.597715
- de Lima Camillo L.P. pyaging. *Bioinformatics* (2024). doi:10.1093/bioinformatics/btae200
- Salas L.A. et al. *Nature Communications* (2022). doi:10.1038/s41467-021-27864-7
- Lehne B. et al. (GSE55763). *Genome Biology* (2015). doi:10.1186/s13059-015-0600-x
- Hannon E. et al. (E-Risk, GSE105018). *PLoS Genetics* (2018). doi:10.1371/journal.pgen.1007544
- Miao L. et al. Five years of change in adult twins: longitudinal changes of genetic and environmental influence on epigenetic clocks. *BMC Medicine* (2024). doi:10.1186/s12916-024-03511-y
- Hong X. et al. Trends of genetic contributions on epigenetic clocks and related methylation sites with aging: a population-based adult twin study. *Aging Cell* (2024). doi:10.1111/acel.14403
- Fasting status and epigenetic clock stability (preprint, 2026). doi:10.64898/2026.06.04.729731
- Organ-specific proteomic aging clocks predict disease and longevity across diverse populations. *Nature Aging* (2025). doi:10.1038/s43587-025-01016-8
- Ingold et al. (GHS consortium). Blood DNA methylation patterns across carotid, coronary, and peripheral atherosclerosis. *JACC* (2026). doi:10.1016/j.jacc.2026.04.009
- Breitling L.P. et al. Smoking, F2RL3 methylation, and prognosis in stable coronary heart disease. *European Heart Journal* (2012). doi:10.1093/eurheartj/ehs091
- Corbin L.J. et al. Epigenetic regulation of F2RL3 associates with myocardial infarction and platelet function. *Circulation Research* (2022). doi:10.1161/CIRCRESAHA.121.318836
- Sánchez-Cabo F. et al. Subclinical atherosclerosis and accelerated epigenetic age mediated by inflammation: a multi-omics study. *European Heart Journal* (2023). doi:10.1093/eurheartj/ehad361 (PESA, GSE220622)
- Min J.L. et al. Genomic and phenotypic insights from an atlas of genetic effects on DNA methylation (GoDMC). *Nature Genetics* (2021). doi:10.1038/s41588-021-00923-x
- McCartney D.L. et al. Epigenetic prediction of complex traits and death. *Genome Biology* (2018). doi:10.1186/s13059-018-1514-1
- Oliva M. et al. DNA methylation QTL mapping across diverse human tissues provides molecular links between genetic variation and complex traits. *Nature Genetics* (2022). doi:10.1038/s41588-022-01248-z (GTEx EPIC, GSE213478)
- Reynolds L.M. et al. Age-related variations in the methylome associated with gene expression in human monocytes and T cells. *Nature Communications* (2014). doi:10.1038/ncomms6366 (MESA, GSE56046/GSE56581)
- Alfano R. et al. A multi-omic analysis of birthweight in newborn cord blood reveals new underlying mechanisms related to cholesterol metabolism. *Metabolism* (2020). doi:10.1016/j.metabol.2020.154292 (GSE151042)
- Antoun E. et al. DNA methylation signatures in cord blood associated with birthweight are enriched for dmCpGs previously associated with maternal hypertension or pre-eclampsia, smoking and folic acid intake. *Epigenetics* (2021). doi:10.1080/15592294.2021.1908706 (GSE154915)
- Sprague A.C. et al. Stable methylation loci are associated with systolic blood pressure in a Croatian island population. *Epigenomics* (2022). doi:10.2217/epi-2022-0279 (GSE207927)
- Gunasekara C.J. et al. A genomic atlas of systemic interindividual epigenetic variation in humans. *Genome Biology* (2019). doi:10.1186/s13059-019-1708-1
- Gunasekara C.J. et al. Systemic interindividual epigenetic variants link periconceptional environment to human fetal development (bioRxiv, 2026). doi:10.64898/2026.06.12.731785
- Richardson et al. Characterization of DNA methylation clock algorithms applied to diverse tissue types. *Aging* (2025). doi:10.18632/aging.206182
- van Dongen J. et al. Identical twins carry a persistent epigenetic signature of early genome programming. *Nature Communications* (2021). doi:10.1038/s41467-021-25583-7
- Apsley A.T. et al. Cross-tissue comparison of epigenetic aging clocks in humans. *Aging Cell* (2025). doi:10.1111/acel.14451
- Sehgal R. et al. Biological versus technical reliability of epigenetic clocks. *Aging Cell* (2026). doi:10.1111/acel.70635
- Semaglutide slows epigenetic aging in a randomized trial of HIV-associated lipohypertrophy. *Nature Communications* (2026). doi:10.1038/s41467-026-72861-3

Analysis by Claude (Anthropic model `claude-opus-5-5`), using Python (numpy, pandas, pyarrow, matplotlib), pyaging 0.6.4 model files, biolearn 0.9.1 reference data, and public GEO data.
