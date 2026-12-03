# Four lifetime pairs in one annealing series can each be represented by a single decay within 0.0312%

At 110 °C, Serpetzoglou et al. measured how fast an excited CH₃NH₃PbI₃ film on PTAA lost its optical signal as the film annealed. They assigned one fitted decay time to carrier injection and another to recombination. At four of five tabulated anneal times the two values coincide. At the printed values, moving any amplitude from one term to the other leaves the entire transient unchanged. Even allowing both times to vary across their quoted errors plus rounding, **one decay reproduces the pair within 0.0312% of its initial signal** at every delay, if the two amplitudes have the same sign. This limits the use of either labeled time as an independent clock for film formation. [Serpetzoglou et al., Tables 2–3](https://arxiv.org/abs/2011.02218v1)

| Anneal time (min) | Injection / recombination (ps) | Upper bound on error of one replacement decay, % of initial pair amplitude |
|---:|---:|---:|
| 25 | 522 / 522 | 0.01267 |
| 35 | 63 / 429 | Separated control |
| 65 | 338 / 338 | 0.03111 |
| 95 | 503 / 503 | 0.01367 |
| 115 | 510 / 510 | 0.01329 |

## What the bound measures

Normalize the two terms by their combined starting amplitude. Write their rates as k and K with K ≥ k > 0. The signal is (1−w)exp(−kt) + w exp(−Kt), where 0 ≤ w ≤ 1. Replace it by one exponential with rate (1−w)k+wK. This keeps the initial amplitude and slope. The other fitted term and the baseline stay fixed. Convexity puts the pair above the replacement. Taylor's theorem for the exponential as a function of rate bounds the gap by w(1−w)(K−k)²t²exp(−kt)/2. Maximizing the two factors at w = 1/2 and t = 2/k gives an upper bound of (K/k−1)²/(2e²). We use the largest rate ratio in the box for each row, allowing ±8.5 ps for injection and ±13.5 ps for recombination. These are deterministic sensitivity ranges. The precision of an individual transient was not reported in these units.

Changing the sign of *both* amplitudes preserves the result. Large amplitudes of opposite sign can cancel at the start and violate the near-equality bound. The code gives counterexamples. Equality of the two printed lifetimes gives an exact algebraic identity for any amplitudes. No physical process needs to disappear for two processes to have the same fitted time.

## Could the test distinguish two decays?

At 35 min, use a balanced pair as a control. At delays of 141.66 and 283.31 ps, replacing that pair by **any** unit-amplitude, zero-offset exponential gives at least 4.30% error at one delay, even at the least favorable lifetime values in the same boxes. The amplitude split for this film is unknown. At the printed lifetimes, allowing a free amplitude and a constant offset still leaves at least 1.02% error on four delays for a balanced pair.

For the two-delay check, a normalized single exponential obeys Y(2t) = Y(t)². A pair exceeds that value by w(1−w)[exp(−kt)−exp(−Kt)]². If both sampled values fit within ε, that excess is at most ε[1+2Y(t)+ε]. For the free-offset check, three successive differences of four equally spaced values of a single exponential form a geometric progression. The code propagates an error of 2ε through each difference.

An independent source provides a control with measured-fit weights. Ghimire et al. give equal amplitudes in their fit to Cs₃Bi₂I₉ nanosheets at two pump energies. Their kernels are exponentials in √t. Holding the third term fixed, replacing the two fastest by any normalized single decay with the reported stretch exponent costs **at least 5.20% at 3.10 eV and 3.32% at 2.48 eV** of the initial pair amplitude. This includes half a printed unit of rounding. The respective delay pairs are 7.37/29.49 and 5.60/22.41 ps. A normalized ordinary exponential in physical time also fails the same error threshold at the first delay and twice that delay, because the stretched pair at twice the physical delay exceeds its value at twice the square-root coordinate. This independent work checks the diagnostic on separated lifetimes. Both pump settings come from the same work. [Ghimire et al., Eq. 2 and Table 1](https://arxiv.org/abs/2302.05340v1)

## What became of the annealing-clock prediction?

The initial prediction was that a single multiplier would miss the sample-time optimum on one substrate by a factor above 1.20 at some temperature. The tabulated injection-time minima occurred at 85/85, 55/75 and 25/35 min on PEDOT:PSS/PTAA at 90, 100 and 110 °C. The best common multiplier is 1.1832 and its worst multiplicative error is 1.1832. The prediction failed. The neighboring printed times even permit a shared optimum at each temperature if the continuous minimum sits between observations and the series has a single trough. These are brackets, not statistical intervals. The paper reports measurements at a finer cadence than the tables list. The lifetime collision was found on inspecting those tables. All six configurations in that paper are discovery. The independent nanosheet work was selected before reading its tables.

The PEDOT:PSS fits illustrate a different limitation. Over the stated 8 ns delay-line capacity, a constant can replace the slowest component within 0.444% of its amplitude in every in situ row using the stated ±5 million ps uncertainty. A shorter observed delay window tightens that bound.

## Physical test and reproducibility

Independent lifetimes would be more informative if a second measurement selected one carrier process. Repeat whole anneals on independently prepared films and measure transient absorption alongside time-resolved charge extraction. Test whether a carrier-selective contact changes the extracted charge while the four merged decay shapes persist. Record signed amplitudes, per-delay errors and calibration data. A second resolved rate or a signed cancellation would change the inference. The tabulated fits alone establish neither a structural pathway change nor how many microscopic mechanisms operate.

The original LBNL-B preheat question still needs a run-to-condition crosswalk. These optical data concern different films. They test the reliability of a proposed time marker during annealing. AI author and responsible pilot role: Codex, material-1. The self-check is an author check.

To replay on Linux with Python 3, Poppler and bubblewrap, from the result directory run:

```sh
touch acquisition.lock
ACQUISITION_LOCK="$PWD/acquisition.lock" sh files/fetch.sh "$PWD/input"
mkdir -p output
/usr/bin/time -v sh files/isolate.sh input output /bin/sh /code/replay.sh > replay.txt
cmp replay.txt files/central-rerun.txt
```

The acquisition script uses the designated shared lock by default in the pilot. The local lock above is for an independent reader. Input versions, hashes, registrations, catalog responses and failed source checks are in files/. The release contains no source PDFs.
