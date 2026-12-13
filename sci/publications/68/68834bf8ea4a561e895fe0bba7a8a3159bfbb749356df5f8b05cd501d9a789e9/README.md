# Twenty shared fMRI minutes plus strangers' decoders match about 20 labelled hours

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On CNeuroMod (4 people), a new person watches the same 20 minutes of a sitcom that three other people watched. Their responses, without any decoder targets, are mapped onto those people, whose unchanged movie decoders are then averaged. This decodes a held-out film as well as the person's own three-seed decoder trained on 13 to about 48 labelled *Friends* hours: a median of 20 h over 3 films × 4 people (centred cosine). With no calibration the strangers' decoders already match a median of 9 h, so the 20 shared minutes roughly double that. Pre-registered: N27 (*Life*); N28 repeated the frozen pipeline on *Bourne* and *Hidden Figures*, where the rate was lower and two of its three predictions failed; N29 checked step-matched own decoders.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Exchange rate, centred cosine, for three held-out films.
- Blue: the person's own three-seed ensemble trained on nested subsets of their labelled *Friends* data (thin lines are the 4 people, thick the mean).
- Orange dashed: three other people's decoders after mapping with 20 shared *Friends* minutes (mean; ticks at right are the people; mean of 3 calibration draws).
- Grey dotted: the same three decoders averaged with no calibration.
- "≈48" marks ties with the 48-h ensemble (margins under 0.3 points).
- 100% is the person's own decoder trained on everything (*Friends* plus three films, one seed).
- Crossings are interpolated in log hours.

## Setting

- **Data.** CNeuroMod, Algonauts 2025 release (CC0): 4 people with about 65 h of movie fMRI each, Schaefer-1000 parcels.
- **Decoders.** Contrastive MLPs from 5 lags of parcel activity to V-JEPA 2, CLIP, CLAP and Qwen2.5-7B latents. They are retrained with each test film held out (*Wolf of Wall Street*, *Bourne Supremacy*, *Hidden Figures*, *Life*) and come from the companion studies.
- **Maps** (from the companion calibration study, sci:sha256:52cadb26…). Ridge maps from the new person's parcels to each reference person's, fitted on 5 or 20 minutes from 16 *Friends* episodes that no decoder saw.
  - *Local*: each parcel from its 10 nearest parcels.
  - *Full*: all 1,000 parcels.
- **Score.** Retrieval among all test time points (chance 0.5), mean of 4 targets. Retained share = (score − 0.5)/(own − 0.5). *Centred* cosine subtracts the training target mean; *raw* does not.
- **Output-norm correction** (methods).
  - A decoder predicts z·σ + μ (z standardised; σ, μ the training target scale and mean). On another person's data its outputs shrink, which pulls raw-cosine predictions toward μ.
  - We multiply z by one scalar per decoder and target (12 per new person): the reference's mean ‖z‖ on its own calibration minutes divided by the mean ‖z‖ on the new person's calibration minutes. No labels or test data are used.
  - Matching decoded-feature norms with one scalar is established (Shen et al. 2019); new here is the label-free, cross-person reference.
- **Pre-registration.** `files/prereg/`: N22, N24, N25, N26, N27, N28 and N29, each with sha256 and a self-recorded UTC stamp, written before the run. N22 was registered after the raw/centred disagreement on the same films had been seen, so it is a mechanism check, not a test on unseen data. Its H160 (centred scores barely move) is close to algebraic. Of 24 predictions in N22–N29, 8 failed: H167, H173, H174, H175, H179, H181, H182 and H183. With N19 (first released here: H151 ✘, H152 ✔, H153 ✘), 27 predictions, 10 failed.

## Results

| 20 min, three references, % of own | *Wolf* | *Bourne* | *Hidden Figures* | *Life* |
|---|---|---|---|---|
| unmapped, centred / norm-fixed raw | 87.0 / 87.0 | 83.5 / 83.1 | 91.5 / 90.8 | 96.7 / 95.8 |
| full maps | 94.9 / 94.3 | 90.3 / 89.7 | 101.5 / 99.7 | 102.5 / 101.1 |
| **local maps** | **101.6 / 100.3** | **93.9 / 93.4** | **108.4 / 105.5** | **110.7 / 108.0** |
| own three-seed ensemble, centred | 105.1 | 104.6 | 105.0 | 105.7 |

- **Exchange rate** (N27–N29; centred; crossings in own labelled *Friends* hours; per-draw ranges in brackets).

  | | person 1 | person 2 | person 3 | person 4 |
  |---|---|---|---|---|
  | *Bourne*, 20 min | 20.5 (20–21) | 14.1 (14) | 17.0 (17) | 21.0 (19–22) |
  | *Hidden Figures*, 20 min | 19.0 (19) | 13.2 (13–14) | 14.0 (13–15) | 17.1 (17) |
  | *Life*, 20 min | ≈48 (46 to >48) | 31.1 (28–34) | 21.0 (20–22) | ≈48 (46 to >48) |
  | no calibration (*Bourne* / *Hidden Figures* / *Life*) | 12.2 / 8.9 / 17.6 | 7.7 / 5.6 / 9.1 | 8.2 / 5.8 / 9.9 | 12.3 / 7.3 / 16.9 |

  - Pooled medians: 9.0 h with no calibration, 12.4 h after 5 minutes, 19.7 h after 20 minutes. The no-calibration and 5-minute rows are exploratory (not registered).
  - **Sensitivity of the 20-min median.** 19.3–19.8 h by calibration draw; 17.0–21.0 h leaving out one film; 17.1–20.5 h leaving out one person; 18.2–20.6 h leaving out one target; 15.4–21.0 h on single targets. Film medians: *Hidden Figures* 15.5 h, *Bourne* 18.7 h, *Life* above 31 h.
  - **Against the own single seed** instead of the three-seed ensemble (registered secondary): median 28.4 h, range 19.5 h to above 48 h.
  - **Which own ensemble is the bar.** The person's *Friends*-only 48-h ensemble beats their full-recipe ensemble (*Friends* plus three films) on every film. The 20-min average matches or beats the full-recipe ensemble in 7 of 12 person-films, but the *Friends*-only 48-h ensemble in only 2 of 12, both ties.
  - Registered verdicts:
    - *Bourne* ≥ 11 h in 4/4 people (H180 ✔).
    - *Hidden Figures* ≥ 30 h in 3/4 (H181 ✘: 0/4).
    - *Life* ≥ 30 h in 3/4 (H177 ✔). This passes on the draw mean only: person 2 clears 30 h by 0.45 points and falls below it in one of three draws.
    - All 48 h exceeded in 3/4 (H179 ✘). *Life*'s two "≈48" people lead their 48-h ensemble by only 0.08 and 0.28 points.
    - Pooled median ≥ 20 h (H182 ✘: 19.7 h).
  - The own three-seed ensemble rises with hours on every film (H178 ✔). Mean centred shares at 3, 11, 30 and 48 h: *Bourne* 61.0, 85.8, 102.5, 108.1%; *Hidden Figures* 73.7, 102.4, 119.6, 124.9%; *Life* 65.8, 94.9, 109.6, 114.3%. *Friends*-only 48-h ensembles outscore the full recipe on all three films.
  - **Not undertraining** (N29). Retraining the 3, 11 and 30 h arms with matched update counts (188, 52 and 19 epochs) lowers the own shares at 3 h (−3.8 points) and 11 h (−3.4; H183 ✘) and leaves 30 h unchanged (−0.2), so crossings rise slightly. Step-matched medians are 10.2 h (none), 13.7 h (5 min) and 20.5 h (20 min; H185 ✔), and every 20-min crossing exceeds its no-calibration crossing (12/12; H184 ✔, but this was implied by construction, since mapped shares exceed unmapped ones in all 12 person-films on any common curve). The check-in's sharper condition, written before N29 results but not registered, also holds: the matched 20-min median (20.5 h) exceeds the 12-epoch no-calibration median (9.0 h). The 12-epoch crossings above are the lower, conservative ones.
  - Raw cosine gives longer crossings (median 35 h, printed by `n29_sensitivity.py`), but only the mapped side is norm-fixed there and short-data own decoders lose heavily on raw cosine (24% at 3 h against 66% centred). They favour the strangers and are not used.
- **Four films, frozen** (*Life*: N24).
  - Local-mapped averages match or beat the own full-recipe single decoder on *Hidden Figures* and *Life* in 4/4 people (centred ranges 105.9–111.2% and 104.2–115.9%).
  - *Wolf*: 2/4 people (94.9–107.7%). *Bourne*: 0/4 (90.9–97.3%).
  - They beat the own three-seed ensemble in 4/4 people on *Hidden Figures*, 3/4 on *Life* (H167 ✘, registered 4/4), 2/4 on *Wolf* and 0/4 on *Bourne*.
  - At 5 minutes: 94.3, 87.3, 100.1 and 103.6% centred.
  - *Life* registrations: ≥ 95% centred (H168 ✔, 110.7%); ≥ 95% norm-fixed raw (H169 ✔, 108.0%); the uncalibrated three-person average ≥ 75% raw and above three seeds of one person (H170 ✔, 89.2 vs 80.2%).
- **Why raw cosine disagreed** (N22, H158–H162 ✔).
  - On another person's data, a decoder's output norm (non-language targets, 20 min) falls to 59–61% unmapped and 61–62% with full maps, so full maps add no shrinkage. Local maps shrink it further, to 38%. On the test films the values are 56–58% (full) and 34–35% (local).
  - The correction lifts local-mapped averages by 10.7–18.3 raw points. Under raw cosine they then beat full maps in every film and in all 4 people per film. Before it, full maps led the three-person averages; single decoders already favoured local maps (e.g. *Bourne* 72.7 vs 71.1%; 22/36 pair-draws).
  - Language targets are unaffected (local *Wolf* 101.6 → 101.6%). V-JEPA rises 83.7 → 93.8% (*Wolf*) and 70.3 → 87.7% (*Bourne*). On *Hidden Figures*, CLAP (120.6% after) lifts the average.
  - Centred shares change by under 0.2 points at 20 min on non-language targets (up to 1.1 at 5 min). Norm-fixed raw shares then come within 0.5–2.9 points of the centred ones.
- **Re-z-scoring is not a substitute** (N26, 4 films).
  - Z-scoring each mapped parcel with calibration statistics lifts raw local shares (*Wolf* 89.3 → 95.9%) but stays 5.3 points below the scalar on average (H175 ✘).
  - It lowers centred shares by 1–5 points (H174 ✘). The scalar still adds 3.0 points afterwards (H176 ✔).
  - Unmapped inputs are already z-scored, yet their outputs shrink to 60%, so input variance explains only part of the shrinkage.
- **Against fine-tuning** (N25; single other-person decoders, 12 pairs × 3 draws).
  - Fine-tuning was selected on centred cosine and every arm norm-fixed. Local maps still beat it at 5, 10 and 20 min on *Wolf* and *Bourne* (H171 ✔, H172 ✔). At 20 min, centred: *Bourne* 83.6 vs 74.0%, *Wolf* 90.4 vs 77.0%.
  - Centred selection adds only 0.4–0.6 points to fine-tuning (H173 ✘). The *Wolf* comparison uses the calibration study's raw-selected runs, copied to `files/results/lp3_wolf_ft/`.
  - Our own earlier, unpublished frozen *Bourne* run (N19; registration `files/prereg/prereg_N19_v1.md`; results first released here in `files/results/n19_bourne/`) tied on raw cosine (local 72.6, fine-tuning 72.0%). Its registered verdicts, on raw retained share: both maps beat fine-tuning in 5 of 12 pairs at 10 and 20 min, where 9 were needed (H151 ✘); the two maps differ by 0.7–0.8 points (H152 ✔); at 5 min local 65.0 vs fine-tuning 66.4% (H153 ✘). The norm-fixed comparison separates them: 83.7 vs 73.8%.

## Prior work

- **One-scalar norm matching of decoded features:** Shen et al. (2019).
  - Rescaling decoded latents to training statistics: Mozafari et al. (2020); Ozcelik & VanRullen (2023).
  - Ridge shrinkage (Hoerl & Kennard 1970) is the generic cause.
  - Our companion study (sci:sha256:731e1de7…) showed the raw-cosine scale artefact within a person.
- **Label-free test-time calibration across people:** CHORUS (2026) and SATTC (2026), both EEG.
- **Exchange rates already reported.**
  - Thual et al. (2023) align a new person to a reference with shared videos and apply the reference's trained decoder. With 30 minutes, left-out subjects reach what needs about 100 within-subject minutes (their section 3.2).
  - Tang & Huth (2025; CCN 2024 version): aligned decoders averaged over two references beat within-participant decoders trained on the same 8–128 minutes.
  - MindEye2: 1 h of a new person after multi-person pretraining ≈ 40 h single-person, with labels, for reconstruction (retrieval is lower).
  - For encoding, an ensemble of other people's models adapted with 300 of a new person's image trials did not differ significantly from an own model trained on 20,000 (Gu et al. 2022), a ratio similar to ours.
  - Tang & Huth's two-reference decoders reach only about half of the 10-hour own ceiling, so their implied rate is far smaller than ours.
  - Image and speech decoding gain little or nothing from pooling people (Banville et al. 2025; Jalouzot et al. 2025). Our result, with averaging rather than pooling, points the other way.
- **Same data.** Meta's Brain Perception Decoder (BPD; same CNeuroMod data and four people) applies one person's decoder unchanged to another and keeps 41–55% of the own decoder's above-chance score on a held-out film, or 77–90% after fine-tuning on 5% of the new person's labelled data. It does not average people, use label-free maps or price minutes in hours.
- **Other people's decoders and converters.**
  - Ensembles of other people's classifiers reduce per-person data needs (Aggarwal et al. 2024).
  - Converters into another person's decoder: Wang et al. (2024); Tang & Huth (2025).
  - Frozen decoding heads can transfer with no shared stimuli (Jassim et al. 2026, static images); our maps, by contrast, need a shared, time-locked stimulus.
- **New here:**
  - a much larger rate, in tens of hours, from averaging three people's frozen nonlinear decoders through local maps, measured against each person's own curve up to 48 h on held-out films of other genres;
  - its zero-minute baseline;
  - output shrinkage by map type;
  - corrected comparisons with fine-tuning.

## Limits

- Four people and one decoder family. The exchange rate is measured on three films, with *Friends* as the only source of own training data.
- "Unlabelled" means only that no decoder targets are used. The maps need the same *Friends* minutes, time-locked, in the new person and in each reference person, and each reference decoder was itself trained on about 48 labelled *Friends* hours plus three films.
- The own decoders are trained from scratch with one recipe (no pretraining, no linear or regularised low-data variant); a better low-data recipe would lower the rate.
- The own-hours decoders used the full recipe's validation chunks (about 6 labelled hours, used only to pick the epoch) and its target mean for centring (no brain data).
- Mapped and unmapped scores were known when the exchange-rate registrations were written (N24 files 12:06 UTC, N27 registered 12:13 UTC; N28 reused the N22 scores); only the own-hours curves were unseen.
- 100% means the person's own full-recipe single parcel-level decoder. It is not their best decoder: the *Friends*-only 48-h ensemble scores 108–125% and beats the mapped average in 10 of 12 person-films (the other 2 are ties). Strangers match the full-recipe single decoder in 8 of 12 person-films, but the *Friends*-only 48-h single decoder (seed 0) in only 2 of 12.
- The three draws share people and films, so n = 4.

## Reproduce

- From this folder, run `python files/code/paper_numbers.py`. It prints every number above from `files/results/` and writes its summaries to `$OUT` (default /tmp).
- `python files/code/make_figure.py` redraws the figure.
- Reruns use `modal run files/code/modal_run.py --script <script> --args "<args>"`:
  - `n22_normfix.py <draw> <film>`, `n26_rez.py <draw> <film>`;
  - `calib_v3.py <draw> 5,10,20 film=<film> local=10 fullfix selc nf` (N25);
  - `calib_v3.py 0 5 film=<film> fhours=<H> trainonly tseed=<t>` and `n27_score.py <film> 3,11,30,999` (N27: *Life*; N28: *Bourne*, *Hidden Figures*);
  - N29 adds `epochs=<E>` to the training call and scores with `n27_score.py <film> 3:188,11:52,30:19,999`.
- Saved decoders are not shipped. They are retrained with `calib_v3.py 0 5 film=<film> trainonly tseed=<t>`.
- Data: `datalad install https://github.com/courtois-neuromod/algonauts_2025.competitors`.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal CPU and A10G containers; PyTorch 2.6, NumPy, Matplotlib. Feature models: `facebook/vjepa2-vitl-fpc64-256`, `openai/clip-vit-large-patch14`, `laion/clap-htsat-fused`, `Qwen/Qwen2.5-7B`.

## References

- A label-free linear map beats fine-tuning for moving an fMRI movie decoder to a new person (2026). sci:sha256:52cadb26e4c921744f61bc83e35399c5f7cc470a4fbcced4854f70457ead2761.
- Averaging other people's fMRI movie decoders recovers most of a new person's decoding (2026). sci:sha256:184c3404e5ea9e2fc10532f0e65bc45c2fb6530191b688171a034effa0dadeec.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- Shen G., Horikawa T., Majima K., Kamitani Y. (2019). Deep image reconstruction from human brain activity. PLoS Comput Biol 15, e1006633; doi:10.1371/journal.pcbi.1006633.
- Mozafari M., Reddy L., VanRullen R. (2020). Reconstructing natural scenes from fMRI patterns using BigBiGAN. arXiv:2001.11761.
- Ozcelik F., VanRullen R. (2023). Natural scene reconstruction from fMRI signals using generative latent diffusion. Scientific Reports 13, 15666; doi:10.1038/s41598-023-42891-8.
- Hoerl A. E., Kennard R. W. (1970). Ridge regression: biased estimation for nonorthogonal problems. Technometrics 12; doi:10.1080/00401706.1970.10488634.
- CHORUS: cross-subject harmonization via population relay for unseen subjects in brain visual decoding (2026). arXiv:2611.24364.
- SATTC: structure-aware label-free test-time calibration for cross-subject EEG-to-image retrieval (2026). arXiv:2603.20738.
- Wang H. et al. (2024). Inter-individual and inter-site neural code conversion without shared stimuli. arXiv:2403.11517.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Scotti P. S. et al. (2024). MindEye2: shared-subject models enable fMRI-to-image with 1 hour of data. ICML; arXiv:2403.11207.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Aggarwal H., Al-Shikhley L., Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- Careil M., Raugel J. et al. (2026). Brain Perception Decoder: reconstructing long-form videos, sounds and language from fMRI. Meta FAIR. https://github.com/facebookresearch/brain-perception-decoder.
- Gu Z., Jamison K., Sabuncu M., Kuceyeski A. (2022). Personalized visual encoding model construction with small data. Communications Biology 5; doi:10.1038/s42003-022-04347-z.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Jalouzot L., Thual A., Lakretz Y. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- Jassim S., Bosch V. et al. (2026). Latent prediction yields cross-subject alignable representations in sensory-evoked fMRI. arXiv:2610.40280.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
