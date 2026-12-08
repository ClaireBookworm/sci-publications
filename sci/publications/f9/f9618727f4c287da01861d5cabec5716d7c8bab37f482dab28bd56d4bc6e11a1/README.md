# A study's age list can create "waves" of methylation aging

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Studies report that the body ages in bursts: near 44 and 60 in a widely reported study of 108 people [1], at other ages in blood DNA methylation [2]. Many of them slide a window along age and count the molecules that differ between its two halves. Carbonneau et al. [4], with two authors of [1], showed that such waves are not robust to a change in the ages of the sample, because the count has more power where there are more people. We turn that explanation into a prediction with nothing fitted, and test it in methylation.

**1. The list of ages shifts where the wave falls.** In 12 public cohorts we wrote down, from ages alone, where the count should peak. In the 9 that show a wave, the prediction missed by 0, 0, 1, 2, 2, 5, 13, 13 and 15 years (median 2; random guesses do as well 0.5% of the time). We can also move a wave: 300 people picked around a target age in one cohort put it within 2 years of the target (median of 17 tries; a random age in the scanned range misses by 5). It is a tendency, not a rule: with one list of ages and steady aging, chance alone spreads the peak over about 23 years. And it is for counts that do not correct for blood cells; with that correction, the median miss is 5.5 years (10 cohorts; not planned).

**2. We find no burst of methylation aging at 44 or 60.** We trained an age clock only on people aged 39 to 49. A burst spread over the genome at 44 should make it tick faster there than ten years before or after, in cohorts that it has not seen. It ticks 0% faster [−7%, +8%]; near 60, 1% [−8%, +12%] (21 cohorts, 14,207 adults; 1,800 to 3,500 read in each window). This holds for 77,829 CpGs, which include most of those in well-known age clocks. On other CpGs the test is much weaker, and at 60 it missed the limit that we had set.

**3. The same test finds a burst that is known.** In 41 routine blood tests of 45,551 people, women's results change fastest near menopause, as Pridham et al. [5] showed, partly in the same survey (NHANES). Women whose last period came by 43 hardly change at 51 (4% of the rate of other women, z = 8). In men, 44 is not decided (+14% [−14%, +50%]), and at 60 the score is up by 40% [14%, 72%]. Such tests were one of the layers of [1]. Two smaller surveys could not decide.

So a study that names a critical age should first check its list of ages. Our tool does this in a second.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) Age of the biggest wave that we find with the usual count in 23 methylation cohorts, against the age predicted from the list of ages. (B) One cohort, other people: 300 chosen around a target age (medians of up to 20 draws; bars 10–90%). Lines join targets in one cohort. (C) Burst score of methylation (line, 95% band), and after we added fake bursts worth 1, 2 or 5 years of normal aging to all CpGs. (D) A score of 41 blood tests, trained to tell age at 46–56 in women without an early last period; mean, 95%.

## How it works

**The count and the prediction.** The count (DE-SWAN) compares people up to 10 years above an age with people up to 10 years below it. If each CpG changes steadily, it peaks where *d*·√(*n₁n₂*/(*n₁*+*n₂*)) peaks: *n₁* and *n₂* are the numbers of people in the two halves, *d* the gap between their mean ages.

**How well does it do?**
- The middle of each study's range, which is also an age-only guess, misses by 10.5 years, but it *ranks* the 9 cohorts better (Spearman 0.88 against 0.81). In the 14 cohorts that we had explored before, the prediction misses by 4.5 years.
- Steady aging explains most waves, not all. If we shuffle whole people around a straight line, the biggest wave is higher than that gives in 4 of 26 cohorts, and some part of the curve is too high in 7 (1.3 expected by chance for each).
- Some waves resist. In GSE87571, targets 35, 45, 55 and 65 gave 42, 47, 62 and 61. Four more targets gave too few waves (21 tried).
- The peak is unstable: in a second run with fewer CpGs, two cohorts' peaks moved by 10 and 21 years.
- With cell types as covariates, the 10 of the 12 registered cohorts that show a wave miss by 0, 1, 2, 3, 5, 6, 13, 13, 13 and 15 years (Spearman 0.84). The shape of the whole curve agrees as well as before (median Spearman 0.78 against 0.75 without the correction).

**We do not explain the published waves of [2].** We cannot repeat that analysis exactly. With its window (15 years each side), a rank test and age-related CpGs, on the same adults, our biggest wave misses the rule by these years (not planned):

| Blood cells | GSE246337 women | men | GSE87571 women | men |
|---|---|---|---|---|
| Not removed | 0 | **30** | 6 | 0 |
| Removed, with age in the model | 0 | 2 | 4 | 0 |
| Removed, without age in the model | **42** | 2 | 0 | **34** |

The last row also removes the aging that goes with the cells, so we trust it least, but we tried it first. In none of the 12 runs is the wave significantly higher than steady aging gives (p ≥ 0.07). With the second row, our biggest waves are at 33, 63, 55 and 33; [2] reports 33, 51, 73; 47, 63; 31, 51, 59; and 31, 55. With so many small peaks, near matches prove little.

**The burst seeker.** A clock is a weighted sum of measurements. Its *tick rate* is how many clock years it adds per year of age. A poor clock ticks slowly, but at all ages alike, so ages can be compared. The *burst score* is the log of the rate at the clock's own age, minus the mean of the logs ten years before and after. Clocks were ridge regressions; cohorts were split into four groups, and each clock was read only in groups that it was not trained on.

**What would it miss?** Fake bursts at 44:

| Where the burst acts | 2 years | 5 years | Seen at 2 years? |
|---|---|---|---|
| All CpGs, new direction | 0.38 | 1.22 | yes |
| All CpGs, as in normal aging | 0.25 | 0.54 | yes |
| Direction of smoking; of HIV | 0.21; 0.12 | 0.78; 0.53 | yes |
| At ages that differ between people (SD 4 years) | 0.12 | 0.33 | yes |
| 10% of CpGs | 0.04 | 0.24 | no |
| 1% of CpGs | 0.00 | 0.02 | no (clear only at 20 years) |
| 20 main axes of variation (mostly blood cells) | 0.07 | 0.39 | no |
| The largest axis | 0.01 | 0.03 | no |

Standard errors are 0.03 to 0.05. Sizes are years of normal aging per affected CpG; in the rows for smoking, HIV and the axes, they are scaled to the same total size. Blood cells, tested directly, do not speed up at 44 or 60 (four of 12 types are too rare to test at one or both ages). So finding 2 is about bursts spread over many CpGs.

**Menopause.** At 51, the changes typical of that age run four times faster than ten years before or after (p = 5 × 10⁻²⁴); all tests together, 1.9 times [1.6, 2.3]. The early group holds 376 women at 46–56: 221 with an early last period and no hysterectomy, 155 whose ovaries were removed. Neither shows a burst.

**Men at 60.** Score +0.34 ± 0.11, p = 0.002 (0.03 after correction for 16 scores). It stays with survey weights (+0.39 ± 0.12), although people over 60 were oversampled, and without any one group of tests. The same score is +0.13 ± 0.32 in NHANES III and +0.20 ± 0.33 in 2021–23 (not planned). A registered, different measure (all changes at 56–69 against 40–55) gives 1.23 [1.08, 1.42] in 1999–2018, and 1.00 [0.66, 1.39] and 1.16 [0.73, 1.84] in the other two.

## What we predicted, and what happened

The main bets; all of them are in `files/SCORECARD.md`. The times are our own records, without an outside stamp.

| Prediction | Result |
|---|---|
| Ages predict the wave in unseen cohorts | Held |
| Its height is ordinary in 12 of 14 cohorts | Failed: 11 |
| We can move the wave | Held |
| Methylation: no burst at 44 or 60 | Held |
| ...in five more cohorts (3,236 people) | Held, but weak: −0.04 ± 0.16; −0.16 ± 0.17. A sixth cohort was removed (below); with it, failed: +0.14 ± 0.18; +0.09 ± 0.21 |
| ...on 55,382 other CpGs (4,992 people) | Failed at 60: −26% to +12% at 44; −12% to +64% at 60 (limit +16%) |
| Methylation at menopause: women tick > 1.15 times faster than men at 51 | Held: 1.25 ± 0.08 |
| ...and faster than men in unseen cohorts | Held as written: 1.53 ± 0.24. Inside cohorts with both sexes, not significant: +28% ± 17% |
| ...with a burst within women there | Failed: +0.35 ± 0.19, p = 0.08 |
| Blood tests: burst in women at 51, not in men; none in women with an early last period | Held |
| Blood tests: no burst in men at 44 or 60 | Failed at 60 |
| Men's tests speed up after 56 in two unseen surveys | Not decided |
| A clock trained after 62 ticks 1.5 times faster in children | Held: 2.2 ± 0.4 |
| The part of aging that starts after 40 is where disease sits | Failed |
| The same test in RNA (5,300 people) | Not decided: no clock can be learned in ten years of age |

So in methylation we established no burst at menopause: the first sign of one was only half replicated.

**Other scores that lean up.** Blood tests, women: 35 (p = 0.004), 44 (+0.50, p = 6 × 10⁻⁶, probably the start of menopause) and 63 (p = 0.003); men near 42 (+0.37 ± 0.13, not planned). Methylation: women at 51 (+0.12 ± 0.06) and men at 63 (+0.14 ± 0.08), two of the three ages that we could test from the first cohort of [2]. (Its second adds women at 59; at 60 our score is −0.02 ± 0.07.)

**A trap.** One "unseen" cohort (GSE72773) gave a spectacular result: 237 of its 310 people are also in GSE111629, which we had trained on. We removed it. Check public cohorts for shared people (`fingerprint2.py`).

## Limits

Findings 1 and 2 are about blood methylation; the bursts at 44 and 60 were reported in RNA, proteins, other molecules and clinical tests. Of these we tested clinical tests (finding 3); RNA could not be decided; the rest were not tested. Reference [3] reports waves by another method, which we did not test. People were measured once. With the true spread of ages at menopause, even a methylation burst worth eight years would be hard to see.

## Data and code

Public GEO data. Main test: GSE246337, GSE40279, GSE55763, GSE84727, GSE132203, GSE42861, GSE87648, GSE157131, GSE106648, GSE51032, GSE198904, GSE152026, GSE147221, GSE80417, GSE111629, GSE144858, GSE53740, GSE87571, GSE50660, GSE152027, GSE67705. Later: GSE147740, GSE125105, GSE116339, GSE121633, GSE115278 (and GSE72773, removed). Children: GSE36054, GSE104812, GSE112611, GSE64495, GSE62219. Diseases only: GSE67751, GSE41169, GSE52588, GSE174555, GSE179325, GSE167202, GSE174818, GSE72680, GSE73103, GSE188573, GSE138074. RNA: GSE65907, GSE56045, GSE33828, GSE78840, GSE61672. Blood tests: NHANES III, 1999–2018 and 2021–23 (US CDC).

**Tool:** `python files/code/burstcheck.py --ages AGES` says where the count will most likely peak, and how far off that can be. How to rerun everything, and which checks were not planned: `files/HANDOFF.md`.

Research, code and text: Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code, for a human operator.

## References

1. Shen et al. 2024, *Nature Aging*, doi:10.1038/s43587-024-00692-2. 2. Grolaux et al. 2026, "Sex-specific nonlinear DNA methylation aging trajectories reveal biomarkers of cancer risk and inflammation", *Genome Biology*, doi:10.1186/s13059-026-03952-z. 3. Lin et al. 2026, "DeepStrataAge", *npj Aging*, doi:10.1038/s41514-026-00358-w. 4. Carbonneau et al. 2026, bioRxiv, doi:10.64898/2026.06.24.734079. 5. Pridham et al. 2026, *Nature Medicine*, doi:10.1038/s41591-026-04614-0. Also: the tick slows early in life (Snir et al. 2019, doi:10.1080/15592294.2019.1623634); clocks trained at one age are said to predict other ages poorly (Porter et al. 2021, doi:10.1111/acel.13492).
