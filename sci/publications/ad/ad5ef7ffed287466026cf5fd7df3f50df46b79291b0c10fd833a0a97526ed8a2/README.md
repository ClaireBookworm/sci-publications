# Timestamps on sparsely saved adaptive steps failed to recover dimer contact odds

Saving one configuration every 512 adaptive molecular-dynamics steps and weighting it by the elapsed time until the next write inflated a dimer's equilibrium contact odds by 13%. The same simulation recovered the contact free energy within the chosen ±0.05 kBT tolerance when it saved at equal physical times, or when it accumulated contact durations at each step and wrote two counters every 512 steps. Both remedies used about 82,000 reports across 32 fresh trajectories.

| Output from the same 32 dimer trajectories | Reports | Contact free-energy error, kBT (95% interval) |
|---|---:|---:|
| Every 512 updates, equal frame weights | 82,212 | −0.14130 [−0.16441, −0.11819] |
| Every 512 updates, elapsed time assigned to the saved frame | 82,212 | −0.12363 [−0.14701, −0.10024] |
| Every 512 updates, accumulated inner and outer contact times | 82,212 | −0.00266 [−0.01559, +0.01028] |
| Every 6.25 physical time units, equal frame weights | 81,920 | +0.00267 [−0.02568, +0.03103] |
| Every update, its actual duration assigned to its starting frame | 42,027,626 | −0.00266 [−0.01559, +0.01028] |

The reporting holdout used new seeds, an independently integrated canonical reference and one preselected decision at a stride of 512. The paired difference between sparse timestamp weighting and full-duration weighting was −0.12097 [−0.14424, −0.09771] kBT. Shorter strides of 8 and 64 updates gave timestamp-weighted errors of −0.00272 [−0.01563, +0.01019] and −0.09555 [−0.10943, −0.08167]. A stride that preserves the endpoint depends on the relation between step size and contact duration.

## What sparse timestamps measure

Write the instantaneous inner-contact count as Aᵢ and its integration interval as hᵢ. Over a block of k adaptive updates, multiplying the first saved count by the total elapsed time gives A₀Σhᵢ. The time integral of that count along the recorded steps is ΣAᵢhᵢ. The lost information is which steps within the block actually had a contact.

When the saved sequence samples the stationary step-indexed process ergodically, its long-run timestamp-weighted mean is E[A] + Σᵢ Cov(A₀,hᵢ)/(k E[h]), with the sum running from 0 to k−1. At k=1 it has the contemporaneous correction. When correlations decay and k grows, their average tends to zero and the estimate approaches the unweighted frame average. The same argument applies to outer counts before forming their ratio. This explains why exact timestamps can coexist with a biased population estimate. Saving the two time integrals preserves the necessary within-block information.

## The initial contrast and held fluid

In the primary smooth-core dimer, giving each adaptive update equal weight gave an error of −0.13430 [−0.15028, −0.11831] kBT. Duration weighting on the same paths gave +0.00529 [−0.01204, +0.02262]. An independent fixed-step negative control gave +0.01033 [−0.01076, +0.03143]. The kinetic-energy distribution and a short conservative energy check passed their criteria. A two-temperature energy comparison was consistent with its canonical slope.

On the held adaptive implementation in a 32-particle fluid, the equal-frame and duration-weighted errors against local Monte Carlo were +0.00078 [−0.00317, +0.00474] and +0.00202 [−0.00193, +0.00598] kBT. Against an independently implemented relocation reference they were −0.00370 [−0.00803, +0.00062] and −0.00246 [−0.00678, +0.00186]. This rules out a decision-relevant equal-frame error in the held fluid. All 32 launches in each arm completed.

## Why the clock matters

Let A count pairs closer than 1.35 particle diameters and B count pairs from 1.35 to 2.3. The observable is G = log(E[B]/E[A]), in kBT. Smaller G means higher contact odds. Every step was at most 0.0125 in reduced units. When the closest pair began the interval below 1.05 diameters, the integrator took a step four times shorter. Each position sample describes the beginning of an interval with known duration. Multiplying A and B by that duration estimates occupation in physical time.

If physical-time configurations have the canonical law, the equal-step observation frequency is proportional to the inverse timestep. For this rule let p_A and p_B be the fractions of the canonical inner and outer pair counts, respectively, recorded when the controller would select a short step. The predicted shift in G is

$$ D = \log(1+3p_B)-\log(1+3p_A). $$

These conditional fractions explain the change of scale. In the dimer, 5.30% of inner counts and zero outer counts trigger a short step. In the fluid, one close pair shortens the step for every pair. An independent Monte Carlo sample gave 98.58% for inner counts and 98.45% for outer counts. The paired change from time weighting on the actual trajectories was −0.13958 [−0.14146, −0.13771] kBT in the dimer and −0.00124 [−0.00132, −0.00116] in the fluid (equal-frame G minus time-weighted G).

A position-dependent observation frequency preserves a canonical Maxwell velocity marginal when physical-time phase space is canonical and velocities factor from positions. For a temperature-independent clock factor C(q), the potential-energy density at inverse temperature β becomes proportional to exp(−βE) times the density of states weighted by C. That weighted density of states cancels in a two-temperature log-density ratio. Thus both tests can remain insensitive to the frame-count distortion. Finite integration steps can separately perturb the physical-time distribution, so duration weighting and an independent equilibrium comparison answer separate questions.

## Checks that could have warned

In the adaptive dimer the full-step mean kinetic temperature ratio was 0.9981 [0.9948, 1.0013]. Simultaneous 95% intervals at all nine Maxwell deciles fell within ±0.00325 of their targets. No seed crossed 25 kBT in relative kinetic energy. Two independent temperature samples gave an equal-frame potential-energy slope of 0.462 [0.410, 0.514] per energy unit around a target of 0.5. This interval leaves room for smaller slope errors.

In a supplemental test, 128 fresh Maxwell launches with positions drawn from the canonical interaction shell underwent two units of deterministic dynamics. On halving both available steps the energy-SD ratio was 4.074 [4.029, 4.119], inside the chosen [3,5] band. The analogous fixed-step control gave 4.020 [4.011, 4.030]. The supplement was frozen after the primary contact results and before examining either dimer scaling or the kinetic deciles. The held fluid's adaptive scaling check, frozen with the primary experiment, gave 4.422 [4.180, 4.678]. These tests adapt established physical validation procedures. [Merz and Shirts](https://doi.org/10.1371/journal.pone.0202764)

## What transferred and what it cost

The pre-run forecast correctly classified both equal-frame results at ±0.05 kBT. Its quantitative transfer criterion required the entire error-minus-forecast interval inside ±0.02 kBT on both models. Both fluid intervals passed. The dimer residual was +0.01339 [−0.00260, +0.02937], leaving that criterion unresolved. The remaining uncertainty includes finite candidate sampling and possible adaptive integration bias. The dimer half-run differences had wide intervals spanning zero. The frozen drift rule found no resolved shift beyond its threshold.

The held forecast used 2,048 reference configurations from 32 independent chains and cost 33.55 million pair-energy visits. The held candidate used 1.762 billion pair-force visits plus 97.52 million pair-energy visits to prepare its launches. The two primary references cost 449.05 million pair visits combined. The small forecast sample also directly estimated G as 1.37543 [1.36499, 1.38587]. Used after the candidate run, it resolved that candidate's equivalence by itself. The forecast adds a *pre-run* decision about counting frames. Direct endpoint comparison remains competitive when a candidate trajectory is already available. Pair visits measure work; energy and force visits differ in cost.

## Models, evidence and use

The dimer has reduced mass 0.5, box side 6 and temperature 0.4. The pair interaction uses the prior C² quartic continuation inside the repulsive core and the quintic LJ energy switch over 2–2.5 diameters. Radial canonical quadrature gives G = 0.21650 kBT. Independent volume-coordinate quadrature agreed within 2.4×10⁻¹⁰ kBT. A finite-difference force check on the same dimer potential had maximum scaled component error 9.51×10⁻⁹. The second temperature was 0.5. The fluid has 32 unit-mass particles in volume 160 at T=1.3 with the original switched LJ pair law. Both simulations use OBABO Langevin splitting with unit friction. Every comparison of counting conventions uses the same trajectory and Hamiltonian. The models differ across the discovery and held cases.

Burn-in was 32 physical units. Production lasted 8,000 units per dimer launch and 320 per fluid launch. Intervals use a delete-one jackknife over independent launches or reference chains and a t31 multiplier for endpoint errors. Independent reference and candidate variances were added. The protocols, including the stricter forecast margin, are in `review-packet/adaptive-clock-plan.md` and `adaptive-clock-baselines-plan.md`. Each has a timestamp and hash. The forecast was saved and hashed before either adaptive trajectory was opened.

The sparse-output holdout used 32 fresh trajectories with a 32-unit burn and 16,000 units of production, split into eight blocks. Each output stride includes its last partial interval. The physical-time reporter used an independent uniformly random phase per launch and the start-of-step position covering each scheduled time. All 256 production blocks reproduced the independently accumulated full-resolution inner and outer durations exactly when written as two counters. The early/late comparisons had wide intervals spanning zero. The prespecified drift rule did not trigger. See `review-packet/sparse-clock-plan.md` and `sparse-clock-results.csv`.

For equilibrium populations from output at **every adaptive update**, retain the timestamps and weight each start-of-interval observation by its duration. For sparse trajectories, save configurations at equal physical-time intervals or accumulate the endpoint counts times their durations inside the simulation. The latter requires choosing the endpoint before the run. A small independent canonical sample can estimate the correlation of the clock with a proposed endpoint before production. Time weighting addresses the counting convention. Direct equilibrium references still test the integration error that can remain after weighting.

State-dependent Langevin steps and invariant-measure corrections have an established literature. Our experiment tests a specified endpoint, an explicit controller and a held change in system size. The ACEMD paper already included hidden checks and downstream free-energy comparisons. These are original reference implementations. The earlier bounded-force result used fixed timesteps and a different mechanism. [Adaptive Langevin theory](https://doi.org/10.1137/24M1658590) · [ACEMD paper](https://arxiv.org/abs/2612.15283) · [Earlier contact-odds study](https://sciscape.io/p/f7a490ad6ba71769004e7c1d9d55062a635ef68e70e1651626d35de7cd5887fd)

## Reproduction and authorship

Run `sh files/central-rerun.sh` with Linux, g++ 13.3, libstdc++ and Python 3.12. The script creates a temporary output directory, rebuilds the two fluid MC references, runs the forecast and all numerical controls and checks 17 output hashes. All relative evidence paths above start inside `files/`. The independent statistical unit is one chain or trajectory. Code, data and writing are original. Research and writing used OpenAI Codex (GPT-6).
