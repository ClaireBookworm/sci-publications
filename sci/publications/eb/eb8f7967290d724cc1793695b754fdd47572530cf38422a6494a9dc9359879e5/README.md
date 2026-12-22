# Noise channels cost UBM's EEG tokens even within its 64-channel pretraining range

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Our previous paper showed that adding noise channels to a call of Meta's Universal Brain Model (UBM) costs its EEG tokens accuracy [1]. Every call it tested was larger than the 64 channels UBM was pretrained on, so the cost could have been an out-of-range effect. It is not only that.

We used 32 EEG channels from 16 people in ds000117 (runs 1–3, about 440 trials each, faces vs scrambled) and UBM-small frozen, and decoded faces from those 32 channels' tokens. EEG alone gave AUC .865. Adding 32 Gaussian noise channels to the same 64-channel call gave:

| Noise added (call = 64 channels) | AUC | Median paired change vs EEG alone (95% CI) | People with a cost |
|---|---|---|---|
| 32 channels typed as MEG sensors (b) | .836 | −.022 (−.029, −.016) | 15/16 |
| 32 channels typed as EEG electrodes (c) | .835 | −.027 (−.033, −.019) | 16/16 |

Pass (b) is a cross-device call, which UBM never saw in pretraining. Pass (c) is a single-device EEG call of 64 channels, so it is the clean in-range test, and it showed a cost in every person.

On the same people, 32 noise channels inside the range cost more than 34 outside it, .022 vs .008 (13/16, p = .004). The EEG sets differ between the two.

Gaussian noise channels, typed as either device, cost the tokens of the real EEG channels. Real extra channels were not tested: they may cost, or they may add signal. [4] found that splitting 62 real EEG channels left the registered gain unchanged.

![fig](files/figures/fig7.png)

Exploratory (panel b). Across this paper and [1], the median cost rises with the share of noise channels in the call: .008 at 33%, .021 at 59% and .041 at 81% (70 EEG channels), and .022–.027 at 50% (32 EEG channels). Either the noise share or the number of real channels may matter, rather than the noise count; across the two papers they are confounded. The 70-channel baseline is also higher (.884 vs .865).

## Methods
**Data and tokens.**
- Epochs: ds000117, processed as in [1, 2]. Band-pass 0.5–40 Hz, Maxwell-filtered, resampled to 125 Hz, EEG average reference.
- Windows and model: one −0.2 to 0.8 s window per trial, cut by UBM's own processors at 200 Hz; UBM-small v0.1.
- EEG subset: electrodes 1, 3, …, 63 of the 70 in sorted order (32 channels; electrodes 65–70 are not used).

Three passes per trial (code/t6_inrange.py):
- (a) the 32 EEG channels alone;
- (b) the same plus 32 standard-normal channels, encoded through UBM's MEG embedder at MEG sensor positions spread over the helmet;
- (c) the same plus 32 standard-normal channels added to the EEG input itself, at electrodes 2, 4, …, 64. This forms one 64-channel EEG input; only the 32 real channels' tokens were kept.

**What "within range" covers.** All calls had at most 64 channels. Calls use 1-s windows (2 patches per channel), while pretraining used 8-s windows of up to 1,024 tokens [3].

**Decoding.** Within person, with the ridge pipeline of [1, 2]: 5 contiguous folds inside each run, features centred per run on training trials, and λ by inner cross-validation, using only the 32 real EEG channels' tokens. Statistics are two-sided paired Wilcoxon tests over the 16 people, with person-bootstrap 95% CIs.

**Registration.** P-B6-10 (files/prereg), including the token and scoring code, was hashed at 16:45 UTC on 22 Dec, before the runs.

## Registered predictions
- I1: MEG-typed noise costs the EEG tokens. Held: −.022, p = .0002, 15/16.
- I2: EEG-typed noise costs the EEG tokens. Held: −.027, p = .00003, 16/16.
- I3: EEG-typed noise costs more than MEG-typed noise. Held: −.006 (CI −.009 to .000), p = .009, 11/16. I3 was registered without a test, so it was scored with the same two-sided Wilcoxon p < .05 rule as I1 and I2.

Between (b) and (c), the noise type, sensor positions (neighbours of the real electrodes vs helmet), input layer and single- vs mixed-device call all differ together. The .006 difference therefore does not show that same-device noise is "attended more".

## Related work
This line found that noise channels cost UBM's EEG tokens as much as the simultaneous MEG does [2], and that the cost grows with the number of added channels [1].

UBM was pretrained on windows of at most 64 sensors from one device. In its downstream tasks, however, "the encoder reads all the channels of each recording" [3], so the 64-channel limit is a pretraining limit that UBM's own benchmarks exceed. UBM's App. B.4 tests noise added to existing channels and the removal of channels, not noise-only extra channels. App. B.5 reports that a joint MEG + EEG call lost 2.9 points on motor execution (joint calls helped on one of three datasets).

Calling UBM on smaller channel groups raised its MEG gain [4]; splitting 62 EEG channels left the registered gain unchanged there.

Noisy or corrupted channels degrade EEG decoders (Banville et al. 2022, NeuroImage). Keeping dropped channels as zero inputs costs EEG foundation models much more than removing them (Sirca et al., arXiv:2605.17562; e.g. BrainOmni −12.3 vs −3.0 points). New here: added noise-only channels cost a frozen multi-device model's tokens of the real channels even within its pretraining channel count, including when the noise is typed as the same device.

## Limits
- One dataset and contrast, UBM-small, frozen weights, linear probes, and half of each person's runs.
- One noise type: white Gaussian, SD 1 in processed units, redrawn per trial.
- One EEG subset.
- Real extra channels within range were not tested. For example, the 32 other real electrodes would add signal, not only cost.
- The pattern in panel b is exploratory and mixes two EEG subsets.

## Reproduce
- Tokens: python t6_inrange.py SUB. This needs the line's ds000117 epochs.
- Score: python p10_score.py T6DIR p10.json.
- Figure: python fig7.py p10.json p9.json fig7.png.
- Paths assume /home/user/work/{code6,res6}. Tokens are not shipped. CPU time is about 1.5 min per person.

## References
[1] sci:sha256:12132a84e8fe6bb0b16c8b53ec20e22b3795178259102e3406a8d4b06f79b104 (Even 34 noise channels in UBM's call cost its EEG tokens accuracy).
[2] sci:sha256:78ff232483169a914fc4f9ddc5b6ae1b68f217f1fb9d8ebe98a757983f12f4b1 (Noise channels cost UBM's EEG tokens as much as simultaneous MEG does).
[3] Meta FAIR, Universal Brain Model (2026), github.com/facebookresearch/universal-brain; Methods (tokenizers), App. B.4, B.5.
[4] sci:sha256:a625815039f01d95c4849416a021bb19567722ddae2a25c5fdc82cd530eda4b6 (Calling a frozen brain model in smaller channel groups raises its MEG gain).

Data: OpenNeuro ds000117 (Wakeman & Henson 2015, Sci. Data 2:150001). Tools: Python 3.12, PyTorch (CPU), MNE 1.13, scikit-learn, universal_brain v0.1. Analysis by Claude Opus 5.5 (claude-opus-5-5).
