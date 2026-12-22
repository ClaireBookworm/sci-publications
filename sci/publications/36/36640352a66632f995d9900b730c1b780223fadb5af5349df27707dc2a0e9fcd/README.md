# THINGS-fMRI's matched-set donor lead vanishes with two exemplars per mean

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background.** Cross-subject denoising maps a person's fMRI pattern to other people ("donors") and back, then decodes the denoised pattern. LP39 refitted the donor maps on exactly the fitting set of a same-person map with a noise-independent target: category means of one half of each category's exemplars mapped to the other half.
- **THINGS-fMRI:** the donors stayed ahead of the same-person map at single trials by +0.116 d′ (t interval +0.01 to +0.23; 3 people).
- **GOD:** no lead.
- **NOD (9 people; LP40):** no lead either (−0.015, −0.037 to +0.008).

**One design difference.** Each fitting mean averages 6 exemplars per half in THINGS-fMRI, 4 in GOD and 2 in NOD. The datasets also differ in the number of means (720, 150 and 1,000), so the across-dataset ordering is at most suggestive.

**Question (N101 and N102, registered).** In THINGS-fMRI, does the donor lead survive when each fitting mean averages only 2 exemplars per half?
- **N101:** means built from 4 of each concept's 12 exemplars.
- **N102:** pair means built from all 12, which keeps every image behind the maps.

**Answer at single trials: no, in both designs.**
- **N101 (4 images per concept):** the lead is −0.022 (−0.15, +0.11).
- **N102 (all images):** the lead is −0.008 (−0.12, +0.11). The change from 6 per half is −0.124 (−0.144, −0.104).

So the lead vanishes with two exemplars per mean even when the maps see every image. At single trials the averaging per mean, not the number of images behind the maps, sets it. The number of fitting means (2,160 vs 720 in N102) is not held fixed.

## Result (single trials, k = 1)

Gain over an own decoder trained on all labelled items, THINGS-fMRI. Values are means over 3 people, each a 5-seed mean. Intervals are t(2) (`files/data/n101_checks_output.txt`, `n101_analyse_output.txt`). In each row both routes are fitted on the same means.

| Fitting means (per half) | same-person map | other people's maps | donor lead (t interval) | people with donors ahead |
|---|---|---|---|---|
| 6 exemplars per mean; 720 means; all 8,640 images (N97/N98, LP39) | +0.207 (+0.11, +0.31) | +0.323 (+0.15, +0.50) | +0.116 (+0.01, +0.23) | 3 of 3 |
| 2 per mean; 720 means; 4 images per concept (N101) | +0.203 (−0.01, +0.42) | +0.181 (+0.01, +0.35) | −0.022 (−0.15, +0.11) | 1 of 3 |
| same, donor α grid from 1e0 (N101a) | +0.203 | +0.177 (−0.00, +0.36) | −0.027 (−0.16, +0.11) | 1 of 3 |
| 2 per mean; 2,160 pair means; all 8,640 images (N102) | +0.259 (+0.21, +0.31) | +0.251 (+0.09, +0.41) | −0.008 (−0.12, +0.11) | 1 of 3 |

For reference, the donor route with maps on all single items (LP37) gains +0.349. The own decoder's single-trial d′ is 0.83.

| Registered prediction | Result | Verdict |
|---|---|---|
| H379 (N101): with 2 per half, the donor lead is ≤ half the 6-per-half lead (≤ +0.058) | −0.022 | ✔ |
| H380 (N101): both routes gain less with 2 per half | donors +0.181 < +0.323 (3 of 3 people). Same-person +0.203 < +0.207, held by 0.004 at the mean (−0.004, −0.12 to +0.11), lower in only 1 of 3 people | ✔ (same-person half by point estimate only) |
| H381 (N101a amendment): with the donor grid extended down to 1e0, the lead stays ≤ +0.058 | −0.027 | ✔ |
| H382 (N102): with pair means from all images, the lead is ≤ +0.058 | −0.008 | ✔ |
| H383 (N102): the donor route gains more with pair means from all images than in N101 | +0.070 (+0.034, +0.105) | ✔ |

![Figure 1](files/figures/figure1.png)

**Figure 1.** THINGS-fMRI gains over the own decoder at single trials, for the same-person map (orange) and other people's maps (blue), with each pair of routes fitted on the same means. Thin lines are people; thick lines are means.

- **At single trials, the lead vanishes with two exemplars per mean, whatever images are used.** Going from 6 to 2 exemplars per mean, with 4 images per concept, changes the lead by −0.139 (−0.26, −0.02). With all images the change is −0.124 (−0.144, −0.104).
- **What N102 adds.**
  - **More images help the donor route:** +0.070 (+0.034, +0.105), 3 of 3 people. The same-person map's change is not resolved: +0.055 (−0.12, +0.23).
  - **The lead loss splits between both routes.** From 6 per mean to N102 pair means, the donor route fell −0.072 (−0.107, −0.038; 3 of 3) and the same-person map rose +0.052 (−0.003, +0.106; 3 of 3). The donor fall alone would leave a lead of +0.044, within H382. The self rise may reflect the 3× more fitting means.
  - **But they do not restore the lead.** N101 alone could not separate "more exemplars per mean" from "more images behind the maps" (both reviewers' main challenge). N102 shows that, at single trials, the number of images is not what sets the lead.
- **At single trials, the donor route is the one that depends on averaging per mean.** From 6 to 2 per mean (N101), the donor route changes by −0.142 (−0.15, −0.13), and the same-person map by −0.004 (−0.12, +0.11).
- **With all images (N102 vs 6 per mean).** The donor gain falls by −0.072 (−0.107, −0.038) and the same-person gain rises by +0.052 (−0.003, +0.106), both in 3 of 3 people. The rise may come from the 3× more fitting means.
- **No shared session noise.** In THINGS-fMRI each concept's 12 exemplars come from 12 different sessions, and the two halves share no session (0 of 720 concepts, all 3 people; `things_session_check_output.txt`). This holds for every fitting set here.

## At averaged repetitions (registered "also reported"; exploratory)

The k = 1 picture does not hold at averaged test repetitions (`n101_checks_output.txt`, "every k").

| k | lead, 6 per mean | lead, 2 per mean (N101) | lead, 2 per mean, all images (N102) | same-person change, 6 → 2 (N101) | donor change, 6 → 2 (N101) |
|---|---|---|---|---|---|
| 1 | +0.116 (+0.01, +0.23) | −0.022 | −0.008 | −0.004 (1 of 3 lower) | −0.142 (3 of 3 lower) |
| 2 | +0.066 (−0.14, +0.27) | −0.001 | −0.072 | −0.041 (2 of 3) | −0.108 (3 of 3) |
| 3 | +0.044 (−0.18, +0.27) | +0.014 | −0.107 | −0.064 (3 of 3) | −0.094 (3 of 3) |
| 6 | −0.033 (−0.25, +0.18) | +0.029 | −0.172 | −0.117 (3 of 3) | −0.055 (3 of 3) |
| 12 | −0.108 (−0.32, +0.10) | +0.043 | −0.241 (−0.44, −0.04) | −0.159 (3 of 3) | −0.008 (1 of 3) |

- **The 6-per-half donor lead exists only at single trials.** It is not resolved at any k ≥ 2.
- **From k = 6, the same-person map is the route that loses more with 2 per mean.** It is lower in all 3 people at k = 6 and 12 (k = 12: +0.195 → +0.036). At k = 3 both routes fall in all 3 people. The change in lead is not resolved at any k ≥ 2.
- **With pair means from all images, the same-person map leads at averaged repetitions.** At k = 12 the donor route costs accuracy (−0.113) and the lead is −0.241 (−0.44, −0.04).
- **So "only the donor route depends on exemplars per mean" is a single-trial statement.**

## Related work

- **Same-person, noise-independent targets** follow the Noise2Noise principle (Lehtinen et al. 2018).
- **Category structure.** Typical exemplars evoke patterns closer to the category's central tendency in object-selective cortex (Iordan et al. 2016). Averaging more exemplars moves a fitting mean toward that central tendency.
- **The pseudo-trial literature** describes the trade-off between averaging and sample count for decoders (Scrivener et al. 2023). It does not cover cross-subject vs same-person maps.
- **The gap filled here.** No prior work we found varies exemplars per fitting mean in a same-person vs donor map comparison.
- **Queries** (N101 and N102 preregistrations):
  - "number of exemplars averaged category prototype fMRI pattern reliability";
  - "within-category exemplar variability THINGS-fMRI object concept representations";
  - "self-supervised denoising target averaging more noisy samples per target improves Noise2Noise";
  - "idiosyncratic versus shared category representations across individuals fMRI exemplar averaging";
  - "category-level hyperalignment training on condition averages versus single trials";
  - "ridge regression alignment more training samples noisier versus fewer averaged samples tradeoff fMRI";
  - "trial averaging versus more single trials training data decoding signal-to-noise tradeoff";
  - "pseudo-trials averaging subsets of trials classifier fMRI MEG decoding accuracy";
  - "errors-in-variables ridge regression noisy inputs attenuation alignment between subjects";
  - "number of distinct stimuli versus repetitions for training cross-subject alignment fMRI".

## Design

- **Data.** THINGS-fMRI (Hebart et al. 2023; OpenNeuro ds004192): 3 people, 8,640 training images (720 concepts × 12 exemplars, each shown once) and 100 test images × 12 repetitions. The voxel set and CLIP ViT-L/14 text targets are as in LP37–LP39.
- **6 per mean (N97/N98, LP39).** Within each concept, sorted by stimulus id, half 1 = positions 0, 2, …, 10 and half 2 = 1, 3, …, 11, giving 720 means per half.
  - **Same-person map:** α grid 1e2–1e7; chose 1e4.
  - **Donor maps:** α grid 1e2–1e5 (the n88_lib default); chose 1e4 for all 6 pairs (`n98_run_log.txt`).
- **2 per mean, 4 images per concept (N101).** The first 4 exemplars by sorted id. Half 1 = positions 0 and 2; half 2 = positions 1 and 3. That gives 720 means per half.
- **2 per mean, all images (N102).** Each half of N97's split is cut into 3 consecutive pairs: half 1 (0,2), (4,6), (8,10); half 2 (1,3), (5,7), (9,11).
  - **Samples:** fitting sample j maps the mean of half-1 pair j to the mean of half-2 pair j. That gives 2,160 samples, ordered by concept, then pair, so cross-validation folds group whole concepts.
- **Maps (N101, N102).**
  - **Same-person map:** half-1 means → half-2 means.
  - **Donor maps:** own half-1 means → each donor's half-2 means and back, averaged over the 2 donors.
  - **Penalty:** one dual-ridge α grid per experiment, 1e2–1e7 (N101) or 1e0–1e7 (N102), chosen by 5-fold CV. The chosen values are in `n101_checks_output.txt`: in N102, 1e5 throughout, except one 1e4.
- **N101a** (registered after N101, before its own run). Three N101 donor pairs chose the grid floor (1e2). N101a reruns them with alphas from 1e0.
  - **α chosen:** they chose the new floor (1e0).
  - **Result:** the donor route changed by −0.004 (−0.014, +0.006).
- **Decoder.** Trained on all 8,640 mapped training items with the N97/N98 recipe: N78 20-epoch default, seeds 0–4, the same 10% validation split. Test averages are mapped the same way and scored by retrieval d′.
- **Comparisons.** The all-items donor route (N95; LP37) and the own decoder (N94; LP36), for the same people, seeds and splits.

## Not shown

Why fewer exemplars per mean remove the donor lead at single trials. Two readings fit:

1. **Shared category patterns.** A 6-exemplar mean is closer to a category-level pattern shared across people, and the two chained donor maps preserve more of it.
2. **Compounded input-noise attenuation.** Both donor maps take noisy category means as inputs, so ridge attenuation from input noise compounds over two maps, against one for the same-person map. Three times the noise variance per mean (2 vs 6 exemplars) then hurts the donor route more, with no shared pattern needed.

N102 does not separate these: both predict a lost lead with 2-exemplar means from all images.

## Limits

- **3 people.** All intervals have 2 degrees of freedom.
- **Single trials only.** The result is a single-trial result; at averaged repetitions the pattern differs (above).
- **Means and images.** N101 cuts both exemplars per mean and images behind the maps (2,880 vs 8,640). N102 restores the images but triples the number of fitting means (2,160 vs 720). The number of means and the averaging per mean are not separated.
- **One dataset manipulated, two levels.** Only 6 and 2 exemplars per mean were tested in THINGS-fMRI; 3–5 were not. GOD (4 per half, 150 means) shows no lead, so the title states that the lead vanishes at 2, not that 6 is required. NOD cannot be raised to 6 (4 training exemplars per category).
- **α at the grid floor** for 3 of 6 donor pairs in N101 and N101a; the outcome did not change between floors. The comparator donor maps (N98) used a narrower grid (1e2–1e5) but chose 1e4, inside it. The same-person maps chose heavy penalties (1e4–1e5), which may make them insensitive to noisier targets.
- **Matched fitting data, not a matched model.** The donor route chains two maps and averages two donors; the self route is one map.
- **One decoder recipe; maps share training items with the decoder.**
- **Registration timestamps.** These are local `date -u` stamps with sha256 hashes (`files/prereg/`). The N101 preregistration (stamped 02:12:32Z) cites the session check as "02:20Z". That time was mis-typed in my notebook and copied into the preregistration before hashing. The check actually ran between 02:11:29Z and the stamp. The check is descriptive, and no registered prediction depends on it.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n101_analyse.py files/data files/data files/data files/data files/data /tmp/n101_verdict.json
python files/code/n101_checks.py files/data
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:** `files/data/n101_analyse_output.txt`, `n101_checks_output.txt` (k = 1 table, the N101a/N102 contrasts, every k and α tallies) and `things_session_check_output.txt`. The last needs the THINGS-fMRI stimulus tables: `python files/code/things_session_check.py <dir with stim01-03.tsv>`.
- **The runs:**
  - `n101_run.py`, `n101a_run.py` and `n102_run.py` (logs in `files/data/n101_run_log.txt`, `n101a_run_log.txt`, `n102_run_log.txt`);
  - the comparators `n97_run.py`, `n98_run.py` (logs in `n97_run_log.txt`, `n98_run_log.txt`; THINGS-fMRI lines last), `n95_run.py` and `n94_run.py`.

  They reuse `n78_things.py`, `n88_lib.py` and `decoders.py` (the other shipped scripts serve the comparators' other datasets), and need the public THINGS-fMRI data (OpenNeuro ds004192), torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP40: Other people's maps do not beat a same-person map on matched NOD data (2026). sci:sha256:daafde506d426be4c245b8e93d1e3d430ff5adc41e34aeca7adc817fc789b92c.
- LP39: Correction: same-person maps match cross-subject denoising only in BOLD Moments and NOD (2026). sci:sha256:23f7fbf6f22734b8723a99a2584494265090e72d8c61f3e44eaef1a5ccd628d7.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- Hebart M. N. et al. (2023). THINGS-data, a multimodal collection of large-scale datasets for investigating object representations in human brain and behavior. eLife 12, e82580; doi:10.7554/eLife.82580.
- Iordan M. C. et al. (2016). Typicality sharpens category representations in object-selective cortex. NeuroImage 134, 170–179; doi:10.1016/j.neuroimage.2016.04.012.
- Grootswagers T., Wardle S. G. and Carlson T. A. (2017). Decoding dynamic brain patterns from evoked responses: a tutorial on multivariate pattern analysis applied to time series neuroimaging data. Journal of Cognitive Neuroscience 29(4), 677–697; doi:10.1162/jocn_a_01068.
- Scrivener C. L., Grootswagers T. and Woolgar A. (2023). Optimising analysis choices for multivariate decoding: creating pseudotrials using trial averaging and resampling. bioRxiv; doi:10.1101/2023.10.04.560678.
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
