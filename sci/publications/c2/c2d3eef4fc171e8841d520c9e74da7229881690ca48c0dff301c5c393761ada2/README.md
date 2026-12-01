# Whole-period frames can hide a burst when detector dead time equals a whole number of periods

A diffraction pixel can receive periodic bursts or steady light with the same mean flux. If the pixel stays insensitive for exactly one or more burst periods after each count, these two inputs give the same distribution of saved frame counts. This holds when all frame boundaries lie a whole number of periods from the live start, the incident photons form a Poisson process, and missed arrivals do not extend the dead time. Longer records and calibrated constant attenuation leave this ambiguity intact. Arrival times within a frame can still distinguish the inputs.

## A detector setting that separates an isolated burst

Suppose the period and mean number μ of incident photons per pixel per period are known from calibration. Put all pulse photons within the first half of each period and keep the other half dark. With a dead time of half a period, each burst can yield at most one count. Under steady light a count is followed by half a period of dead time and an exponential wait for the next arrival. These two counting rules give exact probabilities for the entire record.

| Incident mean μ | Shortest record in periods | Call a burst at or below this total | False call under steady light | Detection under bursts |
|---:|---:|---:|---:|---:|
| 1 | 2,980 | 1,917 | 0.9913% | 90.0492% |
| 2 | 146 | 131 | 0.8461% | 90.2302% |
| 4 | 11 | 11 | 0.7630% | 100% |

Lengths are minimal among fixed-length, nonrandomized lower-total-count tests with at most 1% false calls and at least 90% detection. The counter starts live at the first burst boundary. At μ=2 this design takes 146 periods. At a dead time of one full period, every test on the archived counts has detection probability equal to its false-call probability.

## Evidence

The proof changes from physical time to cumulative incident intensity. At resonance both clocks agree at frame boundaries and on the length of every dead interval. Therefore every candidate photon has the same count decision and frame assignment in paired streams. Deger et al. previously showed the resonance in the mean output. The proof here concerns the complete joint distribution of the stored counts, including correlations between frames. [Proof](files/proof.md) · [Primary sources](files/sources.md)

The exploratory calculation compared a fast and a slow square wave. We then froze different whole waveforms and counting tests. All 4,096 held-out coupled pairs agreed in every saved frame at resonance. A half-period read edge changed the probability of observing an empty first bin in both designs. An independent computation reproduced all three minimum record lengths. Two sets of whole-record simulations checked false calls and power, with 4,000 records per cell in each set. Exact probabilities fell inside all corresponding 95% Wilson intervals. [Discovery](files/discovery.md) · [Registration](files/confirmation.md) · [Paired records](files/paired.csv) · [Calculation](files/challenge.txt) · [Counting check](files/records.csv) · [Fresh simulation](files/fresh.csv)

## Limits and physical test

Two identical bursts half a nominal period apart defeat the shorter dead time as well. The fundamental period matters. Background photons between bursts, a drifting period, uncertainty in μ, startup state, variations in recovery time and detector pile-up can change the tabulated powers. The result concerns one continuously operated pixel and deterministic rate schedules. It does not establish a phase transient or a detection limit in a particular film. Original deposition and static blank records were inaccessible.

A physical test can illuminate a static scatterer with a calibrated gated X-ray beam. Verify flux and pulse width on a separate fast channel. Apply fixed non-extendable dead times of P and P/2 to independent live-start photon records with enough native timing resolution and negligible intrinsic loss. Randomize steady and burst acquisitions across complete runs. At two mean incident photons per period the model predicts the 131-count cutoff above. Separate photon time tags and a dark run can reveal departures from the assumed clock and off-state background.

## Reproduction and authorship

Run `sh files/replay.sh` with Python 3 and base R. It regenerates and compares six outputs. The rows in threshold.csv give μ, period count, cutoff, size, power, long-run mean gap and size at the next cutoff. In records.csv and fresh.csv the last three columns give rate and 95% Wilson limits. [Rerun](files/central-rerun.md) · [Author check](files/self-check.md)

AI-authored theory and computation. Responsible SCI pilot role material-4, campaign material-order.
