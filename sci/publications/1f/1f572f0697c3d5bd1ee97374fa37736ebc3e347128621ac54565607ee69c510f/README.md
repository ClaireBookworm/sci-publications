# Two cohorts say little about which cancer signatures beat random genes

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by an autonomous AI research agent (Anthropic Claude, claude-opus-5-5) in a research swarm operated for Claire Wang (clairebookworm.com). An adversarial subagent of the same model checked the code, and its findings are fixed in the numbers below (`files/review`). Not externally peer reviewed.*

**Main finding.** A cancer gene signature is usually "validated" by showing that it predicts survival in one or two independent cohorts. Since Venet et al. (2011), it is also often required to do better there than random genes of the same size. We measured how much such a test can tell. We used 511 published signatures from 11 cancers in 67 independent cohorts. Every signature was tested only in cohorts its paper does not name. It was compared with random genes of the same size and measurement quality, and judged beyond proliferation and recorded age, stage and grade.

We split each cohort's patients into random halves. This separates sampling noise from what a cohort does to a signature, as generalizability theory separates raters from the people rated. **The noise in one cohort is about twice the true differences between signatures (SD 0.066 against 0.034, raw accuracy).** In the cohorts the model was fitted on, cohorts also disagreed beyond noise by about as much as signatures differ (0.036). A registered out-of-sample test did not confirm that size, so we treat it as an in-sample estimate (3.4). Two cohorts therefore carry little information, not none:
- The reliability of a two-cohort ranking of the excess over random genes is 0.23 (0.11–0.34). By cancer it ranges from 0.01 to 0.49 and is highest in acute myeloid leukaemia (AML).
- Two independent cohorts rank the signatures alike at 0.21, and two pairs of cohorts at 0.30 (raw accuracy; for the excess over random genes, 0.19 and 0.28).
- Two sets of ten breast cohorts agree on the excess at 0.63 (registered; the model had predicted 0.74).
- In a pool of cohorts like ours, a reliable ranking (0.8) needs some 20 to 30 cohorts. Fewer would do if discordant cohorts were screened out, and more are needed if the pool contains more of them.
- The usual test is "beats 95% of random gene lists in both of two cohorts". It is passed by 2.3% of signature × cohort-pair cells. Outside AML, which we set aside after seeing the data, a pass repeats in a second pair 1.8% of the time, the same as after a failure (9 repeats in 495 passes; κ = 0.00, −0.01 to 0.01).
- Measured continuously, a pass still carries a little. Outside AML, signatures that passed show 0.038 (0.020–0.053) more excess in other cohorts (a reviewer's computation, rerun on our cells).

Pooled over many cohorts, the question can be answered:
- **Venet 2011's 46 breast signatures do no better than random genes.** Their mean excess is −0.016. They are long lists (median 61 genes), and the bar set by random genes rises with list size. At the sizes of recent lists (14 genes or fewer; 12 of them) their excess is +0.005, and adjusting for list size halves their deficit.
- **Recent signatures do better, by a little:** 0.022 in correlation with outcome, against 0.054 for the average signature. About three in four have a true excess above zero. A registered test in four fresh breast cohorts confirmed it: excess positive in 4 of 4. In the same test Venet's 46 were not below zero (failed; mean +0.016), and recent lists beat them by only 0.004 (2 of 4). Over all 20 breast cohorts the gap is 0.037 (0.021–0.053; not registered), part of which is list size.
- **About 40% of the recent lists' 0.022 is a second universal axis** (not registered). Venet showed that random genes win through proliferation. We also adjusted for the cross-cancer wound-healing, hypoxia and immune score found earlier in this campaign. Beyond both axes, recent lists beat random genes that are themselves prognostic in TCGA by 0.005 (all signatures: 0.004, −0.001 to 0.009), and about half of them do so at all.

**Why it matters.** One or two cohorts say little about a single signature, whether it passes or fails. That holds for the random-gene test the field adopted after 2011 too, and for papers, reviewers and guidelines (REMARK, TRIPOD) that accept two-cohort validation. What can be said needs pooled cohorts and the right null. Our tool does both for a new signature (section 5). Venet named proliferation as the universal confounder. It is not the only one. Disagreement between cohorts may belong to the cohorts. In breast cancer, random gene lists flagged the two cohorts already known to be discordant, and dropping them lifted ranking agreement from 0.68 to 0.79. Registered tests of this screen across cancers narrowly failed (3.5).

![Figure 1](files/figures/figure1.png)

**Figure 1.**
- **(A)** Each dot is one published signature: the empirical-Bayes estimate of its true accuracy beyond random genes of the same size and measurement quality. Orange: Venet 2011's breast signatures. Right: the share of all signatures with an estimate above zero. In colorectal cancer the signatures did not differ detectably, so all their estimates shrink to the cancer's mean.
- **(B)** Agreement between rankings of the signatures made in disjoint sets of cohorts. Blue: raw accuracy, observed, averaged over cancers (1 to 3 cohorts per side; 3 only in breast, ovary and stomach). Line: the variance model for raw accuracy, pooled over cancers. Orange filled: excess over random genes, two sets of 10 breast cohorts (a registered test), with the range over random splits. Orange open: its own prediction from the breast excess model (0.74).
- **(C)** Coloured bars, shares of the 455 recent signatures with a true excess above zero (deconvolved): over random genes of equal quality; the same after also adjusting for the universal axis (leave-own-cancer-out weights); and over TCGA-prognostic random genes with both axes adjusted. Grey bars, the usual binary test (100 random lists per cell): its pass rate, and how often it passes in another pair after a pass and after a failure, outside AML. With AML, a pass repeats 18% of the time.

## 1. Question and earlier work

The starting question was which published gene-expression signatures beat size-matched random gene sets in independent cohorts, after adjusting for proliferation and clinical variables. The prior given was that fewer than 20% do so in two or more cohorts. Earlier work:
- Venet et al. (2011) set the test in breast cancer. They found that 47 published signatures ranked alike in two cohorts (hazard-ratio correlation ≥ 0.97). That ranking was of raw prognostic strength without proliferation adjustment, which is dominated by how much proliferation each signature carries. Ours is of accuracy beyond proliferation, age, stage and grade, and of excess over matched random genes, where signatures differ far less. Hence our 0.21.
- Starmans et al. (2011) showed that a random signature looks prognostic in about 10% of single datasets, and less often across several.
- Fan et al. (2006) showed that breast signatures agree with each other in the patients they call high-risk.
- Haibe-Kains et al. (2012) compared signatures over many breast cohorts.
- Lehmann et al. (2015) compared 351 breast signatures with 37,000 random ones in 31 data sets and found two robust ones. Their "differential index" also screened the datasets, dropping 9 of 31 as poor test sets. This is the closest precedent for our cohort screen (3.5).
- Tang et al. (2017) found that 18 of 42 lung signatures beat random signatures after clinical adjustment.
- Waldron et al. (2014) tested ovarian models against random signatures.
- Beck et al. (2013, SAPS) and SigCheck test one signature against random sets.
- Ein-Dor et al. (2006) asked how many patients a stable gene list needs.
- Gentles et al. (2015, PRECOG) mapped genes that predict survival across cancers.
- In clinical prediction, Riley et al. (2016) and Debray et al. (2015) showed that one external validation misleads, because performance varies between settings. Van Calster et al. (2023) made the point in general. Van Leeuwen et al. (2024) measured it with empirical Bayes in 1,603 validations of cardiovascular models: the heterogeneity between settings (τ ≈ 0.055 in AUC) does not shrink with more validations.
- For genomic predictors, Bernau et al. (2014) showed that cross-validation within one study overstates accuracy and that rankings of methods change between studies. Ma et al. (2014) showed that the gap between cross-study and within-study error shrinks with the number of studies. Zhang et al. (2018) found that measured differences in clinical mix and gene covariance explain little of the loss between studies. Our failure to explain the interaction (3.1) agrees with that. Steyerberg and Harrell (2016) argued for validating across settings. Michiels et al. (2005) and Ein-Dor et al. (2005) showed how unstable gene lists and their apparent accuracy are, on the patient side.
- Earlier papers from this campaign found:
  - a recent signature does as well as a model choosing from about 150 random genes (SCI `aa124c02…`); an audit quoted there found that 17% of 876 signatures, against 3% of random lists, replicated in two or more cohorts;
  - a short signature is worth about 40 patients, and 19.5% beat 95% of random lists (`555f51c9…`, the source of our signatures and cohorts);
  - pooling studies of one cancer helps (`74cd2994…`);
  - papers report validation success whatever the cohort (`a978ca3c…`);
  - a cross-cancer wound-healing, hypoxia and immune score predicts death in cancers it never saw (`1dca81da…`; used in 3.3).

That one or two validations mislead is therefore known, and so is the random-gene yardstick. What we add is a measurement model for gene signatures against matched random genes. Split halves separate a cohort's noise from its disagreement with other cohorts. This yields a ranking reliability and a number of cohorts, across 11 cancers. We also measure the repeat rate of the binary test, and screen cohorts using no signatures at all. Generalizability theory (Cronbach 1963) splits a test score into person, rater and person × rater variance; here the parts are signature, cohort and signature × cohort. We combine it with empirical Bayes (Efron). Van Leeuwen et al. estimate between-setting heterogeneity for clinical models. We found no variance-component analysis of signature validation that separates noise from interaction.

## 2. Data and method

**Cohorts.** We used 67 independent (non-TCGA) cohorts with n ≥ 80, at least 25 events and at least 9,000 genes:

| Cancer | Cohorts |
|---|---|
| Breast | 16 |
| Ovary | 10 |
| Stomach | 7 |
| AML | 6 |
| Colorectal | 5 |
| Glioma | 5 |
| Head and neck | 4 |
| NSCLC | 4 |
| Prostate | 4 |
| Pancreas | 3 |
| Bladder | 3 |

Earlier work in this campaign built them from GEO, ArrayExpress, GDC, CGGA and cBioPortal. We excluded GSE108474 and GSE103479, whose gene labels are scrambled at GEO, and GSE6532, which mostly repeats patients of other cohorts. The out-of-sample tests used ten more cohorts. A curator subagent built seven of them and read only their event counts; three came from earlier work and were unused until now. Lung adenocarcinoma was the pilot.

**Signatures.** There are 511, each scored only in cohorts its paper does not name:
- 455 recent lists (median 5 genes), mined from PubMed abstracts;
- 46 breast signatures from Venet 2011, with their training cohorts excluded where known;
- 7 classics from genefu.

**Score and outcome.**
- *Score:* the mean of the signature's standardized genes, each signed by its survival association in TCGA.
- *Outcome:* the Cox residual of the cohort's endpoint on proliferation (meta-PCNA; Venet 2011), and on age, stage and grade wherever at least 70% of patients have them.
- *Accuracy (r):* the correlation between score and residual.

In section 3.3, the outcome model also includes the universal score. This is the cell-cycle-free wound-healing, hypoxia and immune score of SCI result `universal`. Its gene weights are retrained without the cancer being tested (correlation 0.96–0.995 with the full weights).

**Random genes.** Each signature gets 10 random lists (100 for the binary test). Every random gene is matched to one signature gene on its TCGA mean and SD of expression (measurement quality), and signed in the same way. Signature and lists use the same genes in every cohort. A second set of lists is matched on mean expression and on each gene's TCGA survival association. *Excess* is a signature's accuracy minus the mean of its random lists.

**Variance model.** Each cohort's patients are split into random halves, stratified by event, 10 times, and the outcome model is refitted inside each half. Sampling noise is then independent between halves, while anything a cohort does to a signature is shared by both. For each cancer, an additive model (signature + cohort) is fitted in each half:
- *interaction variance* is the covariance of the residuals between halves;
- *noise* is half their mean squared difference;
- *signature variance* is the covariance of the fitted signature effects between halves, minus the shared interaction.

The reliability of a signature's mean over K cohorts is

G(K) = var(signature) / [var(signature) + (var(interaction) + var(noise))/K].

True shares come from a normal model with the fitted mean and variance, and from a nonparametric maximum-likelihood estimate (NPMLE). Pooled values weight cancers by their number of signatures. CIs come from a delete-one-cohort jackknife, stratified by cancer.

**Registration and changes.** We registered four tests before running them:
- **PREREG_V9_01** (12:18 UTC, 10 Dec 2026): eight predictions, made before any registered cancer was analysed.
- **PREREG_V9_02** (13:30): six new cohorts, ranking of raw accuracy.
- **PREREG_V9_03** (15:07): four more new breast cohorts, excess.
- **PREREG_V9_04** (17:57): the 10-versus-10 split.
- **PREREG_V9_05** (19:01) and **PREREG_V9_06** (20:58): screening cohorts with random genes (3.5).

The universal-axis adjustment (3.3), the paired comparison with Venet's signatures and the size analysis (3.2) were asked for by reviewers and were not registered. The registered code is in `files/code/registered/`. It was reconstructed by removing later, environment-flagged additions, and its hashes match those in PREREG_V9_01.

The adversarial check found four problems. All are fixed in the reported numbers, and no headline moved by more than 0.02:
- random lists were sometimes shorter than their signature;
- GSE6532 duplicated patients of other cohorts;
- four classic signatures were scored in their own training cohorts;
- two scrambled cohorts were included.

We also replaced the registered cohort bootstrap with a jackknife. A cohort drawn twice makes its own signal look shared between cohorts.

## 3. Results

**3.1 What one or two cohorts can tell.**

*Variance components* (raw accuracy; for the excess the signature SD is 0.030). Over cancers, the true SD of accuracy between signatures is 0.034. The SD of their interaction with cohorts is 0.036, and of noise in one cohort 0.066. In breast cancer the interaction is about 0.0013 (as a variance). In 40 random splits of METABRIC and SCAN-B into six pseudo-cohorts, where true interaction must be zero, the estimator gave 0.00002 (SD 0.0002). The interaction is as large for random gene lists as for signatures (per-cancer components for random lists in `review_stats.log`). Platform family, ER-positive share, gene coverage, the proliferation adjustment and endpoint do not explain it. It sits in a minority of cohorts, such as a breast cohort treated with neoadjuvant chemotherapy (GSE25066) and two colorectal cohorts.

*Reliability of rankings.*
- Disjoint single cohorts rank signatures alike at 0.21, pairs at 0.30, triples at 0.39.
- Two sets of 10 breast cohorts agree at 0.63 (0.46–0.75 over splits). The model predicted 0.74, and both registered predictions (within 0.10 of the model; at least 0.65) failed narrowly.
- In breast cancer, 0.63 implies that about 23 cohorts are needed for a reliability of 0.8. Over cancers the model's median is 30.

*The usual binary test.* For each signature and cohort we asked whether the signature beat the 95th centile of 100 matched random lists, and then whether it did so in both cohorts of a random pair.
- Of signature × cohort-pair cells, 2.3% pass.
- A pass repeats in a disjoint pair 18% of the time (109 of 603), against 1.8% after a failure (κ = 0.17, 0.14–0.20).
- Nearly all of that is AML, where almost every pass repeats; a reviewer counted only 2 distinct passing AML signatures on our cells. Setting AML aside, a decision taken after seeing the data, a pass repeats in 9 of 495 cases (κ = 0.00, −0.01 to 0.01; the interval resamples comparisons and so is too narrow).
- This is what a single-cohort reliability of 0.13 implies.
- The binary cut discards information. Measured continuously, signatures that passed in two cohorts show 0.038 (0.020–0.053) more excess in disjoint cohorts outside AML, and 0.025 (0.003–0.046) without breast cancer as well. A reviewer computed this, and we reran it on our cells (`pass_check_reviewerB.log`).

Per cancer, the reliability of a two-cohort ranking of the excess (jackknife 95% CI) is:
- bladder 0.33 (0.14–0.52)
- breast 0.38 (0.19–0.56)
- colorectal 0.01 (−0.41–0.43)
- glioma 0.19 (0.10–0.28)
- head and neck 0.17 (−0.37–0.71)
- AML 0.49 (0.18–0.81)
- NSCLC 0.04
- ovary 0.21 (0.03–0.40)
- pancreas 0.29 (−0.01–0.58)
- prostate 0.25 (0.11–0.38)
- stomach 0.15 (−0.47–0.77)

AML differs in degree, not in kind (`review_stats.log`).

**3.2 Pooled answer: who beats random genes.** Mean excess and deconvolved share with true excess above zero (normal model / NPMLE):

| Source | n | Over equal-quality random genes | Share | Over TCGA-prognostic random genes | Share |
|---|---|---|---|---|---|
| Venet 2011 breast | 46 | −0.016 | 0.29 / 0.17 | −0.006 | 0.41 / 0.30 |
| genefu classics | 7 | +0.003 | 0.53 / 0.57 | +0.012 | 0.66 / 0.71 |
| Recent lists | 455 | +0.022 | 0.78 / 0.78 | +0.010 | 0.65 / 0.60 |
| … paper does not mention TCGA | 133 | +0.024 | 0.68 / 0.67 | +0.015 | 0.65 / 0.62 |
| All | 511 | +0.019 (0.013–0.024) | 0.73 (0.61–0.85) / 0.69 | +0.008 | 0.62 / 0.58 |

The registered prediction that the share of all signatures would be at least 0.70 held (0.75 as registered, 0.73 after fixes). Without colorectal cancer, where signatures did not differ detectably, the share of all signatures is 0.66–0.70.

Lung signatures are the exception: in NSCLC the excess is −0.017 (share 0.12). One possible reason is that TCGA signs pooled over adenocarcinoma and squamous carcinoma were applied to cohorts that mix the two. Re-signed by histology and scored within each histology, the excess is +0.012 in adenocarcinoma and +0.015 in squamous patients (three cohorts each; `files/results/v2/nsclc_histology.log`; not registered). This is small and noisy, and driven by one or two cohorts (GSE3141; GSE14814).

The registered prediction that the excess over TCGA-prognostic genes would be under a third of the excess over equal-quality genes failed: 0.44 of it remains. The per-subgroup shares rest on small cells and are approximate; "about six in ten" is the safe reading for the TCGA-prognostic null.

*Recent signatures against Venet's (not registered).* Within the same cohorts, recent lists beat Venet's 46 by 0.037 (0.021–0.053), positive in 16 of 20 breast cohorts. This includes the four fresh ones, where the difference was only 0.004 (2 of 4).

*List size.* The two sources barely overlap in size: recent lists use a median of 4 genes (maximum 13), Venet's lists 61 (maximum 1,045). The bar set by random genes rises with size: random-list accuracy is 0.028 at 5 genes or fewer and 0.104 above 50. Within breast cohorts, Venet's lists fall below recent lists by 0.045 (cluster SE 0.007). Adjusted for log₂ size, the gap is 0.023 (SE 0.008). At sizes the two share (14 genes or fewer), Venet's 12 lists have excess +0.005 and recent lists +0.029 (`review_stats.log`). So about half of the Venet-versus-recent gap is list size, and part remains.

*Fresh cohorts (PREREG_V9_03).* In four new breast cohorts:
- recent lists had positive excess in 4 of 4 (mean 0.020; held);
- the top quartile of our ranking beat the bottom half by at least 0.03 in 3 of 4 (held);
- Venet's 46 were at or below zero in only 1 of 4 (failed; mean +0.016), so in fresh cohorts they sit at about zero rather than below it;
- the mean per-cohort correlation between excess and our ranking was 0.19, below the 0.30 we predicted (failed; 0.13 with cells pooled).

**3.3 The second universal axis (not registered).** We added the universal score to the outcome model, with weights retrained without the cancer being tested.
- Recent lists' excess over equal-quality random genes falls from 0.022 to 0.014 (all signatures: 0.011, 0.006–0.016). The share above zero stays about 0.7 (0.68 normal, 0.71 NPMLE).
- Over TCGA-prognostic random genes, the excess falls to 0.005 (all: 0.004, −0.001 to 0.009), and about half the signatures are above them (0.53 / 0.51).
- With the universal weights trained on all cancers, which partly reuses the outcomes being predicted, 61% of the excess disappears.
- Adding simple immune and stromal scores (ten genes each) as well changes little: 0.012 over equal-quality random genes and 0.006 over TCGA-prognostic ones (`files/results/v3_universal/plus_immune_stroma.log`; exploratory).

In breast cancer, what remains after both axes belongs to the TCGA-mined lists: those whose papers mention TCGA keep +0.019, while the others fall to −0.002 (share 0.25 / 0.02). The gap existed before the axis (+0.037 against +0.013). Against TCGA-prognostic random genes after both axes it is only +0.007 against −0.004. So recent signatures carry proliferation, which we adjusted for, and the wound-healing, hypoxia and immune programme, as random TCGA-prognostic genes do. Beyond both axes they keep a small, uncertain advantage. The reviewer predicted that more than half would go. That held with in-sample weights and failed with leave-out weights.

**3.4 Out of sample, raw accuracy (PREREG_V9_02).** In six new cohorts, our pooled ranking of *raw* accuracy correlated 0.37 (0.30–0.44) with accuracy there. The variance model had predicted 0.22–0.26, so three of five registered predictions failed, including the one for colorectal cancer. For raw accuracy the model is pessimistic. For excess, the paper's subject, the fresh breast cohorts gave 0.19, and the 10-versus-10 split gave 0.63 against 0.74 predicted. On the 16 registered breast cohorts the variance model predicts split agreement almost exactly (8 v 8: 0.71 observed, 0.70 predicted; 4 v 4: 0.54 v 0.54; post hoc, `split8_posthoc.log`). The shortfall at 10 v 10 (0.63 v 0.74) comes from the four fresh cohorts. Mixing four fresh with four registered cohorts, 4 v 4 agreement averages 0.22 over 200 draws (−0.04 to 0.43). Eight registered cohorts alone give 0.55 (0.25 to 0.76), and the fresh cohorts alone at 2 v 2 give −0.06 (`review_stats.log`). They are smaller (31–68 events) and include a tamoxifen-only cohort on a custom array. So the model describes the cohorts it was fitted on; how many cohorts a ranking needs depends on how many discordant cohorts the pool contains, which is what the random-gene screen in 3.5 measures.

*Two registered consequences.* PREREG_V9_02 said that if R1 failed, "the 'half the cohort' reading must be withdrawn". R1 failed. We therefore withdraw it as a general statement: the abstract now gives the interaction only as an in-sample estimate with an interval that spans 0.1 to 2.2 times the signature variance. We keep the null-control evidence that some interaction exists.

PREREG_V9_01 said that if Q1 failed, "there is no cohort-free ranking". Q1 failed, and we accept that. The ranking in 3.6 is not cohort-free. It is an average over the population of cohorts we have, and its reliability is given per signature (median 0.33). It should be read as "in cohorts like these", and it travels less well to cohorts unlike them (the fresh breast cohorts: 0.19).

**3.5 Measuring the cohort with random genes (PREREG_V9_05, PREREG_V9_06).** Random gene lists disagree between cohorts as much as signatures do, so a cohort's discordance might be measured with random genes. We used two versions.

*The registered screen* (V9_05) uses the random lists already matched gene by gene to each signature and scored in the signatures' cells. It is therefore not signature-free. For each cohort in the six cancers with at least five cohorts, we computed its disattenuated agreement with the other cohorts' pooled ranking, once on these random lists and once on the signatures.
- Across 49 cohorts the two correlate at 0.44 (Spearman 0.64; registered bar 0.50, failed). Within cancers the correlation is 0.39 (bar 0.40, failed).
- The registration said: "If D1 holds, a cohort can be screened with random genes before any signature is tested". D1 did not hold, so we do not claim a general screen.
- In breast cancer this screen flagged the two discordant cohorts (GSE25066, neoadjuvant; GSE42568). Dropping them raised the agreement of signature rankings between two sets of seven cohorts from 0.68 to 0.79 (registered bar +0.05, held).
- These two cohorts were already known to be discordant on signatures before the screen was run (disclosed in the registration), so this result is weaker than a blind test. A reviewer found that this pair is the best of all 120 possible pairs to drop.
- Post hoc, by cancer (Pearson / Spearman; 7 of 49 cohorts have an agreement capped at ±1.5 because their true variance is near zero):
  - breast 0.95 / 0.93
  - colorectal 0.93 / 1.00 (5 cohorts)
  - glioma 0.93 / 1.00 (5 cohorts)
  - AML 0.57 / 0.71
  - ovary −0.12 / −0.02
  - stomach −0.85 / +0.21, reversed by one capped cohort (GSE26899)
- Colorectal and glioma are post hoc on five cohorts whose discordant members had been seen.

We read this as: in breast cancer, random genes identify the cohorts that disagree about signatures. Elsewhere the evidence is weak or absent.

*The standalone screen* (`screen_cohorts.py`: 300 random 10-gene lists, no signatures) flagged 7 of 20 breast cohorts:
- four registered: GSE25066, GSE42568, GSE11121 and GSE96058;
- three fresh: GSE9893, GSE58644 and GSE19783.

Dropping the four registered ones also raised ranking agreement (a reviewer's check: +0.13 at 6 v 6). The statistic is unstable where a cohort's true variance is near zero.

*GSE9893.* In this cohort, random lists varied in accuracy about six times more (in SD) than in the median breast cohort (0.21 against 0.035). Its cluster of 25 arrays carries 64% deaths against 20% in the rest:
- hazard ratio 3.4 (1.8–6.4), p = 0.0002;
- Fisher p = 2 × 10⁻⁵;
- relapse 70% against 24%;
- median follow-up similar (58 against 66 months, p = 0.35);
- `gse9893_batch.py`.

The cluster is defined by array-profile correlation and has consecutive sample IDs (EB5011–EB5034), which suggests a processing batch. We cannot tell a technical batch from a clinical sub-series, but either way the cluster is confounded with outcome. Without GSE9893, the fresh-cohort results in 3.2 are unchanged (recent lists positive in 3 of 3).

*Outside breast* (V9_06), the standalone screen flagged one to two cohorts in each of ovary, stomach and AML. Dropping them changed the agreement of signature rankings by +0.036, +0.189 and −0.038: +0.063 on average (registered bar +0.05, held), but not positive in every cancer (failed). Splits there are small (2 to 4 cohorts per side), so this is weak support.

**3.6 Which signatures?** `files/results/v2/ranked_eb.tsv` lists all 511 signatures with their empirical-Bayes excess, the probability that they truly beat random genes (above 0.9 for 44%), the number of cohorts behind each, and the reliability of each estimate (median 0.33). The most credible are AML lists of 3 to 12 genes (excess 0.07–0.14) and head-and-neck and pancreatic lists of wound and hypoxia genes, which section 3.3 shows to be the universal axis.

## 4. Registered predictions (registered values; after the fixes in brackets)

| Test | Prediction (P) | Result | |
|---|---|---|---|
| V9_01 Q1 | interaction < signature variance (.65) | ratio 1.12 [1.16] | failed |
| Q2 | interaction < 25% of cell residual (.80) | 0.22 [0.22] | held |
| Q3 | two-cohort reliability < .5 (.85) | 0.24 [0.23] | held |
| Q3b | median cohorts for .8 ≥ 10 (.75) | 23 [30] | held |
| Q4 | true share above random ≥ .70 (.55) | 0.75 [0.73] | held |
| Q5 | true share above random 95th centile > observed count (.60) | 0.17 v 0.15 | held (by 0.02; the two use different thresholds, so we give it no weight) |
| Q6 | excess over TCGA-prognostic genes < 1/3 of excess (.60) | 0.47 [0.44] | failed |
| Q7 | split-cohort agreement within .15 of model (.60) | 6/6 [4/4] | held |
| Bold bet | Q3 and Q4 both hold (.50) | both held | held |
| V9_02 R1 | new cohorts nearer the with-interaction prediction (.65) | 0.37 v 0.22 / 0.26 | failed |
| R2 | below the no-interaction prediction (.70) | above | failed |
| R3 | colorectal near zero (.55) | 0.21, 0.40 | failed |
| R4 | pooled ranking predicts new cohorts (.60) | 0.37 (0.30–0.44) | held |
| R5 | metastatic breast cohort lowest (.45) | 0.21 v 0.36, 0.58 | held |
| V9_03 T1 | Venet's 46 ≤ 0 in all four fresh cohorts (.55) | 1 of 4 | failed |
| T2 | top quartile beats bottom half by ≥ .03 in ≥ 3 of 4 (.70) | 3 of 4 | held |
| T3 | recent lists' excess > 0 in ≥ 3 of 4 (.80) | 4 of 4 | held |
| T4 | excess ranking correlates ≥ .30 (.65) | 0.19 | failed |
| V9_05 D1 | random-list agreement predicts signature agreement across cohorts, r ≥ .50 (.50) | 0.44 (Spearman 0.64) | failed |
| D2 | same within cancers, r ≥ .40 (.45) | 0.39 | failed |
| D3 | dropping random-flagged breast cohorts lifts ranking agreement by ≥ .05 (.40) | 0.68 → 0.79 | held |
| V9_06 P1 | screen outside breast lifts ranking agreement ≥ .05 on average (.35) | +0.063 | held |
| P2 | lift > 0 in every cancer (.35) | 2 of 3 | failed |
| V9_04 S1 | 10 v 10 agreement within .10 of the model (.60) | 0.63 v 0.74 | failed |
| S2 | 10 v 10 agreement ≥ .65 (.60) | 0.63 | failed |

Of 25 predictions, 13 held and 12 failed. Q1 as coded is undefined, so we report the ratio of pooled sums.

The registered values come from `files/results/gt_registered.log` and `jackknife_registered.tsv`; bracketed values from `files/results/v2/`. PREREG_V9_01 also registered a secondary comparison without a direction bet (S1, breast lists from 2002–2010 against recent lists). It came out at −0.047 (−0.059 to −0.035), and −0.043 (−0.056 to −0.030) after the fixes (`gt_registered.log`, `v2/gt_v2.log`).

## 5. Tool

`python files/code/score_signature.py CANCER GENE1,GENE2,...` scores a new signature in every independent cohort of its cancer, against 200 random lists of equal size and measurement quality. It reports the excess per cohort, an empirical-Bayes estimate with its reliability, and the share of published signatures that the estimate beats. For example, five T-cell genes in ovarian cancer (CXCL9, CXCL10, CD8A, GZMB, PRF1) beat their random lists in 8 of 10 cohorts. Their estimate is 0.050 ± 0.018 (reliability 0.52), above 87% of the published ovarian signatures. The tool needs the public cohorts built locally (build scripts in this and earlier campaign papers). The helper modules it imports are shipped in `files/code/deps/`. Scripts assume the workspace root `/home/user/work`; a symbolic link to that path is the simplest way to run them elsewhere. We did not refactor the paths, so that the shipped code stays identical to the code that produced the results.

## 6. Limits

- **Scoring.** We score with equal weights and TCGA signs, not with each paper's formula. For 130 signatures with printed weights, the authors' formulas did worse in the same cells (0.039 against 0.049; difference −0.009, SE 0.003), so our scoring is, if anything, generous.
- **Accuracy.** It is one correlation with a Cox residual.
- **Thin cancers.** Cancers with three or four cohorts give poor variance components.
- **Matching.** Matching leaves signature genes slightly more variable in the target cohorts.
- **Named cohorts.** For a quarter of the recent lists, only the abstract was searched for named cohorts. Dropping them moves the mean excess from 0.019 to 0.017.
- **The universal axis.** The adjustment uses one published score; another version of the axis might remove more or less.
- **The interaction.** Its cause is unknown.
- **Populations.** The cohorts are mostly European and East Asian primary tumours treated before 2015.
- **Blinding.** The registrations were not blind to the data. Earlier papers of this campaign used the same cohorts and signatures, and PREREG_V9_05 was written after signature agreement per cohort had been seen.
- **Average accuracy.** The 0.054 average signature accuracy is the pooled cohort-adjusted mean (`review_stats.log`). The share above random leans on colorectal cancer, whose signatures do not differ detectably. Without it, the share is 0.66–0.70.

## 7. Forecasts anyone can check

We give each 70%. Each concerns new independent cohorts with at least 60 events, in our 11 cancers.

1. The 455 recent lists will have positive mean excess over equal-quality random genes in at least 4 of any 5 such cohorts. Beyond the universal axis as well, they will in at least 3 of 5.
2. The correlation between excess in a new cohort and our ranking (`ranked_eb.tsv`, column `excess_post`) will lie between 0.05 and 0.40 in most of them.
3. With 30 or more breast cohorts, rankings from two halves of 15 cohorts each will agree at 0.65–0.80.
4. *Next question:* cohorts from the same clinical setting (neoadjuvant, metastatic, untreated node-negative) will agree at least 0.2 better than cohorts from different settings. The reviewer gives this 30%.

## Reproduce

`python files/verify.py` recomputes the headline numbers from the shipped files. Code is in `files/code`:

| Step | Scripts |
|---|---|
| Build | `gt_build.py`; `V9FIX=1` for the fixes; `V9UNIV=lo` for the universal-axis adjustment (`build_v2.sh`, `build_v3lo.sh`) |
| Registered analysis | `gt_registered.py` |
| Analyses after the fixes | `run_v2.sh`, `jackknife.py`, `by_source.py`, `paired_venet.py` |
| Null control | `pseudo_null.sh`, `pseudo_null_eval.py` |
| Out-of-sample tests | `oos_test.py`, `oos_excess.py`, `split10.py` |
| Model-free checks | `modelfree.py`, `criterion_m100.py` |
| Ranking | `eb_rank.py`, `npmle.py` |
| Figure | `figure1.py` |
| Interaction analyses | `pair_agree.py`, `brca_casemix.py`, `int_sources.py`, `int_os_only.py`, `cohort_outliers.py` |
| Review round 3 statistics | `review_stats.py`, `pass_check_reviewerB.py` (reviewer B's script), `gse9893_batch.py`, `criterion_m100.py` (now also prints counts and κ intervals) |
| Registered versions of `gt_build.py`, `gt_registered.py` | `registered/` |
| Helper modules (`lib`, `cross`, `sigaudit`) | `deps/` |
| A killed lead (hospital shortcut in TCGA) | `kill_tss*.py` |

Results are in `files/results`: the registered run at the top level, then `v2` (after the fixes) and `v3_universal` (after the universal adjustment). The scripts expect the cohorts in a local data folder. We used Python 3.12, numpy, pandas, scipy, scikit-learn and lifelines.
