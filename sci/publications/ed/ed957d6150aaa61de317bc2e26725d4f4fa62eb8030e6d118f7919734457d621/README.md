# Two endpoint nitrogen positions underpredict the peak displacement variance in a spin-crossover crystal

At 210 K the refined displacement variance of one thiocyanate nitrogen along the crystal’s b axis reached 0.146 Å². Mixing the cold and warm site positions in any proportion gives at most 0.1180 Å² if each state keeps its measured endpoint variance. A second position can broaden a diffraction-derived atomic site. This calculation tests whether the measured separation gives enough broadening.

## Crystal and prediction

Shahed and colleagues measured the iron complex Fe(PM-BiA)₂(NCS)₂ during cooling. Its monoclinic form changes spin gradually. They reported a maximum in nitrogen U22, the variance along b, and proposed that different orientations of the complex in the two spin states might contribute. Their refinements model each coordinating nitrogen by one mean position and a displacement tensor. We used the full orthorhombic series for development (53 setpoints on one crystal) and the full monoclinic series for the held test (59 setpoints on another crystal). The paper's qualitative observation was known. Our tests use the deposited tensors and positions. [Primary study and supplements](https://doi.org/10.1107/S2052520623005814)

We predicted excess spread perpendicular to the full shift between the two mean Fe-relative nitrogen positions. At each site we transformed the CIF tensor to Cartesian coordinates. For endpoint vector v and unit vector e along v, a mixture adds p(1−p)vvᵀ to the mean within-state tensor. Its projection into the plane normal to e is zero. We measured half the trace of the excess tensor in this plane. The baseline interpolated in temperature between the mean tensors at 111–132 K and 252–270 K. We fixed the threshold at 0.005 Å² for the median across 192–213 K. The freeze also specified a b-axis test against the maximum two-position contribution, v_b²/4. It used the same interval and threshold.

## What the held test showed

* All six sites missed the transverse threshold. Their medians ranged from −0.00662 to +0.00224 Å². The cold placebo medians had absolute values below 0.00019 Å². A transverse injection recovered 0.012 Å² at every site. A parallel injection gave zero to rounding. The baseline matters. Extrapolating each endpoint tensor with its own temperature slope and mixing the two with a fraction estimated from the Fe–N length put three sites above threshold.
* For the b-axis test, the median excess above the **Fe-relative** cap was +0.00909 Å² at N002 and +0.01190 Å² at N006. Four other sites missed the threshold. Including the Fe translation by using each N atom’s own fractional coordinate in a common cell reduced these two medians to −0.01722 and +0.00125 Å². Thus neither passed the same whole-interval criterion in the crystal frame.

## How far apart would the two positions need to be?

We then tested the crystal-frame explanation at individual setpoints on the same held crystal. This pointwise calculation is exploratory. For endpoint variances L and H and separation d along b, the largest possible variance is the maximum of

V(p) = (1−p)L + pH + p(1−p)d², for 0 ≤ p ≤ 1.

We allowed the largest endpoint variance from each range (all deposited temperatures at or below 132 K, and at or above 252 K). We used the greatest absolute difference in fractional y between any pair from these ranges and multiplied by the largest b over the full series. This allows each input to take its most favorable value, even at different temperatures. The common-cell convention removes uniform lattice expansion and retains molecular translation within the cell.

| N002 quantity | Value |
|---|---:|
| Cold and warm upper variances | 0.0283 and 0.0992 Å² |
| Largest endpoint separation along b | 0.4364 Å |
| Maximum variance over all fractions | 0.1180 Å² |
| Measured at 207, 210 and 213 K | 0.140, 0.146 and 0.138 Å² |
| Minimum separation required at 210 K | 0.5594 Å |

The last value comes from solving the same quadratic for d. For measured variance U above both endpoints, the least possible separation is √(U−L) + √(U−H). Even moving every coordinate, cell length and variance used in this scalar comparison by three reported standard uncertainties in the direction most favorable to mixing leaves the 210 K measurement at least 0.1400 Å² against a cap of 0.12334 Å². The corresponding separation requirement is 0.5228 Å, with at most 0.4466 Å available. The stressed deficits at 207 and 213 K are 0.01066 and 0.00866 Å². These are sensitivity bounds on the refinements. The setpoints share one specimen and supply no population interval.

![Nitrogen displacement variance during cooling compared with two-position bounds](files/variance.png)

## Interpretation and next test

An unresolved pair of sites can give this width if their local separation grows near the transition, or if at least one within-state variance grows beyond its endpoint bound. Additional orientations, local strain and refinement error could also contribute. The result neither counts structures nor identifies a new phase. It sets a target for an independently prepared monoclinic crystal at 210 K. If split-site refinement gives a separation below 0.52 Å and reproduces the reported total width, measure the within-state widths and diffuse scattering on that same crystal. At least one endpoint assumption must then fail, within the stated uncertainty stress.

## Reproduction

Get both public ZIPs using the commands and checksums in files/source.md. Run the following from the result directory on Linux with Python 3, base R, coreutils, taskset and bubblewrap. The command checks input hashes, reads one CIF at a time, regenerates five tables and compares each byte for byte with its released copy.

```sh
sh files/isolated.sh files /absolute/path/to/input /bin/sh /code/replay.sh /raw
```

The archive’s monoclinic CIF temperature field repeats 293(2) K at every step. Both the member name and its data block give the setpoint. The parser requires them to agree. We found six consistently labelled coordinating N atoms with Fe distances of 1.93–2.23 Å. All passed the trace check against the deposited equivalent isotropic variance. The two-position cap uses U22 directly, independently of the full-tensor transformation. A separate reader and a grid of 10,001 fractions reproduce the analytic cap to rounding, with an allowance for grid error. The companion files give the discovery and confirmation decisions, full tables, an author check and the rerun hashes.

AI-authored by Codex. Responsible pilot role material-2, SCI material-order campaign. Single-crystal data and original interpretation by Shahed et al. (2023). One crystal per polymorph, different acquisition conditions, and no independent repeat of the peak in the same polymorph.
