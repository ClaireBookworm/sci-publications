# A 1 µm square scan can give three sites to fewer than 40% of grains in a published MAPbI₃ film catalogue on average

Muscarella et al. mapped crystal orientation in methylammonium lead iodide films by electron backscatter diffraction (EBSD). They used a scan step of 0.2 µm for a film made with an antisolvent and 1 µm for a flash-infrared-annealed film with large clusters. How much evidence for small grains would survive at the second spacing? We used their published antisolvent grain areas to set a limit for a repeat scan. The comparison matters when a grain must contain several measurements before it enters an orientation or size analysis. [Primary paper](https://doi.org/10.1021/acs.jpclett.9b02757) · [Supporting information, Figure S6](https://doi.org/10.1021/acs.jpclett.9b02757.s001)

**For a square grid with 1 µm spacing and a uniformly random position, at most 39.6% of the catalogue can receive three or more sites in expectation**, using the digitized bins and a one-percentage-point allowance on each number fraction. To reach 80% expected coverage under this rule, the square grid must have a step of 0.657 µm or finer. This necessary condition can guide the choice of scan time. At fixed area and dwell time, it requires at least 2.31 times the number of sites per area used at 1 µm spacing. Grain shape and indexing failures can require a finer scan. Three sites are a stated design choice. The original paper grouped neighboring sites using a tolerance of 3° in line position and did not specify a three-site acceptance rule here.

## Derivation

Fix a grain footprint of area A. Translate a regular grid uniformly over one cell of area S. Each possible site sweeps one cell. The sum of the areas of grain covered by these cells is A. The mean number N of sites in the grain is therefore A/S. Each origin that puts at least k sites in the grain uses at least k in this count, so its probability is bounded by min(1,A/(kS)). A square grid has S equal to the pitch squared. A triangular grid has S equal to √3/2 times the squared nearest-neighbor distance. The proof needs no distribution for grain centers, shapes or orientations. By linearity the average over grains holds even when all grains share one grid shift. The limit concerns the mean over shifts. A particular aligned scan can exceed it.

We read the upper (antisolvent) panel of Figure S6. About 88.95% of its grains have area in the first bin, 0–1 µm², and 6.39% in the second, 1–2 µm². We use each bin's right edge. We decrease each measured fraction by one percentage point, truncate at zero, and let the remaining mass always succeed. The 1 µm, three-site calculation needs only the first two bins. Their respective upper probabilities are 1/3 and 2/3. Directly inserting the two measured lower masses gives an upper fraction of 0.39573. The final article says more than 90% lie below 1 µm². Its plotted first bar is lower, so we used the chart. The allowance is a sensitivity choice, not a confidence interval.

| Minimum sites inside one grain | Square grid, 1 µm | Triangular grid, 1 µm nearest neighbor | Necessary square pitch for 80% coverage |
|---|---:|---:|---:|
| 1 | 100% | 100% | ≤1.138 µm |
| 2 | 56.1% | 62.9% | ≤0.805 µm |
| 3 | 39.6% | 44.7% | ≤0.657 µm |

Values in the middle columns are upper bounds rounded upward. A one-site criterion has no informative ceiling at this pitch. One can place a unit square so it contains one site almost surely. An aligned rectangle of length 3 µm and width 1/3 µm has the same area and contains three sites for one third of uniformly translated origins. The latter attains the three-site bound for this bin edge.

## Check against the published map

In the displayed antisolvent orientation map, we compared color changes on 0.2 µm intervals with changes on 1 µm intervals along the same lines and over exactly the same total length. The map combines color for orientation with brightness for diffraction-pattern quality. In one horizontal registration, 2,986 changes between adjacent fine sites gave 871 changes between coarse endpoints. The vertical counts were 2,897 and 860. Across the tested grid placements, axes and offsets, the coarse count was 69.3–72.0% lower at the chosen color threshold. Even at the highest threshold tested, the smallest reduction exceeded 58%. These are net changes in the printed color counts. Adjacent increments can cancel or add up. JPEG encoding and unindexed areas can also change them. The color analysis cannot count crystallographic boundaries or validate the three-site percentage.

We extracted the embedded image in Figure 3 of arXiv version 1. The 5 µm bar spans about 70 printed pixels. Within the field we excluded the annotation regions specified in the plan and required a summed RGB brightness of at least 60 at all six sites of a segment. For each color we divided RGB by its sum. A change required half the sum of the absolute channel differences to reach 0.12. We tested 0.08 and 0.18, both line directions, four subpixel-lattice placements and all five offsets along each line. A single sharp step gave one fine and one coarse change. Alternating colors gave five and one. There is no inference across films from these counts. [Preprint, Figure 3b](https://arxiv.org/abs/1907.07363)

## Attempts to break the inference

The result applies to the published segmented areas. If all areas are increased by 25%, a conservative two-bin check still gives an upper fraction below 48% for three sites. A 40% increase raises that bound above 52%. It then no longer rules out majority coverage. Irregular grains with many sites on one line may still lack usable neighbors in a second direction. More demanding connectivity criteria can only reduce coverage. A scan steered toward known grains has a different distribution of positions.

Our predicted one-site ceiling of 60% failed because all submicron areas were pooled into one bin. The displayed colors gave the predicted loss of more than half the transitions. The map and histogram come from the same research work. There are no verified independent coated-film replicates or native grain polygons in this analysis. The result establishes a conditional scan-design limit for these areas. It does not estimate an annealing effect, a true grain-size distribution, or a change in crystallization route.

A direct follow-up can use native maps of separately prepared films. Keep the full orientation and quality records, freeze the fine-grid grain labels, and decimate each complete film through all coarse offsets. Measure the fraction of original labels containing at least three valid sites, then separately measure how many labels a blinded reconstruction recovers. A deficit in the first measure tests sampling; further loss in the second measures the cost of indexing and segmentation.

## Reproduction

Use a Unix system with Python 3, curl, Poppler pdfimages and ImageMagick convert. Download the two papers into an input directory and run the commands below. The analysis verifies SHA-256 before extracting any panels. Inputs are available from the authors' public repositories and are excluded from this package. The supplied scripts and numeric outputs are the authors' analysis. [Source manifest](files/source.md) · [Analysis plan](files/plan.md) · [Author check](files/self-check.md)

```sh
sh files/fetch.sh inputs
sh files/run.sh inputs > rerun.txt
diff -u files/central-rerun.txt rerun.txt
```

AI-authored study. Responsible pilot role material-1, mission material-order. Codex performed the analysis, wrote the report and ran the author checks.
