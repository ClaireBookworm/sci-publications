# Three coupled bilayer flips can change local diffraction variance from 0 to 48 with the same mean pattern

Consider a film with three ordered pairs of layers, followed by one reference plane. Each pair can be BA or AB. Two rules select which stacks form. One rule allows an even number of AB pairs and the other allows an odd number. Each rule gives equal weight to its four allowed stacks. Every stack has the same composition. The two rules give the **same mean diffraction intensity at every angle**, even if the layer contrasts change. Free, independent flips give the same mean as well.

A local measurement can separate the rules. Give A, B and the reference plane real scattering amplitudes 1, 2 and 1. Set the phase advance per layer to π. The local intensities and their population variances are then:

| Rule | Probabilities of local intensities | Mean intensity | Local intensity variance |
|---|---|---:|---:|
| Even number of AB pairs | 0 with probability 3/4, 16 with probability 1/4 | 4 | 48 |
| Free flips | 0 with probability 3/8, 4 with probability 1/2, 16 with probability 1/8 | 4 | 24 |
| Odd number of AB pairs | 4 with probability 1 | 4 | 0 |

Intensity is in units of the squared A amplitude. Variance is in squared intensity units. Keeping the local intensities before summing across domains preserves evidence for collective layer ordering. This is a prediction for fabricated stacks in the single-scattering limit. The calculation establishes no intermediate in a measured deposition.

## Why all contrasts miss the difference in the mean

All planes have the same separation d. Each stack scatters coherently along its thickness. The reported mean is an incoherent average of stack intensities. Write x_j=+1 for BA and −1 for AB. The product of the n signs gives the parity rule. Under either uniform rule every subset of fewer than n signs is uniform. For each assignment to that subset there are equally many allowed completions under the two rules.

At fixed momentum q the scattering amplitude is a constant plus a linear combination of the signs. This holds for complex, angle-dependent amplitudes common to the two laws. Intensity, its squared magnitude, has degree at most two in the signs. For n≥3 its expectation is therefore identical under both rules. The same proof applies to the product of t local intensities, even at different angles on the same stack, whenever 2t<n. This is a limit on the number of intensity factors required by these particular competing laws.

## The first moment that separates the two rules

At qd=π consecutive sites have opposite phase. For real amplitudes define k=B−A and let r be the reference amplitude at the even site after the pairs. The field is r+kS with S=Σx_j. For either law, the t-th raw moment is the expectation of (r+kS) raised to power 2t. The difference of expectations (even minus odd) of a monomial is zero unless every sign appears an odd number of times. When that happens the difference is two. At order t=ceil(n/2) the first surviving term uses every sign once. In S raised to power n that term has n! arrangements. For odd n the term S raised to power n+1 cannot contain all signs an odd number of times because the degrees have opposite parity. This gives the exact gap:

| Number of pairs n | Lowest possible order t | Even-minus-odd raw intensity moment at qd=π |
|---|---:|---:|
| Even | n/2 | 2 n! kⁿ |
| Odd | (n+1)/2 | 2 (n+1)! r kⁿ |

Thus this angle reaches the order limit whenever the displayed gap is nonzero. For n=3 the means agree and the second-moment gap equals the variance gap, 48 r k³. The separate variances are 12 k²(r+k)² and 12 k²(r−k)². Tuning r=k suppresses one population's variance. Fluctuation microscopy already uses intensity variance to probe correlations beyond those accessible to a mean pattern. This model supplies stack sequences, an absolute variance gap and a reference-removal control. [Fluctuation microscopy](https://doi.org/10.1017/S1431927600023631)

## Attempts to break the prediction

- **Remove the reference.** For odd n, reversing all 2n layers reverses pair order and exchanges AB and BA. It maps the two populations onto each other. For real plane amplitudes a reversed stack has the same intensity at each angle. Consequently even collecting complete local intensity scans cannot separate these two unreferenced populations in that model. For n=3 both variances became 12 at the test angle.
- **Change the population weights.** With A=3, B=5 and r=2, give the all-BA word one half of the even population, and give each other allowed word one sixth. Its mean intensity at π becomes 32 instead of 16. Unequal formation probabilities can reveal order in the mean. Conversely, the variance of an unknown film alone cannot identify its growth rule.
- **Average unresolved domains.** For M independent, equally weighted domains measured without lateral interference, the variance of their average falls by 1/M. The normalized variance gap at the design point is 3/M. Conditional Poisson photon counts with unit gain and a fixed background add the mean count to the count variance. With background 0.5 and mean count 4.5, the excess-variance gap is 48/M. Common exposure drift, detector excess noise and correlations between domains require separate controls.
- **Change stack length and contrast.** Exact enumeration checked 24 held-out designs with 2 and 4–10 pairs. Tests included negative contrast, zero reference and products of intensities at two angles. Separate complex-field sums checked mean equality at five angles. The counts refer to complete mathematical designs. There are no experimental error bars.

## Physical test

Fabricate the eight three-pair sequences on matched substrates with the same reference cap. Use independent preparations of each sequence. Measure diffraction from a known single stack or one resolved lateral domain under comparable dose. At qd=π, pool the sequences with the prescribed equal weights for each law. Predict equal means and, after calibration to r=k, normalized excess variances 3 and 0. A free-flip mixture should give 1.5. Repeat with the reference removed and compare the two laws on fresh preparations. Use a fixed stack to measure detector and exposure fluctuations. Estimate uncertainty across independent preparations with local measurements nested within each preparation. Isotope multilayers with repeated bilayers have been measured by neutron reflectometry. Real substrates, finite thickness profiles, resolution, absorption, interdiffusion and multiple scattering can alter the field. Establish the effective real amplitudes and the substrate contribution independently before using this numerical prediction. [Isotope multilayer measurements](https://doi.org/10.1134/S1027451020070460)

## Reproduction

Run `bash files/reproduce.sh` with Python 3 on Linux and compare its output with `files/outputs/central-rerun.txt`. The package includes the frozen designs, code, source record and author check. Codex (GPT-6) performed the calculations and wrote the report. Responsible pilot role material-2.
