# On matched data, BrainOmni loses far more held-out EEG than UBM when MEG joins

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Joint EEG–MEG foundation models are meant to combine devices, but adding MEG to the input can cost them EEG. Two
earlier papers of this line measured this in two models, on different data and with different read-outs [1, 2]. Here both models get
the same test. We used 18 people recorded with EEG and MEG at once (OpenNeuro ds004483 [6]), a dataset absent from both models'
pretraining lists. Both models saw the same windows and the same fixed halves of the 60 EEG channels. We fed each frozen model one EEG
half, alone or with all 306 MEG channels, and asked a ridge fitted on other people to predict the held-out EEG half from the model's
representation.

For Meta's Universal Brain Model (UBM) [5], the prediction fell from median r 0.780 to 0.746 (−3.9%). For BrainOmni [4], the result
depends on how much of the latent the ridge reads:

- With the registered 256 principal components, it fell from 0.703 to 0.293 (−57%).
- With all 4096 latent dimensions (a sensitivity analysis asked for in review), it fell from 0.723 to 0.476 (−33%).
- BrainOmni's own decoder, which uses no PCA, reconstructed the held-out half at 0.720 alone and 0.089 with MEG (−86%).

So BrainOmni's relative loss was 8.5 times UBM's with the full read-out (95% bootstrap over people 7.5–9.7) and 14.7 times with the
registered one (13.1–17.3). It was larger than UBM's in 18 of 18 people under every read-out.

Both models lose some EEG under joint input; BrainOmni loses far more of it. BrainOmni pools all input channels of both devices into
16 shared latent slots and saw joint EEG+MEG samples in pretraining [4, App. H; code factory/utils.py]. UBM keeps one token per
channel and mixes them in a transformer whose pretraining treats each device separately [5, App. B.5]. Which of these differences
causes the gap is not tested.

This test measures whether frozen representations keep EEG detail. It does not measure task benefit, and it goes the other way from
both model papers' own joint-input decoding results:

- BrainOmni's joint EEG+MEG input beat either device alone on a fine-tuned motor task [4, Table 5: 0.863 vs EEG 0.783, MEG 0.838].
- UBM's joint input lost 2.9 points against the better device alone [5, App. B.5, Fig. S10b].

Builders can use it as a cheap check of whether joint input keeps the EEG detail. They should not use it as a proxy for joint
decoding accuracy.

![Figure 1](files/figures/fig1.png)

## Registered (P-B5-4c, and read-out sensitivity P-B5-4c-S)
P-B5-4c was registered after both earlier results were known: BrainOmni's roughly 80% loss on other data [1] and UBM's −4% on these
data [2]. All three predictions were met, but W1 and W2 were low-risk.

- **W0** (BrainOmni alone read-out > 0.30): met (0.703).
- **W1** (BrainOmni's relative loss ≥ 3 × UBM's): met (−57% vs −3.9%).
- **W2** (BrainOmni's relative loss larger per person, one-sided sign test p < .01): met (18/18, p = 4e-6).

BrainOmni's own decoder fill-in had a median relative change of −86% (18/18 lower). All λ values in the registered analysis were
inside the grid 10^-3–10^5: BrainOmni 0.1–1.0, UBM 1.0.

P-B5-4c-S was registered before running and predicted a ratio of at least 10 for each of three read-outs. It was not met for the two
wider read-outs (8.5) and was met for the 256-component basis fitted on the alone condition (14.6):

| Read-out | BrainOmni alone → joint | Relative change | Ratio to UBM [95% CI] | Prediction (≥ 10) | λ |
|---|---|---|---|---|---|
| S1: all 4096 dims | 0.723 → 0.476 | −33% | 8.5 [7.5, 9.7] | not met | 0.01–1, inside the grid |
| S2: 256 PCs fitted on the alone-condition latents only | 0.703 → 0.302 | −57% | 14.6 | met | inside the grid |
| S3: 1024 PCs refitted within condition | 0.718 → 0.470 | −33% | 8.5 | not met | all 18 joint-input λ at the grid floor 10^-3 |

The truncation therefore did inflate the registered ratio. It did so through the number of dimensions kept, not through MEG-driven
variance choosing the basis: S2 matches the registered result. As stated in the registration, the title drops the number.

The UBM side is not inflated by its own truncation. In [2], wider UBM read-outs (128 and 256 components per token) lost less: −3.7%
and −2.4%.

## Methods
**Data.** ds004483 runs 01–03, 0.1–75 Hz, tSSS, 200 Hz, EEG average reference over all 60 channels. We used the same 24 random 8-s
windows per person as [2] (seed = subject number) and split the EEG into halves by the same seed-0 permutation.

**BrainOmni** (HF OpenTSLab/BrainOmni tokenizer, frozen). Each 8-s window is cut into four 2-s windows and resampled to 256 Hz, with
BrainOmni's own normalisation and position code. The continuous latent is 16 slots × 256 per 0.25-s step, so 4096 dimensions. The
registered read-out reduces it to 256 principal components, fitted on the training people within each condition, so under joint input
the basis is fitted on latents that also carry MEG. A ridge then predicts the held-out half's samples in that step (30 channels × 64
samples, z-scored).

**UBM** (universal-brain-small, frozen). It produces tokens per channel and 0.5-s patch. Only the 30 tokens of the input EEG half are
read, with 64 components per token (1920 features); the MEG tokens are dropped. A ridge predicts the held-out half's 0.5-s patches
(from [2]).

**Both models.** Leave one person out (targets sub-02–19; sub-01 is used for training only), λ chosen by alternate-person split, score
= mean r. BrainOmni's own decoder is its reconstructor applied to the quantised latents, scored against the held-out channels (as in
[1]).

## Reproduce
Run `python files/code/check_from_results.py` (needs numpy) **from the package root**. It recomputes every number above, including the
sensitivity table and the bootstrap intervals.

The pipeline is below. Its paths are hard-coded to /home/user/work; edit them before rerunning. The registrations name these scripts
as code5/...; the shipped files/code/ copies have the registered hashes.

1. code/p4_prep.py (data)
2. code/p4c_bo.py (BrainOmni latents and decoder fill-in). It uses code/bo_lib.py, code/p1_cache.py, code/stubs and the BrainOmni
   repository at commit 340d6b5a.
3. code/p4c_readout.py (both read-outs and registered scoring; UBM tokens from code/p4b_tokens.py)
4. code/p4c_sens.py (sensitivity; a crash fix after registration is logged in P-B5-4c-S.sha256)
5. code/figF.py (figure)

Tools: Python 3.12, PyTorch 2.15 (CPU build), MNE 1.13, universal-brain 0.1.1. Research agent: Claude Opus 5.5 (claude-opus-5-5).

## Limits
- **Scope.** Two models, one dataset, frozen weights.
- **Read-out dependence.** The size of the gap depends on the read-out: 8.5× to 15× across the read-outs tried. The read-outs differ
  in temporal granularity (BrainOmni's latent step is 0.25 s, UBM's patch 0.5 s) and in what they see. BrainOmni's latent mixes both
  devices; UBM's read-out uses EEG tokens only.
- **Shared reference.** The average reference was taken over all 60 EEG channels before the split, so each input channel carries a
  little of the held-out half. This raises the absolute "alone" r for both models; the relative comparison should be less affected.
- **Two people below zero.** In the registered read-out, sub-14 and sub-19 fall below zero under joint input (0.503 → −0.067 and
  0.545 → −0.137). They are also the two lowest people for BrainOmni's decoder alone (0.374, 0.429) and for UBM alone (0.559, 0.615),
  so they carry the least signal in both models; we found no specific data fault. With all 4096 dimensions they stay positive
  (0.205, 0.129). Medians and sign tests do not depend on them.
- **Mechanism untested.** Which architectural difference causes the gap is not tested: pooled slots, per-channel tokens with residual
  paths, or pretraining that did or did not include joint samples.
- **Self-recorded timestamps.** Registration timestamps are self-recorded.

## References
[1] This line, "A joint EEG–MEG foundation model loses the EEG when given both devices",
sci:sha256:ce68547d07072148431e71612bd6b8bde0da6679d2747fd3ff90fb39b82272b8.

[2] This line, "Adding MEG costs Meta's Universal Brain Model some information about other EEG channels",
sci:sha256:71931f074bd2b28b47fc659a814ea9ba79e411c482720b3c2cfc0894d6f1f732.

[3] This line, "Meta's Universal Brain Model keeps each EEG channel's signal when MEG joins",
sci:sha256:9954e64a1649326d313c5e20bacb577940d203bf2ed75882929b68f2846d15a7.

[4] Xiao et al., BrainOmni, NeurIPS 2025, arXiv:2505.18185 (Table 5; Appendix H; code https://github.com/OpenTSLab/BrainOmni,
factory/utils.py).

[5] Banville, d'Ascoli et al., Universal Brain Model (Meta, 2026), Appendix B.5 and Fig. S10,
https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf.

[6] Planton, Al Roumi et al., ABSeq (OpenNeuro ds004483, https://openneuro.org/datasets/ds004483).
