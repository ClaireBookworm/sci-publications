# The "damage" and "adaptation" aging clocks count methylation lost and gained

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Two epigenetic clocks promise to separate bad aging from good. DamAge is said to count harmful changes of DNA methylation with age, and AdaptAge protective ones [1]. The two were reported as nearly independent (r = 0.14). High DamAge went with more deaths, high AdaptAge with fewer. Both are now used to judge treatments.

**We find that they separate something simpler: methylation lost and methylation gained.** In DamAge, 94% of the rise with age comes from DNA sites that lose methylation. In AdaptAge, 99.9% comes from sites that gain it. The cause is a training rule: weights of one sign were kept small (Figure 1A).

**The caps make the two clocks fail to agree.** Retrained without the caps, the same sites give two clocks that agree between people of one age: 0.54 [0.50, 0.58]. With the caps they do not: −0.19 (retrained) and −0.29 [−0.44, −0.14] (published), in 20 cohorts.

**Why the correlation is negative, not zero, is a separate and post hoc observation.** A one-sided clock adds up the overall methylation level of a sample, and these two do so with opposite signs. With the mean of 16,455 sites that do not change with age held, the published clocks correlate 0.05. This is an adjustment, not a test of cause. Two pre-registered tests of this account failed (see "What is this level?").

![Figure 1](files/figures/fig1.png)

*Figure 1. (A) Published weights; each dot is a DNA site. (B) Correlations between people, with age, sex, case status and white cells held: 11,561 adults, 20 cohorts. Bars: 95% intervals from resampling cohorts. (C) Seven people with Heyn–Sproul–Jackson syndrome and seven controls, on DamAge, AdaptAge and the Horvath clock. (D) 3,292 adult survivors of childhood cancer, 273 deaths; log odds of death per SD, age and sex held.*

So a change in AdaptAge should be reported as methylation gained, not as adaptation, until something other than its direction supports the name.

**What did not survive.** We began with a bolder idea: that the epigenetic clock is two clocks, methylation gained and methylation lost, which opposite mutations of one enzyme (DNMT3A) take apart. Our first plan (v112) named its own kill condition: "If ... TBRS moves GAIN up: the two-halves idea is dead." Read as our amendment registered (age held, control line on log(age+1)), the Tatton-Brown (DNMT3A loss) gain score moves *up*: +6.0. **The kill condition is met, so that idea, as registered, is not supported.** The value is not robust (+1.6 with a linear age line, −3.5 without the 10-year-old), but it is the registered reading. In the progeria the registered reading of "losses stay small" also failed (41%). This paper therefore claims nothing about mutations taking the clock apart. Its claims are about the DamAge and AdaptAge clocks and how they are built.

## Does the label matter?

Ying et al. split their candidate sites "based on the causal effect size from MR and the direction of age-associated differential methylation" [1]. So each label combines a genetic estimate (do variants that raise the site's methylation go with longer or shorter healthy life?) with the site's direction of change with age. The labeled sets of both clocks contain sites of both directions. So the label can be tested against the direction, without the clocks' weights (Figure 1B). Each site is compared with sites that do not age, on the same array, so the overall level cancels.

- **Same label, other direction:** 0.00 (damaging) and 0.05 (adaptive).
- **Same direction, other label:** 0.50 (gained) and 0.74 (lost).
- **Ceiling.** Split-half reliabilities set the highest correlation possible: 0.68 for the two gain scores and 0.75 for the two loss scores. The observed 0.50 and 0.74 are 74% and 99% of these.
- **Unit weights** (each site weighted by the sign of its age trend only), same matched background: 0.64 and 0.76 for same direction; 0.01 and 0.02 for same label.

So, between people, direction matters much more than the label. The label is not irrelevant. The two gain scores do not reach their ceiling. In the progeria below, adaptive gains read 8.5 SD and damaging gains 3.7 SD. In the deaths data the two gain scores differ in one model (below).

The clocks even cross over to each other's labels (post hoc). People with a high AdaptAge carry more of the gains labeled *damaging* (0.31 [0.25, 0.36]), and no more of the losses labeled adaptive (0.01 [−0.04, 0.07]). People with a high DamAge carry more of the losses labeled *adaptive* (0.45 [0.40, 0.49]), and no more of the gains labeled damaging (0.01 [−0.03, 0.07]).

## Is it really the cap?

The authors state the rule: "The upper limits for the sites that decrease healthy longevity are defined to be a small value" [1]. They favored sites where methylation goes with long life. On that view, losing methylation is damage and gaining it is adaptation, by choice. But then the clocks leave out the harmful gains and the protective losses, about half of what their names cover. We did not find this consequence stated.

The weights are the same in the two packages that distribute the clocks, biolearn and pyaging (largest difference 4e-6). No DamAge weight is above 1, while negative ones reach −34. No AdaptAge weight is below −0.094, while positive ones reach 65. The quoted rule names *upper* limits. AdaptAge's binding limit is a *lower* one, so we infer it from the weights rather than from the text.

We retrained both clocks in GSE55763. It has the 2,664 people of Ying's training set and is very likely the same cohort (reference 57 of [1]):

| Rule in training | Agreement with published clock | Share of rise from sites that lose methylation (DamAge, AdaptAge) | DamAge vs AdaptAge |
|---|---|---|---|
| Caps as published | 0.94, 0.97 | 0.84, 0.03 | −0.19 |
| No caps | – | 0.63, 0.58 | 0.54 |
| Weight must follow the site's age trend; no size limit (post hoc) | – | 0.60, 0.57 | 0.55 |

So it is the size limit, not a sign rule, that makes the clocks one-sided. Counting sites hides it: most of the age-following sites in DamAge *gain* methylation, but their weights are tiny.

## What follows

**1. A progeria: AdaptAge reads far above DamAge.** In Heyn–Sproul–Jackson syndrome, a mutation makes the enzyme DNMT3A add too much methylation, and people show features of early aging [2]. Most clocks read these seven people as very old (Figure 1C):
- Horvath +5.4 SD, PhenoAge +5.1, skin-and-blood +4.5;
- the principal-component clocks +9.2 to +11.4;
- AdaptAge +7.3 (each of seven: 3 to 13).

Sarni et al. also report accelerated clock age [2]. A high reading alone is therefore *not* specific to a gain clock. Our pre-registered test of that idea failed. Over 11 clocks, the share of a clock coming from gains did not predict how old it reads the patients (Spearman −0.24).

What is specific is the contrast. AdaptAge reads far above DamAge in all seven (registered), and DamAge stays near normal (+0.7 SD). DamAge reads less than its own loss sites, which are +3.4 SD against matched sites. (Our registered prediction of below 1 SD was about the *adaptive* loss sites, which read +3.45.) Matched sites may themselves be hypermethylated in this syndrome, so these SDs are relative, not absolute. The patients' overall level is 0.39 points higher than the controls' (about −5 DamAge-years), too little to explain this. The children's age line comes from other cohorts, which adds error. Controls C7.1/C7.2 and C11.1/C11.2 have different ages, so we treat them as different people (perhaps relatives), not repeat arrays.

**2. In cancer survivors, "adapted" people did not die less.** Higher AdaptAge went with *more* deaths in 3,292 adult survivors of childhood cancer, the one open cohort with deaths that we could score:

| Model | Odds ratio per SD of AdaptAge |
|---|---|
| Age and sex | 1.46 [1.30, 1.67] |
| + white cells, treatment, diagnosis, batch | 1.19 [1.03, 1.35] |
| + white cells and treatment, deaths of the first five years left out | 1.12 [0.93, 1.34] |

This was not predicted for the published clock. Every version of the clocks, capped or not, predicts death alike here. This cohort is atypical: cancer survivors, with no follow-up times, so we use odds. It does not refute the original cohorts.

Elsewhere, higher AdaptAge went with *better* survival in leukemia with *DNMT3A* or *IDH2* mutations [3]. Its meaning for death is unsettled.

**3. Both clocks read the overall methylation level, with opposite signs.** A normal clock has weights of both signs, so a uniform shift of the whole methylome cancels. A one-sided clock adds it up. The tool's number is this *hypothetical uniform shift*:

| Clock | Rise with age from sites that gain | Clock-years* if every site were 0.01 higher |
|---|---|---|
| **AdaptAge** | **100%** | **+24** |
| **DamAge** | **6%** | **−13** |
| CausAge (same authors, not split) | 38% | −0.1 |
| Horvath | 53% | +0.7 |
| Hannum | 59% | +1.7 |
| PhenoAge | 49% | −1.2 |

\*In years of the clock's own aging: the shift times the sum of weights, divided by the clock's rise per year. 0.01 is one percentage point of methylation.

Real differences in level are not uniform shifts, and they move the clocks less than this. An independent check by a reviewer found about half the uniform-shift slope for AdaptAge.

How the clocks differ between people:
- The mean of the non-aging sites explains a third of it on each clock, in some cohorts over 80% (post hoc).
- In one cohort with raw data, the level correlates 0.83 with AdaptAge and −0.89 with DamAge (post hoc).
- Subtracting the uniform-shift prediction barely changes AdaptAge's spread *within* cohorts (21.7 to 20.9 clock-years) but cuts DamAge's by about a third (13.7 to 9.4). So the level acts closer to a uniform shift for DamAge than for AdaptAge.

The level shows more clearly between studies. Across 21 cohorts, the average AdaptAge of healthy people differs by an SD of 53 clock-years and DamAge by 34. Eleven other clocks range from 3 to 12. Knight, a clock of gestation, is far out at 2,945.

Over these 14 clocks, the tool's sensitivity ranks with this spread at Spearman 0.82 (registered). Three clocks carry much of it: without Knight and the Ying pair it is 0.63. Removing each sample's level lowers the spread of DamAge to 17 and of AdaptAge to 40, less than we bet (below 15 and 25; registered, failed). So the level explains part of it. The rest may come from large one-sided weights amplifying any noise.

**What is this level?** Dabrowski et al. [8] model a person's global methylation shift ("bias") and show that it distorts first-generation clocks. Our level is a version of their bias; what is new is which clocks amplify it, read from their weights. Whether it belongs to the person or to the sample is not settled.

It lasts: blood drawn ten years apart agrees on it at 0.73 and 0.86, though mostly on the same chip. Our pre-registered test used repeat arrays of the same DNA (GSE55763, 45 pairs). It was informative and it failed:
- The level explained 4% of how AdaptAge differed between the two arrays, against more than 50% predicted.
- The fitted slopes were 5.5 ± 4.0 (AdaptAge) and 0.3 ± 2.0 (DamAge) clock-years per point, against 24 and −13 from the weights.

In these quantile-normalised data the level hardly moves AdaptAge even between people (r 0.21). So either the level does not act as a uniform shift there, or the normalisation removed it. The test cannot tell these apart.

## Others' results

In leukemia [3], AdaptAge is low and DamAge high with *DNMT3A* mutations, which remove methylation; with *IDH2* mutations, which add it, it is the reverse. "Lost and gained" fits these. It does not explain two other results. Under decitabine, a drug that strips methylation, AdaptAge fell as expected, but DamAge rose only at day 8 and fell *below* baseline by day 15. And neither changed in T cells; only the leukemic cells did.

**A prediction.** In cells that actually lose methylation broadly, AdaptAge will fall, whether or not the cells are harmed. For DamAge, the leukemia data show that the prediction can fail, so we make none.

## Limits

- The direction of a site is its trend in our 14,225 adults. Slopes are known for 83% of DamAge's sites and 85% of AdaptAge's. With all sites, in two cohorts and white cells not held, the shares are 90–95% lost and 99.8–99.9% gained. We have only the sites that the authors kept, so the retraining starts from those.
- "Direction matters more than the label" is about how people differ. Whether the labeled sites affect lifespan is not tested here.
- White cells are estimated from the same arrays.
- **Reproducibility.** Only `clock_direction.py` runs as shipped, with the stored slopes; it reproduces every number in the clock tables. The correlation, progeria and death results need the 21-cohort matrix (14,225 people × 77,829 sites). It is not shipped. The helpers in `files/code/helpers/` show how 17 of the 21 cohorts were downloaded and assembled, but they do not run as shipped. Missing: the raw-beta preprocessing for GSE55763, GSE246337, GSE157131, GSE87571 and GSE73115; the table of their ages and sexes (`v34_people.pkl`); a clock-score file the loader imports (`v55_clocks.npz`); and the GSE55763 pair list. So the retraining (GSE55763) and repeat-array results cannot be rebuilt from this package.

## Check your own clock

`files/code/clock_direction.py weights.csv` prints, for any linear clock, how much comes from gains and from losses, and how far a hypothetical uniform shift of the whole methylome moves it.

## Methods in brief

Change per year at 77,829 sites: within 21 cohorts, with sex, case status and 12 white-cell fractions held, pooled by inverse variance. A clock's rise is split by weight × change per year. For the label test, each site is compared with 50 sites that do not age, of similar methylation and genomic setting, on the same array. The elastic net was retrained in GSE55763 and scored in the other 20 cohorts. Intervals resample cohorts.

## Prior work

Gains and losses of methylation with age differ in place and mechanism [4]. A clock of gains at Polycomb sites was built on purpose to count cell divisions [5]. Clocks are known to depend on preprocessing [6], on noise in single sites [7], and on a global shift in methylation [8]. We found no published account that DamAge and AdaptAge are one-sided.

## Every registered prediction

Plans were hashed before the results. The texts in `files/prereg` match their recorded hashes (`sha256sum -c files/prereg/*.sha256` from the package root). Two lines, for score.py and score2.py, report FAILED only because those files now sit in `files/code/`; their hashes match. Timestamps are recorded by us and are not anchored outside. Our road went from gene mutations (v112), through "are gains and losses two ages?" (v113–v115), to the clocks (v116–v122).

| Plan | Prediction (our probability) | Scored on | Result |
|---|---|---|---|
| v112 | Progeria: gains minus losses > 0 (90%) | patients v controls | Held: +111 y [69, 153] |
| v112 | Tatton-Brown (DNMT3A loss): gains minus losses < 0 (70%) | family, 5 v 7 | Held, fragile: −20 [−40.5, −0.2]. All sites −18 [−37, +0.3]; second group (2 v 2) −10 [−97, +77]; age held −15 |
| v112 | Tatton-Brown: losses > 0, age held (80%) | family, 5 v 5 with ages | Held: +20.8 (all 5 carriers positive) |
| v112 | Tatton-Brown: gains < 0, age held (60%) | same | **Failed**: +6.0 (+1.6 with a linear age line; −3.5 without the 10-year-old) |
| v112 | **Kill condition: "TBRS moves GAIN up"** | age held, as registered | **Met**: +6.0 (not robust: +1.6 linear, −3.5 without the 10-year-old). The two-halves idea, as registered, is not supported |
| v112 | Sotos: gains minus losses < 0 (75%) | 38 v 53 (no ages); 3 v 3 (GSE191276) | **Failed** in the main group: +9.5 [5.9, 13.0]; second group −15.5 [−44.2, +13.2] |
| v112 | Sotos: gains < 0 (55%) | same | **Failed**: +14.6 (main); +5.1 age held (second) |
| v112 | Sotos: losses > 0, age held (85%) | 3 v 3 with ages (GSE191276); main group has no ages | Held: +20.5, 3 of 3 |
| v112 | Progeria: losses within 25% of gains, age held (60%) | 7 v 7, controls' own log line | **Failed**: −49 against +120 (41%). Linear line 30%, raw 29%; only an age line from other cohorts gives 15% |
| v112 | Double dissociation, v112 1 and 2 (60%) | – | **Not supported**: the D parts hold (Tatton-Brown fragile), but the registered kill condition is met |
| v112 | Horvath reads old in progeria and Tatton-Brown (60%) | age held | Held: progeria +5.4 SD; Tatton-Brown +4.9 y (line from 5 controls) |
| v113 | Gains and losses across visits: r < 0.5 with upper limit < 0.5 (65%) | 287 people | Held: 0.09 [−0.04, 0.21]. The registered twin version (147 identical pairs, GSE61496) gives 0.44 [0.21, 0.63] with cells not held (0.29 [0.01, 0.52] with cells): its upper limit exceeds 0.5 |
| v113 | Both lasting, > 0.5 (80%) | same | Held: 0.82–0.94 |
| v113 | Direction, not place (60%) | 21 cohorts | Held |
| v113 | Gain share predicts progeria reading across clocks, Spearman > 0.5 (60%) | 11 clocks | **Failed**: −0.24 |
| v114 | Monocytes: r(gains, losses) < 0.3 (75%) | 1,202 | Held: −0.03 |
| v114 | Same direction across cell types beats all crossed (55%) | 214 | **Failed** |
| v114 | CD4 cells: r < 0.4 (65%) | 214 | Held: 0.33 |
| v115 | Plaque or calcium: at least one hit (35%) | 1,202 | **Failed** (losses p .015, .032) |
| v115 | Disease effects on gains and losses: r < 0.4 (60%) | 32 contrasts | **Failed**: 0.48 |
| v115 | At most a third of hit contrasts hit both (65%) | same | Held: 2 of 7 |
| v115 | Smoking moves losses more (60%) | same | Held: 0.24 v 0.10 SD |
| v116 | AdaptAge above DamAge in 6 of 7 patients (75%) | 7 | Held: 7 of 7 |
| v116 | AdaptAge > 2 SD (70%) | 7 | Held: 7.3 |
| v116 | DamAge below half of AdaptAge (50%) | 7 | Held: 0.7 |
| v117 A | Same direction > 0.4 and same label < 0.25 (75%) | 20 cohorts, cells held | Held: 0.50, 0.74; 0.00, 0.05 |
| v117 A | Progeria: damaging gains > 2 SD and adaptive losses < 1 SD (80%) | 7 | **Failed**: 3.7 held, 3.45 failed |
| v117 B | Without caps, agree > 0.5 (70%) | 20 cohorts | Held: 0.54 |
| v117 B | Without caps, DamAge's loss share < 0.8 (60%) | – | Held: 0.63 |
| v117 B | With caps, r < 0.25 (75%) | 20 cohorts | Held: −0.19 |
| v117 C | Gain clock epiTOC and death: log HR between −0.05 and 0.10 (60%) | NHANES, 2,402, 1,233 deaths; age, sex, cycle | Held: 0.027 [−0.025, 0.079]; with cells and smoking (second registered model) 0.028 [−0.027, 0.082]. (Round 2 values, 0.028, added an unregistered age² term) |
| v118 | Damaging losses > 0 (75%) | age, sex | Held: +0.20 [0.07, 0.32]; +0.12 [−0.01, 0.24] with treatment |
| v118 | Adaptive losses > 0, excluding 0 (55%) | age, sex | Held: +0.24 [0.12, 0.36]; with cells +0.14; with treatment +0.08 [−0.05, 0.20] |
| v118 | Adaptive gains < 0, excluding 0 (15%) | age, sex | **Failed**: +0.34 |
| v118 | The two loss scores agree (65%) | age, sex | Held: difference −0.04 [−0.13, 0.05] |
| v118 | (rule) if direction matters, the two gain scores agree | age, sex | **Not met**: −0.12 [−0.19, −0.03]; with cells −0.05 [−0.14, 0.06] |
| v119 | Slopes on the level: AdaptAge +12 to +36, DamAge −20 to −6 (70%) | 45 pairs | **Failed**: 5.5, 0.3 |
| v119 | Level explains > 50% of AdaptAge pair differences (60%) | 45 pairs | **Failed**: 4% |
| v119 | Level explains < 10% of Horvath's (70%) | 45 pairs | Held: 3% |
| v121 | Sensitivity ranks with spread between cohorts, > 0.6 (55%) | 14 clocks | Held: 0.82 (0.63 without three clocks) |
| v121 | Sensitivity beats number of sites (60%) | 14 clocks | Held: 0.82 v 0.14 |
| v122 | Removing the level: AdaptAge spread < 25, DamAge < 15 (65%, 60%) | 21 cohorts | **Failed**: 40, 17 |

v112's matched-site null model was built into the score by amendment A (`v112a_amend.md`), before any patient was scored, and is not reported separately.

v112 rows are read as amendment A requires: gains of prediction 2 and all losses with age held where ages are known (a control line on log(age+1)), else only gains minus losses. In round 1 we scored three of them raw; this is corrected. Control lines are the series' own controls: 5 with ages for Tatton-Brown, 7 adults of 19–50 for the progeria (patients 0.7–31 y), 3 for Sotos. In round 2 we scored the progeria row on an age line from other cohorts; that was not the registered reading and is corrected. Scripts: `v112_agefix.py`, `v112_hesjas_years.py`.

Not registered (post hoc): the published AdaptAge and deaths; the overall level as an account of the negative correlation; the crossover; the sign rule; unit weights; reliabilities; and the leukemia comparison.

## References

1. Ying K, et al. Causality-enriched epigenetic age uncouples damage and adaptation. *Nature Aging* 2024. doi:10.1038/s43587-023-00557-0
2. Sarni D, et al. A progeria syndrome links DNA hypermethylation to age-related pathology. *Nature Genetics* 2026. doi:10.1038/s41588-026-02633-8
3. Yan Z, et al. PRC2-related epigenetic age acceleration in acute myeloid leukemia with DNMT3A and IDH2 mutations. *Advanced Biology* 2026. doi:10.1002/adbi.202500710
4. Seale K, et al. Making sense of the ageing methylome. *Nature Reviews Genetics* 2022. doi:10.1038/s41576-022-00477-6
5. Yang Z, et al. Correlation of an epigenetic mitotic clock with cancer risk. *Genome Biology* 2016. doi:10.1186/s13059-016-1064-3
6. McEwen LM, et al. Systematic evaluation of DNA methylation age estimation with common preprocessing methods. *Clinical Epigenetics* 2018. doi:10.1186/s13148-018-0556-2
7. Higgins-Chen AT, et al. A computational solution for bolstering reliability of epigenetic clocks. *Nature Aging* 2022. doi:10.1038/s43587-022-00248-2
8. Dabrowski JK, Yang EJ, et al. Probabilistic inference of epigenetic age acceleration from cellular dynamics. *Nature Aging* 2024. doi:10.1038/s43587-024-00700-5

**Data:** GEO mutation and sorted-cell series GSE324230, GSE120428, GSE128801, GSE74432, GSE191276 (v112), GSE56046, GSE56581 (MESA; v114, v115), GSE61151 (v113), GSE61496, GSE100227 (twins), GSE72774, GSE72776 (v115), GSE104812 (children); NHANES 1999–2002 DNA methylation subsample with linked mortality (CDC public files; v117 C); GEO, 21 adult cohorts (list in `files/HANDOFF.md`), GSE324230, GSE314261, GSE64495, GSE36054, GSE207927, GSE73115. **Tools:** research and writing by an AI agent (Claude Opus 5.5, claude-opus-5-5); Python; weights from biolearn and pyaging.
