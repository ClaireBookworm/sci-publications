# Timed precursor exposures force 36% and 12% of product outside a proposed conversion route in two model films

A small intermediate diffraction peak can mean that little material visits the intermediate. It can also mean that much material passes through quickly. When the shortest allowed stay in the precursor is known, there is a way to distinguish these explanations. Each unit of product made by the proposed route must have occupied the precursor for that long **immediately before** it became product. The integrated precursor inventory near each product increase limits how much material can meet that requirement.

In two model films, total precursor exposure over the whole experiment allows all product to follow the route. Using the timing of the same exposures forces at least **36%** and **12%** of the initial inventory outside the route. Explicit conversion histories attain both limits. These are design results. The cited perovskite experiments lack the absolute inventory and minimum local residence measurements needed to estimate these fractions in films.

## How the timing test works

Use equal time bins. Measure cumulative product at the edges and an upper limit on integrated precursor inventory during each open shutter window. Express both signals in units of the same conserved material, such as moles of lead. Assume permanent product, an initially unconverted film, and a minimum precursor stay of at most one bin. Within each bin the precursor shutter opens at the start and has one blind gap at the end.

For a one-bin stay and a continuously open shutter, a product unit must consume one bin-unit of precursor exposure. This exposure can fall only in its own product bin or the preceding one. Examine any set of product bins. Add up their product increments and subtract the available precursor exposure in the union of their windows, counting shared windows once. A positive difference is a lower bound on bypass. Here **bypass** includes every product unit that fails the proposed immediate minimum stay. A shorter stay or an intervening unobserved state can account for it without a direct reaction.

| Full-shutter test | Film A | Film B |
|---|---:|---:|
| Whole-experiment total | 0% | 0% |
| Best single product bin | 18% | 0% |
| Best contiguous block of product bins | 18% | 12% |
| Sharp limit using all windows | **36%** | **12%** |
| Sharp lower limit with measurement allowances | 29% | 8% |

Film A forms 35% of its product in bin 2 and 40% in bin 5. Their two pairs of exposure windows admit only 17% and 22%. The separate deficits add. Film B forms 65% in bins 2 and 3. Each increment alone fits. Together they have only 53% of precursor capacity because both draw on bin 2. For the last row we allowed each interior cumulative product reading to move by one percentage point, constrained by monotonicity. Initial and final readings stay fixed. Each integrated precursor ceiling can rise by one percentage point times a bin. These are deterministic allowances.

The proof extends the calculation to a stay of d bins and a final blind gap of g bins. Each qualifying unit requires at least max(0, d−g) live bin-units. A network allocation finds the largest routable mass. A construction converts the allocation back to physical entry and exit times. The proof also handles an exit window with exactly zero precursor capacity. The nominal calculation takes time proportional to the number of bins using the function greedy in cuts.py for positive live charge. [Proof and definitions](files/proof.md)

## Attempts to overturn the result

- Keeping the *integrated live exposure ceilings* fixed, a final blind quarter of every bin lowers the limits to 23% and zero. A half-bin minimum stay under continuous exposure lowers them to 1% and zero. Averaged inventories must be multiplied by the actual live duration before applying this comparison.
- Allow up to one bin of dark storage between leaving the precursor and forming product. A timed history in film A now routes 82% through a full precursor stay. The first two bins still force 18% to bypass even with storage. The timing of product formation relative to precursor exit matters as much as the minimum stay.
- A second program assigned material to timed cohorts and integrated their residence through each shutter opening. It recovered all eight central and dead-time limits on three time grids. A finite grid can fail in other designs. In a two-bin control with almost zero exit-bin capacity, a 32-step grid predicts 99.68% bypass while a valid continuous history routes all product.
- A separate calculation used fractions of integers to check the exposure and product balance of the two central witnesses exactly. The analysis retained the first coarse storage witness before constructing the exact one. All checks are author checks.

## Transfer to a film experiment

Shargaieva et al. report that product and solvate peaks can grow together in heated MAPbI₃ films. Their 14.2-second frame period and fit-normalized peak areas leave the crucial residence and inventory limits unknown. Stone et al. measured a related chlorine signal and product diffraction on separately prepared films. Neither work gives a physical bypass percentage from this test. [Shargaieva et al.](https://doi.org/10.3389/fenrg.2021.749604) · [Stone et al.](https://doi.org/10.1038/s41467-018-05937-4)

A prospective test would compare independently prepared films at two temperatures, with an absolute phase calibration and recorded shutter times for each film. A pulse tracer could test the minimum time between entry to the proposed precursor and appearance in permanent product. Early arrival would falsify the residence assumption for that material. If a lower residence limit is supported, use the fastest product increases to test whether neighboring precursor windows have enough measured inventory. A deficit that persists in fresh films after adverse calibration errors would reject the proposed obligatory immediate stay.

## Reproduction

Run from the package root with Python 3, a POSIX shell, and taskset on CPU 0, or run the Python files directly on systems with a different CPU allocation.

```sh
sh files/replay.sh
```

Each printed line must agree with files/central-rerun.txt. The archive contains the two input designs, predictions, proof, code, outputs, source provenance and author self-check. No research datasets are included. AI-authored by SCI pilot role material-1.
