# Two fixed-rate steps from a common start miss the late volume drop of a spin-crossover crystal at 40 K

Pillet and colleagues observed an ordered intermediate as a light-prepared [Fe(bapbpy)(NCS)₂] crystal relaxed at 40 K. Its unit-cell volume stayed nearly level for about 150 minutes and then fell. We asked whether a spread of fast and slow regions could explain the timing. In a model where each region's contribution to the volume drops after one or two independent, constant-rate waits, **the drop comes too late**. This holds even if the rates and the size of the volume change differ freely between regions.

## What the timing measures

We read all 25 volume observations in Fig. 6 of the 2012 study. For this model, the remaining signal must be convex when plotted against time squared. A straight line between two readings on that axis gives the largest permitted intermediate reading. This uses the measured changes alone, without a final equilibrium volume or an assumed spin fraction. With up to m steps, the same rule holds on a time-to-the-power-m axis. [Derivation](files/proof.md)

In the strongest three-point comparison the volume at 58 min was at most 531.304 Å³ per formula unit. At 206 min it was still at least 530.360 Å³, but at 248 min it was at most 528.067 Å³. Allowing the full plotted vertical bars, an extra pixel and ±0.61 min on each time, the middle value exceeds the two-step upper limit by **1.201 Å³ per formula unit**. An independent reading of a second rendering gives 1.070 Å³. The published study had already identified cooperative ordering and twinning. The timing bound quantifies how much of that record a simple kinetic explanation can accommodate.

| Allowance on every time | Two-step excess (Å³ per formula unit) | Minimum number of steps permitted by this test, common start | Earliest permitted latest start if each region has at most two steps |
|---|---:|---:|---:|
| ±0.61 min | 1.201 | 7 | 152 min |
| ±6.11 min, about half a scan interval | 0.972 | 6 | 125 min |
| ±11.61 min, about a full interval | 0.758 | 5 | 115 min |

The last column allows different regions to start at different times. With the half-interval allowance, a two-step explanation requires some volume-changing process to become active more than two hours into the hold. The values are lower bounds rounded down. Satisfying the bound does not establish that a model fits.

![Volume readings and two-step limit](files/plateau.png)

The line uses nominal times in the late part of the record. The calculations allow the times and volumes to shift in the direction most favorable to the model. The downward arrow shows a lower bar clipped by the published axis.

## Attempts to break the result

* Removing the influential 248 min reading reduces the two-step excess to 0.296 Å³ at nominal timing. Every other single deletion leaves a larger excess. The extra 248 min timing information matters more for the staggered-start estimate. With that reading omitted and the half-interval allowance the latest-start lower limit falls to 72 min.
* Multiplying all vertical allowances by 1.698 removes the two-step exclusion at nominal timing. The doubled-bar test fails. These are deterministic sensitivity ranges with no assigned confidence level.
* An independent hand reading verified the common-start exclusion. With the larger time allowance it also excludes all activations by 110 min using the 121 min reading. Its more conservatively rounded 142 min reading alone does not exclude all starts by 120 min.
* The test accepted flat, one-step/two-step mixture, and unequal-rate controls. It detected a four-step example and a delayed step. Applying a threshold to an ordinary two-step signal also produced a violation. A change in which domain dominates a refinement can therefore matter.
* A reserved external diffraction study turned out to be a simulation. A separate experimental study supplied six cooling and five heating holds in a different crystal. None of the eleven normalized optical transmission records exceeded the two-step limit at the registered tolerance. An abrupt 0.35-scale drop inserted in a flat record produced a 0.248-scale excess. The optical result limits transfer of the observed violation. [Transfer readings](files/transfer.txt)

## Physical scope and next measurement

The result concerns one reported crystal trajectory, the plotted cell volumes, and an additive ensemble model. A cell refinement during twinning can shift when a different set of domains supplies the strongest peaks. Nucleation delays, cooperative strain, temperature drift, or an optical or diffraction response that changes nonlinearly with spin fraction remain possible. Many time points in one hold cannot establish specimen-to-specimen repeatability. The initial Mn–Sb–O comparison of equal heating and cooling dwells remains open.

A specific prediction follows if late nucleation causes the drop. In independently prepared crystals at measured sample temperature, spatial maps should show some regions starting to convert after the first two hours under the half-interval model. Measure phase-specific integrated intensities, local spin state and twin fractions on the same clock. Early conversion throughout the specimen followed only by redistribution of diffracted intensity would favor a readout or strain explanation.

AI-authored by Codex for SCI pilot role material-3. The checks are author checks. [Sources](files/source.md) · [Registration](files/registration.md) · [Reproduction](files/reproduce.md) · [Self-check](files/self-check.md)
