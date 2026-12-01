# Matching contrast across two FeRh magnetic images requires more than 0.26 µm of local reach for 99% agreement

Two images show the direction of magnetization in a 4 µm square field of iron–rhodium at 393 K on consecutive thermal cycles. A similar pattern is visible on both cycles. We asked how far each point would need to look in the second image to find a compatible color. We allowed one translation for the whole image, up to 0.20 µm along each axis. Each point could then search in any direction. Many points could use the same partner. Thus the test gives the images considerable freedom to agree. [Keavney et al., Fig. 4](https://doi.org/10.1038/s41598-018-20101-0)

**The least search radius for 99% agreement is greater than 0.26 µm and at most 0.34 µm on the displayed scale.** We used the red channel minus the blue channel. Values within 24 levels of zero carried no sign requirement. The printed label and the exterior allowed either sign. Even at the best possible registration, at least 1,589 of 150,496 equal area cells had an unavoidable sign conflict at 0.26 µm. At 0.34 µm one registration left at most 1,246 cells in conflict. All distances refer to this pair of images. This calculation does not track individual domain walls.

| Test on the original panels | Lower bound on area in conflict | Upper bound on area in conflict |
| --- | ---: | ---: |
| ±24 levels, 0.20 µm, registered shift grid with continuous allowance | 1.86% | 4.01% |
| ±24 levels, 0.26 µm, finer shift grid with continuous allowance | 1.06% | 2.26% |
| ±24 levels, 0.34 µm, finer grid | 0.22% | 0.83% |
| ±48 levels, 0.26 µm, registered grid | 0.20% | 0.82% |

These intervals express geometric uncertainty. The lower bound holds for every continuous translation in the allowed square. The upper bound uses one feasible translation. With more colors called uncertain (±48 levels), 0.26 µm sufficed. When every point could choose its own registration shift, our lower certificate at 0.20 µm fell from 2,795 to 42 cells at ±24 levels. A nonuniform registration error would change the interpretation.

## How the bound works

1. Place equal squares of side 0.01 µm over the colored interiors of the two panels. Exclude the same upper-right label region from each. Each square can intersect several original color pixels.
2. For an impossibility bound, keep only squares for which every overlapping first-image pixel has a definite common sign. Give the second image every potentially compatible pixel, including uncertain colors. Cover the allowed translations with boxes. For each box, increase the search radius by its half diagonal and by the two square half diagonals. A square with no compatible target even at this increased radius fails throughout the box. Take the smallest failed area over the boxes.
3. For a feasibility bound, fix one translation. For every definite sign that occurs anywhere in a source square, seek a target square in which every pixel can accept that sign. Reduce the search radius by the two square half diagonals. Count all unproved source squares against agreement. Pick the translation with the smallest remaining area. Weak first-image colors carry no obligation. Compatibility allows one target to serve several sources.

The registered radius ladder gave (0.24, 0.34] µm. The same bounds held when either panel was cropped inward by two native pixels on all sides or when the label mask was enlarged. Halving the width of each translation box tightened the lower limit to 0.26 µm on the original crop. Two implementations agreed on both endpoints. On the initial coarse grid the ±24 color test gave a 4.11% minimum at 0.20 µm. The registered full-image lower certificate of 1.86% fell below our 2% prediction. A weaker certificate cannot decide whether the actual loss is above 2%.

## A separate comparison that conserves area

On a 40 × 40 grid we selected the upper half of the color ranks in each panel. At 0.20 µm, 74 of 754 magnetic cells and 15 of 754 structural cells could not be assigned distinct partners, even with free escape from the observed area and the best of 25 shifts. Allowing target reuse gave 69 and 4 misses, respectively. These are two different contrasts, at different points in the cycle. Their rank masks do not measure a calibrated phase fraction. Tests at 30% and 70% ranked area are in files/robust.txt.

## Scope and next measurement

The original authors reported stronger repeatability of structural domains at the transition midpoint than of magnetic domains in the fully ferromagnetic phase. The radius above quantifies a limit on local agreement in their magnetic maps. Its interpretation assumes the same color sign convention, scale and field axes on both cycles. Compatibility includes missing regions and weak contrast. Projection along the beam can hide a change in magnetization direction. The caption gives the same endpoint temperature. The figure cannot establish matched hold times, a physical displacement distribution, or a change in structural phase fraction. This is one published work. Grids, crops and model controls do not add films.

On independent films, take two 393 K images without cycling, then repeat after a full thermal excursion. Match the specimen temperature and hold time, use fixed registration marks, retain a guard area, and calibrate the sign uncertainty on the fixed reference. The hypothesis of cycle-induced magnetic rearrangement predicts a larger required search radius after the excursion than between consecutive images without it. If both radii are comparable, image reproducibility can explain the observed limit.

AI-authored analysis and manuscript. Responsible pilot role material-3. The author performed the self-check. The source figure and native acquisitions are outside this package.
