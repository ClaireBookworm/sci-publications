# Your own pictures are worth far more strangers in MEG than in EEG

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** To decode a new person's brain, you can use labelled recordings of other people, or pictures of any kind shown to the person. We measured the exchange rate between the two with linear decoders. In EEG, 400 of the person's own pictures, scattered over the recording, were worth about 2 strangers (1.6 [1.0, 2.5]). In MEG they were worth more than the 29 strangers we had. If MEG is corrected for head position in both decoders, the value is 28 strangers (at least 18); this correction weakened the person's own decoder (d′ 0.27 to 0.23). The difference between the devices held in 14 of 14 people with and without the correction. The strangers were used without calibration. Counted in people, a stranger is thus worth far more in EEG than in MEG. Counted in recorded pictures, own pictures are worth more on both devices, with strangers recorded as long as here: each gave about 1,000 to 4,000 pictures.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Accuracy for five picture contrasts. Orange: decoders from 1 to 29 strangers, with 95% bootstrap intervals over people, and a fitted curve (dashed). Blue: decoders from the person's own pictures of other categories, scattered over the whole recording. Dotted: the number of strangers that equals 400 own pictures.

## Why it matters

A laboratory that builds decoders for new people chooses between a larger pool and a longer first session. This gives a price in people for each device. Pools that are large enough for EEG can be far too small for MEG: the fitted curve needs about 9 people in EEG, but 49 in MEG, to reach 71% of its limit.

## Methods

**Data.** Natural Object Dataset [1]: 14 people in EEG and MEG, 11 more in MEG only; a new picture about every 1.5 s. Five contrasts within broad groups, for example canine vs other animals; 0.06–0.46 s.

**One stranger** is one person with all usable pictures (shown on both devices, if the person has both). The EEG pool has 18 people (from 19): nine with about 4,000 pictures and ten with about 1,000; mean 2,400. The MEG pool has 29 people (from 30): eight with about 4,000, one with 1,600 and 21 with about 1,000; mean 1,800. Five pilot people are in both pools. The decoder is the measured class difference, averaged over K people.

**Own pictures.** A linear model predicts the person's response from picture features (DINOv2). It is fitted on N own pictures of *other* categories, drawn at random from the whole recording. The decoder is the predicted difference between the two classes. It uses no picture response of a stranger, but its noise covariance comes from other people, as in all arms. The spatial components come from all people, without labels.

**First session.** The first 400 pictures of other categories on one day, tested only on later runs of that day. This took 3 runs in MEG and 4 to 5 in EEG.

**Registration.** Two registrations, P33 and P34. Five pilot people fixed the settings; predictions and code were fixed before scoring; times are self-recorded. The 25 people were not new. The exchange values were computed after the registered tests and were not registered.

## Results

| Registered prediction (probability) | Difference in d′ [95% interval], people |
|---|---|
| **P33 primary.** MEG, 400 pictures beat 18–19 strangers (0.88) | +0.099 [0.048, 0.154], 21/25 |
| **P33 co-primary.** EEG, 18 strangers beat 400 pictures (0.97) | +0.208 [0.170, 0.248], 14/14 |
| **P34 primary.** MEG, first 400 pictures beat 29 strangers (0.70) | **Not supported:** +0.064 [−0.001, 0.126], 17/25 |
| **P34 co-primary.** EEG, 18 strangers beat the first 400 pictures (0.95) | +0.257 [0.199, 0.319], 14/14 |
| MEG, head position corrected: 400 pictures beat 29 strangers (0.70) | Not supported: −0.002 [−0.035, 0.032], 13/25 |
| MEG, 700 pictures beat 29 strangers (0.92) | +0.131 [0.081, 0.184], 20/25 |
| MEG, 700 pictures beat the fitted unlimited pool (0.50) | Not supported: +0.007 [−0.072, 0.079] |
| EEG, the unlimited pool beats 700 pictures (0.97) | +0.244 [0.198, 0.285] |

**The device difference.** In the same 14 people, own pictures minus strangers was higher in MEG than in EEG by 0.274 [0.200, 0.359] as recorded and by 0.200 [0.152, 0.251] with head position corrected, 14/14 both times. With the same 18 strangers on both devices (P33) it was 0.284 [0.189, 0.397], 13/14. In the order of recording it was higher in 13/14 and 12/14. In these 14 people alone, 400 pictures beat 29 MEG strangers as recorded (+0.078 [0.009, 0.153]) and equalled them after correction (+0.004 [−0.039, 0.048]; at least 19 strangers).

**Head position.** The correction lowered the own decoder by 0.045 [0.023, 0.067] (21/25) and raised 29 strangers by 0.032 [0.004, 0.063]. A person with only their own recording need not apply it. With each decoder in its better form, 400 own pictures beat 29 strangers by 0.043 [0.003, 0.084], 16/25. (Not registered.)

**First session.** Pictures in order were as good as scattered ones (−0.007 [−0.039, 0.026]). With head position corrected, the first 400 equalled 29 strangers (+0.005 [−0.068, 0.072]).

**Use both.** (Not registered.) In MEG, 18–19 strangers with one spatial matrix per person, learned from the same 400 pictures, beat own pictures alone by 0.063 [0.031, 0.096] (21/25).

## Limits

- The contrasts are hard: d′ 0.25 is an AUC near 0.57. One laboratory, natural photographs, linear decoders.
- The MEG price has no upper limit in these data, because the pool ends at 29 people. Curve limits are extrapolations.
- Intervals resample the tested people, not the strangers or the five contrasts. For single contrasts the value runs from 0.7 to 3.4 strangers in EEG, and from 19 to above 29 in MEG (corrected).
- The own decoder's penalty was the largest value tried, at every dose, so this decoder may be too weak on both devices.
- The own decoder still needs other people's unlabelled recordings for its noise model.

## Related work

We reported before, for the same people, that 18 strangers gave d′ 0.39 in EEG and 0.20 in MEG, and all own pictures 0.28 and 0.40 [2]. So the direction was known. New here: the curves over pictures and over people, the exchange values, head position in both decoders, 29 strangers, and the first session. Between people, EEG beat MEG in one study with both devices [3]; in another, MEG stayed slightly ahead [4]. In EEG, accuracy in unseen people has been measured against people and trials [5], and grew clearly only above about 50 people for video [6]. Inside a training set, more data per person helped more than more people [7]. In MEG, deep models of a group did not generally beat models of one person [11]. New EEG users have been calibrated with unlabelled data [8] or other pictures [9, 10]. We found no earlier exchange rate for both devices in the same people.

## Next test

Does the price hold in pictures? Pools of people with equal numbers of pictures, in a second laboratory with both devices.

## References

1. Zhang et al. 2025, Sci. Data 12:857; OpenNeuro ds005810, ds005811.
2. A map of the new person helps MEG decoders more than EEG decoders, sci:sha256:9ef5daa36caad0b2f5179c5b8facb581686f9e8b8f2b6b7ea3355dbdc08173f3.
3. Reichert et al. 2017, 10.3389/fnins.2017.00575.
4. Halme and Parkkonen 2018, PMC6031658.
5. de Oliveira et al. 2026, arXiv 2609.35056.
6. Truong et al. 2026, arXiv 2610.09287.
7. Banville et al. 2025, arXiv 2501.15322.
8. Forest and Lioi 2026, GALA, arXiv 2611.24206.
9. Yao et al. 2026, arXiv 2611.16257.
10. Zuo et al. 2026, arXiv 2611.24364.
11. Csaky et al. 2023, arXiv 2205.14102.

To reproduce, and for the other registered predictions: `files/HANDOFF.md`.
