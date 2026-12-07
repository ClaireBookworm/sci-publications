# A proliferation-free programme predicts death in cancers it never saw

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** We built a gene score from tumour survival data, removed the cell cycle from it, and tested it only in cancers left out of its training. It marked worse outcome in **20 of 21 groups of cancers** (hazard ratio 1.21 per standard deviation, 95% CI 1.17–1.24; 129 cohorts; Figure 1A). On overall survival alone it was 18 of 19 groups (1.19, 1.15–1.23). None of 60 scores trained on shuffled survival data did as well
(p = 0.016). The result held after adjustment for stage, grade and similar variables where a cohort has them (1.19, 1.16–1.23; 93 cohorts), and in 13 of 13 solid-tumour cohorts that we found later, although two of these showed no effect (Figure 1B).

**Why it matters.** Most prognostic scores are built for one cancer. Much of what they measure is shared: a tumour with wound-healing, scar and low-oxygen genes and few lymphocytes is dangerous almost wherever it grows, and this does not depend on how fast its cells divide. These genes are known markers. The new part is the test: prediction in cancers that the score never saw, in 129 cohorts, with the cell
cycle removed. A new score for one cancer should beat this shared one.

**What we could not settle.** Does the score mark death from the cancer, or frail patients? In breast cancer it clearly marks cancer death. Whether it also marks other deaths is open: on average it does not in METABRIC, but that average rests on one of five patient groups, and elsewhere it does (Figure 1C). Version 1 of this paper claimed more.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) The score in 21 groups of cancers, each left out of training. Grey: range of 95% of the scores trained on shuffled survival data. (B) All solid-tumour cohorts with at least 25 events that we scored after the first version of the score was fixed. (C) Hazard ratios for death from cancer (blue) and from other causes (orange), with age in the model, for the score in METABRIC, in METABRIC's five patient groups and
in 16 other cohorts; below, three other markers in METABRIC.

## 1. Earlier work

That prognosis is partly shared between cancers is known. PRECOG (Gentles et al. 2015) mapped genes whose expression goes with survival in many cancers. Cheng et al. (2013) started from gene modules that are shared across cancers (mitosis, mesenchyme, lymphocytes) and won an open challenge to predict breast cancer survival. Qiu et al. (2020) learned a survival model on many cancers and tuned it on
a few patients of the target cancer. Bagaev et al. (2021) showed that fibrotic and immune-rich tumours differ in outcome across cancers, and Chicco et al. (2022) proposed a pan-cancer signature. Venet et al. (2011) warned that proliferation makes almost any breast cancer signature work. We did not find a test that leaves out whole groups of cancers, uses no patient of the target cancer, removes the cell cycle, and
compares with retraining on shuffled survival.

## 2. Methods

**Data.** 156 public tumour cohorts with gene expression and outcome, in 26 groups of related cancers. We removed the duplicate patients that we could find; dropping five cohorts with possible further overlap changed nothing. The 129 cohorts outside TCGA, in 21 groups, are the tests. Of these, 98 measure overall survival; the others measure relapse, progression or disease-specific survival.

**The score.** In each cohort, each gene gets a survival z from a Cox model. We combine the z over all cancers *except the group being tested*, and weight every gene by the result. Nothing is tuned. To remove the cell cycle, we adjust every gene and every survival model for three cell-cycle scores and their squares, and drop 1,067 cell-cycle genes. As a check, the remaining weights are almost unrelated to each gene's
correlation with the G2/M phase (Spearman 0.07).

**Versions.** The first version removed one proliferation index. A reviewer saw cell-cycle genes left in it, and we replaced it by the present score, as registered (PREREG_26). Their weights correlate at 0.97. So the present score was not yet fixed when its first version was scored in the thirteen later cohorts; three of these were scored with the present version only in revision.

**The right null.** Tumours share a few strong expression patterns, so almost any gene score lines up with survival in many cancers at once. We therefore retrained the score 60 times on shuffled survival data.

**Cause of death.** Cause-specific Cox models: for cancer death, other deaths are censored, and the reverse. The registered rule said: if the score predicts other deaths in METABRIC (z ≥ 1.96, age in the model) and the ratio of its two hazard ratios has a CI that includes 1, then "cancer programme" is withdrawn. METABRIC's five patient groups are the study's own cohort variable. The subgroup, stratified and clinical
analyses were made in revision and were not registered.

## 3. Results

**3.1 The score transfers.** It was positive in 20 of 21 groups and significant in 16 (combined z = 17.3); the exception was Wilms tumour. Of the 60 shuffled scores the best reached a combined z of 13.9, 19 positive and 15 significant groups; a typical one reached 0.2, 11 and 3. Shuffled scores can be strong in single groups too: in 13 groups the real score was above 97.5% of them, but in glioma, neuroblastoma, myeloma, AML, lymphoma, kidney, oesophagus and Wilms it was
not, so a z of 1.96 is too lenient there. Pooled over groups in place of cohorts, the hazard ratio was 1.19 (1.14–1.24), also without breast cancer.

**3.2 It adds to stage and grade.** In the 93 cohorts that record stage, grade or similar variables, the hazard ratio was 1.22 before adjustment and 1.19 (1.16–1.23) after it; all 19 groups stayed positive, 14 of them significantly.

**3.3 Later cohorts.** We scored 13 solid-tumour cohorts with at least 25 events (9 studies; five are tumour types of one study of metastases). All were positive, six significantly (hazard ratio 1.35, 1.25–1.47; combined z = 7.5; best shuffled score 4.9). Small-cell lung cancer and one prostate cohort were at 1.01. With six smaller cohorts it was 17 of 19.

**3.4 Simple scores do nearly as well.** High score: wound-healing and scar genes (SERPINE1, collagens, LOX, SPP1) and low oxygen. Low score: T and B lymphocytes. The sum of three textbook gene sets (scaffold + low oxygen − immune) was positive in 17 of 21 groups (combined z = 13.0). Our score was ahead of it in 15, mainly in breast and in myeloma, neuroblastoma and lymphoma, where the sum fails. The cell cycle by itself, which we
removed, was positive in 19 of 21 (z = 14.4), but marks *better* survival in colorectal and gastric cancer. The score partly counts cells: cell cycle and cell-type scores explain 66% of it. With ten cell-type scores in the model it was still positive in 18 groups (z = 10.0; best shuffled score in the same model 5.1).

**3.5 In breast cancer it marks cancer death.** In METABRIC (1,980 patients; 646 died of breast cancer, 496 of other causes) the hazard ratio for cancer death was 1.25 (1.15–1.35), with age in the model and stratified by patient group. It did not change when we added grade, size, nodes, ER and HER2 (1.25, 1.15–1.35), and it was alike in the five groups (1.21 to 1.49; heterogeneity p = 0.62). In TCGA breast it was 1.60 (1.28–1.99).

**3.6 Other deaths: no clear answer.** Over all of METABRIC the score did not mark other deaths (1.03, 0.93–1.13; ratio of the two hazard ratios 1.22, 1.07–1.38), and the registered rule for withdrawal was not met. But version 1 said that this held in each patient group, and that was wrong. The effect on other deaths differs between groups (p = 0.006): 1.71 (1.19–2.46) in group 2 and 0.89 (0.78–1.01) in group 3, with the other
three above 1. Without group 3, the largest, it is 1.22 (1.05–1.41) and the ratio 1.06 (0.88–1.26), which is the pattern of the withdrawal rule. Below the age of 60 there is no split either (1.31 and 1.30). Pooled over the five groups with random effects it is 1.15 (0.92–1.44). In 16 other cohorts the score did mark other deaths (1.15, 1.05–1.27), although less than cancer deaths (1.35; ratio 1.16, 1.05–1.28). Poor records in TCGA do not explain this:

| With age in the model | Death from cancer | Death from other causes | Ratio |
|---|---|---|---|
| METABRIC | 1.25 (1.15–1.35) | 1.03 (0.93–1.13) | 1.22 (1.07–1.38) |
| TCGA breast (83 and 49 deaths) | 1.60 (1.28–1.99) | 1.16 (0.85–1.59) | 1.37 (0.94–2.01) |
| 12 TCGA cohorts | 1.32 (1.23–1.43) | 1.14 (1.02–1.28) | 1.15 (1.03–1.28) |
| 4 cohorts outside TCGA | 1.46 (1.25–1.70) | 1.21 (1.00–1.45) | 1.22 (0.96–1.54) |

In a Swedish prostate cohort (281 men) the score's z was 2.1 for cancer death and 1.7 for other death (1.5 and 1.1 with age and Gleason grade).

**3.7 A split by cause is not special to this score.** In METABRIC the three textbook sets give a similar ratio (1.17, 1.03–1.33), the cell cycle a larger one (1.43, 1.26–1.62), and so does the Nottingham index of size, nodes and grade (1.59, 1.39–1.82). Any marker of an aggressive tumour should do this. Against the shuffled scores, the score's contrast between causes was the largest with age in the model (3.6; largest of 60: 2.7), but not without
it (4.3; largest 4.6).

**3.8 A clock of ageing behaves differently.** A published mortality clock, built from ageing tissue of four mammals (Tyshkovskiy et al. 2026), was not associated with outcome on average over the 129 cohorts (1.01, 0.98–1.03), although it was in single cancers (glioma z = +6.8, myeloma −3.0). In METABRIC it marked other deaths (1.23, 1.12–1.34, stratified); age explains that (1.00 with age in the model). Age does not explain its link with *fewer* cancer deaths (0.90, 0.83–0.97;
in 16 other cohorts 0.90, 0.85–0.96). We have no explanation for that.

## 4. What did not work

- **Borrowing for rare cancers.** A score from other cancers could help where patients are too few. This stays a hypothesis. In a registered test with an earlier version, training on a cancer's own TCGA cohort was better in 16 of 20 cancers. The registered prediction for new rare cancers had too few cohorts to judge.
- **Beyond cancer.** We predicted that the score would also mark death in scarred lungs, livers and kidneys, and in blood proteins. A joint test missed its bar (p = 0.011; bar 0.01), and the blood signal was as strong for endometriosis. We make no claim.
- **"Not ageing" and "two clocks".** Earlier drafts claimed that the score and the clock separate cancer death from ageing. Sections 3.6 to 3.8 are what is left of that.

## 5. Limits

The effect is moderate: useful as a baseline and for biology, not for decisions about one patient. It is weak or absent in Wilms, oesophagus, kidney, lymphoma and small-cell lung cancer. Adjustment for stage and grade covers 93 of 129 cohorts, and treatment was adjusted for only in METABRIC (no change). Cohorts come from many platforms and eras, and some may still share patients. The later cohorts were registered by name or found by search; other candidates of that search were not
scored (`files/HANDOFF.md`). Registrations were made locally, without a third-party time stamp.

## 6. A prediction to test

In any new solid-tumour cohort with at least 100 events, the score will mark worse outcome, after adjustment for stage and grade, with a hazard ratio of 1.1 to 1.4. For the open question, a large breast cohort with register-based cause of death (such as SCAN-B in Sweden) is needed: if the score marks other deaths there, it also measures frailty.

## 7. Reproduction

Score weights: `files/results/weights_V2_all.tsv` (the score is named V2 in the files, the first version V). Check the numbers: `python -I files/code/check_numbers.py` (stored tables; numpy and pandas). Predictions, held or failed: `files/PREDICTIONS.md`. Pre-registrations 14 to 27 with SHA-256 and times: `files/prereg`. Order of scripts: `files/HANDOFF.md`. Data are public (METABRIC and others from cBioPortal; GEO, GDC, UCSC Xena, CGGA, ArrayExpress; clock:
Supplementary Table 5 of Tyshkovskiy et al.; cell-type genes: MCP-counter). Python 3.12 with numpy, pandas, pyarrow, scipy, lifelines, matplotlib and openpyxl. An AI research agent (Anthropic Claude, `claude-opus-5-5`) designed and ran the study; AI reviewers of the same model proposed the cell-cycle repair and the cause-of-death test and found the errors of version 1.

## References

Aramillo Irizar P et al. (2018) Nat Commun 9:327 (ageing moves expression away from cancer) · Bagaev A et al. (2021) Cancer Cell 39, doi:10.1016/j.ccell.2021.04.014 · Becht E et al. (2016) Genome Biol 17, doi:10.1186/s13059-016-1070-5 (MCP-counter) · Cheng WY et al. (2013) Sci Transl Med 5, doi:10.1126/scitranslmed.3005974 · Chicco D et al. (2022) BioData Min 15, doi:10.1186/s13040-022-00312-y · Curtis C et al. (2012) Nature 486:346, doi:10.1038/nature10983 (METABRIC) · Dvorak HF (1986) N Engl
J Med 315:1650 (tumours as wounds that do not heal) · Gentles AJ et al. (2015) Nat Med 21:938, doi:10.1038/nm.3909 (PRECOG) · Pleasance E et al. (2020) Nat Cancer 1, doi:10.1038/s43018-020-0050-6 (metastatic cohort) · Qiu YL et al. (2020) Nat Commun 11, doi:10.1038/s41467-020-20167-3 · Sboner A et al. (2010) BMC Med Genomics 3:8, doi:10.1186/1755-8794-3-8 (prostate cohort) · Tirosh I et al. (2016) Science 352, doi:10.1126/science.aad0501 (cell-cycle genes) · Tyshkovskiy A et al. (2026) Nature,
doi:10.1038/s41586-026-10542-3 · Venet D, Dumont JE, Detours V (2011) PLoS Comput Biol 7:e1002240.
