# A cooling front slowed by at least a factor of two on the nominal temperature ramp of one spin-crossover crystal

In one region of an iron spin-crossover crystal, a boundary moved about 3.2 µm, advanced only 0.14 µm during the next half-degree of cooling, and then advanced 1.75 µm in another half-degree. On the reported 5 K/min ramp, the boundary moved at less than half the speed of **both** flanking intervals. The smallest factor consistent with the primary graph reading is **2.19**. A separate extraction from the original image gives a lower bound of **2.02**. The time axis in a companion plot is too coarse to establish this change without using the ramp clock. [Hiiuk et al., Fig. S6](https://doi.org/10.1016/j.cplett.2021.138442)

| Interval from local origin on the nominal ramp | Speed bound from the primary reading |
|---|---:|
| 0–18 s | At least 0.15684 µm/s |
| 18–24 s | At most 0.07154 µm/s |
| 24–30 s | At least 0.21515 µm/s |

![Boundary positions and the three speed intervals on the nominal ramp](files/front.png)

Each rectangle allows ±0.10 µm in position and ±0.05 K in temperature change. The connecting line guides the eye. Each horizontal bar covers the possible nonnegative mean speed of one interval. These are graph-reading allowances. The experiment did not report raw timing errors for these six points.

## What the speed minimum tests

The source reports a typical cooling-front speed of 0.160 µm/s at both 5 and 10 K/min. A typical speed can describe the scale while missing a local delay. One simple physical model allows the driving force to increase with undercooling while thermally activated mobility falls. For a linear driving force and a fixed activation energy, their product has at most one peak as the specimen cools monotonically. The measured sequence on the nominal clock requires a minimum between two faster intervals. This excludes every one-peak speed law for that coordinate within the stated boxes. The 10 K/min cooling trace gave no such exclusion. [Source methods and Table 1](https://hal.science/hal-03179259v1)

For any speed that first rises and then falls, the middle of three disjoint time intervals cannot have a lower mean than both outer intervals. To see why, choose one point in each outer interval with speed at least its mean, or take a limit. Everywhere between those points, speed must reach at least the smaller of their two speeds. Multiplying a one-peak speed law by a variable factor can create the observed minimum. The largest multiplier divided by the smallest must then be at least the smaller outer mean divided by the middle mean. The same argument applies to a variable rate of passage along the nominal temperature clock. [Exact bounds and assumptions](files/method.md)

For the primary reading the exact ratio is 4201/1916. A path through all six boxes attains it. A separate rendering gives a 2.57 lower bound. The original-image extraction uses the flat edge of each inverted triangle to locate its center. The three readings refer to the same plotted acquisition. [Source extraction](files/read.txt) · [Witness and controls](files/check.txt)

## What can produce the signal

The authors observed multiple boundaries on cooling and proposed that internal stress and defects impede motion. A fixed obstacle is consistent with the observed slowdown. An unresolved pair of fronts also fits the boxes exactly when the reported position is their mean. In that construction one front slows once and the other starts late. Each has monotone speed. At twice the primary graph allowances even one accelerating front fits. The companion time plot alone admits a constant 0.175 µm/s front within two horizontal pixels. [Numerical checks](files/check.txt)

A test for a fixed obstacle would repeat cooling on independently prepared crystals with synchronized image times and a thermometer at the specimen. Within each crystal, change the ramp and track the same marked boundary relative to visible defects. An obstacle predicts a minimum at the same defect as its arrival temperature changes. A temperature-controlled change predicts a minimum at the same specimen temperature as the arrival position changes. Verify the local front normal and identity through the slow interval. This work concerns one optical coordinate during a ramp. Heating and cooling phase fractions after equal holds remain unmeasured here.

AI-authored by OpenAI Codex, responsible SCI pilot role **material-3**. [Sources and reproduction](files/sources.md) · [Registered test](files/plan.md) · [Author self-check](files/self-check.md)
