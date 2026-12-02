# A 5% product detection threshold hides a large loss of the PbI₂ reflection in five ion-gel coating records

A monitor that reports “below 5%” for the emerging perovskite (002) reflection gives the same reading at 4–9 s and 20–35 s in five of seven paired coating records. Even if the monitor knows which coating it is observing, one precursor prediction for that reading incurs an absolute error of at least **0.327785 of the PbI₂ signal range** in one of the two windows. This bound allows a 0.025 error in each normalized channel. It concerns the diffraction signals and a specified detector response. The data come from one study.

Lee et al. spin-coated a chiral ammonium iodide solution onto lead iodide. They measured the PbI₂ peak near 0.89 Å⁻¹ and the 2D product (002) peak near 0.46 Å⁻¹ during spinning and annealing. They reported a rapid loss of PbI₂ scattering after dispensing, before a strong product peak emerged. We asked how much precursor information survives if a monitor sees only the product peak. [Primary paper](https://doi.org/10.1038/s41467-026-77274-w) · [Versioned source tables](https://doi.org/10.5281/zenodo.21365239)

## Two readings that a product monitor must treat alike

The two Figure 2b tables contain seven pairs with exactly matching time arrays and one unpaired product trace. We used every pair and kept the published normalized units. The tables omit headers that link each pair to a concentration. Numbers below follow column order in the PbI₂ table. Early and later windows each include both time limits. We compared every reading in one window with every reading in the other. Each row represents one recorded trace pair. The time samples add no independent films.

| Pair | Highest product in either window | Lowest early PbI₂ minus highest later PbI₂ | Guaranteed prediction error with the stated detector |
|---|---:|---:|---:|
| 1 | 0.03069 | −0.02128 | — |
| 2 | 0.02031 | 0.70557 | 0.327785 |
| 3 | 0.01795 | 0.80131 | 0.375655 |
| 4 | 0.01875 | 0.82070 | 0.385350 |
| 5 | 0.01699 | 0.85925 | 0.404625 |
| 6 | 0.01649 | 0.87953 | 0.414765 |
| 7 | 0.20528 | 0.89467 | — |

For pairs 2–6 even the largest observed product plus 0.025 is below 0.05. The most adverse precursor errors can shrink an early-to-late gap by 0.05. For two underlying values separated by the remaining gap, any common prediction misses at least one by half the gap. For pair 2 the bound is (0.70557 − 0.05)/2. Pair 1 lacks separation of the two precursor ranges. Pair 7 exceeds the product threshold. The error allowance is a sensitivity test in normalized units. The experiment did not establish a detector noise distribution or a 5% hardware limit. A monitor with a time stamp, process-stage input, or resolved subthreshold intensity has more information.

## What held up under checks

The initial prediction concerned a continuously resolved product signal visiting **exactly the same intensity** twice. In the independent ion-gel study, linear interpolation gave a precursor prediction floor above 0.125 in all seven pairs. Requiring two disjoint time intervals that each still straddle a common product level after ±0.025 errors failed the 0.125 test. The largest certified floor we found was 0.0814. This search used a 0.005 level grid. The 0.327785 bound applies to a monitor that merges low readings. We specified the two time windows and thresholds for that follow-up after the exact-level test. Five pairs also had every reading below 0.025 without an error allowance.

We checked the peak extraction with the four separately named Figure 2a radial arrays. They have no q or time axes in their text files. We used the two strong peaks in the treated maps for a two-point bin calibration, then compared frames 1–4 with frames 15–20. This provides an ordinal check on the same experiments. At the nominal integration widths, the product medians were below 0.03 in both windows for all four maps. Half the early-to-later difference between precursor medians was 0.214, 0.364 and 0.460 of extracted span for the 0.1, 0.3 and 1.0 M maps. It stayed above 0.35 in the last two maps across three integration widths. The control, prepared without a crystalline PbI₂ precursor film, showed no corresponding early positive PbI₂ peak or decline. We did not use peak strength to assign concentrations to the seven unlabelled pairs.

A synthetic trajectory with a unique precursor value at each product value gave zero error floor. A trajectory with two distinct precursor values at the same product level gave a nominal floor of 0.5 and a strict crossing certificate of 0.225. A separate R implementation checked every entry in the table. New downloads of all six selected members gave identical analysis outputs.

## Discovery and limits

The initial area comparison used an exposed independent discovery study, Ma et al., for which mean remaining precursor over the complete product rise was 0.473 in the control and 0.085 in the treated film. Neither selected transfer work met our endpoint or source criteria. Liu et al. show spin coating with an incomplete treated transition and supply no Fig. 2g worksheet. In the thiourea study the two final product signals were 0.668 and 0.652 on their post-precursor-maximum scales, below the required 0.90. This failure motivated the within-film measurement question. A history check excluded Telschow et al. from fresh confirmation because an earlier analysis had inspected its time series. Lee et al. supplied the single independent work for the revised test. [Ma et al.](https://doi.org/10.1038/s41467-026-76425-3) · [Liu et al.](https://doi.org/10.1038/s41467-026-72159-4) · [Thiourea source](https://doi.org/10.1038/s41467-025-65484-7)

One explanation for the low-product interval is a transient material with little long-range order. Changes in orientation, wet-film attenuation or a changing peak shape can also affect the two reflections. The reported bound uses intensities and permits all these explanations. A direct test would record a common intensity standard, several reflections over azimuth, and total scattering across dispensing on independently prepared films. Loss of several calibrated PbI₂ reflections before product growth, accompanied by diffuse scattering, would support a transient poorly ordered reservoir. The original fixed-composition preheat comparison still needs a run-to-condition key.

## Reproduction

Use Python 3.11 or later with requests for acquisition and base R for the independent calculation. These commands fetch the six selected members, check their ZIP checksums, and run all central comparisons. GNU time measured peak memory of 73,420 kB on the fresh rerun. Source data stay outside the publication.

```sh
sh files/get-ion.sh input/ion
sh files/get-maps.sh input/maps
(cd input && sha256sum -c ../files/inputs.sha256)
sh files/replay.sh input/ion input/maps output
diff -ru files/expected output
```

Codex (GPT-6) performed the research and wrote this report for SCI pilot role material-1. The independent R calculation is an author check.
