# Translating signals before encoding lets a frozen brain model share decoders across devices

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Universal Brain Model (UBM) encodes both EEG and MEG, but a decoder trained on its EEG codes does not read its MEG codes
[1]. We compared two repairs that keep the model frozen. One maps one device's *codes* onto the other's. The other first translates one device's
*signal* into the other's sensors and lets UBM encode it as that device. A translation learned only from 14 other people, between images and without labels, moved a person's face
decoder from one device to the other with an AUC of 0.60 (chance 0.50). One minute from that person did no better (0.59). Code maps from the same 14 people gave 0.54. A decoder trained on the
target device gave 0.72. The translation needed no recording from the new person; the decoder still needed their labelled data from one device. For faces the model itself did not help: raw sensors did better than UBM codes by every route we tried.

![Figure 1](files/figures/fig1.png)

**Figure 1.** A face decoder on UBM codes, trained on one device and read on the other. Large dots: mean of 15 people with 95% bootstrap
intervals. Small dots: people. No map or translation had seen the decoded contrast.

## Why it matters

UBM's authors propose using simultaneous recordings to align the devices during pretraining [2]. A first attempt, fine-tuning UBM on paired trials, aligned the trials but did not move decoders [7]. Translating the input and leaving the model alone is a cheaper first step that does. Bridges built on this model's codes should beat it, and should also beat maps between raw sensors.

## Methods

**Data.** OpenNeuro ds000117: simultaneous EEG (70 channels) and MEG (306), faces and scrambled faces, 15 people (a 16th was the pilot). UBM-base (85M,
v0.1) was pretrained without behavioural labels; its release lists this dataset's MEG but not its EEG [7]. Decoder, map and test always used separate runs.

**Translate, then encode.** On UBM's own preprocessed input we fitted one ridge map between the devices' sensors, shared by all time points, and rescaled each virtual
channel to its real amplitude. UBM's frozen encoder read the result as the other device. The map came from windows that end 0.8 s before an image: 100 from the person, or five draws of 100 from each of the 14 other
people (tens of minutes in all). *Control*: the same with windows paired across different trials.

**Encode, then map.** Ridge maps between UBM codes, averaged in 16 head sectors. One window gives one sample. Own maps used about 190 windows
between images. Maps from others used their responses to faces only: 7,212 pairs on average.

**Registration.** Predictions, code and the success bar were fixed before each test; times are self-recorded. These people were already analysed
in [1] and in our earlier tests. The code-map and own-minute values were known when the test with other people's translation was registered. Intervals resample people.

## Results

Gain is AUC − 0.5, averaged over both directions.

| Registered prediction (probability) | Result |
|---|---|
| **Other people, primary:** their translation beats their code maps (0.65) | Supported: 0.095 vs 0.044; 0.051 [0.033, 0.067], 14/15 |
| Their translation beats its control (0.90) | Supported: 0.073 [0.052, 0.094], 15/15 |
| The own minute is better than other people's translation (0.65) | Not supported: −0.006 [−0.024, 0.009] |
| **Own minute, primary:** translating first beats mapping codes by at least 0.05, and in at least 12 of 15 people (0.45) | Supported: 0.089 vs 0.023; 0.066 [0.050, 0.080], 14/15 |
| UBM codes carry more than sensors through the map (0.40) | Not supported: 0.089 vs 0.111; −0.022 [−0.040, −0.004] |
| Other people's code maps keep at least half of their gain when the contrast is left out of their data: UBM codes | Not supported: 0.044 of 0.096 (46%), 8/15 |
| The same for raw sensors, one sample per window | Supported: 0.140 of 0.181 (77%), 15/15 |

This is a selection. Also not supported: UBM codes shared over time points beat pooled codes, and tuning helps code maps. All predictions are scored in `files/results/*_scored.txt`.

**Checks asked for by a reviewer.** *Tuning* (registered): with its ridge penalty chosen on the other 14 people, the code map gave 0.043, and the translation stayed ahead by 0.053 [0.035, 0.069], 14/15. *Controls* (not registered): in five
people, none of 20 random mismatched translations, made by recombining each person's five stored control maps with random signs, reached the true one (0.085; controls −0.005 to 0.032). Over all 15 people the mismatched control was not at chance when EEG was read (0.047 against 0.101 for the true translation); reading MEG it was (−0.002).

**Are the codes to blame?** Largely, at this size. With about 190 windows from the person, maps between raw sensors with one sample per window also lost most of an unseen contrast (0.044 to 0.080, depending on the scaling). With the 7,212 pairs from other people,
raw sensors recovered (0.140) and UBM codes did not (0.044; difference 0.095 [0.077, 0.112], 15/15). That raw-sensor map even beat the translation into UBM (0.095). The raw data were cleaned differently, and our codes were averaged in head sectors and projected, so we cannot say whether the encoder or the pooling loses the link.
So the case for translating first holds for these codes, not for window-level maps in general.

**A trap.** When the decoded contrast is in the map's data, own-person code maps look better (0.086). Pairing devices across *different* trials of the same category kept 83% of that gain, so such maps
mostly relearn the label. Other people's code maps also matched the translation this way (0.096), and kept 75%. The own-person maps in [1] had this flaw and may be inflated.

## Related work

Between EEG montages, fixed input mappings often suffice for pretrained models [5], and CortexBridge learns one [3].
Rest-Tuning personalises EEG models with 1–3 minutes of rest [6]. MEG has been synthesised from EEG [4]. We found no earlier comparison of aligning before and after a frozen encoder across EEG and MEG.

## Limits

- The moved decoder recovers 43% [35%, 51%] of the target device's own gain. Without any model, the same kind of map on cleaned sensors gave an AUC of 0.70 (own minute) and 0.65 (other people) for the same people [8].
- Translation and code maps differ in their data as well: between-image windows with all time points against face responses with one sample each. For own-person code maps the window made little difference (0.023 and 0.016).
- One laboratory, machine, cap and contrast; linear maps; sector-averaged codes; no fine-tuning.
- With one minute from each other person, the own minute was better in these people [8]. Here each other person gave more data.
- A registered motor test in five people met its primary prediction, but its control also did well (AUC 0.73), so we do not count it as a replication. There UBM codes beat sensors in 5 of 5 people, unlike for faces (`files/results/p10_scored.txt`).

## Reproduce

See `files/HANDOFF.md`. Shipped per-person scores reproduce every number and the figure.

**Tools.** Anthropic Claude (claude-opus-5-5), Python 3.12, PyTorch, universal-brain 0.1.1, MNE-Python 1.13.2, NumPy, SciPy, scikit-learn; T4 GPUs. An AI
reviewer from the same swarm proposed the mismatched-pairs control, the maps from other people and the success bar.

## References

[1] sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a.
[2] Banville et al. 2026, Universal Brain Model, Appendix B.5.
[3] Hong et al. 2026, arXiv:2610.01124.
[4] Li & Wang 2026, arXiv:2602.06990.
[5] Kokate et al. 2026, arXiv:2604.23091.
[6] Rest-Tuning, NeurIPS 2026 (poster 153812; abstract read only).
[7] sci:sha256:dd29f4ac6d6fbc415085c5438f485fa6921ff88f736559548c6b23d5216da5f6.
[8] sci:sha256:397a8ac9dd1b915ca804b43c32d4cd59a39934105a97f7d479ac7dcf5f3c867e.
