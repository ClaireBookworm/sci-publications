# A bromine-sensitive CsPbBr3 reflection transfers between two structures, but its powder window admits a second line

A neutron reflection could help track when the bromine sublattice orders during CsPbBr3 growth. We selected a reflection from one published structure and tested it in a separate crystal refinement. At the selected index, bromine supplies 96.7% of the sum of the unsigned element amplitudes in the held static model. The same reflection supplies only 70.8% of the calculated powder intensity in a window of ±0.020 Å⁻¹ in that model.

## Prediction and test

We used natural-isotope coherent neutron lengths and summed the complex scattering amplitude for each element over its occupied sites. The Br share is |F_Br| divided by the sum of the three element magnitudes. Interference matters when these amplitudes are added to give intensity. This share measures element selectivity and is distinct from an intensity fraction.

In the Rodová Pbnm model we examined every orthorhombic reflection with 0 < Q ≤ 3 Å⁻¹ which breaks a cubic parent translation. Here Q is 2π divided by plane spacing. A parent reflection requires even l and equal parity of h and k in this setting. Among reflections with at least 90% Br share, 105 had the greatest squared amplitude. We froze that index, the 90% criterion and a minimum held squared amplitude equal to one quarter of the discovery value. In the standard Pnma setting the index is 051. The tests used whole deposited CsPbBr3 structures grouped by source work.

| Model | Q (Å⁻¹) | Br share | Squared amplitude (fm²) |
|---|---:|---:|---:|
| Rodová static, discovery | 2.77918 | 95.56% | 939.94 |
| Stoumpos static, held | 2.78464 | 96.70% | 838.82 |
| Stoumpos, isotropic displacement | 2.78464 | 96.93% | 542.83 |
| Stoumpos, directional displacement | 2.78464 | 95.91% | 383.27 |

Directional motion cuts the held intensity by more than half, while the Br share and intensity still pass their frozen thresholds. The static Pb contribution cancels. With the cell fixed, moving every free fractional coordinate by up to three of its printed standard uncertainties still gives at least 96.29% Br share in the static model. This deterministic bound uses the triangle inequality on each site phase. It permits correlated displacements. Each cubic deposit, tiled in the larger cell, gives amplitude below 10⁻⁶ fm at 105. Shifting one tiled Br site by 0.02 of the long axis gives 4.20 fm, and a parent-allowed reflection gives 140.84 fm.

## Powder resolution changes the interpretation

We summed static |F|² times reflection multiplicity for ideal sharp lines in a rectangular window. In discovery the ±0.020 Å⁻¹ window contains only 105. In the held structure, reflection 231 (Pbnm) lies 0.019664 Å⁻¹ above 105, just inside the same window. It carries 29.2% of the summed weight. In discovery the separation is 0.021531 Å⁻¹. A window that isolates the target in one refinement can therefore mix the two in another. These separations are distances between ideal line centers. A measured powder profile also depends on peak width, texture, background and other phases.

## Scope and next experiment

The two orthorhombic refinements permit a prediction of element contrast at one reciprocal-lattice point. They give no independent estimate of deposition-to-deposition variation. Cubic extinction follows from the assumed average translations and permits local disorder and diffuse scattering. These data provide neither an observed neutron intensity at 051 nor a precursor time course.

Measure 051 and the nearby 312 (Pnma) separately on independently grown crystals during a temperature cycle. Compare their intensities to Br coordinates and thermal tensors refined from other reflections at each temperature. Agreement after normalization to a parent reflection would test whether the selected line tracks Br order as the temperature changes. A failure after correcting thermal motion would limit its use as a clock.

## Reproduction

The public source records, license, versions, experimental methods and citations are in files/source.md. The four CIFs are downloaded separately. The scripts require Python 3, curl, util-linux, coreutils and bubblewrap on Linux. Run from this directory.

```sh
mkdir -p input output
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input 1533062 1533063 4510745 1530681
flock analysis.lock /usr/bin/time -v sh files/isolate.sh input output sh /code/replay.sh
for f in checks.txt 1533062.csv 4510745.csv; do cmp "files/$f" "output/$f"; done
```

OpenAI Codex (GPT-6) conducted the study, wrote the report and performed the author check. The responsible pilot role is material-1.
