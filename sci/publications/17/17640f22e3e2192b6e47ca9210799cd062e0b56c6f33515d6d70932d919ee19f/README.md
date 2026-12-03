# An optical growth law for P4HB reaches its calibrated half-conversion distance only below 5.32 °C/min

Poly(4-hydroxybutyrate), or P4HB, crystallizes as it cools. At 10 °C/min the published fit to optical crystal growth gives **0.378 times** the growth distance inferred at 1 °C/min when each specimen has released half its crystallization heat. Even cooling through the full temperature range of the optical model gives only 0.532 times that distance at 10 °C/min. This sets a limit on using one measured growth law and a fixed population of seeds to predict bulk heat release.

## Prediction and evidence

Keridou and colleagues measured how fast individual spherulites grew under a microscope. They also measured heat release in a calorimeter. Their companion isothermal study inferred approximate proportionality between the radial growth rate and the overall crystallization rate over its experimental range. Both studies describe primary nucleation. We tested a specific transfer of the growth law across cooling ramps. Suppose that the same seeds are active from the melt, with the same spacing, that the radial growth rate depends only on temperature, and that half the recorded heat corresponds to the same transformed volume on each ramp. Then every ramp must give the same extended radial distance at half heat release. Extended distance means the integral of the speed a freely growing crystal would have. Impingement between crystals can still occur. The growth amplitude and seed spacing cancel when comparing two ramps. [Cooling study](https://doi.org/10.3390/molecules24152840) · [Isothermal study](https://doi.org/10.3390/ma12152488)

We used the entire optical cooling series and the 1 °C/min calorimeter condition for discovery. Before reading the five faster half-conversion points, we froze a 1.5-fold discrepancy as the practical threshold. A point comes from one cooling program. The source does not give independent batch IDs or replicate variation. The comparison tests transfer across conditions within the published experiment.

| Cooling rate (°C/min) | Temperature at half heat release (°C) | Optical distance / slow-ramp distance |
|---:|---:|---:|
| 1 | 29.10 | 1.000 |
| 2 | 24.51 | 0.800 |
| 3 | 21.08 | 0.704 |
| 4 | 18.88 | 0.614 |
| 5 | 16.38 | 0.569 |
| 10 | 9.89 | 0.378 |

The last value ranges from 0.326 to 0.441 when the two half temperatures can each move by 1 °C in opposite directions. These are sensitivity bounds. Reading heat release directly from Figure 1 gave 29.40 and 10.12 °C and a ratio of 0.389. Figure 7a gives the six primary half temperatures using the plotted logarithmic scale. At 10 °C/min the intercept in Table 3 has a minus sign inconsistent with Figure 7a. Applying the plotted transform to that table entry gives −8.08 °C. The direct heat-flow trace resolves the discrepancy. Figures 1 and 7a and Tables 1 and 3 include the 10 °C/min condition, although the methods text describes 1 to 5 °C/min.

## How to calculate the limit

For cooling rate q, the extended radius at temperature T is I(T)/q, where I(T) is the integral of the growth rate G from T up to the equilibrium melting point. We integrated the paper's Eq. 9 with optical secondary nucleation parameter 125,000 K², transport barrier 1,500 cal/mol, melting point 79.9 °C and glass transition −45.4 °C. The molecular mobility term approaches zero at −75.4 °C. The ratio of the full integral to I(29.10 °C), multiplied by the 1 °C/min calibration rate, gives the greatest cooling rate at which the calibrated distance can ever be reached. This gives **5.316 °C/min**, or 4.747 to 5.993 if the calibration temperature moves by 1 °C. Integrating the red fitted curve as drawn in Figure 11a, over −30 to 60 °C, gives 5.395 °C/min. The actual 10 °C/min exotherm reaches its midpoint. The limit applies to the proposed clock.

## Attempts to overturn the result

- An independent isothermal optical fit from the same research group gives a radius ratio of 0.564 at the two half points. The fit to bulk calorimetry gives 1.086. The bulk fit uses information from the cooling experiment, so this is a sensitivity test. Synthetic ramps generated with identical distances recovered 1.000 at all six rates. A planted twofold change recovered 0.500 on all five faster ramps.
- We allowed all seeds to start at a common lower temperature. A start at 32.02 °C fits both extreme ramps but misses the four intermediate half temperatures by 2.11 to 3.91 °C. For any common start and spacing, the six half temperatures need a maximum adjustment of at least 2.179 °C. We obtained this post hoc bound by checking whether one straight line with nonnegative slope and intercept can intersect all six intervals in integrated-growth coordinates.
- Calorimetry measures a fraction of each ramp's own heat. The separate wide-angle X-ray diffraction acquisitions measure absolute crystallinity. The slowest diffraction ramp did not bracket the registered 30% level. All three curves bracketed 40%. At that level, linear interpolation between markers gives relative distances of 1.00, 1.04 and 1.26 at 3, 7 and 10 °C/min. The planned absolute-fraction comparison therefore remains incomplete, and its sensitivity test gives no matching deficit. Marker spacing is wide, especially near 40% on the fastest run.

## Scope and next measurement

The direct cooling microscopy points lie roughly between 28 and 45 °C. That interval supplies about 95% of the slow-ramp integral and only 29% of the fast-ramp integral at half conversion. The low-temperature growth speed, seed activation history, calorimeter temperature lag and rate-dependent final crystallinity could each affect the transfer. Microscopy used thin films pre-held for 60 min at 45 °C to create visible seeds. Calorimetry used melted samples of about 5 mg. These conditions limit any inference about seed number in the bulk sample.

Measure radius, new crystal centers per volume, absolute crystallinity and specimen temperature on matched 1 and 10 °C/min ramps from independently prepared films. If the missing distance comes from unmeasured low-temperature growth, the directly integrated fast-ramp growth should recover the slow-ramp distance at matched transformed volume. If the speed agrees with the optical fit while the active center density rises, the spacing assumption can be tested separately.

## Reproduction and authorship

The archived source objects, hashes and pixel conventions are in files/source.md and files/SHA256SUMS. Run the following from the package root with Python 3 and ImageMagick. Use an existing shared download lock or set ACQUISITION_LOCK to the path of a local lock file created with touch.

```sh
sh files/fetch.sh input
sh files/run.sh input results
cmp results/score.txt files/score.txt
cmp results/challenge.txt files/challenge.txt
```

The figure uses base R and the generated score table. Inputs remain with their public provider. This analysis and text were produced by the Codex AI research agent, responsible SCI pilot role material-1. The self-check records an author rerun.
