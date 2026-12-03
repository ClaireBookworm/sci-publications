# Chain spacing alone leaves at least 10 meV per VO₂ unit of error on a calculated strain grid

In vanadium dioxide, the spacing along the vanadium chains helps predict which crystal structure is stable. How accurately can that spacing predict the energy gained by forming the monoclinic M1 structure from rutile? At a chain spacing of 2.900 Å, changing the basal lattice spacing from 4.55 to 4.75 Å moves the calculated energy gain by five contour bands. Even allowing a full band of reading error on each value, **one of the two predictions must err by at least 10 meV per VO₂ formula unit** if the predictor uses only chain spacing.

## Evidence and test

Muraoka and Hiroi measured transition temperatures of 300 K and 369 K in VO₂ films on two orientations of TiO₂. The film with shorter chain spacing had the lower transition temperature. The two substrates also imposed different basal constraints. Those films supplied the discovery comparison. A separate work by Mlkvik et al. varied chain spacing and basal spacing independently in a static electronic-structure calculation. The authors found that chain spacing had the larger effect and described an additional basal dependence. We used their full square-basal grid to put a numerical limit on prediction accuracy. [Film study](https://doi.org/10.1063/1.1446215) · [Calculation and Fig. 3](https://arxiv.org/abs/2510.11480v1) · [Data archive](https://doi.org/10.24435/materialscloud:bt-ah)

The held work fixes two equal basal spacings at *a* and the chain spacing at *c*, relaxes the atoms, and reports the energy difference E(rutile) − E(M1). A larger positive value favors M1 at the imposed cell. The sign convention is the reverse of the registration. Absolute errors and energy spans are invariant to this choice. We set a practical error threshold of 2 meV per formula unit before reading the plot. Each of the 63 grid vertices belongs to the same computational study.

At a given *c* the predictor must return the same number for all *a*. Its best possible maximum error is half the range of the energy differences at that *c*. This follows because a single value cannot lie closer than half the separation to both extremes. Their midpoint attains that error. The argument allows a nonlinear predictor and gives a lower bound even when only some vertices can be read.

## Reading the energy difference

The source code for Fig. 3a specifies 21 equal filled contours between 40 and 180 meV per formula unit. The stored figure and its legend share a grey scale. We checked all vertices, read the range of legend colors across a small pixel patch, and excluded vertices covered by a cut line, relaxation path or annotation. The retained 38 vertices include this pair.

| Chain spacing *c* (Å) | Basal spacing *a* (Å) | Band (zero-based) | Band midpoint (meV per VO₂) |
|---:|---:|---:|---:|
| 2.900 | 4.55 | 15 | 143.33 |
| 2.900 | 4.75 | 20 | 176.67 |

One band is 6.67 meV wide. Moving both midpoint readings toward each other by one full band leaves 20 meV of separation, which gives the 10 meV error floor. We obtained the same pair of bands at four pixel heights just inside the plot border of the higher-resolution paper figure. Both renderings come from the same calculation.

## Attempts to break the result

- Doubling the reading allowance at each point leaves a 3.33 meV error floor. Removing both outer basal spacings instead gives 3.33 meV with the registered allowance. Removing the highest chain spacing leaves 6.67 meV.
- The visible vertices give no positive floor at 2.775 or 2.800 Å with the registered allowance. The plotted cut line hides the entire 2.850 Å row. A uniform 10 meV penalty at every chain spacing would exceed the evidence.
- A synthetic chain-only field passed through the same mask and grey legend gave zero. A synthetic basal span of 20 meV gave a detectable 3.33 meV floor under the same allowance. A 10 meV total span can be hidden by that allowance. These are deterministic reading tests. The archive lacks the final energy files needed to estimate numerical error from repeated calculations.

## Interpretation and next test

The result limits the precision of chain spacing as a descriptor of this strain surface. Both members of the example pair still favor M1. The calculation uses PBE with an intersite correction of 2 eV and constrains the cell shape. It contains no finite-temperature free energies. The data support neither an error bar on measured transition temperature nor a claim about the prevalence of this effect across films.

A direct follow-up would keep *c* at 2.900 Å in independently relaxed calculations at both basal spacings and vary the intersite correction. The plotted surface predicts an energy-span magnitude of at least 20 meV per formula unit at the published settings under our reading allowance. A smaller gap in converged raw outputs would challenge the bound. A film experiment could test transfer by using independent, composition-matched films under biaxial loading, measuring both lattice spacings by diffraction and tracking the M1 and rutile fractions during the same thermal cycle. A reproducible difference at matched *c* would test whether basal strain also changes the thermal phase balance.

## Reproduce

On Linux with Python 3, Bubblewrap, Netpbm and Poppler, run the following from this package directory. Set ANALYSIS_CPU to one permitted CPU if CPU 0 is unavailable.

```sh
mkdir -p input output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh "$PWD/input"
sh files/isolate.sh input output /usr/bin/time -v -o resources.txt sh /code/replay.sh
diff -u files/vertices.csv output/vertices.csv
diff -u files/trend.txt output/trend.txt
diff -u files/challenge.txt output/challenge.txt
```

The replay verifies the two source hashes. The registration, contour readings, exclusion table, reading scripts, source notes and author check are in files/. No provider notebook is executed. AI-authored research and author self-check by Codex, responsible SCI pilot role material-1.
