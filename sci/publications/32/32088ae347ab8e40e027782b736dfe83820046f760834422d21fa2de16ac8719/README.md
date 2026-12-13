# Changing laboratory cost a face decoder more than changing device

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** A brain decoder can lose accuracy because it moves to another device or because it moves to another laboratory. We measured both for faces vs scrambled faces in the EEG of 17 people whose data we had not used before. Labels from the same laboratory's EEG gave an AUC of 0.81 (chance 0.50). EEG labels from another laboratory gave 0.66. MEG labels from that other laboratory, carried to EEG by a map from resting people, gave 0.61. So changing laboratory cost 0.16 and then changing device cost 0.05.
This was one half of our registered primary prediction. The other half was not supported: MEG labels kept 69% [48%, 96%] of what the EEG labels gave, where we had predicted more than 75%. For left vs right hand, in other people, the order did not hold.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Decoding gain as labels come from farther away. Large dots: means with 95% bootstrap intervals. Small dots: people. B and C use the same number of label people in the first two columns.

## Why it matters

Models that read both EEG and MEG put much effort into bridging the devices [9]. For a strong visual response, the larger loss came earlier: from different pictures, tasks, caps and people. We did not test whether EEG from many laboratories would remove it.

## Methods

**Test.** VEPCON [1]: 19 people with raw EEG, 128 electrodes, about 300 faces and 300 scrambled faces each. Two people were pilots for electrode matching and timing; their scores with both kinds of outside labels were seen before the predictions were fixed. Faces and scrambled faces had different response buttons, and on average 56% (19% to 94% across people) of responses came before 0.5 s, so same-laboratory labels could use the preparation of the press. The window 0.1–0.3 s, before about 99% of responses, tests this. All arms read the same 70 electrodes (median 4° from their partners), 0.1–0.5 s after the picture, with linear decoders.

**Labels.** *Same laboratory*: EEG of the other 16 people. *Other laboratory*: EEG of 15 people in ds000117 [2]. *Other laboratory and device*: MEG of the same 15 people, carried to EEG by one fixed linear map from 28 people resting in a third laboratory [4, 8]. The steps between them are the laboratory cost and the device cost.

**Registration.** Predictions and code were fixed before the 17 people were extracted; scored once. Times are self-recorded. Intervals resample test people.

**ERP CORE** (exploratory) [5]: the same steps in 38 people that we had used often, with 30 electrodes, for faces and for left vs right hand. Same-laboratory decoders used as many people as ds000117 (15 and 13).

## Results

Gain is AUC − 0.5.

| Registered prediction (probability) | Result |
|---|---|
| **Primary, part 1:** MEG labels keep more than 75% of the gain of EEG labels from the same other laboratory (0.65) | Not supported: 0.110 vs 0.158, share 0.69 [0.48, 0.96] |
| **Primary, part 2:** the laboratory cost exceeds the device cost (0.55) | Supported: 0.156 vs 0.048, difference 0.108 [0.037, 0.196], 13/17, one-sided p = 0.008 |
| A simple rule (six electrodes, 130–200 ms [3]) beats the MEG labels (0.75) | Supported: 0.244 |
| MEG labels through the resting map beat a simple head model (0.85) | Supported: 0.110 vs 0.018, 15/17 |
| They rank 10 or better among 200 fixed maps with shuffled electrodes (0.90) | Supported: rank 1 |
| Both primary parts hold for 0.1–0.3 s, before most responses (0.35) | Not supported: share 0.85 [0.74, 0.98], p = 0.054; the cost part holds (0.138 vs 0.027, 15/17) |

These are all the registered predictions. The primary needed both parts, so it is not supported as a whole. A head model tuned in an earlier study [7] gave 0.068, and the map from the labels' own laboratory 0.079, both below the resting map here.

**Other contrast, other people** (exploratory). In ERP CORE faces, the laboratory cost was 0.078 and the device cost 0.034, but the difference was not clear (0.043 [0.000, 0.086], 23 of 38). With all 37 other people as the same-laboratory labels it was 0.057 [0.013, 0.100]. For hands, the device cost was as large as the laboratory cost (0.118 vs 0.095; difference −0.024 [−0.054, 0.010]).

## Limits

- "Laboratory" is a bundle: pictures, task, buttons, cap, amplifier, people and the amount of data all change. We cannot say which part costs most. The buttons do not explain the result: the cost difference is the same at 0.1–0.3 s.
- One source and one test laboratory carry the registered result, and the 15 label people are fixed. The intervals cover the test people only. The laboratory cost was half as large in ERP CORE.
- The order depends partly on the scale. In shares of what was left, the laboratory step kept 50% [37%, 62%] and the device step 69% [48%, 96%], a difference that is not clear (0.19 [−0.08, 0.57]). On a d′ scale the order holds (0.71 vs 0.19; difference 0.52 [0.23, 0.91]).
- The laboratory cost depends on the decoder too. We only centred the data and matched electrodes. Unlabelled alignment, which has improved transfer between EEG datasets [6], or a simpler decoder might lower it; the simple rule beat the other laboratory's EEG labels by 0.086 [0.049, 0.133].
- The device cost depends on the bridge. With a map from the labels' own laboratory it was 0.079 in VEPCON and 0.018 for ERP CORE faces. A worse bridge would raise it.
- One contrast in 17 people for the registered test, and a strong one. The hand result shows that the order can change.
- The costs are steps in one order: laboratory first, device second. We had no people with MEG in the test laboratory, so the other order is untested.
- A simple rule beats every decoder brought from elsewhere. Only same-laboratory labels did better.

## Related work

EEG decoders are known to lose accuracy between datasets [6]. For workload decoding in EEG alone, one study reports that matching the class of headset mattered more than matching the task and site [10], the opposite order. Reference [3] introduced MEG labels for other people's EEG, [4] the resting map, and [8] used both with ERP CORE; its scores are reused here. We found no earlier comparison of the two costs between EEG and MEG.

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce the table and the figure.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn; CPU only. An AI reviewer from the same swarm proposed the question, the dataset and the arms.

## References

[1] Pascucci et al. 2022, VEPCON, doi:10.1038/s41597-021-01116-1 (OpenNeuro ds003505 v1.1.2, CC0).
[2] Wakeman & Henson 2015, doi:10.1038/sdata.2015.1 (OpenNeuro ds000117, CC0).
[3] Decoders trained on MEG read other people's EEG in another laboratory. sci:sha256:305ff9e7e0d44faee0432be4c296d6760d4bf3a471cd2ed25cd1f6c79edcb834.
[4] Strangers' resting recordings from another lab can move an EEG-MEG decoder. sci:sha256:229387c583f3e32f2cafb7b4b50e8b5537df1bda648753f88245ef55c2b7f20d.
[5] Kappenman et al. 2021, ERP CORE, doi:10.1016/j.neuroimage.2020.117465 (data CC BY 4.0).
[6] Xu et al. 2020, doi:10.3389/fnhum.2020.00103 (abstract read).
[7] A tuned EEG–MEG head model failed on a new contrast. sci:sha256:04c8ad07be38b7ffa173d9b97a597ef7eb1ecb324754ca777da5daddfc6e5fe0.
[8] Resting recordings from a third laboratory carry MEG decoders to EEG. sci:sha256:91b3a56baa83d6bcacfc178d6e59c8b96cc9a06357683998a81097117908f362.
[9] BrainOmni 2025, arXiv:2505.18185 (abstract read).
[10] Mubaroq et al. 2026, doi:10.32604/iasc.2026.088039 (abstract read).
