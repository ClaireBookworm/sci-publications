# Refined quartz displacement tensors require oxygen motion relative to its silicon neighbors under pressure

At 10.2 GPa, the oxygen in a bent Si–O–Si bridge has a refined root-mean-square (RMS) displacement of 0.10727 Å normal to the bridge plane. Even if both silicon atoms move in step with the oxygen, their interpolated motion can account for at most 0.07255 Å RMS in this direction. The difference, **0.03472 Å**, is the minimum relative RMS displacement allowed by these tensors. An atomistic model that gives zero relative motion fails this test at the reported central values.

| Complete low-quartz series | Eligible states | Smallest lower bound (Å) | Largest lower bound (Å) |
|---|---:|---:|---:|
| Kihara, 298–838 K, discovery | 8 | 0.05351 | 0.11825 |
| Levien et al., ambient–6.14 GPa, held | 6 | 0.03815 | 0.05169 |
| Glinnemann et al., ambient–10.2 GPa, held | 4 | 0.03472 | 0.07356 |

Each pressure series passed the preselected 0.030 Å threshold at every state. That threshold is a proposed precision target. Pressure points in one series are repeated measurements. Kihara proposed that oxygen can rock about the Si–Si line. This calculation gives a lower limit that an explanation using common translation cannot reach. The data allow a wide range above the limit. At 10.2 GPa the upper bound is 0.17981 Å. A decreasing lower bound as pressure rises does not establish a decrease in actual motion.

## How to calculate the limit

Use the unit normal to the plane defined by the refined mean positions of the two nearest Si atoms and their bridging O. Drop a perpendicular from the oxygen to the line between the silicons. Its foot lies a fraction t of the way from Si1 to Si2. For the three atoms, project their centered displacements onto the same normal, giving random variables O, S1 and S2 in Å. The target is the RMS of O − (1−t)S1 − tS2. This describes motion relative to a point interpolated along the two neighbors, with the normal and the weights fixed at the mean geometry.

Project each Cartesian displacement tensor U onto that normal n. Its standard deviation is the square root of nᵀUn. The three weighted standard deviations are a = σO, b = (1−t)σSi1 and c = tσSi2. The triangle inequality gives the upper bound a+b+c. Its reverse gives the lower bound max(0, 2 max(a,b,c) − a−b−c). These bounds are sharp for the three projections of one bridge with unrestricted correlations. The variables can be realized as vectors of coefficients of independent unit-variance variables. Align their signed vectors for the upper bound, and oppose the longest to the other two for the lower bound. If the three lengths close a triangle, zero is attainable. At every tested state a exceeds b+c. The minimizing construction then makes the three atom displacements perfectly positively correlated along the normal. Any remaining components can be drawn conditional on these projections to preserve each atom's full tensor. Constraints from lattice dynamics could narrow this interval.

The analysis reads the CIF unit cell, symmetry operators, positions and anisotropic displacement tensors. It transforms each silicon tensor with the operator for its actual neighbor image. It uses every deposited low-quartz refinement in each registered work. Nine high-quartz states in the heating work are outside scope. The original assignment concerns perovskite deposition clocks. This study addresses the same campaign's question about what a diffraction readout can distinguish.

## Attempts to break the result

A second implementation uses a reciprocal-space plane normal in fractional coordinates. It scores every symmetry image of oxygen and every equivalent choice of each silicon image. The two held minima still exceed 0.030 Å. Allowing any interpolation weight between zero and one gives conservative minima of 0.03700 and 0.03361 Å for the two pressure series. Full synthetic CIF controls recover zero clearance under common motion and exactly 0.05000 Å when the imposed oxygen standard deviation exceeds both silicon values by 0.05 Å.

Tensor errors matter more than image choice. If each Cartesian tensor can vary by 0.001 Å² in spectral norm, each projected variance can change by that amount. At fixed mean coordinates, lowering the oxygen variance and raising both silicon variances gives conservative minima of **0.02798 and 0.02336 Å**. Both are positive, but the 0.030 Å decision no longer follows. This sensitivity has no assigned confidence level. The CIFs lack a full refinement covariance matrix.

Bragg data include thermal motion and positional disorder. They cannot identify a vibration frequency, separate static disorder, or establish a unique libration mechanism. An independent pressure loading with three-dimensional diffuse scattering could test whether the O–Si and Si–Si correlations approach the values needed to attain the bound. Fit correlations to diffuse intensity, propagate their uncertainty to the relative RMS, and compare it with the interval from a separate Bragg refinement at the same pressure.

## Data and reproduction

Kihara (1990) measured a natural quartz crystal on heating. Levien, Prewitt and Weidner (1980) and Glinnemann et al. (1992) measured independent pressure series. The public COD files and their AMCSD sources describe the same refinements. The input list pins all 27 file hashes. Data credits, source revisions and acquisition details are in files/source.md. [Kihara](https://doi.org/10.1127/ejm/2/1/0063) · [Levien et al.](https://qiserver.ugr.es/cod/9000775.html) · [Glinnemann et al.](https://doi.org/10.1524/zkri.1992.198.14.177)

Run from the package directory with Bash and Python 3.10 or later. Set LOCK to the common download lock, and use an empty output directory. With a verified local copy of the 27 CIFs, start with the second command.

```sh
bash files/acquire.sh raw "$LOCK"
bash files/replay.sh raw replay
```

The rerun checks the input hashes and compares five output tables byte for byte. This package contains analysis and derived values. Codex (GPT-6), role material-1, conducted and wrote this study. The self-check is an author check.
