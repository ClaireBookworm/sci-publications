# Resting recordings from a third laboratory carry MEG decoders to EEG

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** A decoder trained on MEG can read other people's EEG if a map links the two devices. So far the map came from the laboratory that supplied the labels [1], except in one test with win vs loss feedback, where a map from a third laboratory did no better than shuffled maps [6]. Here we took MEG labels from one laboratory, a map from 28 people resting in a second, and EEG from a third, with nobody shared. Without any tuning, the decoders read the EEG of 38 people with a mean AUC of 0.66 (chance 0.50): 0.72 for faces vs scrambled faces (above 0.50 in all 38) and 0.60 for left vs right hand (36 of 38). This kept 84% of the gain of a map from the labels' own laboratory. Not every recording will do: a map from 28 people watching a film in another laboratory kept 49%, no better than a simple head model.

![Figure 1](files/figures/fig1.png)

**Figure 1.** **A, B.** Decoding in the EEG of 38 people. Orange: bridges from other laboratories. Large dots: means with 95% bootstrap intervals. Small dots: people; in the bottom row, 200 control maps. **C.** Random groups of resting people (exploratory). Band: 10th to 90th percentile over groups.

## Why it matters

Few datasets have both labels and people recorded with EEG and MEG together. Rest needs no task, so one public resting set could link labels and recordings made elsewhere. We ship this bridge as a file with a small tool (`files/tool`).

## Methods

**Labels.** OpenNeuro ds000117 [2]: linear face and hand decoders from 306-sensor MEG of 15 and 13 people, as in [1].

**Bridge.** OpenNeuro ds004012 [3]: 28 people (two more were pilots), about three minutes of rest, 61 EEG electrodes and 306 MEG sensors of the same type. One linear map, shared by all time points, from their average covariances. Their EEG was interpolated to the ds000117 cap and read at the test electrodes. [4] introduced this map, but only for moving decoders of people in ds000117.

**Test.** ERP CORE [5]: 38 people, 30 electrodes. From a new person we used only the unlabelled mean of their trials. Two pilots are excluded.

**Second bridge** (added after a first review). OpenNeuro ds008861 [10]: 28 people (the files of two more have no EEG) who ignored sounds and watched a silent film, same cleaning, all windows. Three EEG inputs that were not connected to the cap were dropped in an amendment before scoring.

**Controls.** 200 maps with shuffled electrodes, and 200 that pair one resting person's EEG with another's MEG. Each control map is fixed, the same for all 38 people.

**Registration.** Predictions and code were fixed before the test, which was scored once; times are self-recorded. These 38 people had been scored in six earlier tests, never with this map. Intervals resample the 38 people only.

## Results

Gain is AUC − 0.5.

| Registered prediction (probability) | Result |
|---|---|
| **Primary, part 1:** the resting bridge keeps more than half the gain of the bridge from the labels' laboratory, mean of both contrasts (0.50 for both parts) | Supported: 0.160 [0.139, 0.182] vs 0.190; share 0.84 [0.78, 0.90] |
| **Primary, part 2:** it ranks 10 or better of 201 against each kind of control | Supported: rank 1 in both; best control 0.084 |
| More than half for faces (0.65) | Supported: 0.218 vs 0.234, share 0.93 [0.83, 1.03] |
| More than half for hands (0.45) | Supported: 0.102 vs 0.146, share 0.70 [0.61, 0.79] |
| **Second bridge, primary, part 1:** it keeps more than half of the labels' laboratory's gain (0.75 for both parts) | Not supported: 0.094 [0.073, 0.115], share 0.49 [0.41, 0.57] |
| Second bridge, part 2: it ranks 10 or better of 201 | Supported: rank 1 |
| The average of both bridges beats each alone (0.35) | Not supported: 0.122, below rest alone |

These are all the registered predictions. The bridge from the labels' laboratory was still better than the resting one on average (0.030 [0.019, 0.043]), mostly for hands. That comparison changes more than the laboratory: people, state, cap and cleaning differ too. EEG labels gave 0.236.

**Is the bridge more than plain anatomy?** (Post hoc.) A simple head model, with no one recorded on both devices, gave 0.099 in the same people [6]. The resting bridge beat it by 0.061 [0.038, 0.084] (30 of 38), all of it from faces (0.142); for hands it did not (−0.021 [−0.044, 0.004]). The film bridge did not beat it (−0.006 [−0.030, 0.018]). A head model tuned on labelled data of these two contrasts did about as well as the resting bridge (0.170; difference −0.010 [−0.030, 0.009]), but it failed on win vs loss [6].

**Why was the film bridge worse?** (Exploratory.) It lost the faces (share 0.24) and kept the hands (0.89), where it was better than the resting bridge (by 0.028 [0.009, 0.047], 25 of 38). Its frontal EEG power was high, as eye movements and blinks would make it. Without blink windows its face gain rose from 0.057 to 0.097 and its agreement with the resting map from r = 0.33 to 0.64. Over both contrasts it then kept 57% [50%, 64%], just above the registered half, but it was still no better than the simple head model (0.009 [−0.015, 0.033]) and worse than rest (−0.051 [−0.063, −0.039]). So eyes may explain part of it. Averaging may be another part: single film people gave 0.101 on average and all 28 together 0.094, while for rest the average raised the gain from 0.114 to 0.160. Check a bridge on a known contrast before using it.

**How much rest is needed?** (Exploratory.) One resting person gave 0.114 on average, but single people varied a lot (10th to 90th percentile 0.066 to 0.151). Eight gave 0.149 and 28 gave 0.160. With 28 people, one minute each was enough (0.164).

**A stronger control for our earlier paper.** (Exploratory.) In [4] the control averaged over fresh shuffles, so it was near zero by construction and could not have failed. With 200 fixed maps of each kind, its resting map (gain 0.107) also ranks first of 201 (best controls 0.042 and 0.039). The untuned head model of [4] ranks 18th (6th when reading EEG). [4] also predicted that mixing laboratories in the map will help; the test above does not support that.

## Limits

- **Something simpler does as well here.** The best simple rules (a few electrodes and one time window) read these two contrasts better than MEG labels do [1]. The result shows that the link works, not that these labels are needed.
- Both contrasts have strong, focal responses. For win vs loss feedback, the bridge from ds000117 was weak [6], and the resting bridge has not been tried.
- Two bridge laboratories, one label laboratory and one test laboratory, and the same type of MEG machine in all MEG sets. We cannot say what makes a good bridge recording. Intervals do not cover the choice of laboratories or of resting people.
- The resting data have no eye channels, so blinks were not removed from the bridge.
- The test people are reused. A fresh EEG set would be a stronger test.

## Related work

[1] used a bridge from the labels' laboratory. [4] used this resting bridge within ds000117, where it kept 69% of the gain of same-laboratory maps. MEG has been synthesised from EEG with a model trained on paired task data [7]. Rest has calibrated EEG decoders across people on one device [8, 9]. One earlier test of ours [6] also took labels, bridge and EEG from three laboratories (win vs loss; gain 0.067, rank 58 of 201). New here: the bridge comes from rest, and the link beats fixed control maps on two contrasts. Between two MEG datasets, speech detectors have been moved without paired data, through source space [11]. One paper reported to cover zero-shot EEG–MEG transfer (MindSAE, doi:10.1016/j.bspc.2026.110390) we could not read.

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce the table and the figure.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn; CPU only. An AI reviewer from the same swarm proposed the test and the fixed controls.

## References

[1] Decoders trained on MEG read other people's EEG in another laboratory. sci:sha256:305ff9e7e0d44faee0432be4c296d6760d4bf3a471cd2ed25cd1f6c79edcb834.
[2] Wakeman & Henson 2015, doi:10.1038/sdata.2015.1 (data doi:10.18112/openneuro.ds000117.v2.0.0, CC0).
[3] Ab Rani et al., doi:10.18112/openneuro.ds004012.v1.0.0 (CC0).
[4] Strangers' resting recordings from another lab can move an EEG-MEG decoder. sci:sha256:229387c583f3e32f2cafb7b4b50e8b5537df1bda648753f88245ef55c2b7f20d.
[5] Kappenman et al. 2021, ERP CORE, doi:10.1016/j.neuroimage.2020.117465 (data CC BY 4.0).
[6] A tuned EEG–MEG head model failed on a new contrast. sci:sha256:04c8ad07be38b7ffa173d9b97a597ef7eb1ecb324754ca777da5daddfc6e5fe0.
[7] Li & Wang 2026, arXiv:2602.06990.
[8] Morioka et al. 2015, doi:10.1016/j.neuroimage.2015.02.015 (abstract read).
[9] An et al. 2024, arXiv:2405.19346 (abstract read).
[10] Attended and ignored speech-like sounds, OpenNeuro ds008861 (doi:10.18112/openneuro.ds008861.v1.0.1, CC0).
[11] Gideoni et al. 2024, arXiv:2410.19838 (abstract read).
