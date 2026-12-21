# Correction: same-person maps match cross-subject denoising only in BOLD Moments and NOD

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**What is corrected.** LP38 ("With all labels, a same-person map gives the full cross-subject denoising gain", sci:sha256:5b73be1c04c56ac7b011b407567e22e4f1a6e9632368b0e422213ec7242f41ed) tested two datasets, BOLD Moments and NOD. In both, a same-person map with a noise-independent target, fitted on all training items, gave the same single-trial gain as cross-subject denoising. Its title states this without that scope.
- **N97.** A registered test in the series' other two full-label datasets, GOD and THINGS-fMRI, shows that the claim does not generalise. There the same-person map, fitted across exemplars of the same category, gives only part of the gain.
- **Scope of "only".** The word refers to these four full-label datasets. In Wen 2017 a same-person cross-repetition map gave no gain, but that test had only half the labels and no full-label arm (LP35, sci:sha256:48469f2d82fb3b6275017b01addb1e2cc98e0d89ce2b32a054e2c76284d2c978).

**Result** (gain over an own decoder trained on all labelled items, single trials; Figure 1). The cross-subject maps were fitted on all training items, except in THINGS-fMRI, where they were fitted on a random half (4,320 items; LP37's amendment).

| Dataset (people) | same-person target | same-person gain | cross-subject gain | share (paired Fieller t interval) | same − cross (t interval) | registered |
|---|---|---|---|---|---|---|
| BOLD Moments (10) | repetition 1 → repetitions 2–3 | +0.336 | +0.305 | 1.10 (0.91–1.37) | +0.031 (−0.03, +0.09) | H364 ✔ (LP38) |
| NOD (9) | sessions 1–2 → 3–4 category means | +0.063 | +0.065 | 0.98 (0.65–1.52) | −0.001 (−0.03, +0.03) | H365 ✔ (LP38) |
| THINGS-fMRI (3) | exemplar half 1 → half 2 concept means | +0.207 | +0.349 | 0.59 (0.44–0.77; range of the 3 people 0.54–0.66) | −0.142 (−0.23, −0.05) | H367 ✔ as a point estimate (share ≥ 50%) |
| GOD (5) | exemplar half 1 → half 2 category means | +0.047 | +0.140 | 0.34 (−0.35–0.76) | −0.093 (−0.15, −0.04) | H366 ✘ |

- **What N97 registered.** A share of at least 50% in each dataset.
  - **THINGS-fMRI** met it as a point estimate only: the Fieller interval (0.44–0.77) includes 50%. The same-person map still fell short of the donors, with 3 of 3 people below.
  - **GOD** did not meet it.
- **Intervals.** Shares carry paired Fieller t(n−1) intervals (`files/code/share_checks.py`). With 3 people, a person bootstrap only reproduces the range of the people, so THINGS-fMRI's bootstrap is reported as that range.
- **The corrected statement.** With all labels, a same-person independent-target map gives the full cross-subject single-trial gain in BOLD Moments and NOD. It gives about 60% of it in THINGS-fMRI and about a third in GOD.
- **Why the shortfall differs (N98–N99, below).**
  - **GOD:** the cross-subject maps' advantage comes, at the point estimate, from their larger item-level fitting set, not from the target being another person.
  - **THINGS-fMRI:** other people's maps add accuracy even on the same fitting set.
- **What stays from LP38.** Its numbers and its two registered results stand.
- **At averaged repetitions (not registered).** In THINGS-fMRI at k = 12, the same-person map is ahead of both the donors (+0.144, +0.05 to +0.24) and the own decoder (+0.195). In GOD nothing is resolved at k = 35.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Gain over an own decoder trained on all labelled items, for denoising with all items through other people's maps (blue) and through a same-person independent-target map (orange). (a) Single trials (k = 1). (b) Each dataset's largest number of averaged repetitions. Bars are means over people (5-seed averages); markers are people.

## Why the shortfall differs: matched fitting sets (N98, registered)

**What differed in N97.** The two routes differed in what their maps were fitted on, as well as in the target person:
- **The same-person maps** used 150 (GOD) or 720 (THINGS-fMRI) category means.
- **The cross-subject maps** used single items: 1,200, or a random 4,320.

**What N98 did** (`files/prereg/N98_matched_fitting_sets.md`).
- **GOD and THINGS-fMRI:** N98 refits the cross-subject route on exactly the same-person map's fitting set (dn-ex). Each person's half-1 category means map to the donor's half-2 means and back, averaged over donors.
- **BOLD Moments:** N98 fits both routes on one random 150 of the 1,000 items.

**What "fitting set" bundles.** The matched set differs from the all-items set in three ways:
- **Size:** 150 vs 1,200 in GOD, and 720 vs 4,320 in THINGS-fMRI.
- **Form:** category means across exemplars vs single items.
- **α grid:** 1e2–1e5 for donor maps vs 1e2–1e7 for self-maps. The chosen self-map α (1e2–1e4) lay inside both grids.

Only the BOLD Moments arm isolates size.

| Dataset (people) | matched fitting set | same-person gain | cross-subject gain, matched | cross-subject gain, all items | same − cross, matched (t interval) | registered |
|---|---|---|---|---|---|---|
| GOD (5) | 150 category means | +0.047 | +0.041 | +0.140 | +0.007 (−0.07, +0.08) | H368 ✔ (matched ≤ 50% of all-items: 0.29) |
| THINGS-fMRI (3) | 720 concept means | +0.207 | +0.323 | +0.349 | −0.116 (−0.23, −0.01) | H369 ✘ (0.93); H370 ✘ |
| BOLD Moments (10) | 150 items | +0.080 | +0.113 | +0.305 | −0.033 (−0.09, +0.02) | H371 ✘ (0.71, Fieller 0.44–1.33); H372 ✔ (0.37) |

- **H370 is a joint rule** across GOD and THINGS-fMRI (same-person ≥ 80% of matched cross-subject in both).
  - **GOD half:** held at the point estimate (1.16), with an unbounded Fieller interval, so it is uninformative.
  - **THINGS-fMRI half:** failed (0.64, Fieller 0.47–0.96).
  - **Registered reading not met.** The prereg's reading ("if H368–H370 hold, the shortfall is attributed to the fitting set") was not met as a whole. The per-dataset reading below splits it by dataset after the fact.
- **GOD (per-dataset reading, not registered as such).**
  - **Matched set:** the cross-subject route gains no more than the same-person map, +0.041 vs +0.047.
  - **Resolved contrast:** restricting the donors to the 150 category means removes their advantage. Matched minus all-items cross-subject is −0.100 (−0.17, −0.03).
  - **Not an equivalence:** the matched same − cross interval (−0.07, +0.08) still allows a donor lead of up to about 70% of the original shortfall, and both matched gains are unresolved from zero.
  - **Reading:** at the point estimate, the GOD shortfall is explained by the fitting set (its size and category-mean form), not by the target person.
- **THINGS-fMRI.** The cross-subject route keeps 93% of its gain on the 720 concept means (Fieller 0.76–0.99). The same-person map still falls short of it, at 0.64 and −0.116 (−0.23, −0.01), with 3 of 3 people below. Here other people add accuracy on the same fitting data; this rests on 3 people.
- **BOLD Moments.** Reducing the fitting set to 150 items cuts both routes:
  - **Same-person map:** to about a quarter of its all-items gain (0.24, Fieller 0.15–0.32).
  - **Cross-subject route:** to about a third (0.37, 0.20–0.52).
  - **Matched comparison:** the same-person map gets 0.71 of the matched cross-subject gain (Fieller 0.44–1.33), so H371 (≥ 0.8) failed. The difference is not resolved.
  - **At 10 averaged repetitions:** both 150-item maps cost accuracy (−0.20 and −0.17).
- **Not an averaging effect (N99, registered; `files/prereg/N99_single_donor_matched.md`).** On the THINGS-fMRI matched set, one donor keeps 97% of the two-donor gain (+0.314 vs +0.323; H373 ✔).
  - **One donor vs the same-person map:** one donor exceeds it by +0.107 (t interval −0.005 to +0.218; H374 ✔ as a point prediction), with all 6 target–donor pairs ahead.
  - **Series precedent:** this extends the series' earlier single-donor result in BOLD Moments and NOD ("One other person gives most of the single-trial gain from cross-subject fMRI denoising", sci:sha256:0707325b7570474b715ae0e5f7c946ba421e2e39db81a9a3e74e8589aa507ffe) to a matched fitting set.
  - **Rival readings:** variance reduction by averaging ridge fits (arXiv:2405.00592; arXiv:2210.11445) and across-subject ensembles (Aggarwal et al., arXiv:2407.12056) predicted a larger loss from dropping to one donor. That loss did not occur.
  - **GOD (descriptive):** one donor gives +0.010 against +0.041 for four, and the same-person map gives +0.047; none of these is resolved from zero.
- **What this changes.** The corrected statement above stands.
  - **Fitting set:** its size, and in GOD its category-mean form, sets most of the gain in GOD and BOLD Moments.
  - **Person:** a same-person deficit on equal data is resolved only in THINGS-fMRI (3 people).
  - **Prior work:** this agrees with reports that cross-subject ridge alignment degrades as the shared set shrinks (Ferrante et al., arXiv:2309.00627). It also agrees with the higher sample cost of noisy-target training (Klug et al., arXiv:2305.19079).

## Related work

- **Same-person, noise-independent targets.** Noise2Noise (Lehtinen et al. 2018) and Noise2Average (Li et al. 2026) train denoisers with such targets. DeepInterpolation (Lecoq et al. 2021) does so for fMRI, on the GOD data itself, but in time per voxel and without a decoding test.
- **Cross-subject predictive denoising of single trials** was shown in MEG (Ravishankar et al. 2021).
- **The gap filled here.** None of these compares a same-person map with donor maps on the same fitting set.

## Design (N97; as LP38 for the other two datasets)

- **Exemplar halves.** GOD and THINGS-fMRI show each training image once. Each person's standardised training responses are split, within each category, into two halves of its exemplars, alternating by sorted image id: GOD 8 images per category, 150 categories; THINGS-fMRI 12 images per concept, 720 concepts.
- **Map.** Dual ridge from half-1 to half-2 category means, alphas 1e2–1e7 by 5-fold CV. The chosen α was 1e2–1e4 in GOD and 1e4 in THINGS-fMRI (`files/data/n97_run_log.txt`).
- **Decoder.** Trained on the mapped responses of all training items, with the N78 20-epoch default recipe, seeds 0–4 and 10% held out for epoch choice. Test averages are mapped the same way.
- **Comparisons.** Cross-subject denoising with all items (N95, LP37) and the own decoder on all items (N94, LP36), for the same people and seeds.

## Limits

- **The same-person targets differ by dataset.** BOLD Moments uses repeated videos; NOD, GOD and THINGS-fMRI use other exemplars of the same category. Exemplar-half maps in GOD and THINGS-fMRI are fitted on fewer exemplars per category (4 or 6) than NOD's sessions (2 per half, but 1,000 categories). N98 separates fitting set from person in GOD and THINGS-fMRI, but not target type (repetition vs exemplar).
- **Small samples.** THINGS-fMRI has 3 people (t intervals with 2 df), and its cross-subject maps were fitted on half the items (LP37's amendment). The surviving person effect rests on THINGS-fMRI alone. GOD's matched gains are not resolved from zero.
- **One decoder recipe per dataset**, and maps that share training items with the decoder.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n97_analyse.py files/data files/data files/data /tmp/n97_verdict.json
python files/code/share_checks.py files/data
python files/code/n98_analyse.py files/data files/data files/data files/data /tmp/n98_verdict.json
python files/code/n99_analyse.py files/data files/data files/data files/data /tmp/n99_verdict.json
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **`share_checks.py`** prints the Fieller, bootstrap and per-person shares for every table.
- **Printed outputs:** `files/data/n97_analyse_output.txt`, `n96_analyse_output.txt`, `n98_analyse_output.txt`, `n99_analyse_output.txt` and `share_checks_output.txt`.
- **The runs:**
  - `n97_run.py` (GOD, THINGS-fMRI), `n96_run.py` (BOLD Moments, NOD), `n98_run.py` (matched fitting sets) and `n99_run.py` (single donors), with logs in `files/data/n98_run_log.txt` and `n99_run_log.txt`;
  - `n95_run.py` (cross-subject, all items) and `n94_run.py` (own-all).

  They reuse the shipped `n83_run.py`, `n78_god.py`, `n78_things.py`, `n87_run.py` and `n88_lib.py`, and need the public datasets (OpenNeuro ds005165, ds001246, ds004192, ds004496), torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP38: With all labels, a same-person map gives the full cross-subject denoising gain (2026). sci:sha256:5b73be1c04c56ac7b011b407567e22e4f1a6e9632368b0e422213ec7242f41ed.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- LP35: The cross-repetition self-map gain seen in BOLD Moments does not reproduce in Wen 2017 (2026). sci:sha256:48469f2d82fb3b6275017b01addb1e2cc98e0d89ce2b32a054e2c76284d2c978.
- One other person gives most of the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:0707325b7570474b715ae0e5f7c946ba421e2e39db81a9a3e74e8589aa507ffe.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15; doi:10.3389/fncom.2021.737324.
- Li Z. et al. (2026). Noise2Average: an iterative residual learning strategy for image denoising without clean data. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1163.
- Lecoq J. et al. (2021). Removing independent noise in systems neuroscience data using DeepInterpolation. Nature Methods 18, 1401–1408; doi:10.1038/s41592-021-01285-2. (A self-supervised fMRI denoiser trained on ds001246, the GOD data; it denoises in time per voxel and does not test decoding.)
- Klug T., Atik D. and Heckel R. (2023). Analyzing the sample complexity of self-supervised image reconstruction methods. arXiv:2305.19079.
- Patil P., Du J.-H. and Kuchibhotla A. K. (2023). Bagging in overparameterized learning: risk characterization and risk monotonization. arXiv:2210.11445.
- Atanasov A., Zavatone-Veth J. A. and Pehlevan C. (2024). Scaling and renormalization in high-dimensional regression. arXiv:2405.00592.
- Aggarwal H., Al-Shikhley L. and Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- Ferrante M. et al. (2023). Through their eyes: multi-subject brain decoding with simple alignment techniques. arXiv:2309.00627.
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
- Horikawa T. and Kamitani Y. (2017). Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Gong Z. et al. (2023). Natural Object Dataset. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
