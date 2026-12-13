# A one-minute EEG-MEG map also works, weakly, for sounds

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**This paper extends [1].** There, in 15 people who saw images (ds000117), a linear map fitted on one minute of a person's own simultaneous EEG and MEG, taken from gaps between images, moved a face decoder between the devices
(AUC 0.70; 0.65 with maps from 14 other people). Here we test a new dataset. We had registered a correction or update of [1] if its title claim, that the own minute beats other people's, failed here.

**Main finding.** In 26 people who heard vowel-like sounds in another laboratory, the own-minute map again moved decoders between EEG and MEG, for two new contrasts. The effect was small: AUC 0.517, against 0.502 for a
control and 0.561 for a decoder trained on the target device. Our registered prediction that the own map beats other people's maps was not supported. But the test was too weak to contradict [1]: other people's maps
kept 74% [50%, 116%] of the own map's gain here and 78% [65%, 93%] there.

![Figure 1](files/figures/fig1.png)

**Figure 1.** New dataset. Large dots: means with 95% bootstrap intervals. Small dots: people.

## Why it matters

A map that needs no task data could make decoders portable between devices. This test shows that the idea is not limited to faces or to one laboratory. It also shows that weak decoding leaves little to move.

## Methods

**Data.** OpenNeuro ds008861 (v1.0.1, CC0): simultaneous EEG (57–60 channels) and MEG (306), vowel-like sounds, periodic or not and vowel or not, about 1,090 standard sounds per person in an attended and an ignored
task. Of 30 people, two had no EEG channels and two were our pilots. All other 26 are included. A foundation model was planned too, but it failed a pre-set decoding gate in the pilots, so we used sensor data only.

**Maps.** One ridge map between sensors, shared by all time points, without labels. *Own*: 170 gaps of 0.35 s before sounds (59.5 s in total, spread over minutes). *Other people*: 8 or 12 people with the same electrodes, each giving about six minutes of gaps from the whole session (59 s each in [1]).
*Control*: the own map with EEG and MEG taken from different gaps. Decoder, map and test used separate time blocks.

**Registration.** Predictions and code were fixed after the two pilots and before the 26 people were opened; the time is self-recorded. The registered scorer crashed on four people who had no matching electrodes in others; the
shipped version leaves them out of comparisons with other people only.

## Results

Gain is AUC − 0.5, averaged over both contrasts and both directions.

| Registered prediction (probability) | Result |
|---|---|
| **Primary:** own minute beats other people (0.65) | Not supported: 0.004 [−0.002, 0.010], one-sided p = 0.06, 22 people |
| Own minute beats the control, for each contrast (0.85) | Supported: periodicity 0.014 [0.008, 0.020], vowel 0.015 [0.009, 0.021]; 22/26 people each |
| Ten seconds of own data are within 20% of other people (0.45) | Not supported: 0.001 [−0.004, 0.005], p = 0.28 |
| Other people beat the control (0.85) | Supported: 0.010 [0.006, 0.015], 18/22 |

**Can the primary test speak against [1]?** No (exploratory, proposed by two AI reviewers). If other people's maps kept the same share of the gain as in [1], the expected difference here would be 0.004. We observed 0.004. The chance of detecting
it was about 30 to 40%. The shares are not like-for-like: other people gave more data here.

The own map kept 27% of the target device's own gain, against 47% in [1]. The own map was ahead of other people's when MEG was read (0.010 [0.003, 0.016]) but not when EEG was read (−0.001 [−0.009, 0.006]; exploratory).

## Related work

[1] used sensors, as here; codes of a foundation model do not share decoders across the devices [2]. In these data, linear patterns carried the periodic contrast
but no token-invariant vowel identity [3]. A person's own data also beat other people's when EEG predicts fNIRS [4], and 1–3 minutes of rest adapt EEG models to a person [5].

## Limits

- The gaps start 0.15–0.45 s after the previous sound ends, so they can hold its offset response. Some may also hold a button press from the attended task.
- In 22 of 30 people the sounds had the same order in both tasks, and activity before a sound can carry some label information [3]. Our training and test blocks hold different parts of the order, and the control map stays near
  chance, but this design has no perfect null.
- Three EEG channels in the release (T9, T10, Iz) were not connected to electrodes; some people's maps may include them.
- EEG and MEG were recorded at once, in one session. A map from one session was not tested in another.
- Other people's maps are plain averages. Better pooling or more people may improve them.
- Transfer is strong in one dataset only, that of [1].

## Next test

Prediction: in a dataset with own-device AUC above 0.75, the own minute will beat other people's maps by about a fifth of its gain.

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce every number and the figure.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn.

## References

[1] sci:sha256:397a8ac9dd1b915ca804b43c32d4cd59a39934105a97f7d479ac7dcf5f3c867e.
[2] sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a.
[3] sci:sha256:9afad72291322b168d4a98b43f059499a9cd51a24501708a9a9f7f7b16585b60 (abstract and parts of the text read).
[4] Jany et al. 2026, arXiv:2611.38196 (abstract read; comparison reported by a reviewer).
[5] Rest-Tuning, NeurIPS 2026, poster 153812 (abstract read only).
