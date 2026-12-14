# Borrowed ridge fMRI decoders lose less of their share with depth than contrastive MLPs

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** Our earlier studies found that, for contrastive MLPs, when a donor's decoder and a person's own decoder both train longer, a mapped donor recovers a smaller share of the person's own decoding (LP18, LP19). In CNeuroMod, with the same splits, maps and test films, ridge decoders lose less of that share.
- **Ridge versus MLP, 11 → 48 h.** The ridge share falls 8% (0.72 → 0.66), against 19% for the MLPs (0.92 → 0.74), with matched centring. Ridge falls less in all four people.
  - The paired difference is +12 points (95% interval +1 to +22, four people; post hoc).
  - With a wider ridge penalty grid it is +10 points (−2 to +22). The direction holds in 4 of 4 people in every variant, but the 95% interval includes zero under some reasonable analysis choices.
- **Ridge's own change.** Whether ridge's share falls at all is unresolved: −8% (95% interval −22% to +7%). Two of the four people carry it.
- **Ridge stays below the MLP on average.** The ridge share is lower than the MLP share at both depths on average (at 48 h it is higher in 2 of 12 person-films). The own-minus-donor gap in d′ grows for both families (in 12 of 12 person-films each) and ends about equal (0.27 and 0.26).
- **Cause not identified.** The two pipelines differ in architecture, in loss (contrastive against squared error), in targets (four trained jointly against language alone), and in a person-specific shortcut that standard contrastive batches teach these MLPs (LP1).
- **LeBel (3 listeners) has ridge only.** From 3 to 11 h its share falls 10% (mean of six pairs), close to the MLPs' 14% in CNeuroMod over the same hours. It neither confirms nor rules out a family difference.
- **Verdicts.** All four registered predictions failed (H230, H231, H210m, H210s).

![Figure 1](files/figures/figure1.png)

**Figure 1.** Mapped donor ÷ own decoder (language d′), with donor and own decoders trained on equal hours. (a) CNeuroMod, means of 12 person-films (4 people × 3 held-out films; three donors each). Contrastive MLPs are from the stored LP18 scores (corrected centring). Ridge decoders use the same splits and the same 20-minute local maps, scored with the MLPs' centring (solid) and with test-set centring as registered (dashed), on the registered penalty grid. Ridge at 3 h is omitted because it barely decodes (own d′ 0.08). (b) LeBel, 3 listeners, ridge decoders, 76-minute full ridge maps: the six ordered pairs (grey) and their mean.

## Setting

### CNeuroMod (N44, and the N40 control)

- **Data.** Algonauts 2025 release, CC0; 4 people; held-out films *Bourne*, *Hidden Figures* and *Life*.
- **Splits.** Exactly as in LP18: a calibration pool removed from training; nested *Friends* subsets of 3.05, 11.11 and 47.71 h.
- **Maps.** Local K = 10 ridge maps on 20 calibration minutes (draw 0), the same maps as LP18's.
- **Decoders.** Ridge from 1000 Schaefer parcels × lags 2–6 TRs to the language target (Qwen2.5-7B layer 14). Per-dimension penalty chosen on a validation split from 1e1–1e6 (registered); no output rescaling.
- **Score.** Retrieval on the held-out film, with d′ = √2·Φ⁻¹(score).
  - The ratio is the mean of three mapped donors' d′ divided by the person's own d′ at the same depth.
  - The registered centring is on the test set. Post hoc, we also used the MLP papers' centring: each decoder's training target mean subtracted from its predictions, and the training-set target mean from the targets.
- **MLP comparator.** Post hoc, from the stored LP18 scores. These are standard-batch contrastive MLPs with three own seeds, trained on four targets jointly; same people, films, depths and maps.

### LeBel (N40)

- **Data.** ds003020, CC0; UTS01–03; 10,000 voxels per person (chosen on training stories in our earlier processing); 82 shared non-test stories. The test story is *wheretheressmoke* (10-repeat average).
- **Map stories.** Six stories (76 min), excluded from all decoder training.
- **Depth.** Nested training sets of 3.06 h and 11.16 h.
- **Decoders.** Ridge from voxel responses averaged over delays of 1–4 TRs to Qwen2.5-7B layer-14 word vectors summed per TR. All listeners share a 10 s offset and one whitened 256-PC target basis. Penalty chosen by 5-fold CV over training stories.
- **Maps.** Full ridge maps from the recipient's voxels to the donor's (dual form; penalty from 1e2–1e5 by 5-fold CV, the grid used in our N41 code).
- **Second denominator.** The recipient's own decoder applied through a self-map, to test whether maps help simply by denoising.
- **Score.** Test-set-centred retrieval over TRs with words.

### Pre-registration and what was seen before it

- **N40** (`files/prereg/N40_lebel.md`).
  - Earlier versions registered H210 (unmapped LeBel transfer) and H211 (Cephalonauts One). Neither was run: our LeBel voxel sets differ between people, so unmapped transfer is undefined, and Cephalonauts One's access terms were not cleared.
  - Amendment 3 (2026-12-14T20:50:42Z) registered:
    - H230, the CNeuroMod ridge control at 3 vs 11 h;
    - H210m, LeBel mapped;
    - H210s, LeBel with the self-mapped denominator.
  - Seen before amendment 3: the MLP numbers, and a reviewer's recount showing the MLP's mapped fall starting by 11 h.
- **N44** (`files/prereg/N44_ridge_control.md`, 21:32:46Z) registered H231, the CNeuroMod ridge test at 11 vs 47.7 h, after H230 failed for lack of power.
  - Seen before N44: the ridge scores at 11 h, and the MLP mapped ratio over 11 → 48 h (about 0.92 → 0.74).
- Run times are self-recorded.

## Results

### CNeuroMod: ridge against contrastive MLPs, 11 → 48 h

| Mapped donor ÷ own, language | own d′ 11 → 48 h | ratio 11 → 48 h | mean relative change | falls ≥ 10% | own − donor d′ gap 11 → 48 h |
|---|---|---|---|---|---|
| contrastive MLP (LP18, post hoc) | 0.64 → 0.995 | 0.922 → 0.739 | −19% | 11/12 | 0.06 → 0.26 |
| ridge, MLP centring (post hoc) | 0.33 → 0.79 | 0.720 → 0.656 | −8% | 4/12 | 0.10 → 0.27 |
| ridge, test-set centring (registered) | 0.32 → 0.77 | 0.689 → 0.643 | −5% | 4/12 | 0.10 → 0.28 |

- **H231 ✘** (registered: a ≥ 10% fall in the mean and in ≥ 8/12).
- **Paired contrast** (post hoc; 95% t intervals over the four people).

  | Relative change, 11 → 48 h | ridge (by person) | ridge mean | ridge minus MLP |
  |---|---|---|---|
  | MLP centring | −10%, 0%, −1%, −19% | −8% (−22 to +7) | +12 points (+1 to +22) |
  | test-set centring | −6%, 0%, +3%, −15% | −5% (−17 to +8) | +15 points (+4 to +26) |

  - Ridge falls less than the MLP in 4/4 people and in 9/12 person-films. The difference varies by film (matched centring): +2 points for *Bourne*, +12 for *Hidden Figures* and +21 for *Life*.
- **Wider penalty grid** (post hoc; 1e1–1e8; the check-in asked for this).
  - With the registered grid, the median penalty was 1e5, one step below the top. With the wider grid, 32–50% of target dimensions choose ≥ 1e6, and 5–17% choose the new top (1e8). Those are probably dimensions the decoder cannot predict and shrinks to almost zero.
  - Own d′ rises slightly (0.34 → 0.80). Ridge's share falls 10% with MLP centring (0.738 → 0.657; ≥ 10% in 5/12) and 7% with test-set centring.
  - Ridge minus MLP is +10 points (−2 to +22) and +12 points (−2 to +26), still positive in 4/4 people.
- **A similar starting level of own decoding** (post hoc). Ridge 11 → 48 h and the MLP 3 → 11 h start from similar own d′ and raise it by 0.45 and 0.26 (the ridge gain is larger). Their changes differ by +7 points (−7 to +21), with sub-05 reversed. This is too uncertain to rule out decoder strength as the reason for the difference.
- **H230 ✘** (the 3 vs 11 h ridge control). Ridge barely decodes language at 3 h (own d′ 0.078), so per-cell ratios swing between −81% and +238%; the control had no power.

### LeBel: ridge, 3 → 11 h (descriptive)

- **How to read it.** The registration said that if H230 failed, "the LeBel result then does not test generality". H230 failed, so LeBel is reported descriptively.
- **Own decoding.** Own d′ is 1.57–2.13 at 3 h and 2.05–2.66 at 11 h (the test story is averaged over 10 repeats).
- **H210m ✘** (registered: ≥ 10% falls in ≥ 5 of 6 pairs). The mapped ratio falls in all six pairs, by 10% on average (mean of the six relative changes; range −1% to −24%; the mean ratio goes 0.63 → 0.56), but by ≥ 10% in only 3 of 6.
- **H210s ✘.** Against a self-mapped own decoder the ratio goes 0.68 → 0.61 (≥ 10% in 2 of 6). The fall is about the same, so the map acting as a denoiser does not explain it.
- **Comparison with the MLPs.** LeBel has no MLP arm. Its 10% fall from 3 to 11 h is close to the CNeuroMod MLPs' 14% over the same hours.
- **Map penalties.** All six cross-person maps chose 1e5, the top of the grid used; the self-maps chose 1e2. These are logged in `files/results/n40_lebel/run.log`.

## What this means

- **CNeuroMod language, 11 to 48 h.** The share a mapped stranger's decoder recovers falls less for ridge than for our contrastive MLPs. Whether ridge's share falls at all is unresolved.
- **Ridge donors do not transfer better.** They start lower, stay below the MLP donors at 48 h on average, and the absolute d′ gap to the person's own decoder ends about equal. The MLPs lose an early advantage that ridge never had.
- **The cause is open.** Architecture, loss, joint targets and the batch shortcut change together here. A linear decoder trained with the contrastive loss would separate loss from nonlinearity.
- **For anyone planning to borrow a decoder.** How the share changes with depth depends on the decoder pipeline and has to be measured for the decoder at hand.

## Prior work

- **Our earlier results.**
  - The fall with depth for contrastive MLPs, and its corrected values (LP18).
  - Longer maps do not remove it (LP19).
  - Mapping matters more than which donor is used (LP20).
  - Same-run contrastive batches fix a person-specific shortcut in these MLPs (LP1).
- **Decoder family.** Ciferri et al. (2026) find that a linear contrastive decoder beats both ridge and an MLP, so decoding gains come more from the training objective than from architecture. They do not test depth or transfer. Zhao et al. (2026) ask when model complexity helps cross-subject prediction of naturalistic fMRI, for encoding models.
- **Cross-participant decoding and data.**
  - Tang & Huth (2025): cross-participant story decoders gain less per doubling of the target's data, with references fixed at 10 h.
  - Tang & Huth (2026): alignment crossed with reference data, for encoding models.
  - Jalouzot et al. (2025): LeBel decoding keeps improving with each person's data.
- **New here.** The donor-versus-own comparison at equal depth with two decoder pipelines in the same dataset (CNeuroMod), plus a ridge-only check in a second dataset. In five searches we found no paper that compares decoder families on how cross-person transfer changes as both decoders train longer.

## Limits

- **Confounded pipelines.** The MLP and ridge pipelines differ in architecture, loss, targets and the batch shortcut; this paper does not separate them.
- **Decoder strength.** Ridge decodes CNeuroMod language worse than the MLPs (own d′ 0.79 against 0.995 at 48 h). The comparison at a similar starting level of own decoding points the same way but cannot rule this out.
- **Few people.** Four CNeuroMod people, and the ridge fall comes mostly from two of them.
- **LeBel.** Three listeners and one test story. Ridge only. Map penalties sit at the top of the grid used.
- **Post-hoc comparisons.** The MLP comparator, the matched centring, the paired intervals and the wider grid are all post hoc.

## Reproduce

From this folder (NumPy, SciPy, Matplotlib):

```
python files/code/mlp_comparator.py files/results/inputs_lp18
python files/code/n44_analyse.py files/results/n44
python files/code/n44_posthoc_analyse.py files/results/n44_posthoc
python files/code/n44_posthoc_analyse.py files/results/n44_widegrid
python files/code/review_stats.py files/results
python files/code/review_stats.py files/results n44_widegrid
python files/code/n40c_analyse.py files/results/n40c
python files/code/n40_lebel_analyse.py files/results/n40_lebel/n40_lebel_mapped.json
python files/code/make_figure.py files/results files/figures/figure1.png
```

- **Recomputing from data.** `n40c_ridge_cneuromod.py`, `n44_ridge_cneuromod.py`, `n44_ridge_cneuromod_posthoc.py` and `n44_ridge_widegrid.py` take `<film> <out_dir>`, with `PRISM_DATA` pointing to the Algonauts parcel arrays and features. `n40_lebel_mapped.py` takes the processed LeBel directory and an output directory. The processed inputs are not shipped.
- Outputs of the analysis scripts are in `files/results/*_output.txt`.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`), on local CPU. NumPy, SciPy, Matplotlib.

## References

- A stranger's fMRI decoder stands in less well as decoders train longer (2026). sci:sha256:0687c8612be7a58ad6620135001156956f099707e5c888d73be806fc4744bc4e.
- Longer maps do not stop deeper strangers' fMRI decoders from falling behind (2026). sci:sha256:f93f464602558d375fa23fc2c372ff79e64f29e442693cc6175d7f7c9992c81f.
- Whose fMRI decoder you borrow matters less than mapping it (2026). sci:sha256:3a8e676a03d8020dee2b745fdcae0a1db6163d15a56c2f08bfafdcefd1fe368f.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- Ciferri M., Ferrante M., Toschi N. (2026). Retrieval-based brain decoding by alignment, not complexity. arXiv:2606.19081.
- Zhao J., Kang J., Kurniawan C., Simberg D., Xu N. (2026). When model complexity matters in cross-subject naturalistic fMRI prediction. arXiv:2611.04041.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Tang J., Huth A. G. (2026). Rapid cortical mapping with cross-participant encoding models. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1349.
- Jalouzot L., Thual A., Lakretz Y., Pallier C. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- LeBel A. et al. (2023). A natural language fMRI dataset for voxelwise encoding models. Scientific Data 10, 555; doi:10.1038/s41597-023-02437-z; OpenNeuro ds003020.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
