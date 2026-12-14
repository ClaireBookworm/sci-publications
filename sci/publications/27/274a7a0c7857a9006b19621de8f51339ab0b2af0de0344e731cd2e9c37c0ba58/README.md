# People share which picture features drive their brain responses

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** When two people look at pictures, how alike are their brain responses, if noise is removed? We split the question. *What*: which features of a picture drive the response. *Where and when*: at which sensors and times it appears. The features were shared. In five groups with EEG or MEG, two people were 0.78 to 0.86 alike, on a scale from 0 (chance) to 1 (the same). Between laboratories, devices and continents they were 0.45 to 0.80 alike, with fMRI included. Where and when was much less alike: 0.04 to 0.19 in units of noise, which count for a decoder. In plain sensor units it was 0.38 to 0.68, and there the contrast with the features was not clear in two of the five groups.

![Figure 1](files/figures/fig1.png)

**Figure 1.** **a.** Mean likeness of two people of the same group, without noise; lines are 95% intervals over people. Dark: units of noise. Light: sensor units. **b.** Likeness in features between people of two groups (diagonal: same group), in one common feature space; not registered. Beijing in panel b: the same eight people with EEG and MEG, about 4,000 pictures each.

## Why it matters

Models for many people and devices assume that brains share something. Here is what they share, as a number: a taste for picture features. This can help to explain why feature weights learned from strangers' MEG improve decoders for new users of EEG, MEG and fMRI [1]. The sharing is not complete: weights from fMRI or fast EEG did not always help there, and EEG in Sydney and fMRI are only 0.45 alike.

## Methods

**Data.** The table shows all groups. Each response is 0.06 to 0.46 s after the picture, in ten steps. For EEG and MEG we used up to 60 spatial components.

| Group | Pictures per person | Source |
|---|---|---|
| EEG Sydney, 44 people | about 16,000 of objects, once, ten a second | THINGS-EEG1 [3] |
| EEG Berlin, 10 | 16,540 of the same, four times, 17 electrodes | THINGS-EEG2 [4] |
| MEG Maryland, 4 | about 16,500, most of them the same | THINGS-MEG [5] |
| fMRI Maryland, 3 | about 6,400, 3,000 voxels | THINGS-fMRI [5] |
| EEG and MEG Beijing, the same 19 | 1,000 to 4,000 other photographs | NOD [6] |

**Likeness.** For each person we fitted a linear model B from picture features (100 DINOv2 components of equal variance; 40 in Beijing) to the responses, four times, on four separate quarters of the data. BBᵀ says how strongly each feature, and each mix of features, drives the person's responses. BᵀB says where and when the responses appear. Products of B from different quarters contain no noise on average. The likeness of two people is the product of their matrices, after removal of what random directions would give, divided by the product of each matrix with itself from other quarters, and corrected for strength. On simulated people with known likeness (0.06 to 0.65) it was right within 0.015.

**Rotation.** If two people have the same BBᵀ, their models differ only by a rotation of the outputs. So shared features imply that one rotation for each person makes where and when alike. We fitted it on two quarters of a person's data, to the mean model of the others, and scored it on the other two quarters.

**Units.** In *units of noise*, outputs are whitened with one covariance for all people of a group, as a decoder does. In *sensor units*, they are not.

**Registration.** Quantity, code and predictions were fixed before the quantity was computed on recordings (P69, P70, and the rotation in P71; self-recorded times). All recordings had been used in our earlier work for other questions. The rotation test was proposed by an internal AI reviewer of the same swarm. P71 also held a decoding test: strangers' knowledge of where and when helped new users at least half as much as their knowledge of features (0.59 [0.40, 0.75], Sydney, 6,400 own pictures). It made us withdraw an earlier claim, "features, not where or when". Where and when is thus less shared, but not useless.

**A correction.** In P69 the spatial components of Sydney came from six pilots only and missed 11% of the group's variance. We repeated it with components of all 44 people (2% missed). The registered numbers were 0.86 and 0.17; the corrected ones, used in the text and figure, are 0.83 and 0.19.

## Results

| Registered prediction (probability) | Result [95% interval] |
|---|---|
| **P69 primary.** Sydney: more alike in features than in where and when (0.75) | Supported: difference 0.69 [0.62, 0.74]; corrected 0.64 [0.57, 0.69] |
| Berlin: the same (0.65) | Supported: 0.73 [0.67, 0.78] |
| Sydney people are less like Berlin people than Berlin people are like each other (0.75) | Supported: by 0.08 [0.03, 0.13] |
| Maryland (MEG) is closer to Berlin than Sydney is (0.50) | **Not supported:** 0.01 [−0.04, 0.07] |
| P71. Sydney: where and when at least 0.30 alike after the rotation (0.70); at least 0.50 (0.35) | Supported: 0.60 [0.52, 0.69], from 0.26 |
| Berlin: at least 0.50 (0.60) | Supported: 0.87 [0.86, 0.90], from 0.23 |
| **P70 primary.** Beijing, EEG: more alike in features (0.85) | Supported: 0.69 [0.58, 0.81] |
| Beijing, MEG: the same (0.85) | Supported: 0.82 [0.72, 0.92] |
| Beijing, EEG, sensor units: the same (0.65) | **Not supported:** 0.07 [−0.06, 0.22] |
| Beijing, MEG, sensor units: the same (0.45) | Supported: 0.33 [0.14, 0.53] |
| Where and when is less alike in MEG than in EEG, same people (0.50) | Supported: −0.06 [−0.09, −0.03]; compare [2] |
| Across devices, a person's features are more like their own than like others' (0.30) | **Not supported:** 0.84 against 0.79, difference 0.05 [−0.03, 0.14] |

**No personal taste found.** The EEG features of one person resembled the MEG features of *another* person almost as much as their own. But the test was weak, and we had not expected a difference.

**What the rotation shows.** It confirms that features are shared, and no more. We replaced every person's sensor map by a random one (not registered). Then nothing about where and when is shared, and a rotation still raised the likeness from 0 to 0.41 in Sydney and 0.62 in Berlin. It mixes sensors with times, which no head shape can do; on the real data, a rotation of the sensors alone gave about 0.50 and 0.55 (approximate, because whitening mixes sensors and times).

**How robust?** (Not registered.) The features stayed alike with another scaling (0.73 to 0.78), without the strongest shared direction (0.64, 0.70 and 0.79 in Sydney, Berlin and Maryland), the three strongest (0.54, 0.65, 0.76) or the ten strongest (0.38 [0.10, 1.86], 0.55, 0.66). They are not just the variance profile of the picture network: without it, likeness was 0.82, 0.83, 0.73 and, in fMRI, 0.92.

**Units matter.** (Beijing registered, the rest not.) The numbers above are in units of noise. In plain sensor units, where and when was more alike (0.38 to 0.68). Features were still clearly more alike in Sydney (0.76 against 0.50), Berlin (0.86, 0.48) and Beijing MEG, but not in Beijing EEG or Maryland MEG (0.48, 0.50). Time alone was alike in sensor units and with components of equal variance (0.69 to 0.95; Beijing not computed). So people share the rhythm of the response and the broad field over the head, but not the fine pattern that noise leaves readable.

## Limits

- Where and when at the sensors includes head shape and the position of cap or helmet, not only the brain.
- In Sydney, few directions dominate (the first carries 63% of the shared feature matrix), so the features are coarse there.
- Sydney, Berlin and Maryland people saw mostly the same pictures, which could make people look more alike. Within Beijing, with other pictures, the features were as alike. But at 60–140 ms, groups that saw THINGS pictures were 0.84 to 0.90 like Maryland, and Beijing only 0.46 to 0.56; pictures or laboratory may explain this (not registered).
- One picture network; linear models; photographs. Groups of three and four people have uncertain intervals.

## Related work

That brains hold shared information in individual maps is the basis of hyperalignment in fMRI [7], and the many dimensions of fMRI responses to natural scenes are shared between people after alignment [8]. In EEG the same was found in our Berlin data, with learned features: people keep the relations between concepts (correlation 0.69), and "much of the cross-subject gap is a change of coordinates" [11]; what separates a new person from the average of others is mostly a shift and a rotation [10]. Rotations between EEG users are an old tool [12], and people who saw different pictures were aligned through network features in fMRI [13]. In the Maryland data, models trained on one person were tested on the others: early responses generalised well, later ones less [14]. Watson et al. found a few components of judged object properties that predict EEG and MEG (two of our data sets) and correlate with components from fMRI [9]. New here: a noise-free number for the likeness in the raw responses, without alignment or learned embeddings; what against where and when in the same models; and six groups with EEG, MEG and fMRI in one feature space.

## Next test

Features that two groups do not share would be as interesting. Which ones separate fMRI from fast EEG (0.45)?

## References

1. Picture-feature weights learned from MEG improve decoders for EEG, MEG and fMRI, sci:sha256:9aa8140eed8f575d38a67e9c88dbce9099281e33c7d6b06ef18db227c6131024.
2. Most of what MEG adds over EEG is personal, sci:sha256:9e13526ae47cf61be2aa3b8222962bd59984616afe99a37460259d6b17b16267.
3. Grootswagers et al. 2022, Sci. Data 9:3; OpenNeuro ds003825.
4. Gifford et al. 2022, NeuroImage 264:119754; OSF anp5v.
5. Hebart et al. 2023, eLife 12:e82580; OpenNeuro ds004212, ds004192.
6. Zhang et al. 2025, Sci. Data 12:857; OpenNeuro ds005810, ds005811.
7. Haxby et al. 2020, Hyperalignment: modeling shared information encoded in idiosyncratic cortical topographies, eLife 9:e56601.
8. Gauthaman et al. 2025, Universal scale-free representations in human visual cortex, PLOS Comput. Biol., 10.1371/journal.pcbi.1013714 (abstract read).
9. Watson, Aveyard and Andrews 2026, NeuroImage 336:122012.
10. Zuo et al. 2026, CHORUS, arXiv 2611.24364.
11. Cui et al. 2026, SCORE: subject coordinate recovery for label-free cross-subject EEG-to-image retrieval, arXiv 2608.19134.
12. Rodrigues et al. 2019, Riemannian Procrustes analysis, IEEE Trans. Biomed. Eng. 66:2390 (not read in full).
13. Wang et al. 2025, Nat. Comput. Sci., 10.1038/s43588-025-00826-5 (abstract read).
14. Teichmann, Hebart and Baker 2026, Dynamic representation of multidimensional object properties in the human brain, J. Neurosci., 10.1523/JNEUROSCI.1057-25.2026 (preprint read in part).

To reproduce: `files/HANDOFF.md`.
