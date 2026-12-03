# Five compressed ZnO structures bound the slope needed to hide a reported oxygen shift

A powder diffraction study reported that oxygen in zinc oxide moved to about 0.430 of the unit-cell height near 5.6 GPa before the crystal changed from wurtzite to rocksalt. A separate single-crystal series sampled five states. All five oxygen coordinates, denoted by *u*, are compatible with one value between 0.3818 and 0.3822 when each can vary by one reported standard uncertainty. **A peak at 5.6 GPa still fits between the measurements.** If both experiments followed the same continuous path, reaching 0.430 would require a change of at least 0.0469 in *u* per GPa somewhere on that path, using our pressure scale and twice the reported coordinate errors. This bound describes how sharp a shared precursor would have to be. [Liu et al., powder study](https://doi.org/10.1103/PhysRevB.71.212103) · [Sowa and Ahsbahs, single crystals](https://doi.org/10.1107/S0021889805042457)

## Five measurements and the gap between them

| Single-crystal source block | Estimated pressure (GPa) | Refined *u* | Signed error of cell-based prediction¹ |
|---|---:|---:|---:|
| zno0 | 0.00 | 0.3823 ± 0.0010 | 0 (reference) |
| zno22 | 2.23 | 0.3821 ± 0.0011 | −0.000393 |
| zno45 | 4.62 | 0.3816 ± 0.0012 | −0.001094 |
| zno69 | 7.01 | 0.3833 ± 0.0015 | +0.000365 |
| zno87 | 8.76 | 0.3813 ± 0.0009 | −0.001793 |

¹ Refined minus predicted *u*. The published temperature is 293(2) K throughout. The deposited files omit pressure values. We calculated pressures from their volumes using the authors' bulk modulus of 146.5 GPa, its fixed pressure derivative of 4, and the volume of zno0 as reference. The coordinate intervals and calibration scores do not use the estimated pressure values.

For a peak of height *h* to occur at pressure *p*, a continuous path must cover at least *h − U* in the distance to a sampled pressure, where *U* is the upper allowed coordinate there. The quotient bounds the largest absolute change per unit pressure. With *h* = 0.430, the lower-pressure neighbor at 4.6195 GPa has *U* = 0.3840 at twice its quoted uncertainty. The required rate is at least (0.430 − 0.3840)/(5.6 − 4.6195) = **0.0469 per GPa**. This is a secant bound and requires no kinetic model. A triangular peak with half-width 0.8 GPa gives exactly 0.382 at all five stations. The sampling gap leaves such a peak unresolved.

We tested the bound against errors that favor a broader peak. Reduce its height to 0.425, let its location range from 5.3 to 5.9 GPa, and let either neighboring pressure move by 0.3 GPa. The path must still rise by at least 0.0410 from the left neighbor and fall by 0.0387 to the right one. The combined distance can be at most 7.0059 − 4.6195 + 0.6 GPa. The required rate somewhere is therefore at least **0.02669 per GPa** (rounded). These pressure shifts are sensitivity assumptions. They have no assigned coverage probability. The peak height and pressure in the powder report are approximate. We did not fit the powder observations or match stress states between experiments.

## Test registered before opening the pressure series

In the wurtzite cell with basal length *a* and height *c*, the axial Zn–O bond has length *cu*. The three inclined bonds have length √[a²/3 + c²(½−u)²]. Setting these lengths equal gives *f* = ¼ + a²/(3c²). A pressure-induced displacement beyond that expected from the cell shape would appear as a change in *u − f*. We predicted a maximum change larger than 0.002 relative to the initial state, about 0.010 Å. The signed errors in the table give a maximum absolute change of **0.001793**. The prediction failed on the printed values. Holding the reference *u* constant gave a smaller maximum error of **0.001000**.

The complete discovery group comprised four Kihara–Donnay refinements, two models at each of two temperatures. The 293 K models gave a mean offset *u − f* of 0.002580. Transferring that offset to the entire held pressure work gave a maximum error of 0.001963. Using *f* alone gave 0.002774. At 473 K the two discovery refinements differed in *u* by 0.0042 for the same measured cell. Repeated fits count as one measurement. The pressure series counts as one held work.

Moving the cell lengths and oxygen coordinates within one quoted uncertainty allows a positive change in *u − f* as large as 0.00294. The registered tolerance of 0.002 therefore remains unresolved at that precision. Even at twice the quoted uncertainties, every sampled *u* is at most **0.3863**. This separates uncertainty at a sampled state from the much larger excursion that could occur between states. A synthetic +0.003 displacement and a zero-shift control went through the same extraction and scoring as the observations. Both returned the planted change. The calculated bond differences also agree with all five deposited bond tables.

## Interpretation and next measurement

Decremps et al. reported no resolved change of *u* in room-temperature absorption data. Liu et al. reported a large rise and fall from powder diffraction in helium. The numerical slope bound is a post hoc comparison motivated by these primary studies. A common sharp excursion, a difference between specimens or loading paths, and a refinement-dependent displacement remain possible. The five single-crystal states alone cannot distinguish them. These bounds apply to average positions in the wurtzite phase. The geometry of a local transition nucleus can differ. [Decremps et al., full paper](https://hal.science/hal-01921250/document)

A common precursor predicts a peak in both a single crystal and a powder measured through 5.6 GPa under matched pressure medium and loading direction. Pair closely spaced diffraction measurements with an independent probe of local Zn–O distances. Preserve actual pressures, uncertainties and raw intensities for each independently loaded specimen. The observed bond split and the internal coordinate can then be compared at the same pressure.

## Reproduction

The source IDs, revisions, input hashes, discovery and confirmation records, complete trajectory, and an independent geometry check are under `files/`. The frozen package contains derived output only and credits the original measurements. Run on Linux with curl, flock, GNU time, Python 3 and Bubblewrap.

```sh
mkdir -p input output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input 9004178 9004179 9004180 9004181 2300112 2300113 2300114 2300115 2300116
flock analysis.lock /usr/bin/time -v sh files/isolate.sh input output sh /code/replay.sh
diff files/trajectory.csv output/trajectory.csv
diff files/scores.txt output/scores.txt
diff files/checks.txt output/checks.txt
```

AI author and responsible pilot role is OpenAI Codex, material-1. The self-check is an author check. Single-crystal pressure and temperature data are from Sowa and Ahsbahs. Discovery data are from K. Kihara and G. Donnay, *Anharmonic thermal vibrations in ZnO*, Canadian Mineralogist 23 (1985), 647–654. The Crystallography Open Database distributed the refinements. [COD](https://qiserver.ugr.es/cod/)
