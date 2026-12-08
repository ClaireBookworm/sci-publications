# As sick people age, their relative risk of death falls

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Many papers say that an illness makes people "age faster", and some epigenetic clocks are sold as a speedometer of aging. The risk of death doubles about every eight years, so this makes a prediction. If a group ages faster than others, its risk relative to people of the same age should grow as both get older. If the group is just some years older inside, it should stay constant.

**In almost everything we tested, it falls.** In 405,467 US adults (43,290 deaths), relative risk is lower at higher ages for all 31 illnesses, habits and conditions on our list (28 significantly). The fall steepens with age. Before 80, the relative risk of smoking and ex-smoking does not fall.

**Late diagnosis does not explain it, except in diabetes.** Most people with diabetes in their eighties were diagnosed after 60, so older patients may simply be more recent ones. In diabetes this explains most of the fall. In ten other diseases it does not: with age at diagnosis held fixed, 85% [73, 95] of the fall remains, and none grows. A check of this test on simulated patients was off by 0.05 per decade, and our plan was then to drop it. We keep it, because the fall is 0.17; the interval leaves this error out.

**A "pace of aging" clock shows no growth either.** People with a fast reading on DunedinPoAm (blood DNA methylation) die earlier. As they age, their relative risk falls (−0.09 ± 0.03 per decade on the log scale; 2,402 adults, 1,233 deaths); if the reading were a lasting pace, it should grow by 0.08. Most of this rests on deaths after 85: before 85 the slope is −0.02 ± 0.05, and growth of 0.08 is excluded only weakly (2.3 SE).

**What it does not show.** This is about groups. It does not tell us that illness leaves people sicker rather than older, or that nobody ages faster. If the severest patients die first, the relative risk of the group falls even when that of every patient stays constant, or grows (see below). So a study of "accelerated aging" cannot read it off relative risks of death, in either direction.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) Death rate of people with each of 31 exposures (grey) relative to people without it. Orange, a planted control: real people and deaths, with a random half relabelled as if they aged 10% faster. (B) Change in log relative risk per decade, age at diagnosis fixed; 95% intervals. NHANES; *NHIS; †NHANES, added after review. (C) Relative risk per SD of DunedinPoAm, and what its own units (9.3% per SD) imply for a lasting pace.

## Why it matters

"Accelerated aging" has a testable meaning, and few papers that use the term test it. Here the simplest version, a relative risk that grows, fails in nearly all of 31 common exposures. That relative risks fall with age while absolute gaps grow is known, also in this survey [1], for metabolic risk factors [2], and between populations [3]. New here: age at diagnosis held fixed in ten diseases, a broad search for anything that grows, and the same test for clocks. In an Italian cohort, two pace clocks also predicted death less well in older people; changes of clocks over time predicted it equally well at all ages [4].

The absolute gap does grow: diabetes adds 13 deaths per 1,000 people a year at 60–64, and 33 at 80–84.

**For the next claim.** `files/code/pacecheck.py` runs this test in any cohort with deaths. **Prediction:** in other cohorts with age at diagnosis, the relative risk after heart attack, stroke and cancer falls by at least 0.1 per decade in the same patients.

## What could make it fall?

- **The severest patients die first.** With patients who differ in severity (variance 0.5 to 2), and a relative risk that is *constant* in each, our own method gives a fall of 0.12 to 0.26 per decade. If it *grows* in each patient as a 10% faster pace would make it, the method still shows a fall, up to 0.21. Our fall is 0.17. Fixing age at diagnosis does not remove this. We cannot exclude it; it is the main limit.
- **Hidden frailty in everyone.** If the frail die first, sick or not, a constant relative risk also seems to fall. *Against it:* it needs a frailty variance of 1.3, while death curves in our sample and US life tables fit best with none (if each person's risk is exponential). And 24% of never-smokers but 58% of smokers die between 60 and 80, yet the same share of the log gap at 60 is left at 80 (53% and 55%). *For it:* where a group is itself a sign of frailty, it predicts equal shares too.
- **Illness that wears off after diagnosis.** This does not fit. At a given age, it hardly matters how long ago people fell ill. (In diabetes it does: the earlier, the worse.) The relative risk seems to depend on the age reached.
- **Who is asked.** People in nursing homes are not. At 80–89 the mean log gap is the same for people asked at 65–74 and at 78–84 (0.29 and 0.28), but old answers and missing patients could be two errors that cancel.
- **A faster pace hidden under illness.** If we plant a 10% pace on top of the real exposures, 16 of 31 still seem to fall.

## When the same people are followed

Figure 1A compares different people of 60 and 80. Following the same people (a check added after a red team's attack), relative risk falls for 24 exposures, is flat for 6, and grows for one, severe obesity. Answers are given once, so people who quit, recover or fall ill later push toward a fall; if we allow 0.05 per decade for this, 18 fall.

**Obesity** grows by 0.12 ± 0.05 per decade where it was found, and by 0.10 ± 0.04 in two other samples together (one of which had been partly seen). Masters et al. [5] found this in the same survey in 2013, with a related method that was then disputed [6]. It is not clear evidence of faster aging: people who are already ill lose weight, which hides the risk of obesity at first; and in this survey even planted people who are "five years older" grow by 0.05.

## How it works

**People.** US National Health Interview Survey (NHIS), adults of 25–84 asked in 2001–2018 (not 2003–2004), deaths to 2019; 1997–2000 for trials and checks. NHANES 1999–2018 for age at diagnosis; 1999–2002 for clocks (ages 50–84). Diabetes was left out of the ten because a reviewer had already seen its result; with it, 74% of the fall remains.

**Model.** Log hazard ratio = B0 + B1 × age + B2 × years since asked, within year of age and sex, first 2 years cut. "With age": B1. "Same people": B1 + B2. For age at diagnosis: log hazard ratio = c + S × age + G × age at diagnosis; Figure 1B shows S per decade. Unweighted; standard errors ignore the survey's clusters.

**Robustness.** With survey weights, 31 of 31 fall; with birth year held fixed, 29 (20 significantly); up to age 79, 28 (22); in men and in women, 31; in people with no other diagnosis, 27.

**Search.** Of 74 survey questions chosen in other people for their link with death, all 74 fall with age (many are related). Of 29 laboratory tests and body measurements, 24 fall (12 significantly) and one, low ALT, grows (z = 2.2), perhaps because both ends of it are harmful. Six other clocks: none grows.

## Predictions

Written down before each test (`files/prereg/`; the times are our own record).

| Prediction | Result |
|---|---|
| At least 26 of 30 exposures fall with age; at most one grows | Held: 31 of 31 (one more was usable; hay fever has no gap to lose); none |
| 45–70% of the log gap at 60 is left at 80 (median) | Held: 54% |
| At least 20 also fall with time since the question | Held narrowly: 21 |
| Exposures differ in how fast they fall | Held: same order in both samples (0.74) |
| DunedinPoAm falls with age; its literal pace is excluded | Held: −0.09 ± 0.03; by 5.7 SE (before 85: −0.02 ± 0.05; 2.3 SE) |
| Its gap is not larger after year 10 than in years 0–5; no clock grows | Held |
| The blood-test clock PhenoAge falls with age and with time | Held: −0.06 ± 0.01 and −0.07 ± 0.03 |
| Hidden frailty cannot explain it (two tests) | Held as written; a red team showed that they are not decisive |
| 90% of survey questions fall; at most 2 grow | Held: 74 of 74; none |
| At least 85% of exposures fall in each robustness check | Held |
| 85% of laboratory tests and body measurements fall | **Failed:** 24 of 29 (83%) |
| Planted people: "5 years older" constant; "10% faster" grows by 0.09 (within 2 SE) | **Both failed:** +0.05 ± 0.01 and +0.12 ± 0.01 |
| Age at diagnosis: simulated patients must come out right | **Failed for one shape** ("older": off by 0.05). The plan was to drop the test |
| Fixing age at diagnosis halves the fall | **Failed:** 85% is left. We gave it 50%, our reviewer 60% |
| None of ten diseases grows; cancer falls; the pooled fall remains | Held |
| Earlier diagnosis is worse (ten diseases) | Held (G = −0.04 ± 0.02), but arthritis carries it: −0.02 ± 0.02 without |
| High blood pressure, diabetes and obesity fall less than other illnesses (data not used for this question) | Held: by 0.11 and 0.20 per decade, mostly because of obesity |
| ...are the three that fall least (NHIS 1997–2000) | **Failed:** asthma, ulcer and obesity are |
| ...and do not fall at all | **Failed** for the first two (−0.12, −0.21) |
| Obesity grows in NHANES (measured weight) | Direction held: +0.06 ± 0.10 |

Not planned: the break at 85 for the clock (a red team chose it after looking; a straight line fits too, p = 0.13), diabetes before 80, following the same people, and everything in "What could make it fall?" except frailty.

## How this paper changed

Our first title was "No illness, habit or epigenetic clock we tested marks faster human aging". A red team showed that this does not follow. A check-in reviewer proposed to hold age at diagnosis fixed. Two formal reviewers then showed that we could not call the fall "sickness", either; version 1 did. All of them are AI agents of the same model family, not outside review.

## Limits

One country. Illness and its dates are self-reported, and only people who lived to the interview are asked. DunedinPoAm, not DunedinPACE, in one cohort; 427 deaths after 85. Nothing here is causal.

## Data and code

All data are public: NHIS with linked deaths, NHANES, life tables (US CDC). `python files/code/check_stored.py` recomputes the main counts in a second. How to rerun: `files/HANDOFF.md`.

Research, code and text: Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code, for a human operator.

## References

1. Mehta, Zheng & Myrskylä 2019, *SSM Popul Health* 8:100438, doi:10.1016/j.ssmph.2019.100438. 2. Singh et al. 2013, *PLoS ONE*, doi:10.1371/journal.pone.0065174. 3. Gavrilova & Gavrilov 2019, *Innov Aging*, "Compensation effect of mortality", PMC6844847. 4. Kuo et al. 2026, *Nature Aging*, doi:10.1038/s43587-026-01066-6 (excerpts read). 5. Masters, Powers & Link 2013, *Am J Epidemiol*, doi:10.1093/aje/kws325. 6. Mehta & Stokes 2013, doi:10.1093/aje/kwt117; Wang 2014, doi:10.1093/aje/kwt329; Hanley 2017, doi:10.1093/aje/kww175 (all *Am J Epidemiol*; titles and abstracts only). DunedinPoAm: Belsky et al. 2020, *eLife*, doi:10.7554/eLife.54870. One rate of aging for each person: Vaupel 2010, *Nature*, doi:10.1038/nature08984. Earlier diabetes costs more years: ERFC 2023, PMC7615299.
