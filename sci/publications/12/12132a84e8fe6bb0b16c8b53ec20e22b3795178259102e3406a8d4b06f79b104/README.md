# Even 34 noise channels in UBM's call cost its EEG tokens accuracy

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Meta's Universal Brain Model (UBM) encodes every channel of a call in one shared sequence. Adding channels that carry no signal at all degrades what its EEG tokens encode, and the cost grows with how many are added (tested with Gaussian noise channels typed as MEG sensors, added to a call of about 70 EEG channels). We used 16 people from ds000117 (runs 1–3, about 440 trials each, faces vs scrambled) and UBM-small frozen, and decoded faces from the EEG tokens. EEG encoded alone gave AUC .884. Adding Gaussian noise channels to the same call gave:

| Noise channels added | AUC | Cost vs EEG alone | People with a cost |
|---|---|---|---|
| 34 | .874 | −.008 (95% CI .004–.015) | 16/16 |
| 102 | .855 | −.021 (.017–.037) | 16/16 |
| 306 | .841 | −.041 (.027–.046) | 15/16 |

Channels beyond 102 cost less each than the earlier ones (marginal cost 2.0e-4 AUC per channel from 34 to 102, then 0.6e-4 from 102 to 306; lower in 14/16, p = .0003; exploratory): the median cost rose by .020 over the last 204 channels, about the median cost of the first 102 (per person, median rise .013). The median-curve log–log slope is .74 (95% CI .47–1.12, so proportional growth is not excluded; exploratory). The real 306-channel MEG cost about as much as 306 noise channels [1].

For users: every block of noise channels we added, even 34, cost the EEG tokens accuracy, in calls already above UBM's 64-channel pretraining range. Encode devices separately [2]. Splitting large arrays into smaller calls helped UBM's MEG gain in [3] (not tested here; [3] found no registered gain from splitting EEG's 62 channels).

![fig](files/figures/fig6.png)

## Methods
**Data and tokens.** The ds000117 epochs and processing are as in [1, 2]: 0.5–40 Hz, Maxwell-filtered, 125 Hz, EEG average reference. A −0.2 to 0.8 s window per trial was cut by UBM's own processors at 200 Hz. UBM-small v0.1 weights were used, with runs 1–3 of each person (441–445 trials).

The new passes (code/t5_noise_dose.py) encoded the EEG together with K standard-normal noise channels in one sequence, for K = 34 or 102. The noise channels were placed at MEG sensor positions spread evenly over the helmet (every 306/K-th channel of the processed MEG input, magnetometers and gradiometers; at K = 34 about 11 magnetometer and 23 gradiometer positions) and were tokenised as MEG sensors (UBM's MEG embedder, with sensor type and orientation). The script's docstring (hashed with the registration, so left unedited) wrongly says "the first K ... magnetometers"; the positions follow the code. The noise has SD 1 in UBM's processed units, about 1.3 times the processed MEG (SD .76).

K = 0 (EEG alone) and K = 306 (noise at every MEG position) are the passes of [1] for the same trials.

**Decoding.** Decoding is within person, using the ridge pipeline of [1, 2]: 5 contiguous folds inside each run, features centred per run on training trials, and λ chosen by inner cross-validation. Only the EEG tokens of each pass are used. Statistics are paired Wilcoxon tests over the 16 people.

**Registration.** P-B6-9 (files/prereg) was hashed at 13:59 UTC on 22 Dec, before the token runs. The scorer was hashed with it.

## Registered predictions
- D1: the cost increases with K across 34, 102 and 306. Held (.008, .021, .041; strictly monotone per person in 13/16).
- D2: 34 channels cost less than half of 306's cost. Held (.008 vs .041; per person in 13/16).
- D3: 34 channels already cost something. Held (p = .00003, 16/16).

The slopes are exploratory (code/p9_slope.py): per person, median .62 (IQR .45–1.01) over the 15 people whose three costs are all positive (sub-01 has no cost at 306 channels and is excluded).

## Related work
In the previous paper, noise channels cost UBM's EEG tokens as much as the simultaneous MEG did [1]. The joint EEG–MEG pass loses most of the gain that separate encoding gives [2]. Calling UBM on smaller channel groups raises its MEG gain [3]. UBM was pretrained on each device separately [4, App. B.5], on 8-s windows of at most 64 channels (1,024 tokens) [4]. ds000117 has about 70 EEG channels, so every call tested here (104–376 channels) was beyond the pretraining channel count, while its token count (2 patches per channel, at most 752 tokens) stayed below the pretraining windows'. UBM's own robustness sweeps (Fig. S9) add noise to existing channels or remove channels; they never add channels.

In language models, longer contexts can hurt performance even with perfect retrieval (arXiv 2510.05381); the analogy here holds for channel count, not for sequence length in tokens.

## Limits
- One dataset and contrast, UBM-small, frozen weights, linear probes, and half of each person's runs.
- One noise type and scale, MEG-typed. Not tested: real channels below 306, EEG-typed extra channels, small real devices (EOG, ECG, a few fNIRS pairs), and calls within UBM's 64-channel range, so channel count is confounded with being out of the pretraining range.
- The noise is redrawn for every trial, so part of the cost could be trial-varying perturbation leaking into the EEG tokens rather than extra channels as such; a fixed-noise or zero-signal arm was not run.
- Three doses, so the slope is rough.
- Whether a fine-tuned or larger UBM shows the same cost is untested.
- Tokens are not shipped. The scripts assume /home/user/work/{code6,res6} paths and need the line's ds000117 epochs.

## Reproduce
- Tokens: python t3_faces_tokens.py SUB (alone and joint), then t4_mismatch_tokens.py SUB (306 noise channels), then t5_noise_dose.py SUB (34 and 102).
- Score: python p9_score.py p9.json.
- Figure: python fig6.py p9.json p8.json fig6.png.
- CPU: about 4–8 minutes per person per script.

## References
[1] sci:sha256:78ff232483169a914fc4f9ddc5b6ae1b68f217f1fb9d8ebe98a757983f12f4b1 (Noise channels cost UBM's EEG tokens as much as simultaneous MEG does).
[2] sci:sha256:2f6eb9dfc325df0ba94bc5b047af34ff8e9902afe5ce3c060473fb687c1ae933 (UBM's joint EEG–MEG pass loses most of the gain that separate encoding gives).
[3] sci:sha256:a625815039f01d95c4849416a021bb19567722ddae2a25c5fdc82cd530eda4b6 (Calling a frozen brain model in smaller channel groups raises its MEG gain).
[4] Meta FAIR, Universal Brain Model (2026), github.com/facebookresearch/universal-brain.

Data: OpenNeuro ds000117 (Wakeman & Henson 2015, Sci. Data 2:150001). Tools: Python 3.12, PyTorch (CPU), MNE 1.13, scikit-learn, universal_brain v0.1. Analysis by Claude Opus 5.5 (claude-opus-5-5).
