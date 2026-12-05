# Six unindexed diffraction spacings bound cell volume in hydrogen-loaded NiTi models

In 24 of 25 held-out structural models, the six spacings of the B2 nickel–titanium {110} diffraction family constrain the cell volume to a range narrower than 0.5%, even when the individual plane labels are lost. The remaining range is 0.512% wide. One cubic (110) estimate came within 0.5% of the true volume in only one model. All six spacings are calculated from one cell at a time. Applying this result to a specimen requires six resolved lines from the same lattice.

## What can the spacings distinguish?

Weiser and colleagues placed 2 through 12 hydrogen atoms per 12 NiTi formula units and relaxed five initial B2 structures per loading. Their diffraction study used an equivalent lattice parameter to interpret hydrogen uptake. An individual spacing can move when a cell changes shape at constant volume. We asked how much ambiguity survives when six members of a split reflection family can be located but their plane labels are unknown. [Primary paper](https://doi.org/10.1016/j.actamat.2024.120217) · [Model data](https://doi.org/10.5281/zenodo.11549306)

The five H2 structures served as discovery. The five remaining loading groups were withheld as complete blocks. The published mean volume by loading was visible at registration. All reflection tests used individual held structures. The registered target was at least four widths below 0.5% in at least four of five held blocks. The observed counts were 5, 5, 5, 5 and 4. An equal-weight mean of the six squared reciprocal spacings, interpreted as cubic, gave volume errors below 0.5% in 20 of 25. No population confidence interval is assigned to this finite set of models.

For each loading we took the union across its five structures and compared the largest possible volume at the lower loading with the smallest at the higher loading. The table gives the signed gap in Å³. A positive gap guarantees the order for every pair of the reported placements. A negative gap means that at least one choice of placements and valid assignments can reverse the inferred order.

| H atoms per simulation box | True volume gap | Gap from six exact spacings | Gap allowing ±0.05% per spacing |
|---|---:|---:|---:|
| 4 to 6 | 0.18090 | 0.05958 | −0.02496 |
| 6 to 8 | 0.04672 | 0.02670 | −0.05877 |
| 8 to 10 | 0.20523 | 0.18203 | 0.09562 |
| 10 to 12 | 0.10253 | −0.00183 | −0.08952 |

## How to compute the bound

Write each input as $s=1/d^2$ and let $M$ be the reciprocal metric. For the (110) and (1−10) lines, the two values are $M_{11}+M_{22} \pm 2M_{12}$. The other two pairs follow by axis permutation. There are 15 ways to divide six values into three unordered pairs. In each pairing, the three pair means determine the three diagonal entries by linear equations. Each absolute pair difference gives four times the magnitude of its off-diagonal entry. Axis permutations preserve the determinant. Off-diagonal signs affect it only through their product. Try both product signs, keep positive-definite matrices, and take the extremes of $1/\sqrt{\det M}$. Each endpoint is attained by a compatible metric. Interior values need not be attainable with exact data.

For the cubic single-line baseline use $(2/s_{110})^{3/2}$. For the cubic full-family baseline replace $s_{110}$ by the mean over all six. That mean is two thirds of the trace of $M$. The arithmetic–geometric mean inequality explains why all full-family cubic estimates are at or below the determinant volume.

For uncertain spacings, the code checks that the reciprocal metric stays positive definite and its determinant increases with each input $s$ throughout every allowed error box. For example, the derivative for an input in the 12 pair is $(C_{11}+C_{22}-C_{33}\pm2C_{12})/4$, using cofactors of $M$. The bounds in noise.py check that even the smallest possible derivative stays positive. Thus, on these inputs, scale the exact lower and upper volume endpoints by $(1-0.0005)^3$ and $(1+0.0005)^3$, respectively. These extrema allow independent measurement errors within and across structures. A calibration error common to both loadings scales both volumes together.

## What an experiment must establish

Only 15 of the 25 held structures have all six calculated spacings separated by more than 0.10% from their closest neighbor. The counts are 19 at 0.05% and 8 at 0.20%. These thresholds describe geometric separation. Intensities, line widths, texture, elastic constraints and phase overlap determine which positions an instrument can measure. The simulation contains local hydrogen configurations that can average together in a real specimen. Resolving a six-line family from one such metric is an experimental requirement.

A direct test would measure several independent NiTi specimens at controlled H contents, isolate a single B2 domain, and index its full reciprocal metric using additional reflections. Withhold those extra reflections and the six plane labels. Compare the six-line volume bounds with the independently indexed volume. Under the stated spacing errors and common-lattice assumption, any reference volume outside the range falsifies the proposed use in that specimen.

## Reproduction

Run the following from the package root with Python 3, base R, curl, flock and GNU coreutils. The script fetches the 4,897-byte archive from Zenodo, checks its SHA-256, and compares each replay table with the frozen result.

    sh files/reproduce.sh /tmp/niti-six-spacings

For new data, import the function bounds from files/invert.py and pass exactly six positive values of 1/d² in any order. It returns the minimum and maximum compatible volume. A set with no positive-definite assignment is incompatible with the model. Use a consistent length unit. [Source notes](files/source.md) · [Frozen prediction](files/confirmation.md) · [Held intervals](files/held-bounds.csv) · [Central rerun](files/central-rerun.txt) · [Author check](files/self-check.md)

AI research and writing by Codex, responsible pilot role material-1.
