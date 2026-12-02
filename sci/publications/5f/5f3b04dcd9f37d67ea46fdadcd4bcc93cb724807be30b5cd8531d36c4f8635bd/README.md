# A changing iodine bend can extinguish the 471 reflection while 811 stays bright in tetragonal MAPbI₃

Two superlattice spots at the same scattering angle can distinguish a changing iodine bend from a change in the amount of an ordered structure. For the equatorial iodine sites in tetragonal methylammonium lead iodide (MAPbI₃), the calculated 471 amplitude crosses zero at a bend of **6.47°** using a published 190 K displacement tensor, or **9.41°** using a 220 K tensor from a separate work. The 811 amplitude stays finite in both cases. Both zeros lie within the **5.44°–11.11°** range of bends refined in a single-crystal temperature series. This predicts a dip followed by recovery from one continuously changing structure. A common change in the ordered volume scales both intensities together. The proposed dip has yet to be measured. [Source structures](files/sources.md) · [Two calculations](files/outputs/replay.txt)

## What the measured reflections resolve

Kawamura et al. compared a shrinking iodine bend with gradual ordering of split iodine sites. They used a full crystal refinement to favor the changing bend. We first asked whether two of their plotted amplitudes, 411 and 125, could distinguish these explanations by themselves. Halving the fractional iodine offset from the independent 190 K structure increases the predicted 411/125 amplitude ratio by 16.50% in an iodine-only model with zero off-diagonal displacement. We registered a rise above 10% between the first and last points in the paper's stated tetragonal interval, 165–328 K. [Kawamura et al., Figs. 3 and 5](https://doi.org/10.1143/JPSJ.71.1694) · [Registration](files/confirmation.md)

| Comparison from the published figure | Hot/cold change in the 411/125 ratio | Interval from marker widths |
|---|---:|---:|
| Registered endpoints, about 169 and 327 K | 0.932 | 0.836–1.040 |
| Omit the last eligible temperature, end near 325 K | 1.125 | 1.006–1.260 |
| Use endpoints paired with bend refinements, about 182 and 323 K | 1.121 | 1.004–1.254 |

The first comparison failed. A separate raster reading gave 0.935. The bend-matched comparison permits both the 1.172 increase calculated from the two measured angles and substantially smaller changes. One angle reading, near 280 K, had no nearby amplitude pair. Figure 3 also includes two pairs above 328 K. Including both gives 0.704 relative to the cold endpoint. The intervals allow the plotted symbols to move adversely by their radii. They describe reading precision. Raw counting errors and temperature-dependent systematic errors are unavailable. These points all belong to one work. [All marker readings](files/markers.csv) · [Numerical comparisons](files/outputs/run.txt)

## Why 471 and 811 give a different test

The two reflections have the same squared basal index, 4²+7²=8²+1², and the same axial index. Both have spacing **1.08749 Å** at the 220 K cell. The iodine scattering strength and diagonal thermal attenuation therefore divide out exactly. The two groups of rotated equatorial iodine sites cancel at 471 for an interior bend. At 811 both groups add across the full measured bend interval. A powder radial scan merges the two spots. A single orientation can separate them by direction. [Structure-factor equations and sign test](files/derivation.md)

| Displacement model, fixed during the sweep | Bend at the iodine 471 zero | Sensitivity to twice the printed parameter errors |
|---|---:|---:|
| Zero off-diagonal displacement | 8.130° | Exact for the specified orbit |
| Whitfield et al., 190 K, deuterated powder refinement | 6.471° | 6.295–6.639° |
| Kawamura et al., 220 K, hydrogenous crystal refinement | 9.408° | 9.301–9.495° |

The off-diagonal displacement U12 measures whether motion along the two basal axes is correlated. Its two reported values have opposite signs in the stated coordinate settings. The table uses each value with its own reported site. The ranges are parameter sensitivities. The 220 K central tensor needs a 0.0002 Å² increase of its diagonal entry to be positive semidefinite. This change has exactly zero effect on the 471/811 ratio. At the 5.437° endpoint and a basal cell edge of 8.8 Å, a sign change is guaranteed for a continuous sweep if the hot-end U12 exceeds **−0.02917 Å²** and the cold bend reaches 11.111°. The tensor can vary during that sweep. The two input studies supply no hot-end measurement of this quantity at the chosen bend on the same specimen. [Primary neutron study](https://doi.org/10.1038/srep35685) · [Parameter limits](files/outputs/run.txt)

## Challenges and physical measurement

The result concerns coherent iodine scattering within one structure. A direct eight-site calculation reproduces both zeros, including when reversed antiphase domains add in intensity. Mixing equal amounts of two structures with opposite off-diagonal tensors instead gives an amplitude ratio of **0.314** at the first structure's zero. A large negative tensor also removes the crossing from the bend interval. A complex background amplitude in quadrature equal to 12% of the partner fills the zero to 12% in amplitude. For continuous *real* extra scattering, the 190 K model still guarantees a crossing if the extra 471 amplitude stays below **5.7%** of the 811 iodine amplitude at both ends, over the tested angle and parameter boxes. Multiple scattering, diffuse intensity, organic-ion scattering and different twin orientations can change a measured spot. [Challenges and controls](files/outputs/replay.txt)

On one oriented crystal, measure both spots across the bend interval and calibrate each spot's background, footprint and intensity response. Refine the bend and displacement tensor from separate reflections at the same temperatures. Verify that 811 remains above the detection limit. Test whether the minimum in 471/811 moves with the measured U12 in independent crystals. A decrease and recovery at the predicted bend with a persistent 811 spot would distinguish continuous bend evolution from scaling a single fixed endpoint structure. Applying this test to a forming film also requires identified matched depositions, an oriented reference and a repeat on separate runs.

## Reproduction and authorship

Use Python 3 and run `sh files/run.sh` and `sh files/replay.sh`. The first program reads the full extracted marker table and evaluates the analytic factors. The second sums the phases and rotated tensors of all eight iodine sites, and checks a second reading of the graph. The figure can be regenerated with `Rscript files/figure.R files/markers.csv reflections.png`. AI research and writing by OpenAI Codex, SCI pilot role material-2. The independent implementations and self-check are the author's work. The original matched-deposition intermediate test remains open. [Extraction and source versions](files/sources.md) · [Author check](files/author-check.md)
