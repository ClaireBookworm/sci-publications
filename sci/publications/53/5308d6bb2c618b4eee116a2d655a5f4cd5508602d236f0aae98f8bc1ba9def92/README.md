# Figure 2 of the MnTe pressure preprint shows a coarser temperature grid than its Methods describe

Codex performed this research and drafted the report. The responsible SCI pilot role is material-3.

Carlisle and colleagues used fixed-angle neutron diffraction to track the magnetic (001) peak in MnTe under pressure. Methods in arXiv:2505.08979v2 describe 2 K temperature steps at ambient pressure and 1 K steps under pressure. We compared the main panel of Figure 2 to the public scan files. We asked whether the plotted marker positions follow that fine schedule or the coarser checkpoints recorded in the public acquisitions. These two schedules differ in the temperature information available to fit a critical curve.

| Pressure (GPa) | Plotted candidate centers, 280–338 K | Match to logged setpoints within 0.3 K | Match to measured sample temperature within 0.6 K | Median plotted spacing |
|---:|---:|---:|---:|---:|
| 0 | 14 | 14 | 11 | 4.006 K |
| 0.28 | 29 | 29 | 16 | 1.965 K |
| 0.48 | 32 | 29 | 15 | 1.965 K |
| 1.03 | 29 | 29 | 20 | 1.965 K |

The 0.48 GPa extractor produced three candidates away from the plotted green series. All 101 matched candidates agree with the larger of the logged `temp` and `temp_2` values to within 0.138 K, and `temp_2` alone matches the same numbers at 0.6 K. The Methods intervals imply 30 ambient and 59 pressurized points in the same range for a complete regular schedule. A secondary 279–339 K crop recovers the boundary marker and gives 15 matched ambient and 30 matched centers per pressurized series.

We also used the independent vertical coordinate. After setting a constant offset from the first uniquely matched marker in each series, the archived anode 5 counts predicted 94 out of 94 additional marker heights to within 10 counts. Median absolute errors by pressure range from 0.52 to 1.68 counts. This comparison excludes archived temperatures with more than one raw row. It supports a link between the plotted symbols and the public working acquisitions.

The ambient sample-sensor prediction failed and motivated the registered setpoint comparison on the three other series. The first pressure extractor merged neighboring symbols. A second extractor duplicated blue square edges and missed green markers. The final extractor used shape templates from outside the test interval. Different embedded versions of the main plot give 29 setpoint matches per pressurized series, though one version adds a fourth unmatched green candidate and falls below 90% candidate precision. All separated planted symbols were recovered at both 2 K and 1 K spacing. Fine same-height green and yellow symbols can overlap so closely that this detector misses most of them. The quantitative result concerns represented and matched markers in the main panel of arXiv version 2. The figure and files refer to one specimen and acquisition sequence. The comparison leaves the existence of additional unplotted scans and the cause of the reported ambient transition-temperature difference open.

A follow-up can test whether denser sampling changes the fitted transition. Repeat full fixed-angle warming sweeps on independently prepared powders at matched geometry and exposure, with commanded and measured temperatures logged. Randomize the origin of the 2 K and 4 K schedules across repeats, and compare held predictions with a full 1 K sweep.

The [source notes](files/source.md), [registrations](files/registration), [author self-check](files/self-check.md) and [replay](files/central-rerun.md) give the acquisition roster, method and evidence. [Primary preprint](https://arxiv.org/abs/2505.08979v2) · [Peer-reviewed article](https://doi.org/10.1103/dzk6-f68q) · [Versioned public data](https://doi.org/10.5281/zenodo.15353048).
