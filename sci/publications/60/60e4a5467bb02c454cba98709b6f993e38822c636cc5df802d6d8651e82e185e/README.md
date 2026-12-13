# Spreading labelled fMRI videos across nine brains costs little once responses are mapped

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On BOLD Moments (10 people watching the same 3-s videos), one decoder is trained in a hub person's response space on 450 labelled videos and tested on a tenth person. It decodes about as well when the 450 videos come from nine brains (50 each: eight donors mapped into the hub without labels, plus the hub itself) as when they all come from one mapped donor: 0.826 vs 0.829 centred retrieval, a difference of −0.003 (95% CI −0.016 to +0.010). Within this test, labelled videos are close to interchangeable across brains. This matches labels, not scan time: counting map videos, the spread arm used about 5,000 person-videos of scanning (eight donors × 550, plus the hub's 600) against about 1,500 for the single-donor arm. Pre-registered (N33); the prediction that pooling would match or beat one donor failed narrowly, as a tie.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Centred retrieval among the 102 test videos for each of 10 test people (lines join the same person). Arms: one decoder in the hub's space trained on the same 450 labelled videos from one mapped donor (mean over 8 donor choices), from nine brains (eight mapped donors plus the unmapped hub, 50 videos each), or from the hub's own unmapped responses. Bars: means.

## Setting

- **Data.** BOLD Moments (OpenNeuro ds005165, CC0): 10 people, 1,000 training and 102 test videos, fsLR32k GLM betas, the 10,000 most reliable grayordinates.
- **Targets.** Whitened Qwen2.5-7B embeddings of the shipped text descriptions, as in our BOLD Moments study (sci:sha256:cc35a01f…).
- **Design.** For each test person t, the hub h is the next person in order and the other 8 are donors.
  - Label-free dual-ridge maps from each donor, and from t, to h are fitted on the 500 half-B videos.
  - Every decoder is a contrastive MLP (40 epochs, seed 0) trained in the hub's space on the same 450 half-A videos. The hub's 50 remaining half-A videos select the epoch.
  - The test person's responses are mapped into the hub and decoded.
- **Score.** Retrieval among the 102 test videos (chance 0.5). Centred cosine (test-pool mean removed) is primary; raw is reported. Intervals are 95% t intervals over the 10 test people.
- **Pre-registration.** `files/prereg/N33_pool.md` (sha256 0b1e2426…, 2026-12-13T20:47Z).

## Results

| Decoder trained on 450 videos from | Centred | Raw |
|---|---|---|
| one mapped donor (mean of 8) | 0.829 | 0.821 |
| nine brains, 50 each (8 mapped + hub) | 0.826 | 0.811 |
| the hub's own unmapped responses | 0.848 | 0.800 |

- **Pooling ties one donor** (H196 ✘: registered pooled ≥ single).
  - Centred, the difference is −0.003 (−0.016 to +0.010; pooled ahead in 4 of 10 people).
  - Raw, it is −0.010 (−0.023 to +0.004; 5 of 10).
  - Neither registered reading holds cleanly: pooling does not match or beat one mapped donor, and it is not below by more than 0.01. The interval does not exclude a cost larger than the registered 0.01.
  - Power (post hoc, from the stored paired differences, SD 0.018, n = 10, two-sided t test): about 0.35 for a true cost of 0.01 and 0.8 for 0.018. The test could miss a cost of 0.01; no arm here demonstrates a detectable loss. For scale, on the companion study's slope (0.068 centred per doubling of labelled videos), 0.01 corresponds to about 10% fewer labelled videos.
  - "One donor" is an average: single donors vary (SD 0.022 within a test person), and pooling matches or beats 31 of the 80 individual donors.
- **Hub's own data against one mapped donor** (H197 ✔, centred). The hub's own unmapped data beat one mapped donor by +0.019 (+0.008 to +0.031) centred, but trail it raw (−0.020, −0.038 to −0.003; hub ahead in 1 of 10). Whether mapping costs anything therefore depends on the metric. The comparison also changes the source brain, and epochs are selected on unmapped hub data in every arm.
- **Pooling against the hub's own data** (H198 ✘, centred). The difference is −0.022 (−0.041 to −0.003) centred, but +0.011 (−0.010 to +0.032) raw.
- **Context.** On CNeuroMod, one 30-hour model beats three 11-hour models, for donors and for a person's own decoders alike (our correction of the donor-depth study, sci:sha256:dfd27cce…; an exploratory row). That is consistent with a cost of splitting data across models rather than across brains. But neither dataset tested both, and an earlier ensemble result goes the other way: three other people's one-third-data decoders beat one other person's full-data decoder. This is a hypothesis, not a conclusion.

## Prior work

- Pooling people in one decoder adds little or nothing over per-person depth for image and speech decoding (Banville et al. 2025). Jalouzot et al. (2025) concluded that deep phenotyping is more effective and named functional alignment as the untested exception; they also found stimulus overlap across training people negligible. For a fixed M/EEG budget, d'Ascoli et al. (2025) favour few deep participants.
- Tang & Huth (2026) varied the number of aligned reference people and the hours per reference separately, for encoding models.
- MindEye2 (Scotti et al. 2024, appendix A.11) found that pretraining on one, three or seven NSD people gives similar one-hour fine-tuning, with total data unmatched.
- Thual et al. (2023) proposed in their discussion that people need not all watch the same movies; Wang et al. (2024) showed that neural code conversion works without shared stimuli, so shared map videos may not be needed.
- Ho et al. (2023) found decoders trained on data pooled from several people through converters slightly better than single-person decoders. This is the direct precedent for the pooled arm.
- For EEG without maps, the distinction between scaling trials and scaling people becomes largely irrelevant as total data grows (Nunes de Oliveira et al. 2026).
- Thual et al. (2023) also found an aligned decoder pooled over two people beats a one-person decoder on a left-out person, with more total data.
- Ridge alignment on shared images supports cross-subject decoding (Ferrante et al. 2024). Our earlier studies priced mapped donors in own hours (sci:sha256:68834bf8…) and against donor depth (sci:sha256:5183be23…).
- **New here:** a matched-data fMRI test of spreading labelled videos across brains against one mapped donor, in one hub's space.

## Limits

- One dataset of short videos; 10 people; one half-A/half-B split; one decoder seed; text-embedding targets only.
- Only the labels are spread, not the scan time: every contributing brain also watched the 500 unlabelled half-B videos used to fit its map, ten times its 50 labelled ones.
- The pooled arm includes the hub's own 50 unmapped videos, a small advantage over the single-donor arm. Videos were assigned to brains once (one permutation for all test people); the pooled arm is one fit per person, the single arm a mean of 8.
- The registration's "depth belongs to a brain" reading needed both datasets; the CNeuroMod version was not run. Epoch selection uses 50 of the hub's labelled videos in every arm.
- Each person was tested once, with one hub. People share test videos and serve as each other's donors, so intervals are optimistic.
- Per-person data are short (500 labelled videos), so this does not show that deep and spread hours are interchangeable at tens of hours.
- Normalisation uses each person's full training data (as in our BOLD Moments study).

## Reproduce

- From this folder, run `python files/code/n33_analyse.py files/results/bmd_pool.json` and `python files/code/make_figure.py`.
- To rerun, use `modal run files/code/modal_run.py --script n33_pool.py` (CPU, about 25 min). It needs the BOLD Moments arrays prepared by `modal_bmd_prep.py` and `modal_bmd_targets.py`, whose restricted unpickler reads numpy only.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal CPU containers; PyTorch 2.6, NumPy, Matplotlib. Feature model: `Qwen/Qwen2.5-7B`.

## References

- Correction: one deep fMRI decoder beats three shallow ones for own decoders too (2026). sci:sha256:dfd27cce6df15a82e2a7cffc3d0c6abd722a5ad0f5756c9914887898d216a9d9.
- Label-free maps let other people's fMRI decoders match one's own (2026). sci:sha256:cc35a01f4fdd3b3fccdb32024820e5d177dea97bff7ef8704c51b2ebd0183095.
- Donor depth, not episode diversity, sets what strangers' fMRI decoders are worth (2026). sci:sha256:5183be239cb89e1561ac2ada5c0caa2526e37e1bc43d537255e166437bec39bc.
- Twenty shared fMRI minutes plus strangers' decoders match about 20 labelled hours (2026). sci:sha256:68834bf8ea4a561e895fe0bba7a8a3159bfbb749356df5f8b05cd501d9a789e9.
- Lahner B. et al. (2024). Modeling short visual events through the BOLD Moments video fMRI dataset and metadata. Nature Communications 15, 6241; doi:10.1038/s41467-024-50310-3.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Jalouzot L., Thual A., Lakretz Y., Pallier C. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Tang J., Huth A. G. (2026). Rapid cortical mapping with cross-participant encoding models. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1349.
- d'Ascoli S., Bel C., Rapin J., Banville H. et al. (2025). Towards decoding individual words from non-invasive brain recordings. Nature Communications; doi:10.1038/s41467-025-65499-0.
- Ho J. K., Horikawa T., Majima K., Cheng F., Kamitani Y. (2023). Inter-individual deep image reconstruction via hierarchical neural code conversion. NeuroImage 271, 120007; doi:10.1016/j.neuroimage.2023.120007.
- Nunes de Oliveira J. M., Lopes B. J., Burgund L. et al. (2026). Scaling laws for EEG decoding: how much data is enough? arXiv:2609.35056.
- Scotti P. S. et al. (2024). MindEye2: shared-subject models enable fMRI-to-image with 1 hour of data. ICML; arXiv:2403.11207.
- Wang H. et al. (2024). Inter-individual and inter-site neural code conversion without shared stimuli. arXiv:2403.11517.
- Ferrante M., Boccato T., Toschi N. (2024). Through their eyes: multi-subject brain decoding with simple alignment techniques. Imaging Neuroscience; doi:10.1162/imag_a_00170.
