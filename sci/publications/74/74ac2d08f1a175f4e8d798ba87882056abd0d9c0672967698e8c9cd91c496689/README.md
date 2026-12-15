# The contrastive loss does not explain why MLP fMRI donors lose share faster with depth

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** In CNeuroMod, a mapped donor's share of a person's own decoding falls faster with training depth for our contrastive MLP decoders than for ridge decoders (LP21). We asked whether the contrastive loss is the reason, by replacing only the MLP's trunk with a linear one, with the MLP's hyperparameters, untuned.
- **The linear contrastive decoder's share falls less than the MLP's.** From 11 to 48 h it falls 11% (0.86 → 0.76; in 12 of 12 person-films), against 19% for the MLP. Linear minus MLP is +8 points (+3 to +13; 4/4 people; post hoc). This paired comparison carries the conclusion. The registered test (H232) failed narrowly on its count, 7 of 12 cells against 8 needed, while its mean criterion was met.
- **Where it sits relative to ridge.** The linear fall lies between ridge's (−8%) and the MLP's, with the point estimate closer to ridge. The linear-minus-ridge interval (−15 to +8 points) is too wide to say how much of the MLP–ridge gap the loss carries.
- **The MLP's extra fall is a higher share at 11 h.** At 48 h the two shares are about equal (MLP 0.74, linear 0.76). Over 11 → 48 h, the MLP owner gains 0.07 d′ more than the linear owner (+0.02 to +0.12), while donor gains match (−0.005; −0.04 to +0.03).
- **Matched own decoding.** Compared at the same own-decoding levels rather than the same hours, the MLP's share falls 15% and the linear's 12%. The difference (+3 points, −2 to +7) is not resolved. Most of the MLP's extra fall at equal depth goes with its larger gain in own decoding.
- **H233 ✘.** It predicted that the linear decoder matches the MLP for its owner while losing as a donor. With the MLP's hyperparameters, the MLP is better both for its owner and as a donor (11 of 12 person-films each, at 48 h).

![Figure 1](files/figures/figure1.png)

**Figure 1.** CNeuroMod, language, 12 person-films (4 people × 3 held-out films; three mapped donors each); 20-minute local maps; corrected centring. MLP: stored LP18 scores; the figure uses the seed-0 own decoder (share 0.925 → 0.747), whereas the table and text average own seeds 0–2 (0.922 → 0.739); the difference is ≤ 0.01. Linear contrastive: this study, seed 0. Ridge: LP21 scores with the same centring. (a) Mapped donor d′ ÷ own d′ at 11 h and 48 h of *Friends* training. (b) Mean mapped donor d′ against mean own d′ at the two depths; the dotted line is donor = own.

## Setting

- **Data.** Algonauts 2025 CNeuroMod release (CC0); 4 people; held-out films *Bourne*, *Hidden Figures* and *Life*.
- **Pipeline.** The LP18 MLP pipeline with one change: `decoders.train_neural(trunk="linear", loss="clip")`, so each target head is linear in the 1000 Schaefer parcels × lags 2–6. Everything else is unchanged:
  - the four targets trained jointly (V-JEPA 2, CLIP, CLAP, Qwen2.5-7B layer 14);
  - standard mixed contrastive batches of 512, 12 epochs with the best epoch chosen on validation chunks, AdamW (lr 1e-3, weight decay 0.01), seed 0. These are the MLP's settings, not tuned for the linear decoder.
  - the calib_v3 splits, with nested *Friends* subsets of 11.11 h and 47.71 h;
  - local K = 10 maps on 20 calibration minutes (draw 0).
- **Score.** Retrieval on the held-out film with LP18's corrected centring (prediction minus the decoder's training target mean; targets minus the training-set mean), and d′ = √2·Φ⁻¹(score). The share is the mean of three mapped donors' d′ divided by the person's own d′ at the same depth.
- **Comparators.** MLP from the stored LP18 scores: seed-0 donors; own decoders averaged over seeds 0–2 unless stated, and seed 0 for H233 and the matched-own analysis. Ridge from LP21, registered penalty grid, MLP-style centring.
- **Compute.** 24 decoders on local CPU; $0.

### Pre-registration and what was seen before it

- **`files/prereg/N45_linear_contrastive.md`**, registered 2026-12-14T22:08:03Z (H232).
  - Seen before: the MLP and ridge falls over the same cells.
- **Amendment 1**, 23:19:22Z (H233), registered before any N45 score was read.
  - Seen before: our earlier *Wolf* result (one draw, full recipe), where a linear contrastive decoder was better for its owner and MLP donors were better for strangers.
- **Amendment 2**, 00:27:18Z. A weight-decay check registered after this paper's results; it is running and is not part of this paper.
- **Deviation.** Targets were kept float32 (registered: float16).

## Results

| 11 h → 48 h, language | own d′ | mapped donor d′ | donor ÷ own | relative change (mean of 12) | falls ≥ 10% |
|---|---|---|---|---|---|
| contrastive MLP (LP18) | 0.64 → 0.99 | 0.58 → 0.73 | 0.92 → 0.74 | −19% | 11/12 |
| linear contrastive (this study) | 0.58 → 0.87 | 0.50 → 0.65 | 0.86 → 0.76 | −11% | 7/12 |
| ridge (LP21, MLP centring) | 0.33 → 0.79 | 0.24 → 0.51 | 0.72 → 0.66 | −8% | 4/12 |

- **H232 ✘** (registered: mean ≤ −10% and ≥ 10% falls in ≥ 8/12).
  - The mean criterion was met (−11.3%), and the share falls in 12/12 person-films.
  - The count was missed by one: 7 of 12, with one cell at −9.5%. The registered test is weak evidence either way.
  - The conclusion rests mainly on the post-hoc paired comparison below.
- **Paired, by person** (post hoc; 95% t intervals over four people). Relative change from 11 to 48 h:

  | Decoder | by person | mean |
  |---|---|---|
  | linear contrastive | −13%, −8%, −11%, −13% | −11% (−16 to −7) |
  | MLP | −19%, −13%, −22%, −24% | |
  | ridge | −10%, 0%, −1%, −19% | |

  - Linear minus MLP: +8 points (+3 to +13).
  - Linear minus ridge: −4 points (−15 to +8).
- **By film** (mean of four people).

  | Relative change | *Bourne* | *Hidden Figures* | *Life* |
  |---|---|---|---|
  | MLP | −16% | −20% | −22% |
  | linear | −11% | −14% | −10% |
  | ridge | −14% | −8% | −1% |

- **Start and end shares** (post hoc).
  - At 11 h the MLP share is higher (0.92 against 0.86; 10 of 12 person-films).
  - At 48 h the two are about equal (0.74 against 0.76; within ±0.01 in 6 of 12; MLP higher in 7 of 12).
- **Gains in d′, 11 → 48 h** (post hoc).

  | | own decoder | mapped donor |
  |---|---|---|
  | MLP, seed 0 | +0.350 | +0.151 |
  | linear | +0.281 | +0.156 |
  | MLP minus linear | +0.07 (+0.02 to +0.12; 10/12) | −0.005 (−0.04 to +0.03) |

- **Matched own decoding** (post hoc). For each person-film, the MLP's share is interpolated against its own d′ across its 3, 11, 30 and 48 h decoders and read off at the linear decoder's own d′ at 11 h and 48 h. Over that range the MLP share falls 15% and the linear share 12%. Linear falls less in 7 of 11 cells in range, by +3 points (−2 to +7).
- **H233 ✘** (registered: at 48 h, (a) linear own ≥ MLP own on average and (b) linear donors lower in ≥ 10/12).
  - (a) fails: linear own d′ is 0.12 lower (MLP seed 0 higher in 11/12).
  - (b) holds: linear donors are 0.08 d′ lower (11/12).
  - At equal own decoding, linear donors score 0.03 lower than interpolated MLP donors (9 of 11).
- **Four targets.** The linear decoder's mean share falls 9% (≥ 10% in 6/12).

## What this means

- **The contrastive loss is not why the MLP's share falls faster.** At equal depth, a linear decoder trained with the same loss, targets and batches loses less share than the MLP. Its fall lies between ridge's and the MLP's.
- **The MLP's extra fall comes from its owner, not its donors.** It starts higher and ends level with the linear decoder. What the MLP gains over the linear decoder with more data stays with its owner: donors of both kinds gain the same. At matched own decoding the remaining difference is small and not resolved: most of the MLP's extra fall goes with its owner's larger gain; which MLP part causes that gain is not tested.
- **MLP donors still decode strangers best.** They are better than linear donors at both depths, and slightly better at equal own decoding.
- **Untuned.** With the MLP's hyperparameters, the MLP is the better decoder for its owner here. That differs from our earlier *Wolf* result and from Ciferri et al. (below). A tuned linear decoder could change the owner comparison; that check is registered and running.

## Prior work

- **Our earlier results.**
  - The fall with depth for contrastive MLPs (LP18).
  - Longer maps do not remove it (LP19).
  - Mapping matters more than which donor is used (LP20).
  - Ridge loses less share than the MLPs, with the cause left open (LP21). This paper narrows that cause.
  - Same-run batches remove a person-specific shortcut in these MLPs (LP1); that rival is not tested here.
- **Linear contrastive decoders.** Ciferri et al. (2026) use a multi-subject linear contrastive model with learned per-subject alignment layers. It beats ridge and shallow MLPs (including on LeBel), but it was not tested on transfer to an unseen person or across training depth. Here the opposite owner ranking holds: the MLP beats the linear decoder for its owner in 11 of 12 cells. The settings differ: our datasets, no alignment layer, untuned hyperparameters, and data amounts.
- **Scaling with data per person.** Banville et al. (2025) find that brain decoding scales mainly with data per person, which bears on why own decoding keeps rising. Tang & Huth (2025) find that own decoders overtake cross-participant ones at about 2 h of stories, with one decoder type.
- **Personal decoders and drift.** Shringi (2026) reports that, in mouse cortex, decoders trained on other animals lose less accuracy over two weeks than a mouse's own decoder, which they attribute to personal decoders fitting drift-prone idiosyncrasies. That is a different axis (time rather than training depth), with a related reading.
- **New here.** The donor-versus-own comparison at equal depth with only the trunk changed under a fixed contrastive loss. In five searches we found no paper with this test.

## Limits

- **Few people.** Four people and one seed per linear decoder; the person-level intervals use four values. The title's conclusion rests on a post-hoc paired comparison.
- **Untuned linear decoder.** It used the MLP's hyperparameters.
- **What is not separated.** The MLP's hidden layers, GELU, dropout (input 0.1, hidden 0.3) and 1024-unit bottleneck. Same-run batches are not tested.
- **Scope.** One dataset, language as the primary target, and depths of 11 h and 48 h only.

## Reproduce

From this folder (`pip install numpy scipy matplotlib`):

```
python files/code/n45_analyse.py files/results/n45 files/results/inputs_lp18 files/results/n44_posthoc
python files/code/review_stats.py files/results
python files/code/gains.py files/results
python files/code/make_figure.py files/results files/figures/figure1.png
```

- Printed outputs are stored in `files/results/n45/n45_analyse_output.txt` and `files/results/*_output.txt`.
- **Retraining and rescoring.** The script `n45_linear_contrastive.py` has two modes:
  - `train <film> <sub> <fhours> <dec_dir> [weight_decay]`;
  - `score <film> <dec_dir> <out_dir> [weight_decay]`.
  - Set `PRISM_DATA` to the Algonauts parcel arrays and features (not shipped). Decoders are loaded with a restricted unpickler (`safe_decoder_load.py`).
  - The shipped results came from the earlier version of the script, without the weight-decay option or the validation score; this version adds both and is otherwise unchanged.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`), on local CPU. PyTorch, NumPy, SciPy, Matplotlib.

## References

- A stranger's fMRI decoder stands in less well as decoders train longer (2026). sci:sha256:0687c8612be7a58ad6620135001156956f099707e5c888d73be806fc4744bc4e.
- Longer maps do not stop deeper strangers' fMRI decoders from falling behind (2026). sci:sha256:f93f464602558d375fa23fc2c372ff79e64f29e442693cc6175d7f7c9992c81f.
- Whose fMRI decoder you borrow matters less than mapping it (2026). sci:sha256:3a8e676a03d8020dee2b745fdcae0a1db6163d15a56c2f08bfafdcefd1fe368f.
- Borrowed ridge fMRI decoders lose less of their share with depth than contrastive MLPs (2026). sci:sha256:79e0f1153948636134109dfa33d14cd4d996e75d0d4f6632c8c601e465f12bc5.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- Ciferri M., Ferrante M., Toschi N. (2026). Retrieval-based brain decoding by alignment, not complexity. arXiv:2606.19081.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Shringi V. (2026). Cortical decoders trained on other individuals age slower than your own. NeurIPS 2026 Workshop on Symmetry and Geometry in Neural Representations. https://neurips.cc/virtual/2026/157337.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
