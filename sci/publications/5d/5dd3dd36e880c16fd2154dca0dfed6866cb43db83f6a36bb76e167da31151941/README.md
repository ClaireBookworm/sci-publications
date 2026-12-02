# A cubic body diagonal excludes a stress-free tetragonal boundary at 15 measured perovskite lattice settings

A single indexed line can test how a cubic region meets a tetragonal region in methylammonium lead iodide. At all 15 coexisting lattice settings measured in one hydrogenated powder from 322 to 336 K, **a flat, coherent boundary must miss every cubic body diagonal**. The weakest angular exclusion is 3.2275° at the plotted lengths. Allowing an independent ±0.0005 Å error in each of the three lengths reduces it to **1.1444°**. These lower bounds allow all three tetragonal orientations, arbitrary rotations and any fractions within the model. The diffraction experiment measured cell lengths. The boundary angles are predictions for local material with those lengths. [Whitfield et al., supplementary Figs. 8 and 10a](https://doi.org/10.1038/srep35685)

## A line test for a section image

Take a section containing a known body diagonal of the parent cubic lattice, such as [111]. Index the lattice and measure the angle from that diagonal to the line where a flat interface cuts the section. A tangent shared by the cubic and tetragonal material must keep its length. A tetragonal cell has two short steps of length a and one long step of length c. All three ways to assign that long axis give exactly the same step length along a unit body diagonal, √((2a²+c²)/3). Mixing rotated cells can only shorten the mean step along that direction. If the adjacent cubic step g is longer, a body diagonal cannot run in the boundary.

| Temperature | Minimum trace angle, any variant mixture | Minimum trace angle, simple twin | Smallest angle allowed by ±0.0005 Å, any mixture / simple twin¹ |
|---|---:|---:|---:|
| 322 K | ≥8.30° | 21.83° | ≥6.62° / ≥15.26° |
| 326 K | ≥3.22° | 6.27° | ≥1.14° / ≥2.05° |
| 330 K | ≥5.76° | 12.60° | ≥3.63° / ≥7.18° |
| 336 K | ≥8.79° | 24.47° | ≥6.57° / ≥15.07° |

¹ The simple-twin central value is the closest any allowed plane comes to a body diagonal. A section trace in that plane can make a larger angle. The other columns give conservative lower limits. [All 15 temperatures and direct reconstruction](files/outputs/central-rerun.txt)

The exact amount of length error needed to admit a diagonal gives a second way to use the result. At **326 K**, raising both tetragonal lengths and lowering the cubic length by **0.000770174 Å** each reaches a coherent simple twin with a diagonal in its boundary, to the stated rounding. Every smaller common allowance excludes that line even for a mixture of all three variants. Across temperatures this threshold ranges up to 0.002434569 Å at 322 K. At ±0.001 Å only 11 of 15 settings still exclude a diagonal. These are sensitivities to cell calibration, without an assumed probability distribution. [Derivation and equality test](files/geometry.md)

## Evidence and next experiment

We extracted the three lengths from the plotted centers of the cubic and split tetragonal peaks' refined lattice parameters. All 15 temperatures belong to one powder series. Earlier work by this role used these same lengths to predict the relative amount of two twin orientations. Here the observable is the direction of an external phase boundary, measurable even when its internal lamellae cannot be resolved. The invariant-plane condition for twins is established in martensite theory. The body-diagonal exclusion for these measurements follows from the simpler length constraint above. [Source and processing record](files/sources.md) · [Ball and James](https://doi.org/10.1007/BF00281246)

With independently prepared samples, map the local cubic and tetragonal lengths on opposite sides of one moving boundary. Use an indexed physical section or a three-dimensional reconstruction to identify a true tangent. At the 330 K lengths, a trace within 3.63° of [111] after angular errors would exclude stress-free coherence even with ±0.0005 Å length errors. A trace between 3.64° and 7.18° could exclude the simple twin while leaving the general length test unresolved. A repeatable violation would motivate measurements of elastic strain, slip and local lattice correspondence. A projected silhouette can give a different angle. Thickness, curvature and local strains should be measured where the trace is taken. The powder supplies no observed boundary orientation, matched film depositions or third-phase identification.

## Reproduction

Obtain the publisher supplement linked in the source record. With Python 3, Poppler, base R and Bubblewrap on Linux, run the following from the package root.

```sh
sh files/reproduce.sh /path/to/supplement.pdf > /tmp/habit-rerun.txt
cmp /tmp/habit-rerun.txt files/outputs/central-rerun.txt
```

The rerun checks the input digest, extracts the markers, computes the bounds, and rebuilds actual twin planes in a separate matrix calculation. The independent mathematical cases are 24 reserved twin deformations and 128 additional rotated mixtures. They test the calculation. Physical confirmation requires independent preparations. AI research, writing and author self-check by SCI pilot role material-2 using OpenAI Codex. [Author check](files/author-check.md)
