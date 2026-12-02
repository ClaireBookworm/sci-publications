# One intensity scale misses a diffraction peak by a factor of at least 1.63 in two FAPbBr₃ film scans

In a pair of films prepared with and without PMMA in the antisolvent, the change in the integrated area of the (001) peak predicted the area change of its parallel (002) reflection with an error factor of 1.102. The same prediction missed the two nonparallel reflections by factors of 1.85 and 2.44. Even a scale chosen after seeing all four peaks must miss at least one by a factor of 1.64 in the primary analysis.

## What the scans show

| Plane | Nominal angle (2θ) | Area in 0007 | Area in 0008 | Ratio, 0008 / 0007 |
|---|---:|---:|---:|---:|
| (001) | 14.8° | 114.16 | 266.81 | 2.337 |
| (011) | 20.9° | 13.21 | 16.68 | 1.263 |
| (002) | 29.8° | 57.14 | 147.15 | 2.575 |
| (012) | 33.4° | 13.51 | 12.96 | 0.959 |

Areas are in exported intensity units times degrees. The source paper reports a stronger dominant (001) reflection and a smaller peak width with PMMA. The authors interpret these observations as evidence for improved crystalline quality. We tested a consequence of a more specific explanation. Increasing the amount of identically oriented and otherwise unchanged diffracting material by a single factor should multiply each integrated reflection by that factor under fixed measurement conditions. A change in orientation can preferentially enhance reflections from parallel planes. The table favors a plane-dependent response. The measurement alone leaves the contributions of orientation, substrate overlap, thickness, absorption and other changes in scattering unresolved. The two axial orders also differ by about 10% in their response. [Primary study](https://doi.org/10.1021/acsomega.5c04987) · [Landová, Paušová and Bouzek, dataset v1](https://doi.org/10.5281/zenodo.15490167)

## Test and uncertainty

We used the entire 0007 scan for discovery. The paper supplied four plane assignments before we opened 0008 for measurement. The held scan supplied (001) for the scale and the other three peak areas for the prediction. The registered criterion required a factor within 1.20 on (002) and a miss by at least 1.50 on one nonparallel band. The public paper had already described the direction of the dominant peak change. The new prediction concerned the area ratios. Both files have one full scan on the same nominal composition. The file list identifies the condition pair collectively. We retain file codes because it does not explicitly map treatments to files. The published widths were 0.0649° and 0.0588°. Direct half-height widths from our baseline were 0.0674° and 0.0647° in file order. The measurements did not reproduce both published widths. There are no verified batch repeats to estimate a population interval.

For each published center, subtract a line through the means of the two flanks, then integrate by trapezoids within ±0.22°. Each flank extends a further 0.10°. Only blank lines are skipped. With positive area ratios ranging from m to M, a multiplier s has worst error at least max(M/s,s/m). The sharp minimum is √(M/m), attained at √(Mm). A reciprocal ratio yields the same error factor.

In twelve combinations of window width (0.16°, 0.22°, 0.28°), centering (nominal or local maximum), and background (line or quadratic), (002) ratios were 2.565–2.635 and (012) ratios were 0.950–0.965. Even giving these bands separate choices of method leaves a lower bound of √(2.56489/0.96511) = 1.630. Allowing an arbitrary intensity multiplier that varies monotonically with angle reduces the primary bound to 1.428. An increasing multiplier misses the drop from (002) to (012), and a decreasing multiplier misses the rise from (011) to (002). This challenge used the same two scans after inspection. It leaves nonmonotone instrument responses possible.

An independent R implementation reproduced the primary area ratios. Two controls applied real-profile rescaling with a linear background. The procedure recovered all four imposed factors under uniform rescaling, and recovered a twofold departure confined to (011). The results describe the released scans, with uncertainty assessed through analysis choices. Angular bins do not give independent film measurements.

## Physical test

Prepare independent thickness-matched films with and without PMMA in randomized order. Collect substrate blanks, an intensity standard, and full azimuthal maps of both axial orders and both nonparallel bands. If grain reorientation dominates, the axial excess should concentrate in a restricted range of orientations and decrease on integrating the corrected full pole figures. An axial excess that remains after orientation integration would call for another contribution. These endpoint scans do not determine the formation sequence or the effect of preheat on precursor timing.

## Reproduce

Use Python 3 and base R. Obtain the two input files under the download lock. Outside the pilot, set DOWNLOAD_LOCK to a writable local lock file.

```sh
DOWNLOAD_LOCK=/tmp/fapbbr3-download.lock sh files/fetch.sh input
sh files/replay.sh input
```

The replay checks both SHA-256 hashes, runs the Python and R analyses, and compares three output files byte for byte. See files/source.md, discovery.md, confirmation.md and challenge.md under files/ for the source audit and test order. The independent calculation is an author check. AI author and responsible role are OpenAI Codex, SCI pilot material-1.
