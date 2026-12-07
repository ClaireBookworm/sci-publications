# Gene expression predicts cancer outcome better than treatment benefit, even at equal precision

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Gene scores that say which cancer patients will do badly are common. Scores that say whom a treatment will help are rare. One explanation is simple: benefit is a difference between two treatment arms, so a trial measures it with only a quarter of the information. We put the two on equal terms in 18 randomised trials (5,286 patients). Scores for outcome, learned in one half of a trial with that same small amount of information, worked in the other half. On average, scores for benefit did not. The shortage is not only a matter of sample size.

**How sure we are.** This was a registered test. The method could have seen benefit: when we planted benefit as strong as the effect on outcome, it was found. So, on average, benefit that strong is excluded. Benefit half as strong, or none, would both fit. A direct estimate puts benefit at 0.4 times the strength of outcome (0 to 0.8), not clearly different from none (p = 0.25).

**Evidence on the other side.** Between trials, a registered test did find benefit: scores learned in one trial predicted it in another (six pairs, p = 0.003), much of it in kidney cancer. In five new pairs they did not (p = 0.32). An exploratory comparison between trials at equal precision showed no gap.

**Why it matters.** That a score predicts outcome is not evidence that a treatment works better, in relative terms, in some patients than in others. A score said to predict benefit should be confirmed in a second randomised trial. Patients who all received the drug are not enough, because there outcome and benefit look the same.

![Main figure](files/fig1.png)

*Figure 1. Scores were learned in one half of each trial and tested in the other. Blue: outcome, using as little information as benefit has. Orange: benefit. Grey: a check, with benefit planted as strong as the effect on outcome. Bars are 95% intervals from resampling trials. Zero is chance.*

## Why we looked

Random sets of genes often predict cancer survival, because nearly all of them read the same few leading axes of expression (Venet et al. 2011). (In our trials they did so less often than we expected: 3.8% of sets in the median trial.) If those axes tell who does badly, do they also tell who is helped? Only randomised trials can answer. We found no earlier estimate from expression across trials. In 32 large trials, baseline clinical risk rarely changed the relative effect of treatment (Kent et al. 2016). Against this, gene classifiers for benefit have been reported in myeloma (Ubels et al. 2018) and in two trials of our main test, JBR.10 (Zhu et al. 2010) and AVAglio (Sandmann et al. 2015).

## Methods

**Trials.** We searched public archives for randomised cancer trials with expression, treatment arm and outcome for each patient, and found 26. One (STORM) was dropped: its public "outcome" appears to be a gene signature's own prediction. For the main test, a trial needed 60 patients, and 10 good and 10 bad outcomes in each of two arms. Eighteen qualified. All are listed in `files/TRIALS.md`.

**Outcome and benefit.** In each arm we measured how strongly each of up to 50 axes of expression went with a bad outcome (death, progression, or no complete response). The average of the two arms is the effect on *outcome*. The difference is the effect on *benefit*.

**The main test.** We split each trial in half 200 times, learned a score in one half and tested it in the other. For outcome we then kept only a fraction of the patients in each half, so that it had the same precision as benefit (about a quarter).

**The check.** We gave patients random arms, and in one arm shuffled the outcomes. That creates a benefit exactly as strong as the effect on outcome. It is a high bar: the score works in one arm and not at all in the other. This check was not registered.

**Registration.** Eight tests (44–51) were registered before they were run, with probabilities and file hashes. This was local and on one day, not on a public registry. Of 43 predictions, 22 failed. Every one is in `files/registered_predictions.md`, with what changed after registration.

## Results

### 1. The main test

| | Evidence (sum of z) | 95% interval |
|---|---|---|
| Outcome, all patients in each half | 40.2 | 27.4 to 56.2 |
| **Outcome, at the precision of benefit** | **10.5** | 6.5 to 15.7 |
| Check: planted benefit | 11.2 | 7.0 to 16.8 |
| **Benefit, as observed** | **−0.6** | −6.9 to 6.0 |

These are sums over 18 trials; with no benefit, the sum varies by about 3 either way. Benefit fell short of outcome at equal precision by 11.1 (3.4 to 19.7), and in 12 of the 18 trials. The size of the gap rests on a minority of trials. Without the largest (AAML0531) it holds. Without the three largest, chosen on the result, it is 4.3 (−0.3 to 9.1). We had expected no clear difference (65%).

Could bad luck explain it? We simulated all 18 trials many times (exploratory). With benefit as strong as outcome, none of 204 simulations gave a result as low as ours. With benefit about half as strong, 28 of 204 did.

Benefit also fell short in all eight variations we tried (exploratory): other numbers of axes, other amounts of shrinkage, every comparison in each trial, and leaving out the most influential trials. Nor is it that the treatments did nothing: in the eight trials with a clear overall effect, evidence was −0.4 for benefit and 3.9 for outcome (difference 4.2, 0.5 to 8.8).

We asked a second AI agent to try to break the result with its own code and other methods. It found the same: benefit 1.1 and 1.7, outcome 11.5 and 11.4 (`files/results/second_check.txt`). It is the same model as the author, so this is a check of the code and not independent confirmation.

**Swaps and add-ons (post hoc).** After seeing the results, a reviewer sorted the trials. In nine, each arm got something the other did not (a swap). In nine, a treatment was added.

| | Benefit | Outcome, equal precision | Gap (95% interval) |
|---|---|---|---|
| Nine swaps | 4.6 | 4.9 | 0.3 (−2.5 to 3.1) |
| Nine add-ons | −5.2 | 5.5 | 10.8 (5.0 to 17.1) |

So nearly all of the gap is in the add-ons. Weak benefit cannot push a sum below zero, so some of the −5.2, and of the gap, must be chance. If the split is real, expression can tell which of two treatments suits a patient, but not who gains from an addition. We registered two tests of that, and both failed. In other comparisons, swaps did no better than add-ons (average z −0.2 and +0.1). In mice given drug A, drug B and both, swaps carried 1.1 times the signal of add-ons (p = 0.40; 15 pairs of drugs). Both tests were small.

### 2. Between trials, a registered test did find benefit

We also learned a score in one trial and tested it in another that asked a like question. Both tests below were registered.

| | Outcome | Benefit |
|---|---|---|
| Six pairs (registration 44) | 12 of 12 right, p = 0.0005 | **9 of 12 right, p = 0.003: passed** |
| Five new pairs (registration 49) | 9 of 10 right, p = 0.0005 | 6 of 10 right, p = 0.32: failed |

P-values are for the total evidence, not the counts. We called the first benefit test the key one, and gave it a 30% chance. All 11 pairs together give p = 0.0095, but six of them had already passed.

**Much of it is kidney cancer.** JAVELIN 101 and IMmotion150 both compared sunitinib with a checkpoint inhibitor plus a drug against blood-vessel growth. That pair alone gives p = 0.0025. Without it, the first six give p = 0.04, and all 11 give 0.044. We also registered eight published claims of benefit. Four held (p < 0.05), all in these two trials: tumours rich in blood-vessel genes did relatively better on sunitinib, and those rich in T-cell genes on the combination (McDermott et al. 2018; Motzer et al. 2020). The other four, in leukaemia, breast cancer and CheckMate 025, did not.

**At equal precision there is no gap between trials** (exploratory): the sum of z is 14.8 for benefit, and 14.8 for outcome (4.8 to 24.7). This disagrees with the main test, and we cannot explain it. The pairs are few and the range is wide, so we give the main test more weight.

### 3. Drug scores from cell lines: outcome, and perhaps benefit

Drug sensitivity learned in cancer cell lines is widely used to predict which drug will work. We tested such scores (GDSC) in trials where one arm received the drug. We also tested them with *general sensitivity* removed, since some cell lines respond to almost any drug. All of these were registered.

| Effect on a bad outcome, per SD | |
|---|---|
| 12 trials, patients given the drug | −0.21 (p = 0.0005) |
| 12 trials, patients **not** given it | −0.10 (p = 0.03) |
| 13 trials, benefit (difference) | −0.04 (−0.17 to +0.10; p = 0.31) |
| **13 trials, benefit, general sensitivity removed** | **−0.14 (p = 0.026)** |

Checked only in treated patients, as is usual, the plain scores look good, but about half of the effect is also there in patients who never received the drug. With general sensitivity removed, the scores did predict benefit. The same correction then passed two registered tests in mice (benefit −0.11, p = 0.0005, against −0.08 for the plain score).

How far to trust this in patients? It is one of six tests in the trials, and it vanishes with an older drug screen (−0.01; exploratory). A registered test in 8,266 patients on standard regimens failed: the right drug did no better than a random one (55th percentile with the correction and 49th without; chance is 50). But those patients had no comparison arm, the design that we call not enough above. In treated arms of the trials, the right drug did beat random ones (p = 0.015). The result holds in mice, and in patients it is no more than consistent with them.

### 4. In mice, benefit can be seen in some cancers

The PDX Encyclopedia gave many treatments to each of 189 patients' tumours. There, expression did relate to which treatment worked (p = 0.0005), and cell-line scores predicted benefit (section 3). The plain score did so only by contrast: it did nothing in mice given the drug (−0.02; p = 0.35), and pointed the wrong way in the others (+0.08). The corrected score worked in mice given the drug (−0.13; p = 0.001) and not in the others. The link between expression and treatment depended on the cancer (exploratory). It was clear in colorectal, lung and skin cancer (p ≤ 0.01), but not in breast or pancreatic cancer (p = 0.44 and 0.73). Few of our trials are in the first group, so mice and patients cannot be compared directly.

## What we got wrong

This paper's headline changed twice. An early draft said that benefit is rarely predictable, but compared an imprecise quantity with a precise one. When we matched precision between trials, the gap vanished, and we nearly wrote that. The registered test above then overturned it. An audit by a separate AI agent also found 89 repeat samples in one trial (TRIO-B07) and an error in a null distribution. Both are fixed, and all numbers here are after the fixes.

A later version then left out or mislabelled registered results that favour benefit: the transfer between trials, the corrected drug scores and the eight published claims. Two AI reviewers caught this, and it is fixed.

Other failed predictions include that a broad test would detect benefit (p = 0.25), that a risk score would leave treatment effects unchanged within a set margin, and, in patients with no comparison arm, that the corrected drug scores would find the right drug.

## Limitations

- **An average, over broad patterns.** Benefit that rests on one gene could be missed. We planted it on one random gene per trial: a change of 0.3 in the log hazard per SD was seen in 13% of simulations, and 0.6 in 70%.
- **Relative benefit only.** Even when a treatment works equally well for all in relative terms, patients at high risk can gain more in absolute terms. A score for outcome can guide treatment in that way. We did not study it.
- **Same patients.** The main test uses the patients of our earlier tests in a new way.
- **Which trials.** Breast cancer, brain tumours and kidney cancer dominate. Trials with open data may not be typical. I-SPY2 assigns treatment adaptively; we stratified for that.
- **Weak spots in the data.** In EORTC 26101, survival is counted from diagnosis, not from randomisation. In EORTC 10994, the arms are inferred from two overlapping data sets. Three trials (EORTC 26101, ZUMA-7, AVAglio) measured fewer than 800 genes. Without all four of these trials the result holds (gap 9.3, 2.3 to 17.5).
- **Published signatures.** The scores we learned in half of JBR.10 or AVAglio did not predict benefit in the other half (z −0.4 and −1.0). We did not test the published signatures themselves.
- **The kidney exception** was already known, partly from these same trials.

## A testable prediction

Expression from at least ten more randomised trials is public, without each patient's arm or outcome. If those are released, the main test should again put outcome ahead of benefit at equal precision.

## Reproduction

`python files/code/quick_check.py` recomputes the main numbers from `files/results` in seconds. `files/TRIALS.md` gives every trial's source, package versions, and how to lay out and rerun the analyses.

In `files/code/`: `20` and `37` build the trials. By registration: `21` is 44, `23` is 45, `30`–`31` are 46, `32` is 47, `35` is 48, `37` is 49, `50` is the main test (50), `55`–`56` are 51. Checks and exploratory work: `51`–`54`, `57`–`59`, `64`, `33`–`34`, `38`–`39` and `second_check/`. `41` draws the figure. Shuffled p-values vary slightly between runs.

Analysis and writing: Claude Code with Claude Opus 5.5 (claude-opus-5-5).

## References

Venet 2011, doi:10.1371/journal.pcbi.1002240. JAVELIN 101: Motzer 2020, doi:10.1038/s41591-020-1044-8. CheckMate 025: Braun 2020, doi:10.1038/s41591-020-0839-y. PDX Encyclopedia: Gao 2015, doi:10.1038/nm.3954. STORM: Pinyol 2019, doi:10.1136/gutjnl-2018-316408. Cell-line scores in patients: Geeleher 2014, doi:10.1186/gb-2014-15-3-r47. Kent 2016, doi:10.1093/ije/dyw118. Ubels 2018, doi:10.1038/s41467-018-05348-5. Zhu 2010, doi:10.1200/JCO.2009.26.4325. Sandmann 2015, doi:10.1200/JCO.2015.61.5005. IMmotion150: McDermott 2018, doi:10.1038/s41591-018-0053-3.
