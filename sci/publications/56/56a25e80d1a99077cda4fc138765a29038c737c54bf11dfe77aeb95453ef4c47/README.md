# Head physics cannot replace paired data for ongoing EEG–MEG activity

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Multi-device brain models link EEG and MEG with paired data from people recorded on both devices. We asked whether a head
model can stand in for those people. The forward model passed a positive control: on MNE's sample subject (validated head), dipoles
fitted to MEG predicted the auditory EEG topography at r = 0.96 and 0.95.
- **Ongoing activity** (same person, exploratory): physics predicted EEG from MEG at 0–62% of what a map measured from paired data
  reached, depending on band and source prior. After the dataset's heart and eye projectors this was 37–49% in every band from 1 to 30 Hz (95% intervals
  over test blocks 30–53%; 13–24% of the explained variance, r²). No source prior, skull conductivity or data split we tried raised
  it above about half.
- **Evoked decoders on the same head** (exploratory) did better for some arms: for auditory vs visual, min-norm kept 66% of the measured
  map's gain (one to four sources: 33–69%). For left vs right visual, two-source physics beat the measured map (AUC 0.81 vs 0.67), while
  min-norm was below chance (0.38).
- **Faces vs scrambled faces** (16 people in ds000117; three registered tests): a physics bridge from MEG to EEG kept 37% of the measured
  map's decoding gain (min-norm; we had predicted ≥ 85%). Two-source fits kept 14–25%. The settings tuned in [1], applied to our heads and decoder, kept none.

![Figure 1](files/figures/fig1.png)

**Figure 1.** **A.** MNE sample, official head model: EEG topography predicted from MEG dipoles at the response peak. "Fit" is the share
of the whitened MEG field explained. **B.** Same person, ongoing activity after the dataset's heart and eye projectors: held-out prediction
of EEG from MEG by a measured map (blue) and by physics (orange, independent sources); percentages give the share.
**C.** ds000117, faces vs scrambled: the MEG contrast is turned into an EEG decoder, which is scored on held-out runs. Dots are people;
bars are 95% bootstrap intervals over people.

## Why it matters

Devices are being merged in brain foundation models (UBM; BrainOmni; PhyMind, which builds a lead field into an EEG model), and a
roadmap for MEG foundation models calls EEG↔MEG transfer an untested hypothesis (arXiv 2609.04461). MEG is nearly
blind to some source orientations and depths that EEG sees (Ahlfors et al. 2010; Goldenholz et al. 2009), and simultaneous EEG and MEG hold
partly unique visual information (Henson et al. 2009; Cichy & Pantazis 2017). This paper measures how much that limit costs a bridge. For ongoing
activity, physics without paired data recovered about 40–50% of the measured link (intervals up to 53%).

## Methods

**Data.**
- MNE sample: one person; official BEM, coregistration and forward model.
- OpenNeuro ds000117: 16 people; 70-channel EEG and 306-channel MEG recorded together. MEG was Maxwell-filtered to a fixed head position;
  there was no eye correction. Individual three-layer head models are from our earlier work: FreeSurfer cortex, home-made skulls, and fiducial
  plus head-shape coregistration (built for [2]; full description in `files/code/anat.py`).

**Bridges.** Every arm builds the same EEG decoder (inverse EEG noise covariance times a predicted EEG class-difference pattern). Only the
source of that pattern changes:
- *measured map*: ridge regression from MEG to EEG on paired pre-stimulus samples, with no labels;
- *min-norm*: L_E L_M′(L_M L_M′ + λI)⁻¹ in whitened MEG space, with λ fixed;
- *2 sources*: two cortical sources per bin, fitted to the MEG contrast;
- *tuned settings of [1]*: its depth weighting, fixed orientation and re-weighting by MEG covariance, applied to our individual heads and
  EEG decoder (not [1]'s template head or EEG ridge);
- nulls: EEG leads shuffled across sources, and another person's head.
Splits leave out one run. Ongoing prediction is scored on alternate 10-s blocks. Every λ, including the measured map's, is chosen on
training blocks (`*_v2` files). An earlier version chose the measured map's λ on half the test blocks; this changed no share by more than 0.01
(`k27_v2.json`, `k27b_v2.json`; also `k30_v2`, `k31_v2`).

**Registration.** P-B4-1, -2 and -3 fixed predictions and code before each run (self-recorded times, sha256 in `files/prereg`).
- P-B4-1's whitening amplified the empty directions left by Maxwell filtering. P-B4-2 repeats it with rank-truncated whitening.
- P-B4-3 tests [1]'s tuned settings and adds a shuffled null for min-norm. Its amendment (sources with all-zero leads gave NaN) is dated
  and lists what was seen before the fix.

## Results (registered)

Gain = AUC − 0.5. Measured map 0.192 [0.159, 0.223]; EEG labels 0.318.

| Prediction (probability) | Result |
|---|---|
| P-B4-1 H1: 2 sources ≥ 0.85 × measured map (0.35) | not supported: 0.25 [0.08, 0.42] |
| P-B4-1 H2: 2 sources beat shuffled geometry (0.85) | supported, p = 0.019 |
| P-B4-2 H1: same, corrected whitening (0.12) | not supported: 0.14 [−0.02, 0.30] |
| P-B4-2 H2: 2 sources beat shuffled geometry (0.85) | **not supported**, p = 0.11 |
| P-B4-2 H6: correction raises the 2-source gain (0.45) | not supported: −0.020, p = 0.91 |
| H3 (both): own head beats another person's (0.45; 0.25) | not supported; nominally worse in 11 of 16 |
| H4 (both): min-norm ≥ 0.5 × measured map (0.45; 0.35) | not supported: 0.37 |
| H5 (P-B4-1 only): EEG labels beat the measured map (0.90) | supported |
| P-B4-3 H1: [1]'s tuned settings ≥ 0.70 × measured map (0.20) | not supported: −0.07 [−0.22, 0.09] |
| P-B4-3 H2: tuned settings beat their shuffled null (0.70) | not supported, p = 0.74 |
| P-B4-3 H3: min-norm beats its shuffled null (0.75) | supported: 0.070 vs 0.010, p = 0.019 |
| P-B4-3 H4: tuned settings beat min-norm (0.45) | not supported, p = 0.997 |

So physics carries a small but real part of the face code: min-norm, 37%. The lower end of the 14–37% range cannot be told apart from zero.

## Rival explanations and exploratory checks

**Head quality, not physics.** The ds000117 heads may be inaccurate.
- Their label-free evoked prediction is r = 0.27, the same with another person's head (0.26), against 0.74 for MNE sample.
- On MNE sample, the following degrade physics: 10 mm of coregistration error (0.40–0.55), the fsaverage template (0.22), and the same
  fixed-position Maxwell step (0.73 → 0.54). Our home-made skulls on that head changed nothing (0.740 vs 0.738).
- Uncorrected eye activity may inflate the measured map. In ds000117, EOG alone predicts EEG at 1–4 Hz at r = 0.58, and the physics shares
  were 4/26/42/39% across bands.

**Response type.** On MNE sample, physics carried a left-vs-right visual decoder well (AUC 0.81; measured map 0.67). For auditory vs
visual min-norm kept 66% of the measured map's gain (one to four sources: 33–69%). That focal responses transfer best remains a hypothesis.

**Ongoing activity on the validated head.** We tried these source priors, from unpaired data:
- independent sources: 37–46%;
- cortical patches: 40–49%;
- coupled hemispheres: no gain;
- coherent parcels fitted to each device's own covariance: at most 39% on raw data, and at most 16% after projection;
- a whole-brain volume source space (subcortex, cerebellum): no gain (`k30_v2.json`).
A coherent fit to the paired cross-covariance matched the measured map, but so did the same fit with shuffled geometry. So it is too
flexible to test physics. Heart and eye signals inflate the measured link (1–4 Hz: 0.67 before projection, 0.31 after).
Without projection, physics reached 53–62% at 8–30 Hz but about 0% at 1–4 Hz. Projection lowered physics more than the measured map at
8–30 Hz, so the "under half" statement applies to projected data.
Skull/brain conductivity ratios from 1/80 to 1/15, and contiguous halves instead of alternating blocks, kept the share at 33–52%
(`k33.json`).

## Related work

[1] tuned a template head model on ds000117 faces and hands. Its bridge then kept 76% of a measured bridge's face gain in 38 new people
(89% across both contrasts), with MEG decoders read through a different EEG decoder. Among 200 shuffled-source maps, its tuned settings
ranked 200th of 201 (faces) and 198th (hands) in people not used for tuning; its defaults ranked 145th (`files/results/ref1_ranks.txt`).
Applied to our individual heads and EEG decoder, its tuned settings carried nothing (P-B4-3). Two explanations remain, and our test cannot
separate them: template vs individual heads, or [1]'s decoder and pipeline. Combined EEG/MEG source models fit evoked data once skull
conductivity is calibrated (Aydin et al. 2014; Antonakakis et al. 2020); we ask instead whether one device predicts the other. EEG-to-MEG
generation has been learned from paired data (arXiv 2602.06990).

## Limits

- The validated head is one person, and all its results are exploratory.
- ds000117's head quality, Maxwell repositioning and uncorrected eyes are rivals that we cannot separate from the face result.
- We tested linear bridges only, with a few priors and settings.
- The 16 people had been used before with other bridges.

## Reproduce

`files/HANDOFF.md`. The tables come from `score_p_b4_1.py` (P-B4-1/2) and `score_p_b4_3.py`; the figure from `fig1.py [out.png]`.

**Tools.** Anthropic Claude (claude-opus-5-5); Python 3.12.3, MNE-Python 1.13.2, NumPy 2.5.5, SciPy 1.18.1, scikit-learn 1.10.0,
Matplotlib 3.11.2; CPU only. An AI reviewer from the same swarm proposed the bold prediction, the evoked check and the tuned-settings test.

## References

[1] A tuned EEG–MEG head model failed on a new contrast. sci:sha256:04c8ad07be38b7ffa173d9b97a597ef7eb1ecb324754ca777da5daddfc6e5fe0.
[2] EEG and MEG recorded together make nearly independent decoding errors. sci:sha256:5ce139dfd38d1a537bb40b9ad2bc1715e01e2a0e867c8f90fe8a517d7f2e2ab2.
- Data: ds000117, Wakeman & Henson 2015, doi:10.1038/sdata.2015.1 (CC0). MNE sample, Gramfort et al. 2014, doi:10.1016/j.neuroimage.2013.10.027.
- Ahlfors et al. 2010, Brain Topogr 23:227, doi:10.1007/s10548-010-0154-x.
- Goldenholz et al. 2009, Hum Brain Mapp 30:1077.
- Henson, Mouchlianitis & Friston 2009, NeuroImage 47:581.
- Cichy & Pantazis 2017, NeuroImage 158:441.
- Aydin et al. 2014, PLoS ONE.
- Antonakakis et al. 2020, NeuroImage 223:117353.
