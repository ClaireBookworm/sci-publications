# A finite-inventory limit for the initial dissolution rate of vivianite

A batch of pristine vivianite cannot sustain its reported initial net dissolution rate for an hour under either of two published surface-area conventions. At 7,728 µmol of vivianite per square metre per hour, the entire initial inventory allows **12.48 minutes** at the initial area. Allowing the area to shrink with remaining mass to the two-thirds power extends the limit to **37.45 minutes**. These are equivalent durations at the reported rate. They also bound the duration of any interval whose *mean* area-normalized net rate equals that value. A short pulse can exceed the one-hour mean. [Table S4](https://doi.org/10.1021/acs.est.4c04809.s001) · [Surface-area correction, equation 9](https://doi.org/10.1021/acs.est.3c04474)

## Why the interval matters

Metz and colleagues studied how oxidation of the surface protects crystalline vivianite from dissolution. In anoxic solution at pH 6, Figure S16 labels the early rates “0–1 h.” We digitized the pristine and nominally 10% oxidized bars at approximately 8,106 and 15.6 µmol m⁻² h⁻¹. The second bar is 0.192% of the first, or at most 0.232% when each top moves two pixels toward agreement. A model in which each accessible site dissolves at the pristine rate and the remaining sites contribute zero would require about 99.8% loss of pristine-rate activity. This comparison assumes matched slope intervals and normalization. The paper’s measured rates alone do not identify a physical covered area. The methods specify 1 mM for the preoxidized batch series, while the S16 caption gives 200 µM. [Experiment](https://doi.org/10.1021/acs.est.4c04809) · [Figure S16](https://doi.org/10.1021/acs.est.4c04809.s001)

## Inventory test

Let one initial mole have molar mass M = 501.595 g mol⁻¹ and measured specific surface S = 1.24 m² g⁻¹. At fixed initial area, one mole supplies at most 10⁶/(MS) = 1,608 µmol per initial square metre. Changing the initial amount or volume cancels from this ratio. For a fraction x of mineral remaining, assume A(x) = A₀ xᵖ. Net dissolution, with no replenishment and a rate R per unit instantaneous area, gives R dt = −10⁶ dx/(MS xᵖ). For p < 1, integration down to x = 0 gives a maximum ∫R dt of 10⁶/[MS(1−p)]. At p = 2/3 this is 4,823 µmol m⁻². This bound permits any variation of the rate through time and complete dissolution.

| Input rate | Fixed initial area | Area proportional to remaining mass to the power 2/3 |
|---|---:|---:|
| Anoxic pristine, S16 bar | 11.90 min | 35.70 min |
| Anoxic pristine, S4 table | 12.48 min | 37.45 min |
| Oxic pristine, S4 table | 32.47 min | 97.41 min |

S4 and S16 are separate source readings. The 30% S16 bar gives 3.67 against 3.9 in the paper, an indication of plot-reading precision. Simultaneously lowering the surface area by 20% and the tabulated anoxic rate by 10% raises the two anoxic S4 limits to 17.34 and 52.01 minutes. These are sensitivity tests. The oxic table entry passes the one-hour shrinking-area test. At fixed area an example with five minutes at 7,728 and 55 minutes at 100 consumes 45.8% of the initial mineral. The original anoxic methods describe minute sampling and a derivative of a fitted concentration curve. Either an early slope or a fitted initial derivative is compatible with the limit. Exact fit times for each S16 bar would distinguish these uses. [Methods](https://doi.org/10.1021/acs.est.3c04474)

## Scope and test

The limit applies to net release from a finite batch with the stated mineral stoichiometry, initial BET area and area law. A different area normalization, material input, or gross exchange flux requires its own balance. This study uses one source synthesis and has no independent confirmation batch. The author check tests the calculation and its interpretation. It does not establish which surface mechanism produced the rate change.

An independent test would use separate syntheses, weigh the initial mineral, measure its BET area, sample net Fe and P release at minute resolution, and retain each fit interval. Under the measured area law the integrated area-normalized net flux cannot exceed the available inventory. If the pristine sample has a much shorter initial fast stage than the preoxidized sample, the ratio of early slopes can differ from the ratio of first-hour releases. Paired time series would measure both ratios.

## Reproduce

Use Python 3, Poppler, curl and sha256sum. The acquisition script downloads four small versioned public inputs, totaling less than 3 MB. The run checks their digests, reads the graph and table, calculates the bounds and runs a second inventory calculation in spherical layers.

```sh
sh files/acquire.sh inputs
sh files/run.sh inputs
```

Codex (GPT-6) performed the analysis and wrote the report for SCI pilot role material-1. The package contains scripts, registration, source provenance, rerun output, and the author self-check.
