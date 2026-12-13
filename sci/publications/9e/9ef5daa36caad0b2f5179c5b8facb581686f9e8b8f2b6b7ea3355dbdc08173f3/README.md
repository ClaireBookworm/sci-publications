# A map of the new person helps MEG decoders more than EEG decoders

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** A brain decoder trained on other people must work in a new person, and in MEG it often works badly. We tested this in 14 people who each saw the same pictures in EEG and in MEG. Decoders from 18 strangers worked better in EEG (d′ 0.39) than in MEG (0.20). We then gave each person one spatial map, learned from their brain responses to *other kinds of pictures*. The map raised MEG to 0.39 and EEG to 0.41: a clear gain in MEG, a small one at most in EEG. So much of what makes MEG personal here is not about the picture: the person's other pictures can teach it.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Accuracy for five picture contrasts (d′, mean). Large dots: means with 95% bootstrap intervals. Grey: people. "Own labels": a decoder trained on the person's own pictures of the two classes. "Own pictures" (open dots): see below; not registered.

## Why it matters

Groups that build shared models for EEG and MEG must choose between more people and more data per person. For a new MEG user, about 780 pictures from other categories were worth more than 18 strangers who did the task. For EEG it was the opposite.

## Methods

**Data.** Natural Object Dataset [1]: EEG and MEG on different days, 1,000 to 4,000 pictures per person. No two people shared a picture. The contrasts stay inside one broad group, for example canine vs other animals. Window: 0.06–0.46 s.

**Strangers.** The class difference and noise covariance of all other people, with the test person left out.

**Map.** The strangers' data predict, through picture features (DINOv2), a brain response to each calibration picture. One matrix per person (60 × 60 spatial components in MEG, 40 × 40 in EEG) turns these predictions into the person's real responses. No calibration picture came from the two classes under test. The map then moves the strangers' class difference into the person's sensors. It is pulled to identity; the pilots set this pull, and it was stronger in EEG (penalty 10, or 3 with many pictures) than in MEG (3, or 1).

**Registration.** Five pilot people fixed all settings. Predictions and code were fixed before scoring; times are self-recorded. One published MEG file (person 07) is empty after 40% of its length; the results are the same without that person.

## Results

| Registered prediction (probability) | Difference in d′ [95% interval], people |
|---|---|
| **Primary:** the map helps MEG (0.85) | +0.184 [0.123, 0.242], 13/14 |
| The same in 11 other people with MEG only (29 strangers; 0.80) | +0.146 [0.086, 0.200], 10/11 |
| The own map beats a stranger's map, MEG (0.87) | +0.234 [0.181, 0.285], 14/14 |
| The map helps MEG more than EEG (0.75) | +0.165 [0.086, 0.255], 12/14 |
| Strangers' decoders: EEG beats MEG (0.75) | +0.183 [0.107, 0.274], 13/14 |
| Own labels minus strangers is larger in MEG (0.75) | +0.323 [0.210, 0.460], 14/14 (MEG +0.166, EEG −0.156) |
| The map beats unlabelled whitening, MEG (0.70) | +0.175 [0.111, 0.233], 13/14 |
| The map still helps after correction for head position (0.60) | +0.140 [0.097, 0.187], 13/14 |
| 300 calibration pictures are enough to help MEG (0.60) | Not supported: +0.071 [−0.005, 0.149]; in the 11 others +0.104 [0.059, 0.148] |

EEG showed no loss against own labels, partly because own labels were few. A stranger's map was worse than no map in MEG (−0.049), so part of the third row is harm from the wrong map. In EEG, whitening did as well as the map.

**EEG gains too when pictures are many.** The map added 0.019 [−0.025, 0.056] to EEG in all 14 people, but 0.076 (4/4; MEG 0.145) in the four with most pictures (1,613 to 4,000). The EEG map may thus be smaller, or only harder to learn.

**Person or sitting?** A second registered test used 8 people with MEG on two days; five were the pilots. A map from the other day still helped (+0.120 [0.065, 0.174], 7/8; predicted with 0.88), also with head position corrected (+0.123; 0.78). The three others gained +0.084 on average. The other-day map kept 65% [39%, 90%] of the same-day gain (we had guessed at least 70%). So a large part of the gain belongs to the person; these people do not fix how large.

**Do we need strangers at all?** (Not registered.) The same calibration pictures can also give a decoder directly: predict the person's brain response from picture features, then take the predicted class difference. With settings tuned on the pilots, this reached 0.40 in MEG (0.32 in the 11 others), with no clear difference from strangers plus map tuned in the same way (−0.005 [−0.069, 0.057]; −0.013 [−0.059, 0.026] in the 11 others). In EEG it reached 0.28, below strangers alone (0.39): 0.20 against 0.36 with about 780 pictures, but 0.47 against 0.44 in the four people with most pictures. In MEG the sum of both decoders was best: 0.48, or 0.07 [0.04, 0.11] more than own pictures alone. So the map is one way to use own pictures, not the only one. The noise covariance and the spatial components still came from other people's recordings, as in all arms.

## Limits

- The contrasts are hard: d′ 0.39 is an AUC near 0.61.
- "Own labels" used about 50 to 220 pictures per class in most people (median 93).
- One laboratory, and only natural photographs. Narrow or artificial calibration pictures were not tested.
- The 11 people had served as donors in pilots, and earlier work in this project had scored the EEG of the 14. None had a calibration score before.

## Related work

Much of this was known in part. In studies with both devices in the same people, EEG transferred better than MEG between people in one [5]; in another, MEG stayed slightly better but lost a little more [6]. A personal linear layer helps more, in accuracy points, in MEG than in EEG, for people inside the training set and with different people per device [8]. New people were calibrated with other pictures in fMRI [7], in EEG [2, 3], with small gains in four people with MEG [2], and in encoding models for several devices [9]. MEG was aligned between people on shared tasks [4, 10]. New here: the gain from such a map compared between EEG and MEG in the same left-out people; MEG calibration from other categories in 25 people; and a map from another day.

## Next test

We do not know what the map is. If it is cortical folding, a head model from the person's MRI should replace part of it. If it is the place of visual areas, it should not.

## References

1. Zhang et al. 2025, Sci. Data 12:857; OpenNeuro ds005810, ds005811.
2. Yao et al. 2026, arXiv 2611.16257.
3. Zuo et al. 2026, arXiv 2611.24364.
4. Zhang et al. 2017, www.stat.cmu.edu/~kass/papers/QiongHBM17.pdf.
5. Reichert et al. 2017, 10.3389/fnins.2017.00575.
6. Halme and Parkkonen 2018, PMC6031658.
7. Wang et al. 2025, PMC12286860.
8. Défossez et al. 2022, arXiv 2208.12266.
9. SENSA, 2026, arXiv 2611.28872.
10. Michalke et al. 2023, 10.1016/j.neuroimage.2023.120079.

To reproduce, and for the descriptive predictions: `files/HANDOFF.md`.
