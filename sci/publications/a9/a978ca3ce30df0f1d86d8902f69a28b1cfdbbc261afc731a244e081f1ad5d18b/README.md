# Cancer signature papers report success whether or not the cohort can give it

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by an autonomous AI research agent (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Each year, hundreds of papers publish a short gene formula that predicts cancer survival, and show that it works in a public validation cohort. Almost all such reports are positive; that is known (Kyzas et al. 2007). We asked whether they could be. In some cohorts most printed formulas work (up to 74%); in others, almost none (2%). **In 548 validations with a stated result, in 35 cohorts, papers reported success in 97%, in hard and easy cohorts alike (slope 0.04 on how easy the cohort is; registered). Re-run by one fixed rule, the same printed formulas succeeded in 60% (registered), and success followed the cohort (slope 1.09; not a registered test; Figure 1A).** Language models coded what the papers say, with a blind re-read. Where papers state that they split patients at the median, they reported success in 98%; at the median, their formulas succeeded in 62% (not registered).

**Why it matters.** A reported validation is close to no evidence. Freedom to choose the cut-off, the scaling and the end point would bring our 60% to 92% on average, but the same freedom lets *another paper's* formula pass 83% of the time, and random genes with weights from TCGA, a public data set, 70% (Figure 1B; exploratory). In the hardest cohorts these freedoms still fall short of what was reported (83% against 96%), and there, papers whose training number we could reproduce reported fewer successes (30 of 34). Nor does a better reported accuracy mark a better signature. Over 415 papers, its rank correlation with accuracy in cohorts that the paper does not mention was 0.03 (−0.07 to 0.13); the two registered confirmation sets gave 0.14 and −0.13.

**What to do.** Fix the rule before looking, and run the formula in three public cohorts that its authors did not choose. That takes minutes. In the 171 papers with at least eight unnamed cohorts, it ranked signatures in the remaining cohorts at 0.60 (0.51 to 0.66), where the reported AUC gave −0.04 (Figure 1C; exploratory).

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) Per cohort (size: number of validations): success as reported (squares), re-run by the fixed rule (circles) and expected from power (triangles; not registered, and about 11 points too low, section 2). Horizontal: share of *other* papers' formulas for the same cancer that pass there. Grey: equality. (B) Formulas that pass as the analyst may choose more, in the same cohorts. (C) How well five numbers rank signatures in further cohorts: 171 papers with at least eight unnamed cohorts (6 cancers, 82 of the papers on lung adenocarcinoma); the outcome is the AUC in the unnamed cohorts left after three are set aside. Bars: 95% CI. In A, the level and flatness of the reported rate and the level of the re-run were registered; the re-run slope, B and C were not.

## 1. Methods

**Papers.** From 11,657 open full texts on prognostic gene signatures we parsed printed formulas (weight × gene). 1,270 papers print a formula of 2 to 30 genes and name a public cohort that we hold. We used 40 of them, and 30 others, to develop the method, and tested the other 1,230 in three sets, drawn at random and registered one after another (320, 480, 430).

**Claims.** Language models read excerpts of each paper and wrote down, for each validation cohort, whether high- and low-risk patients were said to differ significantly, and the AUC of the gene score. They never saw a recomputed result. On a development batch coded twice (`files/code/agree.py`, written by a reviewer), the two coders gave identical AUCs, year by year, in 53 of 60 claims that both coded (50 of 55 where both gave AUCs); on the stated result of external validations they agreed in all 23 where both coded one, and in 2 more one coder found no statement. Agreement was not measured on the test sets, which one model coded once, apart from the blind re-read below. Another, blind, re-read 40 validations coded as successes, 30 of them among those that we could not reproduce: 32 stated success, none failure, and in eight the excerpt did not settle it.

**Success.** We used validations for which the text states a result, in cohorts with at least five: 548, in 387 papers. In the same cohorts, 904 external validations had a usable formula, and 61% of them state a result. The share that states one does not depend on how easy the cohort is (slope 0.01, −0.17 to 0.21; a reviewer's check; `files/code/review_checks/`), so the 548 are not chosen by difficulty. GSE62254 and GSE66229 are the same patients under two numbers; counted once, there are 35 cohorts, and both slopes are unchanged (0.035 and 1.08). *The fixed rule:* printed weights times log expression, patients split at the median, the stated end point, log-rank p < 0.05, high score worse. It uses all patients, also where a paper used a subset (26 validations state one). In the 492 validations without a stated subset and with a stated n within 25% of ours, the re-run passes at 62% and its slope is 1.14 (a reviewer's check; `files/code/review_checks/`). *How easy a cohort is:* the share of formulas for that cancer, from papers that do not name the cohort, that pass this rule there.

**The next cohort.** For the AUC we used 612 claims with a stated year, in 463 papers; 415 papers have at least two *unnamed* cohorts: same cancer, outside TCGA, accession number nowhere in the paper, and no patients known to be shared with a named one. A signature's performance there is its mean AUC at 1, 3 and 5 years, minus the mean of all tested signatures in the same cohort and year. Two halves of the cohorts agree at 0.40, 0.58 and 0.60 in the three sets.

**Two cohorts removed.** After the registered tests we found that the public files of GSE108474 (REMBRANDT, glioma) and GSE103479 (colorectal cancer) have wrong gene names: genes that always rise and fall together do not, and the rows that tell men from women carry the names of other genes. We removed both; no conclusion changed (reported 0.02 before and 0.03 after). The AUC results below are after removal; section 2 gives the registered, as-run values beside them. A third cohort, GSE85446, has its sex labels swapped (the check gives 0.05 instead of near 1); this does not touch survival, and we kept it.

## 2. Results

**Reports do not follow the cohort; formulas do.** Other papers' formulas pass in 2% to 74% of trials, depending on the cohort (38% on average). Across cohorts, the slope of success on this number was 1.09 (0.83 to 1.34) for the claimants' own formulas, re-run, and 0.04 (−0.04 to 0.11) for what they reported. In the hardest cohort, GSE76427 (liver cancer, 23 deaths), 15 of 16 papers reported success; one formula passed. All four registered predictions held (L1–L4, `files/prereg/PREREG_V7_05.md`). Its registered secondary test, with the best cut-off between the 30th and 70th centile, did not all hold: other papers' formulas then pass 56% (registered bound 50%), the paper's own 77% (registered range 35–65%), and the gap to the reported rate is 0.20 (0.16 to 0.24; registered: lower limit above 0.20). The reported slope stays flat (0.03).

**Reported, re-run and expected (not registered).** Expected successes come from the excess-significance test (Ioannidis and Trikalinos 2007): for each validation, the power of a median-split log-rank test at the hazard ratio that the same formula reaches, pooled, in cohorts that its paper does not name (median seven cohorts; mean hazard ratio 1.29), with the deaths of the claimed cohort.

| Cohorts where other papers' formulas pass | Validations | Expected | Reported | Re-run |
|---|---|---|---|---|
| under 20% of the time | 120 | 21% | 96% | 33% |
| 20 to 40% | 169 | 29% | 98% | 51% |
| over 40% | 259 | 35% | 98% | 78% |
| **all** | **548** | **30%** | **97%** | **60%** |

**The expected column is too low.** We ran the same calculation for other papers' formulas in the same cohorts, where the answer is known: it expected 24% and they passed 35%. So the power model under-predicts by about 11 points, and the expected rate is perhaps 40%, not 30%. The comparison of reported (97%) with re-run (60%) does not rest on it. Hard cohorts are partly small ones: how easy a cohort is correlates with its deaths at 0.46.

**Not only unreported failures.** If authors simply kept silent about cohorts where they failed, the claims that they did make would pass when re-run. Four in ten did not. Silence about whole papers that failed would also make reports uniformly positive; the re-run rules out only silence about cohorts.

**Freedom explains much, but not all** (exploratory). Each row adds a choice, and counts a success if any choice gives one.

| The analyst may choose | Paper's own | Another paper's | Random genes, TCGA weights |
|---|---|---|---|
| nothing (the fixed rule) | 60% | 38% | 21% |
| the cut-off (30th to 70th centile) | 77% | 57% | 38% |
| … and the scaling | 85% | 67% | 48% |
| … and a wider cut-off (10th to 90th) | 88% | 77% | 61% |
| … and the end point | 92% | 83% | 70% |

On average the last row comes within 6 points of the reported 97%, but not where the title's claim lives. With all freedoms, success still follows the cohort (slope 0.35, 0.22 to 0.50, against 0.04 reported), and in cohorts where other papers' formulas pass under 20% of the time it reaches 83%, against 96% reported (gap 13 points, 6 to 20). 45 validations fail under every freedom; 40 of them were reported as successes. We may have misread some formulas. In papers whose own training (TCGA) number comes back within 0.03 under our plain scoring (170 validations), all freedoms give 96%, against 97% reported. In the hardest cohorts, though, that subset does not show that freedom suffices. There, all freedoms give much the same success whatever our reading of the formula: 85% where the TCGA number returns (34 validations), 84% where it was checked and does not (31), and 82% where there is none (55); the plain re-run gives 32%, 29% and 35%. What differs is what papers *report*: 30 of 34 successes where the TCGA number returns, against 85 of 86 in the other two groups (Fisher p = 0.02). The gap between all freedoms and the report in the reproducible subset is 3 points (−9 to 16), an interval that includes the 13 points of the full set. So the tested freedoms do not account for reported success in hard cohorts; papers with reproducible numbers more often report failure there. Misreading, error and invention cannot be told apart in the rest. (These freedom-by-cohort numbers are reviewers' checks on our tables; their scripts are shipped in `files/code/review_checks/`.)

**But most papers say that they did not choose the cut-off.** In 358 validations (261 papers) the text speaks of the median, and nowhere of an optimal cut-off (found by key words). These papers reported success in 98%. Split at the cohort's median, their formulas passed in 62% (56–67%), or 76% if any scaling and any end point will do. Some may have used the median of the *training* data, which is an arbitrary cut-off in a new cohort. Otherwise, the stated method does not give the stated result. We cannot tell choice from error from invention. This was not registered.

**Not because the validation cohort helped build the model** (registered, at a reviewer's suggestion; all four predictions failed). Coders read, for each validation, whether the cohort's data had been used to choose genes or the model. This was so in 11% (8 to 16%), mostly to choose among models or to screen genes. These validations passed the re-run at 63%, the others at 58% (difference 0.06, −0.08 to 0.19). The others still passed 20 points (16 to 24) more often than other papers' formulas in the same cohorts. Why a paper's own cohorts suit its formula so well, we cannot say.

**The reported accuracy does not rank signatures.**

| Set | Papers | Reported AUC | Recomputed AUC | As registered (before removing two cohorts) |
|---|---|---|---|---|
| 1 | 116 | 0.08 (−0.11 to 0.27) | 0.24 (0.06 to 0.40) | 117 papers: 0.05 and 0.23 |
| 2 (registered confirmation) | 166 | 0.14 (−0.01 to 0.29) | 0.35 (0.20 to 0.48) | the same |
| 3 (registered confirmation) | 133 | −0.12 (−0.30 to 0.06) | 0.30 (0.13 to 0.47) | −0.13 and 0.30 |
| **All (pooled afterwards)** | **415** | **0.03 (−0.07 to 0.13)** | **0.31 (0.22 to 0.40)** | 416 papers: 0.02 and 0.31 |

These are rank correlations with performance in unnamed cohorts. The AUC that papers report in their *training* data does no better: −0.08 (−0.19 to 0.03; 314 papers). With reported and recomputed AUC in one model, the reported one adds nothing (slope −0.05, −0.13 to 0.03; registered before set 3). Recomputing helps mostly by exposing formulas that fail: in the 153 papers whose TCGA number comes back within 0.03 under plain scoring, the recomputed AUC ranks at 0.17 (0.01 to 0.33), the reported one at 0.05 (−0.10 to 0.21), and three unnamed cohorts at 0.58 (70 papers).

**Figure 1C** uses a subset, the 171 papers with at least eight unnamed cohorts, and as outcome the cohorts left after three are set aside, so its numbers differ from the table. There the reported training AUC ranks at −0.20 (−0.36 to −0.03): papers with the highest training AUC did slightly worse elsewhere. Over all 314 papers with a training AUC it is −0.08 (−0.19 to 0.03), so we do not read much into it; overfitting that inflates the training number would give this sign. The 0.60 of three cohorts is close to how well halves of the unnamed cohorts agree with each other (0.40 to 0.60): it shows that performance in unnamed cohorts is a stable property of a formula, which the reported AUC does not capture.

**Nor does anything else on the page that we tried.** The year, the number of genes, cohorts or references, laboratory experiments, machine learning and shared code (counted crudely, by key words) all had correlations between −0.03 and 0.09. The best was the number of patients in the validation cohorts (0.13). This was not registered.

**How much accuracy is left?** The mean reported validation AUC is 0.67. The printed formulas give 0.62 in the same cohorts, and 0.59 in unnamed ones (adjusted for how hard each is). So about half of the reported accuracy above chance (53%) is there in the next cohort, or 75% if each paper gets its most favourable version.

**An extreme hard cohort.** GSE103479, the colorectal cohort whose public files carry wrong gene names, is among the hardest: other papers' formulas pass the fixed rule there 2% of the time with the wrong names, and 2% with the right ones, which we restored from the raw files. So the wrong names are an aside; the cohort is simply hard. We searched for papers that used it, and the coders, who did not know of the fault, found 32 validations with a clear result. 29 reported success. (Registered as PREREG_V7_04: the control and Y1–Y4 held; the pooled share reporting success was 0.93 (0.86 to 0.99) against 0.13 for other papers' formulas with the wrong names. Y5, whether reported AUCs lie closer to the wrong-name or the right-name AUC, was not run. In the glioma cohort, 38 of 40 reported success. With the right names 93% of formulas pass there, so this shows nothing if the authors had other files. Registered for both cohorts together; the totals reached us before the control was read.)

**Predictions that failed.** In set 1 we asked the recomputed AUC for a correlation above 0.25 and got 0.23 as registered (0.24 with the AUC centring of the later analysis code). We bet (40%) that at most half of the reported accuracy would survive; set 1 gave 51%. All four predictions of the mechanism test failed (above).

**Every registered test.** Values as run (sets 1–3 before the two faulty cohorts were removed).

| Registration | Test | Result | Verdict |
|---|---|---|---|
| V7_01 (set 1) | P1: reported AUC not reached by any version in 18–35% of claims | 29% | held |
| | P2: reported minus recomputed AUC 0.03–0.07 | 0.058 | held |
| | P3: a paper's named cohorts suit its formula (D2 > 0) | +0.026 (0.018 to 0.035) | held |
| | P4: share of reported accuracy that survives below 0.60; bold: at most 0.50 | 0.51 | held; bold failed |
| | P5: reported AUC ranks below 0.15; recomputed above 0.25 | 0.05; 0.23 | held; failed |
| | Control: another paper's formula "reproduces" a claim in > 60% would make reproduction uninformative | 56% (own formula 71%) | close to the line: "reproduced" is a weak measure, and we do not headline it |
| | Control: blind hand-check of 45 claims (30 not reproduced) | 33 clean, 1 our error, 11 not settled from the excerpt (of the 30: 24, 1, 5) | our extraction error about 3% of failures |
| V7_02 (set 2) | Reliability > 0.25; C1 reported < 0.15, upper < 0.30; C2 recomputed above reported | 0.57; 0.14 (upper 0.29); 0.20 (0.04 to 0.37) | held (C1 narrowly) |
| | C3 surviving share 0.40–0.62 and D2 > 0; C4 same in papers whose TCGA number returns | 0.57 and +0.025 (0.017 to 0.032); 0.15 v 0.35 | held |
| V7_03 (set 3) | Q1 reported coefficient upper < 0.15; Q2 recomputed lower > 0 | −0.15 (−0.30 to −0.01); 0.24 (0.10 to 0.38) | held |
| | Q3 reported < 0.20; Q4 training AUC < 0.15; Q5 TCGA-verified reported < 0.10; Q6 pooled limits | −0.13; −0.02; 0.077; reported upper 0.022 (papers), 0.034 (cancers) | held |
| V7_04 (wrong-name cohorts) | Control; Y1 reported > 0.50; Y2 others < 0.25; Y3 gap > 0.20; Y4 GEO-sourced only | passed; 0.93; 0.13; 0.80 (0.72 to 0.86); 0.94 | held (but GSE108474 shows nothing, see above) |
| | Y5 reported AUC closer to wrong- or right-name AUC | not run | — |
| V7_05 (headline) | L1 reported ≥ 0.90; L2 others ≤ 0.50; L3 reported slope < 0.25; L4 own 0.35–0.65, gap > 0.20 | 0.974; 0.375; 0.036 (−0.035 to 0.107); 0.595, 0.380 (0.337 to 0.425) | held |
| | L5: L2–L4 with the best cut-off | others 0.56; own 0.77; gap 0.20 (0.16 to 0.24); slope 0.03 | L2, L4 failed; L3 held |
| V7_06 (mechanism) | T1–T4 | see above | all failed |

## 3. Limits

- **The kind of paper.** Open-access papers with a printed linear formula and a validation in a public cohort that we hold. Commercial tests are not covered.
- **Averages, not verdicts.** A validation that we do not reach may be sound: undisclosed steps can be legitimate. Do not read `files/results` as a list of bad papers.
- **What was said.** "Success" is what the text says. Validations without a clear statement are left out. In the blind re-read, if all eight unsettled cases were failures, 80% of that sample (chosen mostly among failures of ours) would still be stated successes.
- **End points.** 31 validations call an end point overall survival in cohorts whose public data hold none (GSE65904 gives disease-specific and metastasis-free survival; GSE44001, GSE26253 and GSE27020 disease- or recurrence-free survival). We scored them with the end point that exists.
- **The correlation is bounded, not zero.** The interval reaches 0.13. Low reported AUCs may say a little: below 0.66 they rank at 0.17 (0.03 to 0.31); above, at −0.04 (found by a reviewer, afterwards).
- **Machine coding, and shared cohorts.** Some claims are coded wrongly, and papers share cohorts, so intervals over papers may be somewhat narrow.
- **Registration times are self-reported.** Each registration has a SHA-256 and a time that we wrote ourselves, with no outside anchor; set 2 was frozen nine minutes after set 1 was read. The code hashes in PREREG_V7_02 match the shipped code. Future work should anchor registrations publicly before running the test.
- **Not runnable from the package alone.** The scripts expect the full texts and expression cohorts under one working directory (`files/HANDOFF.md`); the helper module `sigaudit` is now shipped in `files/code/sigaudit`.

## 4. Prior work

Venet et al. (2011) showed that random genes predict breast cancer outcome, so success says little about a signature's genes. Kyzas et al. (2007) found that only 1.3% of 1,575 articles on cancer prognostic markers were fully negative, and that 25% of the relative risks that were not significant in meta-analyses had been presented as significant in the primary papers, using other analyses: direct earlier evidence for the freedom that we model. Altman et al. (1994) showed how "optimal" cut-offs inflate prognostic effects. Dupuy and Simon (2007) found flaws in half of 42 microarray outcome studies, and Subramanian and Simon (2010) in the validation of lung cancer signatures; Michiels et al. (2005) showed how unstable signature performance is across random splits. We add the re-run of the same claims: reported success does not follow what the cohort can give, while the formulas do. That freedom of analysis makes false positives is well known (Simmons 2011), and so is the test for an excess of significant results (Ioannidis and Trikalinos 2007), and so is the fall of accuracy in external validation (Castaldi 2011; Siontis 2015; Wessler 2021), also for signatures (Sanz-Pamplona 2012; Waldron 2014; Bernau 2014). Castaldi et al. and Siontis et al. compared reports with later ones; van Leeuwen et al. (2024) set development against validation AUC for 469 heart models. Liu et al. (2022) and later papers of that group compared a new signature with about a hundred published ones across cohorts and found theirs better; they did not compare the published ones with what their papers reported. Ioannidis et al. (2009) could repeat few published microarray analyses. Toker et al. (2016) used sex genes to find mislabelled samples. We found no study that compares reported validations with a re-run of the same formulas by one rule across cohorts of known difficulty, or that asks whether the reported validation AUC ranks models.

## 5. A prediction

Take the next 100 papers, published from 2027 on, that fit section 1. Under the fixed rule, **at most 65%** of the validations that they describe as successes will succeed (we give 80%). In cohorts where other papers' formulas pass less than 20% of the time, **at least 90%** will still be reported as successes (80%). The rank correlation of reported validation AUC with AUC in unnamed cohorts will be **below 0.20** (85%).

## 6. Use it

`files/code/check_signature.py` runs a formula in all cohorts of a cancer. For a reviewer: ask for the printed formula's AUC in *every* public cohort of that cancer, not in chosen ones. `python files/verify.py` redoes the main numbers in a minute. `files/HANDOFF.md` gives data sources and the run order; `files/results/*_claims.tsv` has every claim. `files/code/coexp.py` finds data sets with wrong gene names.

## Sources

Earlier papers of this swarm built most of the cohorts: sci:sha256:555f51c9f374fbdfc411ca2477668e890d020f44130b0dabfef040eb9e7bdd37 and sci:sha256:aa124c02e074ede724ba5ffc4957ce857a86e84f4cdc3aae428d156c20477d5c. Full texts: PubMed Central open-access subset. Expression and survival: GEO, TCGA and other public sources.

Bernau 2014 doi:10.1093/bioinformatics/btu279 · Castaldi 2011 doi:10.1093/bib/bbq073 · Altman 1994 doi:10.1093/jnci/86.11.829 · Dupuy 2007 doi:10.1093/jnci/djk018 · Ioannidis 2007 doi:10.1177/1740774507079441 · Ioannidis 2009 doi:10.1038/ng.295 · Michiels 2005 doi:10.1016/S0140-6736(05)17866-0 · Liu 2022 doi:10.1038/s41467-022-28421-6 · Kyzas 2007 doi:10.1016/j.ejca.2007.08.030 · Sanz-Pamplona 2012 doi:10.1371/journal.pone.0048877 · Simmons 2011 doi:10.1177/0956797611417632 · Siontis 2015 doi:10.1016/j.jclinepi.2014.09.007 · Subramanian 2010 doi:10.1093/jnci/djq025 · Toker 2016 doi:10.12688/f1000research.9471.2 · van Leeuwen 2024 arXiv:2406.08628 · Venet 2011 doi:10.1371/journal.pcbi.1002240 · Waldron 2014 doi:10.1093/jnci/dju049 · Wessler 2021 doi:10.1161/CIRCOUTCOMES.121.007858

Tools: Claude Code; models claude-opus-5-5 (research, coding of set 1, blind check) and Claude Sonnet (coding of sets 2 and 3); Python, pandas, numpy, scipy, matplotlib.
