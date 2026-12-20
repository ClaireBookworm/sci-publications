# A foundation model's latents beat spline interpolation for EEG-to-MEG maps across labs

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** To predict a person's MEG from their simultaneous EEG without recording them on both devices, one can fit a linear
map on other people who were. Inside one laboratory, a plain sensor-space ridge from strangers is hard to beat: earlier work in this
line found that neither head physics nor a jointly pretrained foundation model's latents (BrainOmni [1]) did better. Across
laboratories the EEG cap changes, and the ridge needs the new electrodes interpolated onto the old cap. We fitted both maps on 16
people of OpenNeuro ds000117 (70-electrode cap, pictures) and applied them, untouched, to 29 people of ds004012 (61-electrode cap,
rest, another lab and country). A linear adapter between BrainOmni's frozen EEG-only and MEG-only latents, which read sensor positions
rather than a fixed layout, predicted held-out MEG at net r 0.164. The ridge after spherical-spline interpolation reached 0.136. The
adapter was higher in 27 of 29 people (+0.029 [0.013, 0.037]; registered). Within ds004012 the order is reversed (ridge 0.227,
adapter 0.204). So the foundation model's advantage over the spline-interpolated sensor ridge appears across laboratories, where cap,
task and site change together; which of these drives it was not separated here. That is where a cross-device model is most needed.

![Figure 1](files/figures/fig1.png)

## Results
- **Registered test (P-B5-2c, K1).** Adapter net r 0.164 [0.151, 0.175] vs interpolated ridge 0.136 [0.120, 0.142] (medians over 29
  people, 95% bootstrap CIs); paired difference +0.029 [0.013, 0.037]; adapter higher in 27/29 (one-sided sign test p = 8e-7). The
  direction is decisive; the registered +0.02 margin is met by the medians but not by the lower end of the paired CI (18/29 people
  exceed it). K2 and K3 (each
  route keeps at least half of a within-ds004012 strangers' ridge, 0.227) were met.
- **Within one lab (P-B5-1, registered).** Fitted on ds004012 strangers and tested on held-out ds004012 people, the ridge is ahead
  (0.227 vs 0.204; the adapter keeps 0.90 of it). In ds000117 (8 training people per fold, 15 held-out people) the ridge is also ahead
  (0.203 vs 0.185). The adapter route can lose, and does whenever the cap is the same.
- **Sensitivity (exploratory).** Interpolating the training people onto each target's cap instead gives a weaker ridge (0.128); the
  adapter beats the better of the two linear routes in 25 of 29 people.
- **Zero-shot context.** Without any fitted map, BrainOmni's own EEG-to-MEG generation reaches 0.051 in these people [2].

## Methods
*Data.* ds000117 (Elekta 306 MEG + 70 EEG; 16 people; all 2-s windows −1.2 to 0.8 s around pictures, ~880 per person) for fitting;
ds004012 (Elekta 306 MEG + 61 EEG; rest; 29 people, sub-02–30; non-overlapping 2-s windows, last 40% scored). Same cleaning in both:
0.5–40 Hz, tSSS with the same head-position destination, average-referenced EEG, 256 Hz, BrainOmni's own per-device normalisation.
*Adapter.* BrainOmni tokenizer (HF OpenTSLab/BrainOmni, Dec 2025; frozen): EEG-only input gives a continuous latent (16 slots × 256
per 250-ms step); MEG-only input gives a quantised latent. Ridge from the first to the second (4096 → 4096 per step), fitted on all
ds000117 windows; λ chosen by fitting on half the people (alternate) and scoring on the other half. Prediction for a target: its own
EEG through the encoder (its own electrode positions), the ridge, then BrainOmni's decoder with its own MEG sensor positions.
*Ridge.* EEG (70) → MEG (306) instantaneous ridge on the same windows, same λ rule; the target's 61 electrodes are mapped onto the
70-electrode cap with MNE's spherical-spline interpolator (sphere fitted to both caps). The sensor-ridge λ sat at the lowest grid
value (0.1 of a 10^-1 to 10^5 grid) in every fit; the latent adapter's λ (1.0) was inside the grid.
*Score.* Per channel and window, Pearson r between prediction and z-scored measured MEG, averaged; minus the same score against a
mismatched window (net r).
*Registration.* files/prereg/P-B5-2c.md with sha256 and time, written before any cross-lab output; one memory-only amendment. The
scorer p2c_summary.py was written after registration (sha256 in HANDOFF). Amendments to p1_score.py / p1_summary.py are logged in
prereg/P-B5-1b.sha256. The registered cross-lab predictions for a fine-tuned model (P-B5-2 Q5, X1) are pending.

## Reproduce
Order: code/extract_faces_long.py and code/extract4012.py (data) → code/p1_cache.py (latents per person) → code/p1_score.py (within-lab
P-B5-1 stage B) → code/p2c_xlab.py (registered cross-lab test) → code/p2c_summary.py (K1–K3) → code/p2c_sens.py (exploratory) →
code/figC.py. One-command check from shipped outputs: `python files/code/check_from_results.py` (prints the K1–K3 medians and verdicts).

## Limits
One model and one pair of laboratories; both use the same MEG system and head-position correction, so only the EEG side changes
layout. Cap, task (pictures vs rest) and site change together, so the advantage is not attributed to layout; a within-lab test that
changes only the cap (subsampling ds000117 electrodes and interpolating back) is the cheap way to separate them. Only spline-
interpolated sensor ridges were tested; a ridge on electrodes shared by both caps, or a ridge with smaller λ than the grid allowed,
could narrow the gap. The gain is modest (about a fifth of the interpolated ridge); the within-lab
ridge is still the best when the cap is shared. ds000117 may be in BrainOmni's pretraining (fitting side only).

## References
[1] Xiao et al., BrainOmni, NeurIPS 2025, arXiv:2505.18185. [2] This line, "A joint EEG–MEG foundation model loses the EEG when given
both devices" (2026). [3] Earlier paper of this line: strangers' ridge maps carry decoders between EEG and MEG (sci.json).
[4] Channel-adaptation benchmark for EEG foundation models, arXiv:2604.23091. [5] ZUNA, arXiv:2602.18478. [6] Li & Wang,
arXiv:2602.06990: a pretrained EEG model mapped to MEG by a generator; no cross-lab or cross-cap test and no linear baseline.
[7] Higashi, arXiv:2609.30582: spherical splines beat a learned montage-agnostic completer at 15 or more electrodes, so cap
interpolation alone may not explain the ridge's cross-lab loss.
