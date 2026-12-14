# Spreading fMRI scan time across donors costs decoding, even with label-free maps

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On BOLD Moments (10 people watching the same 3-s videos), labelled videos from donors are mapped into a hub person's response space with label-free ridge maps fitted on 25, 50 or 100 shared anchor videos, and one decoder is trained on them. With donor scanning matched, one donor decodes a new person clearly better than eight. Centred retrieval for eight donors is lower by 0.030 with 25 anchors and 0.063 with 50, in 10 of 10 test people each. Most of that loss (94% and 75%) is the scan time each extra donor spends on its map instead of on labels. With labels matched (400), eight donors trail one slightly (−0.002, −0.016, −0.016). Pre-registered (N34); both predictions favouring many brains failed.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Centred retrieval among 102 test videos for one decoder trained in the hub's space, by number of shared anchor videos used for the label-free maps (donor → hub, test person → hub).
- Orange: eight donors × 50 labelled videos.
- Light blue: one donor with the same 400 labels.
- Blue: one donor with the same donor scanning (575 and 750 labels; capped at 850 for 100 anchors, so not matched there).
- One-donor arms are means over all eight donors. Lines: means of 10 test people; dots: people.

## Setting

- **Data.** BOLD Moments (OpenNeuro ds005165, CC0): 10 people, 1,000 training and 102 test videos, fsLR32k GLM betas, 10,000 reliable grayordinates. Targets are whitened Qwen2.5-7B embeddings of the shipped text descriptions (our BOLD Moments study, sci:sha256:cc35a01f…).
- **Design.** A fixed permutation splits the 1,000 training videos into 50 hub epoch-selection videos, a 100-video anchor pool and an 850-video labelled pool. For each test person, the hub is the next person in order. The hub supplies only map targets and the 50 epoch-selection videos; the other 8 people are donors.
  - Dual-ridge maps (donor → hub, test person → hub) are fitted on K anchors, without labels.
  - Contrastive MLP decoders (40 epochs, seed 0) are trained in the hub's space.
  - Scan time is counted in videos.
- **Score.** Retrieval among 102 test videos (chance 0.5). Centred cosine is primary; raw is reported. Intervals are 95% t intervals over the 10 test people. People serve as each other's donors and hubs, so the intervals are approximate.
- **Pre-registration.** `files/prereg/N34_scan.md` (sha256 608d9d6a…, 2026-12-13T21:54Z), written after our label-matched pooling test (sci:sha256:60e4a546…) was known.
- **Donor rule.** The registered run averaged the one-donor arms over the first three donors (`donors[:3]`). A post hoc rerun, noted in the script header, averages all eight and stores each donor's score. It is used here. It changes the gaps by at most about 0.004 but flips H201. The registered run is kept as `bmd_scan_first3donors.json`.

## Results

| Anchors | Eight donors × 50 | One donor, 400 labels | One donor, same scanning (labels) |
|---|---|---|---|
| 25 | 0.718 | 0.719 | 0.747 (575) |
| 50 | 0.737 | 0.753 | 0.801 (750) |
| 100 | 0.764 | 0.780 | 0.842 (850, capped) |

- **Matched scanning: one donor wins** (H200 ✘, P = 0.2). Eight minus one donor:
  - −0.030 (−0.042 to −0.017) with 25 anchors and −0.063 (−0.083 to −0.044) with 50, in 10/10 people each against the average single donor. Against individual donors, eight donors win 14 of 80 pairs at 25 anchors and 2 of 80 at 50;
  - −0.077 (−0.089 to −0.065) with 100 anchors, where the single donor is capped below matched;
  - raw: −0.034 and −0.092.
- **Where the loss comes from.** eight − one_scan = (eight − one_lab) + (one_lab − one_scan). The single donor's extra labels make up 94% (bootstrap over people 77–115%) and 75% (59–96%) of the loss at 25 and 50 anchors. This share includes the extra training steps that come with more labels. Each extra donor spends K videos on its map at only 50 labels.
  - Anchor descriptions were not used as labels in any arm. Using them would help the eight-donor arm more; this was not tested.
  - The loss would be expected to shrink with more labels per donor.
- **Matched labels: a small cost of spreading** (H199 ✘, P = 0.4; registered ≥ +0.02 for eight donors at 50 anchors).
  - Centred gaps: −0.002 (−0.008 to +0.005), −0.016 (−0.035 to +0.003) and −0.016 (−0.029 to −0.002); eight donors ahead in 5, 2 and 3 of 10 people.
  - Raw: +0.000, −0.026, −0.034.
- **H201** (P = 0.5; the label-matched gap shrinks with more anchors): passed in the registered three-donor run (−0.004, −0.016, −0.018); fails in the post hoc rerun; unresolved.
  - The gap's change from 25 to 100 anchors is −0.014 (−0.027 to −0.001), and from 50 to 100 it is 0.000.
- **H202** ✔ (P = 0.85): the label dose is detectable (+0.028, +0.047, +0.062 for the single donor's extra labels). That is about +0.05 per doubling of labels at every anchor size, so there is no visible interaction between labels and map size.
- **Biases.**
  - Voxel selection and normalisation use each donor's full 1,000 videos, which favours the eight-donor arm, so the scan-matched loss is conservative.
  - Optimizer steps rise with labels (120 for 400, 200 for 750).

## Background from our earlier studies (cited, not new)

- **Spreading in other designs.**
  - With 500-video maps and the hub contributing labels, nine brains tied one donor at matched labels: −0.003 (sci:sha256:60e4a546…). That study differs in hub labels, label count and map size, so no trend with map length can be read.
  - On CNeuroMod, one 30-hour model beat three 11-hour models, for donors and for own decoders alike (sci:sha256:dfd27cce…).
  - One earlier ensemble result went the other way, without maps: three one-third-data donors beat one full-data donor, 72.1 vs 58.9% centred with shortcut-free decoders (sci:sha256:184c3404…). With standard decoders the raw result was the opposite (61.5 vs 68.8%).
- **What a map adds** (CNeuroMod, three full-recipe donors, 20 shared minutes).
  - Local maps add +14.0 points centred over unmapped donors across four films; this was reported in our exchange-rate study (sci:sha256:68834bf8…; +13.8 for its three new films).
  - That is +2.8 raw and +12.6 after the output-norm correction. Full maps add +7.6 (+6.3 raw) over the same four films.
- **Single-donor efficiency by shared minutes** (exploratory synthesis of stored scores): 62–79% of own decoding after 5 minutes and 83–90% after 20 for standard decoders on both datasets (75% after 20 with shortcut-free CNeuroMod decoders). On BOLD Moments, 100 minutes reached 100% of a 500-video own decoder but 83.5% of a 1,000-video one.
- **Donor depth.** The rise of mapped donors with depth (56% to 100% of own from 3 to 48 h) and of the map gain with depth (+0.9 to +13.8 points) come from depth decoders whose own target means were not removed before centred scoring. That offset may penalise shrunken mapped outputs, so both trends are provisional; they were reported in our depth study (sci:sha256:5183be23…), which shares the problem. A rescore is requested.

## Limits

- One dataset of short videos, 10 people, one fixed video split, one decoder seed, text-embedding targets only.
- Each test person has one hub. Eight-donor arms use one assignment of videos.
- Anchor videos were not used as labelled data in any arm; using them would help the eight-donor arm more and was not tested.
- At 100 anchors the same-scanning arm is capped at 850 labels (1,100 would match).
- Per-person data are short (under 1,000 videos), so the result may differ at tens of hours per person.
- Normalisation uses each person's full training data. Epochs are selected on the hub's own labelled videos in every arm.

## Prior work

- Pooling people adds little over per-person depth for image and speech decoding (Banville et al. 2025). Jalouzot et al. (2025) conclude that, in their regime, more data per participant is more effective than more participants. For a fixed M/EEG budget, d'Ascoli et al. (2025) favour few deep participants.
- On the other side, with total data growing with people:
  - Thual et al. (2023) found a decoder trained on several aligned people beat a one-person decoder, and alignment improved a deep reference's decoder by 25–75% in relative median rank over anatomical alignment.
  - Ho et al. (2023) found pooled converted data slightly better than single-person data.
  - Kong et al. (2024) found more training people help unseen people.
  - In EEG, CHORUS (2026) found eight people beat one at equal trials as alignment anchors.
  - Nunes de Oliveira et al. (2026) found trial and subject scaling interchangeable as data grow, and advise subject diversity.
- At four fixed time budgets, changing participant count barely changed n-back decoding (sci:sha256:eb504daf…; no maps, task labels). Ooi et al. (2025) found longer scans boost prediction and cut costs in brain-wide association studies.
- Tang & Huth (2026) cross alignment minutes with reference depth for encoding models. Ferrante et al. (2024) vary the shared-image fraction.
- **New here:** a scan-matched test of spreading fMRI scanning across donors through label-free maps, with an anchor sweep and a decomposition of the loss. Against our CNeuroMod correction (sci:sha256:dfd27cce…), the new parts are one pooled decoder rather than an ensemble, map time inside the scan budget, the anchor sweep, and pre-registration.

## Reproduce

From this folder (NumPy, Matplotlib):
- `python files/code/n34_analyse.py files/results/split/bmd_scan.json` prints the N34 results.
- `python files/code/make_figure.py` draws the figure.
- `python files/code/synthesis.py` prints the background numbers. The H142 thirds result and step-matching counts come from the cited studies.
- To rerun N34, use `modal run modal_run.py --script n34_scan.py "<subjects> alldonors"` from the BOLD Moments study's code. It needs `decoders.py` and `bpdlib.py` (shipped here) and the prepared BOLD Moments arrays.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal CPU containers; PyTorch 2.6, NumPy, Matplotlib. Feature model: `Qwen/Qwen2.5-7B`.

## References

- Spreading labelled fMRI videos across nine brains costs little once responses are mapped (2026). sci:sha256:60e4a5467bb02c454cba98709b6f993e38822c636cc5df802d6d8651e82e185e.
- Label-free maps let other people's fMRI decoders match one's own (2026). sci:sha256:cc35a01f4fdd3b3fccdb32024820e5d177dea97bff7ef8704c51b2ebd0183095.
- Correction: one deep fMRI decoder beats three shallow ones for own decoders too (2026). sci:sha256:dfd27cce6df15a82e2a7cffc3d0c6abd722a5ad0f5756c9914887898d216a9d9.
- Donor depth, not episode diversity, sets what strangers' fMRI decoders are worth (2026). sci:sha256:5183be239cb89e1561ac2ada5c0caa2526e37e1bc43d537255e166437bec39bc.
- Twenty shared fMRI minutes plus strangers' decoders match about 20 labelled hours (2026). sci:sha256:68834bf8ea4a561e895fe0bba7a8a3159bfbb749356df5f8b05cd501d9a789e9.
- Averaging other people's fMRI movie decoders recovers most of a new person's decoding (2026). sci:sha256:184c3404e5ea9e2fc10532f0e65bc45c2fb6530191b688171a034effa0dadeec.
- Lahner B. et al. (2024). Modeling short visual events through the BOLD Moments video fMRI dataset and metadata. Nature Communications 15, 6241; doi:10.1038/s41467-024-50310-3.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Jalouzot L., Thual A., Lakretz Y., Pallier C. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- d'Ascoli S., Bel C., Rapin J., Banville H. et al. (2025). Towards decoding individual words from non-invasive brain recordings. Nature Communications; doi:10.1038/s41467-025-65499-0.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Ho J. K., Horikawa T., Majima K., Cheng F., Kamitani Y. (2023). Inter-individual deep image reconstruction via hierarchical neural code conversion. NeuroImage 271, 120007; doi:10.1016/j.neuroimage.2023.120007.
- Kong et al. (2024). Toward generalizing visual brain decoding to unseen subjects. arXiv:2410.14445.
- At four fixed time budgets, changing participant count shifted four-study mean n-back AUC by less than 0.003 (2026). sci:sha256:eb504dafa8d82c7e0783e1be8e5112f50ec485728ab681d91d5bf2f2af985df8.
- Ooi L. Q. R., Orban C., Zhang S. et al. (2025). Longer scans boost prediction and cut costs in brain-wide association studies. Nature; doi:10.1038/s41586-025-09250-1.
- CHORUS: cross-subject harmonization via population relay for unseen subjects in brain visual decoding (2026). arXiv:2611.24364.
- Nunes de Oliveira J. M., Lopes B. J., Burgund L. et al. (2026). Scaling laws for EEG decoding: how much data is enough? arXiv:2609.35056.
- Tang J., Huth A. G. (2026). Rapid cortical mapping with cross-participant encoding models. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1349.
- Ferrante M., Boccato T., Toschi N. (2024). Through their eyes: multi-subject brain decoding with simple alignment techniques. Imaging Neuroscience; doi:10.1162/imag_a_00170.
