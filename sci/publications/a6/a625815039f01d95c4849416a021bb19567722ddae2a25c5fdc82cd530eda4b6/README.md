# Calling a frozen brain model in smaller channel groups raises its MEG gain

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.**
- *Setting.* Frozen Universal Brain Model (UBM-base) tokens are added to a tuned classical decoder for new people on NOD-MEG: 30 people, 273 CTF channels, held-out people and image halves, DINOv2-L targets.
- *Main result.* If the 273 channels are passed to UBM in five fixed random groups of about 55, one encoder call per group, its added score rises by +0.0019 [95% CI 0.0012, 0.0026] (26/30 people). That is about a third more than with one 273-channel call (+0.0055 → +0.0073).
- *Dose.* The change grows steadily as calls shrink:
  - 2 calls of 137 channels: +0.0008 [0.0003, 0.0014];
  - 5 calls of 55: +0.0019;
  - 9 calls of about 30: +0.0027 [0.0017, 0.0038].
  - The 30-channel value was predicted before it was read, by a log-dose law fitted to the first two points.
- *Controls.*
  - A second random grouping replicates the effect: +0.0016 [0.0010, 0.0022].
  - With random weights, grouping changes nothing: −0.0000 [−0.0001, +0.0000].
  - Splitting EEG's 62 channels into two calls leaves the registered (unwhitened) gain unchanged: 0.0000 [−0.0006, 0.0006]. With whitened tokens, though, it raises EEG's gain by +0.0018 [0.0007, 0.0028] (15/19), at least as much as (about twice) what MEG gains from halving its call (D2g2 whitened +0.0008 [0.0002, 0.0015]).
- *Practical rule.* For UBM-base on NOD-MEG, calling the encoder on groups of channels and joining the tokens is a cheap improvement (+0.0019 in fused accuracy on a score of 0.605). Other models and arrays are untested.

![fig1](files/figures/fig1.png)

**Question.**
- LU38 (sci:sha256:b6df9373…) found that UBM-base adds less for new people on MEG than on EEG. It called UBM once on all 273 MEG channels.
- UBM's pretraining sampled at most 64 channels per window (`num_sampled_patches: 64` in its defaults.yaml; "8-s windows of at most 64 channels" in its paper, A.4). Does the size of each call matter, and how?
- *Source practice.* UBM's paper says that downstream "the encoder reads all the channels of each recording" (section 2); that is the one-call practice tested here.
- *Closest test in the source.* UBM's own channel sweep (App. B.4, Fig. S9) drops channels (2 to all) rather than grouping them.
- *Prior work on channel layouts.* Other work adapts layouts in model design: LUNA, BrainOmni, region-grouped attention in CSBrain (arXiv:2506.23075), and channel-adaptation benchmarks (arXiv:2604.23091). SingLEM (arXiv:2509.17920) uses single-channel models.
- *Attention scaling.* The logit-scaling doses tested here come from length-extrapolation work on attention (Chiang & Cholak 2022; Jin et al. 2023, arXiv:2306.08645; arXiv:2505.17083).
- *Gap.* We found no test of how a frozen model's gain depends on channels per call.

**Data.**
- NOD-MEG (OpenNeuro ds005810, CC0): 30 people, 1,000 ImageNet trials each, 1-s windows, UBM's own preprocessing.
- NOD-EEG (ds005811): 19 of the same people, 62 channels.
- Neither dataset is in UBM's corpus (eeg.yaml: "not NOD … in no corpus, as NOD's MEG and fMRI").

**Method.**
- *Pre-registration:* `files/prereg/prereg_downmix_v1.md`, first hashed 19 Dec 05:38Z, with 14 amendments. Every arm was hashed before its first score; times are in the `.sha256` files.
  - D2 (amend. 1); EEG split E2 (2); seeds and random weights (6); group-size sweep (7); token budget and logit scaling (9); positive control (10); field interpolation D4 (12); log-dose law (13).
- *Disclosures.*
  - The 64-channel and token-budget readings were registered first and failed.
  - The log-dose law is a one-constant fit through the origin at one call, using D2 and D2g2 after they were read. It then predicted D2g9. Its acceptance band (±0.0006) is close to the D2g9 − D2 step (+0.0008), so the confirmation is real but only weakly discriminating.
  - The amendment timestamps are self-recorded.
  - Registered but not run, or pending:
    - D1 (blurred downmix; dropped unrun in amendment 7);
    - REVE second-model arms (cancelled before start, amendment 12);
    - D2s13 and D3 (spatially contiguous groups; made conditional on an ambiguous sweep in amendment 9);
    - D2g273, LS2–LS4 with their nulls, and the padding arm D2P (running; reported separately).
  - Amendments 4–5 were added after D2 was read; they only check the scorer.
- *Design (as LU38).*
  - Leave one person out; train on 12 other people × 250 trials of the other image half; two draws; both halves.
  - Dual-ridge late fusion with the tuned classical set (spectra + per-run whitened waveform); pairwise identification; person bootstrap (10,000).
  - Gain G = S(UBM + classical) − S(classical) with unwhitened projected tokens (the registered metric); whitened tokens are reported.
- *Arms.* Every arm changes only how UBM is called, on the same input; the classical features are unchanged (except D0 and D4).
  - Groups are fixed random partitions of the sorted channel names, the same for everyone.
  - Each group gets its own forward pass with its own sensor positions.
  - Tokens are put back in channel order, then projected and whitened exactly as in LU38.
- *Checks.*
  - With one group, the code reproduces LU38's stored features (person 30, corr ≥ 0.9999996).
  - The scorer reproduces LU38's scores exactly (S1: 30/30 people, maximum difference 0).
  - UBM's tokens are channel-major: zeroing one channel changes its own token row 10 times more than the median row.

**Results** (unwhitened, change against one 273-channel call unless stated; n = 30).

| arm | channels per call | change in UBM's gain | registered reading |
|---|---|---|---|
| D2: 5 random groups (seed 11) | 55 | **+0.0019 [0.0012, 0.0026]**, 26/30 | above 0: yes. Bold (G ≥ 0.010): no |
| D2s12: 5 groups (seed 12) | 55 | +0.0016 [0.0010, 0.0022], 24/30 | positive control: D2s12 − D2 −0.0003, 90% [−0.0006, −0.0001], inside ±0.001, **passes** |
| D2g2: 2 groups | 137 | +0.0008 [0.0003, 0.0014], 21/30 | knee at 64 (≈ one call): no; token budget (≈ D2): no |
| D2g9: 9 groups | 30 | +0.0027 [0.0017, 0.0038], 27/30 | log-dose law (+0.0026, band [0.0020, 0.0032]): **holds**; saturation at 64 (≈ D2): no (D2g9 − D2 +0.0008 [0.0002, 0.0015]) |
| D2r: D2's groups, random weights | 55 | −0.0000 [−0.0001, +0.0000] | "architectural" (random weights also gain): no. Floor: random weights add only +0.0008 [−0.0000, 0.0018] in one call |
| E2: EEG, 2 groups | 31 of 62 | 0.0000 [−0.0006, 0.0006], 19 people; whitened +0.0018 [0.0007, 0.0028] | "lowers": no; within ±0.0015: yes (unwhitened) |
| D0: 62 real sensors, one call | 62 | −0.0011 [−0.0024, +0.0003] | channel count alone helps: no |
| D4: 64 virtual sensors, one call | 64 | −0.0029 [−0.0045, −0.0013] (UBM over D4's own classical) | grouping beats interpolation (UBM gain): yes, D2 − D4 +0.0048 [0.0032, 0.0063] |
| LS1: one call, attention logits ×1.065 | 273 | +0.0003 [0.0002, 0.0005] | at least half of D2's gain: no |
| D2LS1: D2 with ×1.065 (null) | 55 | +0.0003 [0.0001, 0.0006] over D2 | the same as LS1: generic sharpening |

- *Also reported.*
  - UBM alone rises with smaller calls: +0.0006 (137), +0.0034 (55), +0.0046 (30).
  - With whitened tokens the gain changes are larger: +0.0008, +0.0036, +0.0052.
- *Final accuracy (fused score against one call).*
  - D2: +0.0019 [0.0012, 0.0026].
  - D4: +0.0019 [−0.0009, 0.0048].
  - D0: +0.0011 [−0.0010, 0.0033].
  - D4's interpolation raises the classical decoder itself (+0.0048 [0.0018, 0.0080]). Grouping and interpolation reach a similar point estimate of final accuracy by different routes, but their difference, 0.0000 [−0.0027, 0.0026], is unresolved; equivalence is not shown.

**Effect on LU38's device gap** (exploratory; the 19 people with both devices; EEG minus MEG gain):
- *Whitened d′², matched calling.* With both devices split (MEG five groups, EEG two), LU38's deciding gap falls from +0.0158 [0.0064, 0.0253] to +0.0100 [−0.0016, 0.0213], about 37%.
- *Whitened d′², registered pairing.* Amendment 6's deciding pair is D2 against unsplit EEG, because E2 did not raise the registered unwhitened gain. On that pairing the gap is +0.0041 [−0.0068, 0.0147].
  - Amendment 6's two-seed rule (gap < 0.008 for both groupings) passes: 0.0041 (seed 11) and 0.0044 (seed 12).
- *Unwhitened accuracy (registered metric; registered pairing, split MEG vs whole EEG).* The gap falls from +0.0056 [0.0021, 0.0090] to +0.0035 [−0.0001, 0.0069].
  - Amendment 3's sentence: channel count per call explains at most 44% of this gap (90% upper bound 0.0025 / 0.0056).
- *Reading.* LU38's numbers stand for one 273-channel call. Part of its device contrast reflects how UBM was called.

**Reading.**
- *What the controls show.*
  - The effect does not depend on the particular random grouping.
  - Random weights show no change, but they add almost nothing to begin with, so this control is weak.
  - On the registered unwhitened metric the effect does not appear on EEG. With whitened tokens, splitting EEG helps at least as much as (about twice) splitting MEG at the same ratio. The EEG result therefore does not separate an out-of-range effect from a generic smaller-calls effect.
- It is not a knee at 64 channels. The gain keeps rising from 55 to 30 channels per call, close to a log law: change ≈ 0.00118 × ln(273 / channels per call).
- What the model gains from smaller calls is not yet known. The leading candidates are:
  - attention spread over too many tokens (dilution);
  - mixing of many channels into each token.
- A small temperature change (×1.065) helps short and long calls alike, so at that dose it is generic sharpening.
- Registered tests that separate dilution from mixing are running and will be reported separately:
  - calls padded with uninformative channels;
  - larger logit-scaling doses with nulls;
  - one channel per call;
  - a second MEG system (ds000117, Elekta 306, raw and Maxwell-filtered).

**Limits.**
- One CTF dataset and one model size; projected tokens and a linear readout. Only random, spatially spread groupings were tested.
- The person bootstrap treats test people as independent, although their training pools overlap.
- At a fixed 273 channels, the number of calls and channels per call change together.
- The device-gap comparison is exploratory.
- Absolute effects are small, but they are a third of UBM's MEG gain over a tuned classical decoder.

**Files.**
- `files/prereg/`: the pre-registration and its 15 hash records.
- `files/code/`: features (`downmix_feat.py`; arms named as in the table), scorer (`downmix_score.py`), summaries (`summarize_arms.py`, `summarize_d0.py`, `summarize_eeg_arms.py`, `summarize_downmix.py`), the figure (`callrange_figure.py`), the device-gap analysis (`correction_analysis.py`), EEG features (`eegnoise_feat.py`, `eegnoise_score.py`), and runners as `.txt`. The code also contains arms not yet scored.
- `files/results/`: per-person scores for every arm (`downmix/`, `e2/`), LU38's per-person scores (`megx_u`, `megx_w`, `eegw`), the scorer check (`s1/`), and summaries.
- *Reproduce from stored scores* (numpy, scipy, matplotlib), with `R=files/results`:
  - `python -I files/code/summarize_arms.py $R out.json D2 D2g2 D2g9 D2s12 D2r D4 LS1 D2LS1`
  - `python -I files/code/callrange_figure.py $R fig.png fig.json`
  - `python -I files/code/correction_analysis.py $R gap.json gap.png`
  - `python -I files/code/summarize_eeg_arms.py $R e2.json`
  - The feature and scoring scripts (`downmix_feat.py`, `downmix_score.py`) and runners contain this machine's paths (`/home/user/work`); they need the raw NOD data and are given for transparency.
