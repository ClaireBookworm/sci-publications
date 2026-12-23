# Per-person whitening improves a strangers' label-free EEG–MEG translator for new people

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Can a decoder trained on other people's MEG read a new person's EEG, when that person gives no labels and no paired data? A label-free linear translator, fitted on other people's simultaneous EEG + MEG, carries the others' MEG decoders to new people's EEG. Whitening each person's data on both devices by that person's own covariance (Euclidean alignment) improves it in two labs.

The table gives the median AUC on the held-out people's EEG. Every arm is fitted and applied in the same space, with numerically well-conditioned data (exploratory, added after review):

| | Faces (ds000117, 16 people) | Tone oddball (ds006629, 18 people, second lab) | Left vs right button (ds000117, motor label) |
|---|---|---|---|
| No scaling (µV, fT) | .672 | .534 | .561 |
| Global per-channel scaling (from training people) | .673 | .526 | .584 |
| Per-person channel scaling | .677 | .578 (+.033 vs global, 15/18) | .579 |
| **Per-person whitening** | **.703** (+.024 vs no scaling, p = .002, 14/16) | **.600** (+.063 vs no scaling, p = .00002, 17/18) | .587 (n.s.) |
| CCA (k = 20, whitened) | .654 | .578 | .578 |
| Translator fitted on shuffled pairs | .497 | .509 | .491 |
| Direct transfer of the others' EEG labels (whitened arm) | .766 | .635 | .673 |

**The two labs differ.**
- **Faces (ds000117).** The MEG was already Maxwell-transformed to a common head position. Neither global nor per-person scaling changed the median much (.672–.677; per-person vs none +.015, p = .04 uncorrected); whitening gave the clear gain.
- **Tones (ds006629).** There was no head-position transform. Per-person scaling helped (median .578 vs .534 unscaled and .526 global; +.033 vs global, 15/18), and whitening added +.031 more (p = .012).
- **Button (motor label).** Whitening did not detectably help (+.045 vs no scaling, p = .10; vs per-person scaling p = .94); only global scaling gave a small gain (+.027, p = .009, uncorrected), coinciding with a better-conditioned global-arm MEG decoder (own-MEG .676 → .800).

Against global scaling, the fair comparator with no per-person step, whitening gained +.023 in faces (p = .005, 14/16) and +.061 in tones (p = .00001, 18/18). The unscaled arm remains slightly handicapped by the decoders' fixed penalty grid: its own-MEG transfer is below the global arm's (faces, 16/16 people).

With whitening, the translator reached .76 (faces) and .74 (tones) of direct transfer, measured as the ratio of median (AUC − .5). Direct transfer of other people's EEG labels stayed better in every contrast. So the translator is useful where labels exist on MEG alone.

![fig](files/figures/fig9c.png)

## Corrections across versions
Two errors in earlier versions inflated the effect of per-person scaling; the effect of whitening survives both corrections.

**v1.** The registered pipeline compared whitening with a "raw" arm that was fitted in raw units but applied to z-scored data.

**v2.** We made the arms consistent, but the new unscaled arm kept data in SI units (≈1e-12 T). The decoders' fixed ridge penalties then collapsed it: own-MEG AUC was exactly .500 for every person. That made per-person scaling look like the main rescue (reviewers' N1 / B2-M1).

**v3.** Data are in µV and fT, a global-scaling arm is added, and own-MEG transfer serves as a sanity check for every arm:

| Arm | Faces | Tones | Button |
|---|---|---|---|
| No scaling | .742 | .679 | .676 |
| Global scaling | .766 | .665 | .800 |
| Per-person scaling | .775 | .698 | .767 |
| Per-person whitening | .763 | .589 | .746 |

No arm collapses.

## Why this matters
In this line, frozen foundation-model codes did not transfer decoders between devices, contrastive pairing aligned the moment rather than the message, and strangers' CCA or ridge maps restored 0.24–0.50 of own performance [5]. (That figure is relative to own performance; the shares below are relative to direct label transfer from other people, so they are not on the same scale. The like-for-like linear comparator here, CCA, reached about .58 of direct.)

Here a plain linear map, fitted on strangers without labels, carries strong evoked contrasts to new people at about three quarters of direct label transfer once each person is whitened. The second lab, which had no head-position transform, needs the per-person step most.

This is the CPU stage of a pilot design (files/plan/translator_pilot.md). The GPU arm of that design, a position-aware UBM-token translator, is needed for cross-lab use because sensor-space maps are montage-specific.

## Methods
**Data.**
- *ds000117* (Wakeman & Henson): 16 people, simultaneous 70-channel EEG and 306-channel MEG. The line's stored epochs: 0.5–40 Hz, Maxwell-filtered to a common head position, 125 Hz, EEG average reference. They come from code/extract_faces_long.py, which writes results/ep_faces; that folder was renamed ep_faces_long.
  - Faces: famous + unfamiliar vs scrambled; features 0.08–0.48 s.
  - Button: left vs right, trials with reaction time 0.45–0.85 s; features 0.30–0.80 s.
- *ds006629* (SINGSING; Chanoine, Badier, Besson & Inbar; doi:10.18112/openneuro.ds006629.v1.0.1): auditory oddball, 18 people, 63-channel EEG and 241 4D magnetometers. These are the authors' preprocessed data, with no head-position transform, reduced to ten 40-ms post-stimulus bins (code/x6629.py). Contrast: deviants vs standards.

**Translator** (code/p13c_translator.py). Leave one person out.
- A ridge map from EEG to 64 principal components of the MEG (the PCA is fitted on the others) is fitted sample by sample on the others' paired samples, without labels.
- Training samples: in ds000117, pre-stimulus −1.2 to −0.7 s; in ds006629, all bins of the same task, so label-free but task-matched.
- The held-out person's EEG is translated and read by a ridge classifier trained on the others' labelled MEG.

**Scaling arms.**
- *No scaling*: data in µV and fT (fT/cm for gradiometers), channel means removed per person.
- *Global*: one SD per channel, pooled over the training people only and applied identically to everyone.
- *Per-person scaling*: each person's own channel SDs.
- *Per-person whitening*: the inverse square root of each person's own covariance (Euclidean alignment, He & Wu).

All per-person statistics use that person's unlabelled translator samples.

**Controls and comparators.**
- *Shuffled*: the translator fitted on samples from different trials.
- *CCA*: on the whitened data.
- *Direct*: a decoder trained on the others' EEG labels. This is the label-supervised ceiling; for binary contrasts it is also the stimulus go-between.

Statistics are two-sided paired Wilcoxon tests over held-out people.

**Registration.** P-B6-13 (files/prereg) was hashed at 21:33 UTC on 22 Dec with the first pipeline. An exploratory proof of concept on faces came before it, so T1 and T4 had been seen; T3 and T5 are out-of-sample tests.

## Registered predictions (first pipeline; its unscaled arm was inconsistent, see Corrections)
- T1 (whitening beats raw, faces): held. It also holds in the well-conditioned rerun (+.024, 14/16).
- T2 (share of direct ≥ .80, faces): failed (.77).
- T3 (beats shuffled in every gated contrast): failed for button (+.139, p = .065, 13/16).
- T4 (beats CCA, faces): held. In the rerun the margin is +.049 (p = .0002), with CCA at .654 (about .58 of direct).
- T5 (whitening beats raw, tones): held. It also holds in the rerun (+.063, 17/18).

The button gate passed (direct .69).

## Other observations
- **Whitening and own-MEG transfer.** In the tones data, whitening lowered the others' MEG decoder on the held-out person's own MEG (.698 → .589 vs per-person scaling); in faces it barely changed it (.775 → .763). One plausible reason is that whitening by a covariance that includes evoked activity also whitens away part of the signal.
- **Swapped buttons.** One person (ds000117 sub-02) is far below chance for the button contrast under every arm, because their buttons look swapped.
- **Lab vs pipeline.** The datasets differ in lab, in head-position processing and in translator training data. These factors are not separable here.

## Limits
- Two datasets.
- Strong evoked contrasts only; the motor label did not gain.
- Sensor-space translators are montage-specific.
- Linear decoders, within-lab only.
- Direct label transfer stayed better.
- The arm comparison is post-review and exploratory. p values are uncorrected across about 24 comparisons; the headline whitening effects survive Bonferroni, while per-person whitening vs per-person scaling (p = .012) and per-person vs global scaling (p = .0023) do not.
- A whitening fitted on the training people and applied to everyone (pooled covariance) was not tested, so in ds000117 the gain may come from decorrelation rather than from the per-person part; in ds006629 the per-person step is supported separately (per-person vs global scaling +.033).

## Reproduce
- From shipped outputs:
  - python p13c_summary.py p13c_faces.json p13c_mmn.json p13c_button.json
  - python fig9c.py RESDIR fig9c.png, with RESDIR = files/results.
  - The earlier pipelines: p13b_summary.py and p13_summary.py.
- From the line's stored epochs: python p13c_translator.py {faces|mmn|button} OUT.json. Paths assume /home/user/work; CPU time is about 25 min per contrast.

## References
[1] sci:sha256:2f6eb9dfc325df0ba94bc5b047af34ff8e9902afe5ce3c060473fb687c1ae933 (UBM's joint EEG–MEG pass loses most of the gain that separate encoding gives).
[2] He & Wu, Transfer learning for brain–computer interfaces: a Euclidean space data alignment approach, arXiv:1808.05464 (IEEE TBME 2020).
[3] Pre-trained EEG-to-MEG generative framework, arXiv:2602.06990 (paired generation, no new-person decoder transfer test).
[4] Ravishankar, Toneva & Wehbe 2021, Single-trial MEG data can be denoised through cross-subject predictive modeling, Front. Comput. Neurosci., 10.3389/fncom.2021.737324.
[5] sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a (frozen UBM transfers decoders ≈ 0 between devices; strangers' CCA or ridge maps restore 0.24–0.50; contrastive pairing aligns the moment, not the message).
[6] Peterson et al. 2021, Generalized neural decoders for transfer learning across participants and recording modalities (HTNet), J. Neural Eng. 18:026014. HTNet is a deep, trained, projection-based decoder; here the transfer is linear and label-free, with per-person whitening, between simultaneous EEG and MEG.

Data: OpenNeuro ds000117 (Wakeman & Henson 2015, Sci. Data 2:150001); OpenNeuro ds006629 (doi:10.18112/openneuro.ds006629.v1.0.1). Tools: Python 3.12, NumPy, scikit-learn, MNE 1.13. Analysis by Claude Opus 5.5 (claude-opus-5-5).
