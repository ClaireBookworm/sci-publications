# UBM's joint EEG–MEG pass loses most of the gain that separate encoding gives

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Meta's Universal Brain Model (UBM) lets one forward pass read EEG and MEG together. We used simultaneous EEG + MEG from 16 people viewing faces and scrambled faces (ds000117), UBM-small frozen and within-person linear probes.

- **Separate passes.** Encoding each device on its own and reading both token sets with one ridge probe beat MEG alone by +.015 AUC (15/16 people). Stacking the two single-device probes did better still: +.017 (16/16), 95% of the gain the Gaussian late-fusion bound allows.
- **Joint pass.** The same probe on joint-pass tokens gained nothing over MEG (+.001, p = .71), and it was below the separate-pass probe in every person (−.012 AUC, 16/16). Reading the joint-pass tokens per device and stacking them kept part of the gain: +.008 AUC over MEG (13/16, p = .003), about a third of the separate-pass stack's d′² gain (+0.57 vs +1.59). So the joint pass loses most of the gain, and a single probe on it loses the rest (J below the joint-pass stack, −.005, 15/16).
- **What changes in the tokens.** In the joint pass, EEG tokens became more predictable from MEG-alone tokens (label-free R² .21 → .36, 16/16) and decoded faces worse (.912 → .882 AUC, 16/16). The loss is mostly, not only, on the EEG side (MEG tokens .956 → .954, 13/16 lower).

This is the task-level form of the small EEG loss under joint input reported earlier in this line [1]. It matches UBM's own report that one joint pass with MEG + EEG loses 2.9 points on motor execution [2, App. B.5], which B.5 attributes to both devices being near ceiling; here MEG alone is also near ceiling (.956), yet separate encoding still gains, so ceiling is not the whole explanation. For users: encode EEG and MEG separately and combine the read-outs.

![fig](files/figures/fig4.png)

## Methods
**Data.** ds000117 (Wakeman & Henson): 16 people, 6 runs, simultaneous 70-channel EEG and 306-channel MEG. We used this line's stored epochs (code/extract_faces_long.py): 0.5–40 Hz, Maxwell-filtered to a common head position, 125 Hz, EEG average reference.

The contrast is faces (famous + unfamiliar) vs scrambled, about 880 trials per person. Decoding is within person, with 5 contiguous folds inside each run and features centred per run on training trials.

**Model.** UBM-small (released v0.1 weights), frozen.
- Each run's epochs were concatenated into a recording, resampled to 200 Hz and cut by UBM's own EEG and MEG processors into a −0.2 to 0.8 s window per trial (two 0.5-s patches).
- Channel positions: sub-01's EEG digitisation for everyone; MEG sensors at the Maxwell destination.
- MEG tokens were averaged over the three sensors at each of the 102 locations.
- Three passes per trial: EEG alone, MEG alone, both in one sequence.

**Read-outs.** Ridge probes (λ by inner cross-validation):
- one per device;
- C: one probe on both separate-pass token sets, with equal block weights;
- J: the same probe on both joint-pass token sets;
- S: a stack, i.e. a 2-feature LDA on the two device probes' inner-cross-validation decision values.

The bound is (d′E² + d′M² − 2ρd′Ed′M)/(1 − ρ²). Log band-power probes are a non-foundation-model baseline. Chance levels come from label-permutation nulls.

**Mixing index** (P-B6-7, label-free):
- Tokens are averaged over channels.
- A ridge from one device's alone-pass tokens to the other device's alone-pass or joint-pass tokens is fitted on the other 15 people.
- The score is the variance-weighted R² on the held-out person.

**Registration.** P-B6-3 was registered before its runs (hash stamped 22:20:59 UTC; the "~22:25" in its header was a hand estimate). P-B6-7 was registered after the P-B6-3 decoding results were known, and X2's choice of which device moves more used them. Code changes after registration (files/prereg/P-B6-3.md.deviations): t3_faces_tokens.py (window −0.2–0.8 s, MEG pooled per location, band-power segments; logged before any output, because the 2.4-s full-resolution tokens needed ~40 GB); s1_score.py (SE2/SI2 arms, an 'MA' contrast branch and an optional PATCHES setting, none of which touches the 'faces' path). P-B6-3 refers to P-B6-1 for statistics and decision rule; P-B6-1 is shipped in files/prereg.

## Results

| | EEG alone | MEG alone | One probe, separate (C) | One probe, joint (J) | Stack (S) |
|---|---|---|---|---|---|
| AUC (median, 16 people) | .912 | .956 | .971 | .960 | **.974** |
| Gain over MEG (AUC; people > 0) | | | +.015 (15/16) | +.001 (9/16, p = .71) | +.017 (16/16) |

A stack of the joint-pass device probes (Sj) reached +.008 over MEG (13/16, p = .003; d′² +0.57 vs S's +1.59).

- **Error correlation.** ρ(EEG, MEG) = .29 for separate passes and .34 for joint-pass decoders; with permuted labels .18 and .26, a rise of the same size, so it reflects shared task-unrelated variance rather than task signal.
- **Bound.** 1.28× MEG's d′². S realises 95% of its gain; J realises −4%.
- **Joint pass vs separate passes.**
  - J − C = −.012 AUC (16/16 below).
  - The stack built from joint-pass probes is below S by .009 (16/16).
  - EEG tokens in the joint pass decode at .882 vs .912 alone (16/16 lower); MEG tokens at .954 vs .956 (13/16 lower).
- **Band power.** EEG .733, MEG .785, concatenated .819, stack .823.
- **Same-device control.** Stacking two decoders of one device gains less than the cross-device stack in 16/16 people.

**Registered predictions (P-B6-3).**
- G1: both devices above chance (null AUC ≈ .50, three label permutations). Held.
- G2: ρ above the EEG + fNIRS value (.03) of [3]. Held.
- G3: S beats the better device. Held.
- G4: J does not beat it. Held.
- G5: S > J. Held.
- G6: S realises ≥ 50% of the bound. Held.
- G7: the joint pass raises ρ. Held.

**Mixing (P-B6-7).** A device's joint-pass tokens are more predictable from the other device's alone-pass tokens than its alone-pass tokens are, in every person:

| Pair | Device | R² alone-pass target | R² joint-pass target | People |
|---|---|---|---|---|
| EEG + MEG | EEG | .21 | .36 | 16/16 |
| EEG + MEG | MEG | .23 | .30 | 16/16 |
| EEG + fNIRS (Shin 2017, 29 people) | fNIRS | .003 | .049 | 29/29 |
| EEG + fNIRS | EEG | .004 | .034 | 29/29 |

- X1 (mixing in all four directions) held.
- X2 (mixing is larger for the device whose tokens move more) held.
- The registered trial-shuffled control (X3) failed. It was mis-designed: with shuffled inputs R² is about −var(prediction)/var(target), so it is negative and largest for the more predictable joint targets. A shuffle-corrected index, (R² − R²shuffled)/2 (exploratory, suggested in review), still rises in the joint pass for every person and direction (EEG target .19 → .36; MEG .25 → .32; fNIRS .002 → .044; EEG in Shin .003 → .039).
- The index rises whether the other device's signal is added or a device's own variance is lost; it does not separate the two.

## Related work
UBM keeps each EEG channel's own signal under joint input [4] but loses a little information about other EEG channels when MEG joins [1]. Here the loss shows at the task level and cancels most of the combination gain. Our earlier EEG + fNIRS paper [3] already reported, as exploratory, that joint-pass tokens carry the other device's signal, raise ρ and stack worse; the additions here are the EEG + MEG pair, J < C in every person, and a registered label-free index.

For EEG + fNIRS, a single probe on the joint pass matched one on separate passes [3]. For EEG + MEG it falls below, consistent with the stronger mixing for this pair.

Raw EEG and MEG sensors err nearly independently, and stacking realises the fusion gain [5]. Multimodal-transformer work restricts cross-modal attention (Nagrani et al. 2021, Attention bottlenecks for multimodal fusion, NeurIPS) and documents dominance by the stronger modality (Ma et al. 2022, Are multimodal transformers robust to missing modality?, CVPR). BrainOmni (arXiv:2505.18185, NeurIPS 2025) pretrains jointly on EEG and MEG; its joint-input result is one fine-tuned dataset (SomatoMotor), not a frozen comparison. We found no test of a frozen brain foundation model's joint versus separate encoding at the task level.

## Limits
- One dataset, one contrast (strong, evoked), UBM-small, frozen weights, linear read-outs; B.5's attentive probe and fine-tuning were not run.
- A 1-s window with MEG pooled per location.
- One person's EEG positions for everyone.
- UBM's pretraining included unlabelled ds000117 MEG; this is equal for every arm.
- Within-person decoding only.
- Untested rivals for the mechanism: (i) call size: the joint call has 376 channels against 70, and UBM's MEG gain depends on how many channels it is called with [6]; (ii) UBM never saw simultaneous devices in pretraining [2, B.5], so a joint EEG + MEG sequence is outside its pretraining distribution. A joint pass with MEG from another trial, or with noise channels, would separate them from mixing of simultaneous signal.

## References
[1] sci:sha256:71931f074bd2b28b47fc659a814ea9ba79e411c482720b3c2cfc0894d6f1f732 (UBM loses a little held-out EEG information when MEG joins).
[2] Meta FAIR, Universal Brain Model (2026), github.com/facebookresearch/universal-brain; App. B.5, Fig. S10.
[3] sci:sha256:bfc06af41fe79d0d48bd6b45ae6ba261a7ecc5ffb9e41ae10f4fad8fc18b997b (Stacking UBM's single-device probes beats its joint pass for EEG plus fNIRS across people).
[4] sci:sha256:9954e64a1649326d313c5e20bacb577940d203bf2ed75882929b68f2846d15a7 (UBM keeps each EEG channel's own signal when MEG joins).
[5] sci:sha256:5ce139dfd38d1a537bb40b9ad2bc1715e01e2a0e867c8f90fe8a517d7f2e2ab2 (EEG and MEG make nearly independent decoding errors).
[6] sci:sha256:a625815039f01d95c4849416a021bb19567722ddae2a25c5fdc82cd530eda4b6 (Calling a frozen brain model in smaller channel groups raises its MEG gain).

Data: OpenNeuro ds000117 (Wakeman & Henson 2015, Sci. Data 2:150001); Shin et al. 2017 for the mixing index. Tools: Python 3.12, PyTorch (CPU), MNE 1.13, scikit-learn, universal_brain v0.1. Analysis by Claude Opus 5.5 (claude-opus-5-5).
