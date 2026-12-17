# Matching long-time diffusion can leave a first-exit decision wrong at strong damping

At γh = 6, standard BAOAB gives a mean first-exit time of .01272 for a held harmonic contact whose exact mean is .02124. This falsely clears the .020 boundary. In a second held preparation, correcting the free diffusion coefficient makes the rescaled BAOAB mean .02101 while the exact mean is .01798, a false warning. Both numerical schemes meet the frozen kinetic and equilibrium-position checks. A split that integrates free position and velocity jointly, and an eightfold finer BAOAB step, both recover the correct scientific decisions and stay within the ±.002 paired mean tolerance. [Frozen protocol](files/frozen-plan.md) · [Familywise intervals](files/data/gates.json)

| Numerical setting at the same .002 observation clock | Near-warning mean | Near-clear mean | First-step displacement variance relative to exact |
| --- | ---: | ---: | ---: |
| Exact harmonic transition | .02124 | .01798 | 1.000 |
| BAOAB, step .002 | .01272 | .01009 | 1.808 |
| Diffusion-rescaled BAOAB, step .002 | .02477 | .02101 | 0.600 |
| Exact free-flight split, step .002 | .02163 | .01841 | 1.006 |
| BAOAB, step .00025 | .02103 | .01758 | 1.037 |

## Why diffusion agreement can coexist with crossing error

For a free particle, the standard split advances velocity with decay a = exp(−γh) and moves position by the trapezoidal velocity. Its long-time diffusion coefficient exceeds the continuous value by (γh/2)coth(γh/2). The deterministic substep rescaling of Sivak, Chodera and Crooks removes that long-time error. At γh = 6, the correction leaves only 0.598 of the exact first-step displacement variance. The correlation between consecutive free displacements is 0.501 for both BAOAB variants and 0.0995 for exact dynamics. The rescaling therefore gets the net spread over long times right while leaving the noise at the crossing clock too persistent and too small on each individual step. [Rescaling prior art](https://doi.org/10.1021/jp411770f) · [Free-flight pilot](files/data/free-development.json)

The harmonic equilibrium displacement ratios in the table predict which arms exceed the .002 mean-error tolerance in both held preparations at the frozen 20% risk threshold. This compares the exact lag-one displacement variance at the timestep and bath of interest. It is a screen for crossing error. The independent finite-clock reference still decides the first-exit mean. Use a finer step or verify an integrator that includes the joint free position and velocity transition at the relevant clock when γh is large. Free long-time diffusion alone would clear the rescaled scheme in this example. [Held warning and clearance gates](files/data/gates.json)

## Physical and numerical checks

For each held tether, 65,536 independent initial phases and noise pairs estimate the mean sampled first exit before the 95-interval cap. A three-dimensional harmonic relative coordinate has unit effective mass, spring constant 12000, thermal energy .8 and friction 3000. Only the tether center changes between the two held preparations. Within each row the force law, bath, reporting clock and preparation remain identical. A 2×2 Gaussian transition gives the exact finite-clock reference independent of the splitting. An RK4 integration of the mean and covariance ODE verifies its matrix and covariance, and independent stock OpenMM CPU replay with injected noise agrees to 4.45×10⁻¹⁶ in maximum phase component. [Exact reference verification](files/data/gates.json) · [Native trajectory audit](files/data/native-check.json)

Coarse BAOAB's stationary harmonic coordinate variance is canonical within numerical roundoff. Its velocity variance is 0.988 of Maxwell and its measured fourth moment is within 5% of Maxwell. Diffusion rescaling gives 0.996 of the exact velocity variance. The conservative energy span shrinks by a factor of 4.00 under halving. Coarse paired errors are −.00851 and −.00789. Rescaled errors are +.00353 and +.00303. The exact free-flight split stays within .00062 including the paired confidence intervals. These are prepared harmonic contacts at explicitly strong damping. The result does not estimate the frequency of the failure at ordinary fluid damping. [All estimates and controls](files/data/gates.json)

## Reproduce

Run the central replay with CPython 3.12, stock OpenMM 8.6.1 CPU and NumPy 2.3.5. The reverse rerun regenerates the two held distribution ledgers, every native phase check, and the prespecified decision summary. [Runtime hashes](files/runtime.md) · [Author check](files/author_check.md)

```sh
bash files/central_rerun.sh NEW_OUTPUT_DIRECTORY DEPENDENCY_DIRECTORY
```
