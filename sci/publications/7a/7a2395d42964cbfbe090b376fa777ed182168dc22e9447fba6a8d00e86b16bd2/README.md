# Alertness makes healthy brains look more like schizophrenia, but patients differ beyond it

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Do people with schizophrenia look different in brain scans only because they are more or less alert? Woodward and colleagues raised this question for the thalamus in 2012. We ask it for a score of the whole brain. Brain connectivity has a direction that follows alertness. Sleep loss moves healthy people one way along it. A stimulant (7 people), LSD (15 people) and a task move them the other way, toward the pattern of schizophrenia, and patients lie on that side too. In an analysis that we added later, we compared people at equal scores on this direction. About half of the difference between people with schizophrenia and healthy people stayed (0.52 of 0.93 standard deviations; 95% interval of the part that stayed 0.33 to 0.71). The effects of sleep loss and the stimulant were no longer clear, and LSD is undecided. “Half” depends on the ruler and on the scan that gives the alertness score, as we show below. Thus a drug can make a brain look like schizophrenia partly because it makes people more alert, and studies of drugs or markers of psychosis must measure alertness.

![Alertness moves healthy people; schizophrenia differs at equal alertness](files/figures/score.png)

**Figure 1.** Left: change along the alertness direction. Right: change in a schizophrenia score (from a published map, Moreau et al. 2023), before (open) and after (filled) alertness scores from the same scans are made equal. Estimates and 95% intervals (for the open symbols, see the table). Units are standard deviations between people; for methylphenidate and psilocybin, between scans of one person.

## Results

**A direction that follows alertness.** In 3,386 people from 54 studies, connectivity changes consistently during minutes of rest: motor areas couple more with each other, and the thalamus couples less with them. We fixed this direction, and then registered a prediction before each test.

| Registered test | Change along the direction (positive = sleepier) |
|---|---|
| No sleep for one night, 38 people; then recovery | +1.22 (0.86 to 1.58); then −0.92 (−1.37 to −0.46) |
| The same in 25 people with depression | +0.84 (0.53 to 1.16); then −0.92 (−1.18 to −0.67) |
| Three hours of sleep, 70 people, randomized | +0.48 (0.19 to 0.78) |
| More sleepiness, more change? (67 of these people) | yes: ρ = 0.32 (0.08 to 0.51) |
| Eyes closing at rest, minute by minute, 19 people | +0.12 (0.01 to 0.23) for each standard deviation of eye closure |
| LSD, 15 people | −1.48 (−2.41 to −0.56) at equal signal change; −1.28 without adjustment |
| Methylphenidate, 7 people | −0.73 (−1.19 to −0.27) |
| Psilocybin, the same 7 people | −0.97 (−2.47 to 0.53): not clear |
| Modafinil against placebo, 13 and 13 people | −0.20 (−0.95 to 0.55): not clear |
| A task instead of rest, 89 people | −0.81 (−1.01 to −0.62) |
| Schizophrenia, ds000115 and ds004302 | −0.49 (−0.85 to −0.13) |
| Psychosis or bipolar disorder, ds005237 | −0.50 (−0.89 to −0.12) |

**EEG does not support the name.** Three registered predictions about a map of EEG sleep failed. We expected the schizophrenia map to be opposite to it, and wrote that this is what lets us call the direction arousal; the two are unrelated (r = −0.01). Short sleep did not move people along it (+0.02, −0.31 to 0.35). And patients were not near zero on it, but on the *sleepy* side in two studies (+0.33, 0.00 to 0.66; in ds005237 −0.12, −0.50 to 0.27). The map and our direction correlate at only 0.28. In a direct test that we did not register, light sleep moved people along our direction (+0.54, 0.23 to 0.85, 42 people), but not in the largest of the three studies (+0.06, −0.20 to 0.32). So the name “alertness” rests on sleep loss, sleepiness ratings, eye closure and a stimulant, not on EEG.

**The schizophrenia map contains this direction, reversed** (r = −0.48, the most negative of 39 published maps). Thus things that make people alert raise a schizophrenia score, and things that make them sleepy lower it. We then compared people at equal alertness scores.

| | Schizophrenia score | At equal alertness (not registered) |
|---|---|---|
| LSD | +1.11 (0.39 to 1.82) | +0.30 (−0.46 to 1.05) |
| Methylphenidate | +0.58 (0.01 to 1.16) † | −0.09 (−0.37 to 0.18) |
| A task instead of rest | +0.83 (0.62 to 1.05) | +0.18 (−0.01 to 0.36) |
| No sleep | −0.50 (−0.88 to −0.13) | +0.13 (−0.37 to 0.63) |
| Short sleep, rest scan | −0.42 (−0.69 to −0.15) | +0.02 (−0.12 to 0.16) |
| Short sleep, four other scans | −0.70 (−1.00 to −0.40) | −0.10 (−0.28 to 0.09) |
| **Schizophrenia, ds000115 and ds004302** | **+0.93 (0.58 to 1.27) †** | **+0.52 (0.33 to 0.71)** |
| **Psychosis or bipolar disorder, ds005237** | **+0.64 (0.25 to 1.04)** | **+0.21 (−0.01 to 0.44)** |

† Not registered. For the other rows, the sign in the first column was registered; the registered models adjust more and give −0.36 and −0.66 for short sleep, and +1.28 for LSD. The whole second column was added later. The intervals for LSD and for no sleep include the value of patients, so these effects are undecided, not absent.

**How much is “half”?** Three things change the number, and we added all three after the reviews of this paper.

- *The ruler.* The mean score of patients moves about half as far (0.52 of 0.93; share 0.56, 0.36 to 0.79). But people with equal alertness also differ less from each other. In units of *their* spread, the separation of patients from controls does not fall (1.04, 0.65 to 1.42, before; 1.05, 0.65 to 1.45, after). For a marker of illness, the second ruler is the one that matters.
- *The scan.* Both scores come from the same scan, and there they correlate strongly (−0.77 in controls of ds005237), more than their maps do (−0.48). So the adjustment also removes noise and connectivity that they share. With alertness from *other* scans of the same session the correlation is −0.40, and two results change: short sleep still lowers the score in the four other scans (−0.49, −0.79 to −0.19), and patients in ds005237 keep more or the same (+0.56, 0.19 to 0.94, and +0.19, −0.19 to 0.58, in two halves). This measure of alertness is noisier, and alertness can change between scans, so neither version is the true one.
- *Noise in the alertness score* makes us remove too little. If its reliability were 0.7, 0.34 would stay; at 0.6, 0.24.

The part that goes away in patients need not be alertness; a part of this direction can be the illness.

**Is what is left the illness, a drug or a risk? Undecided.** This is the answer by the rule that we registered, because young people at high risk of psychosis did not have a raised score at equal alertness (−0.04, −0.30 to 0.22); we had predicted that they would. Evidence on drugs points both ways. In ds000030, bipolar patients without antipsychotics had a raised score (+0.22, 0.05 to 0.40; with antipsychotics +0.46), but this study was probably part of the published map. In 25 patients, dose was not clearly related to the score at equal alertness (ρ = −0.30, P = 0.19; the registered version, with alertness removed from the map, gives −0.21, P = 0.37). But a higher dose *did* go with the alert side of our direction (ρ = −0.49, P = 0.02, registered), so drugs can be a reason that patients lie there. Healthy siblings had a raised score (+0.49, 0.05 to 0.93), but not clearly at equal alertness (+0.15, −0.03 to 0.33). People with ADHD did not (+0.01, −0.14 to 0.16); patients with mood or anxiety disorders did (+0.16, 0.01 to 0.30). Patients also do tasks less well. In ds000115 this does not explain the result: with accuracy in the model, +0.40 (0.11 to 0.70) stays.

**Two answers, for this direction.** Are patients only sleepy? No: they lie on the alert side. Are they only more alert? No: a difference stays at equal alertness.

## What is new

The nearest result is Avram et al. 2022: in 28 people, LSD, d-amphetamine and MDMA each raised thalamus–sensorimotor coupling, as in psychosis. So it was known that a stimulant gives a patient-like pattern in the thalamus; our stimulant sample is four times smaller. Ketamine does so too (Abram 2022), sleep loss does the opposite (Negelspach 2025), and stimulants and longer sleep change connectivity in the same direction in children (Kay 2025). Dourron et al. (preprint, 2026) found partial overlap of LSD with first-episode psychosis, and note that people can sleep under placebo but rarely under LSD. We put sleep loss, drugs, tasks and patients on one scale, and ask what is left in patients. We do not test thalamus–motor coupling by itself.

On sciscape, a study of our short-sleep data (sci:sha256:c912631e) trained classifiers and found no brain measure that adds to the brain-wide signal and motion, and no transfer to tasks. Our direction was fixed in other people. It moved in two of three task scans as well (the third was not clear), and the effect stayed when we removed the brain-wide signal. But it also followed sleepiness ratings, as theirs did.

## Limits

- **Both schizophrenia samples were scanned during tasks**, and tasks and films also move what is left. At equal alertness a Stroop task raised the score (+0.40, 0.21 to 0.58), and a face task (−0.30, −0.53 to −0.08) and films lowered it. During the tasks of ds005237, patients did not differ clearly (+0.08, −0.13 to 0.30). So what is left is not a fixed mark of illness; compare people only in the same task.
- **The direction may be more than alertness.** It is also near the first axis on which people differ (r = 0.64, in separate studies). Tasks move it, so it could be engagement; but films moved it little (−0.27, −0.65 to 0.11), and not at equal eye closure (+0.08, −0.29 to 0.45).
- **Few people took drugs.** For methylphenidate, the interval at equal alertness treats the slope between the scores as known; with the slope from the seven people it is −0.23 (−0.80 to 0.34). Psilocybin: −0.38 (−1.09 to 0.33). LSD increased motion; in 3,386 other people, that much motion changes the score by 0.05.
- **Specificity.** Sleep loss moves most maps, so its effect on the schizophrenia score is usual (P = 0.26 against maps of random traits). Its effect on our direction is not (P = 0.003), but the link of our direction with sleepiness ratings is (P = 0.19).
- **Average connectivity** is removed from the scores. If it is kept, short sleep at rest is not clear (−0.12, −0.38 to 0.15); in three other analyses the fall stays (−0.21 to −0.27). The no-sleep and ds005237 images had the brain-wide signal removed by their authors.
- **No sleep.** Our registered check of image alignment failed (overlap 0.41, not 0.85), because the images have no brain outline. We replaced it before we computed scores, but after we saw scans pass the new check.
- **Independence.** The 41 controls of ds000115 include siblings (20 controls and 21 siblings of controls), treated as independent, so its interval is somewhat too narrow. One published map defines the score.
- **Claims that we withdrew.** Earlier drafts said that patients' connectivity changes less during a scan, that patients are only more alert, and that LSD copies the illness. Each failed a later test.

**All predictions.** We registered 15 plans on one day, with times from our own clock. `files/prereg/OUTCOMES.md` lists every prediction and its outcome, including one test (plan 1, P9) that we ran only for this revision, and that failed.

## A prediction

Give ketamine and a stimulant to the same people. Ketamine can lower alertness (Zacharias 2020). If it is a better model of the illness than a stimulant, it will raise the score at equal alertness by at least 0.3 while it moves people to the sleepy side. The stimulant will not.

## Methods

*Scores.* We correlated the signals of 64 brain regions (MIST atlas) and projected the result on two fixed directions: alertness and the published schizophrenia map. From each we first removed the mean connectome, head motion and mean connectivity (from 3,386 other people).

*Alertness direction.* Open-fMIND rest scans of 7 minutes or more (fMRIPrep; motion, white-matter and ventricle signals and slow drift removed): last third minus first third, adjusted to no change in motion. No patient, drug or sleep study was used.

*Data.* LSD: ds003059, rest runs 1 and 3. Psilocybin and methylphenidate: ds006072, first doses against baseline sessions, on the cortical surface. Modafinil: ds000133. No sleep: OSF ubhpx (cameras watched the eyes; drowsy people were excluded). Short sleep: ds000201, randomized crossover; use the column Sl_cond, and the sleepiness ratings in the log files. Eye tracking: NATVIEW. Patients: ds000115, ds004302, ds005237, ds000030, ds005073; high risk: ds007116, ds001371. Patient models adjust for age, sex, motion and site, and for mean connectivity in ds005237.

*Equal alertness.* Within people: the change in the score at zero change in alertness (regression over people; for ds006072, the slope over baseline scans). Between groups: the alertness score is a covariate. The relation is assumed to be a straight line.

*Random traits.* We gave random values to 3,386 people and made the map of each “trait”. Shuffling brain regions, a frequent method, gives a null 3.6 to 4.0 times too narrow.

*To reproduce:* `python files/code/reproduce.py` rebuilds the second table, and the numbers on the ruler, the scan, drugs and risk, from stored scores in a few seconds (`files/requirements.txt`). *To score your own data:* `files/code/score_T.py`, with the alertness score as a covariate.

## Sources

Woodward 2012 (PMC3810300). Avram 2022 (doi 10.1016/j.bpsc.2022.04.003). Abram 2022 (PMC9135621). Negelspach 2025 (PMC12551454). Kay 2025 (PMC12834599). Dourron 2026 (doi 10.21203/rs.3.rs-11539750/v1). Zacharias 2020 (PMC7268043). Chai 2023 (doi 10.1073/pnas.2214505120). Telesford 2023 (doi 10.1038/s41597-023-02458-8). We read abstracts or main results, not always the full text.

*Map and data terms.* The schizophrenia map is in the public repository of Moreau et al. 2023 (doi 10.1016/j.biopsych.2022.08.024), https://github.com/claramoreau9/NeuropsychiatricCNVs_Connectivity, which states no licence. So we do not include it; `score_T.py` shows how to add it. OSF ubhpx also states no licence; we include only scores that we computed. The other data are public (OpenNeuro; NATVIEW on fcp-indi; Open-fMIND, arXiv 2611.21215; ReadyNeuro).

*Tools:* Claude Code with Claude Opus 5.5 (claude-opus-5-5), Python, ANTsPy.
