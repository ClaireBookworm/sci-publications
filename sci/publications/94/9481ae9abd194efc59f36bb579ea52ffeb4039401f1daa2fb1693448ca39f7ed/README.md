# Linear motion of neighboring bonds leaves a 0.108 eV/Å³ gap between two central lead–iodine force estimates

Can the same lead–iodine bond potential account for neutron total scattering and X-ray absorption in methylammonium lead iodide? Schuck et al. reported good agreement between the shapes of the inferred potentials. We tested a stricter prediction. Fix the neutron pair potential and match the quadratic coefficient from absorption. Even if every neighboring bond can share in the displacement by a different amount, the smallest possible cubic coefficient magnitude is **0.988 eV/Å³**. The absorption estimate is **0.880 eV/Å³**. This gap applies to the reported central values and a linear projection model. Moving all four inputs by **0.361 of their respective quoted errors** in favorable directions admits a common solution. The data therefore allow the two probes to agree within their printed errors. [Schuck et al., Table 1, Fig. 11 and Table S4](https://arxiv.org/abs/2112.00502v1)

## What changes when neighbors can move

The Morse potential describes the energy cost of stretching a bond. Its depth D sets an energy scale, and its inverse length α sets how fast the energy changes with displacement. Write the effective energy of the selected bond and its neighbors as Kx²/2 − gx³ plus higher powers of the selected bond extension x. K measures stiffness. The positive magnitude g measures the leading difference between stretching and compressing. The units of K and g are eV/Å² and eV/Å³. The table fixes K at the absorption estimate of 1.315 eV/Å² and asks which g values a choice of pair potential permits.

| Source of pair parameters | D (eV) | α (Å⁻¹) | Allowed g (eV/Å³) |
|---|---:|---:|---:|
| Neutron estimate with corrected depth, as quoted by Schuck et al. | 0.201 | 1.72 | 0.988–1.058 |
| Earlier neutron depth, sensitivity check | 0.176 | 1.72 | 0.775–1.016 |
| Absorption study's fitted pair | 0.235 | 1.57 | 0.864–0.955 |

The depth correction changes the conclusion at the central values. Conversely, holding g at 0.880 and fixing the corrected neutron pair requires K of at least **1.509 eV/Å²**. The published mass-dependent neighbor geometry gives K = 1.312 and g = 0.876 for the absorption study's own fitted pair. Repeating that calculation for its chloride and mixed powders also recovers the supplement's coefficients to rounding. These controls use results from one work. [Replayed results](files/outputs/central-rerun.txt)

## A sharp test for a common bond potential

Assume that each term in the energy sum is one identical Morse bond at its own minimum. The selected bond extends by x and neighbor j extends by cⱼx. The coefficients cⱼ can have either sign and any magnitude. No number of neighbors is specified. Expanding D[1 − exp(−αx)]² through third order gives

    S = K/(2Dα²) − 1 = Σ cⱼ²
    T = g/(Dα³) − 1 = Σ cⱼ³.

Thus S ≥ 0 and |T| ≤ S^(3/2), since each |cⱼ| is at most √S. These conditions are sufficient as well. A single neighbor reaches either endpoint with c = ±√S. With two neighbors, take c₁ = −√S cos θ and c₂ = √S sin θ. The cubic sum varies continuously between the endpoints as θ runs from zero to π/2 while the quadratic sum stays fixed. At the corrected neutron values, S = 0.10571 and T = −0.13960. The allowed magnitude of T is only 0.03437. The same test can be applied to other effective pair fits with the specified energy and displacement convention.

## How much precision would distinguish the estimates?

We allowed K, g, D and α to change independently by a common multiple of their respective printed errors, 0.003, 0.02, 0.017 and 0.06 in the units given above. Until the first feasible point, increasing K and g and decreasing D and α increases S and reduces the deficit −T. This corner gives the earliest contact with the allowed interval. At multiplier 0.360909 the inputs are K = 1.316083, g = 0.887218, D = 0.194865 and α = 1.698345. An error box with half the printed errors already includes feasible solutions. This is a deterministic sensitivity calculation. The joint uncertainty and correlations of the fits are unknown.

Two physical assumptions matter. First, if an experiment averages the *energies* of different local geometries with the same central extension, sums of squares and cubes become population averages. If every neighbor moves by at most |x|, the weaker sharp inequality |T| ≤ S holds for S ≤ 1. A fully occupied unit displacement in a fraction S of the population reaches its boundary. Even this model leaves a central gap of **0.03466 eV/Å³**. Removing the displacement cap admits an exact solution. In 6.06% of environments one neighbor moves by −1.321x, and the rest have no moving neighbors. The ratio 1.321 is the least possible maximum |c| because |T| ≤ max|c| S. An experimental average of spectra or a thermal free energy can require a different model.

Second, curvature changes the third-order energy without changing the second-order coefficient. One neighbor with extension −0.32514x − (0.27833 Å⁻¹)x² reproduces both central absorption values with the corrected neutron pair. This is a constructed displacement path. Measuring a similar curvature in a real crystal would give it a physical interpretation. Different pair potentials, bond prestress, changing environments and differences between the effective coordinates of the two probes also remain possible.

## Physical test and reproduction

Measure absorption and total scattering on independently prepared powders over the same orthorhombic temperature range. Retain the joint fit uncertainties for K, g, D and α. Test whether the joint region intersects |T| ≤ S^(3/2). In constrained-displacement calculations, measure each neighbor length on both sides of x = 0. The even part of that response tests the linear-motion assumption directly. This work gives a precision target for such a comparison. It identifies no transient phase and includes no new film deposition or independent powder confirmation.

Run the following from the package root. The first command uses Python's standard library and a Linux isolation wrapper on one CPU. The optional second command checks the reported input passages in the versioned public PDF. The direct-energy check uses 65-digit decimal arithmetic on 64 held-out generated potentials, both signs at equality and injected out-of-range cubic terms. These are computational controls. [Source ledger](files/sources.md) · [Registration](files/registration.md)

```sh
sh files/reproduce.sh
sh files/source-check.sh /path/to/2112.00502v1.pdf
```

AI research and writing by Codex, responsible pilot role material-2. [Author self-check](files/author-check.md)
