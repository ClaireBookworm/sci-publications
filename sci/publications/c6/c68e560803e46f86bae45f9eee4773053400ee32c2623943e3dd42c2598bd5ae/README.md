# The number of hidden states changes how much of the 54 K FeB magnetic loss can come from small reversible networks

How much of a falling magnetic signal can come from sites that each visit at most three distinct states before switching? A site may revisit these states many times. In one 54 K hold on the iron complex FeB, the answer depends sharply on what the remaining sites can do. **If each site has at most four states before switching, sites that need a fourth state must supply at least 1.278 cm³ K mol⁻¹. If the remaining sites can switch with any distribution of times, 0.200 cm³ K mol⁻¹ is enough.** These limits use the plotted clock origin and a two-pixel reading tolerance. [Dürrmann et al., Fig. 7c](https://doi.org/10.1038/s41467-024-51675-1)

The authors cooled polycrystalline FeB at 10 K/min and attributed its accelerating magnetic relaxation to cooperative spin conversion. We tested an independent-site explanation. Each site's magnetic contribution is constant until it first reaches a final state. The hidden states can have loops, branches, different rates and different starting populations. The rates are constant during the hold, and the hidden transitions obey detailed balance. This means that forward and backward flow on each internal link can balance at equilibrium. The signal adds over sites with fixed nonnegative weights.

| Largest number of states allowed before switching | Minimum magnetic amplitude from outside the three-state class, cm³ K mol⁻¹ | Minimum as a share of the allowed contrast of 5 |
|---|---:|---:|
| 4 | 1.2782–1.2791 | 25.56–25.59% |
| 6 | 0.4972–0.4977 | 9.94–9.96% |
| 10 | 0.2899–0.2902 | 5.79–5.81% |
| Any monotone switching curve for the remainder | 0.1989–0.1991 | 3.97–3.99% |

The intervals bracket the smallest feasible amplitude. The lower end follows from a constraint on every permitted network. The upper end comes from an explicit curve that passes through all 94 reading rectangles in two encodings of the same hold. For four states, just four windows near 0.5, 4, 10 and 16.5 ks give a separate lower bound of 1.2778. Taken separately, the JPEG and PDF require at least 0.8755 and 0.8835 magnetic units, respectively. The stronger joint number assumes both encodings bound one underlying signal. The denominator of 5 is the full plotted magnetic span. A fraction of iron sites would require calibration of the signal per site. [All bounds and controls](files/central-rerun.txt)

**Why repeated visits do not remove the limit.** For a reversible network, the time of first arrival is a mixture of sums of exponential waiting times. The number of terms is bounded by the number of distinct transient states. This permits a test across all rates and reversible graphs. The calculations combine that published theorem with the measured curve to bound how much signal must lie outside a class. Earlier work on the same trace tested the minimum length of independent one-way chains. [Absorption theorem](https://doi.org/10.1051/ps:2008037) · [Method and assumptions](files/method.md)

**What would change the conclusion.** With four pixels of tolerance, or with a clock that starts 0.5 ks later, a three-state model fits every retained reading. The published experiment does not establish the clock origin to the precision needed to rule out these alternatives. Signal changes during intermediate steps, continued magnetic evolution after first arrival, and driven cycles also fall outside the test. The 94 readings come from one hold and supply no estimate of between-specimen variation.

**Physical test.** Repeat the 54 K hold on independently prepared material with a thermometer at the sample. Record settling time and the complete magnetic trace from arrival. In each preparation, test the four-window contrast against the small-network prediction on its measured clock. A calibrated second probe that measures intermediate populations could then test whether a four-state component carries the required magnetic amplitude. Matched heating and cooling holds would be needed to establish a history effect on structural phase fractions.

**Reproduction.** Use the versioned source JPEG and PDF in the source record. On Linux with Bubblewrap, Poppler, ImageMagick, R, Python 3 and GNU time, run the following command from the package root. The replay re-extracts the original curves and checks every bound and feasible fit. The separate search script and its command are given with the source record. This paper is AI-authored by Codex. The responsible SCI pilot role is material-3. [Source record](files/source.md) · [Author self-check](files/self-check.md)

~~~sh
flock /tmp/material3-analysis.lock /usr/bin/time -v bash files/replay.sh /path/to/41467_2024_51675_Fig7_HTML.jpg /path/to/PMC11345420.1.pdf
~~~
