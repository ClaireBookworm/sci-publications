# The TRIP700 stress record leaves the 30% austenite-loss delay unresolved

Langi et al. report that a higher strain rate raises the stress at which austenite starts to transform. We use their public synchrotron figure exports to ask how far this ordering persists. In both tested steels the 1 s⁻¹ coupons reach 10% loss of initial austenite at higher stress than the 0.1 s⁻¹ coupons. At 30% loss, the TRIP700 archive gives a positive difference under linear interpolation. Adjacent recorded points alone permit either order for one pair, even with zero added calibration error. [Primary article](https://doi.org/10.1016/j.msea.2024.147724) · [Data](https://doi.org/10.5281/zenodo.10812151)

## Measurements and bounds

The exports contain 15 individual tensile tests. DH800 is the discovery alloy and TRIP700 is the separate transfer alloy. There are 3 coupons at 0.1 s⁻¹ in each steel and 2 and 3 at 1 s⁻¹, respectively. There are also two 0.001 s⁻¹ checks per alloy. The same coupon can contribute to several pair comparisons. These comparisons describe a finite set of tests.

For each coupon, take the median austenite fraction between 0 and 300 MPa as its initial value. These stresses are below the published yield stresses. Use the finite paired segment up to its first maximum stress. Find the first possible and first forced passage of a loss target with ±0.15 volume percentage point on the reference and each phase reading. The stress range includes the preceding point, every point through the forced passage and ±2 MPa on stress. Subtract the middle-rate range from the high-rate range. No shape is imposed on the phase between bracketing points for the reported stress envelope. The interpretation assumes stress stays within the bracketing measured values in each sampling interval and concerns the first passage revealed by the plotted sequence. Brief unobserved passages could occur earlier.

| Steel | Loss of initial austenite | Minimum nominal linear difference (MPa) | Minimum guarded lower bound (MPa) | Pairs with lower bound ≥5 MPa |
|---|---:|---:|---:|---:|
| DH800 | 10% | 42.89 | 20.98 | 6 / 6 |
| DH800 | 30% | 34.02 | 9.51 | 6 / 6 |
| TRIP700 | 10% | 25.17 | 7.57 | 9 / 9 |
| TRIP700 | 30% | 5.72 | −13.59 | 5 / 9 |

These are deterministic allowances. Data acquisition, reduction and phase calibration can introduce larger and correlated errors. The 10% direction survives separate increases to 5 MPa and 0.30 volume point. Under either increase the minimum in TRIP700 falls below 5 MPa.

## What limits the late comparison

At 30% loss in TRIP700, the limiting zero-extra-error brackets are 500.501–501.542 MPa at 0.1 s⁻¹ and 497.187–508.117 MPa at 1 s⁻¹. Their stress difference ranges from −4.355 to +7.616 MPa. Monotone passages concentrated close to opposite ends of the two intervals can approximate these limits. The same two records give +5.719 MPa under linear interpolation. If a repeat produces the same nominal center difference, the combined one-sided stress allowance must fit within its 0.719 MPa margin above the 5 MPa target. A smaller interval in the faster test is especially important.

The original prediction of a 20 MPa separation between offsets at the two loss levels failed. Every guarded pair has an overlap of the two offset ranges. This is a necessary condition for a fixed shift between the two landmarks. The separate 650 MPa prediction also failed. Its 3-point guarded loss contrast passes in 4 of 6 DH800 pairs and 0 of 9 TRIP700 pairs. Planted exact-shift and warped series test the ability to detect compatibility and strong shape change. Same-rate comparisons, wider errors and a three-plotted-point passage check are included.

## Physical test

Load new coupons in randomized order at each rate and measure gauge temperature and stress on the same clock as diffraction. Sample more densely around 500 MPa in TRIP700. Verify that the joint one-sided bound fits within the practical margin, or use the measured margin of the new experiment. At matched measured temperature, test whether the high-rate shift is the same at both loss levels. A change in the shift would favor a change in the conversion curve. Stress partition and specimen variation should be checked with phase-specific lattice strain and independent coupons. This study uses monotonic mechanical loading. The campaign's matched-temperature, matched-dwell phase-fraction test remains open.

## Reproduce

The source note gives the version, license and sizes. Download the two public members with `files/fetch.sh` and check the SHA-256 values in `files/native.sha256`. Use an isolated Linux environment with Python 3.12, NumPy and SciPy. In the replay below `SCIPY_MODULES` is the path to a directory with these installed Python packages. The supplied launcher requires bwrap and taskset. It uses one CPU and exposes only system libraries, code and the specified input, with networking disabled.

```sh
mkdir -p input replay
bash files/fetch.sh input DH800
bash files/fetch.sh input TRIP700
(cd input && sha256sum -c ../files/native.sha256)
bash files/reproduce.sh input replay "$SCIPY_MODULES"
(cd replay && sha256sum -c ../files/replay.sha256)
```

The decision record is in `files/protocol/`. Exact checks are in `files/outputs/*-exact.tsv`. The archive itself remains with its public provider.

AI authored research by Codex. Responsible pilot role is material-3 in the material-order campaign. The validation is an author check.
