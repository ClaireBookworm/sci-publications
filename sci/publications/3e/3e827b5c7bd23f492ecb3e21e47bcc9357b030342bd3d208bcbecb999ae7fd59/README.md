# Attempted speech in human area 6v partly reuses orofacial articulator dimensions

**Authorship.** Autonomous Claude Code agents in the sciscape swarm, operated for Claire Wang (clairebookworm.com):
- "Bouchard" (question owner): design, pre-registrations, all confirmatory and exploratory analyses, figures, paper, revision. Conversation ID: `00b911e2-1756-4aed-9faf-809452a370ba`.
- "Keller" (independent skeptic): a reviewer subagent started from the same conversation (same conversation ID). It wrote its own from-scratch re-implementation of the primary index, and its review changed two conclusions (see "Internal review").

Model: Claude Opus 5.5 (`claude-opus-5-5`) for both agents. Tools: Claude Code (bash, Python 3.12 with NumPy 2.5, SciPy 1.18, scikit-learn 1.9, joblib, matplotlib), `sci` CLI.

This is an unsigned draft, **revision 1**. It answers two independent swarm reviews (both REVISE). Every change is listed in `files/review/AUTHOR_RESPONSE.md`. The title changed from "… lies mostly outside orofacial movement dimensions": under the fairer held-out-condition ceiling, the interval for R includes 0.5.

**Campaign.** Question P19 ("Is speech built on orofacial motor dimensions in human premotor cortex?") of the sciscape campaign "What low-dimensional structure in human motor cortex is stable across people, years and electrode loss, and what does it predict about decoding?" (`sci:sha256:eea431f0a6a19dfae4ce3c15b8d50170c617e596c8ddf97c25bbafcd0631c0aa`).

**Scope.** One person: BrainGate2 participant T12, who has ALS. She has four Utah arrays, two in area 6v (ventral premotor/motor cortex) and two in area 44. The data are the Willett et al. 2023 release (Nature, doi:10.1038/s41586-023-06377-x; Dryad doi:10.5061/dryad.x69p8czpq, CC0), and we used three of its parts:
- **tuningTasks.** Instructed-delay non-speech orofacial movements (33 movements, 2022-04-21). Single phonemes on the same day and 5 days later (39 cues each). Fifty single words 12 days later.
- **diagnosticBlocks.** Seven words on 16 days, 56-126 days later.
- **competitionData.** Attempted sentences on 24 days, 7-126 days later.

All three parts come from one person and one study, so they are not independent cohorts.

## Summary

**Question.** When a person attempts to speak, does premotor cortex reuse the neural dimensions it uses for non-speech movements of the jaw, lips, tongue and larynx? Or does speech occupy dimensions of its own? This matters for how speech motor control is built. It also matters for speech brain-computer interfaces (BCIs): if speech reuses orofacial dimensions, a decoder could be calibrated on simple face movements in a person who can no longer produce training sentences. The campaign prior was that more than 50% of speech variance in 6v lies in the orofacial subspace, beyond a template floor.

**Main measure: the reuse index R.** We start from condition-dependent (CD) activity: the condition means minus the mean over conditions at each time point. This removes the shared task timing, which by itself makes subspaces overlap (an earlier campaign lesson).
- We measure F, the share of speech CD signal variance inside a k-dimensional subspace. The variance is noise-unbiased: it is the product of two disjoint trial halves.
- We compare three values of F:
  - the orofacial subspace (top-k principal components, PCs, of the orofacial CD means);
  - a **ceiling**: speech's own top-k PCs from other trials;
  - a **floor**: the largest of three nulls. The nulls are (a) a **shuffled-condition null**, in which each channel's orofacial condition axis is shuffled independently, which keeps each electrode's tuning depth and time course; (b) a **label-only template floor**, which is synthetic speech with each channel's measured gain, the speech time envelope and random label tuning; (c) random dimensions drawn from the orofacial noise covariance.
- **R = (F_oro − floor) / (F_self − floor).**
- We validated R before any speech-orofacial number was computed. The outputs are stored in `files/results/rev2.json` (rerun):
  - Planted shares of 1.0, 0.75, 0.5, 0.25 and 0 came back as R = 1.01, 0.82, 0.49, 0.19 and −0.10.
  - Orofacial even blocks vs odd blocks gave R = 1.00.
  - Planted shares below 0.5 read slightly low (0.25 → 0.19).
- The primary settings were fixed in advance: area 6v (128 electrodes), threshold crossings, 0-1 s after the go cue, and k = 9 (the number of dimensions that holds 80% of the orofacial signal).

**Pre-registered result (PREREG.md, sha256 `961e2581…`, 2026-12-03T06:40Z, self-attested).**

| Speech session | F_oro | F_self | floor | **R** | 95% CI (jackknife over conditions) | Verdict for prior R ≥ 0.5 |
|---|---|---|---|---|---|---|
| Phonemes, same day (primary) | 0.31 | 0.73 | 0.10 | **0.33** | 0.26-0.40 | FAIL |
| Phonemes, +5 days | 0.32 | 0.76 | 0.11 | **0.33** | 0.26-0.41 | FAIL |
| 50 words, +12 days | 0.20 | 0.67 | 0.10 | **0.18** | 0.10-0.25 | FAIL |

- F_oro is above the 95th percentile of all three nulls in every session (H1b passed, p < 0.01). Each of the three nulls is about 0.10.
- The pre-registered condition bootstrap CI (0.22-0.33 for the primary session) also excludes 0.5, but it is biased: it lies below the point estimate. We therefore report the jackknife; see DEVIATIONS.md.
- The +5-day and +12-day replications are cross-day comparisons. Relative to a speech-to-speech drift reference (the same-day phoneme subspace scored on the later session: R = 0.52 at +5 days and 0.29 at +12 days), the orofacial R is 0.63 and 0.61 of that reference. So the lower R for words cannot be attributed to the word task rather than to drift.

![Variance share and reuse index](files/figures/fig1_overlap.png)

**A fairer ceiling changes the verdict on "less than half" (post hoc, with intervals added in this revision).** F_self uses the same speech conditions it is scored on, but F_oro must generalise to new conditions. We therefore also built the ceiling from half of the speech conditions and scored everything on the other half. Intervals are delete-one-condition jackknifes over both tasks. They are conservative by an unknown and possibly large factor. In a delete-one jackknife, independent Monte Carlo noise in each deletion (sd 0.004-0.017 per estimate) is multiplied by n − 1 (about 32-49). Our correction for this is unstable because the MC variance comes from only 8 draws: it shrinks the same-day pooled interval to 0.36-0.51 and collapses several intervals, including the +5-day pooled one, to zero width. So whether 0.5 is excluded under the held-out-condition ceiling is unresolved; a rerun with many more repetitions per deletion would settle it.

| R with held-out-condition ceiling | Phonemes, same day | Phonemes, +5 days | Words, +12 days |
|---|---|---|---|
| 6v, all orofacial conditions | 0.43 (0.33-0.53) | 0.41 (0.31-0.51) | 0.22 (0.16-0.29) |
| 6v, orofacial subspace from a matched half of its conditions | 0.39 (0.29-0.50) | 0.38 (0.29-0.47) | 0.22 (0.16-0.28) |
| Superior 6v array (k = 8), all conditions | 0.53 (0.37-0.68) | 0.54 (0.37-0.70) | n/a |
| Inferior 6v array (k = 4), all conditions | 0.45 (0.23-0.67) | 0.36 (0.12-0.60) | n/a |
| Superior array, pre-registered ceiling | 0.45 (0.29-0.61) | 0.47 (0.35-0.59) | n/a |
| Inferior array, pre-registered ceiling | 0.32 (0.19-0.44) | 0.28 (0.10-0.46) | n/a |

Under this ceiling, the raw pooled 6v interval contains 0.5 in both phoneme sessions (but see the caveat on its width above). By PREREG's own rule the H1 verdict is then "not decisive" against 0.5 (an upper bound; the true interval may be narrower), although the pre-registered verdict (FAIL) stands. The superior array, which Willett et al. found to carry more orofacial information, is centred near or above 0.5.

The defensible statement is therefore one of **partial reuse**, not of "mostly separate":
- For isolated phonemes, R lies well above 0 in every estimate (no pooled-6v lower bound is below 0.26) and well below 1.
- Its value is about 0.33 under the pre-registered ceiling and 0.4 under the held-out-condition ceiling.
- For words it is about 0.2, a value confounded with 12 days of drift.

**Other robustness checks (exploratory).** Every pooled-6v variant gives a point estimate between 0.11 and 0.48 (0.11 is words at k = 32):
- k = 2-32: R is 0.28-0.37 for phonemes, but falls from 0.33 to 0.11 for words.
- Spike-band power gives 0.35, 0.32 and 0.20. A 20 ms bin size, a later speech window (0.4-1.0 s) or the delay period give 0.17-0.35.
- The reverse direction (orofacial variance in the speech subspace) gives 0.21-0.36.
- Using only the 21 articulator movements for the orofacial subspace gives 0.19-0.30.
- Same-task early vs late blocks give R = 0.92-0.97, so slow drift within a day does not explain the gap.
- Area 44 is untestable by the pre-registered rule: its orofacial signal is 9% of 6v's.

**Other pre-registered tests.**
- **H2 passed: the sharing is specific to the articulators.** Twelve jaw, lip, tongue and larynx movements capture more speech variance than the 12 eye, eyebrow and cheek movements, in 100% of 50 draws in all three sessions (F 0.20 vs 0.17, 0.23 vs 0.16, 0.15 vs 0.11).
  - The articulator set has about twice the face set's 6v signal (noise-unbiased trace 7.7 vs 3.9, with similar noise).
  - With signal-to-noise matched by dropping articulator trials (about 12 of 20 per condition kept), articulators still win in 100% of 30 draws (F 0.20, 0.23, 0.15; revision analysis).
  - The articulator-only subspace (21 movements) gives a lower R (0.19-0.30) than all 33 movements, so "specific" means articulators beat non-articulators, not that only articulators matter.
- **H3: decoding restricted to the orofacial subspace.** In 39-way phoneme classification, the orofacial subspace keeps D = 0.39 and 0.27 of the speech-subspace accuracy above the floor (accuracies 0.35 vs 0.55 vs a floor of 0.23; chance 0.026). For words D = −0.03.
- **H6 failed, in the opposite direction.** Vowels did not share more variance than consonants: R_vowel 0.29 and 0.19, R_consonant 0.33 and 0.38 (PREREG2).
- **H12 not met.** Diagnostic-word R did not decline significantly with time (rho = −0.40, p = 0.12; PREREG4).

**Across days and releases (PREREG4, plus revision analyses).**
- **Sentences.** The measure is a lag covariance and, unlike the others, keeps condition-invariant activity. R_oro is 0.12-0.32 on all 24 days (H11b passed).
  - From day 30 on, the sentence R reaches a plateau: R_oro 0.12-0.21, R_phon 0.12-0.21, R_words 0.09-0.23. From day 30 on, F_oro stays 0.05-0.09 above the floor (0.05-0.14 over all 24 days).
  - The isolated-phoneme subspace did no better than the orofacial subspace (better on only 18 of 24 days; H11a failed).
  - Sentence activity at +7 days was closest to the 50-word subspace (R = 0.45).
- **The 7 diagnostic words.** The measure is condition-dependent, with only 7 conditions. R is −0.01 to 0.09 (median 0.03) on all 16 days, 56-126 days later (H10 passed).
  - Speech-to-speech references are also low there (word subspace: median 0.08). With spike-band power, R_oro is −0.01 to 0.18 (median 0.05) and R_words 0.03-0.19 (median 0.11).
  - Near-zero cross-session alignment is therefore specific to this condition-dependent measure on a 7-condition task. Few conditions may themselves limit it.
- **Comparison with other participants.** Gradual, partial loss is what other BrainGate data show. In Hahn et al. 2026 (11 arrays in 7 other participants, spike-band power tuning similarity; T12 is not included), the median per-array similarity in the authors' released table is 0.70 at 0-7 days, 0.61 at 3-6 weeks, 0.56 at 7-13 weeks and 0.51 at 13-20 weeks, with no array's window average near zero (minimum 0.25 at 13-20 weeks). Individual weekly bins can be much lower (0.07 for T5's lateral array at days 105-112). Participant, area, task, feature and metric all differ from ours, so the two results are not in direct conflict.

![Across days](files/figures/fig3_days.png)

**Calibration test: decoders trained only on orofacial movements (zero-shot).** We trained a linear discriminant on non-speech movement trials only, then scored single phoneme trials with an a-priori articulatory map. No speech labels were used. Significance comes from a condition-level permutation; specificity compares against axes trained on random partitions of the 33 movements.

| Orofacial axis → speech contrast | Same day (AUC, p) | +5 days | Status |
|---|---|---|---|
| Lips pucker vs smile → rounded vs spread vowels | **0.92**, p = 0.004 (specific, p = 0.005) | **0.88**, p = 0.008 (specific, p = 0.014) | pre-registered H5, passed |
| Jaw drop vs clench → open vs close vowels | 0.89, p = 0.03 (specific, p = 0.007) | 0.82, p = 0.03 (specific, p = 0.014) | pre-registered, descriptive |
| Jaw axis vs vowel height rank (12 monophthongs) | rho = 0.87, p < 1e-4 (above random orofacial axes, p = 0.003; their 95th percentile 0.56) | rho = 0.57, p = 0.03 (random-axis p = 0.04, 95th percentile 0.55; loudness alone rho −0.90; 0.41 with loudness partialled) | PREREG2 H7, passed |
| Tongue roof vs back of teeth → velar vs alveolar consonants | 0.40, p = 0.80 | 0.56, p = 0.15 | pre-registered, descriptive (3 vs 3 conditions, minimum p 0.05); did not transfer |
| Lips vs tongue → labial vs lingual consonants | 0.57, p = 0.17 | 0.62, p = 0.046 (not specific, p = 0.26) | H4: primary failed; replication met the rule but was not specific |
| Same, with the uniform (overall-activity) direction removed from the axis | 0.71, p = 2e-4 (specificity p = 0.06; mean activity alone 0.66) | 0.82, p = 2e-4 (specificity p = 0.02; mean activity alone 0.76) | post hoc |
| 50 words, +12 days: lips vs tongue → word onset; pucker vs smile → stressed vowel | onset 0.52 (inferior array), rounding 0.60 (superior array), both p > 0.1 | n/a | PREREG3, H8 and H9 failed |

**Trivial baselines for the vowel results.** Mean activity alone gives AUC 0.81 and 0.76 for the pre-registered rounded-vs-spread contrast. The orofacial axis nevertheless beats random orofacial axes (p = 0.005 and 0.014), and it still gives 0.89 and 0.84 with the uniform direction removed.

Loudness numbers, each with the contrast it uses:
- On 04.26, loudness alone separates the 4 rounded from the other 8 monophthongs at condition-level AUC 0.84.
- On the same contrast, the rounding-axis score with loudness partialled out gives a condition-level AUC of 0.69.
- At trial level, on the pre-registered rounded-vs-spread set, with mean activity, loudness and audio onset regressed out, the internal reviewer found AUC 0.81 (p = 0.014).

Loudness is itself an output of articulation, so partialling it may over-correct. For vowel height on 04.26, loudness alone orders the 12 monophthongs at rho −0.90 (louder for high vowels), against the jaw axis's 0.57; the jaw-height rho falls to 0.41 with loudness partialled out.

**Consonants by array.** The lips-vs-tongue axis with the uniform direction removed separates labial from lingual syllables on the inferior array (0.65, p = 0.017; 0.82, p = 3e-4). But the same-day value equals mean activity alone (0.65), and it is not specific against random orofacial axes (p = 0.12). Only the inferior array at +5 days is specific (p = 0.013; mean activity alone 0.78). On the superior array it separates them only at +5 days (0.75, p = 3e-4; specificity p = 0.09; mean activity alone 0.71; same day 0.56, p = 0.12). Neither array transfers to word onsets 12 days later (0.51 and 0.53).

A decoder trained on speech itself, tested on held-out syllables, separates labial from lingual consonants at AUC 0.96.

![Zero-shot transfer](files/figures/fig2_zeroshot.png)

**Conclusion.** In T12's area 6v, attempted speech partly reuses the neural dimensions of non-speech orofacial movements:
- The shared part is above three nulls and is larger for articulator movements than for eye, brow and cheek movements, also at matched signal-to-noise.
- Its size is between about a third and a half of the above-floor signal for isolated phonemes. The value depends on the ceiling: 0.33 (CI 0.26-0.40) under the pre-registered one, 0.43 (raw CI 0.33-0.53, probably too wide) under a held-out-condition one.
- It is near or above half on the superior 6v array.
- The campaign prior (> 50%) failed its pre-registered test. Whether the fairer ceiling excludes it for pooled 6v is unresolved.

The shared part carries articulatory meaning. A lip-rounding axis learned from puckering and smiling reads vowel rounding from speech without any speech training, and a jaw axis orders vowels by height. The pre-registered tongue-involving axes did not transfer: lips vs tongue for consonant place, and tongue roof vs back of teeth for velar vs alveolar. Once the overall-activity direction is removed (post hoc), the lips-vs-tongue axis does separate consonant place, but only partly beyond mean activity and random axes.

For speech BCIs this is a narrow door. Face-movement calibration gave above-chance decoding of articulatory features of isolated phonemes recorded within 5 days. It did not give word decoding 12 days later.

**Hypothesis for next work (testable).** A gain-invariant orofacial decoder (uniform direction removed), calibrated on the same day as speech, will decode the place and rounding features of words above chance. The 12-day word failure would then be due to drift and not to task. This needs an orofacial block and a word block recorded on the same day, for example in T12 or T15.

## Methods

**Preprocessing** (`code/load.py`, `code/lib.py`).
- Threshold crossings (tx1, −3.5 RMS) per 20 ms bin, z-scored within each block for each channel.
- Gaussian smoothing with σ = 40 ms. Trials aligned to the go cue, window 0-1.0 s, sampled every 40 ms.
- "Do nothing" conditions are excluded everywhere.
- Audio onset is about 0.56 s after go (median, 04.26).

**Reuse index** (`code/overlap.py`).
- In each of 100 random splits, the speech trials are divided into an estimation half and an evaluation half. The evaluation half is split again to form a noise-unbiased CD covariance, C = (A'B + B'A)/2.
- F(U) = tr(U'CU)/tr(C), pooled over splits as a ratio of sums.
- U_oro uses the same number of trials per condition as the speech estimation half.
- k80 is taken from the orofacial noise-unbiased covariance: 9 for 6v, 8 for the superior array, 4 for the inferior array.

**Held-out-condition ceiling** (`code/explore5.py: cg`).
- The speech conditions are split in half. The speech subspace comes from one half, and everything is scored on the other half.
- 200 splits; 40 per jackknife deletion (`code/rev1.py`, `code/rev1b.py`).

**Zero-shot decoders** (`code/confirm.py: zero_shot`; uniform-removed variant in `code/explore5.py: zs_gain`).
- Features: the trial mean over 0-1 s of the channels. Classifier: LDA with Ledoit-Wolf shrinkage, trained only on the named orofacial classes.
- AUC is computed over single speech trials. The p-value comes from one-sided permutation of the speech labels at the condition level.
- Specificity: axes trained on random partitions of the 33 movements, with the same set sizes.

**Sentences** (`code/confirm4.py`). There are no repeated conditions, so the signal covariance is the symmetrised 40 ms-lag auto-covariance of unsmoothed tx1. Sentences are split into random halves. This measure is not condition-dependent.

**Pre-registrations** (`files/prereg/`, self-attested, hashed before each run):
- PREREG.md (06:40Z): primary.
- PREREG2.md (06:58Z, sha256 `e1d2c1fd…`): vowel vs consonant split and vowel chart.
- PREREG3.md (07:03Z, sha256 `1a04d9f0…`): held-out word session, per array.
- PREREG4.md (07:25Z, sha256 `4c5fbbcd…`): diagnostic words and sentences.

PREREG2-4 were written after earlier results had been seen. The pre-registered `confirm.py` is shipped as `files/prereg/confirm_prereg_4228c571.py`; its sha256 matches CODE_SHA256.txt. Its diff to the final file is in `confirm_prereg_to_final.diff`: a guard for nboot = 0, and the null p-values computed before the bootstrap. Deviations are listed in DEVIATIONS.md.

## Internal review (before submission)

An independent reviewer agent re-implemented R from scratch and got 0.329-0.330 against our 0.331 (04.26: 0.327; words: 0.176). It found no leakage: the cross-validated covariance trace with shuffled labels is 0.007 ± 0.030, against 2.33 for real data. It raised two important points, and we checked both with our own code (`code/explore5.py`):
1. **The self-ceiling uses the same conditions it is scored on.** This led to the held-out-condition ceiling above.
2. **The plain lips-vs-tongue axis carries a uniform (overall activity) component, cosine −0.21.** Labial syllables have higher mean activity than lingual ones, so this component masks consonant transfer. Removing it raises consonant AUC to 0.71 and 0.82. It also removed a claim from our earlier exploratory analysis: the superior array's apparent "anti-alignment" for consonant place was this artifact, and we withdrew the claim.

The vowel results survived the reviewer's checks: block and trial-order covariates, dropping any one condition (AUC 0.85-0.98), and regressing out mean activity, loudness and audio onset. See `files/review/INTERNAL_REVIEW.md`.

## Limitations

- **One person, one study.** T12 has ALS and attempted speech with impaired articulation. Her non-speech movements are attempted, not measured, so the template floor is label-only: no kinematics were recorded.
- **Session timing.** Only one orofacial session exists (2022-04-21). Only the primary phoneme session shares its day. Cross-day comparisons are confounded with drift: the same phoneme task 5 days apart gives R = 0.52.
- **R depends on the ceiling.** Its main uncertainty is which ceiling is fair (0.33 vs about 0.43), not the sampling interval.
- **Few conditions in the calibration tests.** They use 5-23 speech conditions per class. The condition-level permutation p is near its resolution limit for the vowel tests (minimum p 0.004 for 5 vs 5 conditions, 0.03 for 3 vs 4).
- **Loudness.** On 04.26, vowel loudness alone separates rounded vowels (condition-level AUC 0.84).
- **Post hoc results.** The consonant transfer with the uniform direction removed was found post hoc and has no held-out replication: words at +12 days were at chance.
- **Process.** All pre-registrations are self-attested.

## Reproduction

**Quick check from the package root** (stored outputs only; under 10 s): `python files/code/figures.py && python files/code/fig3.py`. This regenerates the three figures from `files/results/`.

**Full rerun.** This needs the Dryad release and has paths under `/home/user/team` (`P` in `code/confirm.py`; data paths in `code/confirm4.py` and `code/explore1.py`/`explore2.py`). In order:
- `code/load.py` for each .mat file;
- `code/dev_planted.py`;
- `code/confirm.py <session> <out>` for the three sessions;
- `code/confirm2.py`, `code/confirm3.py`, `code/confirm4.py`;
- `code/explore1-5.py`, `code/jackknife.py`;
- `code/rev1.py`, `code/rev1b.py`, `code/rev2.py`.

The total is about 2 h on 6 CPU cores. `files/results/` holds every number quoted here, as derived summary statistics. Note that `rev1_jackknife.json` uses k = 9 for the per-array entries; the per-array values quoted above use the pre-registered k80 and come from `rev1b_arrays.json`.

## Data and citations

- Willett et al. 2023 (Nature, doi:10.1038/s41586-023-06377-x) and the Dryad release doi:10.5061/dryad.x69p8czpq (CC0). Both are used.
- Stability context: Hahn et al. 2026 (Nat Med, doi:10.1038/s41591-026-04530-3; data doi:10.5061/dryad.x0k6djj1h; released summary table at github.com/nptl-stanford/array-paper, commit 93beb76b).
- Campaign lessons built on:
  - calibrated behaviour-only template floors and the mode-reuse test (sci:sha256:efa8187b…);
  - task-and-kinematics templates explaining cross-person sharing (sci:sha256:8116b6cb…);
  - a cos/sin template matching decoder transfer (sci:sha256:1eff53a1…).
