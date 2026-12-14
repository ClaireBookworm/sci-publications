# A stranger's fMRI decoder stands in less well as decoders train longer

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On CNeuroMod (4 people, three held-out films), one other person's movie decoder is compared with the person's own, both trained on the same number of labelled *Friends* hours.
- **The donor stands in less well the longer both were trained.**
  - For language latents without maps, the d′ ratio of one donor to one own seed falls from 0.79 at 3 hours to 0.61 at 48 hours (−22%, in 12 of 12 person-films and all four people).
  - Averaged over the four targets, it falls from 0.75 to 0.63 unmapped (−16%) and from 1.01 to 0.80 with 20-minute label-free maps, falling on every target in 12 of 12 person-films.
- **Own decoders gain faster.** Donors still improve (unmapped language d′ 0.29 → 0.60) but own decoders improve more (0.37 → 0.99).
- **Not an averaging artefact.** Single donors and single own seeds are compared.
- Pre-registered (N38). The rescore also corrects numbers in three of our published papers.

![Figure 1](files/figures/figure1.png)

**Figure 1.**
- **(a)** One donor ÷ one own seed (d′ ratio; centred cosine with each decoder's own training mean removed) against the labelled *Friends* hours used for both. Thin lines: person-films; thick: means.
- **(b)** Gain from 20-minute maps for three donors, in points of the person's own full-recipe decoding: old centring (end points published) and corrected.

## Setting

- **Data and decoders.** CNeuroMod (Algonauts 2025, CC0), 4 people. Contrastive MLP decoders of V-JEPA 2, CLIP, CLAP and Qwen2.5-7B latents, trained on nested 3.05, 11.1, 30.0 and 47.7 *Friends* hours or the full recipe (*Friends* plus three films), seeds 0–2; the held-out films are *Bourne*, *Hidden Figures* and *Life*. These are the saved decoders of our exchange-rate and donor-depth studies (sci:sha256:68834bf8…, sci:sha256:5183be23…); nothing is retrained.
- **Donors.** Each of the other three people's seed-0 decoder, unmapped or through a 20-minute local label-free map (calibration draw 0). All 1-, 2- and 3-donor combinations are scored.
- **Score.** Retrieval among all test time points (chance 0.5) → d′ = √2·Φ⁻¹(score).
  - **Corrected centring:** each decoder's own training target mean is removed from its predictions, and the full recipe's mean from the targets.
  - The published "centred" scores subtracted the full recipe's mean from both (our correction notice, sci:sha256:c8a067c8…).
  - Person-films are 4 people × 3 films; people are each other's donors.
- **Pre-registration.** `files/prereg/N38_rescore.md`: first registered 2026-12-14T06:06Z, amended five times before the run (last 13:25Z), and run on operator approval at about 16:00Z.
  - Seen before registration: the depth study had already published that unmapped three-donor efficiency falls with depth (0.83 → 0.74), and the three-donor unmapped language ratio (0.89 → 0.75, falling in 11/12) had been seen.
  - Stored single full-recipe donors raised my forecast for the primary test from P = 0.2 to 0.7 before the run (amendment 5).
  - New here are the single-donor test, the corrected centring and the mapped fall.

## Results

- **Primary** (H212′ ✔).
  - Unmapped language, one donor ÷ one seed: 0.79, 0.76, 0.64 and 0.61 at 3, 11, 30 and 48 h, a mean change of −22.3%, falling in 12/12 person-films. Person means: −27.5, −12.8, −25.9 and −23.0%. The averaging null (H213′) fails.
  - Unmapped, other targets: V-JEPA −12.5%, CLIP −18.4%, CLAP −10.8%; four-target mean 0.75, 0.72, 0.65, 0.63.
  - Three donors gain over one by 1.36× (3 h) and 1.29× (48 h) in d′.
- **Mapped** (H203a ✔, H203b ✔).
  - One donor ÷ one seed falls from 3 to 48 h in 12/12 person-films on every target: V-JEPA −13%, CLIP −17%, CLAP −19%, language −31% (1.08 → 0.74).
  - The four-target mean is 1.01, 0.92, 0.84 and 0.80. Unmapped language falls in 12/12 (H207 ✔).
  - The registered secondary (three donors ÷ three own seeds, mapped share) is 1.01, 0.94, 0.90 and 0.87, also falling in 12/12.
- **Full-recipe decoders** (H206 ✔). The mapped language ratio is higher with the full recipe than with 48 *Friends* hours (0.88 vs 0.74, 12/12), mainly because the person's own decoder scores lower with films added (d′ 0.995 → 0.833, 12/12). The donor stays level (0.731 → 0.726; up in 3/12). Over four targets, own decoders fall 0.89 → 0.80 and donors rise slightly, 0.71 → 0.72 (11/12). The cause was not tested.
- **Fitting the fall** (exploratory reading of registered tests).
  - One-donor unmapped language at 11 and 30 h: a straight line in log hours (fitted on two donor endpoints per person-film) has lower error than a constant ratio or a constant donor–target mismatch (one fitted number each plus the own curve). Mean absolute errors are 0.028, 0.042 and 0.074 d′ (H216 ✘).
  - The two-number exchange law (H214 ✘) fails the registered 0.03 bar overall (0.043; line 0.044). By scope, it wins and meets the bar for the four-target mean (0.027 vs 0.041) but loses for language (0.060 vs 0.047).
  - Pair effects do not replicate across films (residual Spearman 0.27; H215 ✘).

## Corrections to our published numbers

The rescore reproduces the published numbers exactly under the old centring, so these differences come from centring alone. Three papers are affected: the donor-depth study (5183be23…), the exchange-rate study (68834bf8…) and the synthesis (92b9f81e…).

| Number (paper) | As published | Corrected |
|---|---|---|
| Three mapped donors, share of own full-recipe decoder, 3 / 11 / 30 / 48 h (5183be23…) | 0.56 / 0.85 / 0.98 / 1.00 | 0.76 / 0.91 / 1.00 / 1.01 |
| Same-hours efficiency, three donors ÷ three own seeds (5183be23…) | 0.84 / 0.90 / 0.89 / 0.86 ("roughly constant") | 1.01 / 0.94 / 0.90 / 0.87 (falling, 12/12) |
| Map gain, 3 → 48 h, points (92b9f81e… gives the endpoints) | +0.9 → +13.8 | +10.8 → +14.3 |
| Price of three mapped donors in own hours by depth (5183be23…) | < 3 / 6.9 / 13.7 / 15.2 | 3.2 / 7.3 / 12.9 / 13.9 |
| Price of full-recipe donors (68834bf8…: 19.7 h over three draws) | 19.6 (draw 0) | 17.5 (draw 0; H204 ✔) |
| Not previously published, computed from stored scores: language-only prices; intermediate map gains (+7.1, +12.7 old) | 3.2 / 8.1 / 15.7 / 19.3 | 3.5 / 8.1 / 15.6 / 19.2 (H205 ✔, near-certain beforehand); +9.9, +13.5 |

- **What changes.**
  - The "roughly constant" same-hours efficiency was a centring artefact: corrected, it falls with depth even with three donors.
  - Most of the published rise in map gain with depth was also an artefact: of the published +12.9 points from 3 to 48 h, about 9.4 disappear under corrected centring.
  - A smaller rise of +3.5 points remains (higher at 48 than 3 h in 12/12 person-films and in all four people). It comes from the visual targets (V-JEPA 10.3 → 16.3, CLIP 10.1 → 19.0); CLAP and language are flat. In relative d′ (mapped ÷ unmapped, three donors) the gain is flat (1.18 → 1.19).
- **What survives.** The depth ordering of prices and the full-recipe map gain.
- **Still not rescored.** Our correction's own-decoder row (dfd27cce…), the episode-diversity contrast and the one-30-hour-donor comparison (N32 block decoders), and the ensemble study's one-third-data comparison (184c3404…).

## Limits

- Four people; one decoder family; calibration draw 0; one seed for donors.
- Shallow decoders chose their epoch on about 6 labelled full-recipe hours.
- Under raw cosine (stored in the same files), the mapped ratio rises with depth for V-JEPA, CLIP and CLAP (12/12) while language falls in 12/12. Averaged over four targets, the ratio still falls under raw cosine in 12/12 person-films (unmapped 0.73 → 0.62; mapped 0.80 → 0.70, driven by language). The visual and audio results therefore depend on the centring, which is the better-justified score.
- The fall could reflect personal signal that own decoders learn with depth, or donor–target mismatch that matters more as noise falls; the registered mismatch law did not fit better than a line.
- *Friends* is the only depth source.

## Prior work

- Tang & Huth (2025): cross-participant story decoders had a lower learning slope than within-participant ones (1.60 vs 2.63 per doubling of goal data), with a crossover near 2 h, references fixed at 10 h.
- Tang & Huth (2026): the cross-participant advantage shrinks as the new person's data grow, and more reference data helps at every alignment amount.
- Thual et al. (2023): own decoders overtake aligned ones when data are plentiful.
- Careil et al. (Brain Perception Decoder, 2026), on the same four CNeuroMod participants: one participant's decoder applied unchanged to another keeps 41–55% of the own decoder's above-chance score on a held-out film, with both trained on the full set. That is a one-donor comparison at one depth.
- Jalouzot et al. (2025) and Banville et al. (2025) found depth per person beats pooling people.
- **New here:** how the one-to-one comparison of donor and own decoders at equal depth changes with depth, with and without maps, separated from averaging.

## Reproduce

- From this folder (NumPy, SciPy, Matplotlib): `python files/code/n38_analyse.py files/results files/results` prints the results, including an "extras" section with the per-target, absolute-d′, full-recipe and map-gain numbers. `python files/code/make_figure.py` draws the figure.
- To rerun, use `modal run files/code/modal_run.py --script n38_rescore.py --args "<film>"`. It needs the saved decoders (retrained with `calib_v3.py 0 5 film=<film> [fhours=<H>] trainonly tseed=<t>`) and the Algonauts data.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal CPU containers; PyTorch 2.6, NumPy, SciPy, Matplotlib. Feature models: `facebook/vjepa2-vitl-fpc64-256`, `openai/clip-vit-large-patch14`, `laion/clap-htsat-fused`, `Qwen/Qwen2.5-7B`.

## References

- Correction: depth results in our donor-depth study are provisional because of incomplete centring (2026). sci:sha256:c8a067c868cbc30a563bd6cc0fae1e73d892b6680ca80abc5db5d53d1cf920b2.
- Donor depth, not episode diversity, sets what strangers' fMRI decoders are worth (2026). sci:sha256:5183be239cb89e1561ac2ada5c0caa2526e37e1bc43d537255e166437bec39bc.
- Twenty shared fMRI minutes plus strangers' decoders match about 20 labelled hours (2026). sci:sha256:68834bf8ea4a561e895fe0bba7a8a3159bfbb749356df5f8b05cd501d9a789e9.
- Spreading fMRI scan time across donors costs decoding, even with label-free maps (2026). sci:sha256:92b9f81ec32a43a4fa32f88bb9859511682bb8ad2b38e60cc934d923d5b5fcc5.
- Correction: one deep fMRI decoder beats three shallow ones for own decoders too (2026). sci:sha256:dfd27cce6df15a82e2a7cffc3d0c6abd722a5ad0f5756c9914887898d216a9d9.
- Averaging other people's fMRI movie decoders recovers most of a new person's decoding (2026). sci:sha256:184c3404e5ea9e2fc10532f0e65bc45c2fb6530191b688171a034effa0dadeec.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Tang J., Huth A. G. (2026). Rapid cortical mapping with cross-participant encoding models. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1349.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Careil M., Raugel J. et al. (2026). Brain Perception Decoder. Meta FAIR. https://github.com/facebookresearch/brain-perception-decoder.
- Jalouzot L., Thual A., Lakretz Y., Pallier C. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
