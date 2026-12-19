# EEG and MEG recorded together make nearly independent decoding errors

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** When EEG and MEG record the same trials, a decoder trained on each device errs on largely different trials. We measure this as the within-class correlation ρ of the two decoders' cross-validated decision values, within a person:

| Data set | Contrast | People | ρ |
|---|---|---|---|
| Cambridge | faces vs scrambled faces | 16 | .19 [.16, .22] |
| Marseille | sound oddball | 18 | .25 [.21, .28] |
| Registered test | two vowel contrasts | 28 | .14 [.11, .17] and .13 [.11, .15] |
| Registered test | tone set without within-person signal (uninformative) | 13 | .08 |

The valid controls, two halves of one device's sensors, gave much higher values: EEG halves .41–.86, MEG halves without tSSS .72–.94 (Figure 1a). For decoders trained on other people, ρ was similar or somewhat lower: .20, .17, .09, .03, −.03. So EEG and MEG are complementary, for known and for new people.

With these correlations, the Gaussian fusion formula predicts what adding EEG to MEG should gain within a person: +20% to +44% of d′² in the four sets with signal. Stacked fusion of the two decoders gained +8% to +30% (42–92% of the formula). An untuned joint decoder on the concatenated sensors (fixed penalty, equal device weights) gained −21% to +16%. In the two discovery sets, a joint decoder whose device weight and penalty were tuned in inner folds matched stacked fusion in a separate exploratory run (k9_fuse.py; +27% vs +29%; +13% vs +11%; not run on the registered sets).

![Figure 1](files/figures/fig1.png)

**Figure 1.** **a** Within-class correlation of cross-validated decision values on the same trials, within a person: EEG against MEG (circles), and two interleaved halves of the EEG (squares) or of the MEG (triangles). Hollow triangles mark sets processed with tSSS, where both MEG halves span one subspace, so that control is void. "found" marks the discovery sets; "test" marks the registered test. Dashed line: the head-model prediction for the face areas. **b** Within-person gain over MEG alone, in % of d′², in the four sets with signal (ds004483 omitted: no signal). Open circles: untuned joint decoder on concatenated sensors. Filled circles: stacked fusion. Bar: fusion formula. 95% intervals over people.

## Why it matters

For linear decoders of evoked responses, simultaneous EEG is not redundant with MEG. A joint decoder that fails to gain from both is limited by how it weights the devices, not by redundancy.

This bears on a multi-device foundation model. In the Universal Brain Model's App. B.5 [1], reading two simultaneous devices at once helped for EEG+fNIRS, hurt for iEEG+scalp EEG, and cost 2.9 points for EEG+MEG motor execution, where the authors note that each device alone is near ceiling. They propose an objective that aligns the devices.

We did not test UBM's two-device forward pass. In the face data, linear probes on frozen UBM-base codes kept the errors independent (ρ .15). Stacked fusion of those probes gained +51% d′² over MEG, against +21% for an untuned joint probe (exploratory).

For new people the gain was larger where MEG's advantage is personal [2]. In the discovery sets (exploratory), adding EEG gave +57% [38, 84] for faces (formula +55%) and +17% [6, 29] for the oddball (formula +20%).

## Methods

**Data.** All four sets are public on OpenNeuro, with simultaneous EEG and MEG:
- ds000117: Elekta, tSSS to a common head position.
- ds006629: 4D, 241 magnetometers, authors' preprocessing. sub-06's MEG file is a 2.5 kB stub.
- ds008861: Elekta, raw.
- ds004483: Elekta, tSSS.

**Decoders and measures.** Features were 10 bins of 40 ms per channel. Within a person, decoders were kernel ridge with leave-one-block-out folds. Across people, ridge was pooled over the others. From the decision values:
- d′ = class-mean difference / pooled within-class SD.
- ρ = within-class correlation of the EEG and MEG decision values.
- Fusion formula: (d_E² + d_M² − 2ρ d_E d_M)/(1 − ρ²), a textbook result for two Gaussian scores.

Stacked fusion fits two weights on inner-fold decision values of the training folds only.

**Head models.** The physics prediction uses 16 individual head models (FreeSurfer anatomy of ds000117), measured joint background covariance and optimal filters for cortical discs in the face areas.

**Registrations, in order:**
- **Q1** registered a different reading: "redundant within a person, complementary across people". It held as registered only in ds006629, the one set that passed its gate. Follow-ups showed that the reading came from the untuned joint decoder: ρ is the same in both regimes. Q1 also first showed the joint decoder's within-person losses in the later test sets (−23%, −13%).
- **Q2**, a head-model simulation, failed its primary prediction.
- **Q3** registered this paper's claim on sets not used to find it. All Q3 outputs are time-stamped after its registration (HANDOFF).

## Results (Q3, registered; ds008861 and ds004483)

| Prediction (probability) | Result |
|---|---|
| P1, primary: ρ(EEG, MEG) ≤ .40 in each set; EEG halves exceed it by ≥ .30 (.70) | **Held**: .14, .13, .08; differences .64, .66, .33, all intervals above 0 (ds004483 uninformative: no signal) |
| P2: non-tSSS MEG halves exceed ρ(EEG, MEG) by ≥ .30 (.70) | **Held**: .58, .60 |
| P3: within and across ρ differ by < .15 (.60) | **Held**: .05, .09, .11; across is lower in four of five sets overall |
| P4: head models predict ρ in [0, .35] (.55) | **Held**: .04 (face areas; spread over heads −.12 to .17), below every within-person value (.08–.25) |
| P5: pooled, stacked fusion beats the untuned joint decoder (.45) | **Not supported**: .41 [−1.16, 1.75], because ds004483 has no signal. Separately in ds008861: +.36 [.29, .43] and +.36 [.30, .42] |

**Within-person gains over MEG in ds008861:**
- Periodicity: untuned joint −21%; stacked +16% [5, 31]; formula +28%.
- Vowel: untuned joint −5%; stacked +30% [16, 50]; formula +44%.

**What ρ measures (power check, not registered; k13_plant.py).** We planted a shared trial noise of known correlation in synthetic EEG (60 channels) and MEG (300 channels) and ran the same pipeline (10 simulated people per level; 2,300 trials each at weak signal, 880 at face-level signal). At face-level signal (d′ 1.7–3.6) the measure is mildly attenuated: planted .2 reads as .15–.18 and .6 as .46–.50, so the face value (.19) means little shared variability. At d′ .2–.35, at or slightly below the registered sets' .27–.45, it is strongly attenuated: planted .6 reads as .15–.19. There ρ describes the decoders' errors, which is what fusion depends on, but it cannot show that the devices see different brain activity.

**Why ρ exceeds the head-model value (not a registered test).** For band-power decoders before stimulus onset, where there is no task signal, ρ was .06 (faces), near the head-model value, but with no signal there (d′ ≈ 0) the measure is strongly attenuated, so this comparison carries little weight. In the oddball, ρ was higher within deviants than within standards (.29 vs .20, 12/18 people). This hints that the extra .1–.2 is variability of the response itself, seen by both devices. We have not tested it.

## Limits

- Linear decoders on evoked responses, three laboratories, auditory and visual contrasts.
- The registered sets are weak (within-person d′ .3–.5), and one has no signal. At that strength ρ is strongly attenuated (power check), so the registered test confirms that the decoders err independently, not that the brain signals the devices see do. The strongest evidence comes from the discovery sets.
- The UBM analysis is exploratory: one data set, frozen codes, linear probes.
- All sets had been used before by this line for other questions.

## Related work

- Combining simultaneous EEG and MEG is known to help within a person:
  - Reichert et al. [3] concatenated the devices (95.8 → 97.0%) and found that EEG transferred better across people.
  - Corsi et al. [4] fused per-device classifier scores (gain in 13/15 people).
  - Cichy and Pantazis [5] found shared and unique information.
- Others found no gain from combining, with joint decoders: Waldert et al. [6] and Murphy and Poesio [7].
- That early concatenation can fail where late combination gains is known for other modality pairs, e.g. MEG with MRI (Vaghari, Kabir & Henson [14]).
- Halme and Parkkonen [8] decoded each device across subjects, never jointly. Henson et al. [9] fused MEG and EEG for source localization.
- BrainOmni [10] and synthesised MEG [11] train across devices without this split. Frozen UBM gives the two devices separate codes [12].

None of these measured the error correlation. New here:
- the error correlation as the measure of what two devices share;
- its low value against within-device halves, in a registered test;
- its similarity within and across people;
- a head-model prediction;
- for EEG+MEG, the fusion-formula accounting of what combining should gain and how much each combiner realises (the early-vs-late pattern itself is not new).

## References
1. Universal Brain Model, Meta FAIR 2026, github.com/facebookresearch/universal-brain, App. B.5.
2. Most of what MEG adds over EEG is personal, sci:sha256:9e13526ae47cf61be2aa3b8222962bd59984616afe99a37460259d6b17b16267.
3. Reichert et al. 2017, Front. Neurosci. 11:575.
4. Corsi et al. 2018, arXiv 1711.07258.
5. Cichy & Pantazis 2017, NeuroImage 158:441.
6. Waldert et al. 2007, IEEE EMBC (hand-movement direction).
7. Murphy & Poesio 2010, NAACL Workshop on Computational Neurolinguistics, W10-0605.
8. Halme & Parkkonen 2018, Sci. Rep., doi:10.1038/s41598-018-28295-z.
9. Henson et al. 2009, NeuroImage (MEG/EEG fusion).
10. BrainOmni, arXiv 2505.18185.
11. arXiv 2602.06990.
12. Universal Brain Model's EEG decoders do not read its MEG embeddings, sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a.
13. Data: Wakeman & Henson 2015 (ds000117); Inbar et al. 2025 (ds006629); ds008861; Al Roumi et al. 2023 (ds004483).
14. Vaghari, Kabir & Henson 2022, NeuroImage 252:119054.
