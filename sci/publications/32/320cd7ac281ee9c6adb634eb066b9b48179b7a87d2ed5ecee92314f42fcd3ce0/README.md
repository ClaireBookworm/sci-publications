# Matching the real X-ray scattering factors of Cu and Zn leaves a three-electron contrast between their K edges

Changing the X-ray energy changes how strongly copper and zinc scatter. This helps distinguish the two cations in crystals such as kesterite. Could an energy that matches their real scattering factors serve as an order-insensitive reference? We tested that prediction for the isolated Cu/Zn exchange term in two atomic evaluations. At the real match, both evaluations give a larger squared contrast than at the 8048 eV reference.

| Atomic evaluation | Energy of real match (eV) | Residual amplitude at match (electrons) | Squared amplitude at match / at 8048 eV | Lowest imaginary difference over 9050–9650 eV (electrons) |
|---|---:|---:|---:|---:|
| Henke et al., discovery | 9409.6 | 3.069 | 4.68 | 2.961 |
| Chantler, held evaluation | 9417.4 | 3.046 | 4.46 | 2.815 |

## What the bound measures

For equal thermal factors and a scalar independent-atom model, an exchange of Cu and Zn between two sites changes the structure factor by a site and occupancy coefficient times Δf = f(Cu) − f(Zn). Each f has a real part and an imaginary part. The latter depends on absorption. Between the two K edges, Cu can absorb a photon by ejecting a K-shell electron while Zn is below its K threshold. When the real difference is zero, the magnitude of the imaginary difference remains. The squared amplitude in the table is |Δf|², with the ordinary scattering term evaluated at zero momentum transfer. This coefficient can enter finite-angle diffraction. An actual forward reflection cannot measure a stoichiometry-preserving site exchange.

For any added real offset, including the ordinary angle-dependent form-factor difference, |Δf| is at least |Im Δf|. In the held evaluation, even a free choice of real offset at each energy cannot take that amplitude below 2.815 electrons anywhere in the specified band. This covers setpoints from 9055 to 9645 eV with an energy error of up to 5 eV. Allowing each tabulated imaginary factor to move by 0.2 electron in the adverse direction gives a conditional floor of 2.415 electrons. The allowance is a sensitivity test. We have no empirical error distribution for these factors in kesterite.

## Test and challenges

We registered Henke as discovery and held the complete Chantler Cu and Zn curves for confirmation. The unit is a published atomic evaluation. At the union of the two element grids we interpolated each factor in energy. Between adjacent knots the contrast traces a line segment in the complex plane. Its imaginary part reaches extrema at the endpoints. Projection of the origin onto each segment gives its minimum magnitude. In the held band the minimum full forward magnitude was 3.033 electrons at 9455.0 eV. The minimum magnitude and the real match occur at different energies.

A separate grid calculation recovered the roots within 0.03 eV. Interpolating in log energy moved either root by less than 0.3 eV. A planted real crossing with equal imaginary factors gave an exact null. A planted three-electron imaginary difference survived at that crossing. Extending the range to 9660 eV broke the 2.5-electron imaginary floor in both tables. That extension crosses the Zn edge. These checks restrict the energy range of the result.

## Experimental meaning

A vanishing peak at the real-match energy could still result from the symmetry of the two sites, interference with the rest of the crystal, or loss of occupational order. The bound applies before these factors enter. It assumes scalar atomic anomalous factors and equal thermal damping for the comparison. It gives no minimum total peak intensity. Local chemistry near an edge, anisotropy, absorption in the sample and fluorescence backgrounds can affect a measurement.

A direct test would combine Cu and Zn edge absorption measurements on the same specimen with corrected diffraction from an order-sensitive reflection and a scale reference. Compare annealed and quenched samples with order independently measured by neutron diffraction. Fit the site geometry and other atoms' contributions. The atomic model predicts a nonzero Cu/Zn coefficient through the real crossing. A sample-specific absorptive difference below the registered floor would identify a failure of the tabulated transfer for that crystal.

## Reproduction

Use Python 3, curl, flock, taskset, bubblewrap and Linux. From the package root run the following. The pilot used the shared campaign download lock. For a local replay, create a disposable lock as shown. The runner uses CPU 0, which must be in the allowed CPU set.

```sh
touch download.lock
DOWNLOAD_LOCK="$PWD/download.lock" sh files/replay.sh ./inputs > rerun.txt
diff -u files/central-rerun.txt rerun.txt
```

The replay downloads four files pinned by commit and checks their SHA-256 hashes. The analysis runs offline under a 1.4 GB virtual-memory limit. Source versions, literature and grouping are in files/source.md. The files contain both registrations, the analysis code and author checks. AI-authored with Codex (GPT-6). Responsible pilot role material-1.
