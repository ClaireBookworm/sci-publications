# With all labels, cross-subject fMRI denoising still improves single-trial decoding

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background.** LP36 found that an own decoder trained on all labelled items beats the usual cross-subject denoising route once test repetitions are averaged. In that route, the decoder is trained on half the labels, and maps are fitted on the other half's unlabelled responses. Whether denoising still helps when its decoder also gets all the labels was the open question.

**The test (N95, registered).** In four datasets (BOLD Moments, GOD, THINGS-fMRI, NOD; 27 people; 5 seeds), we fitted the cross-subject ridge maps on all training items (responses only). We then trained the decoder on all denoised training items and denoised the test averages the same way. Test items were never used for maps or decoders. The comparison is the own decoder trained on all items (LP36, N94), for the same people, seeds, recipes and validation split. For memory reasons, THINGS-fMRI's maps were fitted on a random half of its items (registered amendment N95a); its decoder still used all items.

**Results (Figure 1).** Intervals are t(n−1) person intervals. This is a stated deviation: N95 registered person-bootstrap intervals, and t intervals are wider and more appropriate with 3 or 5 people. The bootstrap does not change any conclusion.
- **Single trials (k = 1).** Denoising with all labels beat the all-labels own decoder in every dataset, with every person ahead. Registered H362 ✔ (predicted in at least 3/4 datasets).

  | Dataset | denoised − own-all | t interval | people ahead |
  |---|---|---|---|
  | BOLD Moments | +0.305 | +0.25 to +0.37 | 10/10 |
  | GOD | +0.140 | +0.10 to +0.18 | 5/5 |
  | THINGS-fMRI | +0.349 | +0.19 to +0.51 | 3/3 |
  | NOD | +0.065 | +0.04 to +0.09 | 9/9 |

- **Post hoc: the single-trial gain did not shrink with full labels.** Compared with the half-label gain (denoised − own on half the items), it grew in GOD (+0.075, +0.045 to +0.105; 5/5) and NOD (+0.033, +0.010 to +0.057). It was not resolved in BOLD Moments (+0.051, −0.011 to +0.113) or THINGS-fMRI (+0.035, −0.011 to +0.080). The full- and half-label designs differ in both labels and map size, except in THINGS-fMRI, where map size was matched.
- **All repetitions averaged.** At the largest k, the full-label differences were not resolved in three datasets:

  | Dataset | largest k | full-label difference | t interval | note |
  |---|---|---|---|---|
  | BOLD Moments | 10 | −0.052 | −0.19 to +0.08 | negative in 5/5 seeds; 4/10 people ahead |
  | GOD | 35 | +0.000 | −0.07 to +0.07 | |
  | THINGS-fMRI | 12 | +0.051 | −0.17 to +0.27 | |
  | NOD | 10 | +0.085 | +0.04 to +0.13 | own-all d′ only 0.52, far from its ceiling |

  - **H363 ✘.** The registered ceiling-cost prediction (a negative mean in at least 3/4 datasets) failed. On the same people and seeds, the half-label route's own differences at the largest k were not resolved either: BOLD Moments −0.091 (−0.19 to +0.01), GOD −0.037, THINGS-fMRI −0.008.
  - **No difference between designs at high k.** The change from half to full labels at the largest k was not resolved in any dataset (BOLD Moments +0.039, −0.080 to +0.158).
  - **What the data cannot tell.** They do not distinguish "no ceiling cost" from the earlier half-label cost.
  - **NOD.** Its largest k is not near a ceiling, and its lead with half the labels was already known (LP32; interaction +0.005).

**What this changes.** LP36's practical reading was that denoising pays mainly when labels are missing; it left full-label denoising untested. With all labels, denoising still adds +0.07 to +0.35 d′ at single trials. LP36's title, about the half-label route, stands.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Difference from an own decoder trained on all labelled items (Δd′) against the number of averaged test repetitions k (log axis). Blue: cross-subject denoising with maps and decoder on all items (N95). Orange: the half-label route (N88), shown relative to the same all-labels own decoder (LP36's comparison), not to its own half-label baseline used in the tables. Points are means over people (5-seed averages); bars are t(n−1) 95% person intervals.

## Numbers

| Dataset | k | own-all d′ | denoised, all labels | full-label difference (t interval; people ahead) | half-label difference (dn − own, both half) |
|---|---|---|---|---|---|
| BOLD Moments | 1 | 0.905 | 1.210 | +0.305 (+0.245, +0.365); 10/10 | +0.254 (+0.197, +0.311) |
| | 10 | 1.893 | 1.841 | −0.052 (−0.187, +0.083); 4/10 | −0.091 (−0.193, +0.011) |
| GOD | 1 | 0.697 | 0.837 | +0.140 (+0.097, +0.183); 5/5 | +0.065 (+0.011, +0.119) |
| | 35 | 1.421 | 1.421 | +0.000 (−0.073, +0.074); 3/5 | −0.037 (−0.134, +0.061) |
| THINGS-fMRI | 1 | 0.834 | 1.183 | +0.349 (+0.188, +0.509); 3/3 | +0.314 (+0.171, +0.457) |
| | 12 | 1.821 | 1.872 | +0.051 (−0.170, +0.272); 2/3 | −0.008 (−0.187, +0.170) |
| NOD | 1 | 0.177 | 0.242 | +0.065 (+0.043, +0.087); 9/9 | +0.031 (+0.000, +0.062) |
| | 10 | 0.515 | 0.600 | +0.085 (+0.042, +0.128); 9/9 | +0.081 (+0.045, +0.116) |

- **Outputs:** every k is in `files/data/n95_analyse_output.txt`; the interactions and the per-seed BOLD Moments values are in `n95_checks_output.txt` (post hoc).
- **Design.**
  - **Maps:** dual ridge, alphas 1e2–1e5 by 5-fold CV. They are fitted on all training items: 1,000 videos in BOLD Moments, 1,200 images in GOD, 4,320 of 8,640 images in THINGS-fMRI (N95a), and the 1,000 category means in NOD.
  - **Decoders:** contrastive MLP; 40 epochs for BOLD Moments and NOD, N78's 20-epoch default for GOD and THINGS-fMRI; seeds 0–4. They are trained on all items, with 10% held out for epoch choice (in NOD, 10% of categories).
  - **Comparison:** own-all from N94.
- **Code change during the run.** The run was restructured to fit, apply and discard one donor's maps at a time after THINGS-fMRI ran out of memory. The arithmetic is the same up to summation order. BOLD Moments ran with the earlier code.

## Earlier ceiling costs, for context

Matched-recipe ceiling costs were reported in BOLD Moments (and in LeBel spoken stories) in LP29. The GOD and THINGS-fMRI costs held only for a frozen decoder (LP28). LeBel was not tested here. In BOLD Moments, the full-label interval at k = 10 still includes the earlier cost.

## Prior work

- **Ravishankar et al. (2021)** reported that cross-subject-denoised single-trial MEG decodes and encodes better than the original data. Our construction differs in three ways:
  - the round-trip maps are applied to the person's own responses, with no donor test data;
  - the data are fMRI image and video identification;
  - the comparison is an own decoder trained on all labels.
- **When the person has a lot of data.** Thual et al. (2023) found that aligned decoders do not always reach a single-subject model when the left-out person has a lot of data. MindEye2 (Scotti et al. 2024) pretrains on shared subjects and fine-tunes at full data.
  - **How this result differs:** an all-labels decoder, given cross-subject denoised inputs, still gains at single trials.
- **A related EEG result.** Strangers' priors still added on top of all of a person's own pictures (sciscape a003e639).

## Limits

- **Not specific to other people.** A same-person cross-repetition map matched one donor at single trials with half the labels in BOLD Moments (LP33, LP34). This was not tested with full labels, so the full-label gain may not be specific to other people's data.
- **Two things change at once.** The full- and half-label designs differ in labels and map size, except in THINGS-fMRI.
- **In-sample maps.** Maps were fitted on all training items, including the 10% used for epoch choice, so the decoder's training and validation inputs are in-sample for the maps. Test items were never used.
- **Sample sizes.** 3 to 10 people per dataset; THINGS-fMRI has 3 people and maps on half its items. One decoder recipe per dataset.
- **Provenance.** Registration timestamps are local `date -u` stamps with sha256 hashes. N95a was registered after N95 (12:07Z → 13:03Z); no THINGS-fMRI output existed before it, but this cannot be checked independently.
- **The figure check is version-dependent.** It uses a byte-exact `cmp`, which may fail with other Matplotlib versions (built with Matplotlib 3.11).

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`):

```
python files/code/n95_analyse.py files/data files/data files/data /tmp/n95_verdict.json
python files/code/n95_checks.py files/data
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:** `files/data/n95_analyse_output.txt` and `n95_checks_output.txt`.
- **The runs:** `n95_run.py` (denoising with all items) and `n94_run.py` (own-all). They reuse the shipped `n83_run.py`, `n78_god.py`, `n78_things.py`, `n87_run.py` (`n87_prep.py`) and `n88_lib.py`, and need the public datasets (OpenNeuro ds005165, ds001246, ds004192, ds004496), torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- LP34: One other person gives most of the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:0707325b7570474b715ae0e5f7c946ba421e2e39db81a9a3e74e8589aa507ffe.
- LP33: A cross-repetition self-map matches the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:6f5770033f88a7e6511dd039e1c1403e343ed05c591ed64b3340eb93ce9c252d.
- LP32: Cross-subject denoising stays ahead of own fMRI decoders over ten repetitions in NOD (2026). sci:sha256:64c72cb0afec384f144d34920185fbd81200a709b767daf631d8f3cc192cb152.
- LP31: Where own fMRI decoders overtake cross-subject denoising is not predicted by label-free measures (2026). sci:sha256:db57dd66e4669739c602b808f0cfda96fee1ec97e203e185d016289c3b0d38d0.
- LP29: Cross-subject fMRI denoising trades ceiling for single trials only in video (2026). sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d.
- LP28: Correction: LP27's ceiling cost depends on the own-decoder comparator (2026). sci:sha256:22083ed64edf233ddbde66feeb2ebf5e1ac17229a82a90d5cb866cf21a4d3471.
- Strangers' brains replaced half of a person's 13,000-picture EEG recording (2026). sci:sha256:a003e639fdea143a9f86d8038e37b4d737bee8f1398174b45a9743779325e104.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. doi:10.3389/fncom.2021.737324.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Scotti P. S. et al. (2024). MindEye2: shared-subject models enable fMRI-to-image with 1 hour of data. arXiv:2403.11207.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Horikawa T. and Kamitani Y. (2017). Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- Gong Z. et al. (2023). Natural Object Dataset. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
