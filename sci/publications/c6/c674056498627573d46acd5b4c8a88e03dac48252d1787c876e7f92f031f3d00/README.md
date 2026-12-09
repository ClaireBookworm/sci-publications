# DunedinPACE "fast agers" barely pull ahead on other epigenetic clocks

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

DunedinPACE is a blood test, sold to the public and used in trials, that reports how fast a person ages. A result of 1.10 is explained as 1.1 years of biological aging per calendar year [1]. If that is a speed, and it lasts, people with a fast result must pull further ahead of others every year. We tested this on four other epigenetic clocks, which read age from DNA methylation in blood.

**They barely do.** In 11,019 adults of 16 public cohorts, a person whose test reads 10% fast is ahead by 0.9 years [0.7, 1.1] at age 20 to 30, and by 1.1 years [0.9, 1.4] at 65 to 75 (Figure 1A). With the mix of white blood cells held fixed, the lead goes from 0.5 [0.2, 0.7] to 1.1 [0.9, 1.3]. Taken at face value, the test promises 4.5 years more.

On a scale where 1 is face value, the lead grows at **0.02 [−0.06, 0.11]**, or **0.11 [0.03, 0.20]** with white cells held.

![Figure 1](files/figures/fig1.png)

*Figure 1. (A) How many clock-years a person whose test reads 10% fast is ahead of others of the same age and sex: mean of the Horvath, Hannum, PhenoAge and skin+blood clocks. Dashed: the first point plus 0.1 year per year. Dotted: a speed from birth that fades as readings do (correlation 0.72 over ten years). (B) Growth of the lead. Shaded: what such a fading speed would give (0.16 to 0.30). Thick gray bar: the registered ceiling (next section). Bars: 95% intervals. Upper four rows: cohorts treated as a random sample.*

So, on other methylation clocks, a reading of 1.10 does not act like 10% faster aging. Whether the *body* declines 10% faster is undecided here.

## What could these clocks have shown?

**Not face value.** Before the test, we had found that people hardly drift apart on these clocks: lasting speeds differ by about 4% (standard deviation), while DunedinPACE differs by 12%. Even a perfect test of speed could then show a growth of only about **0.30**, at most 0.42. We wrote this ceiling down first, and planned to claim "not a lasting speed" only below 0.30. That bar was met. So the four clocks say two things: few people's blood can run lastingly 10% fast on them, whatever their test says; and DunedinPACE finds little of the smaller differences that could be there.

**A plain score could have shown more.** A clock trained to guess age learns to ignore sites on which people of one age differ. So we built a score in which 77,829 DNA sites are each weighted by their change per year in other cohorts; nothing is fitted to make people look alike. People drift apart more in it (19%; 10% with white cells held), and its ceiling is about 0.7 or above. Growth is −0.10 [−0.32, 0.12], or 0.16 [0.02, 0.30] with white cells held. This excludes face value.

## A speed that fades

Readings last, but not for ever. Measured twice, 5 to 10 years apart, they correlate at 0.70 to 0.77 in three cohorts (0.72 [0.65, 0.77] when all are put on ten years). If a person's speed, present from birth, fades at that rate, growth should be 0.23 [0.16, 0.30]; if it starts at 18, 0.42 [0.34, 0.49]. These benchmarks were worked out after the result.

- **On the four clocks** growth overlaps the low end once white cells are held. The *size* of the lead decides better: a fading speed should have put people about 2.7 years ahead by 72 (2.2 to 3.2; 2.5 if it starts at 18). They are 1.1 to 1.2 years ahead.
- **In the plain score** with white cells held, a fading speed is not excluded.

## People who were followed

In 287 people seen twice (three cohorts), eight clocks ran faster in those with a fast test at **0.29 [−0.03, 0.60]** of face value. This test was registered, and by its own rule the outcome is: face value excluded, zero not. It is weak: it fits no growth, 0.11, and a fading speed alike. It does not contradict the main result, and cannot confirm it.

A second such test, in Swedish twins (v107), is registered to be run once by 10 December 2026, 12:00 UTC, with whatever data are in hand. The download stalled at 393 of 1,072 arrays and was stopped; it has not been run.

## Each clock alone

The average mixes a large lead on PhenoAge with small ones on the others:

| Lead in years | Horvath | Hannum | PhenoAge | Skin+blood |
|---|---|---|---|---|
| As measured, age 20–30 → 65–75 | 0.3 → 0.9 | 0.8 → 0.9 | 2.3 → 2.3 | 0.1 → 0.4 |
| White cells held, 20–30 → 65–75 | 0.2 → 1.1 | 0.1 → 0.8 | 1.5 → 2.1 | 0.1 → 0.5 |

With white cells held, every lead grows, by 0.4 to 0.9 years in 45.

## A prediction

When a cohort with decades of stored blood is opened, people who test 10% fast will pull ahead on these four clocks by **less than 0.2 year per decade**. Face value says 1; a fading speed, 0.16 to 0.5. The prediction fails if the 95% interval lies wholly above 0.2.

## Limits

- **In the main test, people of different ages are compared, not followed.** It would mislead if, among people born 50 years later, a fast test went with a lead about one year larger for that reason alone (to hide a fading speed), or almost five (to hide face value). The oldest are survivors, so we stop at 75.
- **Most cohorts recruited patients.** Ten of 16 are case-control studies (psychosis, arthritis, multiple sclerosis, Parkinson's, bowel disease, HIV, depression) and one is of trauma. In 8,062 people without the disease, growth is the same: 0.03 [−0.04, 0.09], or 0.11 [0.03, 0.17] with white cells held. Single cohorts, all small, range from −1.2 (HIV) to 0.5.
- **The judges are methylation.** DunedinPACE was built from the decline of organs [1]. Against eight of its own kind of tests (109 people, ten years) our result was **undecided**: the reading goes with their level (r = 0.27), not with their change (−0.15 [−0.37, 0.08]). But these tests did not worsen on average in those years, so they could hardly show a pace. In Swedish twins, pace *measured* over three decades did not correlate significantly with DunedinPACE; a version weighted by mortality did, but "the differences in correlation coefficients are small" [2].
- **There is evidence for a pace of the body.** A score made the same way in another cohort is reported to agree with DunedinPACE [3]. A fast DunedinPACE goes with faster cognitive decline [4], and in Berlin it was among the two of sixteen markers most consistently linked to later health [5].
- **Smoking** raises DunedinPACE. With a smoking score from three DNA sites held, growth is lower, not higher (Figure 1B).
- White cells are estimated from the same arrays. How long readings last with white cells held is not known.

## What was known

The Horvath clock's lead is largely set before adulthood, as a 25-year follow-up showed [6], and the spread of clocks is nearly constant in adults [7]. Changes in clocks within a person predict death [8]. For brain age, people who read old were found not to change faster [9]. New here: a test of a score that claims to *be* a speed, in clock-years, against its face value.

## Methods in brief

In each cohort we removed age (cubic), sex and case status from DunedinPACE. We modeled each clock on age, sex, case status, this residual, and residual × age. Growth is the last term divided by the clock's own rise per year. As planned, cohorts are pooled by inverse variance and people are resampled: 0.02 [−0.05, 0.08], and 0.09 [0.04, 0.15] with white cells held. At the reviewers' request, the headline instead treats cohorts as a random sample (Paule-Mandel, Hartung-Knapp), which gives wider intervals. White cells: 12 estimated types, of which 11 enter.

*Plain score.* Our stored data hold the sites that published clocks and DunedinPACE need, with its background sites. The 77,829 are those present in all 21 cohorts that we held. They were not chosen by age, but 125 of DunedinPACE's 173 sites are among them.

*Check of precision.* A speed of 0.30 of face value, added to the clock values themselves, comes back as 0.24 [0.18, 0.30] (0.24 expected). This is arithmetic: it shows how small a growth can be seen, not that a real speed would reach a clock.

## What we predicted

Plans were hashed before the results (`files/prereg`). The times are our own clock's, and the code was written after each plan and not hashed, so the order cannot be checked from outside. The pooled numbers, random-cohort intervals and fading-speed benchmarks were not planned.

| Plan | Prediction | Result |
|---|---|---|
| v108 | Clocks: lasting speeds differ by less than DunedinPACE's 12%, in all four | held: at most 6.5% |
| v108 | ... by less than half of it, in all four (we gave this 35%) | did not hold: 2 of 4 |
| v109 | DunedinPACE moves with its own kind of tests | **failed**; overall "undecided" |
| v109 | Followed people: 0.15; face value excluded | held: 0.29 [−0.03, 0.60]; zero not excluded, as expected |
| v110 A | Lead grows at < 0.30 (the ceiling), 12 cohorts | held: 0.02 [−0.04, 0.10]; with white cells held 0.11 [0.03, 0.17] |
| v110 B | The same in a US survey | **missed**: upper limit 0.34 |
| v110 C | Plain score: people differ by 10%, or 6% with cells held | **wrong**: 19% and 9.6% |
| v111, 1 | Four upper limits < 0.5 in four new cohorts | held: 0.09 and 0.16 (clocks: could hardly fail, see the ceiling); 0.00 and 0.26 (plain score: the real test) |
| v111, 2 | Cells held, clocks: growth above 0 in new cohorts | **missed**: 0.07 [−0.02, 0.16]; like the first 0.11, so low power |
| v111, 3 | Cells held, plain score: growth above 0 in new cohorts | **missed**: 0.08 [−0.12, 0.26]; the first was 0.23 |
| v107 | Swedish twins | not run |

## Data and code

GEO: GSE40279, GSE42861, GSE55763, GSE67705, GSE80417, GSE84727, GSE87571, GSE87648, GSE106648, GSE111629, GSE132203, GSE147221, GSE152026, GSE157131, GSE198904, GSE246337; repeat visits GSE207927, GSE73115, GSE61151; NHANES 1999–2002. All open. `files/data` holds every person's scores, without sample names. **`python files/code/reproduce.py`** rebuilds the main numbers in about two minutes; then `fig.py` draws the figure.

## References

1. Belsky et al. 2022, *eLife* 11:e73420. 2. Sluiskes et al. 2026, *J Gerontol A*, doi:10.1093/gerona/glag205. 3. Marella et al. 2026, medRxiv, doi:10.64898/2026.07.07.26357388. 4. Savin et al. 2024, *Alzheimers Dement (Amst)*, doi:10.1002/dad2.70038. 5. Vetter et al. 2026, *Commun Med*, doi:10.1038/s43856-025-01233-7. 6. Kananen et al. 2016, *Age*, doi:10.1007/s11357-016-9927-9. 7. Li et al. 2020, *Clin Epigenetics*, doi:10.1186/s13148-020-00950-1. 8. Kuo et al. 2026, *Nature Aging*, doi:10.1038/s43587-026-01066-6. 9. Vidal-Piñeiro et al. 2021, *eLife* 10:e69995. On white cells and clocks, see also our earlier paper, sci:sha256:ba91fd673b18df7aa1c36c96a0fd2b17f6d6ca8a67c3cc865df713dbb402796a.
