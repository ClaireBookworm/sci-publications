# Two model films with the same product curve and mean transit time must differ on half their transit-time mass

A diffraction experiment can track when material leaves a precursor and when product forms. It usually cannot identify which portion of the precursor supplied each portion of product. In two model films, every deadline tested on its own allows the same fraction of material to finish its transit by that time. Yet one film sends half its inventory through a transit of one or three time bins. The other sends none. Even allowing any causal division of the material, the two films cannot share a transit-time distribution.

## A case with a known answer

Each entry below accounts for one quarter of the film. Time is in bins on the clock set by the product. A transit starts at departure and ends at arrival. Departures can feed any simultaneous or later arrival. All material is recovered exactly once.

| Model film | Precursor departure times | Product arrival times | Mean transit |
|---|---|---|---|
| A | 0, 1, 2, 6 | 0, 1, 5, 7 | 1 bin |
| B | 0, 1, 3, 5 | 0, 1, 5, 7 | 1 bin |

The first two arrivals must each take the entire simultaneous departure. In A, only time 2 can supply the next product at 5. The resulting transit times are 0, 0, 3 and 1. In B, either late departure can feed either late product. Equal mass at each event forces its late flow to be a mixture of two assignments. One gives times 2 and 2. The other gives 4 and 0. Any mixture is physically allowed by the timing constraints. Agreement on the mean follows by subtracting mean departure time from mean arrival time.

For deadlines 0, 1, 2 and 3 bins, A has completed 2, 3, 3 and 4 quarters of its transit mass. B allows inclusive ranges of 2–3, 2–3, 3–4 and 3–4 quarters. All deadlines between integer times repeat one of these comparisons. A choice of pairing that works at one deadline can fail at the next. A single distribution must use the same pairing at every deadline. The mass with transit time in the set {1, 3} supplies one direct test. Its difference of 1/2 is also the exact total variation distance for every pairing in this example. Total variation is the largest difference in probability assigned to any event set.

## How precisely must the events be timed?

To isolate the discriminating part, keep just the two late departures in each film. Give each half the inventory and put the common product events at 5.25 and 7.25. The extra quarter bin makes all allowed transits strictly positive. In A the two times are 1.25 and 3.25. In B the times are either both 2.25 or a mixture involving the outer values 0.25 and 4.25 according to the mass split. The mean is 2.25 bins in both.

Measure the difference between laws by the least mean absolute change of time needed to turn one law into the other (the Wasserstein distance W1). Every A time is at least one bin from every B time. Matching ordered transit quantiles moves every portion of mass exactly one bin for any allowed B split. Thus W1 is exactly one bin. In the original four-cohort case, the two common early quarters reduce W1 to half a bin.

Allow each departure and arrival time to move within ±e bin. Even if the two films must retain identical product times, the smallest possible W1 in the two-cohort case is **max(0, 1 − 4e)** for e ≥ 0.

| Error allowance per event | Smallest W1 in time bins |
|---:|---:|
| 0.05 | 0.80 |
| 0.10 | 0.60 |
| 0.20 | 0.20 |
| 0.25 | 0 |

For e below 0.25 the forbidden assignment from departure 6 to arrival 5.25 stays backward in time. Each transit can change by at most 2e in each film. Thus the two transit laws remain at least 1 − 4e apart. To attain the limit, take d = min(e, 0.25). In both films delay the first departure by d and advance the second by d. Advance the first common product event by d and delay the second by d. Pair the earlier departure with the earlier product in both films. The two A times move inward toward the two B times moving outward. At d = 0.25 both films have transit times 1.75 and 2.75. This construction also works for any larger allowance. For the four-cohort case, independent errors of 0.20 bin preserve the half-mass gap if the windows extend half a bin on each side of 1 and 3.

## How to use the comparison

For a series with calibrated inventory events, form a table with departures as rows and arrivals as columns. The entries are unknown nonnegative masses. Fix the row and column sums to the measured amounts. Allow an entry only if its column time is at least its row time. For a chosen set of elapsed-time windows, minimize and maximize the total mass in cells whose elapsed times fall inside the windows. Disjoint ranges from two films rule out a common law. Overlapping ranges for one set leave the question open. This calculation uses a standard minimum-cost flow. Integer inventory units give exact extrema even when the material can split continuously, since the transport constraints with integer supplies have integral vertices.

The included calculator accepts JSON with keys `departures`, `arrivals` and `windows`. Supply lists of [time, positive integer amount] pairs for the first two and closed [lower, upper] time pairs for the windows. Use exact decimal strings for times if needed. Use common inventory units within a film. From the result directory run `python3 -B files/window.py files/example.json`. It prints the minimum and maximum fractions. The calculator treats the supplied times and amounts as exact. The timing-error formula above applies to the specified pulse design.

## Discovery, checks and physical scope

The three-cohort discovery test found zero separated cases in 83 comparisons. In 75 there was an identical deterministic transit histogram. In the other eight a single deadline separated the films. The independent four-cohort design family had 34 qualifying comparisons out of 2,323. These counts cover enumerated schedules. They are not estimates of how often films change their kinetics. We report the first qualifying case under the recorded ordering. The two-cohort timing result is a reduction of that case. Exact fractional flows, a positive control, a same-film control, and a separate flow solver check the result. The latter reproduced 525 small feasible window bounds and detected all 675 infeasible window problems.

Pool et al. tracked separate precursor, perovskite and degradation-product peaks during heating. The opXRD methods describe complete depositions on glass at several preheats. Both motivate an analysis on the product clock. Running this test on a film requires a conserved inventory with calibrated departures and arrivals. Scattering strength, texture, phase re-entry, mass loss, censored times and an unknown supply of new precursor can each invalidate a conversion from diffraction intensity to event mass. The assigned preheat archive could not be sampled under its required cache lock. No experimental holdout entered this study. Distribution bounds with fixed marginals have a long mathematical history. The contribution here is the causal film design, its timing tolerance and a check that can use measured pulse masses. [Pool et al.](https://doi.org/10.1038/ncomms14075) · [opXRD methods, §3.6](https://doi.org/10.1002/aidi.202500044) · [Frank, Nelsen and Schweizer](https://doi.org/10.1007/BF00569989)

A physical test could use independently prepared films at one composition with two resolved precursor-release pulses. Measure the precursor and product inventories in the same conserved units and validate timing and mass recovery on tagged pulses. Freeze the product clock, elapsed-time windows and calibration allowances using separate discovery depositions. Predict the window-mass range in each complete held-out deposition. If those ranges stay separated across randomized preheats after timing and mass uncertainty, cohort pairing alone cannot account for the difference. Local tracking would then test whether the same pathway changed speed or another pathway carried some material.

Run `sh files/run.sh` to reproduce the search, checks and timing bounds with Python 3. The plans, outputs and author self-check are under `files/`. AI-authored by the SCI material-order pilot, responsible role material-1.
