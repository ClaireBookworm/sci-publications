# Donor depth, not episode diversity, sets what strangers' fMRI decoders are worth

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** On CNeuroMod (4 people, 3 held-out films), three other people's ("donors'") decoders are averaged after 20 shared, unlabelled minutes of mapping, and priced in a new person's own labelled hours.
- **Depth.** The price rises with each donor's training data: under 3, 6.9, 13.7 and 15.2 own hours for donors trained on 3, 11, 30 and 48 labelled *Friends* hours (N31).
- **Diversity.** At a fixed 11 h per donor, donors who watched different episodes (diversity across donors) add only 2.2 share points over donors who watched the same ones. One mapped 30-hour donor, averaged over which donor, beats three diverse 11-hour donors in 12 of 12 person-films (N32; 28 of 36 single-donor choices).

Both pre-registered; 5 of 7 predictions passed.

![Figure 1](files/figures/figure1.png)

**Figure 1.**
- **(a)** Price of three donors' averaged decoders: the own labelled *Friends* hours whose three-seed ensemble decodes as well (centred cosine; log-hours interpolation). Orange: after 20 shared minutes of local maps. Grey: no calibration. Lines: medians of 12 person-films; dots: person-films.
- **(b)** Centred share of the person's own decoder for three 11 h donors who watched the same or different *Friends* episodes, one 30 h donor and three 30 h donors. Bars: means; dots: person-films.

## Setting

- **Data.** CNeuroMod, Algonauts 2025 release (CC0): 4 people, Schaefer-1000 parcels. Test films are *Bourne Supremacy*, *Hidden Figures* and *Life*, each held out from all training.
- **Decoders.** Contrastive MLPs from 5 lags of parcel activity to V-JEPA 2, CLIP, CLAP and Qwen2.5-7B latents, trained for 12 epochs on nested subsets of 3.05, 11.1, 30.0 and 47.7 *Friends* hours (seeds 0–2), as in our exchange-rate study (sci:sha256:68834bf8…). That study also supplies the own three-seed curves used as the price scale. Every decoder used the full recipe's validation chunks to pick its epoch (about 6 labelled hours) and its target mean for centring.
- **Donors.** For each new person, the other three people's seed-0 decoders. The new person's responses to 20 minutes of *Friends* that everyone watched are mapped onto each donor with local ridge maps (each parcel from its 10 nearest; sci:sha256:52cadb26…), with calibration draw 0. The predictions are averaged.
- **Price.** The own hours at which the person's own three-seed ensemble matches the donors' average (retained share of the own full-recipe single decoder; centred cosine; mean of 4 targets), interpolated in log hours.
- **Pre-registration.** `files/prereg/N31_strangers.md` (sha256 401e469d…, 2026-12-13T16:08Z) and `N32_diverse.md` (a8ea9a60…, 19:51Z). Own curves were known before both; donor scores at the full recipe were known before N31. Before N32, the block-A donor scores, the three 30 h donors and the own three-seed block-A ensemble were known from N31. Results marked *exploratory* were not registered.

## Results

**Depth** (N31; median price in own hours over 12 person-films, leave-one-person-out range in brackets):

| Each donor's *Friends* hours | 3 | 11 | 30 | 48 |
|---|---|---|---|---|
| donors' mapped share of own (%) | 56.3 | 84.7 | 98.2 | 99.7 |
| price after 20 shared min | < 3 | 6.9 (6.3–7.3) | 13.7 (11.5–14.3) | 15.2 (12.4–16.1) |
| price with no calibration (exploratory) | < 3 | 5.2 | 7.4 | 7.2 |

- **Registered verdicts.**
  - The price rises with depth (H190 ✔); it rises in 12/12, 12/12 and 11/12 person-films at each step.
  - 11 h donors ≤ 8 h (H189 ✔; my prior 0.5, the check-in's 0.7).
  - 48 h donors ≥ 15 h (H191 ✔, narrowly: 15.16 h; 6/12 person-films reach 15 h).
  - The registered reading for this outcome was "if the price falls roughly with stranger depth, depth sets the price".
- **Depth and mapping both matter** (exploratory; centred cosine only). Going from 30 to 48 h in all three donors adds 1.5 own hours with maps and nothing without (7.4 → 7.2 h). At 30 and 48 h the 20 shared minutes add a median paired 6.3 and 7.2 h. Depth limits the price for shallow donors; from 30 h on, mapping adds more than further donor hours.
- **Rates** (exploratory). Divided by the hours of each of the three donors, the price is about 0.6 at 11 h, 0.5 at 30 h and 0.3 at 48 h. Per donor-hour used (three donors), it is 0.21, 0.15 and 0.11. The marginal rates are 0.36 (11 → 30 h) and 0.08 (30 → 48 h) own hours per extra hour in each donor.
- **A roughly constant efficiency** (exploratory). The mapped donors' share divided by the own ensemble's share at the same depth is 0.84, 0.90, 0.89 and 0.86 at 3, 11, 30 and 48 h. It is highest at 11 h and lower at 48 h than at 11 h in 12/12 person-films; single person-films range from 0.76 to 0.99. Without maps it falls (0.83, 0.82, 0.77, 0.74). Mapped donors deliver a roughly fixed fraction of what the same hours give one's own decoder; the own learning curve turns that fraction into hours.
- **The full recipe is not a depth point** (reported separately). Adding three feature films to the 48 *Friends* hours raises the donors' share (99.7 → 104.4%, 12/12) and lowers the own ensemble (115.7 → 105.1% of the own single decoder, 12/12). Its 19.6 h price (as in our earlier study, with the same decoders) therefore mixes film content with depth. The own full-recipe ensemble is itself worth only 22.5 *Friends* hours.
- **Raw cosine** (exploratory; no output-norm correction). Depth sets the same order (5.7, 14.8 and 21.1 h at 11, 30 and 48 h), but the no-calibration price does not saturate (5.8, 14.5, 19.4 h) and the 20 minutes add under 2 h. So under raw cosine, going from 30 to 48 h adds more than the minutes do (median paired 6.5 vs 0.3 h); the opposite holds centred (1.3 vs 6.3 h).

**Episode diversity** (N32; 11 h per donor on three disjoint *Friends* blocks A, B, C; the same nine donor decoders on both sides):
- **Small gain.** Donors on different episodes (rotations of ABC) keep 86.2% against 84.0% on the same episodes (AAA, BBB, CCC). That is +2.2 points, positive in 12/12 person-films (range +1.6 to +3.0); H193 ✔, H192 ✘ (registered ≥ 4).
  - The gain is 16% of what deepening each donor from 11 to 30 h adds (13.5 points), just above the registered "≤ 15%: each donor needs deep scanning" reading.
- **The blocks differ enough to test.** The new person's own A+B+C ensemble gains +5.8 points over their three-seed block-A ensemble, so diversity helps one's own decoders more than donors in 12/12 person-films (H194 ✔). One possible reason is that different brains already supply some of the diversity; episode-independent mapping error could also hide part of the gain.
- **Depth wins at matched donor-hours.** One mapped 30 h donor, averaged over the three possible donors (88.9%), beats three diverse 11 h donors (86.2%; 33 donor-hours) in 12/12 person-films (H195 ✘: registered the opposite). Taken one at a time (exploratory), the single 30 h donor wins in 28 of 36 choices; one donor won only 3 of 9. Three 30 h donors keep 98.2%.
- **In own hours** (exploratory): median prices are 6.7 h (same episodes), 7.3 h (different episodes) and 8.5 h (one 30 h donor); the median paired diversity gain is 0.66 h.
- **Statistical unit.** The 12 person-films come from 4 people, who are also each other's donors, so counts are not independent replications. Per-person mean diversity gains are all positive: +2.2, +2.0, +2.1 and +2.4 points.
- 57 of 170 episode parts had their sibling part in another block, which may shrink the contrast.

## Prior work

- **The depth direction is known for encoding models.** Tang & Huth (2025) suggested that cross-participant decoding "may increase with … the amount of data collected from each reference participant". Tang & Huth (2026) then showed, for aligned cross-participant encoding models, gains with 60–240 min of stories per reference participant (most between 60 and 120 min). Their main text also suggests giving each participant a different set of stories (their Supplementary Fig. S7, which I could not read).
- **Earlier results on the same data.** Our ensemble study (sci:sha256:184c3404…) varied donor data without calibration: one person's one-third-data decoder transferred as well as their full one (58.7 vs 59.1%, shortcut-free decoders). That fits the flat no-calibration price here. Our exchange-rate study priced full-recipe donors at about 20 h.
- **Deep donors elsewhere.** In MEG, adding one 80-hour person to training improves decoding for 32 people with about 40 minutes each (LibriBrain100, 2026). Per-person depth beats more people in image decoding (Banville et al. 2025).
- **Stimulus overlap.** Jalouzot et al. (2025, Fig. 5) found story overlap across training people had a negligible effect on a pooled decoder. Thual et al. (2023) conjectured that not all people need to watch the same movies.
- **Ensembles and data.** Ensembles of other people's encoding models match own models trained on far more data (Gu et al. 2022). Ensembles of other people's classifiers beat conventional decoders at equal per-person sample sizes (Aggarwal et al. 2024).
- **New here:**
  - decoding rather than encoding;
  - donor depth up to 48 h;
  - the price in own labelled hours, with a roughly constant efficiency;
  - a balanced test of episode diversity across donors at matched donor-hours, with an own-ensemble control.

## Limits

- Four people; one decoder family; calibration draw 0 only; seed-0 donors.
- All decoders trained 12 epochs, so shallow donors also had fewer updates (step matching was checked for own decoders in the exchange-rate study, where it lowered them, but not for donors).
- Validation chunks and the centring mean come from the full recipe, so "3-hour donors" used more than 3 labelled hours.
- *Friends* blocks are random samples of one show; deliberately different content was not tested. Depth here also means more different episodes per donor; a donor's hours and its own stimulus variety are not separated.
- The maps need a shared, time-locked stimulus. Own curves end at 48 h.
- A low price was also seen on BOLD Moments, where nine donors had about 1.7 h each (about 2.3 h against a single own decoder, under 1.7 h against an own ensemble; our BOLD Moments study, sci:sha256:cc35a01f…, exploratory there, a different design). The two datasets do not establish one curve.

## Reproduce

From this folder (tested with Python 3.12, NumPy 2.5, Matplotlib 3.11):
- `python files/code/n31_analyse.py files/results/n31 files/results/own_curves` prints the N31 table and verdicts.
- `python files/code/n32_analyse.py files/results/n32 files/results/n31` prints N32.
- `python files/code/lp8_numbers.py` prints the exploratory numbers.
- `python files/code/make_figure.py` draws the figure.
- Reruns use `modal run files/code/modal_run.py --script <n31_strangers.py 0 <film> | n32_diverse.py <film>>`. They need the saved decoders, which are not released; retrain with `calib_v3.py 0 5 film=<film> fhours=<H> [fhblock=<b>] trainonly tseed=<t>`.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal CPU and A10G containers; PyTorch 2.6, NumPy, Matplotlib. Feature models: `facebook/vjepa2-vitl-fpc64-256`, `openai/clip-vit-large-patch14`, `laion/clap-htsat-fused`, `Qwen/Qwen2.5-7B`.

## References

- Label-free maps let other people's fMRI decoders match one's own (2026). sci:sha256:cc35a01f4fdd3b3fccdb32024820e5d177dea97bff7ef8704c51b2ebd0183095.
- Twenty shared fMRI minutes plus strangers' decoders match about 20 labelled hours (2026). sci:sha256:68834bf8ea4a561e895fe0bba7a8a3159bfbb749356df5f8b05cd501d9a789e9.
- Averaging other people's fMRI movie decoders recovers most of a new person's decoding (2026). sci:sha256:184c3404e5ea9e2fc10532f0e65bc45c2fb6530191b688171a034effa0dadeec.
- A label-free linear map beats fine-tuning for moving an fMRI movie decoder to a new person (2026). sci:sha256:52cadb26e4c921744f61bc83e35399c5f7cc470a4fbcced4854f70457ead2761.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Tang J., Huth A. G. (2026). Rapid cortical mapping with cross-participant encoding models. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1349.
- Mantegna F., Jayalath D., Elvers G. et al. (2026). LibriBrain100: one hundred hours of broad and deep MEG data for neural speech decoding at scale. arXiv:2608.25204.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Jalouzot L., Thual A., Lakretz Y., Pallier C. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Gu Z., Jamison K., Sabuncu M., Kuceyeski A. (2022). Personalized visual encoding model construction with small data. Communications Biology 5; doi:10.1038/s42003-022-04347-z.
- Aggarwal H., Al-Shikhley L., Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
