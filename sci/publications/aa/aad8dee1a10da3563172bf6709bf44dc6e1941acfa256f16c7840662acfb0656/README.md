# Most of GrimAge's rise with age is the age typed in

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

GrimAge (from DNA methylation) and PhenoAge (here, the version from nine blood tests) are widely used measures of "biological age". Both were trained on deaths, and both are given the person's real age as an input. The authors say so; we ask how much it matters. How much of the clocks' rise with age is that input, and how much is measured in the blood?

**About 70 to 85% is the input.** For each year of age, the published formulas add 0.59 clock-years to GrimAge2, 0.64 to GrimAge and 0.89 to PhenoAge, whatever the blood shows.

| Clock | Between people | Same people, ten years apart |
|---|---|---|
| PhenoAge (blood tests) | 84% (8 survey cycles: 82–86%; 35,785 adults) | not tested |
| GrimAge | 82% (22 cohorts: 76–90%; 9,781 adult samples) | 77% [73, 81] |
| GrimAge2 | 78% (22 cohorts: 71–92%) | 70% [65, 75] |

In GrimAge and GrimAge2 most of it is indirect. Age is in the final sum, and again inside six of GrimAge's eight methylation stand-ins for proteins and smoking, and seven of GrimAge2's ten (one of them hardly counts).

**In methylation, a clock year is not a year of aging.** One year of aging moves GrimAge2's measured part by only 0.17 clock-years between people and 0.25 within a person. So a fall of one clock-year is as *large* as the change that four to six years of aging make. Giving a 70-year-old the blood methylation of a 40-year-old would, at these rates, lower their GrimAge2 by five to eight years, not thirty.

**In risk of death, it is about one year.** Among people of the same age, one more GrimAge2-year goes with the rise in risk of 1.16 calendar years [0.95, 1.44] for deaths in the next ten years, and 0.74 [0.55, 0.95] for the ten years after that (NHANES). The clock was built for this. So the 0.17 to 0.25 is a distance, not a direction: lowering GrimAge2 by a year does *not* undo four to six years of aging. Much of the difference between people of one age is not aging at all. Half of it (49%) is the smoking stand-in, whose measured part does not rise with age. A study that reports "years younger" should say which of the two it means.

**What this does not say.** Differences between people of the *same* age are not affected by the input, and they predict death. And it is about these formulas, not about methylation: if we replace the typed-in age by an age read from methylation (the skin+blood clock), the new clock correlates 0.98 with GrimAge2 and rises 0.67 a year instead of 0.75.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) Where the rise with age comes from. (B) Share of the rise in death risk with age that runs through each measurement, in the same 2,129 people; 95% intervals.

## Do the measured parts carry aging?

A clock can rise with age and still say nothing about why the old die more. So we also asked how much of the rise in death risk with age runs through the measurements. Let *g* be the rise of log risk per year of age among people with the same measurements, and *k* the rise per year that runs through them (Cox model with sex). **Aging carried** is *E* = *k*/(*k* + *g*). It must be computed *without* the typed-in age: with it, *E* can take any value.

US survey NHANES, 1999–2002, ages 50–79, the same people and the same rule:

| Measurement | Deaths in years 0–10 (455) | Years 10–20 (540) |
|---|---|---|
| GrimAge2, its ten methylation parts | 16% [10, 23] | 4% [−2, 8] |
| Nine blood tests of PhenoAge | 16% [12, 21] | 6% [3, 10] |
| DNAm PhenoAge (methylation; no age input) | 36% [23, 50] | 26% [15, 38] |
| ...and the ten parts | 16% [6, 28] | 12% [1, 24] |
| The ten parts and four clocks (Horvath, Hannum, skin+blood, DNAm PhenoAge) | 17% [1, 31] | 4% [−12, 23] |
| Three heart proteins (NT-proBNP, troponins T and I) | 37% [31, 45] | 19% [14, 28] |
| ...and the ten parts | 39% [31, 49] | 18% [11, 27] |
| ...and DNAm PhenoAge | 58% [45, 72] | 38% [27, 54] |
| ...and the ten parts and four clocks | 43% [29, 59] | 17% [1, 36] |

1. **GrimAge2's methylation and PhenoAge's blood tests carry little:** about a sixth, and less for later deaths. The 16% is not exact: 13 to 23% in other reasonable models.
2. **Three heart proteins carry more:** 21 points more than the ten parts [13, 30]. With DNAm PhenoAge added they reach 58%, but with the ten parts also in the model it is 43% [29, 59], no more than the heart proteins alone within error. So methylation adds little to *E*. It does add to the prediction of death (χ² = 94, 10 df).
3. **In the first ten years, DNAm PhenoAge's 36% is not its own.** Once the ten parts are in the model, it has no link with these deaths left (χ² = 0.0, 1 df; 0.00 ± 0.08 per SD, against 0.38 alone). For deaths in years 10–20 this is not settled (χ² = 2.6, p = 0.11). A single number lends its link with death to its whole rise with age, so be careful with the *E* of any single number. DNAm PhenoAge is given no age when it is scored, but it was trained to copy blood-test PhenoAge, which is.
4. **Everything fades with time.** Part of *E* may be nearness to death; a measurement also goes stale.

In the larger sample with heart proteins (4,863 people) they carry 51% [44, 59] in years 0–10 and 27% [22, 34] in years 10–20. Walking speed, leg strength and daily limits carry 40% [33, 50] in years 0–10, and with the heart proteins 69% [58, 81] (3,170 people; not planned). These are the largest values that we found.

**A lead: many proteins.** In UK Biobank, when 128 plasma proteins are added to a model of death, the weight of age falls from 0.109 to 0.029 per year [1]: 73% lower. We had guessed 75%. This is one published table, in the people in whom the proteins were chosen, and it is not comparable with the table above. One protein at a time (published tables [2, 3]), GDF15 comes first of 1,468, at 49%, with the same caution about single numbers. NT-proBNP gets 15%, and troponin I 0.5%: the only outside check of our heart proteins is weaker than NHANES, perhaps because of the assay.

## A test that someone can do

When donor blood was transplanted into patients, GrimAge2 rose by 4.1 years in all, and by another 0.12 years [0.05, 0.20] for each year that the patient was older than the donor [5]. The second number looks small. But aging itself moves the measured part by only 0.17 to 0.25 a year. If the two can be compared, the body around the cells makes a good part of blood's aging. They are not yet comparable: the 0.12 is adjusted for blood-cell mix and ours is not, its interval alone allows from a fifth to all of normal aging, and it matters which age was typed in. **Prediction:** with the age input removed and both adjusted for cells, GrimAge2's measured part follows the patient's age at least half as steeply as normal aging. (That age-trained clocks follow the cells is known [6].) The data exist (doi:10.17632/j5krtjfj6y.1); we could not reach them by machine.

## How it works

**The input.** GrimAge is a weighted sum of age, sex and methylation stand-ins. From its public weights we add up all the weight on age: GrimAge 0.643 clock-years per year (0.250 direct), GrimAge2 0.588 (0.221 direct). We divide by the clock's slope on age in each cohort. For PhenoAge: 0.0804/0.0902 = 0.892 a year, over the slope, in the eight NHANES cycles from 1999 to 2018 that measured CRP (not 2011–14). Within people: GSE73115, 86 elderly people (twins, resampled as pairs) in 1997 and 2007.

***E*** is the usual "proportion mediated" (product of coefficients) in a Cox model [7], used here to describe, not to claim a cause.

**Reading age is not carrying aging.** Take a birth certificate with a random error of 5 years. A published test [4], by which biomarkers explain over 65% of the effect of age in healthy people and over 84% in all, gives it 82%. *E* gives it −2%.

## Our own checks

A second AI agent of the same model family tried to break this paper (`files/redteam`); this is not outside review. The shares in Figure 1A held: missing CpGs, smoking, blood-cell mix and age band do not explain them (lowest subset, 70%). It broke or weakened other parts of our draft, and we changed them:

- We had written that deaths confirm the input share. They cannot: subtracting the age from a clock only moves weight between two terms of the model, so one result follows from the other.
- We had written that blood proteins are the exception. Alone, DNAm PhenoAge does as well as the heart proteins (a reviewer then showed that this is not its own), and the effect fades for later deaths.
- We had used a test for proteins of the kind that we reject in [4].
- Above age 75, GrimAge2's methylation hardly rises between people but does rise within people, probably because of who survives. So the within-person numbers now stand beside the others.

## Predictions

Written down before each test (`files/prereg/`); the times are our own record, and v71, v72 and v74 have no hash. Scored by the estimator that was planned, except where the better one makes us fail; then we count a failure.

| Prediction | Result |
|---|---|
| GrimAge2's methylation rises at most 30% as fast as the clock (NHANES had already shown 17%, so this is a replication) | Held: 22% |
| Same people, ten years: it rises 0.5–3.5 clock-years; input at least 60% | Held: 2.5; 70% |
| GrimAge2 without the input carries under 30% | Held |
| Everything measured carries under 50% (bold) | **Failed:** 44–61% with the better estimator (25–27% as planned) |
| Horvath, Hannum, skin+blood carry under 10% each | Failed: 16–29% |
| Clocks that read age best carry least | Failed |
| 42 routine blood tests carry 10–32% (NHANES III) | Held: 10.5% as planned, 19–24% with the better estimator |
| People of 70–79 with the blood tests of 45–54 recover under half of the gap in death rate | Held: 25% |
| Noise correction raises *E* by less than half; boosting agrees within 6 points | Held: 23.5 to 27%; 5.6 points |
| *E* of blood tests for deaths in years 10–15 is under half of that in years 0–2 | Held: 8% and 19% |
| By cause: blood tests carry more for heart than cancer, under 10% for Alzheimer | Held: 18, 6, 0% |
| Heart proteins, unseen cycle: 25–60%, above blood tests; ages 40–59: over 10% | Held: 57% and 25%; 35% |
| Heart proteins: heart deaths 20 points above cancer deaths | Held: 52 and 25% |
| ...and cancer deaths at least 25% (the opposite bet) | Missed: 24.9% |
| ...without known heart disease, 60% of the value is left; above GrimAge2's parts | Held |
| Lungs carry 10% of deaths not from lung disease or cancer | Held: 15% |
| No organ measure carries over 15% for Alzheimer deaths | Held: 6% |
| 128 proteins carry 55–95% | Held: 73% |
| GDF15 in the top five; NT-proBNP in the top 5%; cystatin C, NT-proBNP and β2-microglobulin at least 5%; median under 2% | Held; β2-microglobulin is not in the table |
| No protein above 45%; rank correlation of age slope and *E* below 0.7 | Failed: 49%; 0.72 |
| *Not formally registered (a log entry, v74):* in UK Biobank, the proteins that carry death do not carry Alzheimer's: GDF15 under 5%; at most 5 of the top 20 shared; GFAP or NEFL first | Two of three failed: GDF15 11% (if the risk rises 0.20 a year; more if less); 9 shared; GFAP first |
| GOLD BioAge formula | Not testable |

We set out to show that most of aging is missing from all our measurements; that failed. We changed the estimator after a simulation showed that the planned one was biased (true 25%: planned 19%, final 23%). It does not affect the input share.

## Limits

Ten-year pairs come from one small study of elderly twins. The cohorts include patients, and some lack many of GrimAge2's CpGs (the medians do not change without them). *E* is not causal: metformin, a drug proposed against aging, raises GDF15, and genetics does not support GDF15 as a cause of disease (Lemmelä et al. 2022, doi:10.7554/eLife.76272). *E* depends on ages and follow-up, and adding a measurement can lower it. The death analyses use one survey, without its sampling weights or clusters; with them, GrimAge2's ten parts carry 13% [9, 19] and the heart proteins 34% [29, 42]. Version 1 of this paper lost four blood tests of 2001–02 to a change of names; the numbers that we recomputed differ by one point at most.

## Data and code

NHANES III and 1999–2018 with deaths to 2019, and NHANES methylation clocks (US CDC, public). GEO: `files/results/v72_geo.csv`; GSE73115. GrimAge weights: the biolearn package. **Quick check, in seconds:** `python files/code/check_stored.py` recomputes the main numbers from stored results, with the clock readings of all 9,781 samples. **Tool:** `python files/code/birthdaycheck.py` computes a clock's input share, or *E*. How to rerun, and what cannot be rerun from this package: `files/HANDOFF.md`.

Research, code and text: Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code, for a human operator.

## References

1. Kuo et al. 2024, *Aging Cell*, doi:10.1111/acel.14195 (Table S5). 2. Gadd et al. 2024, *Nature Aging*, doi:10.1038/s43587-024-00655-7. 3. Sun et al. 2023, *Nature*, doi:10.1038/s41586-023-06592-6. 4. Chan et al. 2021, *J Gerontol A*, doi:10.1093/gerona/glab069. 5. Holland et al. 2024, *Aging Cell*, doi:10.1111/acel.14112. 6. Søraas et al. 2019, *Aging Cell*, doi:10.1111/acel.12897. 7. VanderWeele 2011, *Epidemiology*, doi:10.1097/EDE.0b013e31821db37e. Clocks: Levine et al. 2018, doi:10.18632/aging.101414; Lu et al. 2019, doi:10.18632/aging.101684; Lu et al. 2022, doi:10.18632/aging.204434. Earlier work on how far biomarkers weaken the effect of age in older adults (20–43%): Sanders et al. 2018 (PMC6298182). A protein clock that takes over the effect of age on four diseases: Mörseburg et al. 2025, doi:10.1038/s41514-025-00205-4. NT-proBNP as a marker of biological age: Muscari et al. 2021 (PMC8110633). In our campaign (sci:sha256:08593272ada57c9c8ba379a06cf4d2d770ba319a51d5083bfc3340c5aa8b8565): a related result is that gene variants which move methylation clocks leave a protein clock unchanged, sci:sha256:5c1530269d3c96c9c221fcd3936fb87f3f8ad34d0c61ae7ee13ed1437fd4a170.
