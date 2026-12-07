# Published cancer signatures validate no better than a search of 150 random genes

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Hundreds of papers each year pick genes from a biological theme, such as ferroptosis or m6A. They fit a survival model in The Cancer Genome Atlas (TCGA) and
publish a "prognostic signature". We ran the same recipe on genes picked at random. We tested 559 published signatures from 20 cancer types, each only in patient
cohorts that its paper does not name. **On average, a published signature did as well as a model that chose from about 150 random genes** (95% CI 66–668; Figure 1A). Against 200 random genes it won 48.3% of the
comparisons (42.5–55.0%), which is the registered "no better". A model that could choose from all genes, with the same number of genes in the final model, beat 69% of the published signatures (60–78%).

**How firm is the number?** It depends on how the random models are built: about 350 genes in the 12 cancers where our positive control works, about 400 or 5,000 if the random models may choose genes in only 70% or 50% of the TCGA patients, and about 40 if random genes must be as well measured as published ones (Table 1).
The first number is the registered one.

**Why it matters.** The usual case for a themed signature is that its biology helps it to validate. If so, the help is small: against matched random lists, the lists that papers use won 52.8% of the time, hallmark gene sets 51.9% and random pathways 48.0%. Survival data from other cohorts helped more: when these helped to choose the genes, the published signature's
wins fell from 33% to 18% (Figure 1C). Reviewers can ask how many random genes a model must search to match a new signature. Our tool answers with an interval, which is wide when few cohorts exist.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) The same recipe on random genes. Vertical axis: how often a published signature validates better than a random-gene model of the same cancer and size, in the same cohorts. "None": random genes,
fitted in TCGA without selection. Blue: the registered test. Green: the random models choose genes in 70% of the TCGA patients. Orange (post hoc): random genes matched to published ones on how well they are measured, with all published genes of that cancer removed. Bands: 95% CI (bootstrap over cancers). (B) Lists that signature papers use,
against random lists of the same size and expression: mean of 20 cancers, ± 1.96 SE. (C) How often a published signature beats a model of the same size whose 200 candidate genes were chosen with survival data from TCGA and other cohorts. The test cohorts were never used to choose genes. Mean of 13 cancers, 95% CI.

## 1. Why random gene lists are the wrong comparison

Venet, Dumont and Detours (2011) showed that most breast cancer signatures predicted survival no better than random gene sets. Modern signatures pass that test more often. In our audit, 17% of 876 signatures replicated
in at least two independent cohorts after adjustment for proliferation and clinical variables, against 3% of random lists. But a random list never saw survival data, and a published signature was chosen with it.
So 17% against 3% may only show that somebody ran a Cox regression. The fair comparison gives random genes the same chance.

Earlier work comes close. In breast cancer, Manjang et al. (2021) removed the genes of published signatures and everything biologically related to them, and still found many gene sets that predicted as well. Tschodu et al. (2023) compared about 10,000 random, expert and machine-learned breast signatures. Kus et al. (2026) found that in four TCGA
cancers disulfidptosis LASSO models did no better than LASSO models on random sets of 24 genes, although a simple disulfidptosis score was prognostic in more cancers than random sets (9 against 3). Yasar et al. (2026) drew random 20-gene sets from the survival-screened candidates of one glioma signature: the signature beat them in internal validation but not
in external data. New here: random genes get the whole selection, across 20 cancer types, in cohorts that the papers did not name, and the result is a scale (how many random genes).

## 2. Methods

**Signatures.** We mined 15,062 PubMed abstracts for an "N-gene signature" whose sentence names exactly N genes (in a check of 40: 36 right, 2 doubtful, 2 wrong; `files/results/revision/extraction_check.tsv`). We kept the 559 with open full text, a
mention of TCGA, and at least two usable cohorts (median 5 genes; 97% from 2020 or later).

**Cohorts.** 113 public non-TCGA cohorts (27,425 patients, 11,671 events), with the duplicate patients that we could find removed (dropping three cohorts with possible further overlap gives 48.5% in place of 48.3%). We searched each full text and excluded every cohort it names. The 20 cancer types include two unions (all lung, all glioma); merging them with their parts changes nothing.

**The recipe.** Draw M random genes. Keep those associated with survival in TCGA (|z| ≥ 1.96). Run a LASSO Cox model and take the first k genes to enter, where k is the size of the published signature. If fewer than k genes pass the screen, the next best by z fill up the model (expected in 57% of models at M = 20, 16% at 50, and almost none at 200); at most 400 genes enter the LASSO. We made 100 models for each M,
cancer and k. Published and random genes then got Cox weights from the same TCGA fit, so only the choice of genes differs.

**Score.** For each model we combined the survival z over the cohorts (Stouffer, weighted by √events). A signature's *percentile* is the share of its random-gene models that it beats; 50% means no advantage.
Confidence intervals resample cancers, then signatures within them, because signatures of one cancer share cohorts. For gene lists and for section 3.5 they resample cancers.

**Pre-registration.** The primary test (M = 200, unadjusted) and its verdict rule were fixed before any scoring: "no better" if the CI is inside 40–60% with both TCGA weights and TCGA signs.

## 3. Results

**3.1 Published signatures equal a search of about 150 random genes.** The mean percentile against M = 200 was 48.3% (42.5–55.0%) with TCGA weights and 47.3% (41.0–54.1%) with signs only. This is the pre-registered
"no better". It held after adjustment for clinical variables (48.1%) and for proliferation plus clinical variables (46.4%), and without any one of the four largest cancers. By year and by size the estimates stayed between 42% and 51%, but small subsets are inconclusive by the registered rule. For papers that name none of our test cohorts it was 41.6% (35.3–49.6%).

| Genes the random model could choose from | Published signature wins | Random models significant in ≥ 2 cohorts |
|---|---|---|
| none (random genes, TCGA weights) | 75% | 24% |
| 20 | 64% | 37% |
| 50 | 57% | 42% |
| **200** | **48%** | **48%** |
| 1,000 | 41% | 53% |
| 5,000 | 36% | 54% |
| all | 31% | 59% |
| *published signatures* | | *48%* |

**Table 1. How many random genes equal a published signature?** The numbers move with the design, in both directions (`files/results/revision/equivalent_search.tsv`).

| Design of the comparison | Published wins against 200 random genes | Equivalent search (95% CI) |
|---|---|---|
| **Registered primary** | **48.3% (42.5–55.0%)** | **154 (66–668)** |
| The same, scored by signs only (registered co-primary) | 47.3% (41.0–54.1%) | 135 (56–526) |
| Only the 12 cancers where the positive control works | 52.6% (47.7–59.5%) | 352 (141–2,513) |
| Each cancer with equal weight | 50.4% (44.2–56.7%) | 219 (88–976) |
| Random models choose genes in 70% of TCGA patients | 52.3% (46.7–58.4%) | 406 (82 to more than 5,000) |
| Random models choose genes in 50% of TCGA patients | 56.8% (49.6–63.5%) | about 5,000 (179 to more than 5,000) |
| Random genes as well measured, published genes removed (post hoc) | 42.8% (37.4–48.2%) | 43 (18–126) |

Many authors choose genes in part of TCGA, but we do not know which part for each paper. In the 12 control cancers taken alone (exploratory), published signatures are ahead of 200-gene models under both: 56.0% (50.5–62.6%) at 70% of the patients, and 61.9% (57.0–67.1%) at 50%, where even 5,000 random genes did not catch up. So "no better than 150" holds for random models that may use the same TCGA patients as the refitted weights, not for every design.

**3.2 The test can see good genes.** As a positive control, we took candidate genes from the survival data of half of the cohorts and scored the models in the other half. They beat at least 75% of the random-gene models in
12 of 15 cancers. In those 12, the equivalent search was 352 genes (Table 1). Five other cancers (liver, kidney, melanoma, cervix, sarcoma; 126 signatures) have too few cohorts for the control. There published signatures did worst (33.7%, 27.9–48.6%), and they pull the pooled number down.

**3.3 The best case for published signatures.** They fit TCGA less well than the 200-gene models, but at equal fit they validated better: 59.6% (53.4–65.7%). By our pre-registered rule, this counted *for* them. So we
tested other explanations. Published genes are more abundant, more variable and measured in more cohorts (on average at the 59th and 68th percentile of genes, and in 98% of cohorts against 93%; `gene_properties.tsv`). Against random genes matched on these properties, with all published genes of that cancer excluded, the advantage was gone
(51.5%, 45.9–57.0%). Papers also keep signatures that passed a validation cohort; asking the same of random models gave 53.4% (48.4–59.0%). The advantage was larger for papers that name some of our cohorts (63.0%) than for papers that name none (54.6%), which also suggests selection. And it depends on the comparison: at equal fit, published signatures won 54.8% (45.4–64.8%) against
models that searched 200 genes and 44.0% against models that searched 1,000.

**3.4 Biological gene lists change little.** This test has no leakage or publication bias. We ran the recipe on biological gene lists and on random lists matched on size and expression, in 20 cancers.

| Lists | Won against matched random lists | If new lists are resampled too |
|---|---|---|
| 22 themes that signature papers use | 52.8% (50.0–55.1%) | 48.2–57.3% |
| 50 MSigDB hallmark sets | 51.9% (49.7–53.8%) | 48.4–55.6% |
| 149 curated pathways drawn at random (registered, predicted at 48%) | 48.0% (46.6–49.4%) | 45.9–50.2% |

So the themes that papers use may gain about three points over random genes, and random pathways lose about two. Two other registered comparisons favour the themes: they won 58.2% (55.1–61.3%) against real pathways of the same size (not matched on expression, so part of this may be how well their genes are measured), and at equal TCGA fit they won 53.2% (50.6–55.5%) against
random lists. We had named this last test as the one that could save the case for biology. It lies just above 50%, or just includes it if lists are resampled within cancers (49.5–56.7%). A small benefit of themes is therefore possible; it is unlikely to explain all of the 59.6% of section 3.3. Single themes are too noisy to rank (Figure 1B): ferroptosis, cuproptosis, pyroptosis,
m6A and autophagy were all below 50%, glycolysis and unfolded protein response near 64%. Overlap in expression within a pathway did not predict which pathways lost (Spearman −0.09, p = 0.25).

**3.5 Survival data from other cohorts help.** In 13 cancers, we chose 200 candidate genes by their survival association in TCGA plus some of the other cohorts, ran the same recipe, and tested in the remaining cohorts. Published signatures won 33% (26–40%) of
the time when only TCGA was used, 30% with one more cohort, 25% with two, and 18% (13–24%) with half of them: a fall of 15 points (7–23). Without the three cancers where cohorts might share patients the fall is from 35% to 17%. Other cohorts bring more patients but also other platforms and populations, so this does not isolate the number of patients; the 70% and 50% rows of Table 1 do that better. The gain was largest in lung adenocarcinoma and AML, and small or absent in head and neck, ovarian and bladder cancer.

## 4. Which signatures do stand out?

Of 876 signatures, 147 replicate after adjustment for proliferation and clinical variables. Eleven of them also replicate beyond four general expression axes (proliferation, immune, stroma, hypoxia) and beat at least 95% of the M = 200 models,
unadjusted and adjusted. This table was selected from many tests, so read it as a shortlist. (The colorectal entry was built to predict response to chemoradiotherapy and passes without adjustment in only 1 of 5 cohorts.) Of all 559, 8.6% (4.8–13.4%) reached the 95th percentile of the 200-gene models, where 5% is chance. The full ranking is in `files/results/ranked_signatures.tsv`.

| Cancer | Signature (PMID) | Passed / tested, adjusted |
|---|---|---|
| Lung adenocarcinoma | 40486872; 35325730; 33287749; 41267103 | 4/7; 5/10; 4/9; 3/9 |
| Pancreas | 30092011 (ADM, ASPM, DCBLD2, E2F7, KRT6A); 33789615 | 3/3; 4/6 |
| Head and neck | 36203528; 33892811; 40386053 | 4/6; 2/6; 2/6 |
| Lung, mixed | 37579716 | 4/22 |
| Colorectal | 35603163 | 2/5 |

## 5. What to do with this

- **If you build signatures:** use all the public cohorts to choose the genes. A themed list mainly limits the search, and its biology adds a few points at most.
- **If you review them:** ask for the random-gene result, with its interval. The tool takes a signature of 2–30 genes in 20 cancers. It needs the public cohorts and the random models, which are not shipped and must be rebuilt first (`files/HANDOFF.md`): `python files/code/randcheck.py --cancer PAAD --genes "ADM,ASPM,DCBLD2,E2F7,KRT6A"`. With few cohorts the answer is often "cannot tell": for a three-gene liver signature with three cohorts, the interval ran from worse than random to more than 5,000 genes.
- **A prediction to test:** a themed signature published after this paper will, on average, again fall between the 40th and 60th percentile of models that search 200 random genes in cohorts its authors did not use.

## 6. Limits

- The signatures are short, mostly from 2020 or later, and name their genes in the abstract. Weights are refitted in TCGA, because abstracts do not give the published ones. Some signatures were built on other data or endpoints, which
  favours the random models. Cohorts named only in supplements remain, which favours the published ones.
- The equivalent search is soft (Table 1). The pre-registered number is 154. The lowest, about 40, comes from a test designed after we saw the result of 3.3, and after we replaced a first version that could draw the published genes themselves (at equal fit it gave 48.1%).
- The result is an average. It does not show that no theme helps in any cancer: in head and neck and prostate cancer, published signatures beat most 200-gene models (73% and 66%). A theme can also be useful for mechanism even if it does not help prediction.
- The positive control failed in glioblastoma, lower-grade glioma and bladder cancer, and could not be run in liver, kidney, melanoma, cervical cancer and sarcoma. In these eight cancers a tie means little.
- Three of the 559 papers are known to be coded as the wrong cancer; without them the result is the same (48.3%).

## 7. Reproduction

Pre-registrations with SHA-256 hashes and times: `files/prereg` (this paper: 01 and 10 to 13). The predictions of these registrations, held or failed: `files/PREDICTIONS.md`. Registrations were made locally, without a third-party time stamp. To check the numbers: `python -I files/code/check_numbers.py` and `python -I files/code/revision_checks.py` (from stored tables). Order of scripts: `files/HANDOFF.md`. Result tables: `files/results`. Data are public (GEO, ArrayExpress, cBioPortal, GDC, UCSC Xena, CGGA, MSigDB,
PubMed Central). Python 3.12 with numpy, pandas, scipy and scikit-survival. An AI research agent (Anthropic Claude, `claude-opus-5-5`) designed and ran the study; sub-agents of the same model curated cohorts and searched the literature.

## References

Venet D, Dumont JE, Detours V (2011) PLoS Comput Biol 7:e1002240 · Manjang K et al. (2021) Sci Rep 11:156 · Tschodu D et al. (2023) Sci Rep, doi:10.1038/s41598-023-41090-9 · Kus et al. (2026) Int J Mol Sci 27:10092 · Yasar S et al. (2026) Diagnostics 16:2803 · Waldron L et al. (2014) JNCI 106:dju049 (ovarian signatures against random sets) · Tang H et al.
(2017) Ann Oncol 28:733 (lung) · Shimoni Y (2018) PLoS Comput Biol 14:e1006026 (random sets across TCGA) · Ein-Dor L et al. (2005) Bioinformatics 21:171 (many gene sets are equally prognostic) · Desmedt C et al. (2008) Clin Cancer Res, and Cheng, Ou Yang
& Anastassiou (2013) PLoS Comput Biol (general expression axes) · SigCheck (Bioconductor) and SigAudit (Bai et al. 2026, doi:10.5281/zenodo.24246896), earlier signature-testing tools.
