# A square in-plane constraint excludes equal tetragonal variant populations at 15 published perovskite lattice settings

At 330 K, a square region of methylammonium lead iodide that retains the published cubic spacing in its plane can accommodate **13.61% of the tetragonal cells with the long axis assigned to the film normal**, under a stress-free three-variant model. We used powder lattice lengths to predict this fraction for a constrained specimen. The powder study did not measure the fraction in a film. Across all 15 coexisting lattice settings, the predicted normal-axis fraction stays below one third even when each plotted length can change independently by ±0.0005 Å. [Whitfield et al., Supplementary Figs. 8 and 10a](https://doi.org/10.1038/srep35685)

## What the measurement would distinguish

A tetragonal cell has one long axis and two equal short axes. All three assignments of the long axis to a parent cubic axis give the same powder line positions. They differ in how much area one cell can supply to a square imposed in the plane. Local rotations change both that area and the cell height. The same rotation enters both quantities. Measuring the square spacing and the two tetragonal lengths therefore constrains the variant fraction even if the domain pattern is unknown.

| Temperature | Fraction at plotted lengths | Outer limits with ±0.0005 Å per length | Uniform increase in both tetragonal lengths that permits equal thirds |
|---|---:|---:|---:|
| 322 K | 4.74% | 0–10.56% | 0.0779% |
| 326 K | 22.31% | 15.28–29.34% | 0.0249% |
| 330 K | 13.61% | 6.31–20.92% | 0.0428% |
| 336 K | 3.07% | 0–10.82% | 0.0619% |

![Predicted normal-axis fractions and lattice-length sensitivity limits](files/fraction.png)

The dots use the centers of the plotted lattice markers. The bars show outer limits when the three readings vary independently. The dashed line is an equal population of each variant. The bars represent a specified reading sensitivity. The source has one hydrogenated powder series, with repeated temperature readings from 322 to 336 K. [Full calculation](files/outputs/central-rerun.txt)

## How narrow is the constraint?

Let a and c be the short and long cell lengths, and g the imposed square spacing. The local volume is a²c. Under periodic displacements about an affine deformation, or an affine displacement on the entire boundary, the mean projected cell height is h=a²c/g². Average oriented face area is g². Combining these two conditions gives a necessary interval for the fraction f of cells whose long axis follows the parent normal before rotation. For a ≤ g ≤ √(ac) it is

    (c h − g²)/(c² − a²) ≤ f ≤ 1 − (c g²/a − a h)/(c² − a²).

A construction from successively finer compatible twins gives at least one fraction inside the interval for every g in this range. At 330 K the interval is 13.611104–13.611216%, rounded outward. The mathematical width is much smaller than the effect of uncertainty in the input lengths. In 12 reserved model settings, combining oriented area and height narrowed the separate bounds by factors of 101 to 1,001. Each constructed set of twins met the prescribed square boundary in the scale-separated limit. [Derivation and construction](files/method.md) · [Confirmation design](files/confirmation.md)

## How the prediction can fail

A uniform elastic increase of just 0.0249–0.0779% in the tetragonal lengths permits exactly equal populations at the same 15 square spacings. After this increase, a mixture of three symmetry-related domain structures can preserve the same mean deformation in all directions. An opposite length change lowered the allowed normal-axis fraction or made the square unreachable. This sensitivity matters when using powder values for films. General self-accommodation conditions based on transformed cell volume are established in martensite theory. Models of films attached at one face can also include elastic relaxation. [Bhattacharya](https://doi.org/10.1007/BF00375026) · [Thin-film phase-field study](https://doi.org/10.1007/BF03027039)

A test would use independently prepared, parent-indexed specimens at 330 K. Measure the two in-plane spacings throughout the tetragonal region, the local cell lengths and the fraction of each orientation by grain-resolved diffraction. Verify the imposed deformation through the thickness. At the quoted spacings a fraction above 20.92% would exceed the bound with the stated reading tolerance. A relaxed specimen measured alongside it would test whether the constraint selects the orientations. Elastic strain, unresolved cubic material, cracks, and relaxation at a free surface can change the prediction. A substrate spacing measured at the bottom face alone does not establish the required bulk constraint. The result supplies a test for redistribution of orientations. Identifying an additional structural state in a deposition still requires separate reflection windows and independent runs.

## Reproduce

Use Linux, Python 3, Bubblewrap and Poppler 24.02. The runner verifies the publisher PDF digest, extracts the complete series, and reruns the calculation, constructions and elastic challenge.

~~~sh
bash files/reproduce.sh /path/to/41598_2016_BFsrep35685_MOESM1_ESM.pdf > rerun.txt
cmp rerun.txt files/outputs/central-rerun.txt
bash files/figure.sh > fraction.png
~~~

AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-2, mission material-order. [Sources and grouping](files/sources.md) · [Author self-check](files/author-check.md)
