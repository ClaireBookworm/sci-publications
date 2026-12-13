# Decoders trained on MEG read other people's EEG in another laboratory

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** MEG is recorded in few laboratories, EEG in many. We show that decoders trained on MEG can read EEG, on new people, in another laboratory. We trained decoders on the MEG of 15 people and
carried them to EEG electrodes with one linear map, learned from simultaneous EEG and MEG recorded between images. In the EEG of 38 people recorded elsewhere, faces against scrambled faces reached an AUC of 0.73
(chance 0.50), above chance in all 38. The same map carried an unrelated decoder, left against right hand, at 0.65, in 37 of 38. Decoders trained on the first group's EEG reached 0.75 and 0.72. The new
people gave no labels and no calibration recording. Fixed textbook rules can do as well or better on these two responses, so the test shows that decoders transfer, not that MEG labels are needed.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Decoding in the EEG of 38 people who took no part in training. Large dots: means with 95% bootstrap intervals. Small dots: people. All rows use one map and one electrode match.

## Why it matters

Even a foundation model that reads both devices does not move a decoder between them [1]. We showed before that a map from gaps between images moves a person's *own* decoder, in the first group used here [8]. New here: the
labels come from other people, and the test is in another laboratory. A small group recorded with both devices can act as the bridge. It should matter most where neither a textbook rule nor a good model of the stimulus exists.

## Methods

**Bridge and labels.** OpenNeuro ds000117 [2]: 15 people, simultaneous EEG (70 electrodes) and MEG (306 sensors), about 880 images, answered with the left or right index finger. The map is a ridge regression
between sensors, shared by all time points, fitted without labels on windows that end 0.8 s before an image. Decoders are ridge classifiers, 0.1–0.5 s after an image (faces) or −0.12 to 0.08 s around the press (hands;
13 people, as one had too few fast presses and one apparently had swapped button codes).

**New laboratory.** ERP CORE [3]: 40 people, 30 electrodes, 80 images each of faces, scrambled faces, cars and scrambled cars, and about 400 presses in a flanker task. Two people were pilots; the other 38 are all included.
Electrodes were matched by position (median 8° apart). From a new person we used only the unlabelled mean of their trials.

**Comparisons.** *Direct*: the same decoder trained on the first group's EEG. *Control*: 200 random sign combinations of 15 mismatched maps, one per person, each pairing EEG and MEG windows from different moments. Predictions and code were fixed before the 38 people were opened for
each task (times self-recorded). Later analyses (textbook rules, group size, separate groups) reuse them.

## Results

Gain is AUC − 0.5. Every registered prediction below was supported.

| Registered prediction (probability) | Faces vs scrambled | Left vs right hand |
|---|---|---|
| **Primary:** MEG labels keep over half the gain of EEG labels (0.65; 0.65) | 0.234 vs 0.252; margin 0.108 [0.085, 0.132], 34/38 | 0.146 vs 0.221; margin 0.036 [0.017, 0.056], 25/38 |
| They beat the person's median control (0.85; 0.90) | 38/38 | 37/38 |
| Their mean beats 95% of 200 control maps (0.80; 0.80) | Best of all (next 0.123) | Best of all (next 0.110) |
| *Not a prediction:* share of the EEG-label gain | 93% [84%, 103%] | 66% [58%, 74%] |

Faces against cars, which share a button, were decoded weakly (0.075 [0.040, 0.111], 28/38; registered). Hands were decoded as well when the flankers pointed to the other hand (0.152; registered). A negative control,
scrambled faces against scrambled cars, stayed at chance for the translated decoder (−0.007 [−0.023, 0.009]); the EEG-trained one was below chance (−0.045 [−0.066, −0.026], 9/38). The translated face decoder also read cars
against scrambled cars (AUC 0.67 [0.64, 0.70], 36/38; exploratory, proposed by a reviewer). So it largely separates intact from scrambled pictures, with a smaller face-specific part.

**Textbook rules** (chosen by the reviewer, no training). *Hands*: C3 minus C4 gave an AUC of 0.74 in the 100 ms before the press and 0.68 in our window. *Faces*: mean negative voltage at six occipito-temporal
electrodes, 130–200 ms, gave 0.79; the ERP CORE paper's rule (PO8, 110–150 ms) gave 0.61. The translated decoders were below the best rules by 0.090 [0.054, 0.128] and 0.053 [0.024, 0.084]. The same face rule read faces against cars at 0.62, above the
translated 0.58.

**Who must be recorded with both devices?** Not the labelled people: with separate groups for the map (7 people) and the MEG labels, 97% [95%, 99%] (faces) and 93% [89%, 97%] (hands) of the gain of overlapping groups of the same size remained (registered; AUC 0.70 and 0.63; worst of 40 splits: gains 0.122 and 0.058). Four people
for the map kept 88% and 87% on average (registered), but over 40 random groups of four the gain ran from 0.148 to 0.263 (faces) and from 0.011 to 0.158 (hands).

## Related work

HTNet, trained on intracranial recordings, read arm movements in unseen people's EEG [6]. Li & Wang add synthetic MEG to EEG, but train each decoder with labels from those EEG participants [4]. Face decoders move between people
within MEG [5]. Between EEG and MEG, transfer has been called a hypothesis to test [7]; we found no earlier test that also changes people and laboratory.

## Limits

- Two strong, well-known responses, which fixed rules read as well or better. Faces against cars was weak for both decoders.
- For pictures without a textbook rule, we have since found that MEG labels read new people's EEG (AUC 0.58), but EEG predicted from image features, without MEG, does better (0.62; separate paper in preparation).
- From MEG to EEG only. Within the first laboratory, the registered prediction that EEG labels read on MEG keep over half the direct gain was not supported (margin 0.028 [−0.002, 0.060], p = 0.06). In one person's MEG from a third laboratory, even an MEG-trained decoder failed (AUC 0.52).
- In ERP CORE, faces and scrambled faces needed different buttons, so movement preparation may help to separate them.
- A map computed from a standard head model was not tested, so the need for people recorded with both devices is not shown.
- The intervals cover the 38 test people only. The first group is one fixed set of 15 people from one laboratory.
- Linear decoders on sensor data, not foundation-model codes.

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce the figure and every number except the 0.58 and 0.62 in Limits, which come from a paper in preparation and are not in this package. `files/tool/meg2eeg.py` carries any linear MEG decoder (306 sensors) to named EEG electrodes with the map of this
paper; its test reproduces our two decoders.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn. An AI reviewer from the same swarm proposed this test, its gate, the textbook rules and the separated groups.

## References

[1] sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a.
[2] Wakeman & Henson 2015, Sci Data 2:150001.
[3] Kappenman et al. 2021, ERP CORE, NeuroImage 225:117465 (data CC BY 4.0).
[4] Li & Wang 2026, arXiv:2602.06990.
[5] Olivetti et al. 2014, arXiv:1404.4175 (abstract read only).
[6] Peterson et al. 2021, HTNet, J Neural Eng 18, doi:10.1088/1741-2552/abda0b (abstract read only).
[7] Thölke et al. 2026, A Roadmap for MEG Foundation Models, arXiv:2609.04461.
[8] sci:sha256:397a8ac9dd1b915ca804b43c32d4cd59a39934105a97f7d479ac7dcf5f3c867e.
