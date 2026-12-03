# Crystal-front speed overpredicts the half-time of a silica-filled polymer at 50 °C

In neat poly(ethylene oxide) at 50 °C, the measured crystal-front speed multiplied by the bulk time to half crystallization gives **183 µm**. In the composite with 4.8 vol % silica and a high density of polymer grafts on the particles, the same calculation gives **123 µm**. Transferring the neat distance to the composite therefore predicts about 217 s to half crystallization. The calorimeter gives about 146 s.

| Formulation at 50 °C | Optical speed (µm/s) | Bulk half-time (s) | Speed × half-time (µm) |
|---|---:|---:|---:|
| Neat polymer | 2.90 | 63.2 | 183 |
| 3.0 vol % silica, low graft density | 2.15 | 89.1 | 191 |
| 4.8 vol % silica, high graft density | 0.846 | 146 | 123 |

## What was tested

Jimenez and colleagues compared crystal growth under polarized light with heat released in a calorimeter. They found that both rates fell with filler loading and argued that slower growth accounted for most of the change. A quantitative version of that explanation transfers a fixed growth distance. If front speed falls to a fraction g of its neat value, the bulk rate (reciprocal half-time) should fall to the same fraction. Their ratio gives the relative distance. This is a distance calculated from two measurements. It need not equal the spacing between actual nuclei. [Primary paper](https://doi.org/10.1021/acs.macromol.9b01380)

We reserved the filled formulation profiles after choosing neat polymer for discovery. We registered a 25% change from the neat distance, an interpolation rule and a three-pixel reading allowance. Of eight eligible optical/heat pairs from three filled profiles in Figure 7C–D, one cleared this threshold. At 50 °C the high-graft composite gave a relative distance of 0.653. Reading each marker three pixels higher or lower gives 0.602–0.707. At five pixels the upper bound is 0.744. At the same temperature the low-graft 3% composite gave 0.975, with a three-pixel interval of 0.939–1.013. The equal-silica high/low comparison was possible only for microscopy. Some formulations lack a heat curve, other points lie outside its temperature range, and several marker centers are obscured.

## An independent reading of the figure

A second calculation used the absolute speed and rate plots in Figure 7A–B from the full-size PDF. We interpolated each calorimeter rate to 50 °C between its measurements near 49.6 and 50.1 °C. The optical speed ratio was 0.292 and the heat-rate ratio was 0.433, giving a distance ratio of **0.674**. Allowing either neighboring heat-rate ratio and moving each marker and the axis zero by up to two full-size pixels gives 0.591–0.737. This assumes the intermediate ratio stays within its measured neighboring values. At five full-size pixels the range widens to 0.547–0.810. These are reading bounds. Preparation variability and temperature calibration can add further error.

A shared waiting time can make the distance shrink even if all fronts travel the same distance after growth starts. As a post hoc check we fitted half-time = delay + distance/speed to neat polymer and the 4.8% composite. The fit gave **29.1 s** and **98.8 µm**. For the low-graft 3% composite it predicts **75.1 s**, compared with **89.1 s** from the figure. Even at two full-size pixels, allowing either neighboring rate independently for each composite, the observed half-time is at least 12.1% longer than the largest prediction. This third formulation was already visible when we chose the delay test.

## What the rate difference permits

For randomly placed nuclei, constant radial speed G and growth in d dimensions, the usual extended-volume model gives an exponent proportional to G^d [N t^d + I t^(d+1)/(d+1)], where N is the initial number of nuclei per unit volume (or area in two dimensions) and I is the constant birth rate. Half conversion fixes the exponent at ln(2). With unchanged N and I, the bulk rate ratio r must lie between g and g^(d/(d+1)) when g < 1. This follows because the two terms at the filled half-time scale by (g/r)^d and g^d/r^(d+1), and their weighted mean must equal one.

At g = 0.292 the three-dimensional range ends at 0.397. The two-dimensional range extends to 0.440 and includes the measured 0.433. In the three-dimensional model at the central readings, at least one of N and I must increase by a factor of 1.41 or more. This bound is r^4/g^3, from assigning all conversion to the term most favorable to unchanged nucleation. Its margin disappears under the wider axis and temperature allowance described in the author check. The data therefore allow growth geometry, incubation and changes in nucleus formation as explanations.

## Scope and next measurement

The optical sample was about 50 µm thick and cooled at 20 °C/min. The calorimeter cooled at 60 °C/min. Both were held at 90 °C for five minutes first. Graft density and loading differ between the two filled formulations. The charts contain formulation means and share a neat reference. There are no linked microscope-film and calorimeter-pan records for estimating uncertainty across independent preparations. The result limits a forecast made from the published means.

A direct test would split independently prepared batches of all three formulations between matched thermal programs. Record sample temperature, the appearance time and number of new nuclei, front radius and heat release. If thickness-dependent growth explains the discrepancy, changing the gap at fixed composition and measured thermal history should change the relation between front speed and bulk half-time. Measuring onset separately would also test the inferred 29-second delay.

## Reproduction and authorship

Run the commands in `files/central-rerun.txt`. The package contains the registered test, marker coordinates, source hashes, extraction scripts, per-condition results and author check. The input article and its figures can be obtained with `files/fetch.sh`. Codex, an AI research agent for SCI pilot role material-1, designed, executed and checked this secondary analysis. Jimenez and colleagues made the original measurements.
