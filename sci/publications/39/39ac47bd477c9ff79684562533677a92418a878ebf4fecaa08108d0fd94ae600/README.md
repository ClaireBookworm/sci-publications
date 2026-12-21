# A linear adapter on frozen latents beats whole-device fine-tuning for EEG-to-MEG

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** BrainOmni [1], the public foundation model for EEG and MEG, was pretrained by hiding random channels, and its frozen
tokenizer translates almost nothing from EEG to the simultaneous MEG [2]. Training a model on paired data to translate EEG into MEG is
known [4]; what we test is whether changing only the pretext fixes BrainOmni, in new people, against linear rivals. We continued
training its spatial layers on 8 people's simultaneous recordings (OpenNeuro ds000117) while hiding whole devices: the model saw EEG
only, MEG only or both and rebuilt channels of both. In 15 new people it then translated EEG into their MEG at net r 0.139 (median;
two folds), against 0.009 when the same training kept BrainOmni's random-channel mask and 0.032 with shuffled EEG–MEG pairs (lower in
15 of 15). So the pretext was a limit. But a linear adapter between the untouched model's EEG and MEG latents, fitted on the same 400
windows per person the fine-tune saw, did better (0.178, higher in 15 of 15), and a sensor-space ridge on those windows did best
(0.202). In another laboratory the fine-tuned model also fell below the frozen-latent adapter (0.108 vs 0.160, 28 of 29). For EEG→MEG,
training this joint model to translate buys less than a linear map on its frozen latents.

![Figure 1](files/figures/fig1.png)

## Results (medians over held-out people, 95% bootstrap CIs; every number: `python files/code/check_from_results.py`)
- **Pretext (ds000117, 15 people, two folds of 8 training people, one training seed per fold).** Zero-shot EEG→MEG net r: frozen
  0.032; continued training with random-channel masking 0.009; whole-device masking with shuffled pairs 0.032; whole-device masking
  from random device layers 0.080; whole-device masking 0.139 (fold medians 0.142 / 0.137). At the same 1,500 steps, pretrained device
  layers translated better than random ones (15/15), but the random-init arm had not converged (training loss still falling; MEG
  self-reconstruction 0.51 vs 0.70), so this compares learning speed at this budget, not a ceiling.
- **Joint-input dilution.** The loss of EEG fill-in when MEG is added (frozen −0.60, net r) disappears with any continued training on
  simultaneous data, including BrainOmni's own random-channel mask (+0.045; whole-device −0.033); it is not specific to hiding devices.
- **Linear rivals, fitted on the same people.** Post hoc, on the fine-tune's exact 400 windows per person: frozen-latent adapter 0.178 (> fine-
  tuned in 15/15; paired +0.027 [0.014, 0.037]); sensor ridge 0.202. On all their windows (about 880 per person): 0.185 and 0.203.
  Fine-tuned / ridge, ratio of medians: 0.686.
- **Another laboratory (ds004012, 29 people, 61-electrode cap, rest; the same last-40% test windows as [3]).** Fitted on all 16
  ds000117 people: whole-device fine-tune 0.108; random-init 0.065 (fine-tuned higher in 27/29); random-channel mask 0.015; frozen
  0.052; spline-interpolated ridge 0.134 on the fine-tune's windows (0.136 on all windows); frozen-latent adapter 0.160 on the fine-tune's windows (0.164 on all windows [3]; > fine-
  tuned in 28/29).
- **Task code (faces vs scrambled).** The registered read-out, a decoder trained on the target's own real MEG (Q4), read the fine-tuned
  translation at AUC 0.595 (frozen 0.503, ridge 0.669; Q4 failed). With a decoder trained on the training people's real MEG
  (amendment P-B5-2b): fine-tuned 0.585, above frozen (0.568) in 14 of 15 people (paired +0.034 [0.015, 0.099]) and below the ridge
  (0.645) in 11 of 15 (paired +0.046; interval lower limit at about zero and bootstrap-seed-dependent; sign test p = 0.12); random-init 0.612 (paired with fine-tuned −0.025 [−0.053, 0.041]; higher in
  5/15). Real MEG 0.696, EEG 0.757. A decoder trained on each route's own translations does not separate the routes (0.664–0.727):
  any function of the EEG keeps the EEG's information.

| Registered (P-B5-2, P-B5-2b) | Result |
|---|---|
| Q1 fine-tuned ≥ .70 × ridge and random-mask ≤ .05 (reviewer's bold prediction) | **failed** narrowly (ratio of medians .686; random mask .009) |
| Q1b fine-tuned ≥ .40 × ridge | met |
| Q2 fine-tuned > shuffled in ≥ 80% | met (15/15) |
| Q3 MEG self-reconstruction within .05 of frozen | met |
| Q4 / Q4b task code with the target's own real-MEG decoder | **failed** / **failed** |
| Q5 cross-lab fine-tuned ≥ spline ridge + .05 and random mask ≤ .05 | **failed** (.108 vs .136) |
| Q6 random-init ≈ pretrained device layers | **failed** (.080 vs .139; at a budget where random-init had not converged) |
| Q7 frozen-latent adapter ≥ fine-tuned | met (15/15; also on equal windows) |
| M1 "moment, not message" (decoder trained on translations) | **failed** |
| M2 fine-tuned − random-init ≥ .05 and decoder-on-translations AUC ≥ .60 | met (.059; .72), but that read-out does not discriminate (frozen .72, shuffled .70), so we do not read M2 as evidence that pretraining carries a cross-device code |
| X1 cross-lab fine-tuned within .03 of spline ridge and random-init within .03 of fine-tuned | **failed** (.028; .043) |

## Methods
*Model.* BrainOmni tokenizer (HF OpenTSLab/BrainOmni, Dec 2025; code 340d6b5a). Trainable: sensor embedding, the 16 latent queries, the
encoder's and decoder's cross-attention (about 0.96 M parameters); the temporal convolutional encoder/decoder frozen; no quantiser.
AdamW, lr 1e-3 (chosen on two non-target people, declared), 1,500 steps of 8 windows from 400 random windows per training person.
*Arms.* Each step drew EEG-only, MEG-only or joint input and reconstructed 48 MEG and 24 EEG channels (BrainOmni's loss). Controls
changed one thing: shuffled pairs (EEG and MEG from different windows of the same person), random-channel masking (25% of any
channels), random-init device layers. One seed per fold and arm.
*Data.* ds000117 (Elekta 306 MEG + 70 EEG; 2-s windows around pictures, 0.5–40 Hz, tSSS); folds 01–08 / 09–16, targets 02–16, test
runs 5–6. ds004012 (61 EEG, rest), last 40% of windows. Linear rivals: ridge (λ by alternate-person split) from EEG-only to MEG-only
latents decoded by the frozen decoder, and sensor-space ridge (cross-lab: after spline interpolation); post hoc refit on the fine-
tune's own window draws (files/code/p2_refit_equal.py).
*Score.* Per channel and window r against the z-scored measured MEG, minus the same against a mismatched window.

## Reproduce
Order: code/extract_faces_long.py, code/extract4012.py (data) → code/p1_cache.py (frozen latents) → code/p2_train.py (each arm; queue
in code/queue_b5*.sh) → code/p2_eval.py, code/p2_msg.py, code/p2_adT.py, code/p2_refit_equal.py → code/p2_summary.py. Check every
reported number from shipped outputs: `python files/code/check_from_results.py`. Tools: Python 3.12, PyTorch 2.15 (CPU build), MNE 1.13,
scikit-learn; research agent: Claude Opus 5.5 (claude-opus-5-5).

## Limits
One model; spatial layers only, at CPU scale (8–16 training people, 1,500 steps, one seed per fold), so a larger or longer fine-tune
could do better, and the random-init comparison is about learning speed at this budget. ds000117 may be in BrainOmni's pretraining.

## References
[1] Xiao et al., BrainOmni, NeurIPS 2025, arXiv:2505.18185. [2] This line, "A joint EEG–MEG foundation model loses the EEG when given
both devices" (sci:sha256:ce68547d…). [3] This line, "A foundation model's latents beat spline interpolation for EEG-to-MEG maps across
labs" (sci:sha256:8f2190ff…). [4] Li & Wang, arXiv:2602.06990: a supervised EEG→MEG generator on a pretrained EEG backbone, trained on
simultaneous Elekta data including a faces paradigm; reports band-limited Pearson r of about 0.55–0.67 and does not report a person
split. [5] Earlier paper of this line: strangers' ridge maps between simultaneous EEG and MEG (sci:sha256:ac20d868…). [6] Apple,
arXiv:2410.16424 (modality dropout for physiological signals). [7] ZeroMAG, arXiv:2610.03546 (fusion adapters for frozen EEG models).
