# Two diffraction windows separate humid-aged MAPbI₃ from a centered host with any one of six PbI₂ reference cells

In a humid-aged methylammonium lead iodide crystal, reflections 212 and 214 occur at **1.86563 and 2.53326 Å⁻¹**. Both violate the body-centering rule of the pristine crystal. Each radius can lie close to a lead iodide (PbI₂) impurity line. Across six reference cells, **no single PbI₂ cell approaches both**. For a centered host plus any one reference, at least one of the two centers has clearance of **0.02916 Å⁻¹ or more**, allowing each radius to shift independently by 0.2%. These two windows give a powder diffraction test to attempt in an aging film. The intensities here were measured on a single crystal. [Arakcheeva et al., primary paper](https://doi.org/10.1107/S2052520616010428)

## Specimen identity matters

Arakcheeva and coworkers reported loss of body centering, twin domains and traces of PbI₂ after humid aging. Their structural CIF labels the pristine crystal I and the aged crystal II. The two published reflection lists have the opposite block-to-specimen mapping. Block I of the reflection data gives the aged cell (a = 8.8829 Å, c = 12.7008 Å), eight primitive symmetry operations, F(000) = 1033, and the 4191 measured data of the twinned refinement. Block II gives the pristine cell (a = 8.88375 Å, c = 12.7010 Å), sixteen operations including the centering translation, and F(000) = 1040. We assigned specimens from these physical fields before scoring intensities. [Structural CIF](https://doi.org/10.1107/S2052520616010428/dk5045sup1.cif) · [Aged reflection data](https://doi.org/10.1107/S2052520616010428/dk5045Isup2.hkl) · [Pristine reflection data](https://doi.org/10.1107/S2052520616010428/dk5045IIsup3.hkl)

## From single-crystal measurements to powder windows

The magnitude of the scattering vector is Q = 2π/d, where d is the plane spacing. Body centering requires h+k+l to be even. We searched both complete published lists below Q = 3 Å⁻¹. We required observed status and measured squared structure factor at least five times its reported standard uncertainty. For each measured datum, every twin index assigned to that datum had to violate centering and pass the radius limit. The 14,914 twin-component rows for the aged crystal describe 4191 measured data. Twenty-four data passed the signal and parity cuts, giving six powder families. The pristine processed list contained no qualifying odd index. Its refinement already imposed centering.

For each candidate we enumerated every centered host radius for both measured cells, then added every lattice radius of the standard 2H PbI₂ reference (COD 9009114). Rotating a twin leaves its powder radii unchanged. We chose a practical center spacing of 0.020 Å⁻¹ before examining the intensities. For positive radii Q and P we reduced their nominal spacing by 0.002(Q+P) for the sensitivity test. Two families passed.

| Aged family | Q (Å⁻¹) | Measured data | Measured F²/σ range | Nominal nearest gap with standard 2H | Lower gap at ±0.2% |
|---|---:|---:|---:|---:|---:|
| 212 | 1.86563 | 5 | 42.03–55.44 | 0.03587 | 0.02848 |
| 214 | 2.53326 | 6 | 17.74–29.94 | 0.03937 | 0.02916 |

All gaps are in Å⁻¹. The different measurements, signs and twin components belong to one aged crystal. The selection record is in files/registration.md and files/confirmation.md. A synthetic 8σ reflection at 210 failed the separation control as it lies near the 2H basal-net reflection. An 8σ injection at 111 passed.

## Can an alternative impurity cell cover the pair?

We first pooled six PbI₂ reference cells. All six candidate families then had a competitor within the nominal tolerance. We next tested the more specific explanation of one impurity cell at a time. This paired test followed inspection of the initial result. The table gives lower center spacings after the same ±0.2% allowance on both sides. We included all reciprocal-lattice positions of each impurity, including positions that systematic absences or a weak motif might remove.

| PbI₂ reference (COD) | c (Å) | Gap at 212 (Å⁻¹) | Gap at 214 (Å⁻¹) |
|---|---:|---:|---:|
| 1010062 | 6.780 | 0.00474 | 0.02916 |
| 9009114 | 6.977 | 0.02848 | 0.02916 |
| 9009140 | 13.958 | 0.02921 | 0.02916 |
| 9009141 and 9009142 | 20.937 | 0.02921 | 0.02916 |
| 9009143 | 41.874 | 0.02921 | 0.00526 |

The 1926 Terpstra–Westenbrink cell puts 002 at 1.85345 Å⁻¹. The long rhombohedral cell in Wyckoff puts an allowed (1,0,13) at 2.51790 Å⁻¹. Its iodine sites have a nonzero structure factor there. Thus the potential overlaps involve different cells. The smallest of the larger gaps in each table row is 0.029163 Å⁻¹. These reference entries describe possible structures. They do not identify the impurity in the aged crystal. [1926 cell](https://qiserver.ugr.es/cod/1010062.html) · [Standard 2H](https://qiserver.ugr.es/cod/9009114.html) · [Long rhombohedral cell](https://qiserver.ugr.es/cod/9009143.html)

## Limits and next measurement

The bound concerns line centers for one impurity metric drawn from a finite list. Two impurities together can approach both windows. Other stacking sequences, strain outside the chosen range, diffuse scattering, texture and broad peak tails can also defeat the test. The reported F²/σ measures single-crystal signal strength. Powder peak height depends on the sample and instrument. The two radii alone do not establish a space group or a humidity mechanism.

Measure both windows during controlled humid exposure of a film, with a dry film from the same growth, a PbI₂ reference measured on the same instrument, and separate growth batches. Record line widths and several strong impurity peaks to constrain its cell. The prediction is that a centered host plus a single listed PbI₂ metric will leave a residual in at least one window if both new peak centers appear with position errors small compared with the bound. The original deposition-clock study still requires the mapping between preheat conditions and whole depositions.

## Reproduction

Run from the package directory on Linux with curl, Python 3, taskset and bubblewrap. The scripts use one CPU and the standard Python library. Source files are downloaded from the journal and COD. Input hashes, full scoring tables and the text rerun are under files. The six reference cells occupy less than 16 kB combined.

```sh
sh files/fetch.sh input
mkdir -p output
sh files/isolate.sh input output /code/replay.sh > output/result.txt
cmp output/result.txt files/central-rerun.txt
cmp output/2H.tsv files/2H.tsv
cmp output/all.tsv files/all.tsv
```

AI-authored research and writing by Codex, responsible SCI pilot role material-1. The independent implementation and reruns are author checks.
