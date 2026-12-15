# Only part of a deeper-scanned fMRI decoder's gain reaches another brain

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** When a donor's decoder trains on more of the donor's own scans, only part of the improvement reaches another person through a label-free map. We tested this in two datasets with pre-registered tests run on local CPU.
- **CNeuroMod (4 people, 3 held-out films, 3 training seeds per decoder; language; 180-minute maps; 11 → 48 h of *Friends*).**
  - Donors receive 48% of a contrastive MLP owner's gain (0.173 of 0.357 d′; 41–54% by person) and 63% of a linear contrastive owner's (0.179 of 0.287).
  - A planted, fully shared control receives 75–76%, so the maps lose about a quarter even of a shared gain.
  - The MLP's extra gain over the linear decoder (+0.071 d′, 95% interval +0.030 to +0.111) reaches donors not at all (−0.006, −0.025 to +0.012). A calibrated control agrees that a shared extra gain of this size would have crossed (control minus donors +0.063, +0.015 to +0.110).
- **LeBel stories (3 deep donors, 5 new listeners; voxel inputs; 3 → 11 h).**
  - MLP donors gain 0.54 d′ on their own data. New listeners receive 0.11, about a fifth (21%; 13–29% over listeners; 5%, 33% and 27% by donor). The other deep listeners (UTS01–03 as each other's recipients; "clean listeners" below) receive 38%.
  - Ridge donors pass on 41%, roughly the constant loss through the map at both depths. Linear contrastive donors pass on nothing measurable here (one seed).
  - With inputs averaged into spatial clusters, the share of the gain that crosses rises to about two thirds. For MLPs this is mainly because 3 h donors get weaker; linear donors genuinely improve. The fraction depends on the input features.
- **The user's own data (LeBel).** In LeBel, about 3 hours of a listener's own data roughly matches an 11 h donor. The own decoder is ahead in 4 of 5 listeners on all six test stories, but in 2 of 5 without the one repeated story; the difference is +0.036 d′ (−0.092 to +0.164). With only the 61 map minutes, the own decoder loses to the 11 h donors in 5 of 5.

![Figure 1](files/figures/figure1.png)

**Figure 1.** (a) CNeuroMod, language. Extra 11 → 48 h gain of a contrastive MLP over a linear contrastive decoder (d′), as the mean of three training seeds per decoder: for the owner's own decoder; for three mapped donors through 20- and 180-minute local maps; and for a planted-shared control through the 180-minute maps. Bars are means over 4 people, dots are people, and error bars are 95% t intervals. (b) LeBel, language, voxel inputs. Gain from 3 h to 11 h of donor training (d′): the donors' own gain (UTS01–03), the gain reaching the other deep listeners (leave-one-out), and the gain reaching five new listeners (UTS04–08) through 61-minute maps.

## Setting

### CNeuroMod (N46, N48 and amendments)

- **Data.** Algonauts 2025 release (CC0); held-out films *Bourne*, *Hidden Figures* and *Life*. Splits as in our earlier studies (calibration pool held out).
- **Decoders.** Contrastive MLPs (LP18's saved decoders, seeds 0–2) against linear contrastive decoders in the same pipeline (seeds 0–2), at 11.11 and 47.71 h of *Friends*. Four targets trained jointly; language is the outcome.
- **Maps.** Fixed local K = 10 maps fitted on 20 and 180 calibration minutes (draw 0).
- **Gains.** Total gain is [48 h − 11 h] for the owner's decoder or for mapped donors (mean of three donors per person-film). Extra MLP gain is the MLP's total gain minus the linear decoder's.
- **Planted-shared control.** For each donor, a synthetic recipient is built from that donor's own responses (each parcel a random convex mix of its 10 nearest parcels) plus Gaussian noise. Maps are fitted from the synthetic recipient back to the donor.
  - The noise level is chosen on *Friends* validation chunks so that the control's decoding matches real donors at 11 h.
  - With the first grid (σ ≥ 0.5) the control was uncalibrated, and its result was not interpreted.
  - A registered re-scoring with σ ∈ {0, 0.1, 0.25, 0.5}, run after the real scores had been read, chose 0.25 (linear −0.008 d′, MLP +0.028; within the registered 0.03). Only the control changed, so we write that "a calibrated control agrees", not that the result was confirmed independently.
- **Score.** Corrected centring; d′ = √2·Φ⁻¹(retrieval score).

### LeBel (N50, N51, N47)

- **Data.** OpenNeuro ds003020 `derivatives/preprocessed_data` (CC0), streamed one story at a time.
  - Donors UTS01–03: 10,000 voxels each, as in our earlier studies; their files are exact column subsets of the public data.
  - Recipients UTS04–08: 10,000 voxels chosen without labels (R² onto the donors' 50 shared principal components over the map stories); a donor-free, encoding-based selection is a check.
- **Leak-free split.**
  - Of the 26 stories heard by all eight listeners, 10 are outside the donors' training sets.
  - 5 of these are map stories (61 min).
  - 5 plus *wheretheressmoke* are test stories (62 min). *wheretheressmoke* is the only repeated story.
  - The 15 shared stories inside the donors' 11 h set train the recipients' own decoders (3.1 h).
- **Decoders.** Contrastive MLP (primary), linear contrastive and ridge, at 3.06 and 11.16 h (seed 0). Language target: Qwen2.5-7B layer-14 PCs.
- **Maps.** Full ridge maps (dual form; penalty by 5-fold CV over 1e2–1e7).
- **N51** repeats the N47 design (UTS01–03 as each other's donors; test *wheretheressmoke*) with the 10,000 voxels averaged into 1,000 or 200 k-means spatial clusters (coordinates from the public pycortex masks), or into 1,000 random equal-size groups.

### Pre-registration (all in `files/prereg/`, with hashes)

| Registration | Time (UTC) | What it registered |
|---|---|---|
| N45 | 22:08:03Z (Dec 14) | the linear contrastive arm |
| N46 | 01:37:39Z; amendment 02:50:14Z | H236–H238; H240–H241 |
| N47 | 02:48:51Z | H239 |
| N48 | 03:01:32Z; amendments 04:05:12Z, 05:22:28Z, 08:02:03Z | H242–H245; σ re-scoring after reading |
| N48b | 08:01:01Z | H249 |
| N50 | 05:24:18Z; amendments 07:08:33Z (leak fix), 08:01:01Z | H246′–H248 |
| N51 | 09:14:45Z | H250 |

Every amendment was registered before the output it governs, except N48's third.

## Results

### CNeuroMod: half of the MLP's depth gain reaches donors, none of its extra gain

| Language, 11 → 48 h, three seeds, 180-min maps | owner gain | donors' gain | planted shared control |
|---|---|---|---|
| contrastive MLP | 0.357 | 0.173 (48%; 41–54% by person) | 0.271 (76%) |
| linear contrastive | 0.287 | 0.179 (63%) | 0.215 (75%) |
| extra MLP gain (MLP − linear) | +0.071 (+0.030 to +0.111) | −0.006 (−0.025 to +0.012); 20 min: −0.011 | control minus donors +0.063 (+0.015 to +0.110) |

- About half of what the MLP's donors miss (0.086 of 0.184 d′), and two thirds of what the linear decoder's donors miss (0.072 of 0.108), would be missed even if everything were shared.
- **Verdicts:**
  - H244 ✔: owner extra gain above zero.
  - H236 ✔ (below +0.03) and H242 ✔ (interval below +0.034): donors' extra gain.
  - H237 ✘: the donors' extra gain does not reach +0.05.
  - H238 ✔ on its mean only (planted control 61% of the owner extra gain at σ = 0.5, before calibration).
  - H240 ✘ and H241 ✔ / H243 ✔: change from 20 to 180 minutes +0.005 (−0.007 to +0.016). Uninformative, because the planted gain also barely changes with map length.
  - H245 ✔: a calibrated control agrees.
- **By target.** On *Bourne*, CLAP's extra gain crossed to donors, but on *Hidden Figures* and *Life* the owners' CLAP extra gain was near zero (+0.011), so no target contrast is claimed (N48b, H249 ✔ but uninformative).

### LeBel: deeper donors help new listeners a little

| 3 → 11 h of donor data (voxels) | donors' own gain | gain reaching new listeners (5) | share (95% over listeners) | level share 3 h / 11 h | gain reaching clean listeners (3) |
|---|---|---|---|---|---|
| contrastive MLP | +0.543 | +0.114 (5/5) | 0.21 (0.13 to 0.29) | 0.50 / 0.40 | +0.205 (0.38) |
| linear contrastive | +0.471 | −0.036 (0/5) | −0.08 | 0.56 / 0.36 | −0.004 |
| ridge | +0.500 | +0.205 (5/5) | 0.41 (0.32 to 0.50) | 0.47 / 0.45 | +0.336 (0.67) |

- **Donors.** By donor, the MLP lift is +0.031 (UTS01), +0.156 (UTS02) and +0.154 (UTS03). Leaving one donor out gives shares of 0.29, 0.16 and 0.18. The interval above covers listeners only, not donors or seeds.
- **H246′ ✔** for these donors: lift in ≥ 4/5, with the share's interval below 1/3.
- **The share depends on the recipient.** It is 0.21 for new listeners and 0.38 for clean ones. H246′ cannot separate person-specific learning from noisier recipients, and LeBel has no shared-gain control.
- **Ridge loses a constant amount.** Its gain share (0.41) is close to its level share at both depths (0.47 and 0.45), so a constant loss through the map explains it. Only the MLP and linear contrastive decoders lose more with depth. Ridge donors still decode new listeners less well in absolute terms (11 h: d′ 0.413 against 0.656 for MLP donors).
- **Linear contrastive.** Nothing measurable crosses here (one seed). In N51's voxel arm it passed 13% of its gain, so this needs seeds; that check is registered and running as N52.

**Own data versus donors** (MLP; H247, H248).

| Comparison | all six stories | five unrepeated stories | *wheretheressmoke* |
|---|---|---|---|
| own 3.1 h minus mean 11 h donor | +0.036 (−0.092 to +0.164); ahead 4/5 | −0.022 (−0.145 to +0.101); ahead 2/5 | +0.363; ahead 5/5 |
| own 3.1 h against the best single 11 h donor | ahead 2/5 | ahead 0/5 | ahead 5/5 |
| own 61 min against mean 11 h donors | loses 5/5 (0.504 v 0.656) | loses 4/5 | loses 4/5 |

- **H247 ✘** (registered 5/5): roughly a tie.
- **H248 ✔**: the 61-minute own decoder loses in 5/5.
- **Increments.** Going from 61 minutes to 3.1 h of own data versus going from 3 h to 11 h of donor data: +0.074 (−0.011 to +0.160), unresolved.
- **Robustness.** The donor-free voxel selection gives the same pattern (own 3.1 h ahead 4/5 overall, 3/5 on the five stories).
- **N47 (H239 ✘).** Among the deep listeners, the MLP had no consistent extra gain over the linear decoder from 3 to 11 h, so the CNeuroMod extra-gain contrast could not be tested in LeBel.

### Input features (N51; UTS01–03, one test story)

| MLP, 3 → 11 h | own gain | donor gain | gain share | level share 3 h / 11 h | 11 h donor d′ |
|---|---|---|---|---|---|
| voxels | 0.621 | 0.136 | 0.22 | 0.58 / 0.46 | 0.982 |
| 1,000 spatial clusters | 0.447 | 0.303 | 0.68 | 0.40 / 0.47 | 0.899 |
| 200 spatial clusters | 0.388 | 0.284 | 0.73 | 0.49 / 0.55 | 0.945 |
| 1,000 random groups | 0.487 | 0.262 | 0.54 | 0.36 / 0.40 | 0.753 |

- **H250 ✘** (registered on the 11 h level share ≥ 0.70): the level share stays 0.47.
- **The gain share rises** from 0.22 to 0.68 with 1,000 clusters (post hoc), in 6/6 ordered pairs. This is mostly because 3 h donors get weaker (0.845 → 0.596), while the 11 h donor does not improve (0.982 → 0.899). So for MLPs clusters do not make better donors, but the fraction that crosses depends on the input features.
- **Linear decoders:** the gain share goes 0.13 → 0.45 with 1,000 clusters; random groups give 0.48. With 1,000 clusters, linear donors do improve (11 h donor d′ 1.036 → 1.256, 6/6), and their level share rises from 0.49 to 0.62; random groups give 0.63.

## What this means

- **Only part of the gain crosses.** In CNeuroMod donors receive about half of the MLP owner's gain and none of the extra gain the MLP makes over a linear decoder. A shared signal would lose about a quarter through the same maps, so the rest is not explained by map loss alone. In LeBel with voxel inputs, new listeners receive about a fifth and clean listeners about two fifths.
- **In LeBel, a few hours of one's own data roughly equal a much deeper donor.** At about 3 hours, own data and an 11 h donor are about level. At about 1 hour, the donor is clearly better. In CNeuroMod, donors are worth more own hours: 48 h MLP donors through 20-minute maps reach 0.731 d′, against 0.637 for a person's own 11 h decoder (ahead in 4 of 4 people).
- **The fraction depends on decoder, data and features.** Linear contrastive decoders pass on more than MLPs in CNeuroMod (63% against 48%), but nothing measurable in LeBel voxels. Ridge loses a constant amount. Averaging the inputs raises the LeBel fraction.
- **What this does not show.** We say donors show no extra gain; we do not say the gain cannot cross. A different input scaling or map type might carry more (Limits).

## Prior work

- **Our earlier results.**
  - LP18 already showed in CNeuroMod that donors improve with depth less than owners do (unmapped language: donors 0.29 → 0.60, owners 0.37 → 0.99).
  - LP22 reported, with one seed, that the MLP's extra gain stays with its owner.
  - Ridge loses less share than the MLPs (LP21); longer maps do not remove the fall (LP19); mapping matters more than donor choice (LP20).
- **Own data against borrowed decoders.**
  - Thual et al. (2023) transfer decoders trained on deeply sampled reference people to left-out people through functional alignment. This beats a person's own decoder below about 100 minutes of the person's data.
  - Tang & Huth (2026) vary the amount of data per reference participant and show that deeper reference data help the new participant's transferred encoding models; their transferred models stayed ahead of own models above 3 h of own data. That shows the direction for linear encoding models. Added here are the share of the owner's gain that crosses, the calibrated control and a decoding test.
  - Tang & Huth (2025) transfer semantic decoders from reference participants with about 10 h each. Borrowed decoders beat own ones below about 2 h of the user's stories, and reach around half of the 10 h within-participant ceiling.
  - MindEye2 (Scotti et al. 2024) finds that the number of pretraining people matters little for a new user with 1 h of data.
- **Data per person.** Jalouzot et al. (2025) and Banville et al. (2025) find that decoding scales mainly with data per person, and that pooling people does not help on LeBel.
- **Individual-specific responses.** The individualized neural tuning model (Feilong et al. 2023) separates information shared across brains from person-specific fine-grained tuning.
- **Parcels.** Spatially structured parcels can generalise across people in classic decoding (Michel et al. 2011). Here, for MLPs, spatial clusters did not raise the 11 h level share, but they raised the fraction of the depth gain that crosses. For linear decoders they raised both.
- **New here.**
  - A calibrated shared control that separates map loss from what donors miss.
  - Three seeds per decoder for the CNeuroMod extra-gain result.
  - A second dataset with five unseen listeners and leak-free maps.
  - The comparison of a user's own data with a deeper donor at matched story sets.
  - The dependence of the crossing fraction on decoder and input features.

## Limits

- **Input-scale rival.** Ridge maps shrink their outputs. A nonlinear decoder may respond to input scale where a linear one does not, and an input-gain sweep was not run.
- **Synthetic control.** The planted-shared control is local mixing plus noise, unlike real differences between people. LeBel has no such control.
- **Few people and seeds.** Four CNeuroMod people; three LeBel donors with one seed (seed replication is running as N52). Shares vary by donor.
- **Recipient quality.** It differs between listeners. A noise-matched denominator was not built.
- **Batch shortcut.** Standard contrastive batches can teach these decoders a person-specific shortcut (LP1).
- **Untuned linear decoder.** The linear decoder uses the MLP's hyperparameters. A registered check with weight decay 1e-4 (N45 amendment 2, H234/H235) left it almost unchanged: H234 ✔ (the MLP owner still ahead, 10/12), H235 ✘ narrowly (donor extra gain −0.031 against a ±0.03 bar). That check changed shrinkage little, so the hyperparameters remain untuned.
- **Language only.** Language is the outcome throughout.

## Reproduce

From this folder (`pip install numpy scipy matplotlib`):

```
python files/code/n48_analyse.py files/results/n48_sigma
python files/code/n48_analyse.py files/results/n48
python files/code/n46_analyse.py files/results/n46
python files/code/n48b_analyse.py files/results/n48
python files/code/n47_analyse.py files/results/n47/n47_lebel_trunks.json
python files/code/n50_analyse.py files/results/n50/n50_run.json
python files/code/n51_analyse.py files/results/n51
python files/code/review_stats.py files/results
python files/code/make_figure.py files/results files/figures/figure1.png
```

- Printed outputs are stored beside the results (`*_analyse_output.txt`, `review_stats_output.txt`).
- Running the decoders and maps from data needs the Algonauts parcel arrays (CNeuroMod) and the public ds003020 derivatives (LeBel), which are not shipped. `n50_prep.py` streams the LeBel files and `n51_voxmap.py` recovers voxel coordinates.
- Decoders are loaded with a restricted unpickler (`safe_decoder_load.py`).

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`), on local CPU. PyTorch, NumPy, SciPy, scikit-learn, nibabel, h5py, Matplotlib.

## References

- A stranger's fMRI decoder stands in less well as decoders train longer (2026). sci:sha256:0687c8612be7a58ad6620135001156956f099707e5c888d73be806fc4744bc4e.
- Longer maps do not stop deeper strangers' fMRI decoders from falling behind (2026). sci:sha256:f93f464602558d375fa23fc2c372ff79e64f29e442693cc6175d7f7c9992c81f.
- Whose fMRI decoder you borrow matters less than mapping it (2026). sci:sha256:3a8e676a03d8020dee2b745fdcae0a1db6163d15a56c2f08bfafdcefd1fe368f.
- Borrowed ridge fMRI decoders lose less of their share with depth than contrastive MLPs (2026). sci:sha256:79e0f1153948636134109dfa33d14cd4d996e75d0d4f6632c8c601e465f12bc5.
- The contrastive loss does not explain why MLP fMRI donors lose share faster with depth (2026). sci:sha256:74ac2d08f1a175f4e8d798ba87882056abd0d9c0672967698e8c9cd91c496689.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Scotti P. S. et al. (2024). MindEye2: shared-subject models enable fMRI-to-image with 1 hour of data. arXiv:2403.11207.
- Tang J., Huth A. G. (2026). Rapid cortical mapping with cross-participant encoding models. Imaging Neuroscience 4; doi:10.1162/IMAG.a.1349.
- Tang J., Huth A. G. (2025). Semantic language decoding across participants and stimulus modalities. Current Biology; doi:10.1016/j.cub.2025.01.024.
- Jalouzot L., Thual A., Lakretz Y., Pallier C. et al. (2025). Optimizing fMRI data acquisition for decoding natural speech with limited participants. arXiv:2505.21304.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Feilong M. et al. (2023). The individualized neural tuning model: precise and generalizable cartography of functional architecture in individual brains. Imaging Neuroscience 1; doi:10.1162/imag_a_00032.
- Michel V., Gramfort A., Varoquaux G., Eger E., Keribin C., Thirion B. (2011). A supervised clustering approach for fMRI-based inference of brain states. arXiv:1104.5304.
- LeBel A. et al. (2023). A natural language fMRI dataset for voxelwise encoding models. Scientific Data 10, 555; doi:10.1038/s41597-023-02437-z; OpenNeuro ds003020.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 Challenge. arXiv:2501.00504.
