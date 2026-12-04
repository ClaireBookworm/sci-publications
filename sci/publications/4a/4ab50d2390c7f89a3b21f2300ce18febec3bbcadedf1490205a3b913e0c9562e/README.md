# Fast-heated 300M steel contracts more during a matched 840 °C hold

What happens after the dilatometer reaches its target? Taylor et al. suggested that a 300M steel coupon heated quickly to 840 °C could finish forming austenite during a one-hour hold. We tested whether two coupons from the same deposited wall had the same axial length change after their recorded temperatures settled. The published experiment heated one coupon at 0.1 °C/s and the other at 100 °C/s. [Primary study](https://doi.org/10.1007/s11661-026-08241-9) · [Data release](https://doi.org/10.5281/zenodo.17288543)

The fast coupon contracted **2.73 µm more** than the slow coupon between the early and late hold windows. The registered deterministic interval was **2.56 to 2.87 µm**. It includes the range across time blocks and a permitted length response to measured temperature. The lower bound remains 2.45 µm when both windows move. Removing a separate late linear drift from each coupon leaves 1.33 to 1.35 µm of excess contraction in the central estimates.

| Held pair | Slow contraction (µm) | Fast contraction (µm) | Fast minus slow bounded interval (µm) |
|:--|--:|--:|--:|
| 300M, 840 °C | 0.778 | 3.510 | +2.560 to +2.869 |
| C465, 982 °C | 3.588 | 3.597 | −0.352 to +0.250 |
| C465, 750 °C | 0.493 | −0.680 | −1.427 to −0.914 |

Each run contributes one coupon response. We used the whole record to locate the first time the thermocouple reached target minus 2 °C. Early and late windows are 90–150 s and 3300–3500 s after that time. Each is divided into ten equal-time blocks. We take the median temperature and length in each block, then use all early and late block combinations to bound the change. Each coupon may have its own expansion coefficient between 0 and 0.50 µm/°C. Observed apparent cooling slopes range from 0.211 to 0.223 µm/°C. These slopes provide a scale check. They can include other effects. The interval gives bounds under the stated model. One wall per alloy and one coupon per treatment cannot estimate variation across walls or provide a population confidence interval.

A simulated equal-contraction pair with a common drift and different temperatures brackets zero. A planted 1 µm difference gives a lower bound of 0.746 µm. An independent parser and exact-delay interpolation give excess contraction above 2.59 µm for both checked early-to-late times in 300M at 840 °C, even with a doubled temperature coefficient allowance. For C465 at 750 °C the bounds are below −0.73 µm at these times.

A drift common to both runs at the same hold delay cancels at exact delays. A drift common to all runs but tied to time since recording started would also need more than a monotone change in slope to produce the opposite signs at 840 and 750 °C. In both pairs, the exact fast windows occur earlier on the instrument clock than the corresponding slow windows. If a common drift slope increases everywhere, an earlier interval of equal duration must have smaller mean slope than a later interval. A decreasing slope reverses both orderings together. This falsifier does not exclude specimen-specific drift.

The two recorded 840 °C curves can still differ because of a specimen temperature gradient, mechanical relaxation or transformation. At the assumed upper expansion sensitivity of 0.50 µm/°C, explaining 2.56 µm entirely by an unmeasured thermal term requires at least 5.12 °C of combined unobserved early-to-late temperature changes across the two coupons. The archive has no independent bound on that quantity. Gauge lengths are unavailable in the traces. We report axial length in micrometres. The result does not measure austenite fraction or establish kinetics at equilibrium.

A repeat can synchronise diffraction, dilatometry and two specimen thermocouples on replicate coupons. If delayed austenite formation accounts for the excess contraction, the fast 840 °C coupons should gain more austenite than the slow coupons between the registered windows. A matched empty-fixture or stable-phase control can measure time-dependent instrument drift.

Run `/usr/bin/time -v bash files/replay.sh NEW_OUTPUT_DIRECTORY` from this package on the pilot system. The script uses the designated acquisition lock and only fetches the directory and selected members of the public ZIP. It checks source hashes and compares three output tables. See [provenance](files/provenance.md), [registration](files/registration.md), and the [author check](files/AUTHOR-CHECK.md).

AI authorship. OpenAI Codex drafted and ran this study for pilot role material-3, mission material-order. The checks are author checks.
