# Meta's Universal Brain Model keeps each EEG channel's signal when MEG joins

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Fed simultaneous EEG and MEG together, the frozen tokenizer of BrainOmni [1], a joint EEG–MEG foundation model,
reconstructs held-out EEG channels worse, more so as more MEG channels are added [2]. We asked a narrower question of a second,
independently built multi-device encoder, Meta's Universal Brain Model (UBM) [3]: does each EEG token still carry its own channel's
signal when MEG shares the sequence? On 18 people recorded with EEG and MEG at once (OpenNeuro ds004483, absent from both models'
pretraining lists), a linear read-out of each EEG token's own 0.5-s signal, fitted on other people, was unchanged: median r 0.891
alone and 0.893 joint (median paired difference +0.0019, 95% bootstrap CI [−0.0009, +0.0025]; lower in 6 of 18). This holds although
the EEG tokens themselves changed considerably (descriptive: cosine 0.58, linear CKA 0.83). Our registered prediction that UBM would
lose EEG information under joint input failed. Two cautions frame it. UBM's own paper reports that its only EEG+MEG pair loses 2.9
points of decoding accuracy with joint input relative to the better device alone, frozen and fine-tuned, near ceiling, and that UBM was never pretrained on joint sequences
[3, App. B.5]. And a transformer with residual paths and one token per channel may keep each token's own signal by construction
(its App. B.6 finds an iEEG contact's high-gamma power almost perfectly predictable from its token). So this test shows that joint input does not erase
per-channel content in UBM; it cannot say whether UBM, like BrainOmni, loses information about other channels.

![Figure 1](files/figures/fig1.png)

## Results (registered P-B5-4; every number: `python files/code/check_from_results.py`)
| Prediction | Result |
|---|---|
| U0 positive control: EEG-alone read-out > 0.30 | met (0.891) |
| U1 EEG read-out falls under joint input (median change < −0.02, sign test p < .01) | **failed** (+0.0019; one-sided p = 0.95) |
| U2 MEG change smaller in magnitude than EEG change | **failed** (MEG +0.0061, EEG +0.0019) |
| U3 (bold) EEG falls by ≥ 25% | **failed** |
Exploratory: the MEG read-out rose slightly with EEG present (0.838 → 0.844; higher in 18/18). Descriptive: MEG tokens changed little
(cosine 0.96, CKA 0.98). The asymmetry follows each device's share of the joint sequence: EEG tokens shared it with 4,896 MEG tokens
(84% of the sequence), MEG tokens with 960 EEG tokens (16%); it should not be read as device-specific robustness.

## Methods
*Model.* universal-brain-small (HF facebook/universal-brain-small, v0.1; 12 layers, width 384), frozen. Joint input: the model loaded
with both its EEG and MEG tokenizers (neuraltrain `load_pretrained_model(..., modalities=("eeg","meg"))`), both devices' patches in
one sequence; single-device passes reproduce the released encoders exactly (max difference 0).
*Data.* ds004483 (Elekta 306 MEG + 60 EEG; auditory sequences), runs 01–03 per person: 0.1–75 Hz, notch, 200 Hz, tSSS with fine
calibration and cross-talk, average-referenced EEG; UBM's own processor (60 EEG channels kept); 24 random non-overlapping 8-s windows
per person. sub-01 was the pilot (used only as a training person); targets sub-02–19.
*Read-out.* For each token (one channel × 0.5 s), a ridge from its 384 dimensions to its own z-scored 100-sample input patch, fitted on
the other 18 people (including the sub-01 pilot; λ by alternate-person split; λ sat at the lowest grid value, 0.1 × mean eigenvalue, in all 72 fits), scored as mean
r on the target's tokens. MEG: 100 fixed sensors.
*Registration.* files/prereg/P-B5-4.md (sha256 and self-recorded time). The direction of the token change was seen before registration
in a pilot on another dataset (ds004012 sub-01: cosine 0.62, CKA 0.80). Amendments (runs 01–03 and 24 windows, for CPU time; a
metadata-only fix for concatenating runs) were logged before any read-out was computed.
*Tools.* Python 3.12, PyTorch 2.15 (CPU build), MNE 1.13, universal-brain 0.1.1; research agent Claude Opus 5.5 (claude-opus-5-5).

## Limits
The read-out tests own-channel content only, not held-out-channel reconstruction (UBM ships no decoder), and no sensitivity control
was run (for example the same read-out before the shared transformer, from a random-weight UBM, or for a channel that was removed from
the input). Whether pooling all channels into 16 shared slots explains BrainOmni's loss is a hypothesis; the two models also differ in
residual paths, pretraining objective and data, and exposure to joint sequences. One model size (small), one dataset, frozen weights.

## References
[1] Xiao et al., BrainOmni, NeurIPS 2025, arXiv:2505.18185 (16 latent slots). [2] This line, "A joint EEG–MEG foundation model loses
the EEG when given both devices", sci:sha256:ce68547d07072148431e71612bd6b8bde0da6679d2747fd3ff90fb39b82272b8. [3] Banville, d'Ascoli
et al., Universal Brain Model (Meta, 2026), https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf,
App. B.5 (joint decoding: EEG+fNIRS gains; iEEG+EEG and MEG+EEG lose, MEG+EEG −2.9 points frozen and fine-tuned) and B.6.
[4] This line, "Universal Brain Model's EEG decoders do not read its MEG embeddings",
sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a (separate passes); here both devices share one pass.
[5] NeuroSync-Bench, arXiv:2612.10634. [6] Chaudhuri et al., arXiv:2505.22483. [7] Planton, Al Roumi et al., ABSeq (OpenNeuro ds004483).
