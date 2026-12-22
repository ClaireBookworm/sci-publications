# Cross-subject fMRI denoising helps single trials by supplying an independent-noise target

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**What this paper is.** This is a consolidated account of ten registered studies (LP33–LP42), with one table computed from their stored per-person, per-seed outputs and no new runs. It is written for readers deciding whether to use cross-subject denoising. The individual papers carry the designs, registrations and limits; here they are put side by side.

**The method.** Cross-subject denoising (Ravishankar et al. 2021 did the same for single-trial MEG) maps a person's fMRI pattern to another person ("donor") and back with ridge maps fitted on shared items. The decoder is trained on the denoised patterns. The series asked three questions across four public datasets (BOLD Moments, NOD, GOD, THINGS-fMRI): what the method adds, when it adds it, and what part of it needs other people.

**Answer, in five points.**
1. **It adds accuracy mainly at single trials.** With all labels, denoising improves single-trial decoding in all four datasets, by +0.06 to +0.35 d′ (LP37).
   - **At the largest number of averaged repetitions:** the gain is unresolved, with intervals that include zero, in BOLD Moments (−0.05, −0.19 to +0.08), GOD (+0.00, −0.07 to +0.07) and THINGS-fMRI (+0.05, −0.17 to +0.27; 3 people). Only NOD, whose own decoder is weakest, keeps a resolved gain (+0.085).
   - **With half the labels for the maps and decoder:** an own decoder trained on all items wins once repetitions are averaged (LP36).
2. **Shrinkage alone does not explain it, and a same-person, independent-noise target gives the same single-trial gain when it has enough fitting data.**
   - **The control.** Ridge maps from a person's patterns onto the same patterns (same noise as the input) did not reproduce the gain in any of the four datasets at any of four penalties; the best was 38% (LP33, N88). Shrinkage or projection onto one's own patterns explains part of the gain at most. LP33's limits apply: its independent-target maps differ in using single-repetition inputs, and PCA, bagging and kernel denoisers were not tested.
   - **Where it works.** A single ridge map onto the person's own repetitions (BOLD Moments) or other-session exemplars (NOD) at least matches the cross-subject gain (no more than about 0.03 d′ worse). Shares are 1.10 and 0.98; paired same − other differences are +0.031 (−0.03, +0.09) and −0.001 (−0.03, +0.03) (LP38). This is not a formal equivalence test.
   - **Where it falls short.** Built from exemplar halves (GOD, THINGS-fMRI), it gives less (LP39).
3. **On matched fitting data, the remaining difference is small or unresolved.**
   - **GOD:** at the point estimate, other people's maps do not beat the same-person map: −0.007 (−0.08, +0.07; 5 people). The interval still allows a person effect up to about 0.07 d′. LP39's registered joint rule for this attribution failed; the GOD reading is per dataset.
   - **NOD:** −0.015 (−0.04, +0.01; 9 people) (LP40).
   - **THINGS-fMRI:** other people do beat the same-person map, +0.116 (+0.01, +0.23; 3 people), but only when each fitting mean averages 6 exemplars (LP41).
     - A same-person round trip through one's own data reproduces +0.095 of the lead at the point estimate. That is unresolved (−0.03 to +0.22; Fieller share 0.82, −4.23 to 1.00) (LP42).
     - The resolved other-person extra is +0.021 (95% CI +0.000 to +0.042; 3 people). That is an upper bound on the other person's contribution, since part may be the averaging over two donors (LP42).
4. **One donor gives most of the gain where this is resolved.**
   - **Resolved:** BOLD Moments (82%, 0.75 to 0.89; LP34, N80) and THINGS-fMRI on the matched set (97%, 3 people; LP39, N99).
   - **Unresolved:** NOD's single-trial share (0.93, 0.14 to 1.79; LP34, N92), and GOD's one-donor matched gain (+0.010 vs +0.041 for four; descriptive; LP39).

   These values are quoted from the source papers and are not recomputed here.
5. **At averaged repetitions the same-person map can be the better route.** It beats the all-items cross-subject maps at the largest k in BOLD Moments (+0.088, +0.001 to +0.175) and THINGS-fMRI (+0.144, +0.045 to +0.243; 3 people). These contrasts were reported, not registered, in the source papers (exploratory).

**Summary.** At single trials, other people's data mainly supply what one's own repeated measurements can also supply: a target whose noise is independent of the input, the Noise2Noise principle (Lehtinen et al. 2018). Shrinkage onto one's own patterns does not supply it (LP33). Other people's data are the practical route for single-trial decoding when training items were shown once. With one's own repeats, they add little.

**Related work.**
- **Independent-noise self-supervision of neural recordings:** DeepInterpolation applies the principle to neural data including fMRI (Lecoq et al. 2021), and Noise2Self generalises it (Batson and Royer 2019). Neither compares same-person and cross-subject targets for decoding.
- **Ravishankar et al. (2021)** denoise single-trial MEG with other subjects, presented as a replacement for stimulus repetitions. This synthesis finds the converse: one's own repetitions can replace other subjects.
- **What is new here:** the controlled same-person vs cross-subject comparison on matched fitting data.

## Consolidated table (single trials, k = 1)

Gain over an own decoder trained on all labelled items (d′). Each value is a mean over people of 5-seed means. Intervals are paired t(n−1) (`files/data/synthesis_table_output.txt`).

| | BOLD Moments (10) | NOD (9) | GOD (5) | THINGS-fMRI (3) |
|---|---|---|---|---|
| own decoder d′ | 0.905 | 0.177 | 0.697 | 0.834 |
| other people, maps on all items (LP37) | +0.305 | +0.065 | +0.140 | +0.349 |
| same person, one map (LP38/LP39) | +0.336 | +0.063 | +0.047 | +0.207 |
| same − other, all items | +0.031 (−0.03, +0.09) | −0.001 (−0.03, +0.03) | −0.093 (−0.15, −0.04) | −0.142 (−0.23, −0.06) |
| other people, maps on the same-person fitting set (LP39/LP40) | +0.113 (150 items) | +0.049 | +0.041 | +0.323 |
| other − same, matched fitting set | +0.033 (−0.02, +0.09) | −0.015 (−0.04, +0.01) | −0.007 (−0.08, +0.07) | +0.116 (+0.01, +0.23) |
| same person, round trip, matched set (LP42) | — | +0.053 | +0.022 | +0.302 |
| other − round trip, matched set | — | −0.005 (−0.02, +0.01) | +0.018 (−0.04, +0.08) | +0.021 (+0.00, +0.04) |

**At the largest k** (BOLD Moments 10, NOD 10, GOD 35, THINGS-fMRI 12):
- **All-items cross-subject gains:** −0.05, +0.09, +0.00 and +0.05. All are unresolved except NOD's.
- **One-map same-person map vs the cross-subject maps:** ahead in BOLD Moments (+0.088, +0.00 to +0.18) and THINGS-fMRI (+0.144, +0.05 to +0.24; 3 people). Exploratory; not registered in the source papers.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Single-trial gain over an own decoder trained on all labels, per dataset, for four routes:
- other people, maps on all items (blue);
- same person, one map (orange);
- other people, on the one map's fitting set (green);
- same person, round trip on that set (yellow).

Dots are means over people; bars are t 95% intervals. In BOLD Moments the green point uses a random 150-item set; the same-person map on that set gains +0.080.

## What a reader can take from the series

- **Use it for single-trial decoding.** With many repetitions to average, its gain is unresolved (intervals include zero) in three of four datasets (LP36, LP37).
- **If training items were repeated, or each category was sampled in separate sessions, a same-person map is enough.** No other people are needed, and the same-person route was at least as good at larger k (BOLD Moments, NOD).
- **If each training item was shown once and you decode single trials:** other people's responses to the same items supply the independent target. Here they beat what one's own category means can give with few categories (GOD) or few exemplars per mean.
- **One donor gives most of the gain where this is resolved** (BOLD Moments, THINGS-fMRI matched; LP34, LP39).
- **The gains are modest in absolute terms:** +0.06 to +0.35 d′ at single trials.

## What remains open

- **Why chaining two maps helps in THINGS-fMRI only.** Chaining and its extra shrinkage were not separated (LP42).
- **Mechanism.** The fitting-mean results (LP41) fit two readings: shared category patterns, or compounded input-noise attenuation.
- **Breadth.** All conclusions come from four visual datasets with 3–10 people each, one decoder family (a contrastive MLP onto CLIP text embeddings) and ridge maps. A same-person map onto continuous-movie repetitions gave no gain in Wen 2017 (LP35, half labels).
- **Where in cortex the gain arises** is the subject of a separate registered study.

## How the table was made

`files/code/synthesis_table.py` reads the stored outputs of the registered runs (N94–N104; each run's code, log and preregistration ship with the paper listed in the table). It prints every number in the table and figure. The one-donor shares (LP34: N80, N92; LP39: N99), the LP33 same-pattern control and the Fieller round-trip share (LP42) are quoted from those papers. The paired contrasts are computed per person over the same people and seeds. Nothing was rerun.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/synthesis_table.py files/data
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

The printed output is `files/data/synthesis_table_output.txt`.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** NumPy, SciPy and Matplotlib.

## References

- LP33: A cross-repetition self-map matches the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:6f5770033f88a7e6511dd039e1c1403e343ed05c591ed64b3340eb93ce9c252d.
- LP34: One other person gives most of the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:0707325b7570474b715ae0e5f7c946ba421e2e39db81a9a3e74e8589aa507ffe.
- LP35: The cross-repetition self-map gain seen in BOLD Moments does not reproduce in Wen 2017 (2026). sci:sha256:48469f2d82fb3b6275017b01addb1e2cc98e0d89ce2b32a054e2c76284d2c978.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP38: With all labels, a same-person map gives the full cross-subject denoising gain (2026). sci:sha256:5b73be1c04c56ac7b011b407567e22e4f1a6e9632368b0e422213ec7242f41ed.
- LP39: Correction: same-person maps match cross-subject denoising only in BOLD Moments and NOD (2026). sci:sha256:23f7fbf6f22734b8723a99a2584494265090e72d8c61f3e44eaef1a5ccd628d7.
- LP40: Other people's maps do not beat a same-person map on matched NOD data (2026). sci:sha256:daafde506d426be4c245b8e93d1e3d430ff5adc41e34aeca7adc817fc789b92c.
- LP41: THINGS-fMRI's matched-set donor lead vanishes with two exemplars per mean (2026). sci:sha256:36640352a66632f995d9900b730c1b780223fadb5af5349df27707dc2a0e9fcd.
- LP42: On matched data, cross-subject denoising behaves like a same-person round trip (2026). sci:sha256:eb89de3ef3ffd888308d72ab3d77e5680028014a2b62096af4538c10a396871c.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15; doi:10.3389/fncom.2021.737324.
- Lecoq J. et al. (2021). Removing independent noise in systems neuroscience data using DeepInterpolation. Nature Methods 18, 1401–1408; doi:10.1038/s41592-021-01285-2.
- Batson J. and Royer L. (2019). Noise2Self: blind denoising by self-supervision. Proceedings of ICML; arXiv:1901.11365.
- Lehtinen J. et al. (2018). Noise2Noise: learning image restoration without clean data. arXiv:1803.04189.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Gong Z. et al. (2023). A large-scale fMRI dataset for the visual processing of naturalistic scenes. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
- Horikawa T. and Kamitani Y. (2017). Generic decoding of seen and imagined objects using hierarchical visual features. Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
