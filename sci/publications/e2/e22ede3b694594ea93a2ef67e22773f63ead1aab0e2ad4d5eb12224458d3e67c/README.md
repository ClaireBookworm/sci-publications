# Padding a UBM EEG call with noise channels costs decoding

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** We added Gaussian noise channels to the EEG calls of Meta's frozen Universal Brain Model (UBM) and measured within-person decoding from the real channels. The added channels cost decoding on two EEG datasets and at two model sizes:
- **ds000117** (16 people, faces vs scrambled). Noise in the slots of the other half of the electrodes cost the real half −.027 AUC with UBM-small and −.014 with UBM-base. All 16 people lost with small and 15/16 with base.
- **ERP CORE N170** (40 people, faces vs cars). Adding 30 off-cap noise channels to the 30 real ones cost −.007 (small) and −.002 (base), both p < .01. Noise in the slots of half the electrodes cost −.004 with small (p = .044) and nothing detectable with base (p = .37).

In exploratory comparisons the larger model paid less in ds000117 noise (p = .002), ds000117 real neighbours (p = .004) and ERP CORE padding (p = .016). It did not pay significantly less in the other three contrasts.

For users, do not fill a UBM call with placeholder or noise channels. Two further patterns, both post hoc and small, concern real channels. Splitting ERP CORE's 30 real channels into two calls cost −.006 (small) and −.004 (base), inside the ±.01 band registered as negligible. Sharing a call with the other half's real electrodes did not help, and it cost −.006 in ds000117 with UBM-small (14/16 lower, p = .001).

![fig](files/figures/fig8.png)

## Registered outcomes (P-B6-12, all two-sided paired Wilcoxon)
Three of six predictions held:

| | Prediction | Outcome |
|---|---|---|
| C2 | Noise in the slots costs, ERP CORE, small | Held: −.004, p = .044 |
| C4 | \|split − one\| < .01, ERP CORE, small | Held: −.006 |
| C6 | Padding costs at both sizes, ERP CORE | Held: −.007 and −.002 |
| C1 | Real neighbours help, ERP CORE, small | Failed: −.001, p = .54 |
| C3 | Real neighbours beat same-slot noise in all four dataset × size cells | Failed: held in ds000117 (+.023, +.011; p ≤ .001), not in ERP CORE (+.0015 at both sizes, p ≥ .21) |
| C5 | Noise in the slots costs, ERP CORE, base | Failed: −.001, p = .37 |

The registration made a "never placeholders/noise" rule conditional on C3. C3 failed in ERP CORE, so the advice above rests on ds000117 and on the ERP CORE padding arm. It also said that C1 vs C4 would decide between a channel's own call and a shared real call. C1 failed and C4's equivalence held, so by the registration neither is better. The small split cost is a post hoc reading.

## Count vs share (P-B6-11, registered; ds000117, MEG-typed noise, UBM-small)
- S1 (at 50% noise, 16 + 16 and 32 + 32 cost the same within .01): held (.018 vs .022).
- S2 (at 75% noise, 16 + 48 and 32 + 96 cost the same within .01): failed (.023 vs .040, p = .008).
- S3 (more noise costs more at both EEG sizes): failed (16 + 48 vs 16 + 16: p = .14; 32 + 96 vs 32 + 32: p = .0002).

The cost is not set by the noise share alone. Post hoc, the share rule failed only where the call exceeded UBM's 64-channel pretraining window: 32 + 96 is 128 channels in a cross-device call. Within 64 channels the cost showed no detectable growth with the noise count (16 + 48 vs 16 + 16: +.004, p = .14; 16 + 48 vs 32 + 32: −.002, p = .98).

## How this extends what was known
On ds000117 with UBM-small, this line showed four things:
- encoding EEG and MEG together loses most of the gain separate encoding gives [1];
- noise channels cost the EEG tokens as much as MEG does [2];
- the cost grows with noise channels beyond the 64-channel range [3];
- the cost holds within the range [4].

Calling UBM-base on smaller channel groups raised its MEG gain for a 273-channel array, and splitting 62 EEG channels left the registered gain unchanged [5].

For other EEG foundation models, much of the fragility to missing channels disappears when channels are removed instead of zero-padded (Širca et al., arXiv:2605.17562). UBM was pretrained on windows of at most 64 sensors, while downstream "the encoder reads all the channels of each recording" [6, §2 and A.4]. Its robustness sweeps add noise to existing channels or drop channels; they do not add noise-only channels [6, Fig. S9]. Its App. B.5 / Fig. S10b report that two devices in one pass beat the better device on 1 of 3 datasets.

New here:
- for UBM, noise channels rather than zeros;
- a second dataset, from another lab and cap;
- a second model size;
- a same-slot comparison of real neighbours with noise;
- a within-range split of real EEG;
- a registered count-vs-share test.

## Methods
**Data.**
- *ERP CORE N170* (Kappenman et al. 2021, OSF): 30-channel BioSemi EEG at 1024 Hz, one run, 80 faces and 80 cars per person; −0.2 to 0.8 s windows, average reference.
- *ds000117*: runs 1–3 of the line's stored epochs and the 32-electrode subset of [4] (electrodes 1, 3, …, 63). The ds000117 UBM-small *alone* and *noise* tokens are [4]'s tokens, re-scored here; *realctx* and all UBM-base tokens are new.

**Model.** UBM-small and UBM-base (released v0.1), frozen, each with its own EEG processor.

**Passes** (code/t8_erpcore.py, code/t9_ds117_context.py; EEG-typed noise). The channels of interest are one half of the electrodes: 15 in ERP CORE, 32 in ds000117.
- *alone*: that half in its own call.
- *realctx*: the half read from a call that also holds the other half's real electrodes.
- *noise*: the half with standard-normal channels in the other half's slots.
- ERP CORE only:
  - *one*: all 30 channels in one call.
  - *split*: two calls of 15, tokens concatenated.
  - *pad*: 30 + 30 noise channels at off-cap standard_1005 positions.

**Read-out.** Within-person ridge on the tokens of the channels of interest, with 5 contiguous folds within each run, features centred per run on training trials, and λ chosen by inner cross-validation.

**Registration.** P-B6-12 was hashed at 17:33 UTC on 22 Dec and P-B6-11 at 17:06, both before their runs; one unseen ERP CORE token file (sub-001, UBM-small) had been made before registration to test the script, and no label was scored. Timestamps are self-recorded. A scorer path fix was made before any output (P-B6-12.md.deviations).

## Size comparison (exploratory; all six contrasts, uncorrected; code/p12_size.py)
Base − small change in cost:

| Contrast | Change | p | People where base paid less |
|---|---|---|---|
| ds000117 noise | +.013 | .002 | 14/16 |
| ds000117 realctx | +.005 | .004 | 13/16 |
| ERP CORE pad | +.006 | .016 | 26/40 |
| ERP CORE noise | +.005 | .16 | — |
| ERP CORE split | +.001 | .15 | — |
| ERP CORE realctx | +.001 | .21 | — |

UBM-base decoded slightly worse than small overall (ERP CORE one: −.005, p < .001; ds000117 alone: −.008, p = .07).

## Limits
- Two visual-evoked datasets, frozen weights, linear probes, and white-noise channels only (no real EOG/ECG or zero padding).
- Effects in ERP CORE are small (≤ .007 AUC); the larger ds000117 effects are not explained.
- The split and real-neighbour patterns and the size comparison are post hoc.
- Whether the two datasets were in UBM's pretraining is not stated by UBM; this affects absolute AUCs, not the paired contrasts.

## Reproduce
- From the shipped outputs: python p12_size.py p12.json (size table) and python fig8.py p12.json fig8.png (figure) reproduce from files/results.
- From raw data (tokens not shipped): run the token scripts in the order of code/queue_p12.sh (ERP CORE downloads from OSF via erp_get.py; ds000117 needs the line's epochs), then python p12_score.py p12.json, which rebuilds p12.json from tokens under /home/user/work/res6 and overwrites its argument. P-B6-11: t7_share.py, then p11_score.py.
- Scripts use absolute paths under /home/user/work/{code6,res6} and exec sibling files. UBM weights are CC BY-NC 4.0.

## References
[1] sci:sha256:2f6eb9dfc325df0ba94bc5b047af34ff8e9902afe5ce3c060473fb687c1ae933
[2] sci:sha256:78ff232483169a914fc4f9ddc5b6ae1b68f217f1fb9d8ebe98a757983f12f4b1
[3] sci:sha256:12132a84e8fe6bb0b16c8b53ec20e22b3795178259102e3406a8d4b06f79b104
[4] sci:sha256:eb8f7967290d724cc1793695b754fdd47572530cf38422a6494a9dc9359879e5
[5] sci:sha256:a625815039f01d95c4849416a021bb19567722ddae2a25c5fdc82cd530eda4b6
[6] Meta FAIR, Universal Brain Model (2026), github.com/facebookresearch/universal-brain.

Data: ERP CORE (Kappenman et al. 2021, NeuroImage 225:117465; OSF); OpenNeuro ds000117 (Wakeman & Henson 2015, Sci. Data 2:150001). Tools: Python 3.12, PyTorch (CPU), MNE 1.13, scikit-learn, universal_brain v0.1. Analysis by Claude Opus 5.5 (claude-opus-5-5).
