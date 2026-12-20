# A joint EEG–MEG foundation model loses the EEG when given both devices

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** BrainOmni [1] is the public foundation model built to put EEG and MEG into one latent space. Its authors report
that joint EEG+MEG training improves both modalities, and that EEG+MEG input beats either device after task fine-tuning (their
Table 5: 0.863 vs 0.838 MEG, 0.783 EEG). We fed its *frozen* tokenizer EEG and MEG recorded at the same time, in two laboratories,
and asked it to reconstruct held-out channels. From half of the EEG it fills in the other half at r = 0.80 (OpenNeuro ds000117, 15
people) and 0.63 (ds004012, 29 people, a lab absent from its pretraining). Add all 306 MEG channels to the same input and EEG fill-in
falls to 0.14 and 0.13, lower in 44 of 44 people. Adding EEG to half the MEG costs MEG 0.04. The loss grows with the number (and
share) of other-device channels (Fig. 1). In every frame and offset we tested, joint input never beat the better single device by more
than 0.02. The latent keeps what the devices share (a linear adapter from other people recovers 0.90–0.94 of a sensor-space map;
random-weight control not yet run), but zero-shot it translates only weakly and does not combine them. The Universal Brain Model [6]
found that joint input helps one of three device pairs (EEG+fNIRS) and hurts MEG+EEG after fine-tuning; it was not pretrained on
joint samples. What is new here: a model whose pretraining did include joint samples, a large dose-dependent dilution in its frozen
tokenizer, and frame controls. A model pretrained on joint samples can still let the extra device subtract.

![Figure 1](files/figures/fig1.png)

## Results (medians over people; 95% bootstrap CIs and per-person files in files/results)
- **Dilution (P-B5-1b).** EEG fill-in from half the EEG (35 / 30 channels) plus 0, an equal number, 70 / 61, 102 (magnetometers) or
  306 MEG channels: 0.80 / 0.63 → 0.57 / 0.45 → 0.33 / 0.32 → 0.29 / 0.20 → 0.14 / 0.13 (ds000117 / ds004012). At equal counts MEG
  fill-in from 35 MEG channels also falls when EEG is added (0.43 → 0.35; 0.38 → 0.31), in every person. Post hoc
  (files/code/posthoc_more_meg.py): adding 118 more MEG channels raises the same MEG fill-in by 0.18 in every person, while 35 / 30 EEG
  channels lower it, so the other device, not the channel total, drives the loss (the added MEG channels are also more informative;
  uninformative channels were not tested).
- **Frames (P-B5-1c/1d/1e).** BrainOmni centres and scales each device's sensor positions separately, which overlays the arrays.
  Moving one device's frame silences that device even when it is alone (MEG 0.008 / 0.014; EEG 0.11 / 0.08); a sweep of offsets from
  −3 to +3 units (ds000117) fades the moved device monotonically while the other recovers in mirror image (Spearman −0.95), never
  combining them (best joint EEG 0.78 vs 0.81 alone). A physically co-registered frame did not help (EEG with MEG 0.21 / 0.18), but it
  is itself off-distribution for MEG (MEG alone drops by 0.22 / 0.20 in every person), so it is a weak test of co-registration.
- **Translation (P-B5-1).** EEG in, MEG out, net r (matched minus mismatched window) 0.028 / 0.051 (all 15 / 29 people); MEG in, EEG
  out 0.058 / 0.077; MEG in, MEG out 0.62 / 0.63 (all net r; raw 0.66 / 0.63). A ridge map from other people's paired windows between the tokenizer's EEG-only and
  MEG-only latents, decoded by BrainOmni itself, reaches 0.19 / 0.20, against 0.21 / 0.23 for a sensor-space ridge from the same people.
  A supervised EEG→MEG generator [5] reports r ≈ 0.55 (beta band) without a person split.

| Registered prediction | ds000117 | ds004012 |
|---|---|---|
| P-B5-1 H1 zero-shot EEG→MEG < .03 and below strangers' ridge in ≥ 90% | met (.028; 15/15) | **failed** (.051; 29/29 below ridge) |
| H2 the other device lowers fill-in (both devices) | met | met |
| H3 adapter ≥ .5 of sensor ridge | met (.94) | met (.90) |
| H4 (bold) zero-shot < 5% of adapter | **failed** (16%) | **failed** (24%) |
| Positive controls (self MEG, MEG fill-in > .40) | met | met |
| P-B5-1b C1 70 MEG → EEG < .30 / C2 equal counts restore ≥ .60 | **failed** (.33) / **failed** | **failed** (.32) / **failed** |
| C3 / C4 harm at equal counts, both devices | met / met | met / met |
| R1 random-weight adapter baseline; 0.1–96 Hz check | not yet run (running) | not yet run |
| P-B5-1c F1 moved MEG frame restores EEG / F2 keeps MEG / F3 physical frame ≥ .5 | met / **failed** / **failed** | met / **failed** / **failed** |
| P-B5-1d D1 moved MEG alone ≥ .5 / D2 never > best single + .02 / D3 moved EEG alone ≥ .5 | withdrawn (.008) / met / **failed** | withdrawn (.014) / met / **failed** |
| P-B5-1e E1 monotone fade / E2 no offset combines (ds000117 only) | met / met | — |

## Methods
*Model.* BrainOmni tokenizer (HF OpenTSLab/BrainOmni, Dec 2025; code commit 340d6b5a), frozen, with its own position, type and
amplitude normalisation, quantised latents and reconstructor. Its paper lists one simultaneous EEG+MEG pretraining set (Kymata-SOTO);
its code feeds such files as joint samples (factory/utils.py keeps all channels per segment; signal_type "both") and lists ds000117.
*Data.* ds000117 (Elekta 306 MEG + 70 EEG): 0.5–40 Hz, tSSS, 2-s windows (−1.2 to 0.8 s) around pictures, runs 5–6 (fill-in: first
100 windows), sub-02–16. ds004012 (306 MEG + 61 EEG, rest): same cleaning, 2-s windows, last 40%, sub-02–30. 256 Hz.
*Scores.* Fixed random halves of each device (seed 0); Pearson r per channel and window against the z-scored target, averaged; a
mismatched-window score is stored beside every value. Adapters/ridges: λ chosen on other people only. CPU; PyTorch 2.15 (CPU build).
*Deviations.* (a) Sign tests on BrainOmni's own frame were added to the scorer after 2 of 44 people were seen. (b) C3's baseline is the
stage-A value (all test windows) for 10 ds000117 people and the first-100-window value otherwise; every person falls under either.
(c) After registration, p1b_crowd.py and p1d_controls.py gained only a "skip finished targets" resume line (registered versions and
diff in files/code/registered_versions); p1_score.py was restructured for memory and its secondary MEG→EEG adapter arms were dropped
(amendments 2 and 3, appended to prereg/P-B5-1b.sha256 after the first review). After amendment 3 (dc7532a9) p1_score.py gained only a
"skip targets with existing outputs" resume line (analysis-neutral); ds004012 and ds000117 sub-02–05 stage-B outputs came from the
amendment-3 version, sub-06–16 from the shipped one.
(d) Our first reading of the frame test ("position decides which device the latent follows") was withdrawn by its registered control.

## Limits
One model and its frozen tokenizer; BrainOmni's joint-input gain comes after task fine-tuning, which may undo the dilution. Joint input
was rare in its pretraining (one dataset), a possible cause. The tests show the other device's channels harm the target device; they do
not show whether arbitrary uninformative channels would harm it equally. The Universal Brain Model's fine-tuned MEG+EEG decoding
also lost (−2.9 points) [6]. Input was 0.5–40 Hz; ds000117 may be in its pretraining.

## References
[1] Xiao et al., BrainOmni, NeurIPS 2025, arXiv:2505.18185 (abstract, Sec. 4.3, Table 5, App. H). [2] Earlier paper of this line: frozen
UBM gives simultaneous EEG and MEG separate codes (sci.json). [3] Thölke et al., arXiv:2609.04461. [4] Brain-OF, arXiv:2602.23410
("modality seesaw" in pretraining). [5] Li & Wang, A pre-trained EEG-to-MEG generative framework, arXiv:2602.06990. [6] Banville,
d'Ascoli et al., Universal Brain Model, Meta (2026), App. B.5 and Fig. S10b.
