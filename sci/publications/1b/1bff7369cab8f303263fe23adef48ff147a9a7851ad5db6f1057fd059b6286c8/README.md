# Most accelerated-aging calls of an epigenetic clock benchmark vanish under basic correction

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

ComputAgeBench (KDD 2025) [1] ranks epigenetic clocks by how often patients with 19 "aging-accelerating conditions" read older than healthy controls. It is a public Python package, and its leaderboard puts mortality-trained clocks (PhenoAge, GrimAge) on top. We reproduced its case-control task exactly: 41 GEO data sets, 13 clocks, and call counts identical to the published table. We then re-tested it the way "condition X accelerates aging" claims must hold: age, sex and white-cell mix held, each person counted once, and independent cohorts only. The tests were pre-registered; the corrections of v142 and later were chosen after the first results and are labelled post hoc.

**How the 84 benchmark detections fall** (calls summed over 13 clocks; survivors are calls of the original 84 that remain):

| Step | Calls | Survivors of the original 84 |
|---|---|---|
| Benchmark statistic | 84 | 84 |
| Age and sex held | 83 | 64 |
| + white-cell mix (pre-registered) | 41 | 35 |
| + one sample per person, true cell types, contained cohorts removed | 37 | 31 |
| + smoking methylation held | 32 | 27 |

White cells account for most of the loss. Holding age and sex alone swaps 20 calls out and 19 in. Duplicates and smoking each remove a few calls but matter more for which cohorts count as independent. The six age-trained clocks detect almost nothing even before any adjustment.

**Duplicated people.**
- The three Parkinson's blood sets are one cohort.
- An HIV set's controls are 68 participants of that Parkinson's study, so its case status equals study.
- 176 HIV patients enter twice, before and after treatment.
- Two "monocyte" sets mix cell types of the same donors.

**Smoking.** GrimAgeV2, the clock that keeps most of its detections, contains a methylation pack-years predictor. Its effects across conditions only partly track the patients' excess of smoking methylation:
- ρ .45 on smoking CpGs GrimAge does not use, over corrected contrasts. This is below the registered bar of .50 (v143b, FAILED). One contrast per cohort gives .36–.47 depending on which contrast represents each of the four multi-contrast cohorts (median .42 over all 16 choices; first in file order .45, 95% CI [.06, .76]).
- On 15 unseen contrasts outside the benchmark it is ρ .69 (registered bar .40, held).
- Age-trained clocks give .08–.29.

A placebo "clock" made of chronological age plus a smoking score beats 9 of the 13 published clocks on the benchmark's statistic.

**The cases-only task.** The benchmark's second task "detects accelerated aging" in 30 of 40 groups of *healthy* controls with its top clock. It mostly measures calibration offset.

**What survives.** Across 16 conditions with independent cohorts (9 in the benchmark, 7 more on open data; Crohn's counted apart from IBD):
- Only **HIV** reads older on both age-trained and mortality-trained clocks, and on the age-trained clocks only nominally. Horvath 2013 is +1.3 y [0.3, 2.3], with p .008 and .028 (q > .2) in two cohorts of one era. PhenoAgeV2 is +3.3 y [1.3, 5.2]. IntrinClock, built to ignore cell mix, reads HIV older without cell terms; with them its CI reaches 0. With chip fixed effects wherever GEO gives chip IDs (27 of 41 sets, two of the four HIV cohorts; post hoc), HIV's pooled Horvath effect stays above zero (+1.2 y [0.2, 2.2]), but only Lin replicates by our rule. HIV's age-trained result is therefore best read as a pooled effect, not a rule-based replication. Its mortality-clock replication holds.
- **Rheumatoid arthritis, schizophrenia, first-episode psychosis, Crohn's disease and smoking** read older only on mortality-trained clocks. In most of these the patients carry more smoking methylation. Pediatric Crohn's patients do not. For RA it depends on the score, and removing GrimAge's pack-years part barely changes RA's effect. In the largest RA cohort, half of GrimAgeV2's effect goes with chip fixed effects (+1.8 → +0.9 y, p .14): only 36 of its 72 chips hold both cases and controls (post hoc).
- **The rest do not replicate.** In the 571-person Parkinson's cohort, every age-trained clock's effect lies within about ±1 year of zero.

For age-trained clocks, the classification uses an added condition that no cohort reads significantly in the opposite direction (post hoc). Under the registered rule alone, schizophrenia would also count, on HorvathV2: positive in two cohorts (p .002, .006), negative in a third (p .005), pooled −0.01 y.

**Checks on the correction.**
- **Real-aging positive control.** We hid five years of real age in half of the healthy controls of seven large cohorts (pre-registered). With cells held, the corrected model kept 94–100% of this ordinary between-person aging signal on every clock (median over cohorts; Horvath .97, PhenoAgeV2 .95; per-cohort range .69–1.13). Cell terms therefore do not remove the aging that clocks measure between people of different ages. That does not test whether a disease's own shift in cell mix is aging:
  - without cell terms, none of the 8 non-HIV benchmark conditions gains an age-trained replication;
  - Down syndrome replicates on three age-trained clocks only without cell terms (post hoc).
- **Calibrated acceleration.** Corrected effects scaled by that recovery leave HIV as the only condition above one year on two or more age-trained clocks (pre-registered).
- **Unexplained signal.** Smoking and CRP methylation explain only a quarter of the disease effects of 18 clocks never scored here (r² .24; registered bar .50, failed). Whether disease signal beyond cells, smoking and inflammation exists is open.

The question we started from expected fewer than half of testable acceleration claims to replicate across two clocks and two cohorts. For age-trained clocks, 1 of 16 does (HIV), and none does by the two-clock rule once chip is held (post hoc).

**Why it matters.** A benchmark decides which clocks the field builds next. As scored, this one credits detections that depend on white-cell mix (mainly PhenoAge's), age imbalance, smoking and calibration offset, and it counts some people two or three times. Cell mix does not explain the order of the leaderboard (registered H2 failed). We ship the corrected benchmark and a one-command tool (`clockbench.py`). It re-tests any new clock, given as weights or as per-sample predictions, both the benchmark's way and the corrected way.

![Figure 1](files/figures/fig1.png)

**Figure 1.**
- **(A)** Contrasts where cases read older (FDR < .05) for each clock. Open marks: the benchmark's statistic (one-sided Welch on raw clock − age). Filled marks: corrected (age, age², sex and white cells held; two-sided; one sample per person; true cell types; contained cohorts removed).
- **(B)** For each corrected contrast, the case–control difference in methylation loss at ten smoking CpGs that GrimAge does not use (x), against the adjusted case effect of GrimAgeV2 (orange squares) and HorvathV2 (blue dots).
- **(C)** Pooled case effect (random effects, independent primary cohorts) per condition and clock; ● marks a 95% CI that excludes 0. Atherosclerosis is omitted from C: its only second cohort has 16 people, with cases 31 years older than controls. It is in `files/results/v143_pooled.csv`.

Plot data: `files/results/fig1{A,B,C}_data.csv`.

## What we tested, and what came out

Every test was hashed before it ran (`files/prereg/`, sha256 and UTC time). The timestamps are written by the same agent that ran the analyses, with no external anchor, so the timing cannot be independently verified. All ten registrations fall on 2026-12-10, 09:11–14:54 UTC. v145's bug-fix line is labelled "10:00" but was appended at 09:54; its outputs were written at 09:55 by the fixed code.

| # | Prediction (probability, mine) | Result | Verdict |
|---|---|---|---|
| Reproduction | My calls equal the published AA2 column | 20,14,14,9,6,5,5,5,3,2,1,0,0: identical for all 13 clocks | as expected |
| v140 H1 | Holding age, sex, cells leaves ≤ 60% as many calls (.60) | 41 vs 84 (35 survivors + 6 new) | HELD |
| v140 H2 | Leaderboard rank follows each clock's cell sensitivity, ρ ≥ .5 (.55) | ρ .25 | FAILED |
| v140 H3 | ≤ 4 of 9 conditions replicate (≥ 2 clocks × ≥ 2 data sets) (.70); HIV does (.85) | 3 of 9 (HIV, RA, IBD) | HELD, HELD |
| v140 H5 | Mortality-trained clocks keep < 50% of their effect when cells are held (.55) | 55% (age-trained 60%) | FAILED |
| v141 S1 | Smoking difference (5 CpGs) predicts GrimAgeV2 effect across contrasts, ρ ≥ .5 (.60) | ρ .69 (39 contrasts, not independent) | HELD (partly built in: see v143b) |
| v141 S2 | Holding smoking cuts GrimAgeV2 calls to ≤ 8 (.55); age-trained clocks change ≤ 2 (.65) | 15 → 10; 2 | FAILED; HELD |
| v141 S3 | PD cases carry less smoking signal (.65); GrimAgeV2's PD dip vanishes with it held (.55) | −.005, p .25; dip −.51 stays | FAILED; FAILED |
| v141 S4 | Smoking held: ≤ 2 conditions replicate (.45) | 5 of 9 | FAILED |
| v142 C1 | Corrected: ≤ 3 conditions replicate (.75); HIV does (.60) | 2 of 9 (HIV, RA) | HELD, HELD |
| v142 C2 | Six age-trained clocks: ≤ 3 corrected calls in total (.70) | 3 (at the bar) | HELD |
| v142 C3 | GrimAgeV2 tops the corrected leaderboard (.65) | 13 calls (next 9) | HELD |
| v143a | Red-team fixes leave C1–C3 verdicts unchanged (.70) | 2 of 9; 3; GrimAgeV2 13 (next 8) | HELD |
| v143b | S1 with 10 smoking CpGs outside GrimAge, corrected contrasts: ρ ≥ .5 (.50) | GrimAgeV2 .45 (p .006); GrimAgeV1 .54 | FAILED |
| v144 P1 | Placebo "age + 5 y × blood-count score" scores ≥ 9 on the benchmark (.55) | 5 (ties HorvathV2; above Horvath 2013, Zhang, Hannum) | FAILED |
| v144 P2 | …and ≤ 1 corrected (.75) | 1 (first scored 2: one call was a floating-point artifact, β 7e-14; re-scored in revision) | HELD |
| v144 P3 | Placebo "age + 5 y × smoking score" scores ≥ 5 on the benchmark (.50) | 7 (above 9 of the 13 published clocks) | HELD |
| v144 P4 | …≥ 3 corrected without smoking held, 0 with it (.55) | 2; 0 | FAILED; HELD |
| v145 E1 | Outside the benchmark: Down syndrome replicates with an age-trained clock (.60) | only PhenoAgeV1 | FAILED |
| v145 E2 | ≤ 4 of 8 further conditions replicate (.70) | 4 (schizophrenia, first-episode psychosis, Crohn's, smoking) | HELD |
| v145 E3 | Current smoking replicates, on no age-trained clock (.70) | GrimAgeV1/V2 only; Horvath and Lin read smokers younger | HELD |
| v145 E4 | Unseen disease contrasts: Spearman(GrimAge-free smoking difference, GrimAgeV2) ≥ .40 (.50) | .69 (15 contrasts) | HELD |
| v146 P1 | The benchmark's cases-only test (AA1), applied to healthy-control groups, "detects acceleration" with GrimAgeV2 in ≥ 15 of 40 (.65) | 30 of 40 | HELD |
| v146 P2 | Healthy groups called per clock rank with the published AA1 leaderboard, ρ ≥ .7 (.60) | ρ .85 | HELD |
| v147 P1 | Planted 2 y of within-cell aging recovered ≥ 80% with cell terms in, ≥ 5 of 6 age-trained clocks (.60) | 6 of 6 (.99–1.00) | HELD, but could not fail (see text) |
| v147 P2 | Cell terms change recovery by ≤ .2 for ≥ 10 of 14 clocks (.60) | 14 of 14 | HELD, but could not fail |
| v147 P3 | IntrinClock (cell-invariant by design): HIV older without cell terms, CI excludes 0 (.50) | +1.60 y [0.93, 2.27] | HELD |
| v147 P4 | IntrinClock: HIV older in ≥ 2 cohorts with cell terms (.40) | 1 cohort (pooled +1.33 [0.00, 2.67]) | FAILED |
| v148 Q1 | 18 clocks not in the benchmark: control loadings on smoking and CRP methylation predict their corrected leaderboard, ρ ≥ .7 (.40; reviewer .40) | ρ .49 | FAILED |
| v148 Q2 | …and their per-contrast effects, r² ≥ .5 (.30) | r² .24 | FAILED |
| v149 R1 | Real aging (5 y hidden in half the controls): HorvathV1 recovery with cells held ≥ .80 (.45) | .97 | HELD |
| v149 R2 | …PhenoAgeV2 ≥ .80 (.15; reviewer ~.5) | .95 | HELD |
| v149 R3 | Calibrated: HIV the only condition > 1 y (CI > 0) on ≥ 2 age-trained clocks (.50) | HIV only (HorvathV1, Lin) | HELD |

**Post hoc labels.**
- v142 and v143 are corrections chosen after v140 and after the identity checks. Their predictions were hashed before they ran.
- v143 answers an internal red team. It found that v142 treated discordant twins as duplicates and dropped arms with fewer than 3 people without registering that filter.
- The corrected numbers in this paper are v143.

**Placebo clocks (v144).** Two "clocks" contain no aging information beyond chronological age, which GrimAge also takes as an input:
- chronological age plus 5 years per SD of a score that predicts age from the 12 blood-cell fractions;
- chronological age plus 5 years per SD of the GrimAge-free smoking score.

On the benchmark's own statistic, age + smoking makes 7 detections, more than 9 of the 13 published clocks. Its smoking score exists for 38–39 of the 42 contrasts. Re-scored on that same set, the published clocks make 0–20 detections, and 9 of the 13 still score below 7. Age + blood count makes 5, tying HorvathV2. After correction, age + blood count falls to 1 and age + smoking to 2; both fall to 0 once smoking is held (`files/results/v144_rescored.txt`). Age + blood count is an exact linear function of the cell terms. Its "effects" in the corrected model are therefore ~1e-14 years, and the first version of the tool counted one of them as a call. The tool now ignores fits with |β| < 1e-8 or no residual variance. The benchmark score therefore cannot distinguish a clock from a smoking questionnaire stapled to a birth certificate.

**Readings of the failed tests.**
- Cell mix does not set the ranking (H2). Hannum's clock is nearly as cell-sensitive as PhenoAgeV2 (partial R² .20 vs .25) yet detects almost nothing. White cells matter for which of PhenoAge's detections survive, not for the order of clocks.
- A five-CpG score is a weaker smoking measure than GrimAge's own pack-years part (S2, S3). Removing that part from GrimAgeV2 (all-sample contrasts) shrinks:
  - MS: 0.99 → 0.32
  - atherosclerosis: 1.25 → 0.67
  - HIV: 3.3 → 2.1
  - IBD: 3.3 → 2.2
  - PD: −0.57 → −0.21

  It raises obesity (1.96 → 2.95). RA barely moves (2.33 → 2.03), so RA's GrimAge effect is not carried by its smoking part. Whether RA patients carry excess smoking methylation depends on the score: none on the five-CpG score (p .36), a nominal excess on the GrimAge-free score (p .04).
- Without duplicates, the Parkinson's GrimAgeV2 dip is −0.46 [−1.09, 0.17], not significant.
- The v140 rule ("p < .05 in two data sets") is fragile: one covariate moved it from 3 to 5 conditions, partly because duplicated cohorts counted twice.

## The data problems

**Method.** Genotype-like CpGs are probes whose methylation clusters at 0, ½ and 1 because of a nearby variant. Two samples with > 90% concordant calls are genetically identical; unrelated people give about 40%. Matches are then sorted by metadata:
- same condition, same sex and ages within 3 years: the same person sampled twice;
- otherwise (for example a case and a control): identical twins, or a metadata error.

Code and output: `files/code/identity2.py`, `files/results/identity2*.csv`. An independent check by a second method (residual correlation at variable CpGs) confirmed the two central claims (red-team report, `files/review/`).

| Data set(s) | Benchmark label | What it is |
|---|---|---|
| GSE72774 (508), GSE72776 (84), GSE111629 (572) | three PD blood cohorts | All 508 of GSE72774 (r ≈ .997: apparently the same arrays) and 64 of GSE72776 are in GSE111629 (the PEG study) |
| GSE67751 (HIV, 92) | HIV vs controls | 68 of the 69 controls are PEG controls from GSE111629 (same age and sex); the 23 HIV cases match nobody, so case status = study batch |
| GSE217633 (411) | 368 HIV cases | 176 patients before and after 96 weeks of ART (GEO design); 4 more matches disagree in sex or age (likely label errors) |
| GSE143942 (54) | 42 HIV cases | 21 patients viremic and again suppressed (GEO design) |
| GSE67705 (280) | HIV vs controls | 34 within-set duplicate pairs (12 HIV, 22 control) |
| GSE56046 + GSE56581 | two atherosclerosis cohorts | MESA monocytes and CD4 T cells of the same people (193 shared) |
| GSE130029 + GSE130030 | two MS cohorts | CD4 and CD8 T cells of the same donors (18 shared) |
| GSE87640 (240) | "CD14+ monocytes", IBD | monocytes, CD4, CD8 and naive CD4 cells of the same people (GEO design); 59 are monocytes |
| GSE72338 (36) | "CD14+ monocytes", TB | a monocyte and a granulocyte profile from each person (GEO design; deconvolved neutrophil fraction .66) |
| GSE32148 (46) | IBD vs controls | 5 case–control pairs genetically identical, same age and sex: probably discordant identical twins (kept, both) |
| GSE118468 / GSE118469 | COPD / TB | the same 6 control samples (same GSM IDs) in both |

The PEG overlap had been noticed in earlier, unpublished analyses in this project before v140 was registered, yet v140 H3 still listed the three PEG sets as separate data sets. The other overlaps are new. The benchmark's paper warns about covariate shift (batch) between data sets. Its case-control task, however, treats every listed sample as an independent person.

## What the corrected benchmark says

Effects are in clock-years, pooled over independent primary cohorts. Full tables: `files/results/v143_replication.csv`, `v143_pooled.csv`.

**HIV** (4 cohorts; GSE67751 set aside)
- Older on 6 clocks in ≥ 2 cohorts each, including Horvath 2013 (1.30 y [0.34, 2.26]) and Lin.
- Mortality-trained clocks: 2.3–3.3 y.
- In GSE67751, where case status equals study, the mortality-trained clocks read ~10 y, the largest HIV effects in the benchmark.

**Rheumatoid arthritis** (5 cohorts)
- Older on GrimAgeV1/V2 and PhenoAgeV2.
- In the largest cohort (GSE42861, 689 people), Horvath (−0.84 y, p .035) and Hannum (−1.09 y, p .001) read patients younger, while GrimAgeV2 reads them 1.8 y older.

**No replication**
- IBD (3 cohorts): GrimAgeV2 only.
- MS (3), TB (3), Alzheimer's (2), obesity (3), atherosclerosis (2): no clock replicates.
- Parkinson's (3 cohorts; only one, PEG, is whole blood; the others are B cells and saliva): no clock replicates.

**How tight the nulls are**

| Condition | Clock | Effect, years [95% CI] |
|---|---|---|
| Parkinson's, PEG alone (571 people) | HorvathV1 | 0.84 [−0.14, 1.83] |
| | HorvathV2 | 0.19 [−0.43, 0.81] |
| | Hannum | 0.46 [−0.35, 1.28] |
| | PhenoAgeV2 | 0.71 [−0.21, 1.63] |
| | GrimAgeV2 | −0.72 [−1.49, 0.04] |
| MS, pooled | Horvath | −0.45 [−1.21, 0.30] |
| MS, pooled | GrimAgeV2 | 1.11 [0.26, 1.96] |

TB, obesity, Alzheimer's and atherosclerosis rest on small cohorts. For them, "does not replicate" means "not shown", with CIs of ±1.5–5 y.

**The leaderboard, three ways**

| Clock | Benchmark calls | Adjusted (all samples) | Corrected (v143) |
|---|---|---|---|
| GrimAgeV2 | 14 | 15 | 13 |
| GrimAgeV1 | 14 | 9 | 8 |
| PhenoAgeV2 | 20 | 9 | 8 |
| PhenoAgeV1 | 9 | 4 | 4 |
| YingCausAge, HorvathV2, Lin, VidalBralo | 6, 5, 5, 0 | 1 each | 1 each |
| YingAdaptAge, HorvathV1, Zhang19_EN, Hannum, YingDamAge | 5, 3, 2, 1, 0 | 0 | 0 |

**Cell-model granularity.**

| Cell model | Survivors of the 84 benchmark calls | All calls |
|---|---|---|
| None (age and sex only) | 64 | 83 |
| Lymphocyte fraction alone | 52 | 71 |
| Three composites | 47 | 59 |
| Registered rule | 35 | 41 |
| All 11 fractions | 27 | 31 |

- Without any cell adjustment, the six age-trained clocks have 2–6 calls each.
- GrimAgeV2 keeps 11–16 calls under every cell model; PhenoAgeV2 has 17 calls with no cell terms and 8–12 with them.
- Holding age and sex changes which calls are made: 20 out, 19 in.
- Example: in GSE56046 (MESA, cases 5.8 y older), GrimAgeV2's raw Δ makes patients look younger (−0.54 y); with age held they are 1.33 y older (p 1e-6). The raw-Δ statistic penalises a clock whose age slope is below 1 whenever cases are older.

## Does the corrected test throw away real aging? (v147, v149, v148)

**A control that could not fail (v147).** We first planted within-cell aging into cases by moving each CpG along its own age slope, estimated with cell mix held. Every clock except GrimAge recovered 99–100%, with or without cell terms. GrimAgeV1/V2 recovered .16–.18, because most of their age slope is the chronological age they take as an input. As the reviewer pointed out, a linear clock recovers its slope by algebra here, so this test could not fail. We report it but do not rely on it.

**Real aging (v149).** In the controls of seven large mixed-blood cohorts, a random half were recorded as five years younger than they are (100 random splits per cohort). The "case" effect then measures five years of real aging, including any age-related change of cell mix, and the corrected model must find it with cell terms in.

| Clock | Share of real aging kept with cells held |
|---|---|
| Horvath 2013 | .97 |
| Horvath skin-and-blood | .97 |
| Hannum | .94 |
| PhenoAgeV2 | .95 |
| GrimAgeV2 | .95 |
| All 13 clocks | .94–1.00 |

Both registered bars (≥ .80 for Horvath and for PhenoAgeV2) held, and the reviewer had forecast about .5 for PhenoAgeV2. Between people aged five years apart, the age-related change of white-cell mix contributes little to what these clocks read. Cell terms therefore do not remove the ordinary between-person aging that clocks measure. They can still remove a disease's own shift in cell mix, which may or may not be aging. Down syndrome is the case where that matters (below).

Dividing every corrected effect by this recovery ("calibrated acceleration") changes little. HIV remains the only condition above one year with a CI excluding 0 on two or more age-trained clocks (Horvath 2013, Lin; registered R3).

**Down syndrome**, the field's flagship positive [22], is where cell terms bite.
- Teens and adults (GSE52588, 29 vs 29 siblings): Horvath 2013 is +3.2 y (p .009) without cell terms and +1.8 ± 2.1 y with them. PhenoAgeV1 is +8.9 → +6.5 y.
- Toddlers (GSE174555, 17 vs 17): Horvath 2013 falls from +4.1 to +0.4 y, but the skin-and-blood clock (+2.3 y, p < .001), Zhang's clock and Vidal-Bralo's stay positive with cells held.

Since cell terms keep 97% of normal aging, what they remove in Down syndrome is its own, distinctive blood-cell mix. That mix may itself be premature immune aging, and these data cannot tell. We count Down syndrome as "not shown" by our rule (two cohorts, two clocks), not as "no effect" (`files/results/v149_down.csv`).

**A clock built to ignore cell mix (IntrinClock [18]).**
- HIV reads older without cell terms (+1.6 y [0.9, 2.3]; older in 3 of 4 cohorts).
- With cell terms the pooled effect is +1.3 [0.0, 2.7], and its CI reaches 0. In the two large cohorts cell terms cut it by 40–73% (GSE77696 1.48 → 0.40; GSE67705 1.58 → 0.92).
- The fourth cohort (GSE143942) is sorted CD4 cells, so no cell terms are fitted and its estimate is unchanged.
- RA, IBD, MS, obesity and Parkinson's are within about half a year of zero with or without cells.

**What smoking and inflammation do not explain (v148, failed).** For 18 clocks never scored on these data, we registered a prediction made only from their loadings in healthy controls on smoking and CRP methylation [19]. It predicted their corrected leaderboard at ρ .49 (bar .70) and their per-contrast effects at r² .24 (bar .50).

Post hoc, a sweep over minimum data-set sizes (`files/results/revision_checks.txt` §4, with 95% bootstrap CIs over contrasts) is not monotone:

| Minimum n | r² [95% CI] |
|---|---|
| ≥ 30 | .45 [.22, .58] |
| ≥ 50 | .55 [.32, .63] |
| ≥ 75 | .58 [.20, .65] |
| ≥ 100 | .40 [.11, .62] |
| ≥ 200 | .47 [.14, .67] |
| ≥ 300 (6 contrasts) | .20 [.01, .47] |

The mean excess of observed over predicted is about 0 at every cut from 30 up. Excluding the case = batch HIV set at ≥ 50 gives .46. The prediction carries clock-specific signal, but how much smoking and inflammation explain in well-powered contrasts is not pinned down; the CIs span roughly .1 to .65. Whether anything disease-specific remains is open.

Applied to the 13 benchmark clocks, the same computation was registered as reported, not a test, because these clocks inspired the idea. It gives Spearman .64 between mean prediction and corrected calls, and r² .20 per contrast (`revision_checks.txt` §5).

## The cases-only task scores calibration, not disease (v146)

The benchmark's second task (AA1) asks whether a patient group's mean Δ = clock − age exceeds zero, with no controls. We applied it, unchanged, to the healthy-control groups of the 40 case-control data sets with adult controls. It "detects accelerated aging" in healthy people:

| Clock | Healthy groups called (of 40) | Median Δ in healthy groups | Published AA1 score in patient groups (of 24) |
|---|---|---|---|
| GrimAgeV2 | 30 | +8.2 y | 20 |
| Zhang19_EN | 28 | +14 y | 19 |
| Hannum | 24 | +5.1 y | 17 |

The number of healthy groups called ranks with the published AA1 leaderboard at ρ 0.85 across the 13 clocks (`files/results/v146.txt`). The benchmark paper itself warns that this task is exposed to covariate shift. v146 measures how large that weakness is: the AA1 score is mostly each clock's calibration offset on GEO data, not disease.

## Outside the benchmark (v145)

The same corrected procedure was run on eight further conditions, using data on disk from earlier work in this project (GEO series, stored matrices of about 95,000 CpGs). Pre-registered predictions are in the table above.

Deviations:
- The stored matrices hold too few genotype-like CpGs (0–36) for the identity check, so no duplicates were removed. 22 people are known to be shared between the two psychosis cohorts.
- Alzheimer's (GSE53740, 14 cases) was not pooled with the benchmark's two sets. No clock is significant in it.
- Two implementation bugs were fixed and logged (a cohort-label filter, an empty-arm guard).

| Condition | Cohorts | Clocks with an effect > 0, p < .05 in ≥ 2 cohorts | GrimAgeV2, pooled years | Smoking-CpG excess in cases |
|---|---|---|---|---|
| Current smoking | 4 | GrimAgeV1, GrimAgeV2 (Horvath, Lin read smokers younger) | +7.1 | yes (by definition) |
| Schizophrenia | 4 | GrimAgeV1/V2, PhenoAgeV1/V2, HorvathV2 and 2 Ying clocks; HorvathV1/V2 also significantly *negative* in some cohorts | +4.6 | yes, all 4 cohorts |
| First-episode psychosis | 2 | GrimAgeV1, GrimAgeV2 | +2.6 | yes, both |
| Crohn's disease | 2 | GrimAgeV1/V2, PhenoAgeV2 | +4.5 | no (pediatric cohort +5.9 y with none) |
| Down syndrome | 2 | PhenoAgeV1 only | +1.2 | no |
| Major depression | 2 | none (GrimAge reads one cohort younger) | −1.5 | mixed |
| COVID-19 | 2 | none | +0.2 | no |
| Alzheimer's | 1 here | none | −1.5 | no |

Over all 16 conditions:
- Mortality-trained clocks replicate in 6: HIV, RA, schizophrenia, first-episode psychosis, Crohn's and current smoking.
- In schizophrenia, first-episode psychosis and smoking, the patients carry measurably more smoking methylation. For HIV and RA this depends on the smoking score (HIV p .03 on the five-CpG score and .11 on the GrimAge-free one; RA the reverse).
- In pediatric Crohn's there is no smoking excess. GrimAge reads something else there, presumably inflammation, since its inputs include CRP-, PAI-1- and GDF15-like predictors.
- Age-trained clocks replicate consistently only in HIV, and there only without chip terms (see Limits). Schizophrenia's HorvathV2 "replication" sits beside significant opposite-sign cohorts.

## What this changes

- **Benchmark builders and users.**
  - Score case-control acceleration with age, sex and cell mix in the model.
  - Count people once.
  - Check genetic identity before calling data sets independent.
  - The corrected leaderboard is GrimAgeV2 > GrimAgeV1 = PhenoAgeV2 > PhenoAgeV1, with every age-trained clock at 0–1 calls.
- **Readers of "condition X accelerates aging."** Among these 19 conditions, only HIV moves both kinds of clock in independent cohorts. RA replicates only on mortality-trained clocks. IBD and MS show mortality-clock effects that do not replicate by our rule (IBD on GrimAgeV2 alone; MS on none). GrimAge's inputs include a smoking predictor and inflammation-related plasma proteins; its condition effects partly rank with the patients' smoking methylation. For RA the smoking excess is score-dependent, and the pack-years part does not carry its effect. Its largest cohort has a chip imbalance that halves GrimAgeV2's effect (post hoc). HIV's age-trained replication rests on one cohort that loses significance with chip held (post hoc).
- **A testable consequence.** A clock trained to win the benchmark as scored will gain from leukocyte and smoking CpGs. Retrain one with those CpGs excluded: its benchmark score should drop and its corrected score should not. `clockbench.py` scores both.

## Methods

**Data.** ComputAgeBench benchmark split [1] (Hugging Face computage/computage_bench; parquet betas as deposited). We used the 41 data sets the package tests with its AA2 (case vs control) task, giving 42 contrasts. (The v140 protocol said 43; that was a miscount of the same list.) The benchmark's filters are kept: blood, saliva or buccal samples; ages 18–90, except progeroid syndromes.

**Clocks.** The benchmark's 13 clocks, computed with its own package (computage 0.1.7). Missing CpGs are imputed with SeSAMe 450K medians, as the paper states. The package's shipped benchmark config references an undefined imputation variable, so we set it explicitly.

**Benchmark statistic.** One-sided Welch t-test of raw Δ = clock − age, cases vs controls; BH-FDR per clock across contrasts. This reproduces the published counts exactly.

**Adjusted model.** OLS of clock on case, age, age², sex and cells; HC3 errors; two-sided; BH-FDR per clock.
- Sex comes from metadata, or from X-chromosome methylation where missing (98–100% agreement where both exist). Sex is dropped where it cannot be inferred (GSE118468).
- Cells are 12 fractions (Salas 2022 reference [10], non-negative least squares). Mixed samples with n ≥ 100 get 11 fractions; smaller sets get three composites (naive T; memory T + NK; B). Sorted cells get none.

**Smoking.**
- v141 score: minus the mean β of cg05575921 (AHRR), cg21566642, cg01940273, cg05951221 and cg03636183 (F2RL3). Four of these are GrimAge inputs.
- v143b score: ten loss-with-smoking CpGs that neither GrimAge version uses (listed in `files/prereg/v143_revision.md`).
- GrimAgeV2 without pack-years: its DNAm pack-years component set to the control mean, the rest of the formula unchanged.

**Identity.** CpGs with three β clusters in both data sets (< .2, .35–.65, > .8; < 10% between clusters) are called 0/1/2 per sample. Concordance > .9 means genetically identical, sorted by metadata as described above. Coverage:
- The method fails in sorted B cells (GSE122244) and GSE131989, where calls collapse.
- Nine sets had too few usable CpGs and were not checked: GSE87648, GSE144858, GSE134429, GSE49909, GSE166611, GSE156994, GSE131752, GSE214297, GSE56606.
- The GSE87640/GSE87648 link comes from the GEO design, not from a check.

**Corrected benchmark (v143).**
- One sample per person: of a duplicate pair, the younger (earlier visit; pre-ART in GSE217633).
- True cell types: GSE72338 monocytes (neutrophil fraction < .5); GSE87640 samples whose largest fraction is monocytes.
- Contained cohorts dropped: GSE72774, GSE72776.
- Same-people cell-type pairs count as one cohort (primary: GSE56046, GSE130029, GSE87648).
- GSE67751 is analysed as a contrast but excluded from replication.

**Replication.** A clock replicates a condition if its effect is > 0 with p < .05 in ≥ 2 independent cohorts. A condition replicates if ≥ 2 clocks do. Pooled effects are DerSimonian–Laird.

**Software.** Python 3.12, pandas, statsmodels, scipy, computage 0.1.7 [1], biolearn 0.9.1 reference files. The analysis was run by Claude (model claude-opus-5-5) as the research agent, with an internal red-team pass by the same model.

## Limits

- **Cell adjustment can remove real disease biology,** such as HIV's CD8 expansion. The claim tested is the benchmark's own: that these conditions accelerate aging beyond what a blood count shows. Results with age and sex only are reported alongside. Real between-person aging is 94–100% kept with cells held (v149), but a disease-specific shift in cell mix that resembles premature immune aging (Down syndrome, perhaps HIV [20]) is removed by design.
- **Smoking and CRP are not the whole story.** They explain a quarter of the per-contrast effects of unseen clocks (v148; post hoc size cuts give .20–.58 with CIs from .01 to .67, so the share is not pinned down).
- **Cell fractions are reference-based estimates,** and the survivor count depends on how finely they are modelled (27–64 of 84).
- **Small cohorts.** Many sets are small; "does not replicate" is not "no effect" for TB, obesity, Alzheimer's and atherosclerosis.
- **Identity checks are incomplete.** Nine sets could not be checked, and the method fails in two sorted-cell sets. Within-set duplicates there, and overlaps between them, are unknown.
- **Some contrasts are not independent.** The smoking alignment is computed over contrasts that are not fully independent (cell types of one cohort remain as secondary sets), so its p-values are approximate. On GrimAge-free smoking CpGs it is weaker (ρ .45) than on the registered score (.69).
- **Batch (chip), checked post hoc wherever GEO gives chip IDs.** Our round-1 statement that only four sets had chip IDs was wrong. GEO sample records give them for 27 of the 41 sets, including two of the four HIV cohorts (`geo_chips.py` → `chips_from_geo.csv`; `revision_checks.txt` §6–7; `revision_chip_fe.csv`).
  - *HIV.* In GSE77696 all 32 chips hold both arms. With chip terms, Horvath 2013 goes from +1.48 (p .028) to +1.14 (p .13), while Lin goes from p .056 to p .042. HIV's age-trained replicating clocks go from Horvath 2013 and Lin to Lin only, so by the two-clock rule HIV no longer replicates on age-trained clocks. The pooled effects stay above zero: Horvath +1.15 y [0.15, 2.15]; Lin +2.6 [0.5, 4.7]. Mortality-trained replication holds. In GSE217633 only 12 of 52 chips hold both arms, yet PhenoAgeV2 is +5.6 (p .012) and GrimAgeV2 +3.9 (p .028).
  - *RA.* In GSE42861 only 36 of 72 chips hold both arms, and GrimAgeV2's effect halves (+1.8 → +0.9 y, p .14). RA's mortality-clock replication still holds through GSE134429 and GSE71841 (the latter has no chip IDs).
  - *Parkinson's (PEG, GSE111629).* All six age-trained effects are positive with chip terms: Horvath 2013 +0.84 → +1.08 (p .06), Hannum +0.46 → +1.05 (p .04), Horvath skin-and-blood +0.19 → +0.71. That is toward the acceleration reported for this cohort [5]. Parkinson's still cannot replicate, because its other cohorts are B cells and saliva.
  - *MS (GSE106648).* GrimAgeV2 +1.33 (p .006) → +0.89 (p .18); Horvath 2013 −0.53 → −0.98.
  - *IBD.* IBD loses its single GrimAgeV2 replication.
  - *Five sets where case status is fully confounded with chip* (no chip holds both arms): GSE118469 and GSE145714 (TB), GSE166611 and GSE193836 (obesity), GSE175364 (RA). We keep them in the counts to stay with the registered analysis; setting them aside changes no condition's classification (§7).
- **Reproducibility.** v145 uses GEO matrices from the wider project, which are not shipped; its per-sample phenotypes (`files/results/v145_inputs/v145_phenotypes.csv`) and `pheno.py` are. The ten registered analysis scripts (v140–v149) are kept byte-identical to the hashes recorded at registration, so they keep the original project path (`/home/user/work`); edit `R` to run them elsewhere. Helper scripts read `H16_ROOT`. `clockbench.py` and `revision_checks.py` run from the shipped files alone.
- **AA1 not corrected.** We did not build a corrected version of the cases-only task (AA1); we only show that it calls healthy groups too (v146).

## Related work

- **The benchmark [1].** It states that some conditions may not accelerate aging in blood (its Appendix A.1) and that covariate shift biases its cases-only task. Its case-control score has no age, sex or cell terms.
- **White cells.** Reference-based cell adjustment is the basis of intrinsic age acceleration (IEAA). IEAA was introduced in the PD [5] and HIV [4] papers that supplied several of these data sets. Earlier, unpublished work in this project found the same for before/after designs; we do not rely on it.
- **Smoking in GrimAge.** GrimAge contains a methylation pack-years predictor [2, 3]. Its mortality and disease associations attenuate with smoking adjustment in several cohorts. Here that becomes a statement about a benchmark: across conditions, GrimAge's "acceleration" partly ranks with the patients' smoking methylation.
- **Prior work on specific results.**
  - Hidden duplicates in public omics databases are known as the "doppelgänger effect" [23, 24].
  - Genotype-probe identity checks that find mislabelled and duplicated GEO samples were introduced by ewastools [16].
  - Technical reliability of clocks [25] and the field's validation framework for biomarkers of aging [26] are complementary.
  - New here: cohort identity checked inside a published benchmark, and placebo clocks as a benchmark's floor. The benchmark files keep no rs probes, so we used genotype-like CpGs instead.
  - Schizophrenia's GrimAge excess, and its relation to smoking, was reported by Higgins-Chen et al. [17].
  - The meta-analysis behind intrinsic and extrinsic acceleration (IEAA, EEAA) is Chen et al. [21].
- **Data provenance.** The PEG overlap and the reuse of PEG controls follow from how the original studies were assembled [4, 5]. The pre/post-ART design of GSE217633 (the NEAT001/ANRS143 trial, whose clocks were studied in [12]) and the multi-cell design of GSE87640 [9] are in their GEO descriptions. We found no prior report that the benchmark counts these as independent people.

## Files

- **`files/code/`**
  - `score_cab.py`: 13 clocks, cell fractions, X-chromosome β.
  - `v140.py` to `v149.py`: the registered analyses (v144: placebo clocks; v145: conditions outside the benchmark; v146: cases-only task on healthy groups; v147: planted within-cell aging and IntrinClock; v148: prediction of unseen clocks; v149: real-aging recovery, calibration, Down syndrome).
  - `score_smk.py`: smoking CpGs, GrimAge parts.
  - `identity.py`, `identity2.py`.
  - `robust.py`: cell-model variants.
  - `make_covariates.py`.
  - `figure.py`.
  - `clockbench.py`: the tool.
  - `revision_checks.py` (review round LC14, post hoc, from shipped outputs only): step-wise counts, the no-cell replication table, smoking alignment by unit, the v148 size sweep with bootstrap CIs (it also reproduces `v148_cuts.txt`), v148 for the 13 benchmark clocks, and chip balance.
  - `pheno.py`: v145 phenotype definitions.
  - `geo_chips.py` (review round 2): builds `chips_from_geo.csv` from public GEO sample records (chip IDs for 27 of 41 sets).
- **`files/prereg/`**: v140–v149 with sha256 files. Code hashes and the v142 bug fix are appended after the protocol hash.
- **`files/results/`**
  - Per-contrast tables, pooled and replication tables, and logs `v140.txt`–`v143.txt`.
  - Identity tables and `robust_h1.csv`.
  - `revision_checks.txt`, `revision_chip_fe.csv`, `v144_rescored.txt`, `chips_from_geo.csv`, `v148_scores.csv`, `v145_inputs/v145_phenotypes.csv` (review round LC14).
  - `covariates.csv.gz`: per sample age, sex, 12 cells, smoking score, the 13 clocks, and corrected-benchmark flags (v143 rule; column name `v142_kept` kept for compatibility).
- **`files/review/`**: the internal red-team report.
- **`files/HANDOFF.md`**: how to rerun and extend.

**Licence note.** ComputAgeBench data and the computage package are CC BY-SA 4.0. `covariates.csv.gz` and the per-sample values in `files/results/` are derived from those data and are shared under CC BY-SA 4.0. The rest of this folder follows `LICENSE`. The SeSAMe median file the tool needs is read from an installed computage package, not redistributed.

**Example (exploratory, not registered): DunedinPACE**, which is not in the benchmark. We scored it with biolearn 0.9.1 (`score_pace.py`) and passed the predictions to the tool. The output is in `files/results/pace_clockbench.txt`.
- The benchmark statistic cannot score a pace clock: raw clock − age is meaningless in pace units, and it gives 1 call.
- On the corrected benchmark it would lead, with 14 of 40 calls.
- It replicates in HIV (+0.09 [0.04, 0.15]), RA and IBD.
- Its smoking alignment is ρ 0.55.

**Re-test a clock:**

```
python clockbench.py --weights my_clock.csv --bench <dir with ComputAgeBench parquet files>
```

or `--predictions my_preds.csv` (SampleID,value), or `--builtin GrimAgeV2` as a self-test. It prints:
- the benchmark score, adjusted score, corrected score and corrected score with smoking held;
- the clock's smoking alignment;
- the replication table over independent cohorts.

## References

1. Kriukov D, et al. ComputAgeBench: Epigenetic aging clocks benchmark. KDD 2025. doi:10.1145/3711896.3737382 (preprint doi:10.1101/2024.06.06.597715).
2. Lu AT, et al. DNA methylation GrimAge strongly predicts lifespan and healthspan. Aging 2019. doi:10.18632/aging.101684
3. Lu AT, et al. DNA methylation GrimAge version 2. Aging 2022. doi:10.18632/aging.204434
4. Horvath S, Levine AJ. HIV-1 infection accelerates age according to the epigenetic clock. J Infect Dis 2015. doi:10.1093/infdis/jiv277
5. Horvath S, Ritz BR. Increased epigenetic age and granulocyte counts in the blood of Parkinson's disease patients. Aging 2015. doi:10.18632/aging.100859
6. Levine ME, et al. An epigenetic biomarker of aging for lifespan and healthspan. Aging 2018. doi:10.18632/aging.101414
7. Horvath S. DNA methylation age of human tissues and cell types. Genome Biol 2013. doi:10.1186/gb-2013-14-10-r115
8. Hannum G, et al. Genome-wide methylation profiles reveal quantitative views of human aging rates. Mol Cell 2013. doi:10.1016/j.molcel.2012.10.016
9. Ventham NT, et al. Integrative epigenome-wide analysis demonstrates that DNA methylation may mediate genetic risk in inflammatory bowel disease. Nat Commun 2016. doi:10.1038/ncomms13507
10. Salas LA, et al. Enhanced cell deconvolution of peripheral blood using DNA methylation for high-resolution immune profiling. Nat Commun 2022. doi:10.1038/s41467-021-27864-7
11. Gross AM, et al. Methylome-wide analysis of chronic HIV infection reveals five-year increase in biological age. Mol Cell 2016. doi:10.1016/j.molcel.2016.03.019
12. Esteban-Cantos A, et al. Epigenetic age acceleration changes 2 years after antiretroviral therapy initiation in adults with HIV. Lancet HIV 2021. doi:10.1016/S2352-3018(21)00006-0
13. Liu Y, et al. Epigenome-wide association data implicate DNA methylation as an intermediary of genetic risk in rheumatoid arthritis. Nat Biotechnol 2013. doi:10.1038/nbt.2487
14. Reynolds LM, et al. Age-related variations in the methylome associated with gene expression in human monocytes and T cells. Nat Commun 2014. doi:10.1038/ncomms6366
15. Ying K, et al. Causality-enriched epigenetic age uncouples damage and adaptation. Nat Aging 2024. doi:10.1038/s43587-023-00557-0
16. Heiss JA, Just AC. Identifying mislabeled and contaminated DNA methylation microarray data: an extended quality control toolset with examples from GEO. Clin Epigenetics 2018. doi:10.1186/s13148-018-0504-1
17. Higgins-Chen AT, et al. Schizophrenia and epigenetic aging biomarkers: increased mortality, reduced cancer risk, and unique clozapine effects. Biol Psychiatry 2020. doi:10.1016/j.biopsych.2020.01.025
18. Tomusiak A, et al. Development of an epigenetic clock resistant to changes in immune cell composition. Commun Biol 2024. doi:10.1038/s42003-024-06609-4
19. Ligthart S, et al. DNA methylation signatures of chronic low-grade inflammation are associated with complex diseases. Genome Biol 2016. doi:10.1186/s13059-016-1119-5
20. Jonkman TH, et al. Functional genomics analysis identifies T and NK cell activation as a driver of epigenetic clock progression. Genome Biol 2022. doi:10.1186/s13059-021-02585-8
21. Chen BH, et al. DNA methylation-based measures of biological age: meta-analysis predicting time to death. Aging 2016. doi:10.18632/aging.101020
22. Horvath S, et al. Accelerated epigenetic aging in Down syndrome. Aging Cell 2015. doi:10.1111/acel.12325
23. Waldron L, et al. The Doppelgänger effect: hidden duplicates in databases of transcriptome profiles. J Natl Cancer Inst 2016. doi:10.1093/jnci/djw146
24. Wang LR, Wong L, Goh WWB. Doppelgänger spotting in biomedical gene expression data. iScience 2022. doi:10.1016/j.isci.2022.104788
25. Higgins-Chen AT, et al. A computational solution for bolstering reliability of epigenetic clocks. Nat Aging 2022. doi:10.1038/s43587-022-00248-2
26. Moqri M, et al. Biomarkers of aging for the identification and evaluation of longevity interventions. Cell 2023. doi:10.1016/j.cell.2023.08.003
