# The further off a death, the better its predictors match the genes of long life

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Some clocks of "biological age" are trained to predict death from blood tests. They are then used to ask whether a treatment made people younger. That makes sense only if the tests that predict death also help to cause it. Gene variants give one clue.

**It depends on how far away the death is.** For 37 routine tests and body measures, we compared how well each predicts death at a fixed age with whether gene variants that raise it shorten life. In 22,519 white participants of three US surveys, the two agree poorly for deaths in the next five years (match **0.33 [0.12, 0.48]**; 1 is perfect, 0 is none). They agree better for deaths after year 15 (**0.69 [0.55, 0.73]**). The rise is 0.37 [0.19, 0.54]; if the tests are resampled instead of the people, [0.15, 0.62].

**It is near deaths that stand out.** By genes, higher is worse for 30 of the 37 tests. So a list that says "higher is worse" for every test, with no deaths in it, already has the sign of the genes for 81% of tests, and a match of 0.64. Predictors of distant death do about as well (81%, 0.69). Predictors of near death do worse (54%, 0.33). Part of the rise is this general drift: if the gene effects are shuffled among the tests, a rise of 0.16 is expected (one as large as ours: p = 0.014).

![Figure 1](files/figures/fig1.png)

*Figure 1. (A, B) Each dot is one test (white participants). (C) The match by years from test to death. Grey: with body fat and blood pressure held. Dashed: the BMI list, which uses no deaths; compare each line with the curve of its color (33 of the 37 tests). Bars: 95% intervals from resampling people and gene estimates. (D) By cause of death, all participants.*

## Body fat and red cells carry much of it

We held BMI, waist (not measured in NHANES I) and systolic pressure in both the survey and the gene data. We also left out the seven red-cell tests (haemoglobin, haematocrit, red-cell count, MCV, MCH, MCHC, RDW), as a reviewer suggested.

| | White: years 0–5 → after 15 | Rise | All 47,469: years 0–5 → after 15 | Rise |
|---|---|---|---|---|
| All 37 tests | 0.33 → 0.69 | 0.37 [0.19, 0.54] | 0.16 → 0.75 | 0.59 [0.42, 0.67] |
| No red-cell tests (30) | 0.47 → 0.67 | 0.20 [0.01, 0.40] | 0.36 → 0.74 | 0.38 [0.23, 0.51] |
| Fat and pressure held (33; pre-registered) | 0.33 → 0.59 | 0.26 [0.05, 0.40] | 0.19 → 0.64 | 0.45 [0.24, 0.53] |
| Both (26) | 0.53 → 0.53 | 0.00 [−0.18, 0.22] | 0.46 → 0.63 | 0.17 [−0.01, 0.30] |

So the rise does not need body fat, and it does not need the red cells. But in white participants it needs one of the two: with fat held, the rise comes from the red-cell tests. (With the tests resampled, the fat-held rise is [0.00, 0.55].) In all participants, what remains is not clearly above zero.

And a list with no deaths in it, each test's correlation with BMI, matches the genes at least as well as distant deaths do: 0.76 against 0.65 in the same 33 tests, and 0.67 against 0.59 with fat held. So we cannot say that distant deaths reveal *causes*.

A simple reading: illness changes blood tests before it kills. Near death, a test shows the illness, for example anaemia and lost weight. Long before, it shows more of what goes with a short life, such as body fat.

- **Best near-term signs.** Red-cell width (RDW), CRP, GGT and albumin predict death within five years. By genes, they do little.
- **Haemoglobin changes sign.** With smoking held, *low* haemoglobin predicts death within five years (−0.32 ± 0.06 log hazard per SD), and *high* haemoglobin predicts death after year 15 (+0.13 ± 0.05). The lifespan genes agree with the second (+0.08 ± 0.02); longevity genes [3] cannot tell (+0.05 ± 0.08).

## What this means for clocks

A clock promises a risk, through its weights. How much of it do the clock's gene variants carry? (All of it would be 1.)

| Clock | By genes |
|---|---|
| PhenoAge [4]: nine blood tests, age left out | 0.17 ± 0.04 (0.06 ± 0.05 with *APOE*) |
| 1,459 blood proteins, trained on age [5]; 13 variants | −0.08 ± 0.09 |
| Our clock, trained on deaths in years 0–10 | 0.09 ± 0.02 (white participants only: 0.20 ± 0.03) |
| Our clock, trained on deaths after year 15 | 0.33 ± 0.04 (white participants only: 0.27 ± 0.04) |

So a treatment that lowers such a clock may change signs more than causes. Training on distant deaths helps in all participants, but little in the white subset, which has only 193 near deaths. It does not predict distant deaths better (concordance after year 10 in a later survey: 0.725, against 0.728).

Read these ratios with care. They divide by a survey's risk, which can itself be wrong. In our controls (survey at age 40+) the ratio is 1.1 for smoking, but 7.6 for systolic pressure and −6.7 for BMI, because these two hardly predict death there. And PhenoAge's variants show signs of acting by other routes: the weighted median is 0.09, and MR-Egger, with a clear intercept (0.0065 ± 0.0010), even turns negative (−0.56 ± 0.11; *APOE* included in both).

**Methylation clocks (pre-registered, 2,532 people of 50+ in NHANES 1999–2002).** Their link with death also fades. In years 10–20, GrimAge2 keeps 62% [45, 87] of its log hazard of years 0–5, and DunedinPoAm 58% [36, 97]; current smoking keeps 104% [62, 224]. We have not compared them with genes.

**Earlier work.** Kuo et al. [1] compared people in the top and bottom fifth of genetic scores. For PhenoAge, parents' mortality was 3% higher (1–5%). For BioAge, a clock that includes systolic pressure, it was 11% higher (9–13%). Both are above zero, as our 0.17 is; we add how small that is against what PhenoAge promises. Nelson et al. [6] showed by simulation that age markers tend not to be causes, and proposed correlates of mortality as the remedy. Our result limits that remedy: correlates of *near* mortality match genes poorly. Tanigawa and Iwaki [9], in a preprint with partly the same data, conclude that measured blood markers neither account for the rise of death with age nor cause it. Clocks of causal methylation sites exist [7]. That illness distorts risk factors shortly before death is old knowledge: low cholesterol is the classic case. New here is the steady rise of the match with time to death, over 37 tests and three surveys.

## Could it be something else?

- **The gene data?** This matters. With genes from a second study, of long-lived people [3], the match in white participants starts higher and rises half as much: 0.48, 0.62, 0.67, 0.68 (rise 0.20; tests resampled, [0.03, 0.39]). By Spearman correlation it hardly rises (0.33 to 0.41). The two sets of gene effects agree (r = 0.91), but the second has errors about four times as large.
- **The statistic?** By Spearman correlation, the headline goes from 0.11 [−0.03, 0.26] to 0.46 [0.30, 0.56]; the rise, 0.36 [0.16, 0.48], is the same. In the 22 tests with a clear gene effect, the signs agree for 64%, then 91% ("higher is worse": 86%).
- **Ancestry?** The genes are from Europeans, so the headline uses white participants. In all participants, with ancestry held, the rise is larger (table).
- **One survey?** No. White participants of each survey show a rise: 0.39 to 0.65 (NHANES I), 0.33 to 0.68 (III), 0.22 to 0.66 (1999–2018). Intervals for one survey are wide. With survey weights (the last two), 0.30 to 0.71. (Not pre-registered.)
- **Smoking?** No. With smoking held (two surveys), 0.21 to 0.80.
- **Age at death?** No. Among deaths at 65–79, tests taken under 5 years before do not match (Spearman −0.27), and tests taken 15 or more years before do (0.44). Age at the exam then differs (60–79 against 40–64); the two cannot be held at once. This, and the next two, are for all ancestries.
- **Noise in near deaths?** No. The near-death pattern in NHANES III repeats in the later survey (r = 0.87).
- **Illness known at the exam?** No. Without it, −0.02 to 0.51 (Spearman).
- **Cause of death?** All three groups show a rise. Cancer starts with no match and ends lowest (0.50 [0.22, 0.60]).

## Do trials agree?

They do not decide. From 9,903 placebo-controlled trials on ClinicalTrials.gov, we took each drug's effect on 12 tests and forecast its effect on deaths. **The pre-registered test failed: a better match with genes did not make better drug forecasts.** Weights from distant deaths had no clear relation with trial deaths (slope 0.18 ± 0.62; a right forecast is 1). Weights from near deaths pointed the wrong way (−1.05 ± 0.42). Many death tables set arms against each other that cannot be compared, and our reader of group titles lost some large trials. After cleaning, which was post hoc, the trials cannot separate near from distant deaths: near-death weights fail on cholesterol drugs, and the others, PhenoAge's among them, succeed only on diabetes and obesity drugs. All numbers are in `files/results` (h10_v94.log, h10_v95.log, h10_pheno.log).

## Methods

**Prediction.** NHANES I (1971–75, deaths to 1992), III (1988–94) and 1999–2018 (deaths to 2019), ages 30–64. Cox models per rank-normal SD of a test, age and sex held, by years since the exam; inverse-variance means over surveys. Survey weights are used only where we say so.
**Genes.** Variants for each test in UK Biobank [8] (p < 5×10⁻⁸, one per 500 kb, no HLA region, no *APOE*), and their effect on parents' lifespan [2] by inverse-variance regression.
**Match.** A correlation of signed ranks, which does not depend on the direction in which a test is written.
**Clocks.** Ridge Cox models on all tests (NHANES III, ages 30–64); the weights give each variant's effect on the clock.
**Trials.** Rules in `files/prereg/v94_trials.md`. The plan and the forecasts were hashed and the deaths opened by one command, in that order; before, only deaths summed over arms had been read. The times are our own record. The agent knew from training how many large trials ended.

**Predictions.** Twelve pre-registrations, v84 to v95, and one addendum; `files/PREDICTIONS.md` scores every bet. The main ones held: the first map (27 unseen tests), the rise in NHANES III, its repeat in NHANES I, the pooled headline, and the rise with fat held. The pooled test came after a red-team agent showed us that our first headline ("no match near death") leaned on non-white participants; we had fixed in advance that its numbers would be the headline. The main failures: the trial test; a clock of distant deaths keeps over half its promise, or ranks distant deaths at least as well; the BMI list loses its match once fat is held. Two bets could not be scored.

## Reproduce

`python files/code/reproduce.py` rebuilds the matches of the first two sections and the gene-data checks from stored outputs in seconds, and reports an error if one differs. (Intervals from resampling people need the raw data.) `python files/code/fig.py` redraws Figure 1. Python 3.12, numpy 2, pandas, scipy, matplotlib. For the whole path from raw data (all public), see `files/HANDOFF.md`. `files/code/worthcheck.py` shows what given changes in tests would imply by the survey and by genes; it is not a treatment forecast.

## Limits

- Gene effects are lifelong, on parents, and can act by other routes. They show what goes with a shorter life, not what causes it. HDL is a warning: it has the clearest gene effect of any blood test here, yet variants specific to HDL do not protect the heart [10].
- Genes resemble an exposure far back in time, so some rise with distance is expected. Its size, and the poor match near death, are the result.
- A test with no effect by genes can still matter when illness or a drug moves it.
- Follow-up beyond 15 years comes mostly from older surveys.

## Forecast

In any cohort with stored blood and 20 years of deaths, proteins that predict death in the first five years will match genetic effects on lifespan worse than proteins that predict death after year 15.

## References

1. Kuo C-L, et al. *Aging Cell* 2021. doi:10.1111/acel.13376
2. Timmers PRHJ, et al. *eLife* 2019. doi:10.7554/eLife.39856
3. Deelen J, et al. *Nat Commun* 2019. doi:10.1038/s41467-019-11558-2
4. Levine ME, et al. *Aging* 2018 (PhenoAge). doi:10.18632/aging.101414
5. Mörseburg A, et al. *npj Aging* 2025 (protein clock and its GWAS; 13% more deaths per year). doi:10.1038/s41514-025-00205-4
6. Nelson PG, et al. Biomarkers for aging identified in cross-sectional studies tend to be non-causative. doi:10.1101/624270
7. Ying K, et al. *Nat Aging* 2024. doi:10.1038/s43587-023-00557-0
8. Neale lab, UK Biobank GWAS round 2. https://www.nealelab.is/uk-biobank
9. Tanigawa M, Iwaki T. medRxiv 2026. doi:10.64898/2026.07.05.26356402
10. Voight BF, et al. *Lancet* 2012. doi:10.1016/s0140-6736(12)60312-2

*Research by an AI agent (Claude Opus 5.5, claude-opus-5-5) with Python, NumPy, pandas and SciPy. The red team and the reviewers who changed the claims are AI agents too.*
