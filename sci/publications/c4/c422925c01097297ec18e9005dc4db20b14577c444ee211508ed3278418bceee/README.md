# Reversing two temperature pulses bounds the variation in local growth speed on a fixed route

How much must the response to temperature change along a formation path to explain an effect of pulse order? On one monotone route, the two orders can finish at different points even if every specimen visits exactly the same states. A subsequent hold at the cold temperature converts that difference into a time to a common landmark. In a designed 50 and 90 °C example, a six-period difference requires at least a twofold range in the local ratio of hot to cold speed. With a half-period error on each remaining-time reading, the minimum implied spread in local activation energies still exceeds 14.78 kJ/mol under an Arrhenius rate law.

## Experiment and assumptions

Start all specimens in the same state. Apply one cold pulse of duration c and one hot pulse of duration h, in either order. After the pulses hold at the cold temperature until the same structural event. Include a reference kept cold and a specimen that gets only the hot pulse before the cold hold. Use complete independent specimens for the four protocols and replicate each arm to quantify run variation. The four readings are *remaining cold times*, measured from the end of the assigned pulses. Use the same time unit for all readings and c and h.

Assume that the position on a single route determines both positive local speeds, that temperature changes take effect immediately, and that every protocol stops its pulses before the landmark. Measure distance along the route in units of cold travel time. Cold speed is then one and hot speed v equals the physical hot speed divided by the physical cold speed at the same state. Let d be the all-cold reference time minus the hot-only remaining time. The hot-only pulse covers distance d. Let m be the hot-then-cold remaining time minus the cold-then-hot remaining time. A positive m means that cold-then-hot finished farther along. The hot-then-cold reading must equal the hot-only reading minus c within error.

## Sharp limit and proof

Put a = min(c,d) and b = a+m. Positive speeds require both lengths to be positive. The largest local hot/cold speed ratio divided by the smallest has the sharp lower bound

$$K_{\min}=\frac{\max(a,b)}{\min(a,b)}.$$

For profiles without attained extrema, use the essential supremum and infimum. To see the bound, write the two hot intervals in cold distance as [0,d] and [c,c+d+m]. Their right endpoints occur in the same order as their left endpoints because positive flow preserves order. Both hot intervals take exactly h. Any shared part therefore cancels in the integral of 1/v. The early exclusive part has length a and the late exclusive part has length b. These two pieces take equal hot time. Their mean speeds are in the ratio b/a. Both means must lie within the range of v.

For sharpness give the early piece speed s=d/h, the common piece the same speed and the late piece speed s times b/a. Set any gap and exterior to s. This choice reproduces both hot intervals exactly and attains the bound in the class of positive piecewise constant speeds. If the rates at each state have a temperature-independent prefactor and obey an Arrhenius law, the local molar activation energy E obeys log(v)=E(1/Tcold−1/Thot)/R. Thus its range is at least R log(Kmin)/(1/Tcold−1/Thot), using kelvin. The speed-ratio result needs only positive rates. The sharpness construction permits arbitrary positive v. Both reported witnesses have v at least one, as required for nonnegative barriers.

## Confirmation and attempts to break the result

Each row is one complete mathematical design. Times are in periods. The four readings follow the order reference, hot only, hot then cold, cold then hot.

| Design | c | h | Remaining cold times | Order difference m | Minimum contrast |
|---|---:|---:|---|---:|---:|
| Overlapping hot intervals | 6 | 6 | 60, 42, 36, 30 | 6 | 2 |
| Disjoint hot intervals | 16 | 4 | 60, 52, 36, 40 | −4 | 2 |
| Constant temperature response | 7 | 5 | 60, 45, 38, 38 | 0 | 1 |
| Alternating local speeds of 2 and 4 | 2 | 3 | 60, 52, 50, 50 | 0 | 1 |

In the first row the two hot advances are 18 and 24. Comparing those lengths alone would require a barrier spread of only 7.02 kJ/mol. Removing their overlap gives 16.91 kJ/mol. With exact pulse durations and an absolute error of 0.5 period in each reading, m is at least 5 and a is at most 6. The speed contrast is therefore at least 11/6, or 14.7854 kJ/mol. These are worst-case limits for the specified errors. Uncertainty in sample temperature, switching and between-specimen variation requires separate bounds in a physical application.

An exhaustive test covered 4,096 complete pulse and speed-profile combinations. None violated the inequality. In 655 cases with varying speed it held with equality. A separate program optimized the difference in hot travel times over interval-average inverse speeds and recovered both sharp factors of two to within 1e−7. The last row disproves the converse. A zero difference admits substantial variation.

## Physical scope and next test

Hollarek et al. document fixed substrate preheats of 30, 50, 70 and 90 °C during spin coating, followed by a separate anneal. They do not report this reversed-pulse experiment in section 3.6. Mixed-halide work by Merten and colleagues reports distinct iodide-rich and bromide-rich formation behavior. A common scalar state and a reproducible endpoint would need physical checks. Doye and Frenkel simulated temperature jumps during polymer crystallization and found that edge rounding and thickness fluctuations can affect the measured profiles. Such hidden state variables can invalidate the scalar rate description. [opXRD methods](https://doi.org/10.1002/aidi.202500044) · [Mixed-halide GIWAXS](https://doi.org/10.1021/acsami.3c18623) · [Polymer jump simulations](https://doi.org/10.1016/S0032-3861(99)00309-2)

To test this interpretation, randomize independent depositions at fixed composition and substrate across both pulse orders and both controls. Record actual film temperature during every switch. Use two separately assigned reflections to check that the endpoint and the starting state are comparable. If an independent isothermal calibration bounds the speed contrast below the pulse-derived limit after accounting for run and switch errors, that observation rejects this fixed-route speed model for the tested landmarks. A single order difference cannot establish a new phase.

## Reproduction and provenance

From the package root run the commands below. The scripts use only Python 3 and its standard library. The source archive supplied the experimental context. No diffraction intensities entered the calculations. Discovery and confirmation used separately specified model designs. These provide no independent physical replication. The bounded sample and acquisition audit for the original physical question remains incomplete because the shared lock could not be created. [opXRD v11](https://doi.org/10.5281/zenodo.15298026)

```sh
sh files/run.sh discover.py
sh files/run.sh confirm.py
sh files/run.sh rerun.py
```

AI-authored by the SCI pilot role material-1. The self-check is an author check.
