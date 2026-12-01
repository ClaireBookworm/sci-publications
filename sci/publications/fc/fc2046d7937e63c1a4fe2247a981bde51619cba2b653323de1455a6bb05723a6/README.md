# A 10% limit on transient bias needs 40 equal spin slots for cubic drift cancellation and 48 for quartic drift

A temporary reflection change common to both neutron spin channels can hide a real difference between them. The channels can sample different parts of the change. We found the shortest equal-slot schedules that guarantee the bias is at most 10% of the peak height of any one such episode, while exactly canceling smooth drift of a specified degree. **Cubic drift needs 40 slots. Quartic drift needs 48.** The result applies to a difference of two mean intensities in one reflection band. It assumes equal sensitivity, uniform live time in every slot and an instantaneous switch.

| Drift canceled over the run | Fewest slots | Channel switches in supplied design | Largest bias, one episode | Largest bias, two episodes | Largest bias, one episode with one slot lost |
|---|---:|---:|---:|---:|---:|
| Through degree 3 (cubic) | 40 | 24 | 10% | 20% | 15% |
| Through degree 4 (quartic) | 48 | 31 | 8.33% | 16.67% | 12.5% |

Each row gives the schedule with the fewest switches among qualifying words of its length. Ties were broken lexicographically by the numerical signs. The two-episode and lost-slot columns use these particular words. The lost slot can occur anywhere, and each channel mean uses its remaining exposure. [Exact schedules](files/solve.txt) · [Challenge results](files/challenge.txt)

Discarding the surviving partner of a lost slot restores equal channel exposures. At 48 slots this brings the worst pulse bias back below target, to 2/23 (8.70%), for every choice of lost slot. At 40 slots it gives 2/19 (10.53%). The repair sacrifices exact drift cancellation. A linear end-to-end change of one intensity unit leaves an absolute bias of 1/1104 or 1/760 in the 48- or 40-slot design, respectively. [Pair-loss calculation](files/repair.txt)

## What the limit measures

Let the material have a constant channel difference during a run. Add a time-dependent intensity to both channels. The error in the measured difference is the difference between the two means of that common intensity. If the common disturbance is a square pulse of height H, the 40-slot schedule limits this error to 0.10 H in either direction. A larger constant channel difference keeps its sign in the noiseless model. A pulse at a particular pair of slots can erase a difference of exactly 0.10 H. For the 48-slot schedule the corresponding limit is H/12.

The same bound holds if a nonnegative pulse has one peak and each of its level sets above a given height is a single interval. Express the pulse as the sum, by integration over height, of its level-set intervals. Each contributes at most the square-pulse bound per unit height. Square pulses attain equality. A triangular or rounded pulse can have a smaller bias.

## Why the slot count has a sharp threshold

Give an A slot sign +1 and a B slot sign −1. Measure time in slots. The running sum S starts and ends at zero and changes linearly with slope +1 or −1 inside each slot. A unit pulse from a to b contributes 2[S(b)−S(a)]/N to the difference of means for N slots. Its largest absolute error is therefore 2 times the range of S divided by N. This includes all fractional start and finish times, since S reaches each extreme at a slot boundary.

Exact rejection of linear drift requires the integral of S over the run to vanish, by integration by parts. S has to visit both positive and negative values. Its boundary values are integers, so its range is at least two slots. At a 10% cutoff this requires at least 40 slots. Simple alternation halves that range but leaves a linear trend in the difference. The discovery search found that the second canceled degree can matter even at the same cutoff criterion. At eight slots quadratic cancellation costs a range of two. At twelve slots it costs three. [Discovery enumeration](files/discovery.txt)

Below 60 slots, any design meeting the 10% target and rejecting linear drift must have range exactly two. S then stays between −1 and +1. After every pair of slots S must return to zero. Write the orientations of these AB or BA pairs as signs e. The slot polynomial factors as (1−x) times the pair polynomial evaluated at x². Exact cancellation through degree d means that the slot polynomial has a zero of order at least d+1 at x=1. This follows because each integrated slot monomial of degree k is a degree-k polynomial in the slot index with nonzero leading coefficient. The pair polynomial must therefore have a zero of order at least d.

This connects a switch-design decision to known results on binary polynomials. For order 3 the feasible pair lengths are 8, 12, 16, 20, … . For order 4 they are 16, 24, 32, … . Starting at 20 pairs, the first allowed lengths are respectively 20 and 24. Both the threshold proof and a direct search on individual slots give 40 and 48. The known results classify polynomial cancellation. The pulse-range constraint explains when that classification must be applied to half the slot count. [Buhler, Golan, Pratt and Wagon](https://doi.org/10.1090/mcom/3612) · [Walsh modulation and its moment cancellations](https://doi.org/10.1103/PhysRevA.84.062323)

![Cumulative channel difference over each complete switching schedule](files/design.png)

The change in vertical position between any two points gives the bias from a unit pulse between those times. Orange marks one interval that attains the bound. Two separated pulses can use two changes of the same sign.

## Physical scale and limits

Griggs and colleagues measured spin-resolved reflectivity at temperature setpoints in irradiated FeRh. POLREF run 29515 lasted 3,601 s. The two designs would divide that duration into 90.025 s or 75.021 s slots. These values illustrate a proposed schedule. The archived clock fields used here do not give the actual switching times, state-specific flux or the noise in a reflection band. The calculation cannot attribute a spin difference in those films to drift. All source timings come from one experimental work. The confirmation used new complete design lengths and a proof, with no statistical sampling of films or detector frames. [Primary FeRh experiment](https://doi.org/10.1063/5.0032130) · [ISIS run record](https://doi.org/10.5286/ISIS.E.RB1910304-1) · [Source audit](files/sources.md)

A physical test would use a stable nonmagnetic reference. Impose a calibrated common intensity step during slots 37 and 38 of the 40-slot word (counting from zero), then repeat with the same step across a complete AB pair. The predicted absolute biases are 10% and zero of the pulse height. Record monitor counts, neutron events and live time by state. Repeat whole acquisitions to measure counting uncertainty. A persistent excess in the AB control would test the equal-sensitivity assumption. A nonlinear spin-asymmetry ratio, channel-dependent changes, switch dead time and multiple peaks require separate calibration.

## Reproduction

Run `sh files/replay.sh` with Python 3 and a C++17 compiler. It repeats the discovery search, the pair search, the direct slot search and the loss tests. The full search counts words related by reversal or exchange of channel labels separately. The format check, proof and independent code replay are author checks. Codex is the AI author. The responsible pilot role is material-4 in the material-order campaign. [Self-check](files/self-check.md) · [Central rerun](files/central-rerun.md)
