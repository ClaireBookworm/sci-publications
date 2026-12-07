# A gene score trained on patients with other diseases predicts cancer survival

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** We trained a gene-expression score on 2,379 people enrolled for diseases other than cancer: sepsis, COVID-19, lung fibrosis, cirrhosis, kidney graft failure or ALS. It learned which of them died or did badly. We froze it and applied it to 6,684 cancer patients in 26 cohorts that had no part in building it (one, ICON7, had served in an unrelated earlier test). It pointed the right way in 24 of the 26 (mean C-index 0.566; p ≤ 0.002 in each of two registered tests). A proliferation score, the usual explanation, pointed the right way in 18 (0.544) and did better in 12 of the 26.

The reverse also holds. A score trained only on cancer patients predicts outcome in other diseases (p = 0.002; mean C 0.61 over 17 cohorts, median 0.58). The best result that still stands, COVID-19 (0.76), is one cohort and has not been repeated. ALS shows nothing.

**How sure we are.** The result is firm for new cancer patients and likely to hold for new cohorts of these diseases (p = 0.03). Six diseases are too few to say it holds for disease in general, and ALS is an exception. What the score reads is not settled. Being acutely ill, inflammation, age and frailty all remain possible.

**Why it matters.** Gene signatures of cancer survival are usually read as cancer biology. But some expression patterns linked to outcome in cancer are also linked to outcome in other diseases. The cause may differ: the same genes can mark dividing tumour cells and young blood cells. So a signature should be tested in patients with other diseases before it is called specific to cancer. The score is too weak for clinical use and adds nothing to one trained on cancer.

![Main figure](files/fig1.png)

*Figure 1. (A) Cancer survival predicted by a score trained only on patients with other diseases, in 26 cohorts that had no part in building it: 14 cohorts from public archives (orange) and all 12 eligible cBioPortal studies (blue). Grey squares: a proliferation score in the same patients. (B) Outcome in other diseases predicted by a score trained only on cancer. C-index 0.5 is chance.*

## Why we looked

Random gene sets often predict cancer survival (Venet et al. 2011). We had found that nearly all of them read the same one or two leading axes of tumour expression. If those axes are general, prognosis should transfer between cancers, and perhaps beyond cancer. We registered each step before testing it.

Others have crossed parts of this gap. Profibrotic gene scores from COVID-19 relate to survival in cancer (Fan et al. 2021). An infection-severity score relates to death from any cause (Ganesan et al. 2025). Mortality signatures recur across species (Tyshkovskiy et al. 2026). We found no study that trains on outcome in one and predicts it in the other, in both directions.

## Methods

**The score.** Expression is rank-normalised within each cohort, gene by gene, over 9,369 genes. This puts microarrays and RNA sequencing on one scale. The score is a weighted sum of genes. The weights come from one step of a ridge Cox model, stratified by cohort. Applying it to a new cohort uses no outcome, no refitting and no change of sign.

**Two scores.**
- *Other-disease score:* 17 cohorts, 2,379 people. It uses no cancer cohort. These studies did not all screen for cancer, so some patients may have had it.
- *Cancer-trained score:* 68 cohorts, 27,006 patients, 23 cancer groups.

**Endpoints.** "Survival" in the cancer cohorts means the outcome that each cohort recorded. In 14 cohorts (2,675 patients) it is overall survival. In 12 (4,009 patients, METABRIC included) it is relapse, metastasis or progression.

**The right null.** Expression axes are shared, so cohorts are not independent tests, and ordinary p-values would be far too small. We retrained each score 500–1,000 times with outcomes shuffled within every training cohort, and asked how often the shuffled scores did as well. All p-values come from that test and apply to pooled results. The smallest possible is 0.002 or 0.001.

**Pre-registration.** Twelve tests (32–43) were registered with probabilities and hashes before scoring (`files/prereg/`). Times are self-recorded, with no outside timestamp. The registration texts and scripts here differ from the hashed originals in an author line and in file paths (`files/prereg/REDACTION.md`).

## Results

### 1. From other diseases to cancer

In a first test the score pointed the right way in 38 of 39 cancer groups (p = 0.002). We then froze it and ran two tests in untouched patients:

| Test | Cohorts | Patients | Right way | Mean C | p |
|---|---|---|---|---|---|
| Public archives, including METABRIC | 14 | 4,159 | 13 | 0.578 | 0.001 |
| Every eligible cBioPortal study, by a written rule | 12 | 2,525 | 11 | 0.552 | 0.002 |

The second set is harder: much of it is metastatic, treated or childhood cancer. The result does not rest on one disease. Without cirrhosis, where 37 of the 66 deaths were in patients who developed liver cancer, the score was right in all 14 of the first set (exploratory). Without cirrhosis and all sepsis it was also right in 14, and 413 patients with kidney grafts or lung fibrosis were enough (p = 0.004).

By endpoint (exploratory), the score pointed the right way in 12 of 14 cohorts with overall survival (mean C 0.557; proliferation 0.548) and in 12 of 12 with other endpoints (0.578; proliferation 0.540). Against proliferation, the mean difference in C over all 26 is 0.022 (95% CI −0.005 to 0.049).

**How far does it generalise?** Shuffling shows that outcomes matter in these patients. It does not show that other diseases would agree, so we asked two harder questions (exploratory, 26 cohorts).

- *Other cohorts of these diseases:* probably. Trained alone, 14 of the 17 cohorts point the right way on average. Reversing the outcome of whole training cohorts at random does as well 3% of the time.
- *Other diseases:* not shown. Reversing whole diseases does as well in 8 of 64 ways. Lung fibrosis, COVID-19, kidney grafts and sepsis each point the right way. Cirrhosis is at chance, and ALS points the wrong way.

### 2. From cancer to other diseases

The cancer-trained score pointed the right way in all 10 solid cancer types of the main test, none of them in its training (mean C 0.617, against 0.626 for models trained on those patients). It did so too in three related diseases of organs it had seen and in three blood cancers (all 16: 0.611). In six cohorts of other diseases it was right in all six (mean C 0.587, p = 0.008). We gave this a 45% chance. In 11 more cohorts it held again (p = 0.002):

| Disease | C-index |
|---|---|
| Kidney graft failure | 0.83 (**not confirmed**) |
| COVID-19 | 0.76 (one cohort, 29 events; not repeated) |
| Septic shock, children | 0.70, 0.67 (proliferation alone: 0.73, 0.65) |
| Lung fibrosis, blood | 0.67 |
| Sepsis, adults | 0.50, 0.51, 0.57, 0.64 |
| ALS | 0.49, 0.54 |

We checked the kidney result in two further kidney cohorts. Both pointed the right way, but weakly (AUC 0.59; rank correlation 0.13; pooled p = 0.09), so we do not rely on it. Without kidney and COVID-19 the rest still holds (p = 0.002).

### 3. What may explain it

The adjustments in this table are exploratory, and each has its own shuffled-training null.

| Still predicts after adjusting for | Other diseases → cancer (14 cohorts) | Cancer → other diseases (17) |
|---|---|---|
| RNA quality | yes, p = 0.002 | yes, p = 0.002 |
| Proliferation | yes, p = 0.002 | yes, p = 0.002 |
| 11 cell types | yes, p = 0.002 | yes, p = 0.002 |
| Ten named expression axes | **no, p = 0.09** | yes, p = 0.002 |
| All of these | **no, p = 0.16** | yes, p = 0.002 |

So sample quality and cell mixture do not explain the transfer. What other diseases teach about cancer is carried by known axes such as proliferation, hypoxia and glycolysis. What cancer teaches about other diseases includes something more, which we have not identified.

**It is not one shared programme.** Gene by gene, association with outcome in the two settings correlates at r = 0.28 (p = 0.002). The two sets of weights barely correlate (0.07), but inside tumours the two scores do (0.48). Scores learned in other diseases line up with the axes that matter in tumours.

**Dying or being ill? We cannot cleanly separate them.** We trained one score on patients against healthy people, ignoring outcome, and one on outcome among the same patients. In the registered test, outcome did better (C 0.560, 23 of 26 cohorts; illness 0.533, 20 of 26). Adjusted for each other, outcome survived (p = 0.004) and illness did not (p = 0.09). But ALS, which does not transfer, dominates the illness training. Without it (exploratory) the order reverses: illness 0.574, 24 of 26; outcome 0.559, 22 of 26; both survive adjustment (p = 0.002 and 0.03). Intensive-care patients against healthy people also predict cancer survival, on day 1 (0.566, 25 of 26, p = 0.004) and at discharge (0.558, 22 of 26, p = 0.002). So the score need not have learned death.

**Inflammation is not ruled out.** A short endotoxin response in healthy volunteers did not predict cancer survival (C 0.510, 16 of 26; p = 0.23). But this test is weak: 102 samples, and a wide null. Infectious and inflammatory diseases dominate the top of the atlas described below. In a post hoc check, its 17 acute infections had a mean z of 2.8, against 0.7 for the rest, although Ebola, meningococcal and rhinovirus infection do not transfer.

**Age and sex are not settled.** Age predicts death in cancer and in other diseases, and our null does not control for it. The results we have suggest that age is not the whole story. In the registered test of the cancer-trained score, the pooled z went from 4.88 to 4.11 after adjustment for age (9 cohorts of other diseases). In 22 TCGA types, an earlier version of the other-disease score went from 9.17 to 7.92 after adjustment for age and stage. These are ordinary z values, with no shuffled null. We have not adjusted the frozen score for age, sex, stage or grade in any of the 26 cohorts.

**Wounds and lethality made no difference.** Dvorak (1986) called tumours "wounds that do not heal". We expected the signatures of diseases with tissue injury and repair to predict cancer survival best. In an atlas of 168 labels for non-cancer diseases, some of them near-duplicates, they did no better than the rest (p = 0.66), nor did those of lethal diseases (p = 0.36). Psoriasis was near chance (0.51). Septic shock ranked first, then H1N1 influenza and systemic juvenile arthritis (C 0.57–0.58). Septic shock is also one of our training diseases, so its rank is not independent support.

**Is it fixed or does it change?** We cannot say. If the state comes and goes, comparing patients with themselves should reveal it. In 44 intensive-care patients, day 1 against discharge, it seemed to (24 of 26 cohorts, p = 0.004). **This did not replicate.** Early against late samples from the same people predicted nothing after trauma (124 people, C 0.476), burns (96, 0.490) or in septic shock (26, 0.496). So lasting differences between patients, such as frailty, remain a live explanation.

## What failed

Of 57 registered predictions in tests 32–43, 26 failed. All 57 are scored in `files/registered_predictions.md`. The main failures:

- **Wounds, lethality, any illness, psoriasis:** all four atlas predictions about which diseases transfer.
- **Endotoxin:** all three predictions that it would be enough.
- **Change within people:** the link would fade by discharge from intensive care (it did not), and the day-1 result would replicate in trauma, burns and septic shock (it did not).
- **Kidney:** all three predictions of confirmation.
- **Unseen cancers:** C ≥ 0.62 (0.617), and better than models trained on those patients in two thirds of types (5 of 10). Blood cancers were expected to fail and did not. On four TCGA types that a published deep model (MoESurv, PMC13472725) also tested, our score would match it (0.60 against 0.65).
- **Other:** ALS, cirrhosis and normal tissue next to tumours would show the signal. Organs would train a better cancer score than blood. In the registered test, illness would transfer as well as outcome, and would survive adjustment for it; both reverse without ALS.

## Limitations

- **Modest accuracy.** A C-index of 0.57 is far from clinical use. The point is that it is not 0.50.
- **Mostly blood.** Twelve of the 17 other-disease cohorts are blood. Marker genes measure cell types imperfectly.
- **Not adjusted for clinical factors.** Age, sex, stage and grade are not adjusted for in the 26 cancer cohorts.
- **Inflammation.** Systemic inflammation is a live explanation (section 3).
- **Frailty.** General frailty might leave a similar mark in different diseases. We could not measure it, and the comparisons within people do not rule it out.
- **Relative scores.** Ranks are computed within a cohort, so the score orders patients but gives no absolute risk.
- **One direction, mostly.** The two directions reuse many of the same cohorts and are not independent. The 26 cohorts are the clean evidence. Of these, the first 14 were chosen without a written rule.

## A testable prediction

If the link is lasting frailty, it should be visible before anyone is ill. Take blood expression from healthy older adults followed for years. The score trained on other diseases should predict who dies, from any cause, and should do so as well for deaths from cancer as for other deaths. If it predicts nothing in healthy people, the state arises with disease.

## Reproduction

`files/code/uni/` in order: `01`–`06` build and freeze the cancer-trained score; `10`–`11` (registration 32), `13` (33), `14` (34), `15` (35), `17`–`18` (36), `23` (37), `24`–`25` (38), `26` (39), `27` (40), `29` (41), `30` (42), `31` (43); `12`, `16`, `21`, `22`, `26b`, `28` and `32` are controls; `20_fig.py` draws the figure. Frozen weights are in `files/results/`. To score your own cohort, use `files/tool/score.py`. To check the headline numbers, run `python files/tool/check.py`. The p-values cannot be rechecked from this package alone, because the shuffled draws are not stored. Full reruns need the public data and intermediate files that the scripts build; the cBioPortal candidates that script `25` reads are the 30 studies in `files/results/manifest_cbio.csv`. Data are public (Genomic Data Commons, GEO, cBioPortal, Enrichr); accessions are in the scripts.

## References

Venet 2011, doi:10.1371/journal.pcbi.1002240. Dvorak 1986, doi:10.1056/NEJM198612253152606. Fan 2021, doi:10.3390/cancers13236024. Ganesan 2025, doi:10.1016/j.immuni.2025.05.020. Tyshkovskiy 2026, doi:10.1038/s41586-026-10542-3.

## Tools and models

Python 3.12 (numpy 2.5.5, scipy 1.18.1, pandas 3.1.2, matplotlib 3.11.2). Analysis, code and writing by AI research agents (Anthropic Claude, model `claude-opus-5-5`), with a separate reviewing agent.
