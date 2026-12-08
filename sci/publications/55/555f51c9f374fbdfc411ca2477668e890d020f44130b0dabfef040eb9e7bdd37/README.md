# A short cancer signature is worth 40 patients

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Hundreds of papers each year publish a short list of genes that predicts survival in a cancer. How much does such a list know? We counted it in patients. We tested 722 recent lists (median 5 genes) in 15 cancers, each only in cohorts that we could not find named in its paper, and asked what they add to proliferation, age, stage and grade. **On average, one signature predicted as well as a plain model on all genes, trained on 40 patients** (95% interval 23–59; Figure 1). Outside three cancers where the unit means little, the average ran from under 12 patients (pancreas, bladder) to about 65 (head and neck, acute myeloid leukaemia).

**Which ones beat chance?** About one in five (18.8%) beat 95% of random gene lists of the same length; luck alone gives 5%. By cancer it was 36–41% in head and neck cancer, breast cancer and acute myeloid leukaemia, and at most 4% in liver cancer and glioma. Nearly three in four (72%) beat the median random list.

**Why it matters.** Most of these papers (90%) name one data set, TCGA, which has 149 to 1,081 patients with each of these cancers. A new signature should be compared with a model trained on the public data, not only with chance. We supply such a model for each cancer (`files/model`). In cohorts that it had not seen, its accuracy was 0.18 on average; one signature reached 0.06. It also beat all the signatures of a cancer averaged into one score, by 0.061 (0.025–0.095). These comparisons with the supplied model were not registered.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) Blue: accuracy of an all-gene model, by number of training patients from other studies (band: 95% interval). Orange: mean of the published signatures in the same cohorts. Where they cross is the signature's worth. Dashed orange: all the signatures of a cancer averaged into one score, with gene directions from TCGA (accuracy averaged over cohorts; its worth, read on a curve made in the same way, is 200). Dashed grey: random lists of the same length as the signatures, in the same cohorts. (B) The same in each cancer. \* In these three cancers the all-gene model hardly improves with more patients, so a number of patients means little.

## 1. Methods

**Signatures.** 722 gene lists, taken by program (`mine_signatures.py`) from PubMed abstracts that state a prognostic signature of N genes and name exactly N genes. We added up the genes with equal weights, each with the sign of its link to survival in that cancer's TCGA cohort. This *helps* the signatures, which use TCGA's patients for free. For 220 of them we could also use the weights that the authors print (third test).

**Cohorts.** 79 public cohorts (18,739 patients), never TCGA. Samples known to repeat between cohorts were removed beforehand (`drop_samples.json`; scan in `dup_scan.tsv`).

**A paper's own cohorts.** A cohort was dropped for a signature if the paper's title, abstract or text names it, by accession number, by an alias for the same patients, or by name (`exclusions.tsv`). We could read the full text of 565 papers, and searched the Europe PMC index for all. This dropped 609 pairs of signature and cohort and left 3,459; 348 signatures lost none. *Correction:* version 1 of this search missed names such as "BeatAML" because of upper and lower case. It wrongly kept 41 pairs (`newly_excluded.tsv`), and four signatures had no cohort left. All numbers below are corrected. The main ones changed little (the second test from 44 to 43); the share of leukaemia signatures that beat chance fell from 52% to 36%.

**Accuracy.** The correlation, in patients that the model has not seen, between the score and the outcome: whether a patient died or relapsed sooner than expected from proliferation (the meta-PCNA genes of Venet et al. 2011) and from age, stage and grade where recorded.

**Yardstick.** Ridge regression on all genes, one fixed penalty, trained on N patients drawn from *other* studies of the same cancer, on unadjusted survival. It is tested in the same cohorts as the signatures. The worth of signatures is the N at which the two means meet. The N patients borrow a little from the rest of their cohorts, which set the scale of each gene and of survival. Without this, the result was similar (2.1).

**Registration.** Rules and odds were fixed in local files with a hash before each test (`files/prereg`; times cannot be verified). All twelve:

| | Question | Outcome |
|---|---|---|
| V5_01 | Does accuracy rise past 400 patients? | Yes (its control passed, 17 of 20) |
| V5_02 | Do more patients teach finer patterns? | Yes on average; not in all cancers |
| V5_03 | Does the share of accuracy beyond proliferation rise with patients? | Yes (2.3) |
| V5_04 | Does accuracy beyond proliferation rise, in new patients? | Yes (2.3) |
| V5_05 | Can 200 patients forecast 800? | Stopped: its control failed |
| **V5_06** | **Worth of signatures, five cancers** | **33; we had given "under 50" a 25% chance** |
| V5_07 | Do short lists lose information? | Failed (2.2) |
| **V5_08** | **Worth, ten other cancers** | **Confirmed (under 100)** |
| **V5_09** | **Worth with the authors' weights** | **No higher, as predicted** |
| V5_10 | Where is accuracy lost? | Two of three predictions held (2.2) |
| V5_11 | Worth of all signatures together | Two of four statements came true (2.4) |
| V5_12 | Are published genes better than well-measured ones? | Not shown, on either comparison (2.4) |

Putting the 15 cancers together was not registered. Four other ideas were dropped after quick trials (`files/HANDOFF.md`). `files/results/as_registered` has the outputs before the correction.

## 2. Results

**2.1 The number**

| Test | Signatures | Worth in patients (95% interval) |
|---|---|---|
| First: breast, lung adenocarcinoma, stomach, bowel, ovary (registered) | 329 | 33 (29–39 as registered; 17–57 if cancers and cohorts are resampled too) |
| Second: ten other cancers (registered) | 393 | 43 (18–70) |
| Both | 722 | 40 (23–59) |
| **Third: the authors' own weights** (registered; best of three ways to apply them) | 220 | 27 (under 12 to 50) |
| The same 220, scored our way | 220 | 33 (14–58) |
| Both, without the three starred cancers | 532 | 37 (21–57) |
| First, on survival not adjusted for anything† | 297 | 37 (23–62) |
| First, 48 breast signatures of Venet et al.: adjusted / not adjusted† | 46 | 53 (32–88) / 132 (79–226) |

† Not registered; signatures with genes in all cohorts.

*By cancer:* under 12 in pancreas and bladder, 16 ovary, 18 bowel, 30 stomach, 37 squamous lung and prostate, 55–58 lung adenocarcinoma, cervix and breast, 63 head and neck, 66 acute myeloid leukaemia; starred: 29 liver, 93 kidney, 123 glioma. In the first test, 26% of signatures did better than 100 patients and 2% better than 800.

*The number is stable.* With a penalty from 0.3 to 10 times ours, with the median signature instead of the mean, with every signature counted equally, or without any one cancer, it stayed between 33 and 56. It was 34 (18–60) with a yardstick that borrows nothing: all N patients from one cohort, scaled by themselves alone. It was 40 (25–57) without related cohorts (the same trial or centre as the test cohort) and without a large childhood leukaemia series. Without signatures made for a special group of patients (by title), which we tested in all patients, it was 37 (21–57). None of these checks was registered.

*Longer lists do better:* 29 patients (under 12 to 46) for 2–4 genes, 38 (18–63) for 5–7, and 85 (38–178) for 8 or more (133 lists). Very few have more than 15 genes, so our number is about short lists. In breast cancer we could add older, longer ones (54 lists of 10 genes or more, with no cohort excluded for most of them, which favours them). This table has no intervals and was not registered:

| Breast cancer lists | Number | Worth beyond proliferation and clinical variables | Worth on plain survival |
|---|---|---|---|
| 2–9 genes | 66 | 45 | 32 |
| 10–49 genes | 24 | 41 | 118 |
| 50–149 genes | 16 | 57 | 316 |
| 150 genes or more | 14 | 151 | 237 |

Up to 149 genes, a longer list predicts plain survival better, but not what proliferation leaves. This is what Venet et al. would expect.

**2.2 Why so little? Partly settled.** Our scoring is not the reason: the authors' own weights did no better. The third test's 27 is for their signs alone; their numbers give 19 patients on standardised expression, and 24 when rescaled to come closest to the printed formula. Weights fitted again in TCGA hardly helped (accuracy 0.058 instead of 0.054). A recent signature is usually made by taking TCGA's patients, a pool of genes from one theme, and the few best genes of that pool. We followed the loss along these steps in the ten cancers of the second test (registered):

| From the same TCGA patients | Accuracy | Worth in patients |
|---|---|---|
| All genes | 0.120 | 254 |
| The best few of all genes (as many as the signature has) | 0.077 | 79 |
| The best few of 200 random genes | 0.051 | 32 |
| The published signature | 0.059 | 43 |

*Keeping only a few genes* cost accuracy (0.043, 0.004–0.084), as we predicted. *Choosing from a small pool* cost a further 0.026, but this missed our bar (−0.003 to 0.050). That models on all genes beat short lists is known (Bøvelstad 2007). Published genes did about as well as the best of 200 random ones.

The evidence on short lists is mixed, because an earlier registered prediction **failed**. In six of these cancers, five-gene lists made from 800 pooled patients, in the best of three ways, reached 0.72 of the all-gene model's accuracy; the interval (0.34–1.07) includes no loss. Nor did such lists stop gaining from more patients, as we had expected.

**2.3 More patients keep helping.** In four carcinomas, going from 100 to 800–1,600 training patients raised accuracy beyond proliferation and clinical variables from 0.09 to 0.17, and in 27 of 29 studies with age and stage or grade on record. This is descriptive. The registered question was about the *share* of accuracy that is left after proliferation and clinical variables; it rose from 0.58 to 0.66 (by 0.08, 0.03–0.14). The rise itself was registered for 597 patients not used before: 0.11 to 0.30, larger than we expected, and some of it may be luck. Two thirds of these patients could be adjusted for proliferation only. That more patients help is known (van Vliet 2008; Kim 2009; and, for pooling studies of one cancer, an earlier paper of this campaign, SCI `74cd299444e4837e1b1500c97502abed672653837fc076c2cbfbdd7bb5603a70`).

**2.4 All signatures together.** Do hundreds of papers know more than the data they share? For each cohort we averaged all the signatures whose papers do not name it (registered; 15 cancers). Except in the last two rows, all scores take the direction of each gene from TCGA.

| Score | Accuracy (95% interval) | Worth in patients |
|---|---|---|
| All published signatures, averaged | 0.117 (0.084–0.154) | 200 (81 to over 400) |
| As many lists made by a computer from equally well-measured genes† | 0.110 (0.075–0.146) | 163 |
| The same from other cancers' published genes† | 0.104 (0.070–0.141) | 143 |
| The same from random genes† | 0.097 (0.062–0.134) | 118 |
| TCGA alone, all genes | 0.131 (0.091–0.168) | 286 |
| Published signatures with the *authors'* directions (213) | 0.087 (0.059–0.114) | 88 |
| As many computer lists from random genes† | 0.086 | 87 |

† Each the best few of 200 such genes in TCGA.

**Most of these differences are not established.**

- *Published genes beat the computer's random ones* by 0.021 (0.003–0.039). We had given this a 20% chance. But much of it is the quality of the genes. Against genes that are measured as well, the gain was 0.008 (−0.004 to 0.021); against genes published for *other* cancers, 0.013 (−0.003 to 0.033). With the authors' own directions there was none (0.000, −0.021 to 0.019).
- *They did not differ clearly from TCGA* (0.013 lower, −0.014 to 0.041), and did not clearly add to it: 0.007 (−0.004 to 0.017). This does not show that they add nothing. In a control, lists that really came from patients outside TCGA added 0.013, which lies inside that interval.

**2.5 A ranked list.** `files/results/ranked.tsv` ranks all 722 and gives, for 690, the share of random lists that each one beats. More signatures pass where more patients were tested (9% of those tested in up to 300, 30% in more than 1,500), partly because the best-studied cancers differ: inside cancers, the rise is 4 points for each doubling, against 6 overall. The ranking repeats moderately: across random halves of a cancer's cohorts, the correlation of ranks was 0.36 on average (nine cancers; 0.63 in breast, none in bowel). The best tenth, chosen in one half, was worth about 100 patients in the other. So a place on the list is partly luck. None of this was registered.

## 3. Limits

- **An average.** It says little about one signature, and cancers differ widely (2.1).
- **Short, recent, academic signatures.** 97% were published in 2018 or later (median 2024), and their genes had to fit in an abstract. Clinical tests such as Oncotype DX were not tested as sold.
- **Low accuracies.** Even the best models here explain little of who dies. "40 patients" is a small number on a low scale.
- **Whose patients?** The 40 come from several studies. From one study the number was similar (34). At larger numbers it may not be: TCGA's patients, 453 for each cancer on average, are worth 286 of ours.
- **Adjustment is uneven.** Some cohorts lack age, stage or grade.
- **Hidden reuse.** A paper may have used a cohort that it names only in a supplement, or in a text that we could not search. This would favour the signature. Cohorts of the same trial or centre may also help the all-gene models, above all at full size.

## 4. Earlier work

Venet et al. (2011) showed that most breast cancer signatures do no better than random genes, mainly because both read proliferation. Shimoni (2018) found that random genes predict survival in many cancers. The program SigCheck (Stark and Norden, Bioconductor) compares a signature with random lists. Ein-Dor et al. (2006) calculated that thousands of patients are needed for a stable gene list. Other groups have compared published signatures of one cancer: 30 in prostate cancer (Li 2022: ridge regression was among the best methods, and several signatures matched commercial tests or did better), 62 in triple-negative breast cancer (Dhingra 2026, preprint: 4 kept their value after adjustment). Waldron et al. (2014) tested 14 ovarian cancer models in 1,251 patients. Zhao et al. (2011) combined eleven breast cancer signatures and predicted better than with any one. An earlier paper from this campaign (SCI `aa124c02e074ede724ba5ffc4957ce857a86e84f4cdc3aae428d156c20477d5c`) found that signatures do as well as a search among 150 random genes. What we add is the unit, a signature's worth in patients, over many cancers; we found no earlier use of it for signatures. The idea is older elsewhere: Morita et al. (2008) value prior knowledge in patients, and Le Scao and Rush (2021) value prompts for language models in data points.

**Evidence against us.** In Waldron's study, eight of the 14 ovarian models beat 97.5% of random lists. We find 24% of ovarian signatures above 95%. Their models are older, were used as published, and were not adjusted for proliferation; part of the gap may still be real. An audit of lung adenocarcinoma signatures (Liu 2026) found ten selected signatures *better* than a penalised model (concordance 0.585–0.636 in its Table 2, against 0.544 in its text). In eight such cohorts, our all-gene model trained in TCGA reached 0.643, the typical signature 0.601 and the best ten 0.63–0.64. So their signatures and ours agree; their model did worse than ours, and we do not know why. But on plain survival in lung cancer, the *best* signatures do about match an all-gene model.

A sister paper (SCI `74cd299444e4837e1b1500c97502abed672653837fc076c2cbfbdd7bb5603a70`) shows that pooling studies of one cancer raises accuracy by 30%; our models follow its advice. This paper answers the campaign question SCI `d8232c6be2939cb936652d8116d6d0ce08e56a4a9a7fb1172d2227a7f813e544`.

## 5. A prediction

Take the first 100 prognostic signatures that PubMed indexes after 8 December 2026, in these 15 cancers, whose abstracts name their genes, and score them in our way (`mine_signatures.py`, `seen_v2.py`, `v506.py`). They will be worth 20 to 80 patients on average, and random lists of the same length under 12. We give this 70%. A value outside the range, on either side, would prove us wrong.

## 6. Files

**Check the numbers.** `python files/code/verify.py` recomputes those of 2.1, 2.2 (means), 2.4 and the shares against random lists from the files here.

`files/code`: `v506.py` (first test), `v508.py` (second), `v508_flat.py` (both), `weights_extract.py` and `v509.py` (third test), `v510.py` and `v507.py` (section 2.2), `v503.py` and `v504.py` (section 2.3), `v511.py` and `v512.py` (section 2.4), `ranked.py` (section 2.5). `files/results`: the ranked list, every signature in every cohort (`v506.tsv`, `v508.tsv`) and the yardstick. `a3.py` is the yardstick that borrows nothing, and `seen_v2.py` the corrected exclusion. The code expects the public cohorts in a local folder; `files/results/registry.tsv` lists them with their publications, and the programs that build them are in SCI `aa124c02e074ede724ba5ffc4957ce857a86e84f4cdc3aae428d156c20477d5c`. Signatures and random lists: `signatures_and_random_lists.tsv.gz`.

**The models.** `files/model/<cancer>.tsv` has one weight for each gene. Standardise each gene in your cohort (mean 0, SD 1), multiply by its weight and add up; a high score means worse survival. If your cohort is one of ours, use its column in `files/model/leave_one_out`. `files/model/accuracy.tsv` gives the accuracy in each cohort that was left out (above 0 in 77 of 79; near 0 in liver and kidney cancer). More than half of the patients behind the leukaemia model (1,880 of 3,383) are children and young adults (TARGET). This was not registered.

**Try your own signature.** `python files/code/worth.py --cancer BRCA --genes "IFNG,MZB1,LEF1" --exclude GSE2034 --data cohorts` prints its accuracy in each cohort and its worth in patients, with an interval. Always exclude the cohorts that were used to build the signature. It needs the public cohorts in the simple format that the program describes.

**Tools.** Python with numpy, pandas, scipy, scikit-learn and pyarrow. Model: Claude Opus 5.5 (`claude-opus-5-5`).

## References

1. Venet D, Dumont JE, Detours V. *PLoS Comput Biol* 2011. doi:10.1371/journal.pcbi.1002240
2. Ein-Dor L, Zuk O, Domany E. *PNAS* 2006. doi:10.1073/pnas.0601231103
3. van Vliet MH et al. *BMC Genomics* 2008. doi:10.1186/1471-2164-9-375
4. Kim SY. *BMC Bioinformatics* 2009. doi:10.1186/1471-2105-10-147
5. Li R et al. *Cancer Res* 2022. doi:10.1158/0008-5472.can-21-3074
6. Dhingra L et al. Preprint, 2026. doi:10.64898/2026.07.09.737472
7. Liu M et al. *Transl Lung Cancer Res* 2026. doi:10.21037/tlcr-2026-1451
8. Waldron L et al. *J Natl Cancer Inst* 2014. doi:10.1093/jnci/dju049
9. Zhao X et al. *PLoS ONE* 2011. doi:10.1371/journal.pone.0017845
10. Bøvelstad HM et al. *Bioinformatics* 2007. doi:10.1093/bioinformatics/btm305
11. Le Scao T, Rush AM. How many data points is a prompt worth? *NAACL* 2021.
12. Shimoni Y. *PLoS Comput Biol* 2018. doi:10.1371/journal.pcbi.1006026
13. Stark R, Norden J. SigCheck. doi:10.18129/B9.bioc.SigCheck
14. Morita S, Thall PF, Müller P. *Biometrics* 2008. doi:10.1111/j.1541-0420.2007.00888.x
