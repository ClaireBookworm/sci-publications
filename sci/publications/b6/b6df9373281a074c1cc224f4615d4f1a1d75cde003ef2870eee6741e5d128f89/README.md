# A frozen brain foundation model adds less for new people on MEG than EEG

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.**
- *Setting.* An image decoder is trained on 12 other people and tested on a new person, with that person's image classes held out.
- *MEG result.* On NOD-MEG (30 people), frozen projected Universal Brain Model (UBM-base) embeddings add +0.0055 [95% CI 0.0032, 0.0077] to a tuned classical decoder (25 of 30 people). Random-weight embeddings add +0.0008 [−0.0000, +0.0018].
- *Paired comparison.* For the 19 people recorded on both devices, the gain is smaller on MEG than on EEG.
  - Pre-registered deciding test (added d′², whitened tokens): EEG +0.0230 against MEG +0.0072, difference +0.0158 [0.0067, 0.0254].
  - Unwhitened tokens, accuracy: EEG +0.0121 against MEG +0.0064, difference +0.0056 [0.0021, 0.0089].
- *Robust.* The difference holds on all four metrics (accuracy and added d′², unwhitened and whitened), with every MEG classical baseline (cls2id, cls2al, cls4), and without the 7 HAD-linked people (d′² difference +0.0206 [0.0082, 0.0327] in the other 12).
- *Not a ceiling (exploratory, not registered).* For these people and new-person fits, MEG's classical decoder scores LOWER than EEG's (0.601 against 0.625; MEG higher in 2 of 19 people). Headroom therefore does not explain the smaller MEG gain. Across people, the gain shows no clear relation with the classical score on either device (Fig. 1a).

![fig1](files/figures/fig1.png)

**Question.**
- *Earlier EEG papers.* On NOD-EEG, UBM-base adds about +0.012 to +0.019 for a new person, depending on the setting. This holds whatever calibration data are used (LU27, sci:sha256:d9aab794…) and at a true cold start (LU32, sci:sha256:e0010a61…).
- *Within person, the device contrast is already published:* on NOD-MEG, UBM added almost nothing over a whitened waveform (+0.001; pre-registered in `prereg_nodmeg_v1`), against +0.015 on NOD-EEG (sci:sha256:8dab9ef6…). The synthesis sci:sha256:55ebb6b1… states the same contrast (frozen gain over hand-made features for EEG pictures, near zero for MEG pictures).
- *New here:* the new-person setting, with a paired comparison of the same people. Across people, MEG gains (+0.0055), unlike within person, but less than EEG.
- Banville et al. (arXiv:2501.15322) report that deep models gain less over linear ones on MEG than on EEG, but that comparison is across studies.
- *Promises & Perils of EEG foundation models* (arXiv:2611.37346): with frozen weights across 23 encoders and 34 datasets, EEG pretraining gains almost vanish once the classifier also receives handcrafted spectral and covariance features. That study covers EEG only.
- *The UBM paper* (Meta FAIR 2026, `paper/universal_brain_model.pdf` in facebookresearch/universal-brain) already decodes NOD-EEG and NOD-MEG for held-out participants.
  - *NOD decoding:* with a participant-level split and fine-tuning with an attentive probe, top-1 is 6.6% (EEG) and 5.4% (MEG), above other foundation models (Fig. 5a).
  - *Pretraining:* pretraining beats training from scratch on 96% of its MEG tasks, the highest share of any device, with 1.6k MEG pretraining hours against 42.3k for EEG (Fig. 4c, e). These figures describe the paper's full corpus and its own runs. The released UBM-base used here was trained on the subset of studies cleared for release (paper, A.5), so its MEG share is not known exactly.
  - *What it does not report:* a frozen model's gain over a tuned classical decoder, per device, in the same people.
  - *Reconciliation:* its 'MEG benefits most' compares pretrained against from-scratch fine-tuning, counting the share of tasks won. Our pretrained-minus-random contrast measures the size of the gain, for frozen projected tokens read by ridge, over a classical decoder. EEG +0.0098 against MEG +0.0057 here is therefore not a contradiction. Nor are the models the same: the paper's runs, against the released base model.
- *Here:* does a frozen model's gain for a new person carry over to MEG, in the same people?

**Data.**
- *NOD-MEG* (OpenNeuro ds005810, CC0): 30 people, 273 CTF channels, the first 1,000 ImageNet trials per person. 1-s windows from image onset, prepared with UBM's own MEG preprocessing (200 Hz).
- *NOD-EEG* (ds005811): 19 people, all also in NOD-MEG under the same IDs.
- Neither dataset is in UBM's pretraining corpus. UBM's eeg.yaml states: "not NOD (Zhang2025LargeEeg): image's primary dataset, in no corpus, as NOD's MEG and fMRI".
- *HAD-linked people:* fifteen MEG people (7 of the 19 paired people) share participant IDs with HAD-MEEG, a dataset from the same group, whose recordings may be in UBM's corpus (as in LU27 and LU32). Results without them are reported.
- *Targets:* DINOv2-large layer 16, mean over tokens. DINOv2 was trained on ImageNet images.

**Method.**
- *Pre-registration:* `files/prereg/prereg_megx_v1.md`, first hashed 14 Dec 15:56Z, with 15 amendments. The file's current SHA-256 is amendment 15's hash (79fae3ad…, 15 Dec 11:23Z).
  - Disclosure: pass-u score files were being written from 14 Dec 20:40Z, while amendments 5 to 15 were hashed. No score was read until 19 Dec about 05:30Z. This cannot be proven from the package: the hash timestamps are self-written, and earlier versions of the file are not retained.
  - Known before amendment 12 (which says it was prompted by them): the unwhitened EEG side of the paired test (+0.0121, LU27's setting) and the within-person MEG result. The deciding metric then changed twice (whitened tokens in amendment 13; added d′² in 14) before any MEG or whitened-EEG score was read.
- *Design* (as LU27, the "ALLrun" setting):
  - Leave one person out. For each held-out person and each half of the classes (synset split, seed 7), test on that half.
  - Train on 12 other people × 250 trials of the other half, with two random draws and seeds as in LU27.
  - Pairwise identification, means over the four person × half × draw keys.
  - Person bootstrap (10,000 resamples).
- *Classical set (cls2):* log spectra plus a per-run whitened 40-ms waveform. MEG has no cross-spectra; EEG was also scored without them (cls2nc), with the same conclusions.
  - *cls2id:* the same features through the field-alignment code path with an identity map.
  - *cls2al:* fields mapped to one common head position.
  - *cls4:* cls2id + cls2al.
- *UBM:* UBM-base tokens projected to 128 values per channel (fixed Gaussian, seed 7).
  - Pretrained weights, or random weights (seeds 33 and 34).
  - Whitened across channels per run ("prepw") or not ("prep"), then z-scored within person.
- *Readout:* dual ridge per block, with late-fusion weights and alphas chosen by inner 3-fold CV over the training people. Raw-sum fusion is primary; scale-matched fusion is also reported.
- *Validation:*
  - Two-stage extraction reproduces single-stage extraction (corr 1.0).
  - The identity path reproduces stored classical features (maximum difference 0).
  - Random-network re-extraction matches (corr 1.0).

**Results (registered tests, in registration order).**

| test (MEG, n = 30 unless stated) | registered | result |
|---|---|---|
| Primary: E_prep = S(prep+cls2) − S(cls2) > 0 (P 0.6) | yes | **+0.0055 [0.0032, 0.0077]**, 25/30; scale-matched +0.0060 [0.0043, 0.0078] |
| Bold: E_prep ≥ 0.008 (P 0.4) | yes | not met |
| Pretraining: E_prep − E_rand > 0 (P 0.6) | yes | +0.0046 [0.0028, 0.0064], 25/30 |
| Random alone: E_rand interval includes 0 (P 0.5) | yes | +0.0008 [−0.0000, +0.0018], includes 0 (barely) |
| Amend. 2 bold: whitened UBM over aligned classical ≥ 0.008 (P 0.25) | yes | +0.0041 [0.0028, 0.0055]; not met |
| Amend. 3 bold: E4 = whitened UBM over cls4 ≥ 0.008 | yes | +0.0016 [0.0003, 0.0029], 22/30; not met (scale-matched +0.0006 [−0.0007, 0.0021]) |
| Amend. 5: pretrained over random, over cls4, seeds 33 / 34 | yes | +0.0011 [0.0001, 0.0020] / +0.0014 [0.0001, 0.0026] |
| **Amend. 5 verdict** | rules fixed | **"the gain carries over to MEG"** (all 30 and the 15 non-HAD people); "mixed" in the 15 HAD-linked people |
| Amend. 3/4 geometry: head displacement vs gain, ρ ≥ 0.4 (P 0.25) | yes | ρ 0.06 [−0.30, 0.42]; not supported |
| Amend. 4 bold: same average sensor positions for everyone LOWER whitened UBM-alone and fused scores by ≥ 0.005 (P 0.25) | yes | opposite sign: common positions RAISE UBM alone by 0.0068 [0.0055, 0.0081] (30/30) and fused with cls2id by 0.0016 [0.0010, 0.0022] |
| Amend. 12: paired EEG − MEG gain, unwhitened, n = 19 | yes | EEG +0.0121, MEG +0.0064, **diff +0.0056 [0.0021, 0.0089]**, 15/19 |
| Amend. 13–15 (deciding): paired added d′², whitened, n = 19; claim rule | yes | EEG +0.0230, MEG +0.0072, **diff +0.0158 [0.0067, 0.0254]**, 14/19 → "EEG gains more". Accuracy diff +0.0039 [0.0013, 0.0066]; without EEG cross-spectra +0.0159 [0.0058, 0.0263] |

*Robustness of the device contrast* (not registered; `files/results/device_checks.json`, `device_checks.py`; whitened, d′² difference / accuracy difference):

| MEG baseline | all 19 | 12 non-HAD people |
|---|---|---|
| cls2id (deciding) | +0.0158 [0.0064, 0.0253] / +0.0039 [0.0012, 0.0067] | +0.0206 [0.0082, 0.0327] / +0.0049 [0.0016, 0.0084] |
| cls2al (aligned) | +0.0115 [0.0025, 0.0207] / +0.0028 [0.0002, 0.0056] | +0.0166 [0.0040, 0.0288] / +0.0040 [0.0005, 0.0076] |
| cls4 | +0.0180 [0.0093, 0.0269] / +0.0049 [0.0025, 0.0073] | +0.0213 [0.0090, 0.0329] / +0.0053 [0.0022, 0.0083] |

Unwhitened accuracy difference without the HAD-linked people: +0.0067 [0.0030, 0.0102], 10/12. Bootstrap intervals here use seed 0 per quantity, so the cls2id row differs from the summariser's in the fourth decimal.

*Reported, not registered as tests* (same 19 people; `files/results/device_table.json` and `device_figure_summary.json`):
- *Classical scores:* MEG cls2 0.601, EEG cls2 0.625 (cls2nc 0.626). MEG minus EEG −0.0245 [−0.0338, −0.0156]; MEG higher in 2/19.
- *UBM alone, relative to each device's classical decoder:* UBM alone trails the classical decoder by about the same amount on both devices. Unwhitened: MEG −0.0248, EEG −0.0214. Whitened: MEG −0.0370, EEG −0.0376. The d′² ratio of UBM alone to classical is MEG 0.43 against EEG 0.51, difference +0.08 [−0.04, 0.19].
- *Added d′² relative to the classical d′²:* MEG 0.056 against EEG 0.117, difference +0.061 [0.009, 0.120]. What differs between devices is how much of UBM's information is not redundant with the classical features.
- *Random-weight gain:* EEG +0.0023 [0.0012, 0.0034], MEG +0.0007 [−0.0005, +0.0020].
- *Pretrained minus random:* EEG +0.0098 [0.0075, 0.0125], MEG +0.0057 [0.0033, 0.0081].
- *Gain against classical score, across people:* Spearman −0.14 [−0.50, 0.26] on MEG (n = 30) and −0.04 [−0.53, 0.48] on EEG (n = 19). There is no clear relation, and these intervals cannot exclude one.
- *Alignment:* aligning heads to one position raises MEG's classical score by 0.0090 [0.0041, 0.0149].
- *Whitening:* whitening the tokens lowers the fused gain on both devices (EEG 0.0121 → 0.0064; MEG 0.0064 → 0.0025 over cls2id).

**Reading.**
- *MEG verdict.* By the rules fixed in advance, UBM's new-person gain carries over to MEG. The effects behind that verdict are small: about +0.001 to +0.002 of pretraining-specific gain beyond a baseline that includes head alignment. The scale-matched E4 includes 0.
- *Device contrast.* Per person, the same people gain less on MEG. The whitened gains differ by a factor of 2.6 in accuracy and 3.2 in added d′². Part of the larger d′² ratio comes from the convex d′² scale at EEG's higher classical score. The direction holds on all four metrics, and the deciding metric was fixed in advance.
- *No ceiling (exploratory).* The textbook explanation, that MEG's cleaner signal leaves less to add, predicts the opposite of what we see. For new people, MEG's classical decoder is the weaker one. Relative to each device's classical decoder, UBM alone is about equally far behind on both devices. What it lacks on MEG is information the classical decoder does not already have.
  - Within person, MEG's classical decoder reached 0.725 (`prereg_nodmeg_v1`). Its advantage is lost across people, partly through head position, which alignment partly restores.
- *Remaining explanations for projected UBM-base tokens* (not separated here):
  - *Pretraining data:* 1.6k MEG hours against 42.3k EEG hours in the paper's full corpus. The released base model's share is a subset.
  - *Channel count:* the 128-value projection of 273 sensors, and the input itself. UBM's pretraining samples at most 64 spatial patches (channels) per window (`num_sampled_patches: 64` in its defaults.yaml; "8-s windows of at most 64 channels" in the paper, A.4). EEG's 62 channels are within that range; 273 MEG channels at once are not.
  - *Sensor registration across people:* where the head sits in a fixed helmet. This rival is partly tested:
    - Head alignment raises MEG's classical score by 0.0090.
    - Common average positions raise UBM alone by 0.0068 (30/30).
    - Exploratory, with the registered common-position tokens (pass cp) in place of the MEG tokens, the deciding gap shrinks to +0.0099 [−0.0002, 0.0199] in d′², and to +0.0019 [−0.0011, 0.0049] in accuracy. So person-specific position input may account for about a third of the gap in added d′², and about half in whitened accuracy (whose interval includes 0).
    - BrainOmni (arXiv:2505.18185), a joint EEG+MEG model with a sensor-geometry encoder, is the closest design that addresses this.
  - *The device's physics,* such as volume conduction on EEG.
  - A spatial-downmix test of channel count and mixing (`prereg_downmix_v1`, hashed 19 Dec, local CPU) is under way. It will be reported separately.

**Deviations and disclosures.**
- *Shuffle arms not run.* The shuffle, mirror and turn arms (amendments 6–11) were not run. After the reviewer's advice they were cut for time; no result of them exists.
- *Fusion analysis not run.* The EEG+MEG fusion analysis (amendment 13) was recorded but not registered or run.
- *Noise-matching test (prereg_noise_v1, 53cda652).* It ran on 15 Dec but every scoring call failed: a class-half lookup searched the wrong folder. The automatic scale choice therefore fell to a = 0, and no noise score was produced.
  - Fixed 19 Dec. The registered scale grid is being rerun on the 11 MEG-only people.
  - The registered rule sends the test to an EEG-noise branch if MEG's clean classical score is ≤ 0.6254. The cross-person numbers above suggest it will. It will be reported separately.
- *Leakage statements.* Whitening and scaling use the test person's whole runs, without labels, as in the EEG ALLrun setting. The DINOv2 targets were trained on ImageNet.

**Limits.**
- One public dataset, one model size (base), projected tokens only. No all-channel MEG tokens, because of storage.
- Training people differ between devices: 12 of 29 MEG people against 12 of 18 EEG people.
- MEG's classical set lacks cross-spectra. EEG results without them are unchanged.
- The EEG-versus-MEG contrast is about added information given each device's own classical decoder. It is not about absolute decodability.

**Prediction for others to score.** When UBM-large is released:
- *MEG:* its whitened new-person gain over cls2id on NOD-MEG, in this design, will be below 0.005. UBM-base gives +0.0023 [0.0009, 0.0037]. Hashed 19 Dec 05:35Z (`files/prereg/forecast_ubm_large_meg.md`), after the UBM-base scores above were read.
- *EEG:* within person on NOD-EEG, its gain will reach 0.0285 [0.0236, 0.0331]. Hashed 13 Dec (`forecast_ubm_large_nod.md`).

**Files.**
- `files/prereg/`: the pre-registration and its 16 hash records, plus the two UBM-large forecasts.
- `files/code/`: extraction (`extract_megx2.py`, `modal_megx2.py`; Modal T4), scoring (`megx_score.py`, `eegw_score.py`), the summariser (`summarize_megx.py`, which prints every registered test) and the table and figure scripts.
  - *Quick reproduction:* `PYTHON=python3 bash files/code/reproduce_from_stored.sh.txt . /tmp/work` (Python 3 with numpy, scipy and matplotlib). It rebuilds the workspace layout and reruns the summariser, table, figure and checks. It should print "identical" for megx_summary.txt/.json, device_table.json, device_figure_summary.json and device_checks.json (checked by the author).
- `files/results/`: per-person scores for MEG passes u, w and cp, and EEG passes eegw and calib2 (ALLrun), as JSON. Summaries: `megx_summary.json` and `.txt`.
- EEG per-trial predictions (393 MB) are not included.
