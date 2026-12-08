# When outcome-trained epigenetic clocks change together, it is mostly white cells

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Blood epigenetic clocks are used to say that surgery ages people, that exercise makes them younger, and that a treatment turned back the clock. Such claims compare two blood samples from one person. But blood is a mixture of white cells, each type reads a very
different "age", and the mixture changes from day to day.

For each person we estimated the change in white cells, and computed with nothing fitted how far it should move the clocks. Then we looked at what the clocks did. **The white cells are estimated from the same methylation arrays as the clocks;** they were not counted (see Limits).

- **White cells predict who changes.** In 16 before-and-after cohorts (893 people: surgery, infection, shock, childbirth, exercise, weight loss, vitamins or placebo, a drug, HIV treatment), predicted and observed changes in the average of ten clocks trained on
  health outcomes correlate at 0.65 to 0.92 (Figure 1C).
- **Most of the change over months is white cells.** In 212 people during exercise or weight loss (pre-registered), they explain 64% [52–72] of the variance in change, and 81% [68–100] once measurement noise is removed. In 43 people on placebo for two years (pre-registered for r, not for this) the figures are lower and
  uncertain: 41% [2–65] and 58% [19–85].
- **It is not array noise.** When the same blood is run twice (128 pairs), where white cells cannot differ, the two do not rise together (r = −0.35). In 46 patients, RNA sequencing of the same samples gives the same answer (ρ = 0.85).
- **What is left without a white-cell shift is usually under 0.15 SD, but differs between cohorts** (Figure 1D). Three stand apart. After HIV treatment starts, clocks fall by 0.36 SD more than white cells predict. Early in COVID-19 intensive care they are 0.33 lower (0.18 with nothing fitted). In the first days after childbirth they are
  0.64 higher, in one cohort; a second cohort did not replicate this.

So when several clocks agree that someone aged or grew younger, it is first a report on their mix of white cells; when one clock says so alone, the others mostly do not confirm it. A study that says it changed a person's biological age should report both parts: the white cells, and what is left without them. Our method gives both, and it can say yes as well as no.

**We lost eleven of the fourteen bets that we had marked as bold**, all fixed in advance, and they limit the claim. We bet that the white-cell part of a clock says little about death; in 2,519 adults it says as much per unit as the rest. We bet that nothing but white cells moves; something does, a little. And we bet that HIV
treatment only moves white cells; the opposite, which we had also written down, held.

![Figure 1](files/figures/fig1.png)

**Figure 1.** One point is one person in A and B, one cohort in C and D (people in brackets; 95% CI). Changes are in SD between people; + means older. (A) 289 people: five exercise or weight-loss cohorts and one of mild infection. (B) Before and after 96 weeks of HIV treatment, corrected for ageing.
(C) Correlation across people between predicted and observed change. Grey: technical duplicates. (D) Change expected with no white-cell shift: the intercept of a regression whose slope is fitted in each cohort (slopes: Table 1). Orange: cohorts kept apart from the pooled tests.

## How it works

A blood sample is close to the sum of its white-cell fractions times the methylation of each cell type. A clock is a weighted sum of methylation, so it gives each cell type its own reading: on PhenoAge, naive CD8 T cells read about 69 y younger than their donor and monocytes 5 y older. We estimate 12
fractions from CpGs that carry almost no clock weight, take each person's change, and multiply it by the readings. That is the predicted change P. The observed change is O. O − P is what white cells do not explain.

The ten clocks are PhenoAge (two versions), GrimAge and GrimAge2, DunedinPACE and DunedinPoAm, Zhang-10, DNAmIC, a frailty score and SenMortalityAge. Eight or nine are used where an array lacks some of their CpGs. **The claim is about outcome-trained clocks.** Clocks trained on age (Horvath 2013, skin+blood, IntrinClock) barely move under acute stress. Over months their average changes almost as much as that of the ten (SD 0.53 against 0.59), but white cells hardly predict it (r = 0.19).

Because the ten clocks read white cells alike, their predictions are nearly one number: one component holds 92% of their variance. Ten clocks are not ten tests.

## Results

### 1. How much of the change is white cells? (pre-registered: v17, v20–v22, v24, v32)

**Table 1. The 16 cohorts.** *Variance removed*: by the unfitted prediction, within the cohort. *Left*: observed minus predicted change, mean and 95% CI, in SD, nothing fitted. *Slope*: of observed on predicted; 1 means the right size. "Blind" cohorts were scored only after their test was fixed. Source papers: `files/supplement/COHORTS.md`.

| Cohort | GEO | Sample | People | r | Slope | Variance removed | Left |
|---|---|---|---|---|---|---|---|
| Surgery, day 1 | GSE142536 | PBMC | 30 | 0.91 | 0.97 | 82% | +0.15 [0.05, 0.24] |
| Abdominal surgery | GSE184047 | PBMC | 46 | 0.92 | 1.10 | 83% | +0.02 [−0.08, 0.12] |
| Hip fracture | GSE330869 | whole blood | 65 | 0.88 | 1.17 | 76% | +0.08 [0.04, 0.13] |
| COVID-19 intensive care | GSE226206 | buffy coat | 29 | 0.76 | 1.38 | 54% | −0.18 [−0.37, 0.00] |
| Delivery | GSE234190 | whole blood | 12 | 0.91 | 0.99 | 83% | +0.05 [−0.04, 0.13] |
| Cardiogenic shock, 2 h (blind) | GSE182608 | PBMC | 34 | 0.65 | 0.61 | 24% | −0.08 [−0.35, 0.19] |
| Mild SARS-CoV-2 (blind) | GSE219037 | whole blood | 77 | 0.90 | 0.72 | 69% | +0.09 [0.04, 0.13] |
| Exercise, PCOS (blind) | GSE213363 | whole blood | 56 | 0.75 | 0.80 | 53% | −0.05 [−0.12, 0.03] |
| Exercise, post-menopause (blind) | GSE199700 | leukocytes | 47 | 0.84 | 1.41 | 65% | −0.11 [−0.27, 0.04] |
| Exercise, children (blind) | GSE193730 | whole blood | 23 | 0.88 | 0.83 | 74% | +0.11 [−0.04, 0.25] |
| Walking + milk product (blind) | GSE76503 | whole blood | 24 | 0.70 | 0.85 | 48% | −0.14 [−0.24, −0.05] |
| Weight loss (blind) | GSE240184 | whole blood | 62 | 0.81 | 0.92 | 65% | 0.00 [−0.07, 0.07] |
| Placebo or folate, 2 years (blind) | GSE74548 | buffy coat | 87 | 0.75 | 0.61 | 32% | +0.04 [−0.06, 0.13] |
| Dexamethasone, 3 h | GSE74414 | whole blood | 79 | 0.79 | 0.70 | 52% | −0.02 [−0.08, 0.05] |
| Early postpartum | GSE335141 | whole blood | 41 | 0.78 | 0.92 | 60% | +0.60 [0.50, 0.70] |
| Starting HIV treatment (blind) | GSE217633 | whole blood | 181 | 0.83 | 0.91 | 67% | −0.36 [−0.40, −0.31] |

Within cohorts, the unfitted prediction removes 60% of the variance in change over all 893 people. **Its size is often wrong.** Slopes run from 0.61 to 1.41. On placebo, the only untreated group, the slope is 0.67 [0.48, 0.86]: for each SD predicted, 0.67 SD is observed.

**How firm is 81%?** It comes from a registered formula that subtracts the noise seen in one set of technical duplicates, and it sits at its registered bar of 80%. Without noise correction it is 64%; removing only the noise of the observed change gives 71%; leaving out one clock, 77–86%, or one cohort, 78–94%. The interval covers sampling error only. Over two years
it is 58% [19–85] on placebo and 48% [10–75] with the folate arm. Every estimate for the ten-clock average over months is above half; the two-year ones are about half after noise correction, and 32–41% without it.

**It also depends on the clocks.** The average of PhenoAge, GrimAge and DunedinPACE with their close relatives, the clocks most used in trials, gives 57% [44–68]. For a single clock it is about 30% for PhenoAge, DunedinPACE and GrimAge, 49% for GrimAge2 and 83% for Zhang-10. Weights learned in the stress cohorts did no better (v27, all four predictions failed).

So white cells are most of what these clocks *agree* on, not of what each one does. Unrelated clocks agree on a person's change at r = 0.40 to 0.56, and at 0.15 to 0.22 once white cells are removed (post hoc). Something else may be shared: over months, what is left in the ten clocks correlates with the change in age-trained clocks (r = 0.44, Spearman 0.20),
but only in two of the five cohorts (GSE193730, GSE199700), so it may be batch.

**Acute stress.** Over five cohorts, the change left at zero shift is +0.01 SD [−0.06, 0.07] of a 0.37 SD rise. This average hides opposite signs: without COVID-19 intensive care it is +0.06 [0.00, 0.11], or 14% of the rise. Single clocks run from −32% to +21%. Half of the 16 intervals in Figure 1D exclude zero, and the cohorts still disagree without HIV and early postpartum
(Q = 51 on 13 degrees of freedom).

Folate and vitamin B12 made no detectable difference against placebo (44 and 43 people; +0.04 SD, p = .70).

None of the five exercise and weight-loss cohorts became younger through white cells. One, walking with a milk product (24 women), fell by 0.15 SD (p = .03) without a white-cell shift; it is one of five tests.

### 2. HIV treatment moves something that modelled white cells do not explain (v25, v26, v29–v32; pre-registered unless marked)

Esteban-Cantos et al. (*Lancet HIV* 2021) showed in this trial, NEAT001, that epigenetic age is raised in untreated HIV and partly reversed by treatment, that PhenoAge follows viral load, and that leukocyte subsets shift. They later deposited the data (*eBioMedicine* 2023; GSE217633). We ask what is left once white cells are removed.

In 181 people over 96 weeks, with both samples of each person on one slide, the ten-clock average falls by 0.43 SD after correction for two years of ageing, and by 0.31 without it. White cells predict 0.07. Not every clock falls: GrimAge does not (+0.03, p = .56), nor GrimAge2 (−0.07, p = .21). What is left is larger in people who had more virus
(ρ = −0.39; post hoc).

**How much of the fall do white cells leave unexplained?** It depends on the ageing correction and on the reference.

| Share left | With ageing correction | Without |
|---|---|---|
| Unfitted prediction | 83% | 76% |
| 12 fractions fitted freely (post hoc) | 53% | 34% (p = .03) |
| Every lost CD8 memory cell read as the most helpful sorted subset (two laboratories) | 61%, 51% | 46%, 31% |

The correction is plausible: people on placebo drifted by +0.14 SD, against +0.12 expected, but with a standard error of about 0.09, and the folate arm drifted by +0.06. For PhenoAge alone, a second sorted-cell reference (GSE224807) predicts 1.7 of its raw fall of 2.4 y, where the reference in use predicts 0.6 (post hoc).

**Which cells carry it is not known.** We had named an explanation in advance: a CD8 state that only HIV produces, if the fall was not found inside monocytes or CD4 cells (v26). It was not found there: monocytes fall by 0.25 SD (21 men, p = .01), just short of our bar, and CD4 cells by 0.11 or nothing beyond their naive/memory shift. Known CD8 subsets leave about half or more of the fall
(v29, with the ageing correction).

**The later, direct test did not find it in CD8 memory cells.** It models each person's change on their cell fractions, with the clock reading of each cell type fitted freely (v31). It recovers a planted change in CD8 memory in every run. In the data it gave CD8 memory +0.01 SD [−0.10, 0.13], or −3% of what is left; with readings fixed at the reference, its secondary form, 30%. Our bold bet that CD8 memory carries
more than half failed. The bet on granulocytes held, but means little: granulocytes are 60% of blood, and they do not differ from all other cells (p = .21), although the five cell groups do differ (p = .019; .19 with fixed readings).

One post hoc signal points to CD8 memory, weakly. What is left is largest in people who lose most CD8 memory cells (−0.50 SD, against −0.27 and −0.29). With fixed readings, the model also gives CD8 memory −0.21 SD (granulocytes −0.25) if the fractions before treatment are used, but +0.04 if those after it are. These are one signal, not two: people with most CD8 memory before treatment lose most (r = −0.72), and
given the loss the level adds nothing (p = .83). A wrong reading of the cells that are lost would produce it. It disappears when readings are fitted freely, and 53% of the fall is then still left.

So HIV treatment lowers these clocks beyond the white cells that we can model. Whether any cell became younger is open. Sehl et al. (2024) found, in PBMC of 200 men with HIV, that the change after treatment is no longer significant once T-cell counts from flow cytometry are adjusted for. That supports the white-cell account and is in tension with this exception. For PhenoAge, naive CD8 and total T-cell counts carried the
adjustment; activated CD8 cells did not (p = .65).

**Childbirth** is an exception in one cohort only (0–6 days against 12 weeks after; GSE335141, excluded from the pool after we saw it). A registered replication in GSE234190, at delivery against 26–28 weeks of pregnancy, failed (v6). The contrasts differ, but we would not build on it. What is left after childbirth and in HIV does not match (r = −0.06 at 90,898 CpGs, v30).

### 3. Is the white-cell part meaningless? No (pre-registered, v23)

In NHANES (2,519 adults aged 50 or more, 1,351 deaths in 17 years), we split each clock into the part that blood counts explain and the rest. We bet that a clock-year in the white-cell part would carry under a third of the risk of one in the rest. **It carries about as much:** the ratio is 2.0 [1.2, 3.3] for PhenoAge, 0.88
[0.37, 1.37] for GrimAge2 and 0.74 [0.26, 1.30] for DunedinPoAm. Noise in the rest pushes this ratio up. The white-cell part is small between people (12–19% of the variance), so the rest still holds about 90% of the prediction of death. Jonkman et al. (2026) found the same in Generation Scotland: adjusting for cell composition weakened the link of clocks with 176 outcomes only slightly, and with death by 1–6%.

White cells are therefore most of what changes in the average of clocks, and little of what differs between people. Whether a *temporary* change in them alters risk is unknown.

### 4. Other limits found on the way

- **Severity.** Sicker people shift more. Once the shift is known, peak CRP adds little (0.06 SD per SD, p = .30; 0.10, p = .03, without one outlier). A small direct effect is likely.
- **Poganik et al. 2023** read the rise after surgery and COVID-19 as reversible biological age. White cells explain most of it for the ten-clock average and about half for PhenoAge. For DunedinPACE they do not: in our first test (v2) it met our own criterion for rejecting the white-cell account (15% explained). In pregnancy they argued that cells are not enough, and we cannot exclude it.
- **Emergency hip surgery**, their clearest case (9 patients): PhenoAge rises by 5.8 y, of which white cells predict 2.8; it recovers by 5.7 y, predicted 6.5.
- **Chemotherapy** (GSE140038, 35 women): the rule fails across 41 clocks (r = 0.21). Outcome-trained clocks rise and age-trained clocks fall, unexplained. It is not in Figure 1: the deposit does not link a woman's two samples, and we did not try to.
- **The amount for one clock depends on the sorted-cell reference:** 40–82% of PhenoAge's acute rise over 16 neutrophil references.

## Limits

**White cells are estimated, not counted.** A change inside cells that shifts the CpGs used to estimate them would be booked as white cells. Duplicates exclude array noise, not this. The one independent check is RNA sequencing of 46 patients. Where a hospital counted cells once per person (GSE167202, 407 people; v28, all three scored predictions failed), estimates and counts agree only moderately
(neutrophils r = 0.72, lymphocytes 0.81, monocytes 0.70), and the counts predict the clocks at r = 0.35, against 0.58 for the estimates. The estimates include naive and memory T cells, which a routine count lacks; they may also include changes inside cells. Intervals that treat the fractions as exact are too narrow.

**No before-and-after cohort that we could obtain has measured counts.** Sehl et al. (2024) have methylation and flow cytometry at two visits in 399 men, available through an approved request to the MWCCS cohort. That is the best existing test of this paper.

Cohorts differ in array, tissue and normalisation. Only one has an untreated group, so we cannot say that exercise does nothing. Some cohorts were seen while the method was built; blind ones are marked in Table 1. Ten clocks are not ten tests. Pre-registration times are our own records.

## A prediction to test

Take any trial with clocks before and after and white cells measured by flow cytometry, with naive and memory T cells. We predict that the measured cells give r ≥ 0.6 across people for the average of outcome-trained clocks. If they give much less than the estimates do, part of what we call white cells is change inside them.

For HIV, sort CD8 memory cells and neutrophils before and after treatment, at the same time of day. If the clocks fall inside CD8 memory cells and not inside neutrophils, the explanation that v26 named and v31 did not find is right after all. If they fall inside neutrophils too, treatment has lowered the clocks inside new blood cells. That could still be a change of their state rather than of their age: some clocks oscillate over 24 hours
inside purified neutrophils (Koncevičius et al. 2024).

## Using this

`files/code/reproduce.py` rebuilds the cohort table and headline numbers from the per-person files in `files/results/`, in under a minute. `files/code/revision_checks.py` and `revision_hiv.py` give the sensitivity analyses. `files/code/pairedcheck.py` asks the question of your own before-and-after data; it uses six of the ten clocks. To start from raw data: `files/code/RUN_ORDER.md`. Full predictions, with every failure: `files/supplement/PREDICTIONS.md`. Earlier analyses, including a replication table of
published "accelerated aging" claims: `files/supplement/SUPPLEMENT.md`.

## Related work

Zhang et al. 2024 (*Aging Cell*) map 12 estimated cell types to six clocks in over 10,000 blood samples, with the cell panel used here. Jonkman et al. 2026 (*Genome Medicine*) show, between people and in simulated mixtures, that neutrophils raise several clocks. Koncevičius et al. 2024 (*Aging Cell*) find that 13 of 17 clocks oscillate over the day, that correction for cell counts "might not fully resolve the issue", and that some
clocks oscillate even in purified neutrophils. That is within-person change that white-cell composition cannot explain, and it runs against our headline on the scale of hours. Tomusiak et al. 2024 (*Commun Biol*) built a clock to ignore immune cells. We add within-person change over hours to years with a prediction fixed in advance, a negative control, and cases that the prediction does not explain.

All data are public (GEO; NHANES). Clock weights: biolearn 0.9.1, pyaging 0.6.4. Analysis by Claude Opus 5.5 (claude-opus-5-5).
