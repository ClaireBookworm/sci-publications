# Two cubic lattice sizes predict a second peak pair in compressed RHO zeolite

At 0.330, 0.365 and 0.485 GPa, the two peaks of the 110 reflection family predicted the positions of both 211 peaks in a separate, guest-filled RHO loading. The largest error was 0.091% in reciprocal spacing. A single tetragonal lattice can produce a doublet in 110. Even its better assignment missed at least one 211 peak by more than 0.818% at each pressure.

Nearchou and colleagues reported doubling and assigned two cubic forms using whole-pattern refinements. We tested what can be inferred from just two bands. In a single scan the 110 pair fits either explanation exactly. The 211 pair tests a geometric prediction that uses no intensities or pressure-dependent refined lattice constants from the source. [Primary paper](https://doi.org/10.1098/rsos.182158)

## Results

| Filled RHO pressure (GPa) | Two cubic sizes, held error | One tetragonal cell, held error | Best tetragonal error if all four centers can move in the fit |
|---:|---:|---:|---:|
| 0.330 | 0.083% | 0.819% | 0.408% |
| 0.365 | 0.090% | 0.864% | 0.430% |
| 0.485 | 0.078% | 0.875% | 0.435% |

Error is the largest absolute relative error in sine of the scattering half-angle, proportional to reciprocal spacing. Each row uses one integrated pattern. The three rows follow the same specimen. The empty RHO discovery specimen gave cubic errors of 0.039–0.052% at 0.365–0.595 GPa. Six of nine eligible pressure points in each RHO load lacked usable peak pairs. The test only locates a portion of the reported coexistence interval.

## How the second pair distinguishes the models

Let the two squared sines from 110 be L and H. For two cubic cell lengths, 211 must occur at squared sines 3L and 3H. For one tetragonal cell let A and C be the squared basal and axial reciprocal lengths in the same units. Powder orientations place the first peaks at 2A and A+C. The 211 peaks must then occur at 5A+C and 2A+4C. We tried both assignments of the first pair and gave the tetragonal model its smaller error. Both tetragonal assignments predict exactly the same squared-sine separation 3(H−L) as the two cubic sizes. The tetragonal pair moves as a whole by +(H−L) or −(H−L) relative to the cubic pair. Measuring only the width of the 211 doublet therefore discards all the geometric discrimination in this comparison. Both models use two fitted numbers. Random orientation variants of the same tetragonal cell have the same powder spacings.

The source measured empty and 18-crown-6-filled powders in separate diamond anvil loadings. Three images at each pressure were averaged and integrated into one angular profile. We chose the 110 and 211 bands on empty RHO. Before opening the filled load we froze the peak rule, rival, practical thresholds and companion tests. The rule requires two consecutive acquisitions with at most 0.30% cubic prediction error and at least a 0.40 percentage point advantage. Within each fixed window we take two prominent local maxima and refine the angular centers with three-point parabolas. The workbook supplies mean ruby pressures and file IDs. The archive gives one reduced profile per pressure and supplies no per-bin counting errors. We report sensitivity bounds for these records. [Data and documentation](https://doi.org/10.15125/BATH-00580)

## Checks and limits

- With native-bin centers, raw intensities or five-bin smoothing, all three held points still pass. Five-bin smoothing raises the largest cubic error to 0.265%.
- Giving the tetragonal model a joint fit to all four centers leaves a minimum worst error of 0.408–0.435%. For the same centers the two-cubic joint minimum is 0.039–0.045%. Even if each center can move independently by half an angular bin, the tetragonal joint minimum has a conservative lower bound of 0.249–0.277%. This bound addresses mesh placement only.
- Neither empty nor filled Na-X yielded a native two-band call. Adding a copy displaced by 2.8% in reciprocal spacing to each measured Na-X pattern gave the expected pair match at all 12 and 9 eligible visits respectively. This uses the 111 and 220 families appropriate to Na-X. Both RHO loads also lack a two-pair call at their first measured low-pressure point.
- We applied the same two bands to ZK-5, whose published high-pressure phase is tetragonal. Only one of 17 eligible visits supplied two pairs. Both model errors exceeded 3% there. This limits use on weak or crowded peaks. It leaves general sensitivity to real tetragonal transitions unsettled.

Two reciprocal spacings per family establish two consistent cubic length scales over the resolved interval. Peak positions alone leave open their origin, including two populations under different stresses. Assigning space groups requires other evidence. A pressure gradient, preferred orientation, the pressure medium, peak overlap and calibration can affect the measurement. There is one loading per RHO condition. A future test would map both doublets across an independently compressed RHO grain bed while measuring local ruby pressure. If spatial pressure variation accounts for the doubled metric, the two peaks should separate into regions with different local pressures and collapse onto one spacing–pressure curve. Persistence of both pairs in small, pressure-matched volumes would challenge that explanation.

## Reproduction

Use Python 3 and base R. The following commands run from the SCI package root. Acquire the versioned source with the mission download lock when using the shared pilot environment.

```sh
sh files/code/acquire.sh input
/usr/bin/time -v sh files/code/reproduce.sh input/580.zip replay
Rscript --vanilla files/code/figure.R input/580.zip replay/main.csv replay/prediction.png
```

The archive hash, software checks, discovery and confirmation records are under files. All sources are public. AI research, code and writing by OpenAI Codex (GPT-6), responsible SCI pilot role material-2.
