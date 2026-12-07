# Extreme clock ages after 50 often come with blood clones that lost methylation

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Epigenetic clocks read age from DNA methylation in blood. When a clock reads far above a person's real age, this is called accelerated aging. We asked who these people are, over the age of 50.

**1. Four in ten carry what looks like a large blood clone: many cells from one stem cell.** In each cohort, we took the 1% of people with the highest Horvath or Hannum reading for their age, and looked for the methylation pattern of a clone:

| Cohorts | People | Horvath: clones in the top 1% | Hannum: clones in the top 1% | Others of the same age |
|---|---|---|---|---|
| 20 cohorts (discovery; post hoc) | 4,938 | 37% (19 of 52) | 44% (23 of 52) | 6–8% |
| 4 new cohorts (post hoc) | 3,056 | 37% (11 of 30) | 53% (16 of 30) | 11% |
| **3 new studies, pre-registered*** | **3,067** | **42% (13 of 31)** | **39% (12 of 31)** | **11–12%** |

*These studies do not publish ages. There, "for their age" and "same age" mean the reading of a third clock (skin+blood).

This excess is 3 to 7 times. But most of these arrays also look noisy, and **compared with equally noisy arrays it is 1.7 times** (below).

**2. On average, carriers have lost methylation, and that is where they read old.** With age, some clock CpGs lose methylation and others gain it, and both halves of the Horvath clock move up: +3.4 and +3.6 years per decade. In carriers, the loss half reads **7.1 years too old [6.1, 8.1]** and the gain half **2.6 years too young [1.5, 3.6]** (340 carriers in 20 cohorts; predicted in advance; Figure 1B). This is an average. Carriers in the top 1% are high on both halves (loss +11 to +13 years, gain +7 to +8).

It is known that carriers of leukemia-type mutations read 1 to 3 years older. Nachun et al. (2021) also found that, at clock CpGs, *DNMT3A* and *TET2* mutations mostly lower methylation. So loss in clones is not new. We found no earlier report that clones are so common in the extremes, or of the split between CpGs that lose and gain methylation with age. If one person's clock reads very high, look for a clone before calling it faster aging.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (A) 7,994 people over 50 from 24 cohorts, by Horvath acceleration. Labels: clone + noisy array. (B) The two halves of the Horvath clock: change per decade of age, and difference between 340 carriers and others (bars: 95% interval). (C) Clone calls by age, 14,863 adults. (D) In 596 men, clone calls against the share of monocytes that lost the Y chromosome. These are the arrays on which the detector was built.

## How we call a clone

At some CpGs, stem cells differ at random: a cell has 0, 1 or 2 methylated copies. Blood made by many stem cells reads the average. If one stem cell makes a large share, its own state is amplified, and these CpGs move toward 0, 50 or 100%. Crofts et al. (2025; we could read only the abstract) found this pattern independently and built a detector, COMET. We needed one without clock CpGs, so we built our own: 1,912 CpGs, chosen in sorted monocytes of 1,202 people, none of them in the clocks of the table. Each array's noise is measured on 1,563 control CpGs.

**Are the calls clones? No large cohort here has sequencing, so we cannot be sure.**

- *For:* calls rise from 0.1% under 40 to 23% over 80. In the discovery set, we call 13 of 16 men in whom more than 30% of monocytes lost the Y chromosome, and 10% of men with almost no loss. In whole blood the numbers are small: 3 of 5 men above 30% loss, and 2 of 7 between 20 and 30%. In leukemia patients followed into remission, the score follows the size of the mutation (ρ = 0.70, 27 samples), but that is an easy test.
- *Against:* in 64 sequenced patients, we call 2 of 29 with a *DNMT3A* or *TET2* mutation and 2 of 35 without: no relation. We missed one clone in about 30% of cells. No leukemia is called at diagnosis, because leukemia moves the control CpGs too. Of 19 women called on at least one of two arrays, 12 were called on both.

**How large are the clones?** Our size estimate w is 0.14 in the middle carrier and 0.18 in the top 1%. It is not calibrated. In 20 called men with loss of Y, w was about a third of the share of cells without Y (0.35; quartiles 0.29–0.43), so it probably reads low.

## The strongest objection: are they noisy arrays?

Three of four carriers have many outlying control CpGs, our mark of noise. So do 40 of the 43 clones in the Horvath top 1%. **Against people whose arrays are equally rich in outliers, clones in the top 1% are 43 of 113 where 25 are expected (Horvath), and 51 where 29 are expected (Hannum).** In quiet arrays only, they are 8 and 13 of 95, where 2 are expected. The first comparison corrects too much if clones also move the control CpGs. Some evidence says that they do:

- **The pattern is in the DNA.** In 93 women whose DNA was run twice, on different bisulfite plates (GSE174422), 98% of the outlying CpGs of called arrays came out again. This excludes a bad array, not bad DNA.
- **Noise alone gives no calls.** Under 40, 116 arrays are as rich in outliers, and one is called. Over 80, most are.
- **Finding 2 is also in quiet arrays.** In the 206 carriers with quiet arrays, the loss half is 5.5 and 6.3 years too old, and the gain half 2.1 and 3.5 too young (first 20 cohorts; the others).

One test went the other way. We had written that we would withdraw the paper if the carriers' pattern did not repeat in 87 people sampled two years apart (GSE74548). It did not (4%), but only one array was called in that noisy cohort. We had set no minimum number, and keep the paper because of the 31 called arrays in the 93 women.

## How far finding 2 goes

**It rests on our calls.** Every positive test uses the detector, and no test without it confirmed the split:

- *Sequencing: null.* In the 64 patients, *DNMT3A* carriers differ from the others by +0.4 years on the loss half [−4.4, 5.2], and by −1.0 on loss minus gain [−8.2, 6.2]. Our carriers' +7.1 and +9.6 lie outside. Small clones are a possible reason, but we have not shown it. This test was not blind: we had already seen a simpler version.
- *Loss of Y: the opposite.* In whole blood, loss minus gain *falls* with loss of Y (p = .015), against our prediction. We do not count it, because our estimate follows the array's overall signal even in men without loss. For the same reason, we discard the monocytes, where it agreed.
- *A second array: consistent, but few women.* In the 12 women called on both arrays, loss minus gain is +19.5 years (se 4.8). In the 7 called on one, it is +19.0 on that array and +14.6 on the other (se 11 each). Only these 7 can tell an artefact of one array.
- *Twins: not established.* In 19 identical pairs, the twin with a clone has lower methylation at 3,044 other CpGs (p = .0004) and reads 3.7 years older [1.1, 6.4]. But the split is not significant (loss +5.4, p = .18; gain −1.9, p = .58).
- *T cells: no.* Carriers called in monocytes do not have lower methylation in their own T cells (p = .31).

**Lost methylation does not explain the whole excess.** In everyone, the two halves move against each other (r = −0.86), because a general loss of methylation raises one and lowers the other. So a low gain half is what any loss would give. Carriers stand out by the size of the loss. And at the same loss half, their gain half is 3.4 years *higher* than in other people [2.7, 4.2], so something also moves both halves up. On Hannum, the gain half of carriers is normal in the 20 cohorts (0.0 [−0.6, 0.7]); we had predicted a low one.

## Why would clones lose methylation?

We do not know. The winning stem cell is not simply older: at CpGs that age moves both ways in people *under* 50, carriers lost methylation in both groups. Cell division should also fill some CpGs, and those fall slightly. A mutated methylation enzyme is possible. *DNMT3A* and *TET2* clones are reported to differ genome-wide (Uddin et al. 2022) but to be alike at clock CpGs (Nachun et al. 2021), so clocks may not tell them apart.

Nor do we know that the clone causes the reading. Among carriers, a larger w does not read older (−0.4 years per 0.1, p = .68), while sequencing studies do find this for clone size (Feldkamp et al. 2022, Soerensen et al. 2022). In 72 twin pairs who differ in sequenced mutations, Hannum differs by 1.6 years and Horvath by −0.1 (Soerensen). 17 of our 19 pairs come from a study of twins unequal at birth. In people sampled twice, clocks did not rise as the pattern grew.

## Other limits

- The split is too weak to diagnose one person (AUC 0.64–0.71).
- For other clocks the share of clones is lower: 28–29% of the PhenoAge top 1%, 36–48% of skin+blood (pooled ranking), 10% for GrimAge in the one set tested. At a median age of 32, clones are rare and explain little.
- Cohorts differ in disease, array and normalisation; some people are in two of the 20 cohorts.

Over 15 pre-registered rounds, 33 of 62 predictions held, and 11 of 26 bold ones. `files/PREDICTIONS.md` scores them all.

## Prediction and use

In a cohort with methylation and deep sequencing: **of the people over 50 in the top 1% of Horvath acceleration, with no array removed, at least 35% will have a clone in more than 20% of their white cells.** Below 20%, we are wrong. This bets that w reads low. At face value, w is 0.20 or more in only 17% of the top 1%.

`python files/code/clonecheck.py betas.csv out.csv` calls clones in a blood cohort of 100 or more arrays, in seconds. It finds some large clones, and is for research only. Group averages need it less: in 75 disease and exposure comparisons, 24 were significant before carriers and noisy arrays were removed, and 23 after.

**To reproduce:** `python files/code/reproduce.py` (needs pandas and numpy; takes seconds) prints the table, Figure 1A and C, and the main numbers of finding 2 from stored per-person values. The full chain needs the GEO data; see `files/HANDOFF.md`.

## Related work

Crofts et al. 2025 (bioRxiv 2025.11.18.689122): clones push methylation to discrete levels. Basrai et al. 2026 (*Nat Commun*): instability at stable CpGs rises with age, follows leukemia burden, and predicts death independently of *DNMT3A* and *TET2* mutations; their data are our sequencing check. Robertson et al. 2019 (*Curr Biol*), Nachun et al. 2021 (*Aging Cell*), Feldkamp et al. 2022 (*Haematologica*) and Soerensen et al. 2022 (*HemaSphere*): mutation carriers and clocks. Uddin et al. 2022 (*Nat Commun*): methylation in *DNMT3A* and *TET2* clones. Scherer et al. 2025 (*Nature*): methylation barcodes of stem cells. Gentilini et al. 2015 (*Aging*): epimutations rise with age.

Data: GEO (accessions in `files/HANDOFF.md`). Clock weights: biolearn 0.9.1. Analysis by Claude (Anthropic); model IDs claude-opus-5-5 and claude-opus-4-8 over the run.
