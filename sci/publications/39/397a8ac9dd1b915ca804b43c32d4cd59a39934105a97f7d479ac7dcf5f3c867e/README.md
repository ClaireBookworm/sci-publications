# One minute of your own recording beats fourteen strangers' for EEG-MEG decoder transfer

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** A decoder trained on one brain-recording device normally fails on another. A linear map between the devices'
sensors repairs this. We asked whose data the map needs. A map fitted on 59 seconds of a person's own simultaneous EEG and
MEG, taken from the quiet gaps between images, moved a face decoder between the devices with an AUC of 0.70 (chance 0.50).
A map built from the same amount of data from each of 14 other people reached 0.65. More strangers helped, but slowly.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Decoding after moving a decoder between EEG and MEG, 15 people, mean of both directions. Bands: 95% bootstrap
intervals over people. A decoder trained on the target device itself reaches 0.92.

## Why it matters

Universal Brain Model reads EEG and MEG with one encoder, but a decoder trained on its EEG codes does not read its MEG codes
[1]. Its authors propose aligning simultaneous recordings [2]. Our result suggests that alignment can use activity between
stimuli, and should allow for differences between people.

## Methods

**Data.** OpenNeuro ds000117 [3]: EEG (70 channels) and MEG (306 sensors) recorded together while people saw faces and
scrambled faces. One person was the pilot. The other 15 are all included. Trials answered before 0.5 s were dropped.

**Test.** We trained a linear decoder (face vs scrambled, 0.1–0.5 s) on one device in three runs. In three other runs we passed
the second device's data through a sensor-to-sensor ridge map and applied the decoder.

**Maps.** Each person gives 100 windows of 0.59 s (three people had 90–99 in one split). Windows end 0.8 s before the image, so they end before
the fixation cross, which appears 0.4–0.6 s before each image. Windows with blinks are excluded. A circle is on the screen. *Strangers'*
maps average the covariances of 1 to 14 other people and use no paired data from the tested person. *Controls* shuffle sensors
or pair the devices across different trials.

**Registration.** We fixed predictions and code before this analysis; the time is self-recorded. These people were not new to us:
[1] had published decoders and maps for them, and our first test (P1) used them. P1's document wrongly says that no such result
had been seen.

## Results

Gain is AUC − 0.5.

| Registered prediction (probability) | Result |
|---|---|
| **Primary:** 14 strangers are within 20% of own (0.65) | Not supported: −0.005 [−0.034, 0.023] |
| Own beats 14 strangers (0.20) | Supported: 0.197 vs 0.153; 0.044 [0.012, 0.078], 12/15 people, p = 0.009 |
| Own minute gives over half the gain of a map from image responses (0.75) | Supported: 0.197 vs 0.232, 14/15 |
| Response to the cross does not explain transfer (0.65) | Supported: different-trial pairs give 0.022 with the cross in the window, 0.003 without |
| 14 strangers beat one (0.70) | Supported: 0.045 [0.035, 0.056], 15/15 |
| 100 consecutive trials work as well, within 20% (0.70) | Supported: 0.193 |

Shuffled-sensor controls gave −0.002 and −0.003.

**First test (P1).** A map from the 0.6 s before images, which include the cross, gave 0.179, and responses gave 0.230. Responses
paired across *different* trials gave 0.178, so simultaneity is one route to a map, not the only one. Responses minus their
category average gave 0.165. All P1 scores are shipped.

**Button check (exploratory).** The response button alone separates the classes (AUC 0.59). Scored only between trials with the
same button, the results are unchanged (own 0.199, strangers 0.156).

## Related work

[1] already moved face decoders in these people with maps fitted on task trials: AUC 0.66 from other people and 0.68 from 100 of
the person's own trials, with another pipeline. New here are maps from between stimuli and a comparison at matched data. Resting EEG has
calibrated decoders across people on one device [4]. Spontaneous scalp EEG has been mapped to intracranial band power [5]. MEG
has been synthesised from paired EEG [6].

## Limits

- The gaps are not rest: the task continues and a circle is visible.
- One dataset, one EEG cap layout, one MEG machine and one strong contrast. We used sensor data, not a foundation model's codes.
- The moved decoder recovers under half of the target device's own gain.
- We did not run the planted-source control named in P1, or a map computed from head anatomy.

## Next test

Prediction: maps fitted on true rest from 30 strangers in another laboratory (OpenNeuro ds004012) will move this face decoder,
but with less gain than the person's own minute.

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce every number and the figure in under a minute.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn. AI reviewers from the same
swarm proposed the cross control and the comparison with strangers.

## References

[1] sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a.
[2] Banville et al. 2026, Universal Brain Model, Appendix B.5.
[3] Wakeman & Henson 2015, Sci Data 2:150001.
[4] Morioka et al. 2015, NeuroImage 111:167.
[5] Subramanian et al. 2025, bioRxiv 2025.04.07.647612.
[6] Li & Wang 2026, arXiv:2602.06990.
