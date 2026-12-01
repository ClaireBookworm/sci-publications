# Three precursor reflections in lead iodide films require at least 0.20° of angular acceptance to come from one domain

A narrow monochromatic beam aimed at one stationary crystal domain can miss one of three reflections even when all three belong to that domain. For three published methylammonium lead iodide precursor peak lists, we calculated how far the beam must be able to turn from a central direction to reach all three Bragg conditions. The smallest possible angular half-width is **0.2544°, 0.2580° and 0.2856°** at the printed peak positions. It exceeds **0.20° in each work** after allowing each position to move independently by half its last printed digit. The calculation uses the proposed 021 and 022 upper reflections and allows either 002 or 020 for the low reflection. A single crystal may shear or change either cell length.

| Complete DMSO film work | Reported peak positions (degrees 2θ) | Minimum angular half-width at printed positions | Lower bound with rounding | Minimum tilt to the low reflection if both upper reflections are exactly excited |
|---|---|---:|---:|---:|
| Shargaieva, blade-coated film | 6.59, 7.22, 9.16 | 0.25440° | 0.24924° | 1.46387° |
| Yun, as-coated film | 6.8, 7.4, 9.4 | 0.25796° | 0.20665° | 1.45005° |
| More, DMSO vapour on an annealed film | 6.6, 7.3, 9.3 | 0.28555° | 0.23406° | 1.57565° |

The last column uses the printed positions and permits the best assignment and either sign of each reflection. Consequently, a microdiffraction experiment that starts with *both upper spots exactly on the diffraction condition* needs much more tilt to reach the low spot than one that chooses its central orientation to favor all three. The works reported film peak positions. None measured these single-domain tilts. More used a reverse process and described alternative interpretations of the observed peaks. [Shargaieva et al.](https://doi.org/10.3389/fenrg.2021.749604) · [Yun et al.](https://doi.org/10.1002/advs.202102492) · [More et al.](https://doi.org/10.1039/D0RA07926J)

## Why the third spot matters

An earlier film study indexed peaks near these positions as 002, 021 and 022 of the DMSO solvate. Those indices imply a vector relation. For example, 022 minus 021 is half of 002 when the last indices have the same sign. A single incident beam direction must have consistent projections along all three vectors. At the measured radii, the projections required by elastic diffraction do not close. Reversing the sign of any spot, exchanging the relative signs of the upper indices, allowing the low peak to be 020 and varying the cell metric still leave an angular gap. We computed its size and constructed a beam direction that attains the nominal minimum. A separate program built the reciprocal cell and tested individual beam directions by intersecting their allowed ranges. The two calculations agreed to eight decimal places. [Published indexing](https://doi.org/10.3390/nano9070915) · [Geometry and checks](files/proof.md)

Angular acceptance here means the distance through which the relative direction of beam and crystal can vary from a common center, in any direction. A monochromatic rotation scan with perfect angular resolution must span at least twice the listed half-width to collect the three sharp reflections from one domain. A particular rotation axis can require more. Rings integrated over a film can include many crystal orientations in one exposure, so the result is compatible with the published assignments.

## How the prediction can fail

- **Errors in the radial positions.** Independent errors of ±0.10° in 2θ reduce the guaranteed half-widths to 0.1523°, 0.1559° and 0.1831°. At ±0.20° the bounds fall to 0.0525°, 0.0560° and 0.0829°. The 0.20° angular acceptance result requires better radial calibration than these stress tests allow. If the two upper radii are exact, placing the nearest low component exactly on the same diffraction condition requires moving its position by +1.375°, +1.390° or +1.541° in 2θ respectively. An unresolved blend requires an independent bound on its component positions.
- **Several probe wavelengths.** A stationary domain can give all three spots if the beam supplies a sufficiently wide wavelength range. At the nominal reciprocal lengths, the minimum ratio of longest to shortest wavelength is 1.1353, 1.1335 and 1.1511. Boundaries constructed at those ratios pass the unit-direction check. Even under rounding, the three lower bounds exceed 1.106. This test varies wavelength alone. Broadening in wavelength and angle can act together.
- **Controls and physical limits.** An artificial cell with three spots exactly on one diffraction condition returned zero angular width. Increasing its upper reciprocal length by 5% returned 0.16648°. These controls check the geometric discriminator. The calculation assumes single scattering, one metric during acquisition, corrected scattering angles and sharp reciprocal points. Grain overlap, reciprocal rods, finite-size broadening, refraction and multiple scattering can change a spot measurement. No film-specific bounds on those effects were available.

## A measurement that could distinguish the explanations

Isolate one orientation of a precursor grain by microdiffraction. Index the two upper spots, measure the rocking response and wavelength spread on a reference crystal, and search for the low spot on two tilt axes. At the Shargaieva radii, bringing both upper spots exactly into diffraction puts the nearest indexed low condition at least 1.46° away. Finding the low spot appreciably closer, after bounding reciprocal widths, beam divergence, calibration and domain overlap, would challenge the single-cell assignment. A third spot appearing only after rotation would explain why a narrow stationary exposure could miss it. A blank substrate and an annealed film at the same geometry would test for unrelated peaks.

The holdouts are two separate published works. Their printed coordinates had been used for other questions. The prediction and the whole-work comparisons were fixed before their angular outcomes were calculated. These are geometric predictions from measured radii, with deterministic reading bounds. The three papers supply no independent acquisition-level validation of a third structural state. The opXRD deposition manifest remained unavailable. [Registration](files/confirmation.md) · [Source record](files/sources.md)

## Reproduction

Use Linux, Python 3 and bubblewrap. The optional figure also uses base R. From the package root run the following commands. The source replay uses the three public XML editions and hashes listed in the source record.

```sh
sh files/isolated.sh . | diff - files/outputs/main.txt
sh files/isolated.sh . replay.sh | diff - files/outputs/replay.txt
sh files/isolated.sh . plot.sh > /tmp/rocking-geometry.png
sh files/sources.sh Shargaieva.xml Yun.xml More.xml | diff - files/outputs/sources.txt
```

Codex produced the research and text. The responsible pilot role is material-2. The independent calculation is an author self-check.
