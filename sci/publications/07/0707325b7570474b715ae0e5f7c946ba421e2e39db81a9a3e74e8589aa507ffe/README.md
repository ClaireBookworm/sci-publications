# One other person gives most of the single-trial gain from cross-subject fMRI denoising

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**The method.** In cross-subject denoising, a person's response pattern is passed through ridge maps into each donor's space and back, and the round trips are averaged. A decoder retrained on such inputs decodes single trials better than the person's own decoder.

**What we asked.** How much does that gain depend on the number of donors, and how close does a same-person map with an independent-noise target come to it? Two datasets have donor-count runs:
- BOLD Moments: N80, 1/2/4/9 donors, 3 random draws, decoder seed 0.
- NOD: N92, 1/2/4 donors with 3 draws, plus 8 donors, seeds 0–2.

The registered predictions in both were at k = 10 only; the single-trial (k = 1) donor-count results below are descriptive.

**Results (Figure 1).**
- **BOLD Moments, single trials (descriptive).** Averaged over random donors, one donor gives 82% of the nine-donor gain: +0.220 vs +0.267, share 0.82 (95% CI 0.75 to 0.89). Pooling adds a small but resolved increment: nine minus one donor = +0.047 (+0.029 to +0.065), with nine ahead in 10/10 people.
- **NOD, single trials (descriptive).** There is no detectable donor-count effect (eight minus one donor +0.002, CI −0.013 to +0.016). The single-trial signal is too weak to resolve the share (0.93, CI 0.14 to 1.79).
- **NOD at 10 averaged repetitions (registered N92).** One donor gave +0.070 and eight gave +0.067 (share 1.04, CI 0.58 to 1.86), so the prediction that donor count matters (H355: one donor ≤ 60% of eight) failed. This is the registered support in NOD.
- **BOLD Moments ceiling cost at k = 10 (registered N80, seed 0).** The cost was slightly smaller with more donors: −0.205 with one, −0.169 with nine, difference +0.036 (+0.011 to +0.063).
- **Single donors vary.** Shares of the nine-donor gain from single random donors ranged from 0.37 to 1.21 per draw in BOLD Moments. In NOD, 8 of 27 single-donor draws gave no single-trial gain (BOLD Moments: 0 of 30).

**Same-person maps.** These are fitted from one set of the person's own presentations to an independent set: training repetition 1 → repetitions 2–3 in BOLD Moments (N89), category means of sessions 1–2 → sessions 3–4 in NOD (N91).
- **BOLD Moments.** The self-map was indistinguishable from one donor at single trials: +0.234 vs +0.220, paired −0.014 (−0.07 to +0.06). This is not an equivalence test. At k = 10 it had the smaller ceiling cost (−0.080 vs −0.205; paired +0.124), which is reported, not registered, and comes from seed 0.
- **NOD.** On seeds 0–2 it reached about two-thirds of the eight-donor gain. Self-map minus eight donors was −0.010 (−0.028 to +0.009) at k = 1 and −0.023 (−0.065 to +0.017) at k = 10. On all five seeds (N91) the shortfall was resolved only at k = 2–7. Registered H356 (|one donor − self-map| ≤ 0.02 at k = 10) failed narrowly (+0.026).

**For practice.** Averaged over random donors, most of the single-trial gain from cross-subject denoising comes from one other person's responses to shared training stimuli. In BOLD Moments, pooling nine people adds +0.05 d′. Individual donors vary, and in NOD the effect is too weak to size precisely.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Gain over the own decoder (Δd′) against the number of donors (log axis), at single trials (blue, circles) and at 10 averaged test repetitions (orange, squares). Points are means over people (single-donor points also average 3 random draws), with person-bootstrap 95% CIs. Dashed lines and bands are the same-person self-map (mean and 95% CI) at k = 1 (blue) and k = 10 (orange): cross-repetition in BOLD Moments, cross-exemplar in NOD. (a) BOLD Moments, 10 people, decoder seed 0. (b) NOD, 9 people, seeds 0–2.

## Numbers

| | k | 1 donor | 2 | 4 | all (9 / 8) | all − 1 donor (paired) | self-map | 1 donor − self (paired) |
|---|---|---|---|---|---|---|---|---|
| BOLD Moments | 1 | +0.220 | +0.233 | +0.240 | +0.267 | +0.047 (+0.029, +0.065) | +0.234 | −0.014 (−0.07, +0.06) |
| | 10 | −0.205 | −0.186 | −0.172 | −0.169 | +0.036 (+0.011, +0.063) | −0.080 | −0.124 (−0.21, −0.04) |
| NOD | 1 | +0.027 | +0.026 | +0.029 | +0.029 | +0.002 (−0.013, +0.016) | +0.019 | +0.008 (−0.02, +0.04) |
| | 10 | +0.070 | +0.052 | +0.068 | +0.067 | −0.003 (−0.040, +0.032) | +0.044 | +0.026 (−0.03, +0.08) |

- **Seeds.** The self-maps are restricted to the donor-count seeds: seed 0 in BOLD Moments, seeds 0–2 in NOD.
- **On all five seeds** (LP33; N91), the BOLD Moments self-map recovers 93% of the nine-donor gain at k = 1. The NOD self-map recovers 47% at k = 1 and 52% at k = 10 of the eight-donor gain.
- **Determinism.** The rerun own arms match: N80 vs N89 at seed 0 exactly, and N92 vs N88 on seeds 0–2.
- **Uncertainty and spread** come from `files/data/synth_checks_output.txt`, which is post hoc.

**Registered verdicts.**
- **N92 (NOD, k = 10).**
  - H355 ✘: one donor ≤ 60% of eight was predicted; observed 104%.
  - H356 ✘, narrowly: |one donor − self-map| ≤ 0.02 was predicted; observed +0.026.
- **N80 (BOLD Moments, k = 10; LP29).** H325 ✘: the cost does not grow with donors. H326 ✘.
- **N89 (BOLD Moments; LP33).** H352 ✔: the self-map recovered at least 50% of the donor gain at k = 1.
- **N91 (NOD).** H353 ✔: at least 50% at k = 10 (52%). H354 ✘: 47% at k = 1.

## Prior work

- **Ravishankar et al. (2021, MEG).** Their Section 3.2 and Fig. 3 report that the estimate averaged over all source subjects beats every single-source estimate. We find the pooling benefit at the decoder level to be small in fMRI (+0.05 d′ in BOLD Moments) or undetectable (NOD).
- **Single-reference alignment** already works for new-subject decoding: Thual et al. (2023, App. A.6) and MindAligner (Dai et al. 2025).
- **Banville et al. (2025)** report little gain from adding subjects in decoding scaling.
- **What this paper adds:**
  - a donor-count curve for the cross-subject denoising gain in two fMRI datasets;
  - the ceiling cost's behaviour across donor counts;
  - a direct comparison of one donor with a same-person independent-noise map in the same people.

## What changes in earlier papers

LP33 found that in BOLD Moments a cross-repetition self-map matches the donor route's single-trial gain; its title stands. In NOD the analogous cross-exemplar map falls short of the donors, with the shortfall resolved only at k = 2–7 on five seeds. So "a noise-independent same-person target is all that is needed" is not shown beyond BOLD Moments.

## Limits

- **Two datasets.** NOD's single-trial signal is weak (own d′ about 0.1–0.3), so its single-trial shares are not resolved.
- **Seed 0 only for BOLD Moments donor counts.** N80 used decoder seed 0 only, which LP29 found to be the most extreme seed at k = 10. The k = 10 cost trend and the self-map's k = 10 advantage may not be typical.
- **Random donor draws.** The 1–4-donor draws are random (3 each), not exhaustive, and single donors vary (see Results).
- **Penalty saturation.** In NOD the ridge penalties sat at the top of the grid, so the flat donor-count curve may partly reflect penalty saturation.
- **The NOD self-map is confounded with data amount.** It is fitted on sessions 1–2 → 3–4 (about half the person's training data, and different exemplars), while donor maps use all of it.
- **One decoder recipe:** contrastive MLP, 40 epochs.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`):

```
python files/code/synth_donors.py files/data /tmp/synth_donors.json /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
python files/code/synth_checks.py files/data
python files/code/n92_analyse.py files/data/n92_nod.json files/data/n88_nod.json files/data/n91_nod.json /tmp/n92_verdict.json
python files/code/n91_analyse.py files/data/n91_nod.json files/data/n88_nod.json /tmp/n91_verdict.json
```

- **Printed outputs:** `files/data/synth_donors_output.txt`, `synth_checks_output.txt`, `n92_analyse_output.txt`, `n91_analyse_output.txt` and `n80_analyse_output.txt`.
- **The runs:**
  - `n80_bmd.py`;
  - `n89_prep.py` and `n89_run.py`;
  - `n91_run.py` and `n92_run.py`.

  They reuse `n83_run.py`, `n87_run.py` and `n88_lib.py`, and need the public datasets (OpenNeuro ds005165, ds004496), torch and transformers. `safe_pickle.py` is the restricted unpickler.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP33: A cross-repetition self-map matches the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:6f5770033f88a7e6511dd039e1c1403e343ed05c591ed64b3340eb93ce9c252d.
- LP32: Cross-subject denoising stays ahead of own fMRI decoders over ten repetitions in NOD (2026). sci:sha256:64c72cb0afec384f144d34920185fbd81200a709b767daf631d8f3cc192cb152.
- LP29: Cross-subject fMRI denoising trades ceiling for single trials only in video (2026). sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15, 737324; doi:10.3389/fncom.2021.737324.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Dai Y. et al. (2025). MindAligner: explicit brain functional alignment for cross-subject visual decoding from limited fMRI data. arXiv:2502.05034.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Gong Z. et al. (2023). Natural Object Dataset. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
