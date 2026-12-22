# Other people's maps do not beat a same-person map on matched NOD data

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background.** Cross-subject denoising maps a person's fMRI pattern to each other person ("donor") and back with ridge maps fitted on shared items, then trains the decoder on the denoised patterns. With all labels it improves single-trial decoding (LP37). A same-person map onto a noise-independent target gives that gain in BOLD Moments and NOD, but not in GOD or THINGS-fMRI (LP38, corrected by LP39).

LP39 then refitted the donor maps on exactly the same-person map's fitting set:
- **GOD:** the gap closed.
- **THINGS-fMRI:** the donors stayed ahead by +0.116 d′ (t interval +0.01 to +0.23). One donor was enough. LP39 read this as a same-person deficit on equal data, resting on 3 people.

**Question (N100, registered).** Does that matched-set person effect replicate in NOD, which has 9 people?

**Answer: no.** On the same fitting set, the donors do not beat the same-person map in NOD. The same-person map is ahead at the point estimate, in 8 of 9 people, but not resolvedly.

## Result

Gain over an own decoder trained on all labelled items, NOD, single trials (k = 1), mean over 9 people. Each person's value is a 5-seed mean. Intervals are t(8) (`files/data/n100_analyse_output.txt`, `n100_checks_output.txt`).

| Route | maps fitted on | gain (t interval) |
|---|---|---|
| same-person map (N96, LP38) | own sessions 1–2 → 3–4 category means (1,000) | +0.063 (+0.044, +0.082) |
| other people, matched (dn-ex, 8 donors) | own sessions 1–2 means ↔ donor's sessions 3–4 means (1,000) | +0.049 (+0.026, +0.071) |
| other people, matched, one donor (dn-ex-1) | as above, 1 donor | +0.039 (+0.024, +0.053) |
| other people, all items (dn-all, N95, LP37) | all 4,000 single items | +0.065 (+0.043, +0.087) |

| Registered prediction | Result | Verdict |
|---|---|---|
| H375: dn-ex keeps ≥ 80% of the dn-all gain | 0.75 (paired Fieller t(8) 0.45–1.13) | ✘ (narrowly) |
| H376: no person effect on the matched set (dn-ex − self-ex interval includes 0) | −0.015 (−0.037, +0.008); dn-ex ahead in 1 of 9 people | ✔ |
| H377: one donor keeps ≥ 80% of the dn-ex gain | 0.799 (0.63–1.11) | ✘ (by 0.001) |
| H378 (N100a amendment): with the self-map's α grid, still no resolved donor advantage | dn-ex-wide +0.048 (+0.026, +0.071); dn-ex-wide − self-ex −0.015 (−0.038, +0.008) | ✔ |

![Figure 1](files/figures/figure1.png)

**Figure 1.** Matched cross-subject gain minus same-person gain at single trials, per person (open dots) with the mean and t 95% interval.
- **NOD** (this paper, 9 people): around zero, slightly negative.
- **GOD** (5 people, LP39): around zero.
- **THINGS-fMRI** (3 people, LP39): positive.

In every dataset both maps were fitted on the same category-mean set.

- **The THINGS-fMRI person effect does not generalise to NOD.** On equal fitting data, other people's maps do not beat NOD's same-person map: −0.015 (−0.037, +0.008), excluding a donor lead above +0.008 d′. THINGS-fMRI's lead was +0.116. On a relative scale too, NOD excludes a THINGS-sized lead: donors reach at most about 1.14× the same-person gain (Fieller t(8) 0.45–1.14), against 1.56× in THINGS-fMRI (`n100_checks_output.txt`).
- **The matched-set result now stands at:**
  - **THINGS-fMRI:** a donor lead, on 3 people.
  - **GOD:** no difference, on 5 people (unresolved gains).
  - **NOD:** no donor lead, on 9 people.

  A same-person deficit on equal data is therefore not a general property of cross-subject denoising in these datasets.
- **Every k and bootstrap shares (registered 'also reported').** dn-ex − self-ex is negative at every number of averaged repetitions (−0.015 at k = 1, −0.019 to −0.038 at k = 2–10), and never resolved. One donor vs eight is resolved only at k = 3, at −0.022 (−0.042, −0.002). The person-bootstrap dn-ex/dn-all share is 0.75 (0.51–1.04). See `files/data/n100_analyse_output.txt`.
- **Matched vs all-items donors in NOD.** The matched donor route keeps 0.75 of the all-items donor gain, which is short of the registered 0.8. The interval is wide (0.45–1.13), and the difference of −0.016 (−0.039, +0.007) is not resolved. In THINGS-fMRI the matched route kept 0.93.
- **One donor vs eight.** One donor keeps 0.80 of the eight-donor matched gain. The registered threshold was missed by 0.001, and the −0.010 (−0.023, +0.003) difference is not resolved. This agrees with the series' all-items finding that one donor gives most of the gain ("One other person gives most of the single-trial gain from cross-subject fMRI denoising").
- **What this changes.** LP39's corrected statement stands. Its reading that "a same-person deficit on equal data" exists is limited to THINGS-fMRI: in NOD (9 people) there is none. Why THINGS-fMRI differs is not identified here. Two readings are possible:
  - **A dataset property.** Candidates include 12 exemplars per concept, half-item maps, and baseline single-trial signal (own-all d′ 0.18 in NOD vs 0.83 in THINGS-fMRI) together with noise in the fitting means.
  - **A THINGS-fMRI result that is not robust.** That result rests on 3 people, with a t(2) lower bound of +0.01.

  The two intervals do not overlap (NOD upper +0.008, THINGS-fMRI lower +0.01), but d′ differences may not be comparable across datasets with such different baselines.

## Related work

- **Cross-subject predictive denoising of single trials** was introduced in MEG (Ravishankar et al. 2021).
- **Shared-response models** denoise individual fMRI data through a shared space (Chen et al. 2015).
- **Other people's data can beat within-subject models.** Hyperaligned between-subject encoding models exceed within-subject models (Van Uden et al. 2018). Cross-subject ridge alignment decodes well with few shared images (Ferrante et al. 2023).
- **The gap filled here.** Neither compares other people's maps with a same-person map on the same fitting data. LP39 did so in GOD and THINGS-fMRI; this paper adds NOD.

## Design

- **Data.** NOD (Gong et al. 2023; OpenNeuro ds004496), with 9 people, ImageNet training items (4 sessions × 1,000 categories) and the COCO test set (120 images × 10 repetitions). The visual-cortex voxel set and the CLIP ViT-L/14 text targets are as in LP34–LP38.
- **Matched fitting set.** This is exactly the N96 self-map's fitting set: each person's category means from sessions 1–2 and from sessions 3–4 (1,000 categories each), from standardised responses.
  - For target t and donor s, the forward map takes t's session 1–2 means to s's session 3–4 means. The backward map takes s's session 3–4 means to t's session 1–2 means.
  - Both are dual ridge with alphas 1e2–1e5, chosen by 5-fold CV. The route is g_s(f_s(x)), averaged over the 8 donors (dn-ex), or with one donor, the next person in order (dn-ex-1).
- **Decoder.** Trained on the mapped responses of all training items with the NOD recipe of LP37/LP38: contrastive MLP, 40 epochs, batch 128, weight decay 0.01, seeds 0–4, and a category-grouped 10% validation split for epoch choice. Test averages over k repetitions are mapped the same way and scored by retrieval d′.
- **Comparisons.** The same-person map (N96), cross-subject maps on all items (N95) and the own decoder on all items (N94), for the same people, seeds and splits.
- **Amendment N100a** (registered after N100's results, before its own run). The N100 donor pairs chose α = 1e5, the top of their grid, for both maps in 66 of 72 distinct donor pairs (75 of 81 fits including the dn-ex-1 refits); the self-map grid went to 1e7. N100a reruns dn-ex with alphas 1e2–1e7.
  - **α chosen:** 1e5 in 137 of 144 map fits, 1e6 once, so the earlier ceiling was not binding.
  - **Result:** dn-ex-wide is identical to dn-ex in 8 of 9 people; person 3 differs by −0.002 (ratio 0.994, Fieller 0.97–1.01).
  - **Conclusion:** the N100 result is not a grid artefact.

## Limits

- **One replication dataset.** The THINGS-fMRI and NOD results differ in direction; which property of THINGS-fMRI produces the donor lead is not tested.
- **Small effects.** NOD's denoising gains are about +0.05 to +0.07 d′, so the share intervals are wide. "Does not beat" rests on the t interval of the difference; it is not an equivalence test.
- **Matched fitting data, not a matched model.** The donor route composes two ridge maps through a donor's voxel space (double shrinkage) and averages 8 donors (an ensemble); the self route is one map. dn-ex-1 (no averaging) gains less (+0.039), which is consistent with averaging contributing. The single donor is one fixed choice (the next person), so H377 rests on one pairing per person.
- **Matched set ≠ maps used in practice.** The all-items donor route (+0.065) uses 4,000 single items; the matched comparison asks only whether the target person matters when the fitting data are equal.
- **One decoder recipe; maps share training items with the decoder.**
- **Registration timestamps** are local `date -u` stamps with sha256 hashes (`files/prereg/`).

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n100_analyse.py files/data files/data files/data files/data /tmp/n100_verdict.json
python files/code/n100_checks.py files/data
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:** `files/data/n100_analyse_output.txt` and `n100_checks_output.txt`. The checks print per-person gains, Fieller t(8) shares and the α tallies (`n96_run_log.txt` covers both BOLD Moments and NOD).
- **The runs:** `n100_run.py` and `n100a_run.py`, with logs in `files/data/n100_run_log.txt` and `n100a_run_log.txt` (α per map). Comparator runs are `n96_run.py`, `n95_run.py` and `n94_run.py`, plus `n97_run.py`/`n98_run.py` for the figure's GOD and THINGS-fMRI rows.
  - They reuse `n87_run.py`, `n87_prep.py`, `n88_lib.py` and `decoders.py`.
  - They need the public NOD data (OpenNeuro ds004496), torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP39: Correction: same-person maps match cross-subject denoising only in BOLD Moments and NOD (2026). sci:sha256:23f7fbf6f22734b8723a99a2584494265090e72d8c61f3e44eaef1a5ccd628d7.
- LP38: With all labels, a same-person map gives the full cross-subject denoising gain (2026). sci:sha256:5b73be1c04c56ac7b011b407567e22e4f1a6e9632368b0e422213ec7242f41ed.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- One other person gives most of the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:0707325b7570474b715ae0e5f7c946ba421e2e39db81a9a3e74e8589aa507ffe.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15; doi:10.3389/fncom.2021.737324.
- Chen P.-H. et al. (2015). A reduced-dimension fMRI shared response model. NeurIPS 28; https://proceedings.nips.cc/paper_files/paper/2015/file/b3967a0e938dc2a6340e258630febd5a-Paper.pdf.
- Van Uden C. E. et al. (2018). Modeling semantic encoding in a common neural representational space. Frontiers in Neuroscience 12, 437; doi:10.3389/fnins.2018.00437.
- Ferrante M. et al. (2023). Through their eyes: multi-subject brain decoding with simple alignment techniques. arXiv:2309.00627.
- Gong Z. et al. (2023). A large-scale fMRI dataset for the visual processing of naturalistic scenes. Scientific Data 10, 559; doi:10.1038/s41597-023-02471-x.
