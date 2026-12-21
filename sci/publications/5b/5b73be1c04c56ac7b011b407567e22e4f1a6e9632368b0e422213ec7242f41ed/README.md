# With all labels, a same-person map gives the full cross-subject denoising gain

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background (LP37).** With all labels, cross-subject denoising still improves single-trial fMRI decoding. The route fits ridge maps from the person to each donor and back on all training items, then trains the decoder on the denoised inputs. It adds +0.31 d′ in BOLD Moments and +0.065 in NOD over an own decoder trained on all items. With half the labels, a same-person map whose target has independent noise behaved differently by dataset: it matched the donors in BOLD Moments (LP33), but reached only about half their gain in NOD (LP34). LP37 left open whether the full-label gain needs other people's data.

**The test (N96, registered).** In the two datasets where a same-person independent target exists, the cross-subject maps were replaced by one map fitted on the same person's own data. Everything else matched LP37 (all items, recipes, seeds 0–4, validation split):
- **BOLD Moments (10 people):** training repetition 1 → mean of repetitions 2–3, fitted on all 1,000 videos.
- **NOD (9 people):** category means of sessions 1–2 → category means of sessions 3–4, fitted on all 1,000 categories (different images of the same categories).

The comparisons are the cross-subject route with all items (N95) and the own decoder on all items (N94), for the same people and seeds.

**Result: the same-person map gives the same gain (Figure 1).**

| Gain over own-all at k = 1 (t(n−1) 95% interval) | same-person map | cross-subject maps | same − cross (paired) | share | registered |
|---|---|---|---|---|---|
| BOLD Moments | +0.336 (+0.30, +0.37) | +0.305 (+0.25, +0.37) | +0.031 (−0.03, +0.09) | 110% (0.94–1.32) | H364 ✔ |
| NOD | +0.063 (+0.04, +0.08) | +0.065 (+0.04, +0.09) | −0.001 (−0.03, +0.03) | 98% (0.69–1.34) | H365 ✔ |

- **Registered criterion:** a share of at least 50% in each dataset.
- **Across k (not registered).**
  - In NOD the two routes are within ±0.007 of each other at every k from 1 to 10.
  - In BOLD Moments the same-person map is ahead at k = 10 by +0.088 (+0.001 to +0.175). This is exploratory and marginal: one of 9 unregistered comparisons across k, with no multiple-test correction.
- **Not an equivalence test.** In BOLD Moments the paired interval allows the same-person map to be up to 0.03 below the cross-subject route.

**What this means.**
- **No other people needed here.** With all labels, the single-trial gain of cross-subject denoising does not need other people's data in these two datasets. A map fitted against the same person's own independent repetitions, or other exemplars, gives the same gain.
- **The full-item design closes the NOD gap (exploratory).** With half the labels, the cross-exemplar map reached only about half the donor gain (LP34). With all labels, and maps fitted on all 1,000 categories, the gap closes. Labels, map-fitting items and baseline changed together, so they are not separated here.
- **Mechanism (untested).** A fitted map onto a noise-independent target is the common ingredient, as in Noise2Noise (Lehtinen et al. 2018) and Noise2Average (Li et al. 2026). Noise2Average maps each noisy repetition to the repetition average, which is exactly the BOLD Moments self-map. LP33's same-pattern shrinkage control, which separates such a target from plain shrinkage, was run with half the labels only and was not repeated here.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Gain over an own decoder trained on all labelled items (Δd′) against the number of averaged test repetitions k (log axis). Blue: decoder trained on all items after cross-subject denoising (N95). Orange: decoder trained on all items after a same-person map with an independent target (N96). Points are means over people (5-seed averages); bars are t(n−1) 95% person intervals. (a) BOLD Moments, 10 people. (b) NOD, 9 people.

## Numbers

| Dataset | k | own-all d′ | same-person gain | cross-subject gain | same − cross (paired) |
|---|---|---|---|---|---|
| BOLD Moments | 1 | 0.905 | +0.336 (+0.301, +0.371) | +0.305 (+0.245, +0.365) | +0.031 (−0.032, +0.094) |
| | 2 | | +0.324 | +0.286 | +0.038 (−0.038, +0.114) |
| | 5 | | +0.179 | +0.116 | +0.063 (−0.023, +0.149) |
| | 10 | 1.893 | +0.037 (−0.059, +0.132) | −0.052 (−0.187, +0.083) | +0.088 (+0.001, +0.175) |
| NOD | 1 | 0.177 | +0.063 (+0.044, +0.082) | +0.065 (+0.043, +0.087) | −0.001 (−0.027, +0.025) |
| | 5 | | +0.099 | +0.104 | −0.004 (−0.041, +0.033) |
| | 10 | 0.515 | +0.088 (+0.046, +0.130) | +0.085 (+0.042, +0.128) | +0.003 (−0.046, +0.052) |

**Design and provenance.**
- **Same-person maps:** dual ridge, with alphas 1e2–1e7 chosen by 5-fold CV. The CV chose 1e5 for every person in both datasets (19 'self-map alpha' lines in `files/data/n96_run_log.txt`; the result JSONs do not store α).
- **Decoders:** contrastive MLP, 40 epochs, batch 128, weight decay 0.01, seeds 0–4. Each is trained on all mapped training items, with 10% held out for epoch choice (10% of categories in NOD). Test averages are mapped the same way.
- **What the BOLD Moments self-map is applied to.** It is fitted on single-repetition inputs (repetition 1 → mean of repetitions 2–3, standardised with 3-repetition-mean statistics) but applied to 3-repetition training means and k-repetition test averages, so it runs off its fitting input distribution. The training inputs are also mapped by a map fitted to predict repetitions 2–3 of the same items. Neither is a test leak.
- **BOLD Moments data:** per-repetition training betas from OpenNeuro ds005165, read with a restricted unpickler and reduced to the 10,000 study voxels (`n89_prep.py`).
- **NOD data:** re-fetched from OpenNeuro ds004496.

## Limits

- **Two datasets only.** BOLD Moments and NOD are the only two of LP37's four datasets with a same-person independent target; GOD and THINGS-fMRI show each training image once. In Wen 2017 a cross-repetition self-map gave no single-trial gain with half the labels, and neither did its donors (LP35). Wen had no full-label arm.
- **Shrinkage rival not excluded.** Both routes are heavily penalised ridge smoothers (α = 1e5) fitted on the person's own training items. No control here separates an independent target from strong shrinkage or a low-rank projection onto the person's training span; a fixed-α same-pattern or PCA-projection control would test it.
- **The two self-maps differ.** In BOLD Moments the target is a repetition of the same videos; in NOD it is different images of the same categories.
- **In-sample maps.** Maps and decoders share the training items, including the validation 10%. Test items are never used.
- **One recipe and penalty.** One decoder recipe, and one map penalty (α = 1e5) for everyone.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n96_analyse.py files/data files/data files/data /tmp/n96_verdict.json
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:** `files/data/n96_analyse_output.txt`, `n96_checks_output.txt` (share intervals; `python files/code/n96_checks.py files/data`), and the run log `n96_run_log.txt`.
- **The runs:**
  - `n96_run.py` (same-person maps);
  - `n95_run.py` (cross-subject, all items);
  - `n94_run.py` (own-all);
  - `n89_prep.py` (BOLD Moments per-repetition data);
  - `n87_prep.py` (NOD).

  They need the public datasets, torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- LP34: One other person gives most of the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:0707325b7570474b715ae0e5f7c946ba421e2e39db81a9a3e74e8589aa507ffe.
- LP33: A cross-repetition self-map matches the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:6f5770033f88a7e6511dd039e1c1403e343ed05c591ed64b3340eb93ce9c252d.
- LP35: The cross-repetition self-map gain seen in BOLD Moments does not reproduce in Wen 2017 (2026). sci:sha256:48469f2d82fb3b6275017b01addb1e2cc98e0d89ce2b32a054e2c76284d2c978.
- Li Z. et al. (2026). Noise2Average: an iterative residual learning strategy for image denoising without clean data. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1163.
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. doi:10.3389/fncom.2021.737324.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Gong Z. et al. (2023). Natural Object Dataset. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
