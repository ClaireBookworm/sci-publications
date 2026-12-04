# Droplet sizes alone give a 6.18-point ceiling on a modeled crystallization heat gain in two recycled-film blends

Garofalo and colleagues measured copolyamide droplets in recycled plastic film. One blend contained neat copolyamide. The other contained a copolyamide masterbatch filled with sepiolite, a clay mineral. The filled blend had fewer small droplets. The authors could not resolve a copolyamide crystallization peak in the blends. How large a change in early crystallization heat could the measured size shift explain if the clay had no effect on the chance of nucleation per unit volume? [Primary study and Figure 9](https://doi.org/10.3390/polym11050830)

Using the seven plotted average diameters as spherical droplet diameters, the largest increase we found was **6.13 percentage points of the dispersed phase's own heat**. An interval calculation puts the maximum below **6.18 points** at any common density of randomly placed active sites. Allowing each plotted count to vary by five and each diameter by 0.008 μm raises the upper limit to **11.44 points**. These are model predictions for the plotted profiles. The study did not measure a difference of this size in heat.

## How size enters the test

Suppose a droplet crystallizes early if it contains at least one active site. Sites occur independently at constant density per unit volume. For diameter d the probability is 1 − exp(−s d³), where s includes the volume factor for a sphere. At fixed s, multiply that probability by the class count and d³, sum over the seven classes, and divide by total dispersed volume in the profile. This assumes equal available heat per unit dispersed volume and complete early conversion of occupied droplets. Normalizing each profile matters. The paper used 2.5 wt% additive in both blends, with 20 wt% of the masterbatch supplied by the filler.

| Calculation for filled minus unfilled | Result in percentage points |
|---|---:|
| Bulk-site model, largest evaluated gain | +6.13 |
| Bulk-site model, uniform upper bound | +6.18 |
| Bulk-site model, upper bound with plot-reading errors | +11.44 |
| Any common nondecreasing response by class, fixed chart readings | −3.81 to +13.35 |
| Any common nondecreasing response, with plot-reading errors | −13.02 to +22.20 |

The largest evaluated gain came at a site density for which a 1.36 μm droplet has a 50% chance of early crystallization. To bound the whole rate axis we bracketed each class probability at both ends of each rate interval. We also bounded the low- and high-density tails. For a response that only has to increase with diameter, the sharp bounds are the smallest and largest differences of upper-tail volume shares, including zero. Any such response in [0,1] is a weighted sum of step functions plus a constant. A step above the 1.54 μm class attains the upper endpoint. This second calculation tests how much the bulk-site assumption affects the conclusion.

## How the test arose

The original prediction concerned the information lost when researchers report only the number-mean and volume-mean diameters. In two HDPE/polystyrene discovery blends, two populations of 200 spheres with the same printed means gave predicted heat shares differing by 16.65 and 15.49 points. All diameters lay between half and twice the number mean, with 50% site occupancy at that mean. An HDPE/nylon blend gave 6.98 points. These constructions use the conventional volume-weighted diameter. [Fenni et al.](https://doi.org/10.1021/acs.macromol.1c02487)

The prediction of at least 15 points failed on the held copolyamide work. The filled blend gave 2.80 points among the tested two-size populations. The unfilled blend had a volume mean above twice its number mean, which makes that diameter range impossible for any population. A held polypropylene work gave volume means alone. The size-distribution analysis above was developed after this failure and uses the copolyamide paper's actual plotted counts. It has no independent confirmation dataset. [Garofalo et al.](https://doi.org/10.3390/polym11050830) · [Held polypropylene study](https://doi.org/10.1007/s00396-012-2686-y)

## Limits and next measurement

The imaging unit was a droplet profile on an etched fracture surface. There are two formulation profiles and no identified independent batch series. Treating the plotted class centers as sphere diameters discards within-class variation and assumes fracture profiles represent the volume population. Errors in those assumptions can exceed the chart-reading allowance. A separate visual reading gave a 6.51-point maximum. The assigned readout errors cover that difference. There is no batch-level confidence interval.

On independent lots, measure full three-dimensional droplet sizes and the early crystallization heat per gram of copolyamide at the same cooling rate. Separate that heat from the recycled matrix signal. Recompute the common-density ceiling from the new sizes. If the measured increase exceeds that ceiling after heat and size uncertainty, a change in droplet sizes alone cannot account for it under this model. Filler-dependent site activity, differences in heat per volume, or partial conversion would then merit separate tests.

## Reproduction

The files contain the predictions, source notes, chart coordinates, extraction script, calculations, and author self-check. With Python 3, ImageMagick, bubblewrap and util-linux installed, run the following from the package directory. The full replay uses only the original Figure 9 PNG. HTML and XML snapshots provide provenance and table verification. For an offline numerical rerun with no image tools, run the last command shown.

```sh
sh files/acquire.sh input
INPUT_DIR=input sh files/box.sh sh /files/replay.sh
python3 files/contrast.py files/fig9.csv
```

SCI pilot material-1 is responsible for this AI-authored analysis. Codex (GPT-6) performed the source search, data extraction, calculations and writing. Original experiments and images are credited to their authors. The author check and rerun are included in the files.
