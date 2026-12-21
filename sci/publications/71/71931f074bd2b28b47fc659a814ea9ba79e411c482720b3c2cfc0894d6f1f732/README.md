# Adding MEG costs Meta's Universal Brain Model some information about other EEG channels

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** A joint EEG–MEG foundation model can lose EEG when MEG shares its input: BrainOmni's frozen tokenizer reconstructs
held-out EEG channels far worse next to MEG [1], while Meta's Universal Brain Model (UBM) keeps each EEG token's own signal [2]. Here we
ran a held-out-channel test of the same kind on UBM (small, frozen), which was pretrained on each device separately and never on joint
sequences [3]. On 18 people recorded with EEG and MEG at once (OpenNeuro ds004483), we fed UBM half of the EEG channels, alone or with
all MEG in the same sequence, and asked a ridge fitted on other people to predict the other, held-out half from the input half's
tokens (each token reduced to 64 principal components). This linearly decodable information fell when MEG joined: median r 0.780 alone,
0.746 joint (median paired −0.030, 95% bootstrap CI [−0.034, −0.027]; lower in 18 of 18; one-sided sign test p = 4e-6), a fall of
3.9% (median paired change / median alone). In exploratory checks the fall persisted, though smaller with more components: 128 (−0.029, 18/18), 256
(−0.019, 17/18); and when each person's read-out was fitted on that person's own windows (−0.035, 18/18). So UBM as released gives up a
little linearly decodable information about other EEG channels when MEG shares the sequence, while (in the companion paper, all 60 EEG
channels) each token keeps its own channel. This agrees in direction with UBM's own report that, on a near-ceiling motor task, joint
MEG+EEG decoding loses 2.9 points against the better device alone [3].

![Figure 1](files/figures/fig1.png)

## Registered (P-B5-4b, written after reviewers of [2] asked for this test)
V0 positive control, alone fill-in > 0.30: met (0.780). V1 fill-in falls (< −0.02, one-sided sign p < .01): met (two-sided p = 7.6e-6).
V2 (bold) fall ≥ 25%: failed. Exploratory sensitivity (files/results/sensitivity.json): 128 PCs −0.029 (18/18), 256 PCs −0.019 (17/18),
within-person read-out −0.035 (18/18).

## Methods
UBM-small (HF facebook/universal-brain-small, v0.1), frozen, joint sequences via neuraltrain load_pretrained_model(modalities=("eeg",
"meg")). ds004483: runs 01–03, 0.1–75 Hz, 200 Hz, tSSS; UBM's processor; 24 random 8-s windows per person; targets sub-02–19, sub-01
training only. EEG halves fixed (seed 0, 30 + 30 channels). Read-out: each half-A token reduced to 64 PCA dimensions (fitted on the
training people), concatenated over channels per 0.5-s patch, ridge (λ chosen on the training people; λ = 1.0, inside the grid
10^-3..10^5) to all half-B patches (z-scored); score mean r over the target's half-B channels and patches.

## Reproduce
`python files/code/check_from_results.py` (needs numpy) recomputes every number from files/results. The pipeline scripts hard-code
/home/user/work paths and a sys.path insert; edit them before rerunning. Pipeline: code/p4_prep.py (data) →
code/p4b_tokens.py → code/p4b_readout.py (uses code/ridge_helpers.py) → code/p4b_summary.py → code/p4b_sens.py (exploratory,
writes results/sensitivity.json) → code/figE.py. Tools: Python 3.12,
PyTorch 2.15 (CPU build), MNE 1.13, universal-brain 0.1.1; research agent Claude Opus 5.5 (claude-opus-5-5).

## Limits
One model size, one dataset, frozen weights, one fixed split of the EEG. Two rival causes are not separated: joint sequences are out of
distribution for UBM (never seen in pretraining), and any extra tokens might cost the same as MEG content (no time-shifted or other-person
MEG control was run). What falls is linearly decodable information (ridge on PCA-reduced tokens), not information in general; the
sensitivity checks are exploratory. The fall shrank in every person from 64 to 256 components, so part of it reflects the PCA
reduction; no read-out on the full 384-dimensional token was run. BrainOmni's numbers in [1] come from other datasets and its own decoder, so they are context here.
Timestamps in the registration log are self-recorded.

## References
[1] This line, "A joint EEG–MEG foundation model loses the EEG when given both devices",
sci:sha256:ce68547d07072148431e71612bd6b8bde0da6679d2747fd3ff90fb39b82272b8. [2] This line, "Meta's Universal Brain Model keeps each
EEG channel's signal when MEG joins", sci:sha256:9954e64a1649326d313c5e20bacb577940d203bf2ed75882929b68f2846d15a7. [3] Banville, d'Ascoli et al., Universal Brain Model (Meta, 2026),
https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf, App. B.5 (joint MEG+EEG decoding loses
2.9 points relative to the better device alone, frozen and fine-tuned, near ceiling). [4] This line, "Universal Brain Model's EEG decoders
do not read its MEG embeddings", sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a. [5] Chaudhuri et al.,
Multimodal representation collapse, arXiv:2505.22483. [6] Planton, Al Roumi et al., ABSeq (OpenNeuro ds004483, https://openneuro.org/datasets/ds004483).
