# A stale partner coordinate makes a contact lifetime depend on the observer’s velocity

A common translation changed a reported mean lifetime from 0.16933 to 0.09587 in a 125-site Lennard-Jones fluid. The same fifteen histories had the same separations and true exit ages in both frames. At cutoff 2.87 in preparation 951072, the reporter used a current coordinate for one particle and a cached coordinate for its partner. Subtracting one LJ velocity unit from every particle's x velocity reduced the reported sum from 1,270 to 719 ticks. The reference sum stayed at 1,270. Across ten held denser preparations, switching frames changed the decision about the 0.020 error tolerance at 23 cutoffs in three preparations. This example is the largest held frame response, selected after scoring.

| Frozen comparison | Side 12, development | Side 7.1, confirmation |
|---|---:|---:|
| Preparations | 34 | 10 |
| Nonempty / empty preparation-cutoff combinations | 613 / 441 | 279 / 31 |
| Cutoff decisions switched by either boost | 96 in 13 boxes | 23 in 3 boxes |
| Mixed-time errors over tolerance at rest, −1, +1 | 13, 44, 59 | 10, 11, 14 |
| Both particles cached at same tick, per frame | 34 | 1 |
| Partner extrapolated from two refreshes, per frame | 10 | 0 |
| Over-tolerance reports avoided / newly introduced by extrapolation, all frames | 106 / 20 | 35 / 0 |

The confirmation met both frozen gates. At least two held preparations switched, and extrapolation avoided at least half the material errors while introducing zero there. The 35 errors occurred at 24 distinct held preparation-cutoff combinations. The three frames are paired evaluations. The earlier six denser preparations in the native callback study still have zero material rest-frame errors. The ten other preparations studied here had ten rest-frame errors, illustrating why a fixed-path clearance needs its preparation identified.

## Why a simulation can pass its checks

Under a common velocity change **v**, the same-time coordinate difference is invariant. Subtract positions acquired at ticks *t* and *u*, however, and the displacement acquires an extra **v** × (*t* − *u*) × 0.002 before minimum-image wrapping. At the frozen 16-tick refresh interval its magnitude reaches 0.030 for these boosts. Crossing the cutoff once can end a history 90 ticks early. In side-12 preparation 968312 the mixed-time exit at cutoff 5.69 moved from the 96-tick cap to tick five under the positive boost. The reference stayed at 96.

The replay translated the periodic processor partition with the fluid and kept its measured visibility and enrollment schedule fixed. Both frames describe one stored physical path. Force and integrator errors therefore cannot account for these paired differences. A stationary rank partition under a boost would also change availability and requires its own acquisition test. The original ACEMD study used hidden tests and downstream free-energy comparisons. This controlled LAMMPS contrast gives a specific reporter mechanism on a contact first-passage endpoint. [ACEMD paper](https://arxiv.org/abs/2612.15283) · [Physical validation methods](https://doi.org/10.1371/journal.pone.0202764)

## Which setting to choose

For a 16-tick exchange budget, the extrapolator uses the partner's two most recent refresh positions to estimate its position at the lower tag’s current time. It needs one extra historical coordinate vector per cached partner, with the same scheduled remote refresh payload. Before the second refresh it evaluates both tags at the earlier tick. That simple same-time policy was itself invariant but produced one material held error per frame. All three frames gave identical individual exit ages for both alternatives. The 20 newly material frame reports in development show the remaining risk of extrapolating accelerated relative motion. For a required exact decision use current-source coordinates or an exact current-source crossing record.

A supplementary check uses only the mixed-time reports. Replay with equal and opposite boosts and include the rest result. If the largest and smallest means differ by more than twice the tolerance, at least one exceeds the tolerance relative to their common truth. On the held bank this certified a defect in 13 of 24 affected preparation-cutoff combinations. Development yielded 43 of 98. It needs the timestamps, stored positions used by the reporter, and the original visibility schedule. No fresh dynamics or dense reference is needed for this range calculation. It does not identify which frame is wrong or certify accuracy when the range is small. This diagnostic was scored after the registered comparison.

## Evidence and reproduction

The unit of preparation is one stock trajectory. First exits use the original cohort definitions, 31 declared cutoffs, starts every sixteen ticks and a 96-tick cap. Each candidate reads native owner coordinates and measured rank visibility. A separate dense stock dump supplies every reference age. All eligible histories were scored. Equality to 0.020 is within tolerance. Conditional on these complete paths there is no sampling uncertainty in the reported recorder differences. The ten held paths support a transfer test, with limited precision for the prevalence of errors on future preparations.

The native reader verified input receipt hashes. The independent checks verified membership in every cohort, equal-time distances against the stock dump, the analytical mixed-time displacement and each invariant reporter's individual exit ages in each frame. Maximum absolute refresh displacement in any component was 0.12593 across both banks and all boosts, well inside the half-box bound for unambiguous extrapolation. A synthetic rigidly translating pair crossed the cutoff only under mixed-time reporting. See the frozen protocol, every integer sum, per-preparation switch counts and independent replay below.

[Freeze](files/review-packet/cache-frame-plan.md) · [Integer sums](files/tables/sums.csv) · [Box results](files/tables/boxes.csv) · [Supplementary range check](files/tables/frame-range.csv)

Run `bash files/central-rerun.sh` from the result directory for an independent replay from the bundled input files. The numerical provenance and terms accompany the package. [Sources and terms](files/rights.md)
