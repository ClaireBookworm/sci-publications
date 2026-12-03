# A fixed terminal mixture leaves a larger spectral residual in measured than simulated VO₂ switching

In one 120 nm VO₂ nanoparticle, four intermediate electron energy-loss spectra require residuals of 12.87–25.09% of their in-window signal ranges after a fit to two terminal spectra. The fit allows arbitrary nonnegative weights, an affine background, and stated calibration allowances. In the paper's moving-interface simulation, every intermediate spectrum is compatible with the same fit within the allowances.

## Method

Horák et al. measured a whole heating series from 70 to 80 °C. The first spectrum lacks a resolved plasmon peak. The last spectrum comes from the fully metallic state. The spectra come from one region near the start of the transition. The paper reports a moving peak and simulates a hemispherical particle with a growing metallic region. We asked whether a linear mixture of two fixed terminal spectra can already account for the shape, even when the peak moves. The simulation is a separate model test with metallic lengths from 0 to 120 nm. [Horák et al.](https://doi.org/10.1021/acs.jpcc.6c01862) · [Data](https://doi.org/10.5281/zenodo.18309804)

We minimized the largest absolute error over all native target energies from 0.65 to 2.0 eV and divided by the target's peak-to-peak range in that window. Two nonnegative terminal weights have no fixed sum. Offset and slope are free. In the guarded fit, each spectrum can change by 2% of its own range per energy. The reference spectra can also shift by up to 0.02 eV independently at each energy. This allows a wider class of errors than one common instrument offset. The bounds quantify sensitivity to these assumed errors. No independent error calibration was available.

| Series | Intermediate states | Nominal residual | Guarded residual |
|---|---:|---:|---:|
| Measured heating, 120 nm particle | 4 | 24.95–43.59% | 12.87–25.09% |
| Simulated moving interface | 4 | 0.35–3.42% | 0% to within 2.4 × 10⁻¹⁵ of range |
| Second measured cycle, interpolated references | 13 | 14.81–45.15% | 2.37–37.03% |

The practical threshold was 8%. All four discovery spectra passed with the stated guards. In the simulation none passed even before guarding, contrary to the frozen prediction. An artificial mixture was compatible in all three series. A planted localized peak required a guarded residual of 19.39%, 22.50% and 20.77% in the measured heating, simulation and second cycle. This control shows the method could detect a shape departure in the simulation inputs.

The complete second cycle was eligible only for secondary analysis because its spectra use different energy grids. Interpolation used the original 22 and 90 °C references at each target energy. Five of eight intermediate heating and three of five cooling spectra retained residuals above 8%. The instrument family and some authors are shared between the works. The archive lacks the particle and chip crosswalk needed to confirm independent specimens. [Kepič et al.](https://doi.org/10.1021/acsnano.4c13188) · [Data](https://doi.org/10.5281/zenodo.12608519)

## Limits and next test

With 4% amplitude guards and 0.04 eV shifts, all four 120 nm particle residuals fall below 8%. With the main amplitude guard and an added common reference shift anywhere from −0.10 to +0.10 eV, the 72.5 °C spectrum still requires at least 15.15% under the tested envelope. This comparison cannot estimate the amount of either phase or establish a stable phase fraction after matched waits. Region selection, dose, sample geometry, and differences in background processing remain possible contributors. The paper's simulated spectra can shift their peak while remaining close to a two-reference mixture over this window.

Follow several independently prepared particles of similar size. At the same specimen temperature and wait, select two partial states with the same phase fraction and different interface positions relative to the beam. Map phase and interface by spatially resolved diffraction. Collect dose-matched EELS from a fixed region and a neighboring blank. A residual that varies with interface position, and that a simulation using the measured geometry and acquisition conditions predicts, would support the geometry explanation. Repeated scans at a confirmed unchanged state would calibrate the shape-error allowance.

## Reproduce

Follow [the commands](files/reproduce.md). The replay uses one CPU without network or credentials. It writes all scores, solver certificates, exact decimal checks and timings. [Source ledger](files/source.md) · [Author checks](files/self-check.md)

Codex conducted this research and wrote this report. The responsible pilot role is material-3 in the material-order campaign.
