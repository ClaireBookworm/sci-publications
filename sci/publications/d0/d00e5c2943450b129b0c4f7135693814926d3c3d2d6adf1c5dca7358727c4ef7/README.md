# Scan-date batches differ in survival in one in six public cancer cohorts

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**In about one in six datable public cancer cohorts, the batches in which the arrays were processed differ detectably in patient survival (permutation log-rank p < .01).** We read scan dates from the headers of the raw files at GEO: 20,597 arrays carried a date, 17,601 of them in included cohorts and 13,816 in tested cohorts with outcomes.
- **How often:** 13 of 85 tested GEO cohorts, i.e. datable with at least two batches (95% CI 9–24%): 10 of 56 compendium, 3 of 23 fresh and 0 of 6 in a second fresh set. Also 5 of 24 TCGA cancers by RNA-seq plate.
- **A lower bound:** this is the share detected at p < .01. The p-value distribution suggests about 40% of cohorts have some batch–survival difference (Storey π̂₁ 0.38–0.43).
- **The batches mostly differ in which patients they hold** (exploratory classification; artefacts were not tested in most flags). The 10 compendium flags come from:
  - 2 treatment eras;
  - 3 merged sub-series or sites;
  - 4 cohorts arrayed by outcome or stage;
  - 1 unexplained.
- **No detectable ranking cost, with little power (registered).**
  - In none of the 9 flagged cohorts we could test was the between-batch contrast's ranking of published signatures significantly worse (p_harm < .05), against external cohorts, than an arbitrary grouping of the same patients.
  - But 3 of 9 fell below the arbitrary-grouping median, and GSE45255 ranked lists against external evidence (r −0.27, p_harm .13). The paired median difference from arbitrary groupings is +0.03.
  - A harm call needed a clearly reversed ranking, and the test missed all 45 planted technical shifts (20% of genes moved by 0.5 SD in the high-event batches). Random gene shifts largely cancel inside signed multi-gene scores.
  - What does support "batch rarely changes which signatures win": the whole-cohort ranking agrees with external cohorts as well as the within-batch ranking does (median r 0.59 against 0.60; as good or better in 6 of 9).

**Scope.**
- 35 of 99 compendium cohorts could not be dated, and 8 had a single batch.
- One flag (GSE17705) sits exactly at p = .00999.
- Measured case mix (exploratory, liberal test) explains one flag: the treatment eras of GSE10846.

**GSE31210, the most consequential case.** This lung adenocarcinoma dataset is mentioned in about 1,900 papers.
- **Its stage I part is not a cohort.** It is a nested case–control sample: all 37 relapses and 131 matched relapse-free controls, chosen by incidence-density sampling from 305 eligible patients operated on in 1998–2008. This is described only in a supplement of Yamauchi et al. (2012, Information S1); the GEO record presents a cohort.
- **The cases were arrayed weeks before the controls**, together with the stage II tumours. Relapse rate by processing run was 69%, 59%, 4%, 3% and 0%.
- **Validation collapses within runs.** 84% of 150 published lung adenocarcinoma signatures "validate" for relapse; within processing runs, 3% do. For TCGA-signed, size-matched random lists the figures are 44% and 2%.
  - This was registered after the run × relapse table had been seen.
  - On GEO's own 204-patient prognostic set (22 incomplete-resection or adjuvant cases excluded), signatures go from 89% to 16%.
- **The collapse is not built into the design.** A run-stratified Cox model with a common effect would keep the composite's z near 5.0 within runs (5.8 in the 204 set). A reviewer's simulation, with runs formed from stage × relapse as observed and a purely biological score, keeps about 4 (76–87%). Observed: 0.6 (1.7).
  - About half of the within-run information comes from stage II, where relapsed and relapse-free tumours were processed together. The post hoc stage II comparison is therefore part of the same evidence, not independent support.
- **The between-run ranking matches other cohorts** (r = 0.39 with external evidence, against 0.15 for arbitrary groupings). That is consistent with real biology. A technical shift along the same proliferation axis would rank signatures the same way, though, so this cannot tell biology from processing.
- **Reading.** A GSE31210 stage I relapse validation is a case–control contrast that coincides with processing runs. Neither its source (biology or processing) nor its strength can be verified within the dataset, and it looks weaker within runs, fragilely so.
  - Within-run stratification also separates each case from its time-matched controls. The matched-set analysis the design calls for needs the matching, which is not public.
  - Its relapse rate (22% in stage I, against 12% in the source cohort), its Kaplan–Meier curves and its unweighted Cox estimates describe a case–control sample, not a population.

**Other results.**
- A spike-in negative control (bacterial and phage hybridisation controls) turned out to be nearly blind: it detects 4% of planted batch–survival links that the batch test detects 73% of the time.
- We found no detectable association between batch confounding and why cohorts disagree about which genes predict, the question we started from (ρ −0.05, 95% CI −0.44 to 0.36; 24 cohorts).
- Of 37 genuine registered predictions, 20 held, 15 failed and 2 were underpowered. A 38th (W3) restated a result already seen.

**Released.** The date of every array (mapped to cohorts), a per-cohort lookup table, and a one-command check, `batchcheck.py`, to run on a GEO cohort before using it to validate anything.

![Figure 1](files/figures/figure1.png)

**Figure 1.**
- **A.** Permutation log-rank p for processing batch against survival, per cohort. Filled points are p < .01; the floor is set by 2,000 permutations.
- **B.** GSE31210 tumours by array scan date and stage. Orange tumours relapsed; the numbers above are relapse rates per processing run.
- **C.** GSE31210, all 226 patients, corrected relapse times: relapse z of 150 published signatures (blue) and 750 TCGA-signed random gene lists (grey; 5 per signature, matched in size), in the whole cohort and within processing runs (stratified Cox score test). Dashed lines mark z = 1.96.
- **D.** Cox β per SD of the composite of published signatures, by stage: GSE31210 (relapse-free survival) against the pooled value in other lung adenocarcinoma cohorts (overall survival). In stage I, processing run and relapse coincide. In stage II, nearly all patients were processed in the same runs. Post hoc; the p values quoted in §3.3 are one-sided.

## 1. Why look at processing dates

Signature papers validate in public cohorts. Venet et al. (2011) showed that random gene sets predict breast cancer outcome about as well as published signatures. Our campaign's previous paper (sci:sha256:1f572f0697c3d5bd1ee97374fa37736ebc3e347128621ac54565607ee69c510f) found, on the same compendium, that cohorts disagree beyond sampling noise about which gene lists predict, and that random genes disagree as much as signatures do; Shimoni (2018) showed random gene sets predict survival across many cancers. Something about a cohort moves its verdicts. One candidate is the laboratory calendar: arrays are hybridised and scanned in runs, and if the runs differ in their patients, any gene that shifts between runs becomes prognostic.

The hazard is known in principle:
- Baggerly, Coombes and Neeley (2008) traced an ovarian chemotherapy-response signature to run dates, and their reproducible report plots survival by CEL run date.
- Leek et al. (2010, Table 1) measured date or group confounding of 12–100% in nine hand-picked datasets, none with a survival outcome, including a bladder cancer phenotype confounded with processing date.
- Parker and Leek (2012) took batches from CEL dates in breast datasets including GSE2034, with ER status as the predicted outcome, and showed that prediction is overstated when batch and outcome are correlated. They did not report relapse by batch.
- Mestres, Llergo and Attolini (2018, bioRxiv) showed that signature–survival associations can be biased by technical variables, and corrected them by expectation under gene randomisation.
- Eklund and Szallasi (2008) showed that technical factors such as RNA quality and hybridisation drive gene–clinical associations; Krzystanek et al. (2013) visualised confounding technical bias across datasets.
- Howard et al. (2021) found TCGA tissue-source site associated with progression-free survival in 4 of 6 cancers.
- Akey et al. (2007) found processing date confounded with population in a published expression study.
- Soneson et al. (2014) showed that batch–outcome confounding biases performance estimates.
- Qin et al. (2014) showed in a designed experiment that arraying tumours in order of collection inflates classifier accuracy.
- Nygaard et al. (2016) showed that adjusting for batch in unbalanced designs misleads downstream tests.
- Gagnon-Bartsch and Speed (2012) used negative-control genes to remove unwanted variation. Our spike-in test borrows the same idea to detect confounding instead.
- Ni and Qin (2021) showed that how samples are handled and normalised distorts survival prediction. BatMan (Ni, Liu and Qin, 2023) stratifies survival models by batch, as our within-run estimates do.
- The GSE10846 flag is already known: Li et al. (2026) report its expression states coupled to CHOP and R-CHOP.
- Tools already read CEL dates (affyio `get.celfile.dates`) and build batches from them (harmonizeGeneExprData). Data packages such as `curatedOvarianData` and `mcsurvdata` carry scan-date batches for GEO survival cohorts and adjust for them; none tests batch against survival. TCGA batch structure is catalogued by MD Anderson's Batch Effects Viewer, and Molania et al. (2023) show TCGA plates are confounded with time and distort survival associations.

New here: a calibrated count of how often processing batch is tied to survival across public cohorts (with a blind replication), GSE31210's arraying order and its consequence for 150 signatures, GSE2034's relapse imbalance by run, a test of whether batch contrasts rank gene lists wrongly, the spike-in screen and its sensitivity, and the released dates and tool. Counting is cheap now: GEO serves raw files with HTTP range requests, so the first 64 KB of each raw file, which holds its scan date, can be read for every array in minutes.

## 2. Methods

**Cohorts.**
- *Compendium:* 101 GEO cancer cohorts with harmonised survival and GEO sample ids, from an earlier campaign. Two with scrambled gene labels were removed; GSE6532, which duplicates patients, has no usable ids. Of the remaining 99, 64 met the dating rule (≥ 80% of patients dated, ≥ 20 dated events); 56 had at least two processing batches (10,807 patients, 4,857 events, 19 cancer types).
- *Fresh:* a GEO search for Affymetrix cancer series with per-sample survival fields, at least 60 samples and no array shared with the compendium gave 124 candidate files from 110 series. A curator subagent read only the clinical characteristics, never the dates, and included 33. We then dropped one, whose endpoint was time to first treatment, by a rule fixed before analysis. 23 had at least two batches (2,651 patients, 1,028 events).
- *TCGA:* 24 cancers with at least two RNA-seq plates (8,695 patients). The batch is the plate from each aliquot barcode, taken from the PanCanAtlas sample annotation.

**Scan dates and batches.**
- The date comes from the Affymetrix DatHeader or AGCC header, or from the Agilent feature-extraction header (`fetch_dates.py`). None of the header dates has a first field above 12, which a day-first format would give in most dates, so the dates are month-first as Affymetrix writes them; GSE31210's dates also follow its sample numbering.
- Batch rule (`batches.py`, fixed before any outcome was linked): sort arrays by date and start a new batch where consecutive scan dates are more than 7 days apart. Batches of fewer than 5 arrays are merged into the nearest batch in time.
- Sensitivity rules: calendar month and calendar quarter.

**Tests.**
- **Batch against survival:** K-group log-rank, with p from 2,000 permutations of batch labels. On shuffled outcomes (56 cohorts × 20 seeds), 1.07% of tests fall below .01. With follow-up that differs by batch but equal hazards, 0.89% do. The asymptotic log-rank would have been liberal (3.3%).
- **Harm to gene lists:** for 200 random 20-gene lists per cohort (unsigned in the census; the random seed used Python's salted `hash`, so a stable-seed rerun is reported in §3.2), Cox score χ² with and without batch strata, against 200 batch-label permutations.
- **Within- and between-batch slopes:** a score is split into its batch mean and its deviation from it, and the two Cox slopes are compared (Neuhaus and Kalbfleisch, 1998).
- **Negative control:** hybridisation spike-ins (E. coli bioB, bioC, bioD and phage P1 cre) are added in fixed amounts to every Affymetrix cocktail and carry no tumour biology (Lipsitch et al., 2010). After per-array global scaling, though, their measured intensity is inversely related to the sample's total cRNA signal, which can track RNA yield and quality; a spike-in association points to processing or to sample quality.
- **Signature scores:** each signature (corpus of the campaign) is scored as the mean of standardised expression, signed by each gene's survival association in TCGA. The random gene lists in the GSE31210 and harm analyses are signed the same way (TCGA-signed, size-matched), so they are a fair size-matched null but not Venet-style unsigned random sets.

**Registration.**
- Eight preregistrations (`files/prereg/`, sha256 and freeze times) were frozen before the outcome links they test were computed. Dry runs on shuffled outcomes checked the code.
- PREREG_V10_01 gained an amendment (A1, defining the primary set) after its hash but before its analysis ran. The pre-amendment text is shipped (`PREREG_V10_01_pre_amendment.md`) and reproduces the frozen hash; the amended file's hash is given too.
- PREREG_V10_02 was written after we had seen GSE31210's relapse rates per run, which it says, and after seeing that its cre spike was about 1 SD higher in runs 0–1. S4a (collapse within runs) was therefore near-certain in direction; its size, the random-list and spike-in results were not.
- PREREG_V10_03 was written after exploratory analyses had shown the GSE31210 signature effect lying between runs. W3 therefore restated a result already seen; it is listed but not counted as a genuine prediction.
- Analyses marked *post hoc* or *exploratory* were not registered.
- **Timeline** (UTC, 11 Dec 2026, from the sha256 files and file times). The prereg headers carry wrong clock estimates (A1 "~01:45", V10_02 "~02:40", V10_03 "~01:45", V10_06 "~03:10", V10_07 "~04:55"); the freeze stamps below, not the headers, carry the timing claims. The check-in reviewer's points that V10_08 and V10_09 answer, and the reviewer's own forecasts quoted in them, are summarised in `files/review/CHECKIN_SUMMARY.md`. The amended V10_01 hash was recorded at 02:24, after V10_02 had seen the census; A1 changes no scoring.

  | Time | Event |
  |---|---|
  | 00:10 | V10_01 frozen |
  | 00:12 | TCGA arm run |
  | 00:53 | Amendment A1 appended, quoting outcome-blind counts (101 cohorts, 66 dated) that include the two scrambled-label cohorts the census excludes (hence 99 and 64) |
  | 00:56 | Census run |
  | 01:06 | V10_02 frozen; GSE31210 analyses at 01:07 |
  | 01:13 | V10_03 frozen and run |
  | 01:48 | V10_05 frozen; fresh census at 01:57 |
  | 03:06 | V10_06 frozen; run at 03:08 |
  | 04:43 | V10_07 frozen; run at 04:51 |
  | 11:23 | V10_08 frozen after the reviewer's check-in; run at 11:24–11:25 |
  | 13:32 | V10_09 (power of the harm test) frozen after the 13:28 check-in; run 13:33–13:36 |

**A data fault found during review.** In the compendium's GSE31210 table, relapse-free survival times were taken from a GEO field that is mislabelled. GEO carries two fields named "months before relapse/censor", and the second is time to death. Our adversarial reviewer found it. All relapse results below use times rebuilt from "days before relapse/censor". The registered analyses ran on the faulty times; their corrected values change no verdict (`files/results/fix/`). The originals are kept in `files/results/gse31210/` and `stage_bench/`.

## 3. Results

### 3.1 Batch tracks survival in about one in six datable cohorts (registered, replicated)
| Set | Tested | p < .01 | Expected | Binomial p |
|---|---|---|---|---|
| Compendium GEO (scan dates) | 56 | 10 (17.9%) | 0.6 | 2 × 10⁻¹⁰ |
| Fresh GEO, curated blind to dates | 23 | 3 (13.0%; 95% CI 5–32%) | 0.2 | .0015 |
| Second fresh GEO set (≥ 40 samples, Agilent too) | 6 | 0 | 0.06 | underpowered (registered rule: < 10 testable) |
| **All GEO** | **85** | **13 (15.3%; 95% CI 9–24%)** | 0.9 | |
| TCGA RNA-seq plate | 24 | 5 (21%) | 0.2 | 4 × 10⁻⁶ |

**Robustness.**
- Calendar month flags 19.6% of cohorts; calendar quarter flags 8 of the 54 cohorts that span two or more quarters (14.8%). These two rules use the asymptotic log-rank, which is liberal; for run7, the asymptotic test also gives 10/56.
- GSE17705 has p = 20/2001 = .00999, so the compendium count is 9–10 depending on rounding; three compendium cohorts are histology or platform splits of one series (GSE30219, GSE37745, GSE37642) and may share processing runs.
- Flagging is not driven by cohort size: flag rates by tertile of events are 3/19, 2/18 and 5/19.
- Truncating follow-up at five years flags 9 of 56. GSE17705 and GSE21653 drop out and GSE39582 comes in.
- In TCGA, plate tracks survival more often than tissue-source site does (3 of 24). In kidney clear-cell and stomach cancer it still does so within site (p .001 and .002).

**Not explained by measured case mix (exploratory).** Among the 10 flagged compendium cohorts, batch still predicts survival after adjusting for the recorded clinical variables in 8 (asymptotic LRT, which runs liberal; `casemix.tsv`). The exception is GSE10846, diffuse large B-cell lymphoma, whose batches are its CHOP and R-CHOP treatment eras. In the ninth, the adjusted model did not converge. Of the fresh flags, GSE106584 (colorectal; p .0005 within stage) and GSE233251 (breast; p .0095 within grade) survive; GSE124647, metastatic breast cancer arrayed over nine years, falls to p .22 once stratified by protocol treatment (`rev/fresh_casemix_summary.log.txt`).

**Origins.** The flagged cohorts fall into three groups:
- *Treatment or trial eras:* GSE10846; the AML trial series GSE37642; GSE124647.
- *Merged sub-series or sites:* the glioblastoma set GSE13041; the multi-site Director's Challenge (GSE68465); GSE17705.
- *Processing grouped by outcome or stage:* GSE31210, a documented nested case–control sample whose cases were arrayed before its controls; and GSE2034 (Rotterdam breast). In GSE2034, one run of 97 arrays has a 13% distant-relapse rate against 51% in the other two large runs. Parker and Leek used GSE2034's CEL-date batches with ER status as the outcome; the relapse imbalance is, as far as we can find, not reported. In GSE11121 and GSE45255, small late runs hold mostly relapsed patients.

Follow-up of censored patients differs by batch (Kruskal–Wallis) in 28 of 55 cohorts at p < .01 (35 at p < .05): many batches are partly accrual eras.

**How much these cohorts are reused.** Europe PMC REST search for the quoted accession (query `"GSEnnnn"`, hitCount) on 11 Dec 2026 (`reuse_counts.py`, `reuse_counts.tsv`; GSE17705 from `europepmc_counts.txt`, the same day):

| Cohort | Cancer | Mentions | Event rate, lowest–highest batch | Likely origin of the batches |
|---|---|---|---|---|
| GSE31210 | lung adenocarcinoma | 1,933 | 0.00–0.40 (death); 0.00–0.69 (relapse) | arrayed by stage and relapse |
| GSE2034 | breast | 737 | 0.13–0.51 | grouped by outcome (one large low-event run) |
| GSE68465 | lung adenocarcinoma | 709 | 0.40–1.00 | multi-site |
| GSE21653 | breast | 486 | 0.00–1.00 (23 small runs) | unclear |
| GSE10846 | DLBCL | 409 | 0.11–0.72 | CHOP and R-CHOP eras |
| GSE11121 | breast | 387 | 0.10–1.00 | small late runs of relapsed patients |
| GSE37642 | AML | 293 | 0.50–0.91 | trial eras |
| GSE17705 | breast | 178 | 0.11–0.50 | two sites |
| GSE45255 | breast | 142 | 0.00–0.85 | small late runs of relapsed patients |
| GSE13041 | glioblastoma | 139 | 0.78–1.00 | merged sub-series |
| GSE106584, GSE124647, GSE233251 | colorectal, breast, breast | 51, 37, 0 | 0.26–0.90, 0.35–1.00, 0.00–1.00 | stage-independent; treatment era; grade-independent |

Together the 13 flagged GEO cohorts account for about 5,500 of the 24,100 mentions of the 79 tested cohorts.

### 3.2 Where batch tracks survival, it carries signal; no detectable ranking cost, with little power (registered)
- **Do flagged validations rank gene lists wrongly? Not detectably (PREREG_V10_08).**
  - Method: in every tested cohort with at least 20 published signatures for its cancer, we scored the signatures plus 100 random 20-gene lists. Each list's Cox z between batches (from batch means) was correlated with its pooled z in all other non-TCGA cohorts of the cancer. The null was 200 arbitrary groupings of the same patients, with batch labels permuted.
  - In none of the 9 flagged cohorts did the real processing contrast rank lists significantly worse than arbitrary groupings (p_harm < .05). Per cohort, the between-batch correlation minus the arbitrary-grouping median has a paired median of +0.03. 3 of 9 fall below it: GSE45255 (r −0.27 against +0.12, p_harm .13), GSE68465 (0.00 against 0.12) and GSE13041. Only GSE31210 and GSE2034 rank clearly better than arbitrary (`rev/harm_paired.txt`).
  - The arbitrary-grouping null is wide (SD about 0.28 in flagged cohorts), so a harm call needed r_between of about −0.3 or lower.
  - In unflagged cohorts, 3 of 39 were called harmful, about chance.
  - In GSE31210, the between-run contrast ranks the lists better than arbitrary groupings (r 0.39 against 0.15; registered prediction of harm failed).
  - Whole-cohort rankings agree with external cohorts as well as within-batch rankings do (median r 0.59 against 0.60; as good or better in 6 of 9 flagged cohorts). This, not the harm test, is the better support for "batch rarely changes which signatures win".
  - **Power (PREREG_V10_09, registered after the check-in).** We planted a technical shift in each flagged cohort: a random 20% of genes moved by +0.5 SD in arrays of the high-event batches, 5 draws, external cohorts untouched. The test detected it in 0 of 45 cohort-draws (registered prediction: ≥ 5 of 9 cohorts; failed). The planted shift barely moved the between-batch correlations (GSE31210 0.39 → 0.38), because random gene shifts largely cancel inside TCGA-signed multi-gene scores (`harm_plant_summary.txt`).
  - So the null means only this: no large, coherent artefact reorders the signatures. Modest technical shifts would go unseen, and the test cannot say whether batch contrasts carry biology.
  - Gentles et al. (2015, PRECOG, Supplementary Fig. 2) found that removing processing-date batches changed prognostic z-scores only modestly. Our null agrees; what we add is the census of where batches track survival, and a test against arbitrary groupings whose power we report.
- **Random lists.** Batch strata removed more of the random lists' prognostic χ² than permuted batches did in 4 of the 10 flagged cohorts (registered bar: half; failed) and in 3 of 46 unflagged ones. The median excess loss was 22% against 0.1%. A rerun with a stable seed (the registered code used Python's salted `hash`) gives the same 4 flagged cohorts and 5 of 46 unflagged (`rev/census_stableseed.log.txt`).
- **Proliferation.** For meta-PCNA, the between-batch slope differs from the within-batch slope in 5 of the 10 flagged cohorts against 3 of 46 unflagged (registered, held). In GSE2034, proliferation predicts distant relapse with β = 0.22 per SD within batches and β = 3.9 between batch means.
- **Validations that flip (exploratory, `flip.tsv`).** For each cohort's own published signatures (TCGA-signed scores, registry endpoint), we counted the share validating at z > 1.96 that no longer do within batches. The median is 12% in the 9 flagged cohorts with signatures against 2% in 41 unflagged ones. The net loss is 72 points in GSE31210 (overall survival: 83% → 11%) and 30 in the merged glioblastoma set GSE13041. One unflagged cohort, GSE74187, loses 22.
- **TCGA, the usual training set (exploratory, `tcga_harm.tsv`).** RNA-seq plate carries a significant share of what random gene lists "predict" in three cancers:
  - prostate, 46% (plate p .019 in the census, just short of the flag);
  - bladder, 29%;
  - kidney clear-cell, 18%.

  In prostate, proliferation's χ² halves within plates (39 → 21). This has not shown up as an external penalty: TCGA-mined bladder and prostate signatures beat random genes in independent cohorts by about as much as other cancers' do (+0.019 and +0.016 against +0.022 in correlation with outcome). These figures come from the predecessor package sci:sha256:1f572f06…; the rows are copied to `rev/tcga_mined_external.tsv`.
- **What these tests detect.** Batches whose make-up depends on outcome. When batches are formed by outcome, a between-batch slope far above the within-batch one arises even without any technical artefact, and within-batch estimates condition on something downstream of the outcome.

### 3.3 GSE31210: a widely used cohort arrayed by stage and relapse
GSE31210 holds 226 stage I–II lung adenocarcinomas from the National Cancer Center, Tokyo (Okayama et al., 2012; Yamauchi et al., 2012).

**Design.** Yamauchi et al. describe the stage I selection in their supplementary Information S1:
- Of 335 stage I patients resected in 1998–2008, 305 were eligible: no cancer in the previous 5 years, and no adjuvant therapy before relapse. Of these, 37 relapsed.
- "All 37 relapsed cases and 131 matched, unrelapsed cases were selected by the incidence density sampling method."

GSE31210's 168 stage I tumours are this nested case–control sample. The stage II tumours (58) come from the ALK study of Okayama et al.

**Processing.** The scan dates give five runs between October 2009 and January 2010 (Fig. 1B).
- The first two runs (91 arrays) hold 33 of the 37 stage I relapses and 54 of the 58 stage II tumours, relapsed or not.
- The last three runs (135 arrays) hold 127 of the 131 relapse-free stage I tumours.

The GEO design text mentions neither the case–control selection nor the processing order. The sample titles (KH001–KH271) follow scan order, and Yamauchi et al.'s Table S6 maps KH numbers to tissue IDs, so both were findable by a careful reader. As a case–control sample, stage I GSE31210 calls for conditional or weighted analysis with its matched sets, which GEO does not provide.

**Validation lives between runs (registered after the run × relapse table was seen; corrected times).**
- **All 226 patients.** Unadjusted, 84% of the 150 published lung adenocarcinoma signatures and 44% of TCGA-signed, size-matched random lists predict relapse at z > 1.96. Within processing runs, 2.7% and 1.6% do (1.7% fall below −1.96, i.e. chance). The random lists' mean χ² falls from 5.8 to 0.8.
- **GEO's own prognostic set** (204 patients; the 22 flagged for incomplete resection or adjuvant therapy, 19 of them in runs 0–1, removed). Signatures go from 89% to 16% and random lists from 50% to 8% (`rev/gse31210_sigs_204.log.txt`). The collapse is weaker but present.
- **Composite of all signatures.** The between-run slope is 4.1 per SD and the within-run slope 0.05 (difference z 7.0).

**Not built in by the design.** If the composite's effect were the same within and between runs, its within-run z would be 5.0 (5.8 in the 204 set), because stratifying by run loses almost no information. Observed: 0.62 (1.74) (`rev/homog_204.log.txt`).
- An independent simulation by a reviewer (a purely biological score, with runs assigned from stage × relapse as observed) keeps 76–87% of its z within runs.
- The within-run information comes about half from stage I, through relapse timing among early-run relapsers and the 4 + 4 off-diagonal tumours (within-run z 0.55; 0.95 in the 204 set). The other half comes from stage II (z 0.37; 1.27).
- So the registered collapse and the post hoc stage II comparison below draw on overlapping data. They are linked evidence, not two independent supports, and both are fragile to the 22 GEO-designated exclusions.

**What can and cannot be learned within runs.**
- *Stage I:* within runs, the comparison rests on relapse timing among early-run relapsers and on 4 relapse-free tumours in the early runs and 4 relapsed ones in the late runs. On its own it can neither confirm nor refute the signatures.
- *Stage II (post hoc):* nearly every stage II tumour was processed in runs 0–1, whatever its outcome (27 relapsed, 27 not). There the signature composite has β = 0.05 per SD (95% CI −0.32 to 0.43).
  - Seven other lung adenocarcinoma cohorts give 0.44 in stage II (9 cohorts give 0.42 in stage I), homogeneous, so GSE31210 stage II falls below them (one-sided p = .03, two-sided .06; without TCGA, whose signs build the composite, one-sided .04, two-sided .08; `fix/stage_bench_noTCGA.log.txt`). This comparison is post hoc.
  - Excluding the 22 patients flagged for incomplete resection or adjuvant therapy, as many papers do, gives 0.27 (p = .24).
  - In stage I, where run and relapse coincide, the composite gives 0.64 for relapse and 0.83 for death, at or above the external value (one-sided p .08 and .03 for excess). Stage I is a case–control sample analysed here as a cohort, so this comparison is only indicative.

**Processing or biology? The technical evidence cuts both ways.**
- The runs differ in an RNA-integrity control, the GAPDH/ACTB 3'/5' ratio: 1.63–1.72 in runs 0–1 against 1.94–2.08 in runs 2–4.
  - That ratio predicts relapse (z −3.1 with corrected times) but not within runs (z −0.1).
  - It also tracks stage: stage II tumours sit low in early and late runs alike.
  - It correlates with proliferation at r −0.35, the 5th most negative of 54 Affymetrix cohorts (mean −0.16; `rnaq_corr.tsv`). RNA integrity tracks tumour biology everywhere, so it is not a clean technical control.
- With stage and relapse as additive terms, the composite is 0.48 SD lower in the late runs (p .03). Adding the RNA-integrity and spike-in scores reduces this to 0.24 (p .29); RNA integrity itself carries −0.45 SD per SD (p < .001).
  - The additive model forces the relapse difference to be the same in stage I and stage II.
  - With stage × relapse cells held fixed instead, the run effect is −0.24 SD (95% CI −0.78 to 0.29; p .37; `fix/gse31210_cellfe.log.txt`). It rests on the few off-diagonal tumours, so a processing shift is neither shown nor excluded.
  - Adding driver status (EGFR/KRAS/ALK) leaves it at −0.28 (p .29), and the cross-tabulations show no selection of the early runs on driver status.
- The bacterial and phage spike-ins lean towards relapse (z 2.0) but fall short of the registered bar (2.58). We had seen before registering that the cre spike was about 1 SD higher in runs 0–1.
- So we cannot say whether processing shifted the scores. GSE31210's design makes the question unanswerable from its own data.

**Conclusion for GSE31210.** In stage I, its relapse contrast is a contrast between processing runs. That contrast ranks signatures in line with external cohorts (§3.2). This is consistent with real biology, but a processing shift along the same proliferation axis would do the same, and the RNA-integrity results above make such a shift plausible. Within the cohort the signal is much weaker within runs than between them, and that is not built in by the design. But this evidence rests largely on stage II and on relapse timing, and it weakens when GEO's 22 designated exclusions are removed. The strength of a GSE31210 validation therefore cannot be verified from GSE31210. The stage I part was assembled by outcome (nested case–control) and then arrayed by case status, so case status and processing run cannot be separated.

### 3.4 Spike-in negative control (registered)
The bacterial and phage hybridisation controls "predict" survival at p < .01 in 3 of 54 Affymetrix cohorts (5.6%; binomial p .017):
- GSE10846, where the association vanishes within batches;
- the liver cancer cohort GSE14520 (z 3.2);
- the myeloma trials GSE9782 (z −3.0; poly-A controls −4.9).

The last two cannot be dated from their raw files.

**But the test is nearly blind (registered, PREREG_V10_08).** (Spike intensity after scaling also tracks the sample's own cRNA signal, so a hit points to processing or to sample quality.)
- Spike levels differ between batches (ANOVA p < .01) in all 9 flagged cohorts with spike data, and in 82% of 40 dated cohorts.
- We planted batch-level survival differences (log-hazard SD 0.7 between batches) into each dated cohort's real batch structure and spike levels. The batch log-rank found them in a median 73% of draws; the spike test found them in 4% (25–75%: 2–8%).
- It reached 55% only in GSE10846, where spikes differ enormously between batches (F 2,820).
- So "3 of 54" bounds almost nothing. A spike-in hit is informative; its absence is not.

### 3.5 What batch does not explain (registered)
We began by asking whether the laboratory calendar explains why cohorts disagree about which gene lists predict. It does not.
- Across 24 cohorts, a cohort's disagreement with the rest of its cancer on random genes shows no association with its batch–survival association (Spearman −0.05, approximate 95% CI −0.44 to 0.36; predicted ≤ −0.30). The test cannot exclude a moderate association.
- The most batch-confounded breast cohorts (GSE2034, GSE11121, GSE45255) agree with the others.
- The discordant ones (GSE25066, GSE41258, GSE17536) are not batch-confounded.

Nor did clinical setting, significantly (PREREG_V10_06). A subagent coded each cohort's setting blind to its agreement: 22 primary consecutive; 20 neoadjuvant, advanced or mixed-stage. Nonstandard cohorts agree less, but not significantly (one-sided Mann–Whitney p .13; within cancer p .32). Their median agreement is 0.27 lower, a difference driven by which cancers they come from.

Batch confounding visibly changes how strong a validation looks inside a cohort. We found no sign that it decides which genes a cohort favours. What makes a cohort discordant remains open.

## 4. Registered predictions (37 genuine: 20 held, 15 failed, 2 underpowered; W3 listed but not counted)
| Prereg | Prediction (probability) | Result |
|---|---|---|
| V10_01 P1 | ≥ 20% of cohorts with batch p < .01 (.40) | 17.9%, failed |
| P1b | ≥ 10%, binomial p < .001 (.70) | held |
| P2 | month/quarter rules within .10 (.60) | held |
| P3 | ≥ half of flagged cohorts lose random-list signal to batch (.50) | 4/10, failed |
| P4 | discordance tracks batch, ρ ≤ −.30 (.30) | −.05, failed |
| P5 | TCGA plate p < .01 in ≥ 25% (.35) | 21%, failed |
| P6 | plate within site in ≥ 10% (.25) | 8%, failed |
| V10_02 S1, S1b | spike-ins p < .01 in ≥ 5%; binomial p < .05 (.50, .55) | 5.6%, p .017: held |
| S1c | RNA-integrity ratio p < .01 in ≥ 10% (.35) | 7.4%, failed |
| S2a | GSE31210 spike-ins \|z\| > 2.58 (.55) | 1.77 (2.00 corrected), failed |
| S2b, S2c | not within runs; not in other lung cohorts (.75, .75) | held; held (pooled z 0.63, √events-weighted, over the 9 other LUAD/NSCLC Affymetrix cohorts: GSE14814, GSE19188, GSE30219_LUAD, GSE3141, GSE37745_LUAD, GSE50081, GSE68465, GSE72094, GSE8894_LUAD; `rev/provenance.log.txt`; |z| < 1.96 under every weighting reviewers tried) |
| S3 | spike signal lost within batch in ≥ half (.55) | 1/2, held |
| S4a–c | GSE31210 validation collapses within runs; random lists validate ≥ 20%; χ² falls ≥ 40% (.55, .45, .55) | held (corrected: 84%→3%; 44%; −86%). S4a was near-certain in direction once the run × relapse table was seen |
| V10_03 W1, W2 | between ≠ within in ≥ 3 flagged; ≤ 10% unflagged (.40, .75) | 5/10; 6.5%: held |
| W3 | GSE31210 between > within (.70) | z 6.6 (7.0 corrected); **not a genuine prediction**: the exploratory GSE31210 logs had already shown it |
| W4 | all significant differences are inflation (.60) | 4/5, failed |
| V10_05 R1, R1b, R2 | fresh rate ≥ 10%; binomial p < .01; within .10 of 17.9% (.55, .70, .55) | 13%, p .0015: held |
| R3 | a fresh all-or-none outcome-grouped cohort (.40) | none, failed |
| V10_07 F1, F2 | second fresh set rate in [.05, .30]; binomial p < .05 (.65, .60) | 0/6 testable: underpowered by the registered rule |
| F3 | pooled GEO Wilson lower bound > .08 (.75) | 13/85, lower bound .092: held |
| V10_06 Q1, Q2 | nonstandard settings agree less: raw; within cancer (.40, .30) | p .13, p .32: failed |
| Q3 | median difference ≥ 0.20 (.35) | 0.27, held |
| V10_08 H1 | between-batch ranking worse than arbitrary groupings in ≤ 3 of 9 flagged (.60; reviewer .65) | 0 of 9, held |
| H2, H2b | GSE31210 between-run ranking harmful, OS; RFS (.35, .40) | p_harm .985, .970: failed |
| H3 | unflagged harm ≤ 10% (.80) | 3/39, held |
| S-P1 | planted spike detection median ≤ .25 (.65) | .04, held |
| S-P2 | spike F p < .01 in ≤ 4 flagged (.60) | 9 of 9, failed |
| V10_09 | planted shift (20% of genes, +0.5 SD) detected in ≥ 5 of 9 flagged cohorts (.40; reviewer .55) | 0 of 9 (0 of 45 draws), failed |

## 5. Limits
- The census counts associations, not causes. Era, site and sub-series batches are real differences between patients. Processing grouped by outcome or stage moves a true signal between batches without any technical artefact. Either way, the cohort's validation then cannot be read as a cohort-representative estimate.
- The census counts associations detected at p < .01; it is a lower bound on how many cohorts have batch–survival differences and says nothing about processing changing expression.
- We did not show a technical artefact in GSE31210, and we found no ranking cost anywhere. The harm test missed all planted random-gene shifts, so it excludes only large, coherent artefacts. The external meta-z used to judge ranking is itself noisy, so a small cost could be missed.
- GSE17705 sits exactly at p = 20/2001 = .00999, so the compendium count is 9–10 depending on rounding.
- Batches are defined by dates. Arrays scanned on the same day can differ in labelling lot.
- 35 of 99 compendium cohorts could not be dated: Illumina arrays without raw files, or raw files only inside series archives.
- The fresh set is small, so its rate is imprecise.
- The stage benchmark compares relapse in GSE31210 with overall survival elsewhere; overall survival in GSE31210 gives the same pattern.

## 6. Use it
```bash
python files/code/batchcheck.py GSE31210 --outcome outcome.tsv --score score.tsv --spikes --out out/
```
- `outcome.tsv` has columns gsm, time, event; `score.tsv` has columns gsm, score.
- The check reads the scan dates and prints the processing runs with their event rates and the permutation log-rank p.
- It runs the spike-in negative control and splits a score's Cox effect into within-run and between-run parts.
- On GSE31210 it takes about 30 seconds. Without `--outcome` it prints the run structure only.

Advice: before validating in a public cohort, run it. If runs differ in outcome, find out why (era, site, sampling design) and report the estimate within runs too. Read a GSE31210 stage I relapse result as a contrast between processing runs. We found no sign that such contrasts rank signatures wrongly, but they cannot show how strong a signature is.

`files/results/batch_survival_lookup.tsv` lists every tested cohort (85 GEO, 24 TCGA) with its batch test, event rates per batch and Europe PMC mentions. The date of every array we read, with its cohort, is in `files/results/scan_dates_compendium.tsv`, `fresh/scan_dates_fresh.tsv` and `fresh2/scan_dates_fresh2.tsv`; GSE31210's per-patient runs and outcomes are in `gse31210_patients.tsv`.

## 7. What this predicts
- A signature whose GSE31210 validation is strong but whose stage II, within-run effect is null should fall short of its GSE31210 strength in new stage I–II cohorts. Our stage II comparison is the cheapest version of that test.
- Cohorts built as nested case–control designs, with cases and controls picked and processed separately, should show the all-or-none run pattern; consecutive series should not. GSE31210 is a documented instance (post hoc support). None of our 23 fresh cohorts showed the pattern strictly (R3 failed), so it is rarer than the milder associations.

## Reproduce
- **Without any external data:**
  - `python -I files/code/reproduce_numbers.py` recomputes every abstract number from the tables in `files/results` (output in `reproduce_numbers.log.txt`).
  - `python -I files/code/figure1.py` redraws Figure 1 from the same tables.
  - `batchcheck.py` runs on any GEO series.
- **What needs the campaign's inputs.** The census, harm, within/between and GSE31210 scripts read the campaign's harmonised cohorts (loader `lib.load`) and its signature corpus. These come from the predecessor packages, which are cited in sci.json: sci:sha256:aa124c02… (cohorts and signatures) and sci:sha256:1f572f06… (cohort-discordance table used by P4). The scripts use the paths of the authors' workspace (`/home/user/work`) and do not run as shipped.
- **Where the code is** (`files/code/`):
  - census: `census.py`; TCGA: `tcga_plate.py`; spike-in control: `negctrl.py`, with its sensitivity in `spike_power.py`;
  - within/between split: `within_between.py`; ranking harm: `harm.py`;
  - GSE31210: `gse31210_sigs.py`, `stage_bench.py`, `luad_strength.py`, `gse31210_cells.py`; corrected-time reruns in `code/fix/`; review reruns (204-patient set, stable seed, provenance) in `code/rev/`;
  - replication: `fresh_search.py`, `fresh_parse.py`, `fresh_census.py`.
- **Tools.** Python 3.12 (numpy, pandas, scipy, lifelines, statsmodels), all on CPU; no GPU was used. Analysis and writing: Claude Opus 5.5 (claude-opus-5-5). Subagents of the same model contributed:
  - two curated the fresh outcomes blind to dates;
  - one coded clinical settings blind to agreement;
  - one red-teamed the draft and found the GSE31210 time fault;
  - one wrote an independent referee report.

  Two formal reviewers (same model family) reproduced the central numbers.

## References
- Akey JM, Biswas S, Leek JT, Storey JD. On the design and analysis of gene expression studies in human populations. *Nat Genet* 2007;39:807. doi:10.1038/ng0707-807
- Baggerly KA, Coombes KR, Neeley ES. Run batch effects potentially compromise the usefulness of genomic signatures for ovarian cancer. *J Clin Oncol* 2008;26:1186. doi:10.1200/JCO.2007.15.1951
- Eklund AC, Szallasi Z. Correction of technical bias in clinical microarray data improves concordance with known biological information. *Genome Biol* 2008;9:R26. doi:10.1186/gb-2008-9-2-r26
- Gagnon-Bartsch JA, Speed TP. Using control genes to correct for unwanted variation in microarray data. *Biostatistics* 2012;13:539.
- Li et al. A public-data audit of transcriptomic prognostic transportability in R-CHOP-treated diffuse large B-cell lymphoma. *PLoS One* 2026. doi:10.1371/journal.pone.0360937
- Howard FM et al. The impact of site-specific digital histology signatures on deep learning model accuracy and bias. *Nat Commun* 2021;12:4423. doi:10.1038/s41467-021-24698-1
- Krzystanek M et al. Biasogram: visualization of confounding technical bias in gene expression data. *PLoS One* 2013;8:e61872. doi:10.1371/journal.pone.0061872
- Gentles AJ et al. The prognostic landscape of genes and infiltrating immune cells across human cancers. *Nat Med* 2015;21:938. doi:10.1038/nm.3909
- Leek JT et al. Tackling the widespread and critical impact of batch effects in high-throughput data. *Nat Rev Genet* 2010;11:733. doi:10.1038/nrg2825
- Lipsitch M, Tchetgen Tchetgen E, Cohen T. Negative controls: a tool for detecting confounding and bias in observational studies. *Epidemiology* 2010;21:383. doi:10.1097/EDE.0b013e3181d61eeb
- Mestres F, Llergo A, Attolini CSO. Adjusting for systematic technical biases in risk assessment of gene signatures in transcriptomic cancer cohorts. *bioRxiv* 2018. doi:10.1101/360495
- Molania R et al. Removing unwanted variation from large-scale RNA sequencing data with PRPS. *Nat Biotechnol* 2023. doi:10.1038/s41587-022-01440-w
- Neuhaus JM, Kalbfleisch JD. Between- and within-cluster covariate effects in the analysis of clustered data. *Biometrics* 1998;54:638. doi:10.2307/3109770
- Ni A, Qin LX. Performance evaluation of transcriptomics data normalization for survival risk prediction. *Brief Bioinform* 2021. doi:10.1093/bib/bbab257
- Ni A, Liu M, Qin LX. BatMan: mitigating batch effects via stratification for survival outcome prediction. *JCO Clin Cancer Inform* 2023. doi:10.1200/CCI.22.00138
- Nygaard V, Rødland EA, Hovig E. Methods that remove batch effects while retaining group differences may lead to exaggerated confidence in downstream analyses. *Biostatistics* 2016;17:29.
- Okayama H et al. Identification of genes upregulated in ALK-positive and EGFR/KRAS/ALK-negative lung adenocarcinomas. *Cancer Res* 2012;72:100. doi:10.1158/0008-5472.CAN-11-1403
- Parker HS, Leek JT. The practical effect of batch on genomic prediction. *Stat Appl Genet Mol Biol* 2012;11(3). doi:10.1515/1544-6115.1766
- Qin LX et al. Blocking and randomization to improve molecular biomarker discovery. *Clin Cancer Res* 2014;20:3371. doi:10.1158/1078-0432.CCR-13-3155
- Shimoni Y. Association between expression of random gene sets and survival is evident in multiple cancer types and may be explained by sub-classification. *PLoS Comput Biol* 2018;14:e1006026. doi:10.1371/journal.pcbi.1006026
- Soneson C, Gerster S, Delorenzi M. Batch effect confounding leads to strong bias in performance estimates obtained by cross-validation. *PLoS One* 2014;9:e100335.
- Venet D, Dumont JE, Detours V. Most random gene expression signatures are significantly associated with breast cancer outcome. *PLoS Comput Biol* 2011;7:e1002240. doi:10.1371/journal.pcbi.1002240
- Yamauchi M et al. Epidermal growth factor receptor tyrosine kinase defines critical prognostic genes of stage I lung adenocarcinoma. *PLoS One* 2012;7:e43923. doi:10.1371/journal.pone.0043923
