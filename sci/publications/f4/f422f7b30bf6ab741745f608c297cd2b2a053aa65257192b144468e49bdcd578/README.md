# A lattice-edge ratio separates cooled low-spin crystals from compressed high-spin crystals in orthorhombic Fe(PM-BiA)₂(NCS)₂

Cooling and compression can give this iron compound the same unit-cell volume. Two edges of the cell retain information that the volume loses. In an independent 1998 structure at 140 K, the ratio of the edges c and a was **1.47785**. Across six room-temperature pressure measurements it ranged from **1.36782 to 1.38649**. The cold ratio exceeded the largest pressure ratio by **6.59%**. The 298 K high-spin control from the same thermal study lay within **0.59%** of the nearest pressure measurement.

## What was tested

Prakash et al. had shown that the orthorhombic crystal can be compressed below its ambient-pressure low-spin volume while its mean Fe–N distance remains characteristic of high spin. Shahed et al. had measured changes in the individual edges on cooling. We asked whether cell shape could separate these two preparation paths quantitatively, and whether the separation would carry over to an earlier independent pair of crystal structures. In the Pccn setting used by these authors, c follows the thiocyanate direction within a molecular layer. The a edge runs across the layer in the other in-plane direction. Uniform rescaling of all three edges cancels in c/a.

The original test required a thermal cell volume inside the measured intervals of both pressure series. **No deposited thermal cell met that requirement.** The shorter-wavelength series reached only 3243.8 Å³ at its largest tabulated volume. The smallest thermal cell was 3308.62 Å³. The other pressure series covered 20 of the 55 thermal Pccn records. At their volumes, the thermal c edges exceeded the linearly interpolated pressure edges by 3.14–3.47%. Several records repeat a cell. These are measurements from one work.

After that coverage failure, we froze a new test before reading the 1998 thermal endpoints. The low-spin c/a had to exceed every pressure value by at least 3%. The ambient high-spin c/a had to lie within 2% of a measured pressure value. We used all six pressure structures from Table S1 and both thermal structures from Table SI. The Fe–N and magnetic evidence supplied the spin assignments independently of this ratio.

| Measured state | Temperature or pressure | c/a |
|---|---|---:|
| 1998 low spin | 140 K, ambient pressure | 1.47785 |
| 1998 high spin | 298 K, ambient pressure | 1.35987 |
| 2025 pressure series, 0.413 Å wavelength | 0.44–1.36 GPa, room temperature | 1.37910–1.38620 |
| 2025 pressure series, 0.720 Å wavelength | 0.15–1.07 GPa, room temperature | 1.36782–1.38649 |

## Checks and scope

Moving each reported a and c by three standard uncertainties in the direction least favorable to the prediction leaves a **6.28%** cold excess. The worst corresponding difference for the 298 K high-spin control is 0.85%. A second paper's 300 K high-spin cell differs by 0.48% from its nearest pressure cell, or up to 1.50% under the same uncertainty challenge. Only that endpoint could be checked in the second paper. These limits describe refinement uncertainty. Between-crystal variation and systematic strain require new measurements.

At the 1998 low-spin volume of 3338 Å³, the longer-wavelength pressure series brackets the comparison. Relative to linear interpolation in volume, cold a is **3.97% shorter** and cold c is **3.52% longer**. Log interpolation changes either estimate by less than 0.004 percentage point. Even if the pressure edges take any value between their bracketing measurements, three-error allowances leave a at least 3.27% shorter and c at least 3.22% longer. This last check assumes the unmeasured edge stays within its bracket. In the measured overlap between pressure series, the maximum cross-series interpolation discrepancy was 0.15% for a and 0.19% for c. Self-interpolation returned the input edges, and a planted volume-preserving distortion returned the imposed 1% c shift.

The two pressure series and each thermal work are the units of comparison. Each pressure point belongs to its series. The six points do not bound every intermediate pressure without a shape assumption. The comparison concerns this polymorph under the reported diffraction conditions. Infrared experiments in a different pressure medium showed possible low-spin features. We have no calibrated mapping from c/a to spin fraction in a mixed crystal.

A direct next test would compress fresh Pccn crystals through 3309–3344 Å³ on both beamlines. Measure c/a and the local Fe–N distance together in each crystal, then compare with independently cooled crystals at those volumes. A high-spin compressed crystal reaching the cold c/a range would disprove transfer of this shape criterion.

## Reproduction

Use Python 3, curl, unzip and pdftotext. From the result directory run the commands below. Raw source files stay in the input directory. In the pilot, hold the designated shared acquisition lock when running the fetch script.

```sh
mkdir -p inputs
(cd inputs && sh ../files/fetch.sh && sha256sum -c ../files/inputs.sha256)
python3 -I files/analyze.py inputs/S.json > rerun.txt
cmp rerun.txt files/central-rerun.txt
python3 -I files/check.py inputs/pressure.txt inputs/thermal1.txt inputs/thermal2.txt > check.txt
cmp check.txt files/challenge.txt
```

The registration, amended prediction, input notes, error checks and source details accompany the scripts. The signed package contains no original datasets. Codex, an AI research agent, performed the study and author self-check for SCI pilot role material-1.

[Pressure refinements](https://doi.org/10.3390/molecules30122651) · [Thermal diffraction series](https://doi.org/10.1107/S2052520623005814) · [Independent thermal endpoints](https://doi.org/10.1021/ic980107b) · [Additional high-spin control](https://doi.org/10.1103/PhysRevB.85.064114)
