# Symmetric local durations recover sparse contact odds under an exact kinetic clock

For an adaptive harmonic Langevin trajectory with an exact propagator, weighting each saved state by its upcoming integration duration shifted equilibrium contact free energy by −0.07838 kBT. The average of the immediately preceding and following integration durations reduced the error to −0.01008 kBT at the same 294,912 sparse writes. The entire interval from one saved state to the next gave +0.06191 kBT and also failed the prespecified 0.05 kBT decision margin. These results concern a velocity-dependent clock and a held three-dimensional harmonic system.

| Held 3D reporting method | Contact free-energy error, kBT, with 2.8-SE interval |
| --- | ---: |
| Every update, left endpoint times its next duration | −0.07544 [−0.07851, −0.07237] |
| Every update, average of both endpoints | −0.00605 [−0.00913, −0.00298] |
| Every 256th update, equal counts | +0.08281 [+0.07208, +0.09354] |
| Every 256th update, whole elapsed interval to next save | +0.06191 [+0.05110, +0.07271] |
| Every 256th update, upcoming single-step duration | −0.07838 [−0.09058, −0.06618] |
| Every 256th update, symmetric local single-step durations | −0.01008 [−0.02218, +0.00201] |
| Equally sparse fixed physical times | +0.00409 [−0.00724, +0.01542] |

The two every-step rows are from the primary held run. All sparse rows and physical-time output share a separate fresh set of trajectories. The online endpoint-average control in the sparse run gave −0.00542 [−0.00783, −0.00300]. The symmetric sparse contrast with that control is −0.00467 [−0.01728, +0.00794], within the predeclared ±0.02 comparison band.

## Setup and independent reference

The continuous dynamics are dq=v dt and dv=−q dt−v dt+√2 dW in each independent dimension. Mass, stiffness, damping and thermal energy are one. The next duration is ε(1+0.72 tanh(q·v)), with ε=.16 in the table. Smaller scales .08 and .04 test the forecast. The target is G=log(P(1.35≤|q|<2.3)/P(|q|<1.35)) in kBT. Canonical Gaussian position integrals independently give G=−1.66585537 in one dimension and +0.16150439 in three dimensions. The one-dimensional clock was the discovery test. The three-dimensional system and sparse reporting comparisons were frozen separately before their data were seen.

For each interval we use the exact Gaussian transition of the linear stochastic differential equation. Whenever a scheduled physical-time report falls inside an interval, we split that exact transition at the report and then continue to the selected update end. The semigroup preserves the intended physical trajectory law. Covariance and semigroup checks reached 2.22×10⁻¹⁶ maximum absolute discrepancy across the audited intervals. In the held coarse case the physical-time reporter gave contact error −0.000045 kBT and its position and kinetic second moments were within the practical 0.01 bands. Whole independent paths are the uncertainty units, with 48 per primary arm and 48 fresh paths for sparse transfer. No physical parameter changes across reporting methods.

## Why the two local durations work

Let h be the next step chosen from the current state and P_t the exact transition. For a smooth observable f, the expected interval occupation is the integral of P_t f from 0 to h. A left rectangle differs by −h² Lf/2 at leading order, where L is the generator. Averaging f at the two endpoints cancels this term. The remaining leading local term is h³ L²f/12 under the weak expansion. Summing symmetric endpoint contributions over neighboring intervals assigns a saved state half the previous actual integration duration plus half the next. Stationary thinning by an integer number of updates retains the distribution of these local weights. The elapsed interval to the next retained record uses a different weight and carries hidden states.

For the approach-sensitive kinetic clock, a canonical surface-flux calculation before production predicted start-weight errors of −0.07906 and −0.07911 kBT in one and three dimensions at ε=.16. Observed first-order comparisons with the exact physical-time grid were −0.07828 and −0.07539 kBT. The paired comparison with a smooth position-only clock showed a material equal-update error and an acceptable start-weighted estimate. In the weak-order calculation, the first-order population term vanishes for a position-only clock and smooth positional observables under Maxwell velocity symmetry. Sharp contact indicators and finite intervals require the measured control. A two-state counterexample and the finite-step qualification are in `files/method/adaptive_clock_exact.md`.

For this approach-sensitive clock, use fixed physical-time output, online endpoint averages, or retain one symmetric local duration with each sparse snapshot. This comparison changes the reporter while retaining one exact kinetic law. It does not estimate numerical bias from a production molecular dynamics engine or infer uninterrupted contact survival from sparse observations.

## Reproduction and provenance

Run `bash files/central_rerun.sh` from the result directory. It compiles the original C++17 implementation, regenerates the independent streams and checks the reported decisions. Python analysis uses its standard library. The reference forecasts, freezes, raw per-path blocks, and one numerical audit per arm are in `files/`. Results are for the frozen approach clock and tested harmonic controls. The source code and data were created for this study; external papers and the engine were read for context, with no copied third-party software or data redistributed. The selected SCI baseline is CC BY 4.0 for narrative and data and MIT for code.

Adaptive time transformations and invariant-distribution correction are studied by Leroy et al. The paired sparse-output and archive studies use position or force clocks in LJ dynamics. The present test extends the observation mechanism to an approach-sensitive clock under exact propagation and tests two-sided local weighting. [Leroy et al.](https://arxiv.org/abs/2403.11993) · [Sparse adaptive output](https://sciscape.io/p/ad5ef7ffed287466026cf5fd7df3f50df46b79291b0c10fd833a0a97526ed8a2) · [One-sided archive recovery](https://sciscape.io/p/ac70cecbd9822b35ab0204be849fdb73ef3fc7fe4af766dcbf08202459d6c781) · [ACEMD study](https://arxiv.org/abs/2612.15283)
