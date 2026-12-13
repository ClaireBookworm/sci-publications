# A label-free linear map beats fine-tuning for moving an fMRI movie decoder to a new person

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** To reuse one person's fMRI movie decoder for a new person, map the new person's brain responses onto the original person's with a label-free linear map fitted on a shared movie. With 5–20 minutes of the new person's data, such a map keeps more of their own decoding than full-weight fine-tuning of the standard decoder on the same minutes. This was confirmed in a pre-registered test for a map that predicts each parcel from its 10 nearest parcels. A full (all-parcel) map with a fixed penalty does about as well under raw cosine (post hoc). With a cross-validated penalty, the full map did not beat fine-tuning (65.1, 73.5 and 76.7% against 70.7, 73.8 and 75.9%, six draws). The neighbourhood restriction matters mainly under centred cosine, and because the full map's cross-validated penalty is unreliable with few minutes.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Share of the new person's own above-chance decoding that another person's decoder keeps after calibration, by minutes of the new person's fMRI (raw cosine). Blue: local map, 10 nearest parcels. Orange: full-weight fine-tuning with stimulus labels (learning rate, layers and steps tuned within the calibration minutes). Green solid: full map with the penalty chosen by blocked cross-validation. Green dashed: full map with a fixed penalty (post hoc rerun, N18). Dotted: decoder applied unchanged. Mean ± s.e.m. over 12 ordered pairs of 4 people; six calibration draws pooled (three at 2 min).

## Setting

- **Data.** CNeuroMod, Algonauts 2025 release (CC0): 4 people with about 65 h of movie fMRI each, Schaefer-1000 parcels, TR 1.49 s. Each run is detrended and z-scored over its whole length before calibration takes its first N minutes.
- **Decoders.** Each person has a contrastive MLP decoder predicting V-JEPA 2, CLIP, CLAP and Qwen2.5-7B latents.
- **Standard vs shortcut-free decoders.** Standard decoders are trained with random contrastive batches. A published companion study (sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df) showed that such batches let the decoder identify the recording's source (a shortcut), and that same-run batches remove it. The decoders trained that way are called shortcut-free here.
- **Calibration data and test.** Calibration uses 16 *Friends* episodes excluded from every decoder's training. The test is the held-out film *The Wolf of Wall Street*, scored by retrieval.
- **Retained share.** (score of the source person's decoder on the new person − 0.5) / (new person's own decoder − 0.5), mean of 4 targets. Raw cosine is primary; centred cosine subtracts a fixed training-set target mean.

## Methods compared (same calibration minutes)

- **Full map.** Ridge from the new person's 1,000 parcels to the source's, around the identity. The penalty is chosen by blocked cross-validation within the minutes (grid 1 to 1e7). A post hoc rerun (N18) also uses a fixed penalty of 1e3 and a grid floored at 1e3.
- **Local map.** The same, but each parcel is predicted only from the new person's K nearest parcels (MNI centroids). K = 30 was the registered primary in N8 v1; K = 10 was chosen after it and confirmed on fresh draws and decoder seeds (N8 v2).
- **Fine-tuning.** The source decoder trained on the new person's labelled minutes, with a tuned schedule.
- **Controls** (K = 10):
  - a zero-minute map fitted on the *other two* people;
  - the source's data shifted by half an episode;
  - 10 random parcels instead of the nearest;
  - fixed smoothing over the nearest parcels.

All tests were pre-registered: files/prereg/prereg_N8_v1–v3, N9_v1–v2 and N18_v1, with hashes and UTC stamps. Five of 17 registered predictions failed (H107, H108, H116, H121, H123); `score_all_predictions.py` lists them all.

## Results

| Minutes | Unchanged | Full map (CV) | Full map (fixed 1e3) | Local K = 10 | Fine-tuning |
|---|---|---|---|---|---|
| 2 | 68.4% | 60.8% | 70.0% | 67.3% | 64.2% |
| 5 | 68.4% | 65.1% | 73.4% | 73.0% | 70.7% |
| 10 | 68.4% | 73.5% | 76.8% | **78.0%** | 73.8% |
| 20 | 68.4% | 76.7% | 80.3% | **81.3%** | 75.9% |

Raw cosine. The table pools six calibration draws: draws 0–2, used to choose K = 10, and the confirmation draws 3–5. The fixed-penalty column comes from N18 (six draws).

- **Confirmation against fine-tuning** (draws 3–5 only, fresh decoder seeds; H113 ✔, H114 ✔).
  - K = 10 kept 73.5%, 77.8% and 81.5% at 5, 10 and 20 min, against 70.5%, 73.8% and 76.5% for fine-tuning.
  - It won in 9/12 and 12/12 pairs at 5 and 10 min.
  - The 20-min comparison (12/12) was not a registered prediction.
  - Under centred cosine: 81%, 86% and 91% against 73%, 76% and 78%.
  - K = 20, registered as reported, kept 72.4%, 77.9% and 83.4% at 5, 10 and 20 min, and beat K = 10 at 20 min in 12/12 pairs.
- **Against the full map** (H115 ✔, registered as K = 10 > CV full map + 0.03 at 20 min: +0.039).
  - With a fixed penalty (N18), the raw difference at 5 min is −0.003 (H149 ✔); local minus fixed full is −0.3, +1.3 and +1.1 points at 5, 10 and 20 min (local ahead in 5, 9 and 9 of 12 pairs).
  - The registered floored grid (1e3–1e7, same criterion) keeps 72.4%, 73.5% and 76.8% at 5, 10 and 20 min. At 2 and 5 min the floor closes most of the gap between the cross-validated and fixed-penalty full maps (62.2 → 70.1% and 65.2 → 72.4%; 101% and 88% of it), so the grid edge explains the 5-min problem. At 10 and 20 min it closes none: the result equals the old full map, because cross-validation never chose a penalty below 1e3 there and chose 1e5–1e7 in 37/72 and 29/72 cells. The selection criterion explains 10–20 min.
  - The 1e3 penalty was proposed after the *Wolf* scores were seen (by the reviewer). Feilong et al. (2023) fixed their ridge penalty at 1e3 from pilot data.
  - At 10 and 20 min the local map leads by about 0.01 raw.
  - Under centred cosine the local map leads at 5, 10 and 20 min in 12/12 pairs (79.8% vs 75.9%, 86.8% vs 79.9%, 90.5% vs 83.9%; H150 ✔).
  - The fixed-penalty full map also beats fine-tuning at 5–20 min (post hoc).
- **The first registered test.** K = 30, the registered primary, fell 0.007 short of fine-tuning at 5 min (H107 ✘). No method in that test beat the unchanged decoder at 2 min (H108 failed); the fixed-penalty full map later did (70.0%, post hoc).
- **The map is mostly personal** (20 min, K = 10; raw / centred):
  - local map 80.5% / 89.6%; unchanged 67.8% / 69.3%;
  - zero-minute map from other people 65.4% / 74.4% (H116 ✘). It recovers none of the gain under raw cosine and about a quarter under centred cosine.
  - random neighbours 71.4% / 80.3%, about half the centred gain (28% raw) (H118 ✔);
  - shifted source 44% (H117 ✔); fixed smoothing 53% (H119 ✔).
- **With shortcut-free decoders.** Their own score is 0.774, so shares are lower.
  - Unchanged 59%. At 5 and 20 min, local K = 10 keeps 65% and 75% against 58% and 66% for the cross-validated full map (H120 ✔).
  - At 80 min K = 30 keeps 82.4% against 80.0% for the full map; at 180 min the full map wins (85% against 84% and 79%).
  - In size, K = 10 closes 15% of the unchanged-to-own gap at 5 min and 38% at 20 min.
- **Averaging decoders beats a single calibrated decoder** (N9 v2).
  - With no data from the new person, the average of the other three people's unchanged decoders keeps 84.1% (centred 87.0%).
  - That beats one local-mapped decoder at 5 and 20 min under raw cosine (0/12 and 3/12 pairs for the single map; 11/12 at 20 min centred).
  - Local maps feeding the average reach 85.7% and 89.6% (raw). The unmapped average was not 5 points below these (H123 ✘).
  - Mapping to a third person and then using the source's decoder keeps 60% (H121 ✘). That route is capped near 69%, the source decoder applied to the third person's own data.

## Prior work

- **Local maps by minutes.** Feilong et al. (2023, individualized neural tuning model) fit ridge maps inside 20-mm searchlights for a new participant and find that 10–20 min of movie data suffice for many benchmarks. They map a template to the person and do not transfer a fixed decoder or compare fine-tuning.
- **Local and piecewise alignment.** Bazeille et al. (2021) benchmark piecewise and searchlight Procrustes, optimal transport and ridge. ProMises adds a spatial prior.
- **Decoder transfer with alignment.** Ferrante et al. (2023) map people into one person's decoder with ridge maps at 10–100% of shared images. Align, Then Adapt (Zangos et al. 2025) compares alignment with end-to-end fine-tuning on limited data and finds alignment followed by fine-tuning better than fine-tuning alone. MindAligner (Dai et al. 2025) learns a low-rank linear map from a new person to a known person and keeps that person's image decoder, beating fine-tuned MindEye2 on most metrics with about 1 hour of data; its map is trained with a decoding loss (not label-free), on images, with no curve over minutes. Thual et al. (2023) report movie alignment by minutes. Tang and Huth (2025) apply reference decoders through label-free converters, and two references beat one.
- **New here:**
  - local against full map for transferring a fixed decoder at 2–20 min, including the role of the penalty and the crossover by 180 min;
  - the head-to-head with full-weight fine-tuning of the same decoder on the same minutes;
  - controls showing the gain is mostly personal.

## Limits

- Four people (12 dependent pairs), one test film, parcel inputs, one decoder family.
- The new person must watch episodes the source person watched. Alignment also uses the source's scans of them; fine-tuning does not.
- Fine-tuning was full-weight, on standard decoders only, with checkpoints from 25 steps. The earliest checkpoint was often chosen. A label-trained local input map and fine-tuning of shortcut-free decoders were not tested.
- The full map's grid and selection rule were not tuned before N18.
- The shortcut-free comparison (H120) still uses only the cross-validated full map, so it has the same penalty problem; no fixed-penalty full map was run for shortcut-free decoders.
- Normalisation uses whole runs, so the 2- and 5-min conditions benefit from statistics of longer recordings (all arms equally).

## Reproduce

Code is in `files/code/`:

- `calib_v3.py <draw> <minutes> local=10 local=30 [controls] [other] [ensctrl] [fullfix] [noft] [samerun] [tseed=N]`;
- `score_all_predictions.py` scores all 17 registered predictions from `files/results/`;
- `make_figure.py` draws the figure.

Feature files (V-JEPA 2, CLIP, CLAP, Qwen) are computed from the released movies as in the companion study. Predictions numbered outside this paper (for example H110–H112) belong to other studies. Data: `datalad install https://github.com/courtois-neuromod/algonauts_2025.competitors`.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal A10G GPUs and CPU containers; PyTorch 2.6, NumPy. Feature models: `facebook/vjepa2-vitl-fpc64-256`, `openai/clip-vit-large-patch14`, `laion/clap-htsat-fused`, `Qwen/Qwen2.5-7B`.

## References

- Feilong M., Nastase S. A., Jiahui G., Halchenko Y. O. et al. (2023). The individualized neural tuning model: precise and generalizable cartography of functional architecture in individual brains. Imaging Neuroscience; doi:10.1162/imag_a_00032.
- Bazeille T., DuPre E., Richard H., Poline J.-B., Thirion B. (2021). An empirical evaluation of functional alignment using inter-subject decoding. NeuroImage 245; bioRxiv 2020.12.07.415000.
- Andreella A. et al. (2023). Enhanced hyperalignment via spatial prior information (ProMises). arXiv:2209.07960.
- Ferrante M., Boccato T., Toschi N. (2023). Through their eyes: multi-subject brain decoding with simple alignment techniques. arXiv:2309.00627.
- Zangos C., Ebadulla D. et al. (2025). Align, Then Adapt: few-shot fMRI visual reconstruction for new subjects. arXiv:2505.01670.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). Companion study; sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- Careil M., Raugel J. et al. (2026). Brain Perception Decoder: reconstructing long-form videos, sounds and language from fMRI. Meta FAIR. github.com/facebookresearch/brain-perception-decoder.
- Dai Y., Yao Z., Song C. et al. (2025). MindAligner: explicit brain functional alignment for cross-subject visual decoding from limited fMRI data. ICML 2025; arXiv:2502.05034.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
