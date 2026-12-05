# The Cu budget sets a composition floor for SAXS-visible particles in 17-4 PH steel

In one published cooling run on laser-built steel, the small-angle X-ray scattering (SAXS) signal requires some visible particles to exceed **11.7 at% Cu** under a linear contrast model, even after subtracting 0.35 volume percentage points of pure-Cu-equivalent background and allowing a 40% intensity reduction. This is a lower bound on the highest particle composition. The published plot fits several assumed compositions and does not by itself calibrate a particular composition. [Primary source](https://doi.org/10.1016/j.mtla.2024.102254)

| Reading model | Lower bound on the largest Cu content |
|---|---:|
| Nominal plot | 31.94 at% |
| Registered reading and calibration allowances | 23.99 at% |
| Larger allowances | 16.83 at% |
| Larger allowances and background subtraction | 11.71 at% |

The registered 25 at% target failed. In the primary guarded model, a population at exactly 25 at% Cu can reproduce the signal with 14.74 vol% particles and 0.134 at% Cu in the matrix. An independent read gives a highest signal of 1.29982 vol% on the pure-Cu scale, compared with 1.31148 vol% from the embedded raster. It recovers both decisions. Under the larger allowances, a constant background would have to reach 0.467 volume percentage points to admit a population capped at 10 at% Cu.

## Calculation

Use atom fraction `x_i` and volume fraction `f_i` for each population of visible Cu-rich particles. Let `m` be the matrix Cu atom fraction. Assume equal atomic number density and linear Cu contrast. The model signal is `S = Σ f_i (x_i − m)²`. If all visible particles have `m ≤ x_i ≤ c`, then each squared contrast is at most `c x_i`. The total Cu atom fraction `z` therefore gives `S ≤ c z`. A Cu-free matrix and visible particles all at the cap attain the inequality when they use the full inventory.

Table 1 gives 4.15 mass% Cu, or 3.61873 at% using the reported alloy chemistry. We allow 3.8 at%. The pure-Cu plot gives an equivalent volume fraction. To get a conservative `S`, multiply its guarded fraction by `(1 − 0.038)²` and by the lower calibration factor. Divide by 0.038 to obtain the lower limit on `c`. The primary guard subtracts 0.08 volume percentage points and reduces the remaining intensity by 20%. The stress calculation uses 0.16 points and 40%. The fixed background challenge was selected after seeing the high-temperature plateau.

## Scope and next test

The result covers the complete plotted 0.03 K/s cooling record from one specimen program. It does not estimate a population mean or establish a difference after equal holds. The model assumes Cu supplies the contrast. The result can change if phase density, other elements, strain or a temperature-dependent baseline contribute appreciably. The fit assumes spherical scatterers. The paper reports Cu-rich particles from a separate local microscopy measurement, and this calculation supplies a quantitative SAXS calibration test for a future matched measurement.

Test whether the absolute Cu inventory predicts the scattering bound on independently cooled specimens. Use matched temperature and hold duration, measure sample-temperature clocks, and use at least two energies with different Cu scattering contrast. Record residual matrix Cu and observed particle compositions with a local composition assay. A chemistry-sensitive intensity above the all-particles-at-10 at% ceiling would corroborate the contrast attribution. A lower chemistry-sensitive signal alongside the original total signal would favor background or non-Cu contrast.

See the source, commands and checksum in [provenance](files/provenance.md). AI author Codex, responsible SCI pilot role material-3. [Author self-check](files/self-check.md)
