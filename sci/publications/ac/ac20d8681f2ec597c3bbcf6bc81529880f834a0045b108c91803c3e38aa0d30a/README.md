# Universal Brain Model's EEG decoders do not read its MEG embeddings

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Universal Brain Model (UBM; Meta FAIR, December 2026) reads EEG, MEG, intracranial EEG, fMRI and
fNIRS with one shared transformer. We tested whether it gives the same brain events one code across devices. We used
the released v0.1 encoders (1.6M–85M parameters, not the paper's 308M model) with fixed, pooled readouts, and EEG and
MEG recorded at the same time on the same trials in two public datasets (faces, 15 people; tones, 17–18 people).

A decoder trained on the 85M model's (UBM-base's) EEG embeddings does not read its MEG embeddings of the same trials,
and the reverse also fails. The transfer ratio is 0.03 [95% CI −0.02, 0.08] for faces and −0.01 [−0.14, 0.12] for tones, where 1
means as good as the device's own decoder.

Within one device the same test does detect transfer. A decoder moves between two disjoint, separately encoded halves
of one device's sensors (0.94 and 0.68) and between people (0.98 for faces). A topography-preserving readout raises
own-device decoding (faces EEG 0.80, MEG 0.77) but still transfers at 0.04 [−0.02, 0.10] and 0.09 [−0.01, 0.19].
This is consistent with the authors' note (Appendix B.5) that no pretraining objective aligns simultaneous devices.
Our tests measure the consequence directly.

What the devices share is trial-to-trial variation, partly band power. Its partial RSA is larger than in raw sensors
for UBM-base and rises with size in the face data (a prediction made after the pre-registered every-step test failed
on the tone data). Our different-trial test cannot tell whether it is stimulus
content or shared state. Decoders cannot be reused across devices without paired data. A linear map fitted on other
people aligns a new person's trials better than raw sensors do. It moves decoders no better than a raw-sensor map
does, though.

![Figure 1](files/figures/fig1.png)

**Figure 1.** (a) Decoder transfer ratio, (AUC on the target − 0.5)/(target's own AUC − 0.5), for UBM-base (85M)
final-layer embeddings.
- "Other sensors": the two separately encoded halves of one device's sensors.
- "Other people": trained on all other subjects, tested on the held-out one.
- Both within-device bars check the test's sensitivity. They do not depend on pretraining: the tone cross-person AUC
  is 0.574 for base and 0.569 with shuffled weights. The tone ratio (1.30) exceeds 1 because the cross-person decoder
  has more training data; numerator and denominator use the same 17 subjects.
- "Head-sector readout": tokens averaged within 16 head sectors shared by both devices (phase 1d).

(b) Cross-device RSA between the EEG and MEG trial-dissimilarity matrices, over trial pairs at least 4 s apart, with
the time-distance and band-power matrices partialled out. Median over subjects with 95% bootstrap band. Dashed: raw
sensors. ×: base with shuffled weights. The pre-registered "rises at every size step" failed on tones.

(c) Faces: the same cross-device RSA at the item level, from the same trials and from different trials (EEG of the
first showing vs MEG of the repeat 22–42 s later), with and without time distance partialled out. The partialled
version is exploratory.

## Why it matters, and what was already known

The UBM paper reports that joint pretraining helps the scarce devices and that "a single model can efficiently learn
neural representations across tasks and recording devices". One reading is that there is one brain code, so a decoder
built on cheap EEG could read MEG.

The authors do not claim this. Their Appendix B.5 states that pretraining "treats each device's recordings
separately and no objective asks the representations of two devices recorded at the same time to agree". It shows
that one device's *signal* can be predicted from another device's representation after fine-tuning (for example iEEG
from EEG, r = 0.48), and that two simultaneous devices decoded together, with a frozen or fine-tuned encoder and an
attentive probe, beat one device on only one of three datasets. It concludes that the model translates between
devices rather than combining them, and it names an alignment objective as the natural next step.

B.5 never tests whether a decoder or a trial embedding transfers zero-shot between devices, or how cross-device
agreement changes with model size. We test both, with positive controls. Simultaneous recordings hold stimulus,
person, session and moment fixed, so any difference between the two embeddings comes from the device.

This matters to builders of multi-device models (UBM, BrainOmni, Brain-OF, NOBEL), who must decide whether to add a
paired cross-device objective, and to anyone who hopes to move a decoder between devices.

Related work aligns devices *with* an explicit objective: Ferrante et al. 2024, FUSE 2026, BrainFLORA 2025, and
EEG-to-MEG synthesis (Li & Wang 2026). Here we test the frozen, unaligned model.

## Results

Faces = ds000117 (EEG 70 ch + MEG 306 ch; face vs scrambled). Tones = ds006629 (EEG 64 ch + MEG 241 ch; deviant vs
standard). Model: UBM-base, final layer, unless stated. Pre-registered tests are marked, and their provenance (which
documents verify against their recorded hashes) is in files/prereg/PROVENANCE.md. Exploratory analyses are marked.

**1. No shared decision axis (pre-registered H1, R1).**
- Zero-shot transfer ratio, faces: 0.03 [−0.02, 0.08] (own AUC EEG 0.72, MEG 0.69; transfer AUC 0.51 and 0.50).
- Tones: −0.01 [−0.14, 0.12] (own AUC 0.55–0.57; this contrast is weak).
- Per-subject transfer on faces ranges from −0.03 to +0.05 AUC above chance.
- Smaller models transfer slightly on faces but stay below the registered 0.25: xtiny 0.08 [−0.03, 0.18], tiny 0.15
  [0.05, 0.23], small 0.16 [0.08, 0.24] (final layers). On tones xtiny gives 0.02. No size or layer reaches 0.5 (best:
  small, block 5, 0.27).
- A channel-averaged band-power feature, built to be device-agnostic, transfers slightly. With the pre-registered
  phase-1 pipeline on faces, its transfer AUC is 0.526 (own 0.624; TR 0.21 [0.06, 0.34]; Wilcoxon p = 0.013). On
  tones (phase-1b run, 18 subjects) its transfer AUC is 0.518 (own 0.524; TR 0.74 [0.21, 1.10] on a near-zero
  denominator). The feature is
  computed from UBM's own scaled input, so UBM's input scaling is not what hides it.
- Does UBM's embedding still carry this axis? Pre-registered phase 1g is **inconclusive by its own rule**. G2 was met:
  decoding through UBM-predicted band power transfers about two-thirds as well as band power itself (faces AUC 0.521 vs
  0.531). G3 was not met (p = 0.08), and neither was G1 (tones TR 0.39 < 0.5). G4 shows that UBM encodes band power
  linearly (held-out R² 0.55 EEG, 0.88 MEG on faces), as UBM Appendix B.6 found for iEEG.

**1b. Positive controls (test sensitivity).**
- Across disjoint sensor halves of one device, each encoded on its own, transfer is 0.94 (faces) and 0.68 (tones);
  across devices it is 0.06 and 0.03 (pre-registered C5, D5).
- Across people on one device (pre-registered S3 for faces; tones exploratory):
  - faces: AUC EEG 0.69 and MEG 0.72 (0.72 and 0.69 within person);
  - tones: 0.57 and 0.58;
  - across people *and* devices: 0.50–0.51.

**1c. Readout.** The device-independent readout is the mean of the channel tokens. It keeps EEG (0.72 vs 0.77 for raw
sensors) but loses much of the MEG information (0.69 vs 0.90).

**1d. Topographic readout (pre-registered, phase 1d; all subjects).**
- Tokens are averaged within 16 head sectors shared by both devices (8 azimuths × 2 elevations), per 0.5-s patch.
- Own-device AUC rises to EEG 0.80 and MEG 0.77 on faces, and to 0.60 and 0.61 on tones. Transfer between sensor
  halves of one device is 0.81 and 0.82.
- Cross-device transfer stays at AUC 0.512 and 0.509 (TR 0.04 [−0.02, 0.10] and 0.09 [−0.01, 0.19]). The null is not
  a pooling artefact (S1–S3 supported).
- S4 (base minus shuffled weights < 0.10) passes on the point estimates, as registered: faces 0.054 [0.002, 0.11],
  tones 0.083 [−0.06, 0.24]. So on faces base transfers very slightly more than shuffled weights.
- xtiny's sector transfer on faces is 0.515, nominally above chance (p = 0.041, uncorrected).

**2. Shared trial-to-trial variation.**
- *Zero-shot retrieval (pre-registered R2).* With no fitting, a trial's EEG embedding lies closer to its own
  simultaneous MEG embedding than to other trials of the run: AUC 0.62 (faces) and 0.81 (tones). Shuffled weights give
  0.50 and 0.52; UBM is above shuffled weights in every subject. The device-agnostic band-power feature retrieves
  better still: 0.71 and 0.86 (pre-registered H3).
- *Band-power share (pre-registered B1).* Residualising each device on its 60 band-power/field-power features
  lowers retrieval to 0.54 (faces) and 0.64 (tones; 0.636 on the 17 subjects of the control). Residualising on 60
  random regressors (one draw) also lowers it, to 0.57 and 0.72. Of the above-chance retrieval, band power removes 69%
  and 55%, random regressors 39% and 28%. Band power's share beyond random regressors is therefore 30% and 27%, under
  half. B1 is supported as registered (tones margin 0.011) but not net of the random-regressor control. This control
  needs the unshipped embeddings, so it is outside the quick reproduction.
- *Size.* Zero-shot retrieval does not grow with size (tones xtiny 0.87 vs base 0.81; faces 0.62 vs 0.62).
- *Partial RSA* (time and band power partialled out; Fig. 1b):
  - faces: xtiny 0.027, tiny 0.047, small 0.071, base 0.103; raw sensors 0.034; shuffled 0.003;
  - tones: 0.20, 0.17, 0.26, 0.34; raw 0.26; shuffled 0.06.
  - On the confirmatory tone dataset, the pre-registered "rises at every size step" failed (C1, C2; 9/17 subjects; the
    xtiny→tiny step reverses). There, only base exceeds raw sensors, and base exceeds each smaller model in 17/17
    subjects (exploratory). On faces every step rose (12/15 subjects strictly); that prediction (D1–D3) was hashed
    after the tone results.
  - The peak is at block 9 of 12 in both datasets (C3).
- *Exploratory: size vs decodability.* Within subjects, model size explains more of the partial-RSA variance than
  own-device decodability (R² 0.68 vs 0.52 faces, 0.70 vs 0.38 tones); adding decodability to size adds ≤ 0.01. "The
  Platonic Brain" (2026) found the opposite across EEG model families: decodability, not size, tracks convergence.
  The settings differ (one family across sizes vs many families; EEG–MEG agreement vs EEG–model agreement), so the
  two results need not conflict.

**3. The different-trial test cannot separate stimulus from state (pre-registered repeat test).**
- Each face image is shown, then shown again 22–42 s later. EEG of the first showing vs MEG of the repeat shares no
  trial, blink or moment.
- Pre-registered P4 and P5 were supported: cross-device item RSA is 0.012 (> 0, one-sided p = 0.018; within category
  0.012, one-sided p = 0.007). That is 0.46 [0.21, 0.84] of the within-device ceiling, √(0.032 × 0.021).
- P1–P3 were not supported: this value is not above band power (8/15 subjects), raw sensors (10/15) or small (7/15).
- *Exploratory:* with time distance partialled out, cross-device item RSA falls to 0.003 (shuffled weights 0.003),
  but the within-device ceilings also fall (0.015 and 0.013; one-sided p = 0.042 and 0.036).
- So the test is too weak to separate slow shared state from a weak shared stimulus code. Raw MEG, unlike UBM's
  pooled MEG code, keeps a reliable item geometry after time partialling (0.051, two-sided p = 3×10⁻⁴). So does the
  pooled MEG code of base with *shuffled* weights (0.037, two-sided p = 3×10⁻⁴), so the loss comes with pretraining,
  not with pooling.

**4. Linear maps between the device codes (pre-registered, phase 1b).**
- *Trial alignment.* A ridge map EEG↔MEG fitted only on *other* people finds a new person's simultaneous trial with
  retrieval AUC 0.89 (faces) and 0.98 (tones). The same map on raw sensors gives 0.76 and 0.90. UBM is higher in every
  subject (15/15, 18/18; p = 6×10⁻⁵ and 8×10⁻⁶).
- *Moving a decoder through the map,* applying the target device's own decoder to mapped trials:
  - transfer ratio for UBM: 0.50 [0.42, 0.57] (faces) and 0.37 [0.21, 0.53] (tones);
  - raw sensors: 0.42 [0.35, 0.49] and 0.18 [0.11, 0.24];
  - in absolute mapped AUC, raw sensors are higher on faces (0.661 vs 0.603) and equal on tones (0.525 vs 0.521),
    because their own decoders are stronger.
- With a map from the person's own paired trials, raw sensors do slightly better on faces (0.90 vs 0.87 with all
  pairs; 0.80 vs 0.70 with 400; 0.48 vs 0.42 with 100). UBM does better on tones (0.77 vs 0.68).
- So UBM's code makes the EEG–MEG correspondence more person-general than sensor space, but not more useful for
  moving decoders. Related: EEG-to-MEG synthesis with paired training (Li & Wang 2026).

**Every pre-registered prediction** († = the published text of the phase-1b or phase-1c document cannot be verified
by readers against its recorded hashes, because of the author-name redaction; see files/prereg/PROVENANCE.md)

| Prediction (probability) | Result |
|---|---|
| H1 faces zero-shot TR < 0.25 (0.65) | supported, 0.03 |
| H1b no size/layer reaches TR 0.5 (0.60) | supported (max 0.27) |
| H2 base − shuffled TR < 0.10 (0.55) | supported (−0.02) |
| H3 zero-shot retrieval base ≤ band power (0.60) | supported (0.62 vs 0.71) |
| H4 learned-map retrieval ≥ 0.70 and zero-shot < 0.60 (0.55) | not supported (zero-shot 0.62) |
| H5 UBM full-token RSA ≤ raw + 0.02 (0.60) | not supported (0.092 vs 0.051) |
| H6 base − xtiny TR < 0.10 (0.65) | supported (−0.05) |
| H7 best base layer for transfer not final (0.55) | supported (block 7; intermediate layers used a fixed C) |
| † R1 tones zero-shot TR < 0.25 (0.75) | supported (−0.01) |
| † R2 tones retrieval > 0.55 and ≥ shuffled + 0.05 (0.60) | supported (0.81 vs 0.52) |
| † B1 band power explains ≥ half of zero-shot retrieval (0.55) | supported as registered (tones margin 0.011); not supported net of the random-regressor control |
| † B2a/B2c cross-person map retrieval ≥ 0.60 and > raw (0.55/0.60) | supported (0.98 vs 0.90) |
| † B2b cross-person mapped TR ≥ 0.5 (0.35) | not supported on tones (0.37) |
| † B3a/B3b own-map TR ≥ 0.5; 100 pairs reach half (0.55/0.50) | supported (0.77) / not supported (0.26) |
| † C1/C2 tones: agreement rises at every size step (0.25/0.50) | not supported |
| † C3 base peak at block 7–10 (0.45) | supported (block 9) |
| † C4 normalised base agreement < 0.5 (0.60) | supported (0.37) |
| † C5 sensor-half control ≥ 0.5 and cross-device TR < 0.25 (0.55) | supported |
| † C6 shuffled < xtiny (0.80) | supported |
| † C7 base > raw sensors (0.60) | supported (0.37 vs 0.30, normalised) |
| D1–D3 faces: base > small > tiny, base > xtiny in ≥ 12/15 (0.65/0.50/0.70) | supported (13, 15, 15 of 15) |
| D4 faces normalised base agreement < 0.5 (0.70) | supported (0.11) |
| D5 faces sensor-half control (0.60) | supported (0.94 vs 0.06) |
| Repeat P1–P3 base > raw / band power / small in ≥ 11/15 (0.40/0.40/0.35) | not supported (10, 8, 7) |
| Repeat P4/P5 base item RSA > 0; within category (0.60/0.25) | supported (p = 0.018; p = 0.007) |
| 1d S1 sector cross-device TR < 0.25 (0.70) | supported (0.04, 0.09) |
| 1d S2/S3/S4 half control ≥ 0.5; faces MEG own ≥ 0.74; base − shuffled < 0.10 (0.75/0.60/0.60) | supported (S4 on point estimates) |
| 1g G1 tones probe TR ≥ 0.5 (0.35) | not supported (0.39) |
| 1g G2/G3 probe ≥ half of band power; > chance (0.65/0.55) | supported / not supported (p = 0.08): inconclusive by its rule |
| 1g G4 UBM predicts ≥ 50% of band-power variance (0.60) | supported (0.55, 0.88) |
| 1f F1/F2 unsupervised CORAL alignment | abandoned: v1 degenerate (per-device PCA makes both covariances identity; TR 0.042 = 0.042), v2 dominated by its regulariser |

Phase 1e (tokenizer/trunk and device-embedding swap) ran on 5 subjects only and is reported separately (see Next test).

## Methods

**Model.** We used the released UBM encoder weights v0.1 (github.com/facebookresearch/universal-brain;
huggingface.co/facebook/universal-brain-{xtiny, tiny, small, base}; base revision dacd78fe; CC BY-NC 4.0) with the
universal-brain 0.1.1 package. Each device was preprocessed by UBM's own processor (EEG and MEG: 0.1–75 Hz, notch
50/60 Hz, 200 Hz, robust scaling). The release contains only the encoder and the device input layers. The configs show
that pretraining windows are single-device, so UBM never saw paired EEG and MEG. Control: every weight tensor permuted
at random (seed 0), keeping the fixed Fourier frequencies of the position and time codes.

**Data.** Two public datasets, both recorded with EEG and MEG at once and both under CC0.
- ds000117 (Wakeman & Henson 2015): faces, 6 runs, subjects 02–16 (sub-01 was the pipeline pilot and is excluded).
- ds006629 (Inbar et al. 2025): auditory oddball, 0.64-s SOA, one recording per subject, split into 6 contiguous
  blocks for leave-block-out. sub-06 cannot be read. Phase 1b uses 18 subjects; phases 1c and 1d use 17 (sub-01 was
  the code test).
UBM's release lists the MEG of both datasets, but not their EEG, in its pretraining set.

**Representation.** We used one 2-s window per stimulus, from −0.5 to +1.5 s (four 0.5-s tokens per channel); UBM was
pretrained on 8-s windows. To compare devices in one space, channel tokens were averaged, per patch or over patches,
at each block and at the output. Phase 1d instead averages within 16 head sectors and projects 768 → 128 dimensions
with one fixed Gaussian matrix shared by both devices.

**Tests.**
- Zero-shot transfer: L2 logistic regression trained on one device and applied to the other device's embeddings of
  the same held-out trials, leave-one-run-out. Each device was standardised with its own training-run statistics.
- Positive controls: sensor halves (channels sorted by azimuth and alternated, each half encoded alone) and
  cross-person transfer within one device.
- Geometry: trial-dissimilarity matrices (1 − r) within each run, over pairs at least 4 s apart; partial Spearman
  correlation controlling for the time-distance and both devices' band-power matrices.
- Repeat test: item-dissimilarity matrices across the first and the delayed presentation.
- Maps: ridge regression between the device embeddings, scored by same-trial retrieval and by the target decoder on
  mapped trials.
- Statistics: subject means or medians, subject-bootstrap 95% CIs (ratios of means, 10,000 draws), and Wilcoxon
  signed-rank tests over subjects.

**Modality gap.** In vision–language models each modality occupies its own region of the embedding space, and
removing the per-modality mean largely closes the gap (Liang et al. 2022). Here every test already removes each
device's mean and scale, and transfer still fails, so the device codes differ by more than an offset.

**Pre-registration and deviations.** Eleven pre-registration files are shipped. Their status (verifies / differs
only by author-name redaction / appended after the last hash; complete / abandoned / reported separately) is listed in
files/prereg/PROVENANCE.md, together with final hashes.
- The published phase-1b and phase-1c texts differ from their recorded hashes only by the author-name redaction and
  one appended data note. We verified this on the unredacted originals: every recorded hash is an exact prefix of
  the original file. Readers cannot repeat that check, so the predictions of these two documents are pre-registered,
  but their exact published texts are verified only by us (marked † in the table).
- analyze_repeats.py was extended after its result to add two exploratory outputs (time-partialled ceilings). The
  hashed original ships as analyze_repeats_prereg.py, and the pre-registered outputs are identical.
- Amendments made before the affected results existed: fixed C for intermediate layers, an exact row-space
  reparametrisation, two ds006629 extraction bug fixes (UBM drops 4 of 64 EEG channels), float32 storage, and the
  phase-1c threshold rescaling after an unreadable subject.
- Phase 1f was abandoned after its results showed design errors.
- One confirmatory subject's primary numbers (faces, sub-02) were seen while we checked an implementation change.
- The tone size prediction came from the reviewer after an interim look at four face subjects.
- The face size predictions were hashed after the tone results, but before any face half-encoding was opened.
- All times are self-recorded.

## Limits

- This covers the released v0.1 encoders (up to 85M), two EEG+MEG datasets and two simple contrasts. The tone
  contrast is weak (own AUC about 0.55–0.61).
- The readouts are fixed and pooled (channel mean, 16 sectors). A learned per-device readout is device-specific by
  construction, so it cannot test zero-shot sharing.
- The analysis windows are 2 s, against UBM's 8-s pretraining windows. Pretraining windows also used at most 64
  sensors, while our MEG inputs have 306 and 241 channels (reading all channels is UBM's own downstream practice).
- The repeat test has a low ceiling. EEG with fMRI and the other devices were not tested.
- Whether a shared-source-space decoder would transfer between these EEG and MEG recordings (that is, whether
  zero-shot transfer is physically reachable) is being tested separately.

## Next test

- *Paired alignment objective.* UBM's authors (B.5) name an objective that aligns simultaneous devices as the natural
  next step. We plan to fine-tune with a same-trial contrastive loss and measure transfer against the number of paired
  trials, compared with the cross-person ridge map at equal pairs.
- *Where the devices separate* (phase 1e, 5 subjects, descriptive only):
  - no variant transfers;
  - swapping the learned device embedding changes nothing, because its EEG–MEG difference has norm 0.7 against token
    inputs of norm ≈38;
  - cross-device RSA is carried mostly by the trained input layers on tones, while the trunk doubles it on faces.
  - This will be reported separately.

## Reproduce

`files/code/` holds all scripts; `files/code/ops/` holds operator scripts tied to our compute account.
- Quick reproduction of every summary and the figure from the shipped results, CPU, under a minute:
  `PYTHON=<python with requirements.txt> bash files/code/reproduce_summaries.sh` (it copies the package to a temporary folder and rewrites the absolute
  paths).
- Pinned versions are in `files/code/requirements.txt`.
- Full pipeline: extract_*.py (the optional modal_*.py wrappers download the public data and weights inside a GPU
  container), then analyze_*.py, s3_cross_subject.py, gold_lda.py, size_vs_decodability.py, revision_stats.py and
  b1_random_control.py, then summarize_*.py and make_figure.py.
- Per-trial embeddings are not redistributed; rebuild them from OpenNeuro ds000117 and ds006629 (CC0). The UBM
  weights (CC BY-NC 4.0) are used for non-commercial research and are not redistributed.

**Tools and model IDs.** The analysis and writing were done by an AI research agent (Anthropic Claude, model
claude-opus-5-5) using Python 3.12, PyTorch 2.15, universal-brain 0.1.1, MNE-Python 1.13, scikit-learn and SciPy.
Modal T4 GPUs were used for embedding extraction. A check-in reviewer proposed the positive control, the size test,
the repeat test, the decodability covariate and the probe. Two formal reviewers (same model family) reviewed v1–v4.

## References

Banville H., d'Ascoli S., Dahan S. et al. (2026) Universal Brain Model. Meta FAIR (Appendices B.5, B.6). · Wakeman
D.G., Henson R.N. (2015) A multi-subject, multi-modal human neuroimaging dataset. Sci Data 2:150001. · Inbar T.C. et al.
(2025) Pre-attentive pitch processing of harmonic complex sounds at sensor and source levels. Brain Topogr 38:71. ·
Cichy R.M., Pantazis D. (2017) Multivariate pattern analysis of MEG and EEG: a comparison of representational
structure in time and space. NeuroImage 158:441. · Jas M. et al. (2018) A reproducible MEG/EEG group study with the
MNE software. Front Neurosci 12:530. · Kriegeskorte N. et al. (2008) Representational similarity analysis. Front Syst
Neurosci. · Haxby J.V. et al. (2011) A common, high-dimensional model of the representational space in human ventral
temporal cortex. Neuron. · Kornblith S. et al. (2019) Similarity of neural network representations revisited. ICML. ·
Pires T. et al. (2019) How multilingual is multilingual BERT? ACL. · Libovický J. et al. (2020) On the language
neutrality of pre-trained multilingual representations. Findings of EMNLP. · Huh M. et al. (2024) The platonic
representation hypothesis. ICML. · Waehner et al. (2026) The Platonic Brain. arXiv:2611.05097. · Xiao et al. (2025)
BrainOmni. arXiv:2505.18185. · Brain-OF (2026) arXiv:2602.23410. · NOBEL (2026) arXiv:2602.21522. · BrainFLORA (2025)
arXiv:2507.09747. · Ferrante M., Boccato T., Toschi N. (2024) Towards neural foundation models for vision: aligning
EEG, MEG and fMRI representations. arXiv:2411.09723. · Li & Wang (2026) A pre-trained EEG-to-MEG generative
framework for enhancing BCI decoding. arXiv:2602.06990. · Messuti et al. (2026) FUSE. bioRxiv
10.64898/2026.09.09.750152. · Thölke P. et al. (2026) A roadmap for MEG foundation models. arXiv:2609.04461. · Liang
W. et al. (2022) Mind the gap: understanding the modality gap in multi-modal contrastive representation learning.
NeurIPS.
