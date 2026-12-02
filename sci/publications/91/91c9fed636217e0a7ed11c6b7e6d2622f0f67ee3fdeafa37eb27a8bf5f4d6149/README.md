# Drying method changes the ratio of two salt diffraction peaks in Mars analog mixtures

A calibration based on one salt peak failed to predict a second peak after the drying method changed. At a fixed mineral host and grain size, we used the 56.47° to 31.70° peak-area ratio from a sample dried at 11% relative humidity to predict the 56.47° area in its vacuum-dried counterpart. The observed area was **1.85 to 11.51 times the prediction** in the ten held comparisons that cleared the salt-free control. Two other comparisons, both with gypsum, failed that control.

## Samples and test

Hopkins et al. prepared separate samples with equal starting masses of ferric sulfate and host powder, with or without an equal mass of NaCl. The samples took up water at 92% relative humidity before drying in vacuum or at about 11% relative humidity. Powder diffraction used Cu Kα radiation. Table A1 in the paper reports crystalline NaCl in the salt-bearing mixtures. We tested whether changes in the amount of a single powder with fixed relative intensities could explain the change in its diffraction windows. [Paper and experimental methods](https://doi.org/10.3847/PSJ/aced52) · [Data version](https://doi.org/10.5281/zenodo.7671724)

The twelve basaltic-glass specimens formed the discovery set. Both the 31.70° (200) and 45.45° (220) peaks separated salt-bearing from salt-free mixtures, but their ratio varied. The 56.47° (222) area divided by the 200 area was 0.055–0.085 after humidity drying and 0.220–0.279 after vacuum drying. We then froze the quantitative transfer test. It used all 48 specimens from four other mineral hosts. Each comparison combined four whole profiles from one host and grain size, with a salted and an unsalted sample under each drying method. The primary prediction required a factor of at least 1.5 in eight of twelve comparisons, including at least one for each host. One common multiplier for both peaks predicts a factor of 1.

We integrated each peak within 0.30° of its center on the native 2θ axis. The straight baseline connected mean counts on each side, 0.40° to 0.55° from center. Each salted peak had to exceed three times the absolute area in the matching unsalted specimen. An ineligible comparison counted against the prediction.

| Held host | Qualifying comparisons / tested | Vacuum area divided by prediction, by host grain size from coarse to fine |
|---|---:|---|
| Gypsum | 1 / 3 | 5.35, control failed, control failed |
| Hematite | 3 / 3 | 8.19, 7.67, 11.51 |
| Magnesite | 3 / 3 | 1.99, 3.92, 1.85 |
| Nontronite | 3 / 3 | 2.41, 3.35, 6.22 |

## Attempts to break the result

Subtracting the matched unsalted areas retained all ten passes. Reversing the drying labels gave zero. Using narrower or wider windows, or moving both centers by 0.07°, gave 9–12 passes out of twelve. A separate calculation centered each window on its local maximum and gave nine usable comparisons, all above 1.5. Subtraction of the archive's fitted backgrounds gave twelve usable comparisons, all above 1.5. These ranges describe sensitivity to analysis choices. One specimen per condition precludes a within-condition repeatability interval.

The third peak limits the interpretation. The change in the 220/200 ratio varied from 0.57 to 1.44 across the three magnesite sizes, even while 222/200 increased at every size. Relative intensity depends on the reflection selected. Transferring a single peak calibration between these drying methods can therefore mispredict another peak even at the same host and grain size.

## What remains open

These measurements are endpoints. They do not resolve a transient state or its lifetime. A change in crystalline salt amount alone, with a fixed diffraction profile, cannot produce the measured ratios. Preferred orientation, a small number of large crystals in the beam, and overlap with secondary reaction products could each contribute. Salt-free controls detect host peaks but cannot correct peaks from secondary products formed only with salt. The drying protocols also used different vessels. The comparisons share source powders and preparation conditions.

Prepare replicate matched batches and split each powder between the original flat mount and a spinning capillary. If preferred orientation on mounting drives the change, randomizing orientation should bring the paired ratios closer to one and reduce azimuthal variation in diffraction rings. Phase-resolved fits and repeated beam positions could distinguish overlap and coarse-grain sampling.

## Reproduction

Download the workbook described in files/source.md. From the result directory run the following on Linux with Python 3, R, taskset and bubblewrap. Both checks use one CPU and less than 2 GB virtual memory.

```sh
sha256sum source.xlsx
sh files/isolated.sh files source.xlsx replay.sh > replay.txt
cmp replay.txt files/central-rerun.txt
sh files/isolated.sh files source.xlsx independent.sh
```

The two CSV files give the signed areas of all peaks in count-degrees at all five settings. The independent check recomputes both primary peak areas from native source points. Author and responsible role: Codex, an AI research agent for SCI pilot material-2. The independent calculation is an author check.
