# Same-run contrastive negatives let fMRI movie MLPs beat linear decoders

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Summary.** (Data: CNeuroMod, Algonauts 2025 release.) A recent fMRI movie decoder (Brain Perception Decoder, "BPD") beats linear decoders by +0.12 to +0.22 in retrieval score (chance 0.5) on held-out runs of the training series, and by much less on a held-out film. We asked what such an in-distribution gain is made of. We used the open CNeuroMod data (Algonauts 2025 release: 4 people, about 65 h each of *Friends* and four films) and four decoders much smaller than BPD:

- ridge regression;
- a linear map trained with a contrastive loss;
- a contrastive MLP;
- a small windowed transformer.

Our MLP scores 0.72 on held-out films; BPD scores 0.82–0.94. Our results therefore describe small decoders, not BPD. We found a shortcut, located it, and removed it (Figure 1).

**1. With standard contrastive training, most of the in-distribution gain is a shortcut.**

- The MLP beats ridge by +0.176 in distribution, close to BPD's gap. In a pre-registered test, 63% of this gain vanished when candidates came from the same show or film (60–65% per subject). Post hoc, 75% vanished with candidates from the same run (84% with centred cosine). These figures are for unwhitened runs; with per-run whitening they are 53% and 55%.
- An MLP trained on fMRI shifted by half a run, which never sees the right moment, scores 0.77 in the published pool — as high as ridge trained on real data — and chance within runs (pre-registered).
- This source credit is not carried by the signal shared with other viewers of the same episode (25% kept), although that signal carries moment information. It does not transfer to other people either (21% kept).
- So it rests on signal specific to each person: person-specific recording conditions, person-specific responses to each source, or both. Exploratory session-distance checks do not separate a recording fingerprint from slow drift of responses.
- With standard training on unwhitened input, the MLP gains nothing over the linear contrastive decoder at the moment level: it is below it on film segments at ±45 s in all subjects. Per-run whitening changes this in distribution (result 13).

**2. Drawing each contrastive batch from a single run, as NeuroSync-Bench did for EEG–fMRI encoders, removes the shortcut, and the nonlinear gain appears** (pre-registered, H40–H42).

- When every batch's negatives come from the same run, source identity no longer helps the loss. The moment-blind MLP then falls to chance in the published pool (0.77 → 0.49).
- The MLP's gain over ridge in the published pool halves (0.175 → 0.082).
- The MLP now beats the linear contrastive decoder, trained the same way, within runs in all 4 subjects. On whitened input (the pre-registered condition) the leads are +0.031 in distribution and +0.019 on the held-out film. On plain input they are +0.038 and +0.027 (centred +0.035 and +0.024), and +0.024 and +0.010 at ±45 s. Per-run whitening alone, with standard batches, had already given +0.029 in distribution, so there the evidence that the batches themselves reveal the gain is the plain-input contrast (+0.013 → +0.038).
- Its within-run score on the held-out film rises from 0.735 to 0.773.
- **Frozen replication (pre-registered v19).** On splits never used to develop the remedy, the MLP beats LC within runs in 12/12 held-out-film cells (*Bourne*, *Hidden Figures*, *Life*; +0.030) and 8/8 in-distribution cells (+0.036), and at ±45 s in 12/12 and 8/8. With standard training, the same comparison on these splits was −0.012 (1/12) and +0.013 (8/8) within runs, and −0.022 (0/12) and −0.002 (3/8) at ±45 s.
- **Batch-size control (pre-registered v19).** Random cross-run batches of the same size, with the same step count and selection, give almost no gain in distribution (+0.004, 7/8 cells) and a loss on *Wolf* (−0.032, 0/4), and with them the moment-blind MLP still learns the shortcut (0.74). It is the batch composition that matters.
- In synthetic fMRI, the same change recovers a planted quadratic code (pre-registered criterion met: +0.017). It turns the even-code deficit into a small lead (+0.008, 4/4 cells) that misses our pre-registered +0.01. A planted linear code shows no lead.
- For the windowed multi-subject decoder, the change also largely removes the source credit (raw 0.057 → −0.030; centred 0.081 → 0.016) and improves within-run scores (*Wolf* +0.027; the pre-registered +0.03 was missed). It beats the linear decoder only under a post hoc centred metric, with 5-TR windows (+0.029 and +0.027, all subjects). Under the pre-registered raw metric it stays below LC within runs at both window lengths (20-TR −0.018 and −0.010; 5-TR −0.023 and −0.015).

**Also:**

- The contrastive loss itself gives +0.01 to +0.04 over ridge, which a linear map gets.
- Per-run spatial whitening is only a partial remedy (pre-registered).

**Failed predictions.** We report them all:

- pool-hierarchy cut-offs (H7–H9);
- dose specificity (H11, H12);
- familiarity measured by nearest neighbours (H4, H5) and by cluster density (H29, H30, opposite sign);
- a character-dose test (H20);
- planted-code recovery under standard training (H26, H31; H34 was uninformative by construction);
- the shared-signal reading of the source credit (H32, H33);
- cross-person transfer of that credit (H38);
- whitening as a full remedy (H35, H37);
- one threshold of the planted-code rerun (H43);
- the windowed decoder's held-out gain under the remedy (H45, +0.027 vs ≥ +0.03);
- the 5-TR windowed decoder beating linear under raw cosine (H50; it does under centred cosine, a post hoc metric).

**What changes.**

- In a mixed-source candidate pool, the in-distribution gain of a contrastively trained nonlinear decoder can be mostly a person-specific source shortcut.
- One training change removes it: draw contrastive negatives from the same run, as NeuroSync-Bench did for EEG–fMRI encoders. For the MLP it then reveals moment-level nonlinear gains that also hold on held-out films.
- For evaluation, we recommend same-run candidate pools, a linear-contrastive baseline trained the same way, centred cosine, and a shifted-fMRI sham.
- BPD's own within-run results (its Fig. 2f) suggest that strong decoders already keep much of their score within a run. Whether they too carry such a shortcut is untested.

![Main figure](files/figures/main_figure.png)

**Figure 1.** **a**, Parts of the in-distribution gain of a contrastive MLP over ridge, in the published metric: retrieval among all test TRs of a split. The bars add up to the +0.176 total. The first bar is a linear model with the MLP's loss. The other bars are the MLP's further gain, split by how close the candidates are: other sources (shows or films), other runs, the same run more than 45 s away, and within ±45 s. **b**, Retrieval score by candidate pool (ID splits #1–2) for the real MLP and for an MLP trained on fMRI shifted by half a run (moment-blind). The moment-blind MLP is fed either the person's own test fMRI, the mean of the other three viewers (shared, stimulus-driven signal), or the person-specific residual. **c**, With standard training: MLP minus linear-contrastive score as the candidate pool narrows, for *Friends* test chunks, film test chunks whose other chunks were in training, and held-out films. For film chunks in in-distribution splits, the same-source pool is a single run. **d**, MLP minus linear-contrastive score (both trained the same way) within runs and within ±45 s, in distribution (ID splits #1–2) and on the held-out film *Wolf*, with standard contrastive batches or with batches drawn from one run; the inset text gives the moment-blind MLP's score in the published pool under each training. 4 subjects. Panels a and c use 4 in-distribution splits, and panel c also uses 4 held-out films; panel b uses splits #1–2; panel d uses splits #1–2 and *Wolf*. In panel a, part of the reduction is ridge *rising* in narrower pools (+0.026 of the 0.112 drop). Error bars (panels b–d): s.e.m. over the 4 subjects; panel a has none.

## Question and closest work

BPD (Careil, Raugel et al., Meta FAIR, Dec 2026) decodes video, sound and language latents from 30 s of fMRI recorded during *Friends* seasons 1–6 and four films. Its Fig. 2d–e compares the nonlinear decoder with per-subject linear decoders:

| | video | audio | language |
|---|---|---|---|
| In distribution, nonlinear vs linear (whole cortex) | 0.98 vs 0.80 | 0.94 vs 0.82 | 0.96 vs 0.74 |
| Held-out film, nonlinear vs linear (whole cortex) | 0.94 vs 0.83 | 0.82 vs 0.79 | 0.90 vs 0.71 |
| Held-out film, median gain per brain region | +0.03 | −0.01 | +0.04 |

BPD leaves the source of the nonlinear gain open. Its Discussion says it "remains to be determined", and it names fMRI nonlinearities or head motion as possibilities. It also reports three relevant controls:

- Its Fig. 6b reads the trained decoder through a rank-K linear bottleneck after the temporal transformer, and decoding stays close to the full model down to K = 64. Its Discussion adds that the decodable information "appears to be largely, although not fully, accessible to linear read-outs".
- Its App. J tests a session-held-out split and finds that shared sessions contribute little.
- Its Fig. 2f narrows the candidate pool for its own model. Joint retrieval is 0.996 among all test TRs, 0.98 within the same run in distribution (held-out film 0.98 and 0.97), and 0.73 / 0.67 among adjacent TRs.

So the strong decoder keeps nearly all its score within a run. BPD does not report its linear decoders in these narrower pools, so its gain *over* them in those pools is unknown.

Other closest work:

- **SIM** (Dahan et al. 2025, HCP 7T movies) compared other-movie ("soft") with same-movie ("hard", ±3 s buffer) negatives for ridge and a pretrained transformer (SiT).
  - On scenes seen in training, with new subjects (its Experiment 1), SiT's top-1 lead over ridge stays large: +68.7 points soft and +49.1 hard.
  - On *new* scenes (its Experiments 2 and 3), the lead shrinks with same-movie negatives, from +15.0 to +6.8 and from +14.0 to +3.2 points. Ridge *rises* (4.6 → 7.1% and 5.2 → 9.6%). Chance also rises with same-movie negatives, and Experiment 3 uses 16 candidates for same-movie and 32 for other-movie sampling, so the comparison is approximate.
  - This is the same pattern we find, from an independent dataset and decoder (its Tables C.1–C.3).
- **Yao, Geirnaert and Bertrand (2026, EEG)** is the closest precedent.
  - Their contrastive model beats linear CCA across subjects on seen stimuli.
  - It only *ties* CCA on unseen parts of seen videos ("LVSO", their §2.4.3 and §3.2), and it loses on new videos.
  - LVSO is the EEG analogue of our in-distribution regime, and their tie matches our result 3.
  - Their within-video imposter control (cross-subject, seen stimuli) found no video-identity shortcut.
  - Their §4.1 sham (training on shifted data) found that a contrastive model nearly matches the real one while CCA collapses. Our moment-blind MLP is the fMRI counterpart.
  - Their §4.3 uses the time-aligned average of the other subjects as an evaluation input. Our SHARED input is analogous; both follow leave-one-out inter-subject correlation methods (Hasson et al. 2004; Nastase et al. 2019).
- **Ciferri, Ferrante and Toschi (2026)** found linear contrastive decoders at or above MLPs on images, sentences and music, without out-of-distribution tests.
- **Shirakawa et al. (2024/25)** showed that image decoders exploit training-category clusters.
- **Li et al. (2021, TPAMI)** showed that EEG image decoders in block designs read slow state shared within recording blocks rather than the stimulus. Our run-level shortcut is the fMRI-movie analogue.
- **NeuroSync-Bench** (Kim et al. 2026) is the closest precedent for our remedy.
  - It trains a nonlinear contrastive dual encoder of simultaneous EEG and fMRI series. Each batch holds 24 runs × 12 windows, and a mask restricts each anchor's negatives to windows of the same run (its §5, App. F).
  - With standard in-batch negatives instead, the encoder drops from about 0.63 to 0.54–0.56, below its linear baselines (0.60–0.61; its §6.4, Table 5). Its "All batch items" rows keep the run-grouped batches and change only which items count as negatives, so they are a composition control.
  - It offers a recording-identity explanation, as a plausible reason: "the loss can be reduced by learning which EEG recording belongs to which fMRI recording". It calls restricting negatives to the same run "the single most important design choice we found".
  - In evaluation it also uses same-run candidates with an exclusion zone, and nuisance-only baselines.
  - Our remedy applies this principle to decoding stimulus features from fMRI. Our sham, shared/residual and cross-person tests measure the run-identity shortcut that it proposed as the reason.
- **Gulati and Nemenman (2026)** show, for contrastive predictive learning in general, that negatives drawn from other trajectories make a model encode slow, trajectory-constant noise, and that negatives drawn within one trajectory remove this shortcut. A run is such a trajectory, and the person-specific run-level signal we find is such slow noise.
- **Other training-side precedent.** Auditory-EEG match–mismatch tasks (for example the ICASSP Auditory EEG Challenge) draw imposters from the same recording by design. Yao et al. (2026) evaluated within videos but trained on mixed batches.

**What is new here:**

- a decomposition of an fMRI movie decoder's in-distribution nonlinear-over-linear gain into source identification, the contrastive loss, and a residual, using nested candidate pools for all decoders including ridge;
- a shifted-fMRI sham (the fMRI counterpart of Yao et al.'s EEG sham, §4.1);
- the use of a shared (other-viewer mean; Yao §4.3) versus residual input to locate a sham decoder's source credit, which is new as far as we know;
- the extension of same-run training negatives (NeuroSync-Bench for EEG–fMRI encoders; Gulati and Nemenman 2026 in general) to decoding stimulus features from fMRI movie data. We test it with a linear-contrastive baseline trained identically, a sham that prices the shortcut, a frozen held-out-film replication, and a size- and step-matched control. For the MLP it reveals a moment-level nonlinear gain that holds on held-out films;
- the linear-contrastive control on held-out films;
- a *Friends*-dose manipulation;
- the finding that, for these decoders, the moment-level nonlinear gain is absent on films and small on *Friends*.

**Not new:**

- narrowing candidate pools (BPD Fig. 2f, SIM, NeuroSync-Bench);
- same-run training negatives against a recording-identity shortcut (NeuroSync-Bench for EEG–fMRI; Gulati and Nemenman 2026 for contrastive learning in general);
- contrastive-over-ridge gains (Défossez et al. 2023; Ciferri et al. 2026);
- in-sample-only nonlinear gains (Yao et al. 2026).

**A shortcut-learning story.** The pattern is familiar from medical imaging. Chest-radiograph models learned to recognise the hospital rather than the disease (Zech et al. 2018). COVID-19 detectors relied on dataset-specific shortcuts rather than lung pathology (DeGrave et al. 2021). Geirhos et al. (2020) review such shortcut learning. Here the shortcut is identifying the source of a recording from person-specific run-level signal, rewarded by a candidate pool that mixes sources.

## Data

- **fMRI.** Algonauts 2025 release of CNeuroMod (CC0): subjects sub-01, -02, -03 and -05; *Friends* s1–s6 (about 57 h per person) and Movie10 (*The Bourne Supremacy*, *The Wolf of Wall Street*, *Life*, *Hidden Figures*; 10.2 h). The release gives Schaefer-1000 parcel time series in MNI space, TR 1.49 s. We linearly detrended and z-scored each run. The published decoder reads fsLR grayordinates through Universal Brain Model. That surface data needs a separate CNeuroMod access agreement, which we did not have. The movie stimuli are copyrighted; CNeuroMod shares them for scientific research under Canada's fair-dealing policy. We used them only to compute features and do not redistribute them (the package lists only the dataset's download paths).
- **Stimulus latents per TR.** We computed these ourselves from the released movies and transcripts:
  - V-JEPA 2 ViT-L (`facebook/vjepa2-vitl-fpc64-256`): 16 frames per TR at 256², mean over tokens.
  - CLIP ViT-L/14 (`openai/clip-vit-large-patch14`): the middle frame of each TR.
  - CLAP (`laion/clap-htsat-fused`): the 1.49 s of sound in each TR, tiled to fill 10 s.
  - Language: Qwen2.5-7B, layer 14 of 28. Each word gets at least 100 preceding words of context, and word vectors are summed per TR. The latent is the whitened principal components 2–513; PC1 was dropped because it holds 94% of the variance and tracks word count.

  These targets differ from the paper's (V-JEPA 2.1, CLIP tokens, CLAP, Muse Glimmer 30B), but they play the same roles.
- **Splits.** These are the paper's own (its Table S1). In-distribution (ID) splits #1–#4 each hold out one chunk per *Friends* season and per film. Clip-show episodes are excluded. Held-out-film (OOD) splits hold out every chunk of one film. Validation uses 10% of each season's or film's training chunks, chosen by SHA-256 rank. Training uses both viewings; testing uses the first viewing.

## Methods

**Same-run batches (result 13).** In the remedy runs, every contrastive training batch holds up to 256 TRs from one run (both viewings count as different runs), batches are shuffled across runs, and the best epoch is chosen by retrieval among same-run validation TRs. The recipe therefore differs from standard training in four ways, not one: (1) batch composition (one run per batch); (2) batch size (512 random TRs → at most 256, mean about 222; batches under 32 TRs are dropped); (3) about 2.3× more optimizer steps per epoch, with the one-cycle schedule length adjusted; (4) model selection on within-run validation retrieval. In addition, the language loss term is skipped in any batch with fewer than 4 TRs with words. A pre-registered control (v19: random cross-run batches of 222 TRs with the same step count and within-run selection) separates (1) from (2)–(4); it shows the effect comes from (1).

**Decoders.** All decoders are per subject and read the 5 fMRI volumes 2–6 TRs after each TR (5,000 inputs). This is the paper's linear-decoder input.

- **R:** ridge regression, with a penalty per target dimension and predictions rescaled to the training mean and s.d., as in the paper's App. F.1. It differs from App. F.1 in two ways: there is no reduction to 2,000 principal components (we fit all 5,000 inputs), and the penalty is chosen by correlation on held-out validation runs rather than by efficient leave-one-out.
- **LC:** one linear layer trained with a symmetric InfoNCE (CLIP) loss on standardized targets. It ran 12 epochs with AdamW and a one-cycle schedule, and we kept the best validation epoch.
- **MC:** an MLP (5000→1024→1024, GELU, dropout 0.3) with the same loss and schedule.
- **BL** ("BPD-lite"): this is closer to the paper's design but is a weak stand-in. It is far below BPD, and below ridge on held-out films under raw cosine (0.683 vs 0.691). It reads 20-TR windows (30 s) through a read-in layer for each subject (1000→512), then a shared 4-layer transformer. It trains on the 4 subjects together, with the 4-subject average encoding used half of the time, as in the paper. It uses the CLIP loss for 20 epochs.

**Metric.** We used the paper's latent retrieval score: cosine similarity between predicted and true latents, and one minus the normalized rank of the true latent among the candidates (0.5 = chance). Language is scored on TRs with words. We changed only the candidate pool, using four nested pools:

- **all:** every test TR of the split (the paper's pool);
- **same source:** test TRs from the same show or film;
- **same run:** test TRs from the same run;
- **±45 s:** test TRs from the same run within ±30 TRs.

Narrower pools ask finer questions. In the same-source pool, the decoder must tell moments of the show apart. In the ±45 s pool, it must tell nearby moments of one scene apart.

**Centred cosine.** Raw cosine on uncentred latents penalizes a decoder whose outputs sit near the target mean, as ridge outputs do. Contrastive decoders ignore output length and move away from the mean. We therefore re-scored every saved prediction after subtracting the split's training-target mean from predictions and targets. The centred analysis was added after an independent review and was not pre-registered. We report both metrics.

**Pre-registration.** Each confirmatory test was written down and hashed before we ran it (`files/prereg/`, SHA-256 and UTC time in the `.sha256` files; the UTC stamp there is authoritative, and the approximate times written inside the texts run late):

- **v1:** pool, loss and familiarity hypotheses H1–H6.
- **v2:** the pool hierarchy, H7–H9.
- **v3:** the *Friends* dose, H10–H12.
- **v4:** robustness to model selection and MLP width, H13–H15.
- **v5:** familiar characters on screen, H16–H17.
- **v6:** show versus season, H18–H19.
- **v7:** the character effect as a function of *Friends* dose, H20.
- **v8:** training-seed robustness, H21–H23.
- **v9:** the reviewer's controls: shifted-fMRI sham (H24–H25), planted code (H26), smoothing (H27), ridge refit for language (H28).
- **v10:** scene-level density, H29–H30.
- **v11:** a purely even planted code, H31.
- **v12:** shared versus person-specific signal for the source credit, H32–H33.
- **v13:** a sign-product planted code at increasing strength, H34.
- **v14:** per-run spatial whitening as a remedy, H35–H37.
- **v15:** cross-person transfer of the moment-blind decoder, H38–H39.
- **v16:** same-run contrastive batches as a remedy, H40–H42.
- **v17:** planted codes with same-run batches, H43.
- **v18:** same-run batches for the windowed multi-subject decoder, H44–H45.
- **v19:** frozen replication on untouched splits, a batch-size control, and a short-window BPD-lite, H46–H50.

One pilot (sub-01, ID split #1 and held-out *Wolf*) ran before v1. Its numbers are in `files/results/pilot_sub01.json`. Every v1 test was also computed without these two cells, with the same outcome. Every hypothesis and its outcome is listed below, including the failures.

The pre-registration times are the `date -u` stamps written next to each hash. They are self-recorded, and there is no external timestamp. The approximate times written inside the texts (for example "~22:05") were our own clock estimates. They ran ahead of the real time by between 10 min and about 3 h (v5), so the stamps are authoritative.

**Statistical unit.** There are four people. The 16 subject × split cells, and the 80 film cells, share subjects and training data, so they are not independent. We report the number of subjects (out of 4) for each key sign, and Figure 1 shows s.e.m. over subjects.

**Per-TR scores.** Per-TR retrieval scores for the v1 cells (R, LC and MC; 4 targets; 4 pools), with each TR's CLIP familiarity, are in `files/results/per_tr/`. The pool, H4/H5 and source analyses can be re-checked from them without retraining.

## Results

**Table 1.** Retrieval score (the paper's raw cosine), mean of 4 targets and 4 subjects. ID = 4 in-distribution splits; OOD = 4 held-out films. Scores are computed on the TRs that all four decoders cover.

| decoder | ID, all | ID, same source | ID, same run | ID, ±45 s | OOD, all | OOD, ±45 s |
|---|---|---|---|---|---|---|
| R (ridge) | 0.722 | 0.748 | 0.750 | 0.760 | 0.691 | 0.702 |
| LC (linear, contrastive) | 0.762 | 0.781 | 0.782 | **0.789** | **0.725** | **0.736** |
| MC (MLP, contrastive) | **0.899** | **0.811** | **0.795** | 0.787 | 0.719 | 0.711 |
| BL (windowed, 4 subjects) | 0.832 | 0.771 | 0.747 | 0.720 | 0.683 | 0.655 |

**Table 2.** The same with centred cosine (prediction and target minus the training-target mean).

| decoder | ID, all | ID, same source | ID, same run | ID, ±45 s | OOD, all | OOD, ±45 s |
|---|---|---|---|---|---|---|
| R (ridge) | 0.765 | 0.773 | 0.776 | 0.787 | 0.726 | 0.740 |
| LC (linear, contrastive) | 0.791 | 0.792 | 0.793 | **0.799** | **0.737** | **0.749** |
| MC (MLP, contrastive) | 0.900 | 0.816 | 0.798 | 0.788 | 0.720 | 0.712 |
| BL (windowed, 4 subjects) | **0.914** | **0.834** | **0.807** | 0.771 | 0.736 | 0.701 |

**1. Most of the gain is source identification (H1 ✔, H6 ✔, H24 ✔, H25 ✔, H32 ✘, H33 ✘).** In the paper's pool, MC beats R by +0.176 in distribution: video +0.185, CLIP +0.266, audio +0.124, language +0.129. This is the size of the published gap. With same-source candidates, the gain falls to +0.064, a 63% reduction (predicted ≥ 50%, P = 0.80). The reduction is 65% for video, 64% for CLIP, 77% for audio and 47% for language. BL's gain over ridge falls from +0.110 to +0.023, a 79% reduction (predicted ≥ 50%, P = 0.70). Per subject, the MLP shrink is 60, 64, 65 and 65% (raw) and 65–70% (centred); the BL shrink is 75–84% (raw) and 57–62% (centred). The same-source pool still lets a decoder tell *Friends* episodes and seasons apart. With same-run candidates, 75% of the MLP's gain vanishes (raw; 0.177 → 0.045), or 84% centred (0.135 → 0.022). So, on unwhitened input, 63% is a lower bound.

**Sham control (v9, H24 ✔, H25 ✔).** We trained the decoders exactly as before, but on fMRI shifted by half its length within each training and validation run. Each brain volume then came from the right show and episode but the wrong moment, 4–6 min away. We tested on real data.

- The sham MLP scored 0.766 in the published pool, 0.573 in the same-source pool, 0.503 within runs and 0.501 at ±45 s (Figure 1b; Table 4 adds the shared and residual inputs).
- The sham ridge and linear contrastive decoders scored 0.50 in every pool. This holds by construction: after per-run z-scoring, a linear map of shifted data has no run-level offset to learn. The MLP can learn run-level structure beyond the mean.

So a moment-blind MLP scores 0.766, above ridge trained on real data (0.722). With centred cosine the sham scores 0.770/0.580/0.502 in the published/same-source/same-run pools, against 0.765 for real ridge. Yao et al. (2026, §4.1) ran the same kind of sham in EEG: a contrastive model trained on shifted data came close to the real one, while CCA collapsed to chance. Ours is the fMRI counterpart.

With centred cosine the result is the same. The MC gain falls from +0.135 to +0.043, a 68% reduction. The BL gain falls from +0.149 to +0.061, a 59% reduction. On held-out films MC is then no better than ridge (−0.006).

**Where the credit sits.** Table 3 splits the in-distribution scores by the source of the test moment (BL test TRs; mean of 4 targets).

**Table 3.** Retrieval score in the published pool → same-source pool, by source of the test TR.

| test TRs | metric | R | LC | MC | BL |
|---|---|---|---|---|---|
| *Friends* | raw | 0.809 → 0.765 | 0.832 → 0.798 | 0.890 → 0.850 | 0.860 → 0.809 |
| *Bourne* | raw | 0.547 → 0.702 | 0.616 → 0.739 | 0.920 → 0.730 | 0.814 → 0.689 |
| *Life* | raw | 0.446 → 0.665 | 0.522 → 0.696 | 0.922 → 0.688 | 0.695 → 0.617 |
| *Friends* | centred | 0.788 → 0.786 | 0.808 → 0.810 | 0.890 → 0.855 | 0.900 → 0.880 |
| *Bourne* | centred | 0.706 → 0.742 | 0.743 → 0.751 | 0.925 → 0.734 | 0.948 → 0.751 |
| *Life* | centred | 0.694 → 0.711 | 0.724 → 0.712 | 0.932 → 0.689 | 0.950 → 0.668 |

(*Wolf* and *Hidden Figures* follow the same pattern; all values are in `files/results/revision_tables.json`.)

Two things follow:

- **Raw cosine has a scale artefact for the linear decoders.** Under raw cosine, ridge and LC rank film moments *below* chance in the published pool. Their predictions lie close to the *Friends*-dominated training mean, so film moments lose to *Friends* candidates. Centring removes most of this artefact: ridge on *Bourne* becomes 0.706 → 0.742.
- **The MLP's credit survives centring and is measured on film moments.** The MLP and BL keep a large FULL − SAME drop on film moments under both metrics (MLP 0.925 → 0.734 centred on *Bourne*). On *Friends* moments the drop is small (0.890 → 0.855). In the mixed pool, film moments compete with many *Friends* candidates, so this is where pool composition shows up. The nonlinear decoders identify *which film* a moment comes from. The shared-versus-residual test below shows which signal they use to do it.

With only 2 h of *Friends* in training (dose runs, result 4), the MLP's FULL − SAME drop is already 0.076 raw, against 0.086 at 55 h. With centred cosine it is smaller at 2 h (0.024) and 0.06–0.09 from 8 h. Together with the sham and Table 4, this indicates source identification rather than familiarity with the heavily sampled *Friends* world.

**Shared versus person-specific signal (pre-registered v12; H32 ✘, H33 ✘).** Is source identification carried by the stimulus, or by the recording? For 4 subjects × ID splits #1–2 we retrained the sham MLP and the real MLP. We then fed each one three versions of the test fMRI:

- **OWN:** the person's own data.
- **SHARED:** the mean of the other three people's data for the same episode part. This is stimulus-driven and common to viewers.
- **RESID:** the person's data minus its per-parcel projection on SHARED. This is everything the other viewers do not share, including any session or acquisition signature.

**Table 4.** Retrieval score (raw cosine; mean of 4 targets; 8 subject × split cells) by input version and candidate pool (all / same source / same run).

| decoder | OWN | SHARED | RESID |
|---|---|---|---|
| sham MLP | 0.768 / 0.574 / 0.503 | 0.566 / 0.506 / 0.502 | 0.768 / 0.575 / 0.503 |
| real MLP | 0.901 / 0.815 / 0.798 | 0.753 / 0.734 / 0.734 | 0.873 / 0.773 / 0.753 |

- **Sham MLP.** RESID keeps 100% of its credit in each of the 4 subjects; SHARED keeps 25%.
- **Real MLP.** Its source credit (all − same source) is 0.086 with OWN, 0.100 with RESID and 0.018 with SHARED. Yet SHARED still supports good moment-level decoding (0.734 within runs).
- **How different the inputs are.** RESID is close to OWN: removing the shared projection takes away only about 5% of the variance (inter-subject correlation is about 0.2), and the real MLP keeps 85% of its within-run score above chance on RESID. SHARED is a cross-person, averaged input to a decoder trained on one person, so some loss on it is expected for any signal.
- **Centred cosine** gives the same pattern.

We had predicted the opposite, with P = 0.65 and 0.60.

So the signal that is stimulus-locked and shared across viewers carries moment information but only a quarter of the source information (23–25% per subject; 25–31% centred). The rest sits in the person's own signal, which survives per-run z-scoring. This test cannot say what that signal is. Three readings remain:

- a recording fingerprint (session, scanner set-up or acquisition period);
- a per-person brain state that differs between sources;
- person-specific but reliable responses to each source. Fine-grained individual differences in cortical responses are reliable (Feilong et al. 2018; Han & Bonner 2026).

Our pre-registered reading said that a failure of H32/H33 would mean an acquisition fingerprint. We depart from it, because RESID also contains person-specific stimulus responses.

**The source signal is mostly idiosyncratic to each person (pre-registered v15; H38 ✘, H39 ✔).** We applied each person's moment-blind MLP to the *other* people's test fMRI (ID splits #1–2).

- It kept only 21% of its source credit, measured as score − 0.5 in the published pool (range 16–23% over source person × split, 19–23% per source person; centred 26%): published pool 0.557 against 0.768 on its own person.
- Its within-*Friends* credit vanished (same-source pool 0.503).
- For comparison, the real MLP keeps about 68% of its above-chance score zero-shot on another person (companion calibration analysis, its "unchanged" arm; not reproducible from this package). We had predicted ≥ 50% transfer.

So most of the source signal is not common to the four people. That argues against an acquisition effect expressed alike across people (for example the shared hearing-protection change) or a common state. A shared acquisition change that is expressed in different parcels for each person would also fail to transfer, so it is not excluded. This result is consistent with Table 4 rather than independent of it: SHARED is the mean of the same three people's fMRI, fed to the same sham model. Under the same definition (score − 0.5), Table 4's shared input keeps about 25%.

**Two exploratory checks, not decisive** (details in `files/results/session_distance*.json`).

- **Scanning-session distance.** For each *Friends* test chunk, we compared the moment-blind MLP's mean prediction with the mean true latent of each *Friends* training chunk. Similarity falls with the distance in scanning sessions (Spearman ρ = −0.69). Episodes were scanned in order, so session distance is also story distance, and content similarity itself falls with session distance (ρ = −0.38). With season distance *and* content similarity (the cosine between the two chunks' mean true latents) partialled out, session distance still predicts the sham output. The partial ρ is −0.146; 22/24 test chunks are negative, with a chunk-bootstrap 95% CI of [−0.20, −0.10], and all 4 subjects are negative. Content proximity that mean latents do not capture remains possible. Gradual neural drift over months (Roth & Merriam 2023) is another alternative to an acquisition fingerprint.
- **The hearing-protection change: no specific step.** CNeuroMod documents one change of acquisition set-up in these data (CNeuroMod MRI documentation). Movie10 and *Friends* seasons 1–4 used a first custom hearing-protection set-up, and seasons 5–6 a second; the change also altered sound delivery. We took pairs of chunks one season apart and adjusted the sham output's similarity for content similarity. Pairs crossing s4/s5 were lower (0.028) than the average of other pairs, but the interior boundaries s2/s3 (0.014) and s3/s4 (0.027) are as low, where nothing changed. So the dip is not specific to the set-up change (placebo boundaries in `files/results/session_distance_v2.json`).

The session-distance gradient is also what slow drift of responses over months would produce (Roth & Merriam 2023). Neither check separates a recording fingerprint from person-specific responses or drift.

BPD's App. J session control addresses shared sessions between training and test runs, not these source-level fingerprints.

**Whitening each run is only a partial remedy (pre-registered v14; H35 ✘, H36 ✔, H37 ✘).** If the shortcut lives in run-level covariance structure, whitening each run's parcel covariance before decoding should remove it. We used shrinkage ZCA, C = 0.5·S + 0.5·I, on every run (4 subjects × ID splits #1–2).

- **Moment-blind MLP:** its credit fell by only 29% (all / same source / same run: 0.768 / 0.574 / 0.503 → 0.690 / 0.512 / 0.500). The within-*Friends* part almost vanished; most of the cross-source part remained.
- **Real MLP:** its within-run score *rose* (0.798 → 0.812). Its lead over LC within runs grew from +0.013 to +0.029 (8/8 subject × split cells), because LC did not change (0.785 → 0.784).
- **Share of the gain that is source:** with whitening, 53% of the MLP's gain over ridge vanishes with same-source candidates and 55% with same-run candidates (unwhitened: 63% and 75%). The sham's cross-source credit (all − same source) survives whitening at 92%.
- The whitening is partial (shrinkage ZCA, C = 0.5·S + 0.5·I), so some run-level covariance remains.
- **Gain over ridge:** in the published pool it fell by only 18% (0.175 → 0.144).

Whitening helps (a post hoc reading; the pre-registered remedy criteria H35 and H37 failed), but it does not remove the shortcut. Result 13 does.

**2. With standard training, the loss gives a smaller, transferable part and the nonlinearity does not transfer (H2 ✔ weakly, H3 ✔).** In the paper's metric, LC − R is about +0.03 to +0.04 in every pool, in and out of distribution (Figure 1a, first bar; Table 1). With centred cosine it is smaller: +0.019 in distribution (same source), +0.013 at ±45 s, and +0.011 on held-out films. It is positive in 16/16 cells in each case, but on held-out films it comes mainly from language (+0.047; video +0.009, CLIP −0.005, audio −0.005). The language gain is not an artefact of ridge being fitted on silent TRs. Refitting ridge on TRs with words only left it unchanged (0.705 → 0.706; LC − R +0.046, 16/16 cells; v9, H28 ✔).

On held-out films, LC is at least as good as MC: +0.006 raw (LC higher in 13 of 16 cells) and +0.018 centred. The MLP's extra gain over LC is +0.031 in distribution (same-source pool, 16/16 cells) and −0.006 on held-out films. This agrees with Ciferri et al. (2026), who found linear contrastive decoders at or above MLPs on images, sentences and music.

**3. With standard training, a small moment-level gain exists for *Friends* only (H7–H9 ✘; exploratory by-source analysis).** As candidates get closer in time, MC − LC in distribution goes from +0.137 to +0.031 to +0.013 to −0.002 (Figure 1a, c).

The pre-registered cut-offs for this decline were all missed: H7 predicted ≤ 0.010 and got 0.013; H8 predicted ≤ 0.02 and got 0.024; H9 predicted < 0.01 and got 0.023. Our pre-registered reading of this outcome was that "the residual is moment-level and in-distribution-specific", and the by-source analysis supports that for *Friends*. The by-source analysis was labelled descriptive in v2, so it is exploratory. Its film result was later confirmed as pre-registered tests H14 and H22.

Split by source, the picture is simple:

- **On *Friends* chunks:** MC − LC is +0.052 (same source), +0.024 (same run) and +0.009 (±45 s; 15/16 cells > 0; per subject +0.005, +0.011, +0.011, +0.010). With centred cosine: +0.016 (same run) and 0.000 (±45 s; 8/16). The ±45 s *Friends* gain comes from audio (+0.013, 16/16 cells) and language (+0.021, 16/16), not video (V-JEPA −0.003, 5/16; CLIP +0.005, 13/16).
- **On film chunks:** at ±45 s, MC is below LC in every cell, whether the film's other chunks were in training or not. In-distribution film chunks: *Bourne* −0.024, *Wolf* −0.032, *Life* −0.016, *Figures* −0.020, each 0/16 cells > 0. Held-out films: −0.018 to −0.032. With centred cosine, film chunks are below LC at ±45 s in 80/80 cells (−0.029 to −0.038 for in-distribution film chunks). Per subject, the mean film value is −0.020 to −0.025, negative in 4/4 subjects. Per target, the MLP beats LC on film cells only rarely: 8/80 (V-JEPA), 12/80 (CLIP), 8/80 (CLAP) and 4/76 (language).

The same-source pool is not a fair comparison between *Friends* and films. In an in-distribution split each film has one test chunk, so its same-source pool is a single run, while *Friends* has six chunks. Comparisons between *Friends* and films should therefore use the same-run pool.

In-distribution film chunks behave like held-out films. For these decoders, what decides the moment-level comparison is the source of the test moment, not whether the test is labelled in distribution.

**4. More data helps the MLP everywhere; the *Friends* margin saturates early (H10 ✔, H11 ✘, H12 ✘).** We kept the films (≈8 h) and trained with 2, 8, 24 or 55 h of *Friends* (ID splits #1–2).

- **Pre-registered same-source pool:** MC − LC on *Friends* rose from −0.043 to −0.017 to +0.027 to +0.052. This was predicted to be monotonic and ≤ +0.01 at 2 h (H10 ✔).
- **Film chunks:** MC − LC also rose, from −0.057 to −0.001. We had predicted that it would not (H11 ✘). Our pre-registered reading of this outcome is generic data hunger of the MLP.
- **Loss gain:** LC − R also grew with data (H12 ✘).
- **Matched pools:** with same-run candidates for both *Friends* and films, MC − LC on *Friends* was −0.045, −0.021, +0.014 and +0.022. On films it was −0.057, −0.042, −0.005 and −0.001. The *Friends*-specific margin (+0.012, +0.021, +0.019, +0.023) was present by 8 h and did not grow afterwards. With centred cosine the margins were +0.013, +0.028, +0.031 and +0.031.

The growth with dose is therefore mostly generic data hunger, as the pre-registered rule for an H11 failure stated. The *Friends*-specific part is a constant margin of about +0.02 to +0.03 within runs, already present at 8 h. The "*Friends*-minus-film" margin was not pre-registered; it is exploratory.

**5. Familiarity of single moments: no effect within *Friends*, a clear gradient within new films (H4 ✘, H5 ✘; within-film analysis exploratory).** We scored each test TR by how close its CLIP latent is to its 20 nearest training latents. Within *Friends* this score did not predict MC − LC (Spearman ρ between −0.016 and +0.006 in the 4 subjects). Matching held-out films to the in-distribution familiarity distribution closed only 29% of the in-/out-of-distribution gap; we had predicted ≥ 50%. One pattern points the other way. On held-out films, MC − LC rose steeply with familiarity, from −0.044 in the least familiar quintile to +0.073 in the most familiar (1,120 subject-TRs). These quintiles mix films, so we checked the gradient within each film, with quintiles inside each film and the same-run pool:

- Spearman ρ between familiarity and MC − LC is 0.08–0.20, positive in 16/16 subject × film cells.
- Mean MC − LC rises from about −0.04 in the least familiar quintile to +0.01 to +0.04 in the most familiar.

So on new films, the MLP's deficit against LC sits on moments that look unlike its training data. This fits the planted-code result (result 9): with a code that is the same for every stimulus, the MLP is still worse than LC on the held-out film, which points to a learned output prior.

Within *Friends* there is no such gradient. Cluster density (result 6, v10) gives the opposite sign. We therefore have no single familiarity account. The clearest statement is the one above: the MLP's out-of-distribution deficit is concentrated on unfamiliar-looking moments.

**6. Familiar characters on screen (H16 ✔, H17 ✔, H20 ✘).** We labelled each *Friends* test TR from its stored CLIP frame embedding, with zero-shot prompts for the six main actors against "an unknown person" and "a place with no people".

- Main character on screen: 36,712 subject-TRs.
- No main character: 524 subject-TRs (131 unique TRs).

Within runs, MC − LC was +0.024 when a main character was on screen and +0.006 when none was. The difference was positive in all 4 subjects, with a chunk-cluster bootstrap 95% CI of [+0.003, +0.036]. The contrastive-loss gain did not depend on it (LC − R 0.032 vs 0.028; CI [−0.009, +0.020]).

So the small moment-level nonlinear gain that remains on *Friends* sits mostly where the familiar characters are. This bears on the original question, but the comparison set is small (131 unique TRs without a main character). An exploratory split of the moments without a main character is sharper still. When CLIP's top label is "an unknown person" (73 unique TRs), MC − LC is −0.005, the same as on films, while LC − R stays normal (+0.037). Main cast minus unknown person is +0.028, with a CI of [+0.009, +0.050]. Moments with no people give +0.019. The gain tracks familiar faces, not faces as such. These labels are zero-shot and few, so treat this split as a lead. The labels come from the CLIP latent that is itself one of the scored targets, so rare labels also mark unusual targets. The NONE moments are concentrated: one chunk (s05e22b) supplies 100 of the 524. In splits 1 and 2 alone the difference is only +0.014 and +0.004, so it rests mostly on splits 3 and 4.

A pre-registered follow-up (v7, H20 ✘) changes how to read this. We predicted that the main-cast-minus-other gap would *grow* with the hours of *Friends* in training. It shrank instead: +0.091 at 2 h, +0.055 at 8 h, +0.022 at 24 h and +0.007 at 55 h (ID splits #1–2). With little data, the MLP was much worse than LC on moments without the main cast (−0.134; unknown person −0.182) than on main-cast moments (−0.043). The main cast appears in every episode, so even 2 h make them frequent. What the dose changes is how much rare content (unfamiliar people, empty scenes) the decoder has seen.

We first read this as "the MLP does best on content that is frequent in training". A pre-registered test at scene grain rejects that reading (v10, H29 ✘, H30 ✘). We clustered the training CLIP latents (k-means, 200 clusters) and asked whether test moments in well-populated clusters got a larger MLP edge. They got a *smaller* one: Spearman ρ between −0.01 and −0.04 within *Friends* and between −0.06 and −0.08 on held-out films, negative in all 4 subjects. So the character effect stands as measured, but we have no general account of which moments the MLP gains on.

**7. The show, not the season (H18 ✔, H19 ✔).** We removed all of *Friends* season 6 (about 9 h) from training and scored the season-6 test chunks of ID splits #1–4.

- The MLP's within-run edge over LC on season 6 did not shrink: +0.026, against +0.018 with season 6 in training (16/16 cells > 0).
- The MLP's score on season 6 barely changed (0.822 → 0.820).
- On seasons 1–5 the edge was unchanged (+0.0245 → +0.0260).

A decoder that never saw an episode of a season decodes it as if in distribution. What it has learned is the show (its characters and sets), not particular episodes. This test had limited power, though. Result 4 shows that the margin is flat above 8 h of *Friends*, so removing 9 of 55 h was not expected to change much unless episodes mattered.

**8. Robustness (H13 ✔, H14 ✔, H15 ✘, H21–H23 ✔).** We changed how the MLP was trained and selected:

- best epoch chosen by retrieval among *same-run* validation TRs, rather than among a mixed-source validation pool;
- a wider, more regularized MLP (2048 units, dropout 0.5).

Neither change altered anything. Training seeds do not matter either (pre-registered v8, H21–H23 ✔). With 3 seeds on ID split #1 and *Wolf*, the shrink was 64% for each seed, and the MLP was below LC at ±45 s in 100% of film cells for each seed. The seed-to-seed SD of MC − LC at ±45 s was 0.0015. The gain still fell by 64% and 63% in the same-source pool. At ±45 s the MLP was still below LC in 97% and 100% of the 80 film cells, and above it by only +0.010 and +0.012 on *Friends*.

**9. Planted codes under standard training (v9 H26 ✘, v11 H31 ✘, v13 H34 ✘; see result 13 for same-run batches).** We asked whether the moment-level test can detect a nonlinear code when one exists. We built synthetic fMRI for sub-01 and sub-02 (ID split #1 and *Wolf*):

- **Noise:** real fMRI of the same person from a different run, which keeps real noise and autocorrelation but carries no stimulus information.
- **Signal:** a haemodynamically delayed parcel pattern of the true stimulus latents, either linear, P·(A y), or quadratic, P·((A y) ⊙ (B y)).
- **Strength:** at two levels, β = 0.3 and β = 1.0.

Results:

- **Linear code:** the MLP was slightly below LC at ±45 s (−0.006 and −0.005), as expected.
- **Quadratic code:** the MLP beat LC by +0.015 at β = 0.3, but *not* at β = 1.0 (−0.010; in distribution −0.003, *Wolf* −0.018). We had predicted ≥ +0.02.

A second pre-registered test (v11, H31 ✘) planted an even code of within-run variation, P·|A ỹ|, at β = 1 and β = 3. The linear contrastive decoder still read it well: 0.67–0.68 at ±45 s, averaged over the in-distribution and *Wolf* splits; the v11 prediction of ≤ 0.56 referred to this score. Real latent distributions are skewed, so even such a code stays largely linearly readable. The MLP was again slightly below LC (−0.007 and −0.011).

A third test (v13, H34 ✘) planted a code built from products of signs of two within-run-median-centred projections. In the runs, ridge read it at 0.585 at ±45 s on CLIP (β = 3), against 0.907 for the linear code at β = 1; an interactive CPU check before the runs gave similar values (0.62 vs 0.96) and is not shipped. The MLP never beat LC at ±45 s: −0.011, −0.015 and −0.016 at β = 1, 3 and 10, with LC at 0.608, 0.622 and 0.625.

As reviewer B pointed out, this code is an even function of the within-run-centred latents. With symmetric latents no decoder could rank the true moment above chance, and with skewed latents only the skew is readable, which a linear decoder reads as well. LC barely moved from β = 3 to 10. H34 therefore tells us nothing about MLP sensitivity; only H26 and H31 do.

So, by H26 and H31, these MLPs *trained with standard batches* do not reliably recover a planted nonlinear code at the moment level; result 13 shows that with same-run batches the MLP recovers the quadratic code and partly the even code; neither test includes a decoder shown to recover the code, so this bounds these MLPs with this recipe. "MLP ≤ LC at ±45 s" describes what the decoders gain; it is not evidence that the brain's moment-level code is linear. The synthetic data also show something else. Even when the planted code is the same for every stimulus, the MLP falls below LC on the held-out film. Its out-of-distribution deficit is therefore a property of the decoder (a learned output prior), not of a different brain code for films.

**10. Smoothing (v9, H27 ✔).** MLP predictions change more slowly than LC's: the cosine between consecutive-TR predictions is 0.80 against 0.75, compared with 0.67 for ridge and 0.53 for the true latents. However, excluding candidates within ±3 TRs from the ±45 s pool leaves the result unchanged: the MLP is below LC in 80/80 film cells.

**11. Without the documentary.** Removing the nature documentary (*Life*) from queries and candidates does not change the picture. The gain over ridge falls from +0.158 (all) to +0.068 (same source), so 57% still vanishes. Show discrimination is not only "documentary versus sitcom".

**12. Signal quality.** Mean parcel inter-subject correlation (each person against the mean of the other three) is 0.204–0.220 across *Friends* seasons. For the films it is 0.208 (*Wolf*), 0.202 (*Hidden Figures*), 0.168 (*Bourne*) and 0.154 (*Life*); one *Friends* s04 run with a constant parcel is excluded. So the drop on *Wolf* and *Hidden Figures* is not a signal-quality effect, but weaker stimulus-locked responses may contribute for *Bourne* and *Life*.

**13. The remedy: contrastive batches from one run (pre-registered v16, H40 ✔, H41 ✔, H42 ✔; v17, H43 ✘ on one threshold).** With standard training, each contrastive batch mixes runs and sources, so identifying the source lowers the loss. We changed the batch composition: every batch was drawn from a single training run (up to 256 TRs). This also changed batch size, step count and model selection (Methods); v19 controls for these. We retrained LC, the MLP and the moment-blind MLP this way, on plain and on per-run-whitened input, for 4 subjects × ID splits #1–2 and held-out *Wolf*. Ridge is unchanged.

**Table 5.** Retrieval score (raw cosine; mean of 4 targets and 4 subjects; centred cosine in brackets). Standard → same-run batches.

| | ID, all | ID, same run | ID, ±45 s | *Wolf*, same run | *Wolf*, ±45 s |
|---|---|---|---|---|---|
| ridge | 0.726 | 0.753 | 0.763 | 0.719 | 0.730 |
| LC | 0.764 → 0.759 | 0.785 → 0.781 | 0.791 → 0.787 | 0.751 → 0.746 | 0.759 → 0.755 |
| MLP | 0.901 → 0.808 | 0.798 → **0.819** | 0.789 → **0.812** | 0.735 → **0.773** | 0.727 → **0.765** |
| MLP − LC | +0.137 → +0.048 | +0.013 → +0.038 (+0.035) | −0.002 → +0.024 (+0.020) | −0.016 → +0.027 (+0.024) | −0.032 → +0.010 (+0.006) |

- **The shortcut is gone (H40 ✔).** The moment-blind MLP trained with same-run batches scores 0.494 in the published pool (centred 0.492), against 0.768 with standard batches.
- **The pooled gain halves (H42 ✔).** The MLP's gain over ridge in the published pool falls from 0.175 to 0.082 (centred 0.134 → 0.048).
- **The nonlinear gain appears (H41 ✔).** H41 was pre-registered on whitened input. There, within runs, the MLP beats LC in 4/4 subjects in distribution (+0.031) and on the held-out film (+0.019); centred +0.018 and +0.010. On plain input, the secondary condition, the leads are +0.038 and +0.027. At ±45 s the plain same-run MLP leads in 4/4 subjects in both settings. Whitened, centred *Wolf* at ±45 s is slightly below LC (−0.003, 0/4).
- **Whitening alone already gave most of the in-distribution within-run gain.** With standard batches on whitened input (v14, known before v16), MLP − LC within runs was +0.029 in distribution, against +0.031 with same-run batches. Whitening did this while leaving the cross-source shortcut 92% intact. So within-source run-level structure, rather than cross-source identification as such, may be what suppresses the in-distribution within-run gain. We did not run the whitened-standard comparison on *Wolf*. The evidence that same-run batches themselves reveal the gain is the plain-input contrast: +0.013 → +0.038 in distribution and −0.016 → +0.027 on *Wolf*.
- **Planted codes: the quadratic code is recovered; the even code only partly (v17, H43 ✘).** With same-run batches, the MLP's lead over LC at ±45 s on the planted codes turned from −0.010 to +0.017 (quadratic, 4/4 cells) and from −0.011 to +0.008 (even code, 4/4). The linear control stayed at −0.005. We had pre-registered ≥ +0.01 for both nonlinear codes, so H43 fails on the even code. The synthetic noise comes from real runs and carries the same run-level structure, which may explain why standard training failed there too.

**The windowed decoder (pre-registered v18; H44 ✔, H45 ✘).** We retrained BPD-lite with same-run batches (ID #1–2 and *Wolf*). For this decoder, every batch holds up to 64 windows from one episode part. Averaged (4-subject) batches use the same part for all subjects. Model selection is by within-run validation retrieval. Windows are still sampled with replacement only in standard batches. Training windows start every min(7, W) TRs. So 20-TR windows overlap: each TR appears in about 2.9 (20/7) windows of a same-run batch, and those copies of the same target act as InfoNCE negatives. With W = 5 the stride is 5 and windows do not overlap.

- Its source credit in the mixed in-distribution pool largely vanished (all − same source: raw 0.057 → −0.030; centred 0.081 → 0.016, still positive in 8/8 cells). The negative raw value reflects the raw-cosine artefact described in result 1.
- Its within-run scores rose: in distribution 0.750 → 0.766, and on *Wolf* 0.714 → 0.741. The *Wolf* gain of +0.027 is just short of the pre-registered +0.03.
- It still stayed below LC within runs (in distribution −0.018, *Wolf* −0.010; at ±45 s −0.047 and −0.048, 0/4 subjects). This is consistent with its 30-s window smoothing its predictions in time, which we did not test directly. Its score drops from within-run to ±45 s candidates by about 0.02–0.03 before and after the remedy (in distribution 0.750 → 0.722 and 0.766 → 0.744), whereas LC's *rises* by 0.006–0.008 (0.785 → 0.791).
- The remedy has a cost for this decoder: its score in the published in-distribution pool falls from 0.833 to 0.738, below LC's 0.763, because the source credit is gone. On *Wolf*'s full pool it rises from 0.725 to 0.751.

So the remedy removes the shortcut in both architectures. The moment-level nonlinear win is shown for the MLP only.

**Frozen replication and controls (pre-registered v19).** We froze the recipe and ran three tests.

1. **Untouched splits (H46 ✔, H47 ✔).** ID splits #3–4 and the three films not used so far (*Bourne*, *Hidden Figures*, *Life*), 4 subjects.
   - Within runs, the MLP beat LC in 12/12 held-out-film cells (+0.030; centred +0.023) and 8/8 in-distribution cells (+0.036; centred +0.032).
   - At ±45 s it did so in 12/12 (+0.018) and 8/8 (+0.022).
   - The moment-blind MLP with same-run batches scored 0.495 in the mixed pool.
2. **Batch-size control (H48 ✔, H49 ✔).** We used random cross-run batches of 222 TRs, the mean same-run batch size, with the same step count and within-run model selection, for LC, the MLP and the moment-blind MLP (ID #1–2 and *Wolf*).
   - MLP − LC within runs was +0.004 in distribution (7/8 cells) and −0.032 on *Wolf* (0/4), a loss, against +0.038 and +0.027 with same-run batches.
   - The moment-blind MLP still scored 0.738 in the mixed pool.
   - So the remedy works through batch composition, not batch size, step count or selection.
3. **Short-window BPD-lite (H50 ✘ under raw cosine).** With 5-TR windows and same-run batches, BPD-lite was below the same-run LC within runs under raw cosine (−0.023 in distribution, 0/8 cells; −0.015 on *Wolf*, 0/4). It was *above* it under centred cosine (+0.029, 8/8; +0.027, 4/4), a post hoc metric for H50. Its raw-cosine deficit is consistent with output offset and scale, the artefact of result 1. The 20-TR decoder (v18) was also below LC under raw cosine, and we did not compute a centred within-run score for it, so these runs do not show an effect of window length.

So the standard contrastive recipe teaches a small MLP to identify the source from person-specific run-level signal. That shortcut dominates the pooled score. The missing moment-level gain under standard training is consistent with the shortcut competing with moment-level decoding. With it removed from the loss, the MLP has a smaller, honest pooled gain and a moment-level nonlinear gain that holds on new films. A second reading also fits: same-run negatives are hard negatives (close in time and content), and training against them may help whether or not a shortcut is removed. Our tests do not separate the two readings, and per-run whitening with standard batches, which left the shortcut 92% intact, already gave +0.029 in distribution. Same-run batching is the movie-decoding analogue of using hard negatives from the same domain, and the same principle as NeuroSync-Bench's same-run negative mask. Zebra (2025) used an adversarial head to remove subject identity; we did not test that alternative.

## What this means

**The practical recommendation is a training change.** Drawing contrastive negatives from the same run removed the shortcut and revealed moment-level nonlinear gains in the MLP (result 13), as NeuroSync-Bench found same-run negatives decisive for EEG–fMRI encoders. It costs nothing and should be tried on larger decoders.

**For decoders of the size we tested** (per-subject MLPs and a small windowed transformer on parcel data), an in-distribution nonlinear-over-linear gain in a mixed-source pool is mostly source identification, carried by signal that other viewers do not share. This may be a recording fingerprint, person-specific responses to each source, or both. A linear decoder trained with the same contrastive loss is the right baseline; ridge in raw cosine is a weak one.

**For BPD,** our results do not transfer directly. An earlier draft predicted that more than half of BPD's in-distribution gain over its linear decoders would vanish with same-source candidates. We withdraw that prediction. BPD's joint retrieval stays at 0.98 within a run. For half of its gain over ridge to vanish, its ridge would have to rise by roughly 0.08–0.10 in the narrower pool; ours rises by 0.026–0.038. What remains testable on BPD's saved outputs is how much its gain *over its linear decoders* changes in same-source and same-run pools, and whether a linear readout with its loss matches it on held-out films.

**For movie decoding in general,** the evidence now comes from two datasets:

- On *new* moments, the nonlinear-over-ridge lead shrinks by more than half with same-source or same-movie negatives, while ridge rises. This holds here and in SIM's new-scene experiments.
- On moments seen in training, strong decoders keep their lead within a movie (SIM Experiment 1; Yao et al.).

We therefore recommend, for any retrieval claim:

1. Report same-source and same-run candidate pools.
2. Use a linear decoder with the same loss as the baseline.
3. Report centred cosine.
4. Include a shifted-fMRI sham, which prices the source credit, and a shared-versus-residual test, which shows whether that credit is carried by stimulus-locked signal shared across viewers.
5. State whether the test moments or scenes were seen in training.

## Limitations

- **The remedy was tested on our small decoders only,** on 4 subjects; together with v16, the frozen replication covers all four films and all four in-distribution splits.
- **Decoder strength (most important).** Our decoders are far weaker than BPD (held-out film: MLP 0.72 against BPD 0.82–0.94), and BPD keeps 0.98 joint retrieval within runs. The decomposition holds for our decoders and may not hold for strong pretrained decoders.
- We used Schaefer-1000 parcels, not the fsLR grayordinates and Universal Brain Model encoder of the published decoder. Our latent targets also differ (V-JEPA 2 rather than 2.1, pooled CLIP, a 7B rather than 30B language model). Our nonlinear decoders (MLP, a small windowed transformer) are much smaller than the published one.
- The conclusions are about decoder classes on this dataset, not about the published weights. Pretraining on large fMRI corpora could change how much a nonlinear model gains at the moment level.
- There are four subjects. The dose experiment used 2 of the 4 in-distribution splits.
- We test retrieval of latents only, not generated videos, sounds or text.
- **What the source signal is.** The source credit sits in signal not shared across viewers (result 1, Table 4). Our tests cannot separate a recording fingerprint, a per-person state, and person-specific responses to each source. The exploratory session-distance and hearing-protection checks are not decisive (the hearing-protection dip fails a placebo). Separating them needs data in which sources are interleaved within sessions (for example HCP 7T movie runs, which mix clips from several films), or repeated viewings in distant sessions.
- The centred-cosine analysis (Table 2) was added after an independent review and was not pre-registered. This includes the centred comparison of the 5-TR windowed decoder with LC (H50).
- With standard training our MLPs did not recover planted nonlinear codes at the moment level (result 9). With same-run batches they recovered the quadratic code and partly the even code (result 13; H43 ✘ on the even code). Moment-level comparisons bound what a given decoder and recipe gain, not the information in the brain signal.

## Reproduce

Code is in `files/code/`; the hashed pre-registrations are in `files/prereg/`; per-cell results are in `files/results/`. To reproduce, follow these steps.

1. Install the data with `datalad install -r -s https://github.com/courtois-neuromod/algonauts_2025.competitors.git`, then `datalad get fmri stimuli/transcripts`. The movies come through the same dataset; see `movie_urls.json` for the HTTP paths used.
2. Extract the stimulus features with `modal_features.py` and `modal_lang.py` (GPU, about $13 on Modal A10G).
3. Prepare the language targets: the language PCA is computed in `bpdlib.py`, with the basis saved in `files/results/lang_pca.npz`.
4. Run the decoders: `q0_run.py <sub> id <1-4>` or `q0_run.py <sub> ood <film>`. Add the Friends hours as an extra argument for the dose test, or `robust` for v4. Run `run_bpdlite.py id <k>` for BL.
5. Run the analyses: `q0_analyze.py` (v1), `q0_pools.py` and `q0_pools_bysrc.py` (v2), `q0_dose.py` (v3), `q0_rob.py` (v4), `q0_bl.py` (H6), `q0_chars.py` (v5), `q0_nos6.py` (v6), `q0_chars_dose.py` (v7), `q0_seeds.py` (v8), `q0_ctrl.py`, `q0_smooth.py` and `q0_ridgelang.py` (v9), `q0_density.py` (v10), `rescore_centered.py` (centred cosine), and, for the formal-review revision, `revision_tables.py` (per-source and per-subject tables), `revision_dose_h5.py` (source credit by dose; familiarity within films) and `export_per_tr.py` (per-TR scores). Later rounds: `acq_split.py <sub> <split>` (v12, Table 4; outputs in `results/acq/`), `sham_centred.py` (sham under centred cosine), `q0_whiten.py` (v14), `q0_chars_boot.py` (the character bootstrap CIs), `sham_xperson.py <sub> <split>` (v15; outputs in `results/xp/`) and `session_distance.py` / `session_distance_v2.py` (exploratory; these need the sham predictions, which are not shipped because of their size). `q0_samerun.py` (v16; `q0_run.py ... samerun [whiten] [sham]`), `q0_whiten_bysrc.py` (whitening by source), `q0_synth_sr.py` (v17), `run_bpdlite.py <kind> <split> 20 samerun` and `q0_bl_sr.py` (v18). For v19: `q0_run.py <sub> id <3|4> samerun`, `q0_run.py <sub> id <3|4> samerun sham`, `q0_run.py <sub> ood <bourne|figures|life> samerun`, `q0_run.py <sub> id <1|2> bs=222 [sham]`, `q0_run.py <sub> ood wolf bs=222`, `run_bpdlite.py <kind> <split> 20 samerun W=5`, then `q0_v19.py` and `bl_sr_centred.py`. Then make the figure with `make_figure.py`. The `q0_run.py` options are: Friends hours, `robust`, `nos6`, `seed=N`, `sham`, `synth=KIND:beta`, `ridgelang`, `whiten`, `samerun` and `bs=N`; `run_bpdlite.py` takes `samerun` and `W=N`. The shipped `decoders.py` differs slightly from the version that produced results 1–12 in its standard-batch path: the one-cycle schedule now has a 5% step margin, and the language term is skipped in batches with fewer than 4 word TRs. Rerunning results 1–12 with it may therefore change scores slightly.

The total GPU cost of all runs in this study (including the companion calibration work) was about $49. More details are in `files/HANDOFF.md`.

## Tools and models

- Analysis and writing: the Claude Code agent (model `claude-opus-5-5`).
- Compute: Modal (A10G GPUs, CPU containers).
- Software: PyTorch 2.6, scikit-learn, SciPy, NumPy, h5py, DataLad.
- Feature models: `facebook/vjepa2-vitl-fpc64-256`, `openai/clip-vit-large-patch14`, `laion/clap-htsat-fused`, `Qwen/Qwen2.5-7B`.

## References

- Careil M., Raugel J., et al. (2026). *Brain Perception Decoder: Reconstructing long-form videos, sounds and language from fMRI.* Meta FAIR. github.com/facebookresearch/brain-perception-decoder
- Gifford A.T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
- Boyle J. et al. (2023). The Courtois NeuroMod project: quality assessment of the initial data release (2020). CCN.
- Ciferri M., Ferrante M., Toschi N. (2026). Retrieval-based brain decoding by alignment, not complexity. arXiv:2606.19081.
- Shirakawa K. et al. (2024/2025). Spurious reconstruction from brain activity. arXiv:2405.10078.
- Yao Y., Geirnaert S., Bertrand A. (2026). Temporal contrastive alignment of EEG and naturalistic video only beats linear decoding on in-sample stimuli. arXiv:2611.26258.
- Schaefer A. et al. (2018). Local-global parcellation of the human cerebral cortex. Cerebral Cortex 28:3095.
- Dahan S. et al. (2025). SIM: Surface-based fMRI analysis for inter-subject multimodal decoding from movie-watching experiments. ICLR; arXiv:2501.16471 (intra- vs inter-movie retrieval pools).
- Défossez A., Caucheteux C., Rapin J., Kabeli O., King J.-R. (2023). Decoding speech perception from non-invasive brain recordings. Nature Machine Intelligence 5:1097–1107.
- Benchetrit Y., Banville H., King J.-R. (2024). Brain decoding: toward real-time reconstruction of visual perception. ICLR; arXiv:2310.19812.
- Gulati P., Nemenman I. (2026). Contrast encodes inductive bias: separating slow noise from dynamics in predictive representation learning. NeurIPS 2026; arXiv:2606.07770.
- Kim D., Oh G., Chung H., Kim B.-H. (2026). NeuroSync-Bench: a leakage-aware benchmark for simultaneous EEG-fMRI representation learning. arXiv:2612.10634.
- Zech J.R., Badgeley M.A., Liu M., Costa A.B., Titano J.J., Oermann E.K. (2018). Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs: a cross-sectional study. PLoS Medicine 15:e1002683.
- DeGrave A.J., Janizek J.D., Lee S.-I. (2021). AI for radiographic COVID-19 detection selects shortcuts over signal. Nature Machine Intelligence 3:610–619.
- Geirhos R., Jacobsen J.-H., Michaelis C., Zemel R., Brendel W., Bethge M., Wichmann F.A. (2020). Shortcut learning in deep neural networks. Nature Machine Intelligence 2:665–673.
- Hasson U., Nir Y., Levy I., Fuhrmann G., Malach R. (2004). Intersubject synchronization of cortical activity during natural vision. Science 303:1634–1640.
- Nastase S.A., Gazzola V., Hasson U., Keysers C. (2019). Measuring shared responses across subjects using intersubject correlation. Social Cognitive and Affective Neuroscience 14:667–685.
- Han & Bonner (2026). Current Biology 36:723; arXiv:2505.12653 (reported by the reviewers to show high-dimensional idiosyncratic responses in naturalistic viewing; not read by us).
- Feilong M., Nastase S.A., Guntupalli J.S., Haxby J.V. (2018). Reliable individual differences in fine-grained cortical functional architecture. NeuroImage 183:375–386.
- Roth Z.N., Merriam E.P. (2023). Representations in human primary visual cortex drift over time. Nature Communications 14:4422.
- Courtois NeuroMod documentation, MRI: hearing protection set-ups (docs.cneuromod.ca/contents/mri.html; accessed 2026-12-11).
- Li R., Johansen J.S., Ahmed H., Ilyevsky T.V., Wilbur R.B., Bharadwaj H.M., Siskind J.M. (2021). The perils and pitfalls of block design for EEG classification experiments. IEEE TPAMI 43:316–333; arXiv:2012.03849.
- Zebra (2025). arXiv:2510.27128 (adversarial removal of subject identity in brain decoding; cited by the check-in reviewer, not read in full).
- Nozari E. et al. (2024). Macroscopic resting-state brain dynamics are best described by linear models. Nature Biomedical Engineering 8:68–84.
