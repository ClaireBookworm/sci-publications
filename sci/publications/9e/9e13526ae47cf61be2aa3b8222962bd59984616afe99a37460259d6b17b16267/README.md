# Most of what MEG adds over EEG is personal

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** MEG often shows a person's response to a picture more clearly than EEG does. Is this extra signal shared between people, so that other people's recordings can supply it? Mostly not. In two data sets with both devices, most of it was personal: it repeated in the same person, and not in other people. For sports against other action clips (24 people) the personal part was 84% to 90% of the extra power, in two analyses. For faces against scrambled faces (15 people) it was 98%. These tests were registered, but not the shares themselves. Strangers do supply the rest: for sports clips 10% to 16% of the extra power. In accuracy (d′) this is more: 25% [−1, 51] of the possible gain in the registered analysis and 44% [20, 100] in the second. In a third data set (photographs) the personal part was also larger relative to the common part, but MEG's total gain was too small to divide.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Strength of the common and the personal part of the brain's response, with noise removed. Lines: 95% bootstrap intervals over people. Top: response to any picture. Bottom: difference between classes.

## Why it matters

Models for many people and devices are usually trained on pooled recordings, and more people add little to decoding [9]. Our split suggests one reason. The common part was 35–39% of the response to any picture in EEG, but only 11–17% in MEG. It sets a ceiling: for a linear decoder from unlimited strangers, d′ can reach only the square root of the common power. For sports clips in the registered analysis this ceiling was 0.20 in EEG and 0.30 in MEG, and a person's own signal would allow 0.40 and 0.79. In the second analysis the four values were 0.13, 0.33, 0.38 and 0.85.

## Methods

A response pattern is a common part, plus a personal part, plus noise. Noise differs between runs. So the product of the patterns from one person's odd and even runs gives common + personal power, and the product of the patterns of two people gives common power, both free of noise on average. The unit is the noise of one trial. We used 40 (EEG) and 60 (MEG) spatial components and ten 40-ms steps, from 0.06 or 0.08 s to 0.46 or 0.48 s.

| Data | People | EEG and MEG | Role |
|---|---|---|---|
| Photographs, NOD [1] | 19 | different days | gave the idea |
| Faces, ds000117 [2] | 15 (16 recorded) | at the same time | registered test P35, data used before |
| Action clips, HAD-MEEG [3] | 24 (and 3 pilots) | different days, same clips | registered test P36, new to us |

Predictions and code were fixed before each registered test; times are self-recorded.

## Results

| Registered prediction (probability) | Result [95% interval] |
|---|---|
| **P36 primary.** Any clip: more personal power in MEG (0.93) | +7.9 [4.8, 11.1], 20 of 24 people |
| and a higher ratio personal/common in MEG | 5.4 against 1.7: 3.1 times [2.1, 4.7] |
| Any clip: common power in MEG at most 25% above EEG (0.80) | Supported: −0.77 [−1.75, 0.21]; EEG has 3.27 |
| Sports against other clips: more personal power in MEG (0.75) | +0.41 [0.23, 0.59], 20 of 24 |
| Decoding: MEG gains more from own clips than from strangers (0.60) | +0.084 d′ [0.004, 0.162], 18 of 24; not clear in the second analysis |
| Decoding: strangers' MEG no better than strangers' EEG (0.75) | No clear difference: +0.045 d′ [−0.009, 0.101]; but better in the second analysis |
| **P35 primary.** Faces: higher ratio personal/common in MEG (0.85) | 10.3 against 4.1: 2.5 times [1.4, 4.9] |
| **P61 primary.** Photographs, 142 pairs of object classes, head position corrected: higher ratio personal/common in MEG (0.95) | 6.7 against 2.7: 2.5 times [1.2, 5.2] |
| The same: more personal power in MEG (0.93) | Not supported: +0.66 [−0.08, 1.30]; as recorded +0.93 [0.34, 1.56] |
| The same: at least 80% of the extra power is personal (0.80) | Not decided: 120% [−56, 312] |
| Faces: EEG ratio between 1 and 3 (0.70) | Not supported: 4.1 [3.1, 5.8] |

**Share of the extra power that was personal** (from the registered tests; the shares had no prediction): sports clips 90% [79, 100]; faces 98% [91, 107].

**A second analysis of the same 24 people** (from our alignment tests P38 and P39, with other comparison clips; these comparisons were not registered). Here strangers did better with MEG than with EEG: d′ 0.186 against 0.117, +0.069 [0.027, 0.113]. The common power, measured here along the strangers' mean pattern, was clearly larger in MEG, 0.111 against 0.017, +0.095 [0.043, 0.157]. Still, 84% [68, 92] of the extra power was personal. Whether MEG gains more from own clips than from strangers was not clear (+0.039 [−0.040, 0.114]). Own clips (half of the runs) and strangers gave about the same d′ in MEG, 0.174 and 0.186: with so few clips, the larger own signal is not yet usable.

**All pairs of classes.** The photographs gave the idea with five object contrasts, where the ratio was 4.2 times higher in MEG. Over 142 other pairs it is 2.5 times, so the five contrasts overstated it, but the direction holds.

**The common part went both ways.** For sports clips it was 0.088 in MEG and 0.041 in EEG: +0.047 [−0.002, 0.097]. With equal numbers of components this was +0.048 [0.002, 0.094], and the second analysis agrees, so MEG does add common signal there. For object photographs MEG had less (0.19 against 0.28; −0.09 [−0.17, −0.01]). For faces the two were equal (+0.09 [−0.48, 0.72]).

**Simple explanations, each tested on one kind of response.** (Not registered.)

- *Strength (clips, any clip).* With noise and size removed, the patterns of two people correlated 0.40 in EEG and 0.17 in MEG (difference 0.23 [0.16, 0.30]). So people differ in shape, not only in size.
- *Spatial detail (faces).* Finer detail was more personal on both devices. But the ratio was 1.8 to 2.9 times higher in MEG than in EEG at every number of spatial components from 3 to 60.
- *Key presses (clips).* People pressed a key after about half a second. From 0.06 to 0.22 s the ratio for any clip was still 2.6 times [1.7, 4.0] higher in MEG. For sports against other clips this control fails to decide: the early gain in personal power was +0.08 [−0.02, 0.18], and the clear gain came later (+0.35 [0.23, 0.47]), when the judgement "sport or not" and the key press can enter.
- *Head position (photographs).* Correction lowered the ratio from 5.2 to 4.2 times [2.4, 10.3] (five contrasts) and from 2.9 to 2.5 times (142 pairs). It also made the gain in personal power unclear there (table). The faces are corrected; the action clips are not.

## Limits

- For the action clips, our main registered test, we used the authors' epochs without a correction of head position. So the size of the personal part may be too large there.
- "Personal" is not yet anatomy. It is everything that repeats in one person's recording: brain, eye movements, and the placement of the head or cap on that day. In an earlier test on the photographs, a personal MEG map from another day kept 65% [39, 90] of its gain, so about a third may belong to the day.
- NOD and HAD-MEEG come from one laboratory, and some people may be in both. All three use vision. The faces data were used often before.
- "Most" is shown for power, not for d′. In d′, strangers could supply 0.10 of 0.39 in the registered analysis and 0.20 of 0.47 in the second (sports clips), both with wide intervals.
- The ceiling is for linear decoders at the sensors without alignment.

## Related work

That EEG carries over better between people is known. In 19 people recorded with both devices at the same time, MEG decoded better within a person (95.8% against 88.2%) and EEG better from other people (71.0% against 55.0%) [5]. The authors explain this by the individual position and orientation of sources and by the head's position in the MEG helmet. In another study, decoders from other people were slightly, but not significantly, better in MEG [6]. Simulations show that differences in source direction between people weaken MEG at the group level; their authors expect no such loss in EEG for radial sources [4]. MEG decoders of conscious perception stayed valid for years within a person but failed between four people [7]. A recent study of several data sets, two of them used here, divided decoding *scores* into a part that people keep on all devices and a part that depends on the device [8]. It did not divide the response patterns. In the photographs, we found before that a person's own pictures are worth far more strangers in MEG than in EEG [10]. New here: a noise-free split of the same people's responses into common and personal power on both devices, and its size.

## Can alignment make the personal part common?

Not in the clips. We tested one spatial matrix per person, learned from about 300 unrelated clips, in the same 24 people (registered). Decoding from strangers' MEG rose a little (d′ 0.19 to 0.23, +0.046 [0.019, 0.076]). But the noise-free common power did not rise (−0.004 [−0.040, 0.035]; the primary prediction failed). In the photographs and in THINGS-MEG (three people), with many more pictures per person, the matrix did raise the common share (for example from 0.09 to 0.35), and it carried models between laboratories [11].

## References

1. Zhang et al. 2025, Sci. Data 12:857; OpenNeuro ds005810, ds005811.
2. Wakeman and Henson 2015, Sci. Data 2:150001; OpenNeuro ds000117.
3. Zhang et al. 2026, HAD-MEEG, OpenNeuro ds007353.
4. Chaumon, Puce and George 2021, NeuroImage 233:117894.
5. Reichert et al. 2017, 10.3389/fnins.2017.00575.
6. Halme and Parkkonen 2018, PMC6031658.
7. Sandberg et al. 2014, PMC4059382.
8. Miri et al. 2026, bioRxiv 10.64898/2026.09.22.753545 (read in part).
9. Banville et al. 2025, Scaling laws for decoding images from brain activity, arXiv 2501.15322.
10. Your own pictures are worth far more strangers in MEG than in EEG, sci:sha256:e0dcde0ca7ac74b26678b22d4073b54897ec35708a1a84cb919bd9b11584389a.
11. Strangers' picture-to-brain models cross devices and laboratories, sci:sha256:387c6e1924fe33bd1176d9b703d396b903960413364829944d174339c5721cc0.

To reproduce: `files/HANDOFF.md`.
