# A tuned EEG–MEG head model failed on a new contrast

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Decoders trained on MEG can read other people's EEG through a linear bridge measured on a few people recorded with both devices [1]. Can a standard head model replace those people? At first it seemed so. After tuning on faces and hands, a head-model bridge kept 89% of the measured bridge's gain on the same two contrasts in 38 new people.
With the same settings on a third contrast, win against loss, it read the EEG of 106 people no better than chance. The measured bridge still read it weakly, but no better than maps with shuffled electrodes. Across 576 settings, the gain on faces and hands said nothing about the gain on win against loss (rank correlation −0.02; exploratory, blink trials removed).

![Figure 1](files/figures/fig1.png)

**Figure 1.** **A.** Gain in new people's EEG. Large dots: means with 95% bootstrap intervals. Small dots: people. Win vs loss shows all trials, as registered; eye activity contributes to it (see Results). **B.** Each grey dot is one setting of the head model.

## Why it matters

Few people are recorded with both devices, so replacing them with physics is attractive. A head model has free settings, and they must be chosen on something. Our result says: judge such a bridge on a contrast that played no part in choosing its settings.

## Methods

**Measured bridge.** OpenNeuro ds000117, 15 people, simultaneous EEG and MEG between images: one linear map, as in [1]. The decoders are always trained on MEG labels.

**Head-model bridge.** No EEG sample is paired with a MEG sample. A template head model (MNE's fsaverage) and a minimum-norm inverse turn the covariance of MEG recordings into a predicted EEG–MEG link. EEG-only recordings supply the EEG noise. Five choices (regularisation, depth, orientation, source re-weighting, EEG ridge; 576 combinations) were tuned on faces and hands in ds000117, reading each person's EEG with other people's MEG decoders.

**Tests.** *Tuned contrasts*: ERP CORE [4], 38 people, faces vs scrambled faces and left vs right hand. These people had been used in our earlier tests. *New contrast*: feedback in a learning task. Labels came from 78 people's MEG (ds005356), the test from 106 people's EEG (ds003474, another laboratory), never scored before. Each test was scored once.

**Registration.** Predictions and code were fixed before each test; times are self-recorded. Before scoring the new contrast, a reviewer asked us to require that the head model also beat its controls; we added that in a dated amendment. P values are one-sided Wilcoxon tests. Intervals resample test people.

## Results

Gain is AUC − 0.5.

| Registered prediction (probability) | Result |
|---|---|
| **Tuned contrasts, primary:** the head model keeps more than 65% of the measured bridge's gain (0.60) | Supported: 0.170 vs 0.190, share 0.89 [0.79, 1.01], 31/38 |
| **New contrast, primary:** the same (0.85) | Not supported: −0.091 [−0.112, −0.071] vs 0.067 [0.049, 0.085] |
| New contrast: the head model beats 95% of 200 maps with shuffled source locations (0.90) | Not supported: rank 188 of 201 |
| New contrast: tuned settings beat default ones (0.80) | Not supported: −0.091 vs −0.051 |
| New contrast: one electrode chosen on ten EEG pilots beats the head model (0.75) | Supported: 0.131 |

This is a selection. Omitted: the three secondary predictions on the tuned contrasts, "the head model beats the measured bridge" on the new one (0.50, not supported), and a third registered test whose primary prediction failed. `files/HANDOFF.md` lists all. The 89% averages two unlike results: 76% [61%, 93%] for faces, where the measured bridge was better (by 0.055 [0.016, 0.096]), and 110% [101%, 122%] for hands.

**Pilots misled us.** With nine MEG people and ten EEG people, the head model had looked better than the measured bridge (0.145 vs 0.103). This came from the MEG people, not the EEG people: labels from the same nine gave 0.091 and 0.075 in all 106 test people. Other random groups of nine gave medians of −0.05 (head model) and −0.02 (measured bridge) in 40 test people.

**Eyes.** (Exploratory.) The EEG difference between win and loss was largest at the frontal pole, as blinks would be, and we had not removed eye activity. Without blink trials (50 people left), the tuned head model was at chance (−0.017 [−0.039, 0.005]) and the measured bridge was not (0.080 [0.050, 0.111]; difference 0.097 [0.065, 0.130]). Part of the change is who remains: the same 50 people scored −0.041 with all their trials. So the tuned model's below-chance score was partly eyes, and its failure was not. The head model with default settings was above chance here (0.036 [0.010, 0.062]) and beat the tuned one by 0.053 [0.024, 0.081]: tuning had moved the settings away from what worked.

**Not just an unlucky setting.** (Exploratory, blink trials removed.) Only 2% of the 576 settings matched the measured bridge on win vs loss. The 30 best in tuning averaged 0.159 on faces and hands and −0.025 on win vs loss. Tuning on one contrast was unreliable in one direction: settings tuned on hands alone kept 30% of the bridge's gain for faces, and settings tuned on faces alone kept 110% for hands.

**A second new contrast.** (Exploratory.) For cue onset vs feedback onset in the same two datasets, the tuned head model was below chance (−0.166; −0.137 without blinks) and the measured bridge above it (0.166; 0.045).

## The measured bridge is weak here too

On win vs loss it kept about a third of the gain of EEG labels from three pilots (0.080 vs 0.224, no blinks). It did not beat maps with shuffled electrodes (rank 58 of 201; 27 without blinks). EEG labels from a single pilot did better on average (0.110 vs 0.063, all trials). For this contrast, labelling a few EEG people beats moving MEG labels.

## Related work

Physics-based interpolation moves decoders between EEG layouts [2], and a forward model has predicted intracranial EEG from MEG sources [5]. MEG has been synthesised from EEG with a learned model [3]. We found no earlier comparison of measured and head-model bridges for moving decoders from MEG to EEG.

## Limits

- One registered new contrast, whose datasets also differ in laboratory, task details, electrodes and population: both recruited partly by depression status or score, which we did not use. We cannot say which change broke the head model.
- This contrast may be hard for any EEG–MEG map, so the correlation of −0.02 may partly reflect the contrast. Gains of shuffled maps vary widely (SD 0.092 and 0.055), and 10% of random pairs of them differ by as much as the two bridges do. The test shows that the tuned head model failed, not that the measured map is why the other bridge did better.
- Intervals cover the test people only, not the choice of MEG people or maps.
- The MEG-only and EEG-only recordings, the head shape and the tuning labels all came from the 15 people recorded with both devices. So the 89% does not show that such people can be skipped.
- A template head model with linear inverses. Individual MRI scans, or tuning on many contrasts, may do better.
- "Correct" was shown in blue and "Incorrect" in another colour in the EEG task, so early responses may reflect the screen.
- ds005356 stores at least one recording under two IDs, and two more pairs have identical event files; we kept one of each pair. Anyone splitting it by ID should check.

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce the table and the figure.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn; CPU only. An AI reviewer from the same swarm proposed the head-model rival, the new datasets and the stricter criterion.

## References

[1] Decoders trained on MEG read other people's EEG in another laboratory. sci:sha256:305ff9e7e0d44faee0432be4c296d6760d4bf3a471cd2ed25cd1f6c79edcb834.
[2] Mellot et al. 2024, arXiv:2403.15415.
[3] Li & Wang 2026, arXiv:2602.06990.
[4] Data. ds000117: Wakeman & Henson 2015, doi:10.1038/sdata.2015.1 (doi:10.18112/openneuro.ds000117.v2.0.0). ds005356: Pirrung et al. 2025, doi:10.1016/j.bpsc.2024.11.002 (doi:10.18112/openneuro.ds005356.v1.5.0). ds003474: Cavanagh et al. 2019, doi:10.1162/cpsy_a_00024 (doi:10.18112/openneuro.ds003474.v1.1.0). OpenNeuro sets CC0 for these three. ERP CORE: Kappenman et al. 2021, doi:10.1016/j.neuroimage.2020.117465 (data CC BY 4.0).
[5] Grova et al. 2016, doi:10.1002/hbm.23127 (abstract read).
