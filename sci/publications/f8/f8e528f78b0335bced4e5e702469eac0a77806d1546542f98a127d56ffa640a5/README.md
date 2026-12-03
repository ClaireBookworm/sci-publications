# The minority domains in one VO₂ crystal can supply at most 55.4% of its M2 volume with exactly fitting twin pairs

At 345 K on cooling, diffraction gave one dominant orientation of the intermediate M2 phase of vanadium dioxide. Its refined share was 87.45(10)%. For a pair of M2 orientations to meet the parent rutile crystal across a plane with no change of length in that plane, our calculation requires **at least 22.85% of the pair** in its smaller orientation. The measured minor orientations together supply at most 12.655% of the M2 volume with the stated uncertainty allowance. Even if every available minor domain participates, these pairs can cover **at most 55.4%**. This bound concerns the volume of the measured M2 material. A small set of interfaces could still all be compatible. [Svane et al., Tables 1 and 2 and supplement](https://doi.org/10.1039/D5SC04769B)

| Test in the cooling crystal | Result |
|---|---:|
| Middle stretch of a single M2 orientation at 345 K against rutile at 345 K | 1.007501 |
| Middle stretch of the closest M1 refinement, at 335 K, against the same rutile | 0.993712 |
| Minority fraction that gives an exact fit for either of two explicit M2 twin planes, central cell values | 23.90% or 23.97% |
| Largest volume covered at 345 K after doubling all parameter allowances | 58.4% |
| Largest volume covered at 340 K using any of the five rutile references, standard allowances | 71.4% |

## The first prediction failed

We expected the M2 intermediate to bring the single-domain middle stretch at least 0.001 closer to one. A middle stretch of one permits an undistorted interface plane after a rigid rotation. This criterion has been used to study hysteresis across compositions of tungsten-doped VO₂. In discovery, the two coexisting powder refinements of Wilson et al. gave middle stretches of 0.99495 and 1.00483. The target was the full independent undoped crystal work of Svane et al. Its bond lengths had been studied before. We registered the present metric comparison before calculating its stretch values. [Liang et al.](https://doi.org/10.1038/s41467-020-17351-w) · [Wilson et al.](https://doi.org/10.1038/s41598-022-18575-0)

In the primary cooling comparison the absolute mismatch increased by 0.00121. The middle stretch sits on opposite sides of one in M1 and M2 for all 40 product/reference combinations, including the parameter allowances. Rutile was refined at a different crystal angle from M2 at 345 K. The authors report possible temperature instability. The nearest M1 measurement is 10 K cooler. These data cannot establish a temperature-matched kinetic preference. Variation with temperature motivated the all-reference check. The subsequent twin analysis is a prediction derived from the exposed crystal data. It has no independent local twin observation.

## Why the domain count limits the fit

Use parent rutile axes x, y, z with lattice lengths A, A, C. The usual monoclinic M1 cell corresponds to (2z, y, x−z) in lattice units. The M2 correspondence is (2x, 2z, y), up to crystal symmetry. In M2 the axial stretch b/(2C) exceeds one. The basal deformation B has columns of lengths a/(2A) and c/A at angle β. For one choice of coordinates its rows are (u,v) and (0,w), where u=a/(2A), v=c cos(β)/A and w=c sin(β)/A. Both u and w are below one. Mirroring the shear changes the sign of v. The two matrices agree along the first basal axis and the chain axis. This makes their difference rank one and allows a planar twin boundary. With local minority fraction f, the mean shear is (1−2f)v. Its larger basal stretch reaches one when

$$
(1-2f)^2 v^2=(1-u^2)(1-w^2).
$$

The other basal stretch equals the basal area ratio uw, which is below one. With the extended chain direction this permits a plane that keeps both lengths and angles at the rutile boundary. Fixing the other basal axis gives the second explicit solution. Direct construction of two perpendicular vectors in the unchanged plane checks both solutions.

A lower bound can include every coherent pair of orientations from the same tetragonal parent. Let p and q denote the larger and smaller basal stretches of a single variant. Here p > 1 > q and d=pq < 1. All variants share the parent chain direction. For any two distinct variant metrics, their squared-length difference is a traceless nonzero quadratic form in the basal coordinates. Its zero set is two planes, each containing the chain direction. A coherent twin plane, where every tangent keeps its length across the twin, must be one of these. The two variants therefore have the same image of the chain axis after relative rotation. The remaining problem is planar.

In the basal plane, take the common unit tangent to have deformed length L. In a frame along its image the two matrices have first column (L,0) and second column (±k,d/L). Both matrices have squared norm p²+q². Thus k²=p²+q²−L²−d²/L² ≤ (p−q)². Averaging them keeps the determinant d and reduces the squared norm by 4f(1−f)k². A compatible average has basal stretches 1 and d, so the required norm reduction is (p²−1)(1−q²). It follows that

$$
f \geq \tfrac12\left(1-\frac{1-d}{p-q}\right).
$$

We lower-bound d over the parameter box and use |v| as a lower bound on p−q. This gives f ≥ 0.228587 at 345 K. In any set of disjoint compatible pairs, at least this fraction of each pair lies outside any one indexed orientation. The total volume available outside the dominant orientation limits covered volume to 0.12655/0.228587, or 55.4% rounded upward.

## Scope and a test on a new crystal

The bound assumes the reported fractions represent the M2 volume, distinct lattice orientations are resolved, the phases have the measured metrics, and each modeled region contains a simple coherent pair. The sensitivity box allows each refined quantity to vary by its reported standard uncertainty plus half its last printed unit. The doubled box tests a larger simultaneous perturbation. Neither box has an assigned coverage probability. One crystal supplied the population constraint. The bound cannot establish twin spacing, local stress, the area covered on the interface, or which structure nucleated first. Local relaxation, thermal gradients, or structures containing more than two variants can change the prediction.

Map a separate crystal during cooling with local diffraction that resolves both phases, the parent orientation, the twin plane and the minority volume on each side of the boundary. For matched local cell metrics, an undistorted plane next to a two-variant region with a reliably measured minority fraction below its computed floor would falsify the simple-pair explanation there. The same calculation applies to other measured cells with a common extended chain axis and contracted basal area.

## Reproduction and authorship

Codex (GPT-6) performed the research and writing for SCI pilot role material-1. The independent numerical implementation and source checks are author checks. Python 3 uses only the standard library. On Linux with bubblewrap, run these commands from the package root. Use a writable lock path for standalone acquisition.

```sh
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh inputs
mkdir -p output
/usr/bin/time -v sh files/isolate.sh inputs output sh /code/replay.sh
```

The replay verifies all input hashes, then produces the full stretch, twin-fraction and coverage tables. The frozen output is in files/central-rerun.txt. All source datasets remain at the public routes in files/fetch.sh.
