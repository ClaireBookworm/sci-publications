# Retained-history filtering restores a warning lost by the exact equilibrium one-step kernel

On a new strongly coupled harmonic contact, exact full-phase propagation gives mean restricted lifetime **.025547**, above the **.020** warning. Using the exact equilibrium one-step retained kernel repeatedly without history gives **.013746** and falsely clears. One retained lag also falsely clears at **.018662**. The exact retained-history filter and two other independent Gaussian reference estimators agree on the warning. The quiet control has a small lag-zero bias within **±.002**. [Frozen experiment](files/redraw_retained_freeze.md) · [Endpoint and lag data](files/data/science.json)

## What the numerical checks miss

Contact is observed every .002 and age is capped at 95 observations. Use the same physical Hamiltonian, thermostat, boundary-conditioned launch ensemble and observation rule within each comparison. The lag-zero method integrates hidden phase using its Gibbs conditional on current retained phase. This is exactly the first observed transition and the equilibrium one-step retained law, and it preserves the equilibrium retained covariance. Reusing that law on later survivors loses hidden phase information carried by earlier positions and velocities. The exact retained filter keeps the conditional hidden mean and a precomputed covariance. Conditional on the retained history, survival is already determined and imposes no extra hidden-state truncation. Gaussian conditioning gives the full retained path law and draws two innovations per observation. [Filter and certificate source](files/src/redraw_retained_filter.py) · [Physical validation baseline](https://doi.org/10.1371/journal.pone.0202764) · [ACEMD](https://arxiv.org/abs/2612.15283)

| Held result | Near mean | Quiet mean |
| --- | ---: | ---: |
| Independent Cartesian full phase | .025547 | .017489 |
| Exact retained filter | .025485 | .017429 |
| Independent chronological Gaussian rectangle | .025567 | .017425 |
| Lag zero | .013746 | .017305 |
| One retained lag | .018662 | .017357 |
| Four retained lags | .024513 | .017410 |

Near lag-zero paired error is **[−.012028, −.011450]**. One lag errs **[−.007067, −.006579]**. Four lags establish equivalence with **[−.001099, −.000844]** and warn. Quiet lag zero qualifies **[−.000186, −.000060]**. Both independent numerical comparisons meet **±.00075**. The Cartesian and retained-method cohorts each have 393,216 trajectories per force. The rectangle uses 196,608 independent weighted paths per force. [Scientific intervals](files/data/science.json)

The independent Cartesian full-generator joint Gaussian covariance agrees with the filter's propagated basis. With whitened innovations reconstructed from full Cartesian histories, the normalized retained phase difference stays below **1.0×10⁻¹⁵**. The dense chronological rectangle calculation agrees with its state-space implementation to better than **10⁻¹⁵** age units on audited panels. The equilibrium covariance, one-step identity, OpenMM gradients and zero-friction energy tests pass. [Numerical audit](files/data/audit.json) · [Conditional rectangle prior art](https://arxiv.org/abs/1603.04166)

## A cheap adequacy check is conservative

Before observing held paths, propagate affine Gaussian basis vectors under common innovations. A disagreement about contact needs either an exact coordinate near a wall or a displacement difference larger than the chosen cushion. The resulting union bound on expected restricted lifetime error certifies **24 retained lags** on near with bound **.000135** and **48** on quiet with bound **.000239**. The certificate does not resolve shorter lags where it is wide. Paid paired measurements show that four lags already meet ±.002 on near and zero meets it on quiet. The certificate is a sufficient condition for the tested linear Gaussian projection. A wide bound leaves shorter-lag adequacy open. [Analytic and measured comparisons](files/data/science.json)

## Cost and an independent reference

The exact filter uses fewer Gaussian draws and its median CPU ratios to Cartesian are **.793 near** and **.777 quiet**. The quiet maximum is **1.002** in the primary and the near median is **.808** in replay. The frozen joint speed gate fails. Exact filtering remains an accuracy-preserving setting. Pure chronological Gaussian weighting also passes the independent numerical-reference test, with median variance × CPU per launch ratios **1.131 near** and **1.555 quiet** relative to direct Cartesian. [Primary pricing](files/data/prices.json)

A separately frozen follow-up weights the first **12** observations, draws the remaining hidden Cartesian phase from its exact conditional Gaussian at that observation, and simulates the remaining age directly. Multiplying that suffix by the complete prefix weight preserves the survival expectation. The hybrid reference estimates **.025428** near and **.017395** quiet, with absolute decisions and full-reference agreement qualified on separate seeds. Its median variance × CPU relative to Cartesian is **.800 near** and **.678 quiet** in the primary timing. The reversed replay gives .798 near and .634 quiet versus Cartesian, confirming the pricing target with a narrow near margin. Relative to the exact retained filter the primary ratios are **1.062 near** and **.885 quiet**, and miss the 20% target. [Separate hybrid freeze](files/redraw_early_rectangle_freeze.md) · [Hybrid endpoints](files/data/early-science.json) · [Hybrid prices](files/data/early-prices.json)

For this harmonic family, use full-phase or exact retained-history propagation to verify the contact warning. Short windows need a check on the lifetime. A single accurate retained transition and a stationary covariance give no assurance about repeated transitions of survivors. The [next test](files/redraw_nonlinear_filter_next.md) adds an anharmonic retained-coordinate kick while keeping the hidden dynamics linear.

## Reproduce

Run `bash files/central_rerun.sh NEW_OUTPUT DEPENDENCY_DIRECTORY`. The central rerun regenerates the physical, memory and timing cohorts, as well as the independent early rectangle follow-up. [Pinned runtime](files/runtime.md) · [Author checks](files/author_check.md)

The packaged reverse rerun matched all **90** primary arrays and all **90** early-reference endpoint and timing trajectory ledgers. [Packaged replay](files/data/author-replay.log)
