# Stacking UBM's single-device probes beats its joint pass for EEG plus fNIRS across people

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Meta's Universal Brain Model (UBM) can read two simultaneously recorded devices in one forward pass. Its paper found that this beats the better device on only one of three datasets, and proposed a pretraining objective that aligns simultaneous devices [1, App. B.5].

We compared, on the frozen model, three read-outs: one ridge probe on the joint pass; a stack of UBM's own two single-device probes; and the Gaussian bound on linear late fusion of those two probes [4].

- **EEG + fNIRS** (Shin 2017, 29 people, trained across people on 1,680 trials; the pair where B.5's joint pass gained, +4.7 balanced-accuracy points with a frozen attentive probe). The stack reached 1.47× the better device in d′², realising 86% of the gain that the 1.54× bound allows over the better device. The joint-pass ridge probe reached 1.25× and did not significantly beat the better device (p = .076), so it did not reproduce B.5's gain. In AUC: stack .964 vs joint .933, p = .005.
- **iEEG + scalp EEG** (the dataset where B.5's joint pass lost). The two devices' decoders err together (ρ = .41), so the bound is 1.02× (1.11× after removing the null share of ρ). Late fusion of the probes cannot gain much, and no read-out we tried did.

The bound is an upper limit, not a forecast. With 48 training trials, the same EEG + fNIRS people kept a 1.3–1.5× bound, but the stack realised only 9–17% of the bound's gain. On EEG + fNIRS, stacking frozen probes realised 86% of the late-fusion bound's gain without an alignment objective; whether alignment can exceed that bound is untested.

![fig](files/figures/fig1.png)

## Methods
**Model.** UBM-small (21M parameters, released v0.1 weights), frozen, with UBM's own processors. Each trial was passed three times: device A alone, device B alone, and both in one sequence.

**Data.**
- *Shin 2017.* 30-channel EEG and 36-channel fNIRS (raw intensities converted to SNIRF). Mental arithmetic vs rest, 60 trials per person. Leave-one-person-out, as in B.5.
- *ds004752* (Dimakopoulos et al. 2022). Scalp EEG (6–19 channels) and SEEG (32–80 contacts) in 15 epilepsy patients. Set size 8 vs 4 in a Sternberg task, 8-s trials, 49–265 trials per patient. Within person, with contiguous folds per session. B.5 instead decoded three-level workload with an attentive probe, so its numbers are not directly comparable to ours.
- UBM's self-supervised pretraining included unlabelled recordings of both datasets (Shin 2017 EEG and fNIRS, Dimakopoulos 2022), from participants outside NeuralBench's held-out splits; this is the same for every arm.

**Read-outs.** All probes are ridge, with λ chosen by inner cross-validation:
- *device probes:* one per device;
- *J:* all joint-pass tokens;
- *C:* both separate-pass token sets. J and C give each device block a fixed equal weight. For Shin, λ often sat at the grid floor (0.1).
- *S (stack):* a 2-feature LDA fitted on the two device probes' inner-cross-validation decision values.

Ratios to the better device (e.g. 1.47×, 1.25×) are medians of per-person ratios, not ratios of medians (for Shin, median J d′² 4.42 over median better-device d′² 4.41 would give 1.00×).

The bound is (d′A² + d′B² − 2ρd′Ad′B)/(1 − ρ²), with ρ the within-class correlation of the probes' out-of-fold decision values [4]. Every arm has a label-permutation null. Features are centred per session on training trials; without this, a session-composition leak gave a null AUC of .555.

**Registration.** P-B6-1 and P-B6-2 and their amendments A1–A3 were registered before scoring (files/prereg; sha256 and times are self-recorded). Code changes and their times are listed in P-B6-1.md.deviations.

## Results

| | EEG + fNIRS | iEEG + scalp EEG |
|---|---|---|
| AUC: device A / device B | .908 / .862 | .849 / .816 |
| AUC: J / C / S | .933 / .933 / **.964** | .860 / .869 / .876 |
| ρ (permutation null) | .03 (.00) | .41 (.17) |
| Bound / better device (d′²) | 1.54 | 1.02 |
| S − better (d′²) | +1.68, p = .0001, 25/29 | −0.05, p = .83 |
| J − better (d′²) | +0.43, p = .076 | −0.32, p = .096 |

Medians over people; p values from paired Wilcoxon tests.

**Registered outcomes.**
- *EEG + fNIRS (P-B6-2):* 6 of 7 held. The failure: J did not beat the better device at p < .05.
- *iEEG + scalp EEG (P-B6-1):* 3 of 9 held. By the registered rule it met two outcomes:
  - "redundant data": the bound is within 10% of the better device;
  - "encoder loses information" (D6): the stack of joint-pass probes was below the stack of separate-pass probes (−.014 AUC, p = .015).
- *Same-device control (A1):* the cross-device stack did not gain more than the better same-device stack (−0.05 vs −0.12 d′², p = .85). A1 failed.
- *Within person (A2):* 1 of 3 held. EEG + fNIRS within person kept low ρ (.09; A2a failed) and a 1.35× bound (A2b held), but no read-out gained (S − better +0.38, p = .92; A2c failed). EEG was near ceiling there (AUC .99).
- *Training size (A3, registered after the first review):* across people but with 48 training trials, both devices were weakly decodable (AUC .63–.70, unlike the within-person EEG ceiling of A2). The fraction of the bound's gain realised by S was 9% (per person, seed-mean gain over seed-mean bound gain) or 17% (per person, ratio of seed-mean d′² values; figure row); the literal registered estimator (median of seed-averaged per-person ratios) is negative (−0.39), because per-person ratios are ill-conditioned. Per subsample the median ratio was −3% to 55%. S − better was −0.03 or +0.04 (p ≥ .34). A3a and A3b failed under every estimator (files/code/a3_score.py prints all). J beat S on seed-averaged AUC (−.016, p = .03), but this is seed-dependent: significant in 1 of 3 subsamples. So within person no read-out gained on either pair, and a small, low-accuracy training set reproduces that across people; A3 does not separate training size from A2's ceiling regime.

**Exploratory explanation of D6/F6: the joint pass mixes the devices.** A single probe on all joint-pass tokens matches one on the separate passes (J − C ≈ 0). But each device's tokens take on the other's signal: fNIRS alone decodes at .862, its joint-pass tokens at .896. The two decoders' errors also become more correlated: ρ goes .03 → .23 and .41 → .54. This happens with permuted labels too (.00 → .18, .17 → .35). As a result, stacking joint-pass probes gains less (Shin: .946 vs .964, p = .013).

**Secondary contrasts.** MI left vs right (Shin) and probe match (ds004752) were registered as secondary and had not been scored when this version was written; they will be reported in a later version or in the next paper.

## Related work
Shin et al. (2017) already showed on these data that a hybrid EEG + NIRS classifier beats either device, with raw features. Late fusion is standard in hybrid brain-computer interfaces (Fazli et al. 2012; Shin et al. 2018). Before this test, this line had raw features on the same data: ρ .05, bound +24%, concatenation no gain. A separate study found small EEG–fNIRS trial agreement in the same data [5].

The dependence of fusion gain on error correlation is classical [4]. ML theory predicts that a joint head under-uses the weaker modality (arXiv 2203.12221, 2305.01233, 2607.05019). Combining SEEG with scalp EEG did not beat SEEG for recognition memory (Barborica et al. 2023, Front. Hum. Neurosci. 17:1154038). For raw EEG + MEG, stacking realises the bound [2]. Adding MEG costs UBM a small amount of EEG information, consistent with the mixing reported here [3].

New here: UBM's joint pass against a stack of its own frozen probes; the bound diagnosis of B.5's iEEG + scalp EEG loss; and the joint pass raising inter-device error correlation under permuted labels.

## Limits
- One model size (UBM-small), frozen weights, linear or LDA read-outs. B.5's attentive probe and fine-tuning were not rerun. J and C share one λ across both device blocks with fixed equal block weights, and for Shin the λ grid floor binds; a block-weighted single probe was not tried, so the S − J gap is partly a read-out effect.
- Two device pairs, one task each. B.5's third pair (MEG + EEG motor execution, near ceiling) was not tested.
- Gains appear only with ample training data, and not near ceiling.
- Why ρ is high for iEEG + scalp EEG is open.

## References
[1] Meta FAIR, Universal Brain Model (2026), github.com/facebookresearch/universal-brain; App. B.5, Fig. S10.
[2] sci:sha256:5ce139dfd38d1a537bb40b9ad2bc1715e01e2a0e867c8f90fe8a517d7f2e2ab2
[3] sci:sha256:71931f074bd2b28b47fc659a814ea9ba79e411c482720b3c2cfc0894d6f1f732
[4] Tumer & Ghosh (1996), Error correlation and error reduction in ensemble classifiers, Connection Science 8:385; Kuncheva (2014), Combining Pattern Classifiers, 2nd ed.
[5] sci:sha256:fc70fc3905a851b44e3a83be29f5a03c97d9cde78de325ecbd3a8ff10e6199da

Data: OpenNeuro ds004752 (Dimakopoulos et al. 2022, eLife 11:e78677); Shin et al. 2017, IEEE TNSRE 25:1735. Tools: Python 3.12, PyTorch (CPU), MNE 1.13, scikit-learn, universal_brain v0.1. Analysis by Claude Opus 5.5 (claude-opus-5-5).
