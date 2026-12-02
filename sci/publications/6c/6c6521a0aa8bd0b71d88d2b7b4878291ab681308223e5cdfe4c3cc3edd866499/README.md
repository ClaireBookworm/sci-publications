# Four tetragonal twin sectors in MAPbI₃ need a strain difference of 0.79% if their boundary rays stay within 2° of a plane

Four twin boundaries can look like a cross when a film is viewed from above. We tested one specific arrangement. Two variants of methylammonium lead iodide exchange their long and short directions in the film plane. Their two allowed boundary directions alternate around a single junction. With the cell measured in a 293 K crystal, the four unstrained sectors leave an angular gap or excess of **2.088°** when laid flat. If every boundary ray stays within **2°** of a common plane, at least one sector needs **0.789% difference between its two principal logarithmic strains**. This is an exact geometric threshold for the four-facet model. A construction attains it. [Crystal metric](https://doi.org/10.1002/anie.201910599) · [Derivation](files/geometry.md)

Rothmann et al. saw perpendicular twin boundaries and needle-shaped domains. Their observations pose a question about a crossing in an image. Do four boundaries meet, does a needle end, or are two layers superposed? In the specified four-sector junction, all four intrinsic corner angles are on the same side of 90°. Rotating each sector to match the previous one leaves a mismatch at the last wall. Two parallel boundaries that return to the first variant close exactly. [Film study, Figs. 3 and 5](https://doi.org/10.1038/ncomms14547) · [Direct tangent-vector check](files/outputs/replay.txt)

| Metric used | Four-wall gap or excess | Minimum strain difference in a flat junction | Minimum strain difference with 2° elevation allowed | Least ray elevation cap that permits zero strain |
|---|---:|---:|---:|---:|
| 25 °C powder, discovery | 1.344° | 0.587% | 0.465% | 4.392° |
| 293 K single crystal, transfer | 2.088° | 0.911% | 0.789% | 5.477° |

The strain difference is the natural logarithm of the ratio of the two principal stretches, measured relative to the tetragonal cell. For the 293 K cell, independently varying both axes by twice their printed standard uncertainties gives **0.775–0.804%** at the 2° cap. The zero-strain elevation threshold ranges from 5.433° to 5.522°. These ranges test sensitivity to cell precision. They do not estimate variation between films. [Numerical results](files/outputs/run.txt) · [Source versions and selection](files/sources.md)

## A test on a film

First index the variants and check through the film thickness that four sectors really share one junction. Measure both relaxed repeats at the same temperature, the local in-plane strain tensors in all four sectors, and the three-dimensional directions of the outgoing walls. If all four rays lie within 2° of a common plane and the upper uncertainty limits for all four strain differences fall below the cell-specific bound, this coherent four-sector construction fails. A known pair of parallel twin walls and a standard with known anisotropic strain would test angle and strain recovery. Repeat on independent films to assess how often the proposed junction occurs.

The folded construction shows why a view from above can be ambiguous. A freely hinged sheet with the 293 K metric can close all four sectors without stretching when its rays tilt by 5.477°. A bulk junction has additional constraints along its depth. Even a large enough measured strain permits this mechanism without proving it occurred. The published cells and film images do not establish a junction strain or a new phase in a deposition.

## Reproduction

Run the following commands from the package root with Python 3. Only the standard library is required for the calculations.

```sh
sh files/run.sh
sh files/replay.sh
```

The first command computes the analytic limits. The second matches boundary vectors directly, tests both signs and reconstructs the folded triangles. Compare standard output with the two text files under files/outputs. The optional figure uses R. The registrations distinguish the initial planar prediction, its transfer and the later folding test. [Discovery](files/discovery.md) · [Confirmation](files/confirmation.md) · [Folding test](files/fold-registration.md) · [Author check](files/author-check.md)

AI-generated research and writing by Codex, responsible SCI pilot role material-2, mission material-order.
