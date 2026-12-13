# Averaging other people's fMRI movie decoders recovers most of a new person's decoding

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** With standard (shortcut-prone) contrastive decoders, a new person's movie fMRI can be decoded with no calibration beyond per-run z-scoring, by averaging the predictions of decoders trained on other people.

- On CNeuroMod, averaging three other people's unchanged decoders keeps 84% (*The Wolf of Wall Street*), 78% (*The Bourne Supremacy*) and 87% (*Hidden Figures*) of the person's own decoder, against 69%, 65% and 72% for one other person's decoder.
- The gain exceeds that of extra training seeds: three seeds of one person keep 74%, 69% and 77%, about one third of the gain from three people. Three people also supply three times the training data.
- Pooled training ties averaging under raw cosine (84% vs 84%), and averaging wins under centred cosine (87% vs 84%).
- The *Wolf* 84% was first reported, as a control arm, in a published companion study (sci:sha256:52cadb26e4c921744f61bc83e35399c5f7cc470a4fbcced4854f70457ead2761). *Bourne* is the clean test of the headline.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Share of the new person's own above-chance decoding kept by averaging k other people's unchanged decoders (k = 1–3), for two held-out films. Open squares: three training seeds of one other person. Diamond: one decoder trained on the three other people's pooled data (*Wolf*). Mean ± s.e.m. over the 4 target people (raw cosine; for k = 1 and 2, mean over all subsets).

## Setting

- **Data.**
  - CNeuroMod, Algonauts 2025 release (CC0): 4 people with about 65 h of movie fMRI each, Schaefer-1000 parcels in MNI space.
  - Le Petit Prince English (OpenNeuro ds003643, CC0; 49 listeners).
  - BOLD Moments (OpenNeuro ds005165, CC0; 10 people).
- **Decoders.** Each person has contrastive MLP decoders for V-JEPA 2, CLIP, CLAP and Qwen2.5-7B latents, trained with three seeds. For each film, the decoders were retrained with that film held out.
- **Test.** The new person's fMRI on the held-out film goes unchanged into the other people's decoders, and their predicted latents are averaged. The new person's test runs are detrended and z-scored with their own whole-run statistics. This uses no labels, but it is an offline use of their data.
- **Score.** Retained share = (score − 0.5) / (own decoder's score − 0.5), using retrieval among all test items, mean of targets.
- **Two meanings of "centred".** For CNeuroMod, *centred* subtracts a fixed training-set target mean from predictions and targets; the primary metric there is raw cosine, as registered. For Le Petit Prince and BOLD Moments, *centred* subtracts the test pool's mean prediction (and, for BOLD Moments, the test pool's mean target); it is the registered primary metric there.
- **Pre-registration.** files/prereg: N9 v2, N10 v1–v2, N11, N12, N13, N14 and N20, with hashes and UTC stamps. Seven of 22 registered predictions failed (H123, H128, H131, H135, H138, H154, H156); `score_all_predictions.py` lists them all. The *Wolf* 84% was first seen in N9 v2, before N10 was registered.

## Results

| | *Wolf* | *Bourne* | *Hidden Figures* |
|---|---|---|---|
| 1 other person | 68.8% | 64.9% | 71.6% |
| 2 other people | 79.3% | 74.1% | 82.4% |
| 3 other people | **84.1%** | **78.3%** | **87.3%** |
| 3 seeds of 1 other person | 73.8% | 68.9% | 77.4% |
| 3 people × 3 seeds | 87.1% | 80.4% | 90.8% |
| 1 decoder pooled over 3 people | 83.8% | — | — |

Raw cosine. The *Hidden Figures* column comes from N20's decoders and was not a registered test of the k-curve.

- **More people help, beyond extra models** (H125, H126, H129, H130 ✔). Three seeds of one person give about one third of the gain of three people (33% *Wolf*, 30% *Bourne*). Three people also bring three times the data.
- **Fair reference** (H127 ✔). Against the person's own three-seed ensemble (+4.8% over their single decoder), three people keep 80.2% and 75.1%.
- **Pooled training** (H128 ✘ by 0.003). Raw scores tie (83.8% vs 84.1%; per person −2.1 to +1.0 points); under centred cosine averaging wins in 4/4 people (87.0% vs 83.5%). One untuned seed, one film.
- **Shortcut-free decoders** (H132 ✔). With same-run decoders, one, two and three people keep 59.1%, 68.1% and 72.3%. There is no seeds control for these decoders: one seed only, so model count is not controlled here.
- **People or hours** (H131 ✘, H142 ✔).
  - With standard decoders, three people's one-third-data decoders lose to one full-data person under raw cosine (61.5% vs 68.8%) but win centred (83.7% vs 70.1%).
  - With shortcut-free decoders, three thirds beat one full person on both metrics (69.6% vs 59.1% raw; 72.1% vs 58.9% centred).
  - Three thirds are also three models, and one person's third transfers as well as their full data (58.7% vs 59.1%), so model count may explain the win; averaging three thirds of one person was not run.
- **Many brains** (Le Petit Prince, 49 listeners; about 1 h each; whitened targets, centred scores).
  - Averaging 1, 3, 10 and 40 other listeners' decoders gives retrieval 0.541, 0.559, 0.577 and 0.590 (H134 ✔, rising), against 0.564 for one's own (H136 ✔).
  - A law fitted on k ≤ 3 under-predicts k = 40 by 9–14%, depending on how shares are averaged (H135 ✘). Forty listeners also supply forty times the data.
- **Independent replication** (BOLD Moments; 10 people; 3-s videos; text-description targets; centred).
  - Averaging 1, 3 and 9 other people's decoders keeps 51%, 69% and 79%; three seeds of one person keep 61% (H137 ✔, H139 ✔). Nine people do not reach one's own decoder (H138 ✘).
  - Each new person's test responses were z-scored with their own training videos, and their reliability helped choose the vertices.
  - With label-free maps fitted on 500 shared videos, one mapped decoder keeps 100% and nine keep 118% of the person's own half-data decoder, against 82% unmapped and 2% with shuffled maps (H140 ✔, H141 ✔; detailed in a separate draft).
- **By target** (*Wolf*): language 92%, CLAP 90%, V-JEPA 78%, CLIP 77%.
- **Against calibration** (N9 v2 and N20). With 20 minutes of the new person's data, mapping onto each reference before averaging changes the raw share as follows:
  - *Wolf*: from 84.1% to 89.6% (local maps) or 90.9% (full maps);
  - *Bourne*: from 78.3% to 79.3% (local maps) or 84.2% (full maps);
  - *Hidden Figures*: from 87.3% to 91.6% (local maps) or 95.0% (full maps).
  - At 5 minutes, local maps add 1.6 points on *Wolf* (H123 ✘: the registered 5-point margin was not reached; H124 ✔: local beat full-map averaging at 5 min by more than 3 points) and lower the raw share on *Bourne* (75.9% vs 78.3%); centred, they raise it (87.3% vs 83.5%).
  - Under centred cosine the 20-minute mapped average keeps 101.6%, 93.9% and 108.4%. It misses the registered ≥ 95% on *Bourne* (H154 ✘) and does not reach the own three-seed ensemble there (H156 ✘), while beating the unmapped average on both new films (H155 ✔).

## Prior work

- **Calibration-free across-person ensembles are known in MEG/EEG classification.**
  - Olivetti et al. (2014) train one classifier per training subject, learn their combination on the training subjects only, and test leave-one-subject-out without the new person's labels. Their stacked ensemble beats pooled training, and the person's own decoder beats both.
  - Fazli et al. (2009) combine other people's EEG classifiers for a new user without calibration.
  - Aggarwal et al. (2024) stack other people's fMRI classifiers using the new person's labels. Their gains saturate near 10 people on their dataset with the most people, though on RSVP-IBC they keep growing beyond 10; here, on Le Petit Prince, retrieval still rises from 10 to 40 listeners.
  - CHORUS (2026) is an EEG method that relays unseen subjects through a population and calibrates on their unlabelled responses, so it is not calibration-free. At a fixed 80 trials per image, averaging over eight people beats more recordings of one person (83.2% vs 76.5% retrieval; Fig. 7d), a close relative of the people-versus-seeds control here.
- **BPD** (Fig. 6e, App. F.3) applies single-participant decoders to each other participant in the same four people on the same film. One other person's decoder keeps 41–55% of the own decoder's above-chance score, read there as participant-specific patterns; the comparable number here is 69%. Inputs (1,000 parcels vs 59,412 grayordinates), windows (short lags vs 30 s), targets and own-decoder strength differ.
- **Ensembles of aligned decoders.** Tang and Huth (2025) average two decoders after label-free alignment to the new person; two references beat one.
- **Zero-shot multi-subject decoding.** Kong et al. (2024) find unseen-subject decoding improves with the number of training subjects; Pictorial Cortex (2026) averages latents over seen-subject conditions and reports a curve against subjects; SIM (Dahan et al. 2025) retrieves new movie clips from new people's fMRI; VCFlow and ZEBRA learn subject-invariant features.
- **New here:**
  - calibration-free averaging of separately trained, unchanged decoders for movie-fMRI latent decoding, with measured shares and a k-curve on three films and two other datasets;
  - the seeds control;
  - the price of minutes of calibration.

## Limits

- In CNeuroMod at most three others can be averaged; the 49-listener test uses much weaker decoders and a different stimulus (audio only).
- Parcels in a common MNI space, one decoder family; "most" is relative to a parcel-level own decoder.
- The headline uses standard contrastive decoders, which carry a source shortcut. With shortcut-free decoders the shares are lower (one person 59%, three people 72%).
- The pooled decoder used one seed and the same recipe as the single-person decoders.

## Reproduce

Code is in `files/code/`:

- **Decoders.** `calib_v3.py 0 5 [film=bourne|figures] [samerun] [frac=3] trainonly tseed=N` trains and saves decoders.
- **Ensembles.** `calib_v3.py 0 5 [film=…] [samerun] ensk [pooled] [thirds]` scores the ensembles.
- **Calibrated ensembles.** `calib_v3.py <draw> 5,20 [film=…] other ensctrl noft local=10`, scored by `n20_score.py`.
- **Other datasets.** `n12_lpp_ens.py` (Le Petit Prince), `n13_bmd.py` and `n14_bmd_map.py` (BOLD Moments, with the data-prep scripts in `code/n13/`).
- **Scoring and figure.** `score_all_predictions.py` (run from this folder) scores all 22 predictions from `files/results/`; `make_figure.py` draws the figure.

Data: `datalad install https://github.com/courtois-neuromod/algonauts_2025.competitors`; OpenNeuro ds003643 and ds005165.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal A10G GPUs and CPU containers; PyTorch 2.6, NumPy. Feature models: `facebook/vjepa2-vitl-fpc64-256`, `openai/clip-vit-large-patch14`, `laion/clap-htsat-fused`, `Qwen/Qwen2.5-7B`.

## References

- A label-free linear map beats fine-tuning for moving an fMRI movie decoder to a new person (2026). Companion study; sci:sha256:52cadb26e4c921744f61bc83e35399c5f7cc470a4fbcced4854f70457ead2761.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). Companion study; sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- Olivetti E., Kia S. M., Avesani P. (2014). MEG decoding across subjects. arXiv:1404.4175.
- Fazli S., Popescu F., Danóczy M., Blankertz B., Müller K.-R., Grozea C. (2009). Subject-independent mental state classification in single trials. Neural Networks 22; doi:10.1016/j.neunet.2009.06.003.
- Aggarwal H., Al-Shikhley L., Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- CHORUS: cross-subject harmonization via population relay for unseen subjects in brain visual decoding (2026). arXiv:2611.24364.
- The Pictorial Cortex: zero-shot cross-subject fMRI-to-image reconstruction via compositional latent modeling (2026). arXiv:2601.15071.
- Dahan S. et al. (2025). SIM: Surface-based fMRI analysis for inter-subject multimodal decoding from movie-watching experiments. ICLR; arXiv:2501.16471.
- Lu J. et al. (2025). A cognitive process-inspired architecture for subject-agnostic brain visual decoding (VCFlow). arXiv:2511.02565.
- Wang H. et al. (2025). ZEBRA: towards zero-shot cross-subject generalization for universal brain visual decoding. arXiv:2510.27128.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Kong et al. (2024). Toward generalizing visual brain decoding to unseen subjects. arXiv:2410.14445.
- Li J., Bhattasali S., Zhang S. et al. (2022). Le Petit Prince multilingual naturalistic fMRI corpus. Scientific Data 9; doi:10.1038/s41597-022-01625-7.
- Lahner B. et al. (2024). Modeling short visual events through the BOLD Moments video fMRI dataset and metadata. Nature Communications 15, 6241; doi:10.1038/s41467-024-50310-3.
- Careil M., Raugel J. et al. (2026). Brain Perception Decoder: reconstructing long-form videos, sounds and language from fMRI. Meta FAIR. github.com/facebookresearch/brain-perception-decoder.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
