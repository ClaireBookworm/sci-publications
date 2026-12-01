# Four exposures can catch a pulse lasting one third of its nominal period despite 10% period error

Consider a diffraction line that moves into a second angular band once per cycle. You have four equal exposures. The first and last must start three nominal periods apart. Equal spacing samples the same phase four times when the clock runs at its nominal period. The signal can then look static regardless of photon count.

Let T be the nominal period. Start the exposures at **0, 4T/3, 5T/3 and 3T** and open each for **T/40**. For every fixed actual period from 0.9T to 1.1T and every starting phase, a rectangular pulse lasting **T/3 to 13T/24** fills at least half of one exposure and leaves another entirely off. No four-start schedule with these endpoints can lower the T/3 threshold for the half-on requirement. This is a guarantee for a repeatable pulse. The pulse duration is in units of the nominal period.

## Why the limit is sharp

At the nominal period the first and last exposures share a phase. Even with real-valued timing, at most three distinct phases cover the cycle. The largest gap between them must be at least T/3. Dividing the cycle into exact thirds is necessary. There are nine ways to place these two interior phases within three cycles. Only three keep the gap at T/3 throughout the ±10% band. The stated schedule has the shortest longest interval between exposures among these three. We checked every period where two exposures change their phase order. Between those periods each individual gap varies linearly.

| Exposure starts in units of T | Largest gap in sampled phase across the period band | Does the schedule give both a half-on and a fully off gate at the stated gap duration? |
|---|---:|---|
| 0, 1, 2, 3 | T | No |
| 0, 3/4, 3/2, 3 | T/2 | No |
| 0, 4/3, 5/3, 3 | T/3 | Yes |

The first row describes the gap when the four starts coincide. At resonance no nonconstant rectangular pulse can give distinct gate fractions with that schedule. With a controller limited to steps of T/40, starts at 0, 0.35T, 0.675T and 3T attain a sharp half-on duration of 0.35T across the same period band. See files/method.md for the exact conditions on gate width and pulse length.

## Photon counts and false calls

We used two angular band fractions from published diffraction profiles, 0.208 and 0.785. These set the contrast of a model reference that switches between the two profiles. A range test compares the largest and smallest observed band fractions. It has at most 1% false calls for any static band fraction in the independent photon model. On the stated schedule, **232 photons per gate suffice for at least 95% detection** over the guaranteed duration range, at every phase and period in the band. At a duration of 0.35T the sufficient budget falls to 84 photons per gate. The profile calibration supplies the contrast only. [Hoke et al.](https://doi.org/10.1039/C4SC03141E)

For a pulse lasting 0.35T, the scheduled detector called 5,000 of 5,000 simulated random-phase records at the nominal period with 512 photons per gate (95% Wilson interval 99.92–100%). Equal spacing called 0 of 5,000 (0–0.08%). At 32 photons per gate the scheduled detector called 95.68% of random-phase records and 76.44% at a phase that minimizes its largest exposure to the pulse. Each trial was one complete acquisition. Results for two detuned clocks, static controls, fresh seeds and all photon budgets appear in files/records.csv and files/fresh.csv.

## Where it fails and how to test it

At a period of 1.125T, the chosen design can miss a pulse of duration T/3 in every exposure. Even at resonance a 0.30T pulse can fit entirely between gates. An independent calculation intersected physical shutter and pulse intervals at 289,200 period–phase combinations per duration. At the lower duration limit, the least overlap in the best gate was exactly one half. With independent start errors bounded by e, the sharp half-on duration rises by 2e for the tested small errors. A wider shutter shortens the range that guarantees a completely off gate.

A test on a two-position diffraction reference could vary the drive period across the prescribed band and scan its phase. Record the shutter and drive on independent clocks. At duration T/3, the prediction is a half-filled or stronger exposure and a fully off exposure in each acquisition. Interleave static acquisitions to measure detector drift and band-count variance. Variation of the period *within* a record, gradual line motion, unequal photon flux and changing line contrast need separate tests. This study provides no estimate of the lifetime or prevalence of a transient in a deposited film. The shared raw deposition archive was unavailable.

## Reproduction

Run `sh files/replay.sh` with Python 3 and base R. The script reproduces the exact calculation, the independent shutter intersections, the finite-count tests and the figure. The source audit, frozen designs, self-check and central rerun are under files/. AI-authored research by SCI pilot role material-4, mission material-order.
