# Label-free maps let other people's fMRI decoders match one's own

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On BOLD Moments (10 people watching the same short videos), other people's decoders applied unchanged to a new person recover only part of that person's own decoding. After a label-free linear map from the new person's responses to each reference person's, fitted on 500 videos both watched, the average of nine mapped decoders matches or exceeds the person's own single decoder trained on 500 labelled videos: in 10/10 people under centred cosine and 6/10 under raw cosine. A decoder trained on all 1,000 of the person's labelled videos stays ahead under raw cosine (10/10 people); under centred cosine the difference is not resolved (0.912 vs 0.904; +0.008, 95% CI −0.009 to +0.025; own ahead in 7/10). That aligned decoders from other people can match a person's own is known (Haxby et al. 2011; Tang & Huth 2025; our CNeuroMod study, sci:sha256:68834bf8…). This is a replication and extension on a second, ten-person dataset of short videos. Whether the maps correct anatomy or a private linear code is not tested here: a ridge map from all 10,000 grayordinates could do either.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Retrieval of the 102 test videos' text-description embeddings (centred cosine; chance 0.5) for each person's own decoder (trained on half A of the training videos), other people's decoders unchanged (one, and the average of nine), the same decoders after label-free maps fitted on half B, and maps fitted with the reference's video order shuffled. Bars: mean over 10 people. Dots: people.

## Setting

- **Data.** BOLD Moments (OpenNeuro ds005165, CC0): 10 people; the same 1,000 training and 102 test 3-s videos; fsLR32k GLM betas (training mean of 3 repetitions, test mean of 10).
- **Input.** The 10,000 grayordinates with the highest mean split-half reliability, computed from training repetitions only.
- **Targets.** Qwen2.5-7B layer-14 embeddings of the shipped text descriptions, whitened (the videos themselves were not used).
- **Decoders.** One contrastive MLP per person, trained on half A of the training videos (450 videos, plus 50 for model selection).
- **Maps.** Dual ridge regression from the new person's 10,000 grayordinates to each reference person's, fitted on half B (500 videos, each shown three times and averaged, so 1,500 presentations; responses only, no labels). The penalty was chosen by 5-fold cross-validation within half B.
- **Score.** Retrieval among the 102 test videos. Centred cosine (test-pool mean removed) is the registered primary metric; raw is reported. Retained share = (score − 0.5)/(own score − 0.5).
- **Pre-registration.** files/prereg/prereg_N13_v1, N14_v1, N15_v1, N16_v1, N17_v1, N21_v1, N23_bmd_self and N30_bmd_grid, with hashes and UTC stamps (N30 added after the reviews). Of 19 BOLD Moments predictions, 7 failed (H186 ✘, H187 ✘, H188 ✔ from N30; the rest below). Of the first 16, 5 failed: H137 ✔, H138 ✘ (nine unmapped decoders kept 79%, not ≥ 100%), H139 ✔, H140 ✔, H141 ✔, H143 ✔, H144 ✔, H145 ✘, H146 ✔, H147 ✔, H148 ✔, H157 ✘, H163 ✔, H164 ✔, H165 ✘, H166 ✘ (local maps shrank output norms less than full maps, 0.43 vs 0.31). H142 is a CNeuroMod prediction, reported in sci:sha256:184c3404….

## Results

| | Centred | Raw | People ≥ own (centred / raw) |
|---|---|---|---|
| Own decoder (half A) | 0.844 | 0.837 | — |
| Own decoder (all 1,000 labelled videos) | 0.912 | 0.901 | — |
| 1 other, unchanged | 0.672 | 0.667 | 0/10 / 0/10 |
| 9 others, unchanged | 0.781 | 0.765 | 0/10 / 0/10 |
| 1 other, mapped (500 videos) | 0.843 | 0.797 | 5/10 / 0/10 |
| 9 others, mapped (500 videos) | **0.904** | **0.846** | **10/10 / 6/10** |
| 9 others, mapped (100 videos) | 0.875 | 0.811 | 10/10 / 1/10 |
| 9 others, mapped (25 videos) | 0.817 | 0.729 | 0/10 / 0/10 |
| 9 others, shuffled maps | 0.506 | 0.506 | 0/10 / 0/10 |

- **Prediction met (H140 ✔, centred).** The reviewer's bold prediction was that nine mapped decoders keep ≥ 95% of the own half-A decoder. They keep 118% centred and 103% raw.
- **Shuffled maps give chance (H141 ✔).** Shuffling destroys the stimulus information the map must carry, so this control could not have done otherwise. It does not rule out that the maps partly denoise.
- **Uncertainty** (t intervals over 10 people; optimistic, because people share the 102 test videos and the decoders, and there is one half-A/half-B split). Nine mapped minus own half-A: +0.059 (+0.044 to +0.075) centred, +0.008 (−0.010 to +0.026) raw.
- **Nine against nine (pre-registered N16).** Against the person's own nine-seed ensemble on half A (0.889 centred, 0.883 raw), nine mapped decoders win under centred cosine (0.904; 9/10 people; H147 ✔; +0.015, +0.000 to +0.029) but lose under raw cosine in all 10 people (0.846; −0.037, −0.051 to −0.024).
- **Remainder test (pre-registered N16).** Each person's responses minus their prediction from five others decoded at 0.795, against 0.619 for a synthetic control, so H146 ✔. That control was handicapped: its noise level came from 3-repeat training data while test data average 10 repeats, and its signal was built from already-shrunk ridge predictions. The test therefore does not show private information, and no claim is made.
- **How few shared videos (pre-registered N15).** Refitting the maps on fewer shared videos, nine mapped decoders averaged score 0.817, 0.851, 0.875, 0.892 and 0.904 with 25, 50, 100, 250 and 500 videos. Under centred cosine, 25 videos already beat unmapped averaging (H144 ✔), and 100 beat one's own half-A decoder in 10/10 people (H143 ✔). Under raw cosine, 25 mapped videos trail no mapping (0.729 vs 0.765), and 100 beat the own half-A decoder in only 1/10 people. One's own decoder trained on all 1,000 labelled videos stays ahead (H145 ✘): clearly under raw cosine (10/10 people, by 0.055), but not resolved centred (0.912 vs 0.904; +0.008, −0.009 to +0.025; 7/10). A second own 1,000-video decoder from N13 scores 0.889 centred and 0.886 raw, and nine mapped decoders beat it centred in 8/10 people (+0.014, −0.003 to +0.032, also not resolved), though not raw (0/10). It differs in its selection split and in target whitening (fitted on all 1,000 videos rather than half A), so N15 is the like-for-like comparison.
- **Surface-local maps depend on the penalty** (N17, N21, N23, N30).
  - With one fixed light penalty for all local maps (1e3, the top of its original grid), local maps did better than full maps at their cross-validated penalties (1e5 in 75 pairs, 1e4 in 15) in 10/10 people (0.915 vs 0.904 centred; 0.883 vs 0.846 raw; H148, at least 75% of the full-map gain, met). Full maps were not decoded at lighter penalties, so this comparison does not isolate locality. Neighbourhoods are vertices within 20 mm straight-line distance between fsLR midthickness vertices.
  - **Extended grids** (N30). Full maps keep interior penalties (1e4 or 1e5 in 90/90 pairs; H188 ✔) and the same scores.
  - With the local penalty chosen by cross-validation over 1e1–1e5 (3 folds on a fixed random subset of 300 vertices, amended before any result to cut cost; it picks 1e4 in 89/90 pairs), local maps score 0.902 centred and 0.844 raw. They tie full maps (ahead in 4/10 people; −0.001, −0.006 to +0.003 centred; H186 ✘, H187 ✘).
  - For local maps, the map-fit criterion prefers more shrinkage than decoding does. On this dataset the local-map advantage therefore holds only at the lighter penalty.
  - **Controls at the 1e3 penalty.** A distant patch (the vertex plus an equal-sized patch centred more than 60 mm away; N21) recovers 64% of the local gain over unmapped averaging centred (H157 ✘, registered < 50%, whose registered reading was regularisation from fewer weights) and 17% raw. A self-only map (each vertex from itself; N23) recovers 38% centred (H163 ✔) and scores 0.567 raw (0.674 without penalty), below no mapping (0.765).
  - The centred gain thus splits into about 38% self-only, 26% added by any equal-sized patch, and 36% specific to true neighbours, which beat distant ones in 10/10 people. None of these controls was run at the CV penalty (the self-only map was also run without penalty). N30 saves no norm-fixed scores, but on these whitened targets the output-norm correction barely moves raw scores (N23: 0.883 → 0.890).
  - Against the person's own decoder trained on all 1,000 labelled videos (0.912 centred, 0.901 raw): local maps at 1e3 tie centred (0.915) and trail raw (0.883). At the CV penalty both local and full maps fall short (0.902 and 0.904 centred; 0.844 and 0.846 raw). The person's own three-seed 1,000-video ensemble (0.922 / 0.919) beats the 1e3 local average in 9/10 people on both metrics.
- **Price in own labelled hours** (exploratory, post hoc; `files/code/bmd_price.py`).
  - Each training video was shown three times, 4 s per trial (3 s of video and a 1-s gap), so 100 shared videos are 20 minutes (5 minutes of distinct video).
  - Centred: nine full-mapped strangers score 0.875 with 100 shared videos. Interpolating the own decoder between 500 videos (0.844) and 1,000 videos (0.912) in log videos, that is worth about 690 labelled videos (resampling people: 630–745), or about 2.3 h, against a single own decoder.
  - Raw: the same 100 videos score 0.811, below the own 500-video decoder (0.837; lower in 9 of 10 people), so they are worth fewer than 500 videos (under 1.7 h).
  - Against the own nine-seed ensemble (0.889 centred), they are also worth fewer than 500 videos. This uses two curve points and one own seed.
  - On CNeuroMod, 20 shared minutes were worth about 20 h (sci:sha256:68834bf8…). That figure is against a three-seed own decoder and uses local maps, three references and different stimuli, so the gap cannot be assigned to one cause.
- **Same direction in N13.** With decoders trained on all 1,000 videos and no maps, nine other people kept 79% of one's own decoder (pre-registered N13).

## Prior work

- **Matching the own decoder after label-free alignment is known.**
  - Haxby et al. (2011): after movie hyperalignment, between-subject classifiers were equivalent to, and could exceed, within-subject ones.
  - Guntupalli et al. (2016): with 20-mm surface searchlights, hyperaligned between-subject classification was equivalent to or better than within-subject.
  - Tang & Huth (2025): label-free converters plus two reference decoders beat within-participant decoders trained on the same amount of the goal participant's data (under 2 h of stories; up to 64 min of movies tested). Their decoders reached about half of a 10-hour own ceiling.
  - Thual et al. (2023): 30 aligned minutes reach what needs about 100 within-subject minutes.
  - Ferrante, Boccato and Toschi (2024): ridge maps on shared images bring cross-subject decoding close to within-subject.
  - Van Uden et al. (2018): hyperaligned group encoding models outperform a person's own.
  - On CNeuroMod, our exchange-rate study (sci:sha256:68834bf8…) prices 20 shared minutes at about 20 own labelled hours.
- **Local alignment.** Searchlight and piecewise local alignment are established (Guntupalli et al. 2016; Bazeille et al. 2021), as are ridge maps in 20-mm searchlights (Feilong et al. 2023). Our calibration study found local maps beating full maps on CNeuroMod, with a random-neighbour control (sci:sha256:52cadb26…). Here they are a second-dataset test of that finding, with a new self-only control.
- **BPD** reads its 41–55% cross-person transfer as reflecting highly participant-specific brain activity patterns.
- **Earlier cross-person decoding on BOLD Moments.** Ferrante, Boccato and Toschi built cross-subject video decoders on BOLD Moments (ISMRM 2025, abstract 4298), and Ferrante, Ciferri and Toschi (NeurIPS 2024 workshop) apply functional alignment across subjects to 1,000 short clips. Neither public abstract reports mapped decoders matching a person's own.
- **Cross-dataset and in-context decoders.** BRAID-fMRI (Khajehnejad et al. 2026) builds a shared space across eight datasets including BOLD Moments, without pricing a person's own data. BrainCoDec (Nan et al. 2026) adapts to new people from about 200 labelled images without fine-tuning.
- **Our earlier reports.** The averaging result on BOLD Moments (nine unmapped decoders keep 79–82%; one mapped decoder keeps 100% and nine keep 118% of the own half-data decoder, centred) was first reported in brief in our ensemble study (sci:sha256:184c3404…). The label-free maps come from our calibration study on CNeuroMod (sci:sha256:52cadb26…).
- **New here:**
  - the replication on ten people with nine references and 3-s videos;
  - the 25–500-video curve on both metrics;
  - the self-only control for local maps and the penalty dependence of local maps on this dataset;
  - comparisons with the person's own nine-seed and 1,000-video decoders.

## Limits

- **Unequal data.** The maps use the new person's responses to extra videos, without labels. Against the person's own decoder trained on all 1,000 labelled videos (0.912 centred, 0.901 raw), full-map averages fall short (0.904 centred, 0.846 raw), as do local maps at the CV penalty (0.902, 0.844). Rescaling decoder outputs to their own-data norm, which closes the raw-cosine gap on CNeuroMod (sci:sha256:68834bf8…), raises raw local only to 0.890 here, because these targets are whitened around their training mean (N23, H165 ✘).
- **Normalisation.** Every condition, including the 25-video maps, z-scores the new person's responses with means and standard deviations from all 1,000 of their training videos, so the stated calibration cost is understated.
- **Not fully label-free in preprocessing.** Each person's responses were z-scored with their own training videos, and reliability helped choose the vertices.
- **Scope.** One dataset of short videos; text-embedding targets only; 10 people; one decoder seed; one half-A/half-B split; one set of 102 test videos shared by everyone.

## Reproduce

Code is in `files/code/`. Run on Modal with `modal run files/code/modal_run.py --script <script> --args "<args>"`; results go to `logs/` on the data volume and are copied to `files/results/`.

- `modal_bmd_prep.py`: reads the fsLR32k pickles with a numpy-only restricted unpickler. `modal_bmd_targets.py`: text-description embeddings.
- `n13_bmd.py` → `bmd_ens.json`, `n13_summary.json`: unmapped averaging, decoders on all 1,000 videos.
- `n14_bmd_map.py` → `bmd_map.json`, `n14_summary.json`: half-A decoders, full maps, shuffled maps.
- `n15_bmd_mapcurve.py` → `bmd_mapcurve.json`: 25–500 videos, own 1,000-video decoder.
- `n16_bmd_private.py` → `bmd_private.json`: nine-seed ensembles, remainder test.
- `n17_bmd_local.py` → `bmd_local.json`: 20-mm local maps.
- `n21_bmd_distant.py <sub>` → `bmd_distant_<sub>.json`. Note: the distant-patch arm is stored under the key `local9`.
- `n23_bmd_self.py <sub>` → `n23/`; `n23_analyse.py` scores it.
- `n30_bmd_grid.py <sub>` → `n30/`: extended penalty grids; `n30_analyse.py files/results/n30 files/results/bmd_local.json files/results/bmd_map.json files/results/bmd_mapcurve.json` prints the N30 scores, intervals and verdicts.
- `bmd_price.py` gives the exploratory price (centred and raw, with a people bootstrap).
- `make_figure.py` draws the figure from `bmd_map.json`.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal A10G GPUs and CPU containers; PyTorch 2.6, NumPy. Feature model: `Qwen/Qwen2.5-7B`.

## References

- Twenty shared fMRI minutes plus strangers' decoders match about 20 labelled hours (2026). sci:sha256:68834bf8ea4a561e895fe0bba7a8a3159bfbb749356df5f8b05cd501d9a789e9.
- Averaging other people's fMRI movie decoders recovers most of a new person's decoding (2026). sci:sha256:184c3404e5ea9e2fc10532f0e65bc45c2fb6530191b688171a034effa0dadeec.
- A label-free linear map beats fine-tuning for moving an fMRI movie decoder to a new person (2026). sci:sha256:52cadb26e4c921744f61bc83e35399c5f7cc470a4fbcced4854f70457ead2761.

- Khajehnejad M., Tronti M., Habibollahi F. et al. (2026). Many brains, one geometry: a shared visual-semantic space for cross-dataset fMRI decoding. arXiv:2610.09352.
- Nan M., Yu M., Mai W. et al. (2026). Meta-learning in-context enables training-free cross subject brain decoding. arXiv:2604.08537.
- Ferrante M., Boccato T., Toschi N. (2025). Cross-modal brain decoding: using fMRI to decode video stimuli from integrated sensory streams. ISMRM 2025, abstract 4298; doi:10.58530/2025/4298.
- Ferrante M., Ciferri M., Toschi N. (2024). Video decoding from human fMRI data with a multi-stream sensory approach. NeurIPS 2024 workshop UniReps. https://nips.cc/virtual/2024/102653.
- Lahner B. et al. (2024). Modeling short visual events through the BOLD Moments video fMRI dataset and metadata. Nature Communications 15, 6241; doi:10.1038/s41467-024-50310-3; OpenNeuro ds005165.
- Haxby J. V. et al. (2011). A common, high-dimensional model of the representational space in human ventral temporal cortex. Neuron 72; doi:10.1016/j.neuron.2011.08.026.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Ferrante M., Boccato T., Toschi N. (2024). Through their eyes: multi-subject brain decoding with simple alignment techniques. Imaging Neuroscience; doi:10.1162/imag_a_00170.
- Guntupalli J. S. et al. (2016). A model of representational spaces in human cortex. Cerebral Cortex 26; doi:10.1093/cercor/bhw068.
- Bazeille T., DuPre E., Richard H., Poline J.-B., Thirion B. (2021). An empirical evaluation of functional alignment using inter-subject decoding. NeuroImage 245; doi:10.1016/j.neuroimage.2021.118683.
- Feilong M. et al. (2023). The individualized neural tuning model: precise and generalizable cartography of functional architecture in individual brains. Imaging Neuroscience; doi:10.1162/imag_a_00032.
- Van Uden C. E., Nastase S. A., Connolly A. C., Feilong M., Hansen I. et al. (2018). Modeling semantic encoding in a common neural representational space. Frontiers in Neuroscience 12; doi:10.3389/fnins.2018.00437.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Careil M., Raugel J. et al. (2026). Brain Perception Decoder. Meta FAIR. https://github.com/facebookresearch/brain-perception-decoder.
