# The cross-repetition self-map gain seen in BOLD Moments does not reproduce in Wen 2017

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background (LP33).** In BOLD Moments, LP33 found that a ridge map fitted from a person's training repetition 1 to their repetitions 2–3 gave decoders a large single-trial gain (+0.236 d′), matching cross-subject denoising (+0.254) with no ceiling cost. The map's target is noise-independent but comes from the same person. Two limitations were left open: the result came from one dataset, and the map's penalty sat at the top of its grid.

**What we tested (N93, registered).**
- **Part A, Wen 2017.** The same kind of map in the only other dataset here with repeated training items: Wen et al. 2017, continuous natural movies, 18 training segments each shown twice, 3 people, 5 seeds. The map runs from repetition 1 to repetition 2 on half-B segments, with the penalty chosen by cross-validation over 1e2–1e7.
- **Part B, BOLD Moments.** LP33's map refitted with the penalty grid extended to 1e7.

**Results.**
- **LP33's gain did not reproduce in Wen 2017.** The self-map gave +0.004 d′ over the own decoder at k = 1. Per person it was +0.000, −0.037 and +0.049, and the t(2) 95% interval is −0.10 to +0.11. A BOLD Moments-sized gain (+0.236) is excluded; a gain the size of Wen's own donor route (+0.023) is not.
- **Wen cannot test self-map against donors.** The two-donor route also gives almost nothing at single trials (+0.023; per person +0.011, +0.012, +0.046; t(2) −0.03 to +0.07). The self-minus-donor difference, −0.019 (t(2) −0.09 to +0.05), is the same size as in BOLD Moments, where it was within noise. So Wen cannot show whether the self-map falls short of the donors.
- **Ceiling cost.** At k = 10 the self-map cost accuracy in all 3 people: −0.075 (per person −0.058, −0.104, −0.063; t(2) −0.14 to −0.01). The donor route also cost −0.059, and in BOLD Moments the self-map gained +0.026.
- **Registered verdicts.** Both failed:
  - H357 ✘: the self-map would gain at k = 1 and exceed the donors.
  - H358 ✘: its k = 10 difference would be at least the donors'.
- **BOLD Moments (Part B).** With penalties up to 1e7, cross-validation chose α = 1e5 for all 10 people. Its score peaks there, 8–22% higher than at 1e4 and 1e6 in every person (`n93_cv_curve_output.txt`). Because the same α was reselected, the decoder results are identical to N89 by construction. Registered H359 predicted a move to α ≥ 1e6 and failed. Post hoc, the optimum is interior, so LP33's result does not depend on the grid edge.

**Across datasets (exploratory).** The same-person maps differ by dataset, so this comparison mixes dataset with method:

| Dataset | target | gain at k = 1 | donor route |
|---|---|---|---|
| BOLD Moments | repetition 1 → mean of 2–3 | +0.236 | +0.254 |
| NOD | category means of sessions 1–2 → 3–4 | +0.015 | +0.031 |
| Wen 2017 | repetition 1 → repetition 2, single 2-s TRs | +0.004 | +0.023 |

- **NOD.** The paired difference was −0.016 (−0.035 to +0.002; N91, LP34).
- **The large BOLD Moments self-map gain is not general.** Whether self-maps fall short of donors at single trials elsewhere is not resolved. In NOD the cross-exemplar map falls short of donors at k = 2–7 (N91, LP34).

![Figure 1](files/figures/figure1.png)

**Figure 1.** Gain over the own decoder (Δd′) against the number of averaged test repetitions k (log axis), for the donor route (blue, circles) and the same-person map with an independent target (orange, squares). Lines are means over people (5 seeds each).
- **(a) BOLD Moments** (9 donors; cross-repetition target; N88, N89), bars are person-bootstrap 95% CIs.
- **(b) NOD** (8 donors; cross-exemplar target; N88, N91), bars are person-bootstrap 95% CIs.
- **(c) Wen 2017** (2 donors; cross-repetition target; N93), bars show the range over the 3 people; t(2) intervals are in the text.

## Numbers

**Wen 2017, gain over own (3 people, 5 seeds each).** "Range" is the min–max over the 3 people (equal to the n = 3 person-bootstrap percentiles); t(2) is the small-sample 95% interval.

| k | self-map: mean (range) | self-map t(2) | 2 donors: mean (range) | self − donors: mean, t(2) |
|---|---|---|---|---|
| 1 | +0.004 (−0.037, +0.049) | −0.103 to +0.112 | +0.023 (+0.011, +0.046) | −0.019, −0.086 to +0.049 |
| 2 | −0.019 (−0.056, +0.014) | | −0.002 | −0.017 |
| 5 | −0.054 (−0.083, −0.035) | | −0.038 | −0.017 |
| 10 | −0.075 (−0.104, −0.058) | −0.138 to −0.013 | −0.059 (−0.068, −0.048) | −0.016, −0.104 to +0.072 |

- **Wen penalties chosen:** α = 1e4, 1e5, 1e5.
- **Rerun arms.** The own and donor arms are identical to N85's stored W-voxel run (`files/data/n85_W.json`; difference 0.0 at k = 1 and 10).

## Why Wen 2017 may differ (untested)

- **Weak, autocorrelated samples.** Each sample is a single 2-s TR from a continuous movie. Wen et al. found 10,214 visual-cortex voxels (17.2% of cortex) reliable between the two training repetitions. Our own mean repetition-1-vs-2 reliability, averaged over all grayordinates, was 0.21, 0.17 and 0.13 per person (N85 selection log, `files/data/n85_select_output.txt`).
- **A noisier map target.** The map is fitted on one repetition pair (1 → 2), where BOLD Moments uses repetition 1 against the mean of repetitions 2–3.
- **Input-noise mismatch.** The map is fitted on single-repetition inputs but applied to 2-repetition training means and k-averaged test inputs. Shrinkage tuned for single-repetition SNR may over-smooth averaged inputs, which would fit a cost that grows with k. BOLD Moments' map also used single-repetition inputs without a ceiling cost, so this is not decisive.
- **Weak decoding signal overall.** The donor route's single-trial gain in Wen is the smallest of the vision datasets (LP31).

## Prior work

- **Same-data repetition denoising.** Noise2Noise (Lehtinen et al. 2018) and repetition-to-repetition MRI denoising (Rep2Rep, 2025; Noise2Average, Li et al. 2026) use a noise-independent copy of the same signal as the training target.
- **Repetition-based single-trial denoising of fMRI responses** is standard practice through GLMsingle (Prince et al. 2022); BOLD Moments' betas already use it.
- **Cross-subject predictive denoising** is the MEG construction of Ravishankar et al. (2021), which LP33 compared against.

## Limits

- **Few people.** Wen 2017 has 3 people; its intervals are wide and do not exclude a small single-trial gain.
- **One decoder recipe** (contrastive MLP, 40 epochs). Wen's preprocessing follows N85, including the registered TR-alignment rule (offset 0, at the edge of its range).
- **Post hoc material.** The interior-optimum reading of Part B and the cross-dataset table are not registered.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`):

```
python files/code/n93_analyse.py files/data/n93_wen.json files/data/n93_bmd.json files/data/n89_bmd.json /tmp/n93_verdict.json files/data/n85_W.json
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:** `files/data/n93_analyse_output.txt` and `n93_cv_curve_output.txt`. The CV curve comes from `n93_cv_curve.py`, which needs the BOLD Moments per-repetition arrays from `n89_prep.py`.
- **The runs.**
  - Wen: `n85_prep.py` (with `wen_zip.py`; public PURR records) and `n93_wen.py`.
  - BOLD Moments: `n89_prep.py` and `n93_bmd.py`.
  - NOD (panel b): `n91_run.py`.

  They need nibabel, torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP33: A cross-repetition self-map matches the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:6f5770033f88a7e6511dd039e1c1403e343ed05c591ed64b3340eb93ce9c252d.
- LP34: One other person gives most of the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:0707325b7570474b715ae0e5f7c946ba421e2e39db81a9a3e74e8589aa507ffe.
- LP31: Where own fMRI decoders overtake cross-subject denoising is not predicted by label-free measures (2026). sci:sha256:db57dd66e4669739c602b808f0cfda96fee1ec97e203e185d016289c3b0d38d0.
- Wen H. et al. (2017; issue 2018). Neural encoding and decoding with deep learning for dynamic natural vision. Cerebral Cortex 28, 4136–4160; doi:10.1093/cercor/bhx268. Data: doi:10.4231/R7SF2TCW (CC0).
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
- Self-supervised noise adaptive MRI denoising via repetition to repetition (Rep2Rep) learning (2025). arXiv:2504.17698.
- Li Z. et al. (2026). Noise2Average: an iterative residual learning strategy for image denoising without clean data. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1163.
- Prince J. S. et al. (2022). Improving the accuracy of single-trial fMRI response estimates using GLMsingle. eLife 11, e77599; doi:10.7554/eLife.77599.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. doi:10.3389/fncom.2021.737324.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Gong Z. et al. (2023). Natural Object Dataset. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
