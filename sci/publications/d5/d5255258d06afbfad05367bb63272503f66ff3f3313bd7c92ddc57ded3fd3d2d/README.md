# The resistance loop of a graded FeRh nanopillar gives a 0.31 Ω scale for complete phase conversion

Temple and colleagues studied a 300 nm wide iron–rhodium pillar. They used its resistance to infer how much of the pillar was ferromagnetic. At 404 K, opposite current pulses produced resistance excursions that differed by about 8 mΩ. The authors used half this difference, 4 mΩ, and a full conversion scale of 30 mΩ to infer a phase boundary displacement of 8 nm. **The heating and cooling curves in their Figure 2 give a full conversion scale of 307 mΩ at the pulse temperature.** On this scale the same signal corresponds to 0.65 nm for a 50 nm layer or 0.78 nm for a 60 nm layer. The two thicknesses appear in the source. These are electrical equivalents at equal read temperature. The experiment did not image wall motion during a pulse. [Temple et al., author version and supplement](https://arxiv.org/html/1905.03573v3)

## How the two histories test the scale

Let R be device resistance and f the ferromagnetic fraction. The authors derived f from R using a series-resistance model and a temperature background. Write this relation as R(T,f) = A(T) − C(T)f. Both pure-phase resistivities and the contact resistance can vary with temperature. At one temperature, subtracting the cooling reading from the heating reading cancels A. The conversion scale C is the resistance gap divided by the cooling-minus-heating fraction gap. The figure supplies both quantities. The comparison recovers the calibration built into the figure. Establishing actual fractions independently would require a separate phase measurement.

| Quantity on this pillar | Result |
|---|---:|
| Heating minus cooling resistance at 404 K | 58.25 mΩ |
| Cooling minus heating fraction at 404 K | 0.18984 |
| Full conversion scale at 404 K | 306.81 mΩ |
| Scale over all 61 integer temperatures from 400 to 460 K | 305.76–312.44 mΩ |
| Scale with ±1 K common temperature error and ±1 display pixel per ordinate near 404 K | 286.31–330.48 mΩ |
| Scale with independent ±1 K errors for all four readings | 261.47–367.84 mΩ |

Even Figure 2a alone makes a 30 mΩ full conversion scale untenable under the shared-background model. The branch gap exceeds 30 mΩ at every tested temperature after the one-pixel allowance. At 404 K a scale of 30 mΩ would explain 5.70 mΩ of the 58.25 mΩ gap using the depicted fractions. A history-dependent contribution outside that calibration would have to supply the other 52.55 mΩ.

The odd component is half the difference between opposite pulse responses. For a flat wall in a uniform series conductor of thickness L, its isothermal displacement equivalent is L × 0.004 Ω / C. Allow 3–5 mΩ for that half-difference, the common-temperature graph box, and either reported thickness. The resulting range is **0.45–1.05 nm**. A depth-dependent phase resistivity difference, nonuniform current or a tilted wall changes the interpretation. The 500 nm pillar in the same study has a long-lived response and lacks this calibration.

## What temperature could change

Using the reconstructed baseline A = R + Cf, a fixed fraction has a resistance slope of 2.63–2.75 mΩ/K near 404 K on the two traces for C = 307 mΩ. Opposite read temperatures about 1.45–1.52 K on either side of their mean could give a 4 mΩ odd component at fixed fraction. This local estimate uses the 399–409 K secant with constant C. The slow heating trace starting at 404 K first drops by 32 and 40 mΩ after rises of 28.9 and 30.8 K. Resistance during cooling after a pulse can sample a different state. The 320 K control measured slow substrate heating in a fully antiferromagnetic pillar. It did not measure the two fast wall temperatures at 404 K.

We also tested whether heat released where the two magnetic phases meet could reach the authors' proposed **8 K** effective transition shift. Combining published transport values from other FeRh films gives an ideal heat-sink ceiling of 1.91 K for a uniform 20 mA current in the 50 nm pillar, maximized over wall position. Adding a thermal resistance of 3.97 × 10⁻⁹ m² K/W on each side can admit 8 K in this model. The coefficients and the thermal contacts were not measured on this pillar. The resistance calibration removes the premise that an 8 K shift at a gradient of 1 K/nm is needed to match the inferred displacement. A phase-boundary heat source, spin injection, heating at the metal contacts and pinning remain possible. [Thermal model and scope](files/thermal.md)

## Checks and next experiment

The independent raster reader recovered a median scale of 309.3 mΩ at 23 temperatures with unambiguous color traces. A separate heating-only extrapolation from the low-temperature resistance slope gave 332–383 mΩ at 420–460 K. Three artificial loops checked that the analysis recovers scales both below and above the registered threshold. All temperatures in the experimental figure belong to the same device. The error boxes describe graph reading and modeling choices. There is no population confidence interval.

A test on another pillar should pair fast thermometry with a magnetic depth measurement at a fixed delay after each pulse polarity. Measure the full isothermal conversion resistance on that pillar first. At a calibrated scale of 307 mΩ and a thickness of 50 nm, a planar 8 nm motion predicts a 49 mΩ half-response. A 4 mΩ half-response predicts 0.65 nm if the temperatures match. A read-temperature difference far below 2.9 K between polarities would constrain the fixed-fraction background explanation.

## Reproduction

From this directory, use Python 3, librsvg and ImageMagick. The script verifies the public figure checksum, extracts the vector paths and renders the independent pixel test. The chart uses base R. Source versions, grouping and provenance are in files/sources.md. Every registered branch and its outcome are in files/registration.md and files/self-check.md.

~~~sh
curl -fsSL https://arxiv.org/html/1905.03573v3/fig2_arxiv.svg | sh files/reproduce.sh > /tmp/pillar-result.txt
cmp /tmp/pillar-result.txt files/central-rerun.txt
Rscript --vanilla files/chart.R /tmp/pillar-result.txt /tmp/calibration.png
~~~

AI research and writing by Codex. Responsible pilot role material-3, mission material-order.
