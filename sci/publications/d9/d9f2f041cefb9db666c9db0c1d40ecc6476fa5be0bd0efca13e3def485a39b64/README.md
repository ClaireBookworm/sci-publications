# Cross-subject fMRI denoising is not specific to category-selective visual cortex

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background.** Cross-subject denoising maps a person's fMRI pattern to other people ("donors") and back with ridge maps fitted on shared items, then trains the decoder on the denoised patterns. With all labels it improves single-trial decoding of a CLIP text target in four datasets (LP37). The consolidated account (LP43) reads it as supplying a target with independent noise. It has not said where in visual cortex the gain arises.

The two possible answers mean different things:
- **Early visual cortex (V1–V3):** the denoising recovers low-level, retinotopic signal.
- **Category-selective cortex:** it recovers category structure shared across people. LP41's six-exemplar result left that reading open.

**Question (N105, N105a; registered).** Is the single-trial denoising gain larger in category-selective than in early visual cortex, absolutely or relative to the own decoder?

**Answer: not in relative terms.**

| | absolute gain (d′) | relative gain (denoised / own) |
|---|---|---|
| THINGS-fMRI (3 people) | about equal: early +0.162, category-selective +0.187 | no larger in category-selective cortex: 1.37 vs 1.51 (difference −0.14, −0.62 to +0.35) |
| GOD (5 people) | larger in category-selective, +0.152 vs +0.077 (difference +0.076, +0.006 to +0.145) | not different: 1.28 vs 1.29 (−0.008, −0.20 to +0.18) |

Where the absolute gain is larger, the own decoder is also stronger. Relative to the region's own signal, the gain is not detectably larger in category-selective cortex. This holds at the point estimates; the relative contrasts are not equivalence tests.

The two datasets differ in which metric stays constant. In THINGS-fMRI the absolute gain is flat across groups and the relative gain falls with the own decoder's d′; in GOD the relative gain is flat and the absolute gain rises.

## Result (single trials, k = 1)

Each group uses equal voxel counts drawn at random (THINGS-fMRI 2,000; GOD 800). The decoder is trained on all labelled items. Values are means over people, each a 5-seed mean. Intervals are t(n−1) (`files/data/n105_analyse_output.txt`, `n105a_analyse_output.txt`).

| Dataset (people) | ROI group | own decoder d′ | gain (denoised − own) | relative (denoised / own) |
|---|---|---|---|---|
| THINGS-fMRI (3) | early (V1–V3) | 0.33 | +0.162 (+0.12, +0.20) | 1.51 (1.27–1.75) |
| | intermediate (hV4, VO, LO, TO, V3a/b) | 0.75 | +0.138 (−0.13, +0.41) | 1.20 (0.80–1.61) |
| | category-selective (EBA, FFA, OFA, STS, PPA, RSC, TOS, LOC) | 0.51 | +0.187 (+0.06, +0.31) | 1.37 (1.06–1.69) |
| GOD (5) | early (V1–V3) | 0.30 | +0.077 (+0.02, +0.14) | 1.29 (1.01–1.56) |
| | category-selective (LOC, FFA, PPA) | 0.58 | +0.152 (+0.09, +0.21) | 1.28 (1.12–1.44) |

| Registered prediction | Result | Verdict |
|---|---|---|
| H389 (THINGS-fMRI): absolute gain larger in category-selective than early | +0.025 (−0.12, +0.17) | ✔ at the point estimate only |
| H390 (THINGS-fMRI): relative gain larger in category-selective than early | 1.37 vs 1.51 | ✘ |
| H391 (GOD): absolute gain larger in category-selective than early | +0.076 (+0.006, +0.145); 4 of 5 people | ✔ |
| H392 (GOD): relative gain larger in category-selective than early | 1.28 vs 1.29 (difference −0.008, −0.20 to +0.18) | ✘ |

![Figure 1](files/figures/figure1.png)

**Figure 1.** Single-trial denoising gain by ROI group: (a) absolute, (b) relative to the own decoder. THINGS-fMRI is blue (3 people); GOD is orange (5 people; no intermediate group). Open dots are people; filled dots and bars are means with t 95% intervals.

- **The gain appears in early visual cortex too.** V1–V3 alone gains +0.16 (THINGS-fMRI) and +0.08 (GOD) d′ at single trials, with intervals above zero.
- **Relative to each region's own decoder, category-selective cortex gains no more at the point estimate.** The differences are not resolved: GOD −0.008 (−0.20, +0.18); THINGS-fMRI −0.14 (−0.62, +0.35). GOD's larger absolute gain in category-selective cortex goes with a twice-as-strong own decoder (0.58 vs 0.30).
- **What this changes.**
  - **Against a mechanism confined to category-selective cortex:** it argues against the gain arising mainly from category structure shared in high-level cortex (one of LP41's two readings). The decoded target is a category embedding in every region, though, so early-cortex gains are still gains in decoding category. A shared-category contribution within category-selective cortex is not excluded.
  - **Consistent with an independent-noise target:** it fits the consolidated reading (LP43), since such a target improves any region whose responses are noisy. It does not isolate that mechanism.
  - **Not tested here:** it does not separate the remaining mechanisms.
- **At full averaging (registered "also reported"; exploratory):** at k = 12 in THINGS-fMRI and k = 35 in GOD, the point estimates turn negative in every group, as in the whole-cortex results (LP36/LP37). At intermediate k (THINGS-fMRI k = 2–6, GOD k = 2–5) the early and category-selective point estimates are still positive. Examples: THINGS-fMRI at k = 12, intermediate −0.35 and category-selective −0.17; GOD at k = 35, early −0.09 and category-selective −0.17. None is resolved.

## Related work

- **Shared representational geometry** across people is strongest in early visual cortex (V1–V4) for natural scenes (inter-subject RSA on NSD; arXiv:2507.13941).
- **Hyperalignment's** classic between-subject gains were shown in ventral temporal cortex (Haxby et al. 2011).
- **ROI-wise decoding** rises from V1–V3 toward the ventral stream (arXiv:2605.24993).
- **Hyperalignment beyond ventral temporal cortex.** Whole-cortex hyperalignment improved between-subject classification in occipital (including early visual), temporal, parietal and prefrontal cortex (Guntupalli et al. 2016). An early-cortex gain was therefore an expected outcome.
- **Between- vs within-subject models across cortex:** hyperaligned models beat within-subject models at most vertices (Van Uden et al. 2018). ROI-based functional-alignment methods have been benchmarked for inter-subject decoding (Bazeille et al. 2021).
- **The method's direct precedent** is pairwise cross-subject predictive denoising averaged over donors, in MEG (Ravishankar et al. 2021).
- **The gap filled here.** None measures the region-wise within-person decoding gain from cross-subject denoising against an own decoder.
- **Searches (N105):**
  - "hyperalignment benefit early visual cortex versus ventral temporal cortex between-subject decoding";
  - "shared versus idiosyncratic responses along visual hierarchy across individuals fMRI object images";
  - "inter-subject correlation visual hierarchy higher-level category-selective regions natural images";
  - "cross-subject denoising or alignment gain by brain region decoding semantic features ROI analysis";
  - "THINGS-fMRI category-selective regions single-trial reliability noise ceiling early visual cortex".

## Design

- **Data.**
  - **THINGS-fMRI** (Hebart et al. 2023; OpenNeuro ds004192): 3 people, 8,640 training images, 100 test images × 12 repetitions. ROI labels come from the dataset's voxel tables.
  - **GOD** (Horikawa and Kamitani 2017; OpenNeuro ds001246): 5 people, 1,200 training images, 50 test images × 35 repetitions. ROI labels come from the dataset's public ROI masks, mapped onto the stored visual-cortex voxels (`god_roi_masks.py`; labels in `god_roi_labels.npz`).
- **ROI groups.** These are exclusive, in the order early, intermediate, category-selective.
  - **THINGS-fMRI:** early V1, V2, V3; intermediate hV4, VO1/2, LO1/2, TO1/2, V3a/b; category-selective l/r EBA, FFA, OFA, STS, PPA, RSC, TOS, LOC.
  - **GOD:** early V1–V3 dorsal and ventral; category-selective LOC, FFA, PPA. hV4 alone (416–731 voxels) was too small for a group.
  - **Voxels drawn:** 2,000 (THINGS-fMRI) or 800 (GOD) per group, at random (seeded per person and group), so voxel count is equal across groups.
- **Arms, per group.**
  - **Own decoder:** trained on the group's voxels (as N94).
  - **Cross-subject denoising:** maps from the person's group voxels to each donor's same group and back, averaged over donors (2 in THINGS-fMRI, 4 in GOD); decoder on all mapped items (as N95). The maps were fitted on a random half of the items in THINGS-fMRI (as N95a) and on all items in GOD. Ridge α is chosen by 5-fold CV (1e2–1e5).
  - **Decoder:** contrastive MLP onto CLIP ViT-L/14 text embeddings of the category, N78 20-epoch recipe, seeds 0–4, and the series' 10% validation split. Test averages are scored by retrieval d′.

## Limits

- **Few people:** 3 (THINGS-fMRI, t(2) intervals) and 5 (GOD). The THINGS-fMRI category − early contrast is wide (−0.12, +0.17).
- **Two datasets, different ROI definitions and voxel counts.** GOD has no intermediate group.
- **Random voxel draws within groups** (one draw each). Group reliability differs, which is why relative gains are reported.
- **The decoding target is CLIP text embeddings of the category.** A low-level target might favour early cortex differently.
- **One decoder recipe; maps share training items with the decoder. Registration timestamps** are local `date -u` stamps with sha256 hashes (`files/prereg/`).

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n105_analyse.py files/data/n105_things.json /tmp/n105_verdict.json
python files/code/n105a_analyse.py files/data/n105a_god.json /tmp/n105a_verdict.json
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:** `files/data/n105_analyse_output.txt` and `n105a_analyse_output.txt`, including the relative-gain t intervals.
- **The runs:** `n105_run.py` and `n105a_run.py` (logs `n105_run_log.txt`, `n105a_run_log.txt`). They reuse `n78_things.py`, `n78_god.py`, `n88_lib.py` and `decoders.py`, and need the public datasets above, torch and transformers.
- **GOD ROI labels:** `god_roi_masks.py` fetches the public masks and maps them onto the stored voxel order.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP43: Cross-subject fMRI denoising helps single trials by supplying an independent-noise target (2026). sci:sha256:cdf57d7b5304647d182db7af170c0efd4ee57bf038d52fa12bb43abcbcfd233d.
- LP41: THINGS-fMRI's matched-set donor lead vanishes with two exemplars per mean (2026). sci:sha256:36640352a66632f995d9900b730c1b780223fadb5af5349df27707dc2a0e9fcd.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- Haxby J. V. et al. (2011). A common, high-dimensional model of the representational space in human ventral temporal cortex. Neuron 72, 404–416; doi:10.1016/j.neuron.2011.08.026.
- Shared representations in brains and models reveal a two-route cortical organization during scene perception (2025). arXiv:2507.13941.
- Neuro-anatomical inductive priors for sphere-based brain decoding (2026). arXiv:2605.24993.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15; doi:10.3389/fncom.2021.737324.
- Guntupalli J. S. et al. (2016). A model of representational spaces in human cortex. Cerebral Cortex 26(6), 2919–2934; doi:10.1093/cercor/bhw068.
- Van Uden C. E. et al. (2018). Modeling semantic encoding in a common neural representational space. Frontiers in Neuroscience 12, 437; doi:10.3389/fnins.2018.00437.
- Bazeille T. et al. (2021). An empirical evaluation of functional alignment using inter-subject decoding. NeuroImage 245, 118683; doi:10.1016/j.neuroimage.2021.118683.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
- Horikawa T. and Kamitani Y. (2017). Generic decoding of seen and imagined objects using hierarchical visual features. Nature Communications 8, 15037; doi:10.1038/ncomms15037.
