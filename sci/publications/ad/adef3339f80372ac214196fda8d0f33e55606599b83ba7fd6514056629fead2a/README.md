# Thermal transverse speeds can give the wrong contact lifetime

Replacing transverse speed with a fresh thermal draw after each observation made a held radial contact appear to clear a lifetime warning. Its mean capped first-exit age was **0.018331** against **0.021358 and 0.021374** on independently split fine Cartesian grids and a decision threshold of **0.020**. The original and refreshed paths had identical first-observation outcomes. A check of the transverse speed distribution among contacts surviving four observations flagged this error and correctly classified two equivalence controls. [Frozen design](files/radial_phase_freeze.md) · [Scientific data](files/data/reference.json)

## Held age verification

| Trap | Scientific launches | Cartesian J32 | Cartesian BAOAB64 | Maxwell-refresh J8 | Guarded refresh bias |
|---|---:|---:|---:|---:|---|
| Memory | 65,536 | .021358 | .021374 | .018331 | [−.003825, −.002263] |
| Rapid | 49,152 | .012236 | .012233 | .012205 | [−.000579, +.000524] |
| Step | 81,920 | .090527 | .090536 | .089962 | [−.001033, +.000967] |

The endpoint sums survival over 95 observations at interval .002 in reduced units. Error tolerance is ±.002. The force is central and contains quadratic and quartic terms. Each comparison fixes the entire force, friction, temperature, preparation and observer. The independent reference couples J32 with a distinct BAOAB64 splitting. Their fine disagreement fits ±.0005 in every trap. Closure bias is paired with exact projected J8 and expanded by the independently verified Cartesian J8 error bound. The fresh projected and Cartesian science banks use disjoint seeds. [Scientific settings and guards](files/radial_phase_freeze.md) · [Source](files/src/radial_phase_study.py)

## Why preserving the first observation is insufficient

For a central force with isotropic Gaussian noise, radius, radial speed and transverse speed form an exact reduced state. Rotate to the current radius and transverse velocity, apply the finite-step update, then obtain the new radial and transverse speed by dot and cross products. With identical physical kicks the reduced and full Cartesian paths have identical observation signs to numerical precision. Maxwell refresh keeps the radial state and independently redraws transverse speed only after an observed survival. The drawn speeds have the thermal marginal, while the observed survivors have a selected phase distribution. [Rotated path audit](files/data/audit.json) · [Projection and memory prior art](https://doi.org/10.1073/pnas.0902633106)

In the memory trap the fraction at or below the Maxwell mean transverse energy was [.56079,.57754] among first-observation survivors and [.68098,.69920] among fourth-observation survivors. The thermal fraction is (1-e^{-1}=.63212). A high fraction indicates an excess of low transverse speeds. The thermal refresh changes the law governing subsequent radial displacements, and the observed mean age shortens. For a free substep of size $h$, the conditional expected squared radius contains $c^2 w^2$, where $w$ is transverse speed and $c=(1-e^{-\gamma h})/\gamma$. With the observed fourth-tick energy deficit, refreshing adds about $1.6\times 10^{-8}$ to that expected squared radius. The intervention also removes transverse temporal dependence. Erasing transverse speed gives the opposite effect, lengthening memory age to .074288. Both closures share all first-observation indicators. [Frozen diagnostic](files/radial_phase_freeze.md) · [Scientific results](files/data/reference.json)

## Choosing a verification check

Use the exact radial phase state or Cartesian propagation where first-exit accuracy matters. Use the four-observation score to triage Maxwell-refresh error in comparable central traps. The score's primary test was held by physical parameters. In a separate fresh-seed comparison on the same exposed traps it matched all nine independently qualified age-error classes for a median **0.127×** the CPU of sequential paired full-age verification. The observation-one score gave the opposite direction on the memory trap in every timing campaign. An absolute cutoff still requires the full age endpoint. [Independent repeat protocol](files/radial_phase_screen_price_freeze.md) · [Paid screen comparison](files/data/screen-price.json)

Use common Cartesian kick frames to verify integration settings. Sharing local Gaussian draws in separately rotating frames is valid for each marginal, but it raised paired age variance 3.47–22.14× on these forces. The local-frame implementation had no demonstrated trajectory cost advantage. J2 with full transverse phase meets the tolerance on memory and rapid. It materially shortens residence on step, where J8 qualifies. These are central-trap results with an observed clock. The ACEMD engine experiment would require a separate fixed-model mapping to its numerical implementation. [Coupling prices](files/data/paid.json) · [Time-aligned coupling precedent](https://sciscape.io/p/6be38ce756dc51c9bad98306aec51c9824c9929d3bfb60dc681f06b883a9ea48) · [ACEMD paper](https://arxiv.org/abs/2612.15283v1)

## Reproduce

The replay regenerates all scientific and pricing panels from the frozen seeds, recomputes the independent audits, and compares deterministic trajectory digests. CPU times vary and are recomputed. It requires Python 3.12 and the pinned NumPy and OpenMM wheels. [Environment](files/runtime.md) · [Replay script](files/central_rerun.sh) · [Trajectory digests](files/data/trajectory-digests.txt) · [Author checks](files/author_check.md)

```bash
bash files/central_rerun.sh /tmp/new-radial-replay /path/to/dependencies
```
