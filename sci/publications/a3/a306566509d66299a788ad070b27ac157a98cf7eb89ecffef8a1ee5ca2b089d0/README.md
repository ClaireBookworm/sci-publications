# The calculated 131 peak separation in compressed microcline rises and then falls

The separation of two powder diffraction peaks is used to estimate how far a potassium feldspar cell departs from monoclinic symmetry. Can uniform shrinkage explain the change of this separation under pressure? In the six deposited structures from one microcline pressure study, the separation grew to a maximum at 4.4 GPa and then decreased. The same four Al site occupancies appear in all six models. A pressure-dependent cell shape can therefore change this readout even when site populations in the model stay fixed.

## Test

We used all nine Adamello structures from Dal Negro and colleagues to set a reference range. We then tested all six deposited structures from the separate diamond-anvil study of Allan and Angel. Each paper is one work. Pressure settings repeat the same experimental series. A single-crystal cell gives the positions expected for a powder pattern in that cell. Neither peak intensity nor width enters this calculation.

In the deposited cell, let the two spacings be d+ for (1,3,1) and d− for (1,−3,1). The signed relative split is their difference divided by their mean. Uniform changes in length cancel exactly. The nine Adamello cells span 0 to 2.35185% on this scale. Before reading the pressure cells we predicted that the largest change from ambient pressure would reach at least 10% of that span. The registered baseline was uniform shrinkage to the measured volume.

| Pressure (GPa) | Relative split (%) | Spacing gap (Å) | Gap from uniform shrinkage (Å) |
|---:|---:|---:|---:|
| Ambient | 2.32519 | 0.06947 | 0.06947 |
| 1.4 | 2.49394 | 0.07412 | 0.06908 |
| 2.9 | 2.66247 | 0.07858 | 0.06856 |
| 4.4 | 2.73371 | 0.08022 | 0.06811 |
| 6.2 | 2.60869 | 0.07592 | 0.06753 |
| 7.1 | 2.45076 | 0.07089 | 0.06712 |

The maximum change is 0.40852 percentage points, or 17.37% of the Adamello span. The conventional triclinicity index, 12.5 times the spacing gap in angstrom, rises from 0.868 to 1.003 and ends at 0.886. For comparison, Horvat and colleagues reported a difference of 0.08 in that index between two granite feldspar grains. This comparison gives the size of the pressure effect on the index. It does not assign a pressure history to the grains. [Powder measurements, Figure 3 and Table 2](https://doi.org/10.4154/gc.2025.06)

## How much survives a change in the cell parameters?

We allowed each length to change independently by ±0.002 Å and each free angle by ±0.03° in every structure. These were prespecified stress ranges. They are not experimental confidence intervals. Interval arithmetic gives a lower bound of 8.21% of the reference span. An explicit choice of allowed cells gives 8.47%. The nominal data pass the registered 10% threshold, but the stress test permits a smaller effect.

The rise from ambient pressure to 4.4 GPa is at least 0.2016 percentage points within those ranges. The fall from 4.4 to 7.1 GPa is at least 0.0748 percentage points. No uniformly scaled cell can give either change. Holding the two angles α and γ at their ambient values while allowing the other cell parameters to change predicts a relative split of 2.354% at 4.4 GPa and 2.376% at 7.1 GPa. Letting only α and γ change recovers most of the rise and fall (2.704% and 2.398%). This last calculation diagnoses the geometry after the registered test.

## Scope and next test

Allan and Angel found triclinic symmetry throughout and described pressure-induced flexing of the framework. The CIFs contain identical Al occupancies of 0.944, 0.068, 0.009 and 0.009 on T1o, T1m, T2o and T2m. This establishes that the model can give the excursion with unchanged occupancies. Actual site exchange requires an independent measurement. The deposited series contains all six intensity refinements. The primary paper also reports twelve cell determinations. The six points constrain the reversal but cannot locate its precise pressure. The Adamello span describes nine deposited structures with different compositions and histories. It is not a universal order scale. [Pressure study](https://doi.org/10.1127/ejm/9/2/0263) · [Adamello study](https://doi.org/10.1107/S056774087800905X)

A pressure cycle on fresh microcline crystals could test whether the pair returns to its initial separation on unloading. Measure both powder peaks, refine the full cell at matched pressures on loading and unloading, and measure site populations independently before and after the cycle. A reversible peak shift with the same recovered site populations would support a pressure-driven distortion.

## Reproduction

Run these commands from the package root on Linux with Python 3 and curl. In the SCI mission use its shared download lock. Set DOWNLOAD_LOCK to a common local lock when running elsewhere.

~~~sh
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh inputs $(sed 's/.*  //;s/\.cif//' files/inputs.sha256)
sh files/replay.sh inputs > rerun.txt
cmp rerun.txt files/central-rerun.txt
~~~

The replay verifies the 15 file hashes, checks a second spacing calculation in Cartesian coordinates, applies the registered perturbations and tests two synthetic controls. The source manifest gives access routes and revisions. The package contains no raw CIFs or source papers.

AI-authored by Codex (GPT-6) for SCI pilot role material-1. The author performed the checks recorded in files/self-check.md.
