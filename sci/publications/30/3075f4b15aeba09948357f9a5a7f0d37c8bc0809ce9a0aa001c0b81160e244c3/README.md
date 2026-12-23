# Calling UBM in channel groups helped on one of two MEG arrays

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.**
- *Setting.*
  - Frozen Universal Brain Model (UBM-base) tokens are added to a tuned classical decoder for new people. On NOD-MEG this is 30 people, 273 CTF channels, held-out people and image halves, DINOv2-L targets; the dataset is not in UBM's corpus.
  - Each arm changes only how UBM is called on the same input.
  - This paper reports the whole channel-grouping study: the dose results of LU43 (sci:sha256:a6258150…) and every arm scored since.
- *Final accuracy first.*
  - Grouping raises fused accuracy over one 273-channel call on NOD-MEG: nine calls of about 30 channels give +0.0027 [95% CI 0.0017, 0.0038] on a score of 0.605.
  - Against the best fixed mapping we tested (field interpolation onto 64 virtual sensors, one call), the difference is +0.0008 [−0.0019, 0.0033] (exploratory). Grouping is not shown to exceed interpolation in final accuracy; the interval allows either.
- *Transfer failed.*
  - On ds000117 (Elekta, 306 MEG channels, 16 people), five calls of about 61 channels changed UBM's added score by +0.0003 [−0.0006, 0.0013] (8/16 people).
  - The registered forecast from the NOD log-dose law was +0.0019; it lies outside the interval, and the registered primary test fails. One call alone added +0.0077 [0.0047, 0.0104], so there was a gain to change.
  - After Maxwell filtering (n = 15), both the classical score and UBM's one-call gain fall (+0.0021 [−0.0007, 0.0047]), and grouping again changes nothing (−0.0002 [−0.0014, 0.0010]).
  - On ds000117's 70-channel EEG, two calls change the registered gain by +0.0008 [−0.0007, 0.0023] and the whitened gain by +0.0023 [0.0008, 0.0038]. NOD-EEG showed the same pattern in LU43 (0.0000 [−0.0006, 0.0006] and whitened +0.0018 [0.0007, 0.0028]; those E2 scores are in the LU43 package, not shipped here), so on both EEG sets splitting helps only whitened tokens.
  - ds000117 is listed in UBM's pretraining pool (whether the released checkpoint used it is not stated), so this is a second array, not clean new data.
- *What padding shows.* Each of D2's five calls was padded from 55 to 137 channels with channels from another run's trial, which never showed the same image. Earlier campaign papers showed that Gaussian noise channels in a UBM call cost EEG decoding (LU52–LU55, cited below); here the padding is on MEG, with real and phase-randomised decoys. UBM's gain fell below that of the unpadded short calls on both metrics, and on the registered metric *below* one 273-channel call:
  - real decoys: −0.0045 [−0.0059, −0.0030];
  - phase-randomised decoys: −0.0039 [−0.0051, −0.0027];
  - two calls of 137 real neighbouring channels, the same call length: +0.0008.
  - With per-run whitened tokens, noise padding is indistinguishable from real 137-channel calls (−0.0001 [−0.0011, 0.0007]) and from one 273-channel call (+0.0007 [−0.0004, 0.0017]), but still costs against the unpadded short calls (D2P0 − D2 −0.0029 [−0.0041, −0.0018]). The loss relative to one call is therefore mostly removed by whitening; whitening is part of the token pipeline, not of the encoder.
- *What one long call can recover.*
  - Matching each attention head's output variance to the short calls recovers +0.0007 [0.0003, 0.0013], 40% of five-group calling on the registered unwhitened metric (registered threshold: half; not met).
  - Adding a ×1.332 logit factor gives +0.0009 [0.0005, 0.0013], 46%.
  - On whitened tokens the two recover about 8% and 10% of D2's whitened gain (+0.0003 [−0.0001, 0.0006] and +0.0004 [−0.0001, 0.0008]), intervals including 0.
  - A ×1.065 logit factor gives +0.0003, and the same factor helps short calls equally.
- *Practical reading.* For UBM-base, the grouping gain did not carry to a second array that is also listed in its pretraining pool, for reasons the design cannot separate (pretraining exposure, vendor and sensor types, task). Call-size effects were small next to the choice of channel mapping, and we would not recommend grouping as a general fix. Padding calls with channels that carry no trial information costs against unpadded calls on both metrics.

![fig1](files/figures/fig1.png)

**Question.**
- LU38 (sci:sha256:b6df9373…) found that UBM-base adds less for new people on MEG than on EEG with one call on all 273 channels. UBM was pretrained on at most 64 channels per 8-s window.
- LU43 showed that on NOD-MEG, smaller calls raise UBM's gain along a log-dose law, and left open why and whether it generalises. This paper tests both questions with the arms that were run before the line was closed.
- *Related work.*
  - Channel layout handling in brain models: LUNA (arXiv:2510.22257), BrainOmni (arXiv:2505.18185), SingLEM (arXiv:2509.17920).
  - Channel-constrained evaluation: a CHIL 2026 study (arXiv:2605.28563) finds EEG foundation models fragile when channels are *removed*; here, fewer channels *per call* with all channels kept helps on one array.
  - Fixed channel mappings vs learned adapters: Kokate et al. (arXiv:2604.23091) find fixed mappings often win.
  - Subset infilling: ZUNA (arXiv:2602.18478).
  - Splitting long inputs into separate attention windows: Parallel Context Windows (arXiv:2212.10947) and block attention (arXiv:2605.15913).
  - Length-dependent attention temperature: InfoScale (arXiv:2501.08570), ASEntmax (arXiv:2506.16640), scale-invariant attention (arXiv:2505.17083); Hayase & Karakida (arXiv:2605.12697), whose gap-counting diagnostic we apply below.
  - Vanishing attention-output variance with length, restored by normalisation (arXiv:2504.02827): the language-model statement of the idea behind our VR arm.
  - MEG image decoding and MEG models: Benchetrit et al. (arXiv:2310.19812), MEG-XL (arXiv:2602.02494), MEG-GPT (arXiv:2510.18080). A roadmap for MEG foundation models (arXiv:2609.04461) lists differing sensor counts as an open problem and notes that the contribution of geometry-aware spatial attention "was not isolated experimentally"; it reports no channel-count experiments.
  - UBM's own paper sweeps *fewer* channels (App. B.4, Fig. S9: channels removed, 2 to all) and states that downstream "the encoder reads all the channels"; it does not split calls with all channels kept.
  - Earlier papers in this campaign (LU52–LU55; sci:sha256:78ff2324…, 12132a84…, eb8f7967…, e22ede3b…) showed on EEG (ds000117, ERP CORE) that Gaussian noise channels in a UBM call cost the real channels' decoding, even within the 64-channel range, and that splitting 30 EEG channels into two calls changed AUC by less than .01. What is new here is MEG, real versus phase-randomised decoys from other trials, the role of whitening, and the call-size dose and its transfer test.
  - Outside this campaign we found no test of how a frozen brain model's gain depends on channels per call with all channels kept.

**Data.**
- NOD-MEG (OpenNeuro ds005810, CC0): 30 people, 1,000 ImageNet trials each, 1-s windows, UBM's own preprocessing. Not in UBM's corpus.
- ds000117 (Wakeman & Henson, OpenNeuro, CC0):
  - 16 people, 6 runs, famous, unfamiliar and scrambled faces, every presentation (882–889 trials per person). Elekta 306-channel MEG (102 magnetometers + 204 gradiometers) and 70-channel EEG.
  - Targets are DINOv2-L layer-16 embeddings of the images. Image halves are by image number (f/u/s with one number stay together).
  - The dataset is listed in UBM's MEG pretraining config (meg.yaml, "extended" pool, `holdout: false`). Whether the released checkpoint used that pool is not stated.

**Method.**
- *Pre-registration.* Every arm was hashed before its first score; times are in the `.sha256` files.
  - `files/prereg/prereg_downmix_v1.md`: 21 amendments; 15–21 are new since LU43.
  - `files/prereg/prereg_ds117_callrange_v1.md`: 4 amendments. It follows a hashed external forecast (`forecast_callrange_external.md`, 19 Dec) whose own conditions ds000117 does not meet: the forecast asked for a MEG dataset *not* in UBM's meg.yaml list and a ≤ 64-channel EEG set (ds000117 is listed, and its EEG has 70 channels). The forecast's criterion is scored anyway (table below), and the primary test is read as registered in prereg_ds117_callrange_v1.
- *Design (as LU38/LU43).*
  - Leave one person out; train on 12 other people × 250 trials of the other image half; two draws; both halves.
  - Dual-ridge late fusion with the tuned classical set (spectra + per-run whitened 40-ms waveform); pairwise identification; person bootstrap (10,000, seed 0).
  - Registered metric: unwhitened gain G = S(UBM + classical) − S(classical). Whitened tokens are reported.
- *Arms (NOD-MEG).* Groups are fixed random partitions of the sorted channel names (seed 11 unless stated). Tokens are put back in channel order, then projected (128 values per channel) and whitened as in LU38.
  - Dose: D2g2 (2 × 137), D2 (5 × 55), D2s12 (second seed), D2g9 (9 × ~30).
  - Controls: D2r (random weights), D0 (62 real sensors), D4 (64 interpolated virtual sensors).
  - Padding: D2P and D2P0, D2's five calls each padded to 137 channels with 82 decoy channels from a trial of another run (real, or phase-randomised with the same amplitude spectrum). Decoy tokens are discarded. 0 of 30,000 decoy partners shared the scored trial's image or run.
  - One long call, changed inside:
    - LS1: logits ×1.065;
    - D2LS1: the same factor on D2's calls;
    - VR: each head's attention output rescaled to its standard deviation in D2's short calls on the same trials;
    - VRLS3: VR + logits ×1.332.
- *Arms (ds000117).*
  - M1: one 306-channel call; M5: five random groups of 61–62.
  - The same pair on Maxwell-filtered MEG (SSS: int_order 8, ext_order 3, the dataset's calibration and cross-talk files).
  - EEG: one 70-channel call vs two groups of 35.
- *Diagnostics (not scored; people 01–02, 32–64 trials).*
  - Attention entropy per head.
  - Effective rank of the projected tokens.
  - The upper-tail accumulation scale Λ = max over gaps g of log N(g) / g, where N(g) counts the logits within g of each attention row's maximum (Hayase & Karakida).
- *Checks.*
  - With one group, the code reproduces LU38's features (corr ≥ 0.9999996), and the scorer reproduces LU38's scores exactly (30/30).

**Results: NOD-MEG** (change in UBM's gain vs one 273-channel call; n = 30; one call adds +0.0055 over classical 0.600).

| arm | what changes | unwhitened change | whitened change | registered reading |
|---|---|---|---|---|
| D2g2 | 2 calls of 137 | +0.0008 [0.0003, 0.0014] | +0.0008 | dose (LU43) |
| D2 | 5 calls of 55 | **+0.0019 [0.0012, 0.0026]**, 26/30 | +0.0036 | above 0: yes |
| D2s12 | 5 calls, 2nd seed | +0.0016 [0.0010, 0.0022] | +0.0039 | replication: passes |
| D2g9 | 9 calls of ~30 | +0.0027 [0.0017, 0.0038] | +0.0052 | log-dose law: holds (LU43) |
| D2r | D2, random weights | −0.0000 [−0.0001, 0.0000] | – | floor (random weights add ~0) |
| D2P | D2 padded to 137, real decoys | **−0.0045 [−0.0059, −0.0030]**, 4/30 | −0.0003 | dilution (≈ D2g2): no, far below |
| D2P0 | D2 padded to 137, noise decoys | −0.0039 [−0.0051, −0.0027], 3/30 | +0.0007 | foreign content (≈ D2): rejected |
| LS1 | one call, logits ×1.065 | +0.0003 [0.0002, 0.0005] | +0.0003 | ≥ half of D2: no |
| D2LS1 | D2, logits ×1.065 (vs D2) | +0.0003 [0.0001, 0.0006] | +0.0001 | same as LS1: generic |
| VR | one call, head variance matched | +0.0007 [0.0003, 0.0013], 26/30 | +0.0003 | ≥ half of D2: no (40%) |
| VRLS3 | VR + logits ×1.332 | +0.0009 [0.0005, 0.0013], 23/30 | +0.0004 | reported (46%) |

- *Paired contrasts.*
  - D2P0 − D2P: +0.0006 [−0.0004, 0.0017] unwhitened, +0.0010 [0.0001, 0.0018] whitened. Real decoys hurt slightly more than noise, but only on whitened tokens.
  - D2P − D2g2: −0.0053 [−0.0068, −0.0037]; whitened −0.0011 [−0.0020, −0.0002].
  - D2P0 − D2g2: −0.0046 [−0.0060, −0.0034]; whitened −0.0001 [−0.0011, 0.0007].
  - VRLS3 − VR: +0.0001 [−0.0005, 0.0006].
- *Final accuracy* (fused score; exploratory comparison with the fixed mapping).
  - Against one call: D2g9 +0.0027, D2 +0.0019, D4 +0.0019 [−0.0009, 0.0048].
  - Against D4: D2g9 +0.0008 [−0.0019, 0.0033]; D2 0.0000 [−0.0027, 0.0026].
  - D4 gets its accuracy by improving the classical decoder (+0.0048), grouping by improving UBM's tokens. Neither route is shown better.
  - We could not restate the effects in equivalent labelled trials: no training-size curve was run.
- *Diagnostics.*
  - *Entropy* (amendment 17). From five 55-channel calls (114 tokens) to one 273-channel call (550 tokens), the median head's attention entropy rises by 1.59 nats = 1.01 × ln(550/114). Attention spreads in proportion to the extra tokens; the registered reading is "diffuse".
  - *Effective rank* (amendment 18). Projected-token rank rises with smaller calls: 84.3 (one call), 84.6 (2), 85.8 (5), 86.9 (9). This orders the gains exactly as registered (Spearman 1.0), but the change is about 3%.
    - Random weights change rank by 0.1%.
    - The mean cosine between channel tokens did not fall (−0.0035 throughout), so that half of the registered rank prediction failed.
  - *Λ* (amendments 20–21). Mean log Λ rises with call length: 1.88, 2.09, 2.25 at 114, 278 and 550 tokens, a growth exponent ξ = 1.28 in log N (between the log N and (log N)² laws). The implied logit factor at 550 tokens is 1.176. The arm that would have tested it (LSX) was registered but not run.

**Results: ds000117** (five in-range calls minus one call; prereg_ds117_callrange).

| version | n | one call's gain | change, five calls vs one | whitened change | registered reading |
|---|---|---|---|---|---|
| raw MEG (306) | 16 | +0.0077 [0.0047, 0.0104] | **+0.0003 [−0.0006, 0.0013]**, 8/16 | +0.0005 [−0.0008, 0.0017] | primary: fails; forecast +0.0019: fails |
| Maxwell-filtered MEG (306) | 15 | +0.0021 [−0.0007, 0.0047] | −0.0002 [−0.0014, 0.0010], 7/15 | −0.0008 [−0.0025, 0.0009] | ratio reading: not readable (one-call interval includes 0) |
| EEG (70 → 2 × 35) | 16 | +0.0062 [0.0024, 0.0096] | +0.0008 [−0.0007, 0.0023], 10/16 | **+0.0023 [0.0008, 0.0038]**, 12/16 | within ±0.0015 (90%): not shown (90% [−0.0004, 0.0021]) |

- Classical score on raw MEG: 0.609 (gate > 0.52: passes). Ratio of gains, five calls over one: R = 1.04 [0.93, 1.22].
- *Maxwell filtering* lowers the classical score (0.569, n = 15) and UBM's one-call gain. The change from grouping on SSS minus that on raw is −0.0006 [−0.0018, 0.0007].
  - Amendment 2 reads the ratio comparison (bold: R_SSS ≥ 0.7 × R_raw) only where both one-call gains are above 0. SSS's is not, so it is not read.
- *EEG.* The registered (unwhitened) band of ±0.0015 is not met at the 90% level. The whitened gain rises, as on NOD-EEG; the EEG effect is again seen only on whitened tokens.

**Every registered reading** (interval, verdict). Unless stated, prereg_downmix_v1 on NOD-MEG with n = 30.

| amendment | reading | result | verdict |
|---|---|---|---|
| 1 | D2 above one call; bold G ≥ 0.010 | +0.0019 [0.0012, 0.0026]; G 0.0073 | yes; bold no |
| 2 | E2 lowers NOD-EEG's gain (95% interval below 0; n = 19; LU43) | 0.0000 [−0.0006, 0.0006] | no |
| 7 | E2 within ±0.0015 (LU43) | as above | yes |
| 6 | second seed within ±0.001 of D2; random weights also gain | −0.0003, 90% [−0.0006, −0.0001]; −0.0000 | yes; no |
| 7, 9 | knee at 64 (2 × 137 ≈ one call); token budget (2 × 137 ≈ D2) | +0.0008 [0.0003, 0.0014] | no; no |
| 9 | LS1 ≥ half of D2 | +0.0003 | no |
| 13 | log-dose law predicts D2g9 (+0.0026, band ±0.0006) | +0.0027 [0.0017, 0.0038] | yes |
| 14 | saturation at 64 (D2g9 ≈ D2); D2P ≈ D2g2 (dilution) | +0.0008 [0.0002, 0.0015]; D2P − D2g2 −0.0053 | no; no |
| 15 | VR ≥ half of D2 (variance collapse); LS3 ≥ half (entropy dilution) | +0.0007 (40%); LS3 not run | no; undecided |
| 16 | D2P0 ≈ D2 (foreign content); D2P0 ≈ D2P within ±0.001 (dilution) | −0.0057 vs D2; +0.0006, 90% [−0.0002, 0.0015] | no; narrowly not met |
| 16 | D2g273 +0.0066; REVE R5 − R1 +0.0019 | not run | – |
| 17 | entropy rise ≥ 0.5 × ln(550/114) ("diffuse") | 1.01 × ln ratio | diffuse |
| 18 | rank change orders gains; mean cosine falls | Spearman 1.0; cosine flat | yes; no |
| 19 | D2M ≈ D2 (context) or ≈ one call (registers/range) | not run (11/30 features) | – |
| 20–21 | LSX (logits × m* = 1.176) ≥ half of D2 | not run | – |
| ds117 primary | five calls − one call above 0 and ≥ 0.3 × one call (raw MEG) | +0.0003 [−0.0006, 0.0013] | no |
| ds117 amend. 3 | forecast +0.0019 inside the interval, interval above 0 | as above | no |
| external forecast | grouping raises the gain by ≥ 30% of the one-call gain (R − 1 ≥ 0.3); dataset conditions not met (see Method) | R − 1 = +0.04 [−0.07, 0.22] | no |
| ds117 EEG | 70 → 2 × 35 within ±0.0015 (90%) | 90% [−0.0004, 0.0021] | not shown |
| ds117 amend. 1–2 | SSS ratio R_SSS ≥ 0.7 × R_raw | SSS one-call gain not above 0 | not readable |
| ds117 gate | classical > 0.52 | 0.609 | passes |

**Reading.**
- *On NOD-MEG, smaller calls raise UBM's gain in a dose-dependent way that replicates across random groupings, and random weights show none of it.* Nothing in one long call reproduces it:
  - matching attention-output variance recovers about 40% on the registered metric and about 8% on whitened tokens;
  - a fixed sharpening recovers little and helps short calls as much as long ones.
- *Padding.* Padding short calls with channels that carry no information about the trial makes UBM's tokens worse than one 273-channel call on the registered metric. Real neighbouring channels at the same call length make them better.
  - On the registered metric, the padding loss is far larger than call length predicts.
  - On whitened tokens, noise padding costs about what call length predicts (D2P0 − D2g2 −0.0001 [−0.0011, 0.0007]). The unwhitened loss therefore looks like a change in token scale or covariance that per-run whitening undoes, more than a loss of information.
- *Transfer.* The dose law did not transfer to a second MEG system and task: five in-range calls left UBM's gain on ds000117's raw and Maxwell-filtered MEG unchanged. The null is not a small-sample artefact: the interval's upper limit (+0.0013) lies below both the forecast (+0.0019) and the primary's threshold (0.3 × one-call gain = +0.0023). Possible reasons:
  - ds117 is listed in UBM's pretraining pool. This cuts both ways: if UBM saw ds117, it saw it in subsets of at most 64 sensors, which would make ~61-channel calls *more* familiar and predict a larger grouping gain; but its one-call gain is already larger than NOD's (+0.0077 vs +0.0055), so there may be less left for grouping to add;
  - Elekta arrays mix magnetometers and gradiometers;
  - the faces task differs;
  - or the NOD effect is specific to that array and recording.
- *Mechanism.* Not settled. The arm that would separate attention context from per-call registers and range (D2M, a block-diagonal mask in one call) was stopped at 11 of 30 people.

**Limits.**
- One model size, projected tokens and a linear readout. Only random, spatially spread groupings.
- ds117 has 16 people and pretraining overlap. NOD's effects are a few thousandths of pairwise accuracy.
- The person bootstrap treats test people as independent, although their training pools overlap.
- At a fixed channel count, the number of calls and channels per call change together.
- ds000117 was grouped with one random seed (seed 11). On NOD, a second seed differed by only −0.0003, small next to the forecast gap.
- The diagnostics use two people.
- Self-recorded amendment timestamps.
- *Registered but not run* (the line was closed by the operator on 22 Dec): D2M (11/30 features, unscored), LS2–LS4 with nulls, LS3 (so amendment 15's entropy-dilution reading is undecided), LSX (model-derived temperature), D2g273 (one channel per call; forecast +0.0066), and REVE-base second-model arms (R1, R5).
- *Deviations.*
  - Maxwell filtering failed for ds117 sub-03 under the registered settings; it is left out of the SSS arms only (amendment 4, hashed before any ds117 score).
  - The ds117 extractor's memory use was reduced (serial MNE filtering, fresh processors per run) without changing outputs.
  - ds000117 breaks the external forecast's dataset conditions (listed in UBM's meg.yaml; EEG has 70 channels, not ≤ 64). It was chosen because no open out-of-corpus 306-channel image set was available without an account.

**Files.**
- `files/prereg/`: both pre-registrations with every hash record, and the provenance note on a file-name collision.
- `files/code/`:
  - features: `downmix_feat.py`, arms named as in the tables;
  - scorer: `downmix_score.py`;
  - summaries: `summarize_arms.py`, `grouping_paper_summary.py`, `summarize_ds117.py`;
  - figure: `grouping_figure.py`;
  - diagnostics: `attn_entropy.py`, `token_rank.py`, `attn_lambda.py`;
  - ds117 extraction and targets: `ds117_extract.py`, `ds117_dino.py`;
  - runners as `.txt`.
- `files/results/`: per-person scores for every arm (`downmix/`, `ds117/`), LU38's one-call scores (`megx_u/`, `megx_w/`), summaries and diagnostics.
- *Reproduce from stored scores* (numpy, matplotlib), with `R=files/results`:
  - `python -I files/code/summarize_arms.py $R out.json D2 D2s12 D2g2 D2g9 D2r D4 LS1 D2LS1 D2P D2P0 VR VRLS3`
  - `python -I files/code/grouping_paper_summary.py $R out.json`
  - `python -I files/code/summarize_ds117.py $R/ds117 ds117.json`
  - `python -I files/code/grouping_figure.py $R/grouping_paper_summary.json $R/ds117_summary.json fig.png`
- Feature and extraction scripts contain this machine's paths and need the raw data; they are given for transparency.
