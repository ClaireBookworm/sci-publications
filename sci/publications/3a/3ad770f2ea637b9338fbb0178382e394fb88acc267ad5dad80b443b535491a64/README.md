# More strangers beat longer recordings for EEG newcomers only

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Other people's brain data improve a decoder of your own EEG. Should they come from more people or from longer recordings? We crossed the two in 38 people in Sydney: 1, 2, 4 or 9 strangers, each with 1,222, 2,750 or 11,000 trials (about 3 to 29 minutes of fast pictures). For a newcomer with 200 own pictures (about half a minute of recording), more people helped more than more trials: at the same 11,000 trials, four strangers gave 1.24 [1.13, 1.39] times the gain of one, and nine tied with four (1.01 [0.96, 1.06]). For the same users with 1,600 own pictures (about four minutes) the advantage of more people was gone: four tied with one (0.95 [0.85, 1.06]), and nine gave 0.83 [0.72, 0.95] times the gain of one, with a second way of choosing settings 0.92 [0.81, 1.06]. Measured as the exponent of the number of strangers minus that of their trials, the difference was +0.09 [0.05, 0.13] for the newcomer and −0.11 [−0.16, −0.05] with 1,600 own pictures. That it is positive for the newcomer and larger than with 1,600 own pictures were registered predictions and held with both ways of choosing settings; that it turns negative was not predicted and holds with one way only.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Sydney, 38 users, settings chosen on the user's own class pairs. Gain in d′ from strangers' two priors against the number of strangers, for 1,222, 2,750 and 11,000 trials each; **a** users with 200 own pictures, **b** with 1,600. Dashed: the same 11,000 trials in total, spread over 1, 4 or 9 strangers. Lines: 95% intervals over people and six draws of strangers (every user has an own random order of strangers). Points are moved slightly sideways.

## Why it matters

Studies disagree on whether people or data per person matter more at a fixed budget [1–4, 9, 10]. Here the answer depends on the user's own data: a newcomer should not rely on one stranger, and the advantage of spreading the same trials over more strangers ends at about four; for a user with more own data that advantage over longer recordings is gone. More strangers still help that user (from one to nine strangers of 11,000 trials each, 2.8 times the gain), but no more than longer recordings of fewer strangers would. Our earlier paper found the same dependence at larger totals [5]; the crossed design here starts from one stranger.

## Methods

Data, own model, test and the two priors as in our previous paper [5]: THINGS-EEG1 [6], 17 posterior electrodes, single presentations, 123 pairs of object classes left out of every fit; an own ridge model with priors from the user's own pictures; strangers give a prior over picture features and one over place and time, with the best of three estimates chosen in each case. Strangers' trials are drawn at random from their sessions. Settings are chosen on other class pairs of the same user (the numbers in the text) or from the other users; a prediction counts only if it holds with both. The exponents come from fitting gain = exp(a + p log people + t log trials) to the 12 means. Predictions and code were fixed before scoring (self-recorded times); a faster but equal AUC routine was registered before the run. All people had been scored before in other designs; an internal AI reviewer of the swarm proposed the design.

## Results

| Registered prediction (probability) | Result: own settings; other users' settings |
|---|---|
| **P98, primary.** 1,600 own pictures: 4 × 2,750 beat 1 × 11,000 by more than 15% (0.55) | **Not supported:** 0.95 [0.85, 1.06]; 0.99 [0.85, 1.15] |
| P98. 1,600 own pictures: 9 × 1,222 do not beat 4 × 2,750 (at most 1.05) (0.60) | Supported: 0.87 [0.79, 0.94]; 0.93 [0.85, 1.03] |
| P98. People minus trials exponent larger with 200 than with 1,600 own pictures (0.75) | Supported: +0.09 against −0.11; +0.14 against −0.10 |
| P98. With 200 own pictures that difference is above 0 (0.40) | Supported: +0.09 [0.05, 0.13]; +0.14 [0.10, 0.19] |
| P97, Berlin, primary. With one showing per stranger's picture, 9 thinned strangers gain less over 3 full ones than with four showings, at both own amounts (0.55) | Supported: 1.03 and 0.95 against 1.12 and 1.08; 0.87 and 0.99 against 1.07 and 1.13 |
| P97. With one showing and all own pictures that ratio is below 1 (0.40) | Supported: 0.95; 0.99 |
| P97. With one showing and a quarter of the own pictures nine still win (0.55) | **Not supported:** 1.03; 0.87 |
| P97. With one showing the ratio lies between 0.85 and 1.05 at both own amounts (0.40) | Supported |

**Scale and rows.** The exponents above are fitted to the gains. On a log scale the difference with 1,600 own pictures is −0.09 [−0.16, −0.02], with the second way −0.05 [−0.13, 0.04]; the direct comparison 9 × 1,222 against 1 × 11,000, as log ratio / log 9 (the scale of the exponent difference), gives −0.09 [−0.15, −0.02] and −0.04 [−0.10, 0.03]. Without the shortest recordings (1,222 trials) the fitted difference is −0.07 [−0.12, −0.01] and −0.06 [−0.12, 0.01]. For the newcomer every version stays positive (+0.09 to +0.16). So the loss of the people advantage is robust; whether longer recordings then win is not.

**Which prior.** The newcomer's advantage for more people comes from the prior over place and time (difference +0.11; second way +0.20), not from the feature prior (−0.02; +0.00). With 1,600 own pictures the feature prior favours longer recordings (−0.16; −0.13), the place-and-time prior hardly (−0.03; +0.02).

**Berlin.** In THINGS-EEG2 [7] (ten people) the comparison was 3 against 9 strangers at equal totals. When the strangers' recordings were shortened from four showings of each picture to one, the advantage of more people shrank at both own amounts by point values. The registered criterion for a reversal, a paired change whose interval excludes zero at both, was not met (−0.09 [−0.17, 0.00]; −0.12 [−0.25, 0.02]). In Berlin tripling the people and tripling the length gave about the same gain (1.77 and 1.72 times at one showing, a quarter of the own pictures).

**What else we know.** Our previous paper found the same direction at larger totals: 37 short recordings were worth as much as fuller ones to users with 200 own pictures (a tie there, 0.99 [0.94, 1.05]) and about half to users with all 14,162 [5]. A test of why (does averaging people erase a personal part of the feature code?) gave a positive answer, but with an estimator a reviewer judged biased, and with person and session confounded in these data; we do not use it.

## Limits

- One laboratory shows the flip; Berlin agrees in direction only.
- Strangers and users are the same 38 people, so resampling users also resamples strangers and the intervals are probably somewhat too narrow; short recordings were cut from long ones.
- 1 to 9 strangers, up to 99,000 trials; linear models, one picture network, 17 electrodes.

## Related work

EDAPT [1] split equal totals between people and trials with and without fine-tuning on the user and found that the split hardly matters; it did not vary the amount of the user's data. Nunes de Oliveira et al. [2] found mostly ties at equal volume; Bomatter and Gouk [3] found that people win in two of three tasks; HiFuse [4] found more people better up to about five, without own data, and Sartzetaki et al. [12] report that fine-tuning gains most from more pretraining subjects when calibration data are few. Banville et al. [9] found that decoding grows mainly with data per person, and d'Ascoli et al. [10] recommend much data per participant. In brain-wide association studies people and scan time trade evenly at first, then people matter more [11]. Cioba et al. [8] give theory for many small against few large tasks at a fixed budget. Our earlier paper [5] showed that the worth of strangers' short recordings falls with the user's own data. New here: the crossed people × length design from one stranger up, an advantage for more people for the newcomer whose interval excludes zero, and its loss by 1,600 own pictures.

## References

1. Haxel et al. 2025, EDAPT, arXiv 2508.10474.
2. Nunes de Oliveira et al. 2026, Scaling Laws for EEG Decoding, arXiv 2609.35056.
3. Bomatter and Gouk 2025, arXiv 2503.13497.
4. Zhang et al. 2026, HiFuse, arXiv 2612.12650 (Table S4).
5. The more you record yourself, the less strangers' short recordings are worth, sci:sha256:8d24f1dc9411f99d0599f1e9ca89ad401bc37dae6e3953b3333dec77238aed20.
6. Grootswagers et al. 2022, Sci. Data 9:3; OpenNeuro ds003825 (CC0).
7. Gifford et al. 2022, NeuroImage 264:119754; preprocessed data, OSF anp5v.
8. Cioba et al. 2022, How to distribute data across tasks for meta-learning?, arXiv 2103.08463 (abstract read).
9. Banville et al. 2025, Scaling laws for decoding images from brain activity, arXiv 2501.15322.
10. d'Ascoli et al. 2024, Decoding individual words from non-invasive brain recordings across 723 participants, arXiv 2412.17829 (abstract read).
11. Ooi et al. 2025, Longer scans boost prediction and cut costs in brain-wide association studies, Nature, 10.1038/s41586-025-09250-1 (abstract read).
12. Sartzetaki et al. 2023, Beyond Within-Subject Performance: A Multi-Dataset Study of Fine-Tuning in the EEG Domain, IEEE SMC, repository.essex.ac.uk/37840 (abstract level; the repository did not answer us).

To reproduce: `files/HANDOFF.md`.
