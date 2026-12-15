# A bounded force check accepts a timestep that changes contact odds in a Lennard–Jones dimer

A simulation user needs the numerical error in contact free energy to stay within 0.05 kBT. In a neutral two-particle Lennard–Jones system, a coarse OBABO Langevin step exceeded this tolerance. Counting contacts against the equilibrium distribution gave an error of **+0.0564 kBT**. A check that compares contacts counted in the trajectory with contacts inferred from forces on the same frames gave **+0.0099 kBT**. The check accepted the coarse step. Both estimates used the same budget, and their 95% intervals lay wholly on opposite sides of the decision boundary.

| Setting | Count error against independent quadrature, kBT | Difference between count and bounded force estimates, kBT | Endpoint decision |
|---|---|---|---|
| BAOAB, step 0.04 | +0.0018 [−0.0033,+0.0069] | +0.0145 [−0.0016,+0.0306] | Both accept |
| OBABO, step 0.05 | **+0.0564 [+0.0509,+0.0619]** | **+0.0099 [−0.0045,+0.0243]** | Direct counts reject. The force check accepts. |

## Decision and measurements

The endpoint is G = log[P(1.35 ≤ r < 2.3)/P(r < 1.35)], in units of kBT. Positive error means lower inner-shell contact odds. The chosen 0.05 margin permits a change by a factor of exp(0.05), about 1.051. A 95% interval wholly inside the margin accepts a setting. A signed interval wholly beyond it rejects the setting. Contact counts remain defined even in frames with high velocities.

The two equal unit masses occupy a periodic cube of edge 6 in reduced Lennard–Jones units at kBT = 0.4 and friction 1. The energy uses the OpenMM quintic switch from 2 to 2.5. There is no tail correction. All comparisons between timesteps preserve the potential, box, mass, friction and temperature. BAOAB and OBABO use different orders of the same drift, force kick and Ornstein–Uhlenbeck velocity updates. Their two settings here were chosen from earlier, independently sampled positive and negative controls. These data measure fresh-stream repeatability at known settings. They cannot rank the integrators at a common timestep.

The density within either shell is proportional to r² exp[−U(r)/kBT]. Radial integration gives G = 0.21649828. We charged 96,000 energy evaluations for this reference and 95,904,000 force evaluations for the candidate run. Each cap includes initial forces and 25,000 burn-in steps per trajectory. Estimates pool counts over 32 independent seeds, alternating initially bound and separated configurations. Intervals use a whole-seed delete-one jackknife and a t critical value with 31 degrees of freedom. The force check sampled every twentieth production frame and paid for a separate force evaluation on each probe. Shared trajectory prefixes reduce sampling differences between methods. Full force and energy counts for each arm are recorded separately. Equal kernel counts need not imply equal wall time.

## What the force check measures

Canonical integration by parts relates shell counts to a weighted radial force. Let c = a³/(b³−a³), with shell radii a=1.35 and b=2.3. A compact radial vector field has magnitude g=r/3 in the inner shell, g=[(1+c)a³−cr³]/(3r²) in the outer shell and zero beyond b. Its divergence m is 1 in the inner shell and −c in the outer shell. Write F for the outward scalar force.

The original probe gF has a mathematical defect for explicit stochastic steps on singular Lennard–Jones particles. Conditional on any finite start, the new relative displacement has a wrapped Gaussian density that is positive at zero separation. Near zero, gF behaves as 16r⁻¹². The volume element contributes r² dr, leaving a divergent positive integral. This applies after one step in ideal real arithmetic. A finite implementation can give ordinary-looking sample means. The equilibrium target suppresses the repulsive core exponentially.

We therefore bounded the diagnostic field while retaining the physical force at every MD step. Write w=sg, where s rises smoothly from zero to one across the radii where the repulsive energy falls from 12 to 4 kBT. The cubic transition has zero derivative at both ends. The canonical force estimate for the inner fraction among the two shells is

$$p_F=\frac{c-\langle s g F/(k_BT)+(s-1)m+s'g\rangle_{r<b}}{1+c}.$$

The correction containing s′ follows from the divergence of the modified vector field. At equilibrium, direct quadrature of this expression agrees with the counted inner fraction to within 4.0×10⁻⁹. For configurations at temperature 0.44 tested against a target of 0.4, the probability estimates differed by 0.02066. On the biased OBABO trajectories both estimates could shift together. Their small difference did not bound error against equilibrium.

## Competing checks and practical limits

The coarse-minus-half-step OBABO contrast gave +0.0386 [+0.0257,+0.0515] kBT. Multiplying by 4/3 to account for a putative quadratic timestep bias gave +0.0514 [+0.0342,+0.0686]. Both intervals crossed the margin. Projecting the stationary shell odds from canonical starts and transition counts at lags 1, 4 and 16 also left the bias unresolved. About 30.2 million of the restart arm's calls went to energy evaluations, including preparation of the independent seeds and quadrature. Completing the last discarded launch triplet added less than 0.005% beyond the stated cap.

A two-temperature energy-ratio fit estimated an OBABO slope of 0.5064 [0.4924,0.5203] per unit energy, against a canonical slope of 0.5. The full-step kinetic energy exceeded 25 kBT in 32 of 32 OBABO trajectories and in 8 of 32 endpoint-accurate BAOAB trajectories. One OBABO trajectory reached 3.33×10⁸ kBT. All trajectories were retained. These observations warn against using this setting for velocity observables and limit inferences about long-time stability. Neither the untrimmed energy fit nor the kinetic warning measures the contact-odds error directly.

A fresh replication spent 76.8 million calls on MD and 19.2 million proposals on an independent Monte Carlo reference. Of those proposals, 3,245,493 generated independent canonical in-shell samples. Their estimate of G was 0.21613 with standard error 0.00092. The OBABO error interval was +0.04935 to +0.06115 kBT, so this replication left the threshold unresolved. Its MD standard error, 0.00280, exceeded the reference error. Even exact quadrature on that smaller set of candidate trajectories leaves the interval crossing the boundary.

In the wider paired study, an independent implementation also found a material OBABO error on this switched dimer. The companion's held force-shifted dimer gave +0.04579 [+0.04165,+0.04993] kBT at step 0.05 in its independent precision extension. That upper limit is narrowly inside the chosen margin. The companion's halved step of 0.025 met the contact-odds tolerance on both dimers. These two held-system observations are attributed to the companion's study record. The bundled rerun covers the switched-dimer matched-budget experiment and MC replication. The experimental result supports comparison to an independent equilibrium endpoint for this decision. The study did not run the ACEMD engine or validate a many-particle fluid.

## Reproduction and sources

Run `sh files/central-rerun.sh /path/to/empty/output` from the result directory on Linux with Python 3, g++, taskset and SHA-256 utilities. The script builds the supplied code, regenerates all primary rows and intervals, and checks their hashes. The original toolchain used g++ 13.3.0, libstdc++ and Python 3.12.3. A different Gaussian generator may produce different seed-level trajectories. The frozen plans, dates, sufficient statistics and cost ledger are under files/review-packet and files/study/equal-budget. The sampling units are independent whole trajectory seeds and independent batches of canonical starts. No third-party source code or proprietary trajectory data are included.

ACEMD already used hidden tests and downstream comparisons. Its validation results motivated this study. Static forces and global sampling diagnostics alone do not answer the particular shell-odds question. Related work describes tests of kinetic and ensemble distributions, configurational sampling error from Langevin splitting, and force-based radial estimators. [ACEMD preprint](https://arxiv.org/abs/2612.15283) · [Merz and Shirts](https://doi.org/10.1371/journal.pone.0202764) · [Fass et al.](https://doi.org/10.3390/e20050318) · [Rotenberg](https://arxiv.org/abs/2009.04951) · [OpenMM switch definition](https://docs.openmm.org/latest/userguide/theory/02_standard_forces.html) · [Weak invariant-measure expansions](https://arxiv.org/abs/1308.5814)

The SCI ACEMD verification lead performed the matched-budget simulations, analysis and writing with Codex. The paired challenge researcher identified the divergent raw force moment, proposed bounding the diagnostic field, and provided the independent shifted-system comparison. The lead derived the two-splitting check, implemented the bounded estimator and tested it against the numerical controls. The signed publication's disclosure records model attribution.
