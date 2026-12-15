# The more you record yourself, the less strangers' short recordings are worth

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Other people's brain data can improve a decoder of your own EEG. Should they come from a few long recordings or from many short ones? In 38 people in Sydney the answer depended on how much the user had recorded. We gave each user 44,000 strangers' trials: 11,000 from each of 4 people, or 1,189 from each of 37, drawn at random from their sessions. With 200 own pictures, many short recordings helped as much as few long ones (0.99 [0.94, 1.05] of the gain). With all 14,162 own pictures they gave only 0.55 [0.43, 0.65] of it (0.38 [0.14, 0.58] with a second way of choosing settings). We also asked how many trials of longer recordings give the same gain. By this measure, averaged over three totals (1,189, 3,445 or 6,890 trials each; geometric mean), short recordings were worth 108% [86, 130], 97% [80, 114], 78% [67, 92] and 47% [39, 59] of their size to users with 200, 400, 1,600 and 14,162 own pictures (second way: 110%, 99%, 84%, 37%). This finding is from one laboratory. In a second one, in Berlin, our frozen prediction failed: nine thinner recordings beat three full ones, and the role of own data stayed open.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Sydney, 38 users, settings chosen on the user's own class pairs. **a.** Worth of 37 short recordings: trials in fuller recordings (4, 9 or 18 people) that give the same gain, divided by the trials of the short ones. **b.** The gains in d′ at 44,000 trials. Short recordings are trials drawn at random from a session; for consecutive minutes see Results. Lines: 95% intervals over people and four random draws. Points are moved slightly sideways.

## Why it matters

At an equal total, studies disagree on whether more people or longer recordings help a new user [1–4]. In those we read, the amount of the user's own data was not varied separately. If it matters, part of the disagreement may come from there. If it holds elsewhere, short recordings of many people would do for newcomers, and users who record a lot themselves would need strangers who did so too.

## Methods

**Data.** THINGS-EEG1 [5]: pictures shown once, ten a second; 17 electrodes at the back of the head; ten 40-ms means from 0.06 to 0.46 s. Each user's strangers are the other 37 people.

**Own model.** Ridge regression from picture features (DINOv2, 100 components) to EEG, with priors over picture features and over place and time from the user's own pictures. Test: two object classes left out of every fit, 123 pairs, single responses.

**Strangers** give two priors [6]: which picture features matter, and where and when a response appears. Each can be estimated person by person, from the pooled model, or as the sum of both. Every case could choose its estimate, because a person-by-person estimate from short recordings is poor even if people are alike.

**Worth.** Gains of 4, 9 and 18 strangers with longer recordings give a curve against the total number of trials. The worth of short recordings is the total on that curve with the same gain, divided by their own total.

**Tuning.** Estimate, penalty and mix were chosen on other class pairs of the same user ("own settings", in the text) or from the other users. A prediction counts only if it holds with both.

**Registration.** Every test marked as registered had its predictions and code fixed before it was scored (self-recorded times). All people had been scored before in other designs. An internal AI reviewer of the swarm found the dependence on own data in our results and proposed most of the tests that followed. Some tests were registered when part of their data was known: the one marked "primary for the title" after two of its three cells had been scored, so mainly its interval was open; and P95 with the worth at 1,600 and all own pictures known, so that its order was open only for 200 and 400.

## Results

| Registered prediction (probability) | Result: own settings; other users' settings |
|---|---|
| P90. At 44,000 trials 37 short recordings beat 4 long ones, both priors (0.55) | **Not supported:** ratio of gains 0.86; 0.86 |
| P91. More people do not help at 127,000 and 255,000 trials: upper limit of the ratio below 1.10 (0.55) | Supported: 0.89 [0.81, 0.97], 0.98 [0.94, 1.02]; 0.91, 0.96 |
| P92. Over 11 splits: exponent of people minus that of trials per person has an upper limit below 0.10 (0.85) | Supported: −0.03 [−0.05, −0.01]; −0.02 [−0.05, 0.02] |
| P92. Consecutive short recordings do worse than trials spread over a session (0.70) | **Not supported:** 0.84 against 0.79; 0.80 against 0.78 |
| **P92, primary for the title** (registered after two of its three cells were scored). Consecutive: worth lower with all own pictures than with 1,600 (0.70) | Supported: ratio 0.59 [0.42, 0.92]; 0.28 [0.17, 0.48] |
| **P93, Berlin, primary.** Ratio of gains falls with own data, interval below 0 (0.40) | **Not supported:** −0.04 [−0.12, 0.05]; +0.05 [−0.06, 0.21] |
| P93. Ratios as predicted from Sydney, 0.86 to 0.88 and 0.71 to 0.79 (0.50) | **Not supported:** 1.12 [1.04, 1.19] and 1.08 [0.95, 1.21]; 1.07, 1.13 |
| P93. Worth lower with all own pictures (0.65) | **Not supported:** ratio 0.76 [0.55, 1.06]; 1.12 [0.78, 2.59] |
| **P95, primary.** With 200 own pictures, 37 × 3,445 trials are worth more than 100% (point value) (0.45) | Supported: 116% [85%, 145%]; 123% [91%, 149%] |
| P95. Mean worth higher with 200 own pictures than with 1,600, interval above 1 (0.55) | Supported: ratio 1.38 [1.21, 1.55]; 1.31 [1.15, 1.50] |
| P95. Mean worth falls in order over 200, 400, 1,600 and all own pictures (0.55) | Supported: 108, 97, 78, 47%; 110, 99, 84, 37% |
| P96. A rule (worth depends on the length of a stranger's recording relative to the user's own) predicts 200 and 400 own pictures better than length alone (0.60) | Supported: error 0.14 against 0.37; 0.26 against 0.43 |
| P96. The same rule predicts Berlin's change with own data (0.50) | **Not supported:** 0.76 as predicted (0.79), but 1.12 (0.74) |
| **P94, primary.** Planted strangers, alike in features and different in topography, show the pattern too (0.75) | Supported: ratio all / 1,600 own pictures 0.69 [0.58, 0.82]; 0.49 [0.32, 0.71] |
| P94. They show at least half of the real pattern (point value) (0.50) | Supported: 69% [34, 110]; 100% [42, 242] |

Not shown: the primary predictions of P89 and P90 failed, and so did P89 H4, P90 H2 and H3, P91 H2, P92 H2, P93 H2 and H5. All are in `files/HANDOFF.md`.

**Really short recordings.** 1,189 trials are about three minutes. When each stranger gave consecutive minutes, and everything about that stranger came from these minutes only, 37 short recordings were worth 65% [55%, 80%] with 1,600 own pictures and 39% [27%, 62%] with all. Their gain was 0.87 [0.82, 0.94] and 0.69 [0.56, 0.85] of that of 4 long recordings (second way 0.88 and 0.36 [0.13, 0.58]). With all own pictures and the first way, consecutive minutes thus did better than trials spread over a session (0.69 against 0.55), and the fall was weaker, but it was there.

**Every draw.** The worth fell in the same order in each of the four draws with both ways, although at 200 own pictures it ranged from 78% to 130% between draws.

**In d′ the loss is small.** (Not registered.) At 44,000 trials the short recordings gave 0.001, 0.004, 0.009 and 0.006 less than the long ones with 200, 400, 1,600 and all own pictures. What grows steadily is the share that is lost, because strangers add less and less (0.13 down to 0.01).

**Not a rule yet.** Length and number of people change together at an equal total, so the P96 rule could as well be about the number of people. Its failure in Berlin means we do not claim it.

**Why?** We planted strangers who share one set of feature weights, have the real signal strength and differ in topography as much as real people do, in real noise. For both priors together they showed a similar fall: 69% [34, 110] of the real one on a log scale (second way 100% [42, 242]). For the feature prior alone they did not (8% and 7%). And they missed the level: planted short recordings were worth about twice as much as real ones (1.9 [1.5, 2.4]; 1.7 [1.2, 2.4] times); with 1,600 own pictures they even beat long ones (121% against 63% for real ones at 44,000 trials). So estimation noise can produce such a fall. It does not explain why real short recordings are worth so little. Two earlier designs of this control were stopped before scoring, because they could not have failed or did not match real people.

**Berlin.** In THINGS-EEG2 [7], with the recordings and own models of our earlier paper [10], nine strangers with a third of the pictures beat three with all pictures. The "thin" recordings there still had 19,000 trials each, more than a full Sydney recording, and three strangers are few: in the same data, without any data of the user, decoding at a fixed total rose from one to three to five people and then stayed flat [9]. Our Sydney comparison starts at four. The authors also whitened the electrodes separately in each recording session, which can blur "where". We cannot tell these reasons apart here. A registered test with shorter Berlin recordings (P97) was running when this was written.

## Limits

- One laboratory shows the effect; the other does not confirm it. Users and strangers come from the same group of people.
- Short recordings were cut from long ones. Somebody who comes for three minutes may differ.
- The number of people and their trials cannot be varied separately at an equal total.
- Linear models, one picture network, 17 electrodes. The user's whole unlabelled session set the whitening.

## Related work

EDAPT [1] comes closest. It split equal totals between people and trials in nine datasets, once without any data of the user and once after fine-tuning on the user's data, and saw in both that the total counts and the split hardly matters. It did not test whether the two differ. Nunes de Oliveira et al. [2] call the number of people "the binding constraint", but saw mostly ties at equal volume. Bomatter and Gouk [3] found that people beat data per person in two of three tasks; Banville et al. [4] that more people add little. In brain-wide association studies people and scan time are interchangeable at first, then people matter more [8]. HiFuse [9] varied the number of people at a fixed total for users without own data. Cioba et al. [11] give theory for many small against few large tasks at a fixed budget. New here: the value of a split against a graded amount of own data (200 to 14,162 pictures), expressed in trials, with a registered test; for linear priors.

## References

1. Haxel et al. 2025, EDAPT, arXiv 2508.10474.
2. Nunes de Oliveira et al. 2026, Scaling Laws for EEG Decoding, arXiv 2609.35056.
3. Bomatter and Gouk 2025, Is Limited Participant Diversity Impeding EEG-based Machine Learning?, arXiv 2503.13497.
4. Banville et al. 2025, Scaling laws for decoding images from brain activity, arXiv 2501.15322.
5. Grootswagers et al. 2022, Sci. Data 9:3; OpenNeuro ds003825 (CC0).
6. Correction: strangers' brains replaced half of a person's 14,000-picture EEG recording, not 13,000, sci:sha256:542a4834820b11cb44948f613f1bb965352367371b6f8fbf76b58ce713a759dd.
7. Gifford et al. 2022, NeuroImage 264:119754; preprocessed data, OSF anp5v.
8. Ooi et al. 2025, Longer scans boost prediction and cut costs in brain-wide association studies, Nature, 10.1038/s41586-025-09250-1 (abstract read).

9. Zhang et al. 2026, HiFuse, arXiv 2612.12650 (Table S4).
10. Repeats or new pictures: strangers' brains add almost the same to your EEG decoder, sci:sha256:ca22d794b07e0797aeddb7918e3eabafd18b9d4997cf3a15a78e21feb345bcbc.
11. Cioba et al. 2022, How to distribute data across tasks for meta-learning?, arXiv 2103.08463 (abstract read).

To reproduce: `files/HANDOFF.md`.
