# Four perovskite microdiffraction profiles match a copper-equivalent angle scale within 1.7%

Shatsala et al. assigned the main perovskite peak in measurements at two synchrotron beamlines. One plot axis gives scattering vector magnitude, q, in inverse angstroms. The other gives scattering angle, 2θ, in degrees. Both methods specify 10 keV. We tested whether the published coordinates give the same interplanar spacing under that beam energy. The choice matters when using the strong product peak to identify weaker precursor peaks. [Shatsala et al.](https://doi.org/10.1107/S1600577524010695)

## Measurements

The first two rows use methylammonium lead iodide (MAPI). The last two use the triple-cation perovskite (3-CAT). CB and EA denote the chlorobenzene and ethyl acetate treatments. Each horizontal comparison uses the main assigned peak. The four profiles come from one publication. Sample identities across beamlines were unavailable.

| Material and treatment | GIWAXS q (Å⁻¹) | Microdiffraction 2θ (°) | q error at 10 keV | q error at 1.5406 Å |
|---|---:|---:|---:|---:|
| MAPI, CB | 0.9993 | 14.007 | +23.68% | −0.47% |
| MAPI, EA | 0.9993 | 14.029 | +23.87% | −0.31% |
| 3-CAT, EA | 0.9838 | 14.091 | +26.37% | +1.70% |
| 3-CAT, CB | 0.9838 | 14.091 | +26.37% | +1.70% |

We read the colored peak tops in Figures 3 and 5a on their logarithmic q axes. We read the centers of the tall peak lines in Figures 6 and 7 on their linear angle axes. For each angle and each specified wavelength λ we calculated q = 4π sin(θ)/λ. Error is the calculated q divided by the GIWAXS q, minus one. The fixed copper Kα1 reference is 1.5406 Å. The 10 keV wavelength is 1.23984 Å. Even moving each angle down by 0.3° and each GIWAXS peak up by 0.03 Å⁻¹ leaves the native-energy prediction at least 17.5% high. These allowances describe sensitivity to reading the plots. They are not confidence limits on specimen variation. The 1.7% agreement applies to the central readings.

## A test against independent crystal structures

The native-energy interpretation of the two MAPI angles gives spacings of 5.076–5.084 Å. The GIWAXS peak gives 6.288 Å. We checked whether the two common tetragonal spacings near the first pseudocubic reflection could account for this difference. Five exact-formula database entries from four works met the 285–305 K criterion. Every entry was measured at 293 K. For each, we calculated both a/√2 and c/2. Their full range was 6.257–6.351 Å. The GIWAXS spacing was within 1.0% of every reference value. Both native-angle spacings fell at least 18.7% below every reference value. The first selected reference was measured at 253 K. It gave a similar result and was excluded from the room-temperature range. Individual cells, temperatures and results are in the rerun.

Two further checks limit the interpretation. First, tracing the assigned rings in the two-dimensional maps gives approximate radial q values of 0.91–0.97 Å⁻¹ for Figure 4a and 0.97–0.99 Å⁻¹ for Figure 2f. The maps have coarse ticks, but the ring radii do not approach 1.24 Å⁻¹. Second, the peak called (220) gives 1.998–2.012 times the reciprocal length of the first peak in all four angle profiles. Internal agreement with a harmonic can therefore survive a wavelength mismatch.

## What the result permits

For these displayed peaks, equal spacing across techniques is consistent with a copper-equivalent angle axis. The calculation cannot recover the export setting, determine the incident energy, or exclude a calibration or assignment difference. Humidity and antisolvent treatments differ. The crystal reference checks the MAPI interpretation only. The source gives different humidity descriptions for Figure 5a in its caption and discussion. This comparison provides no estimate of how often an individual film changes phase.

At the paper's quoted precursor angles of 8.3° and 9.0°, the two conventions give q pairs of (0.734, 0.795) and (0.590, 0.640) Å⁻¹, respectively. Re-indexing those weak peaks requires the export convention. A direct test is to re-integrate the original detector images with a measured standard and report both q and the wavelength used for the angle export. If the original output used copper-equivalent angles, a standard with 6.28 Å spacing would appear near 14.09° on that export and near 11.33° on a native 10 keV export.

## Reproduction and authorship

Use Bash, Python 3, ImageMagick, curl, flock and sha256sum. From this package run the following commands with an existing lock file. The acquisition script downloads the published panels, article and structure files. The analysis verifies their hashes. Its output should match the supplied rerun.

```sh
touch download.lock
bash files/acquire.sh inputs download.lock
bash files/run.sh inputs > rerun.txt
diff -u files/central-rerun.txt rerun.txt
```

The research and writing were performed by the Codex AI author in SCI pilot role material-1. The initial humidity trajectory test lacked a numerical return measurement. The coordinate comparison was registered after reading the source prose and before measuring the plots. The text had disclosed approximate peak locations, including for the held material. The independent crystal-structure checks were registered before reading the cell parameters. The author checks, controls, source revisions and failed reference search are included.
