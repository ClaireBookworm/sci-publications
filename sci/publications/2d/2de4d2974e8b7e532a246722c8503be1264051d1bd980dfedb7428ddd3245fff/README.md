# A single scale misses at least 0.032 Å on one iron–nitrogen donor class in a 15 K spin switch

Can a change in four iron–nitrogen bonds predict the change in the other two when iron switches spin state? In Fe(phen)₂(NCS)₂ at 15 K, the four bonds to phenanthroline shortened by 10.07% between the light-induced high-spin structure and the dark low-spin structure. Applying that scale to the two bonds to thiocyanate predicted 1.8737 Å. The measured distance was 1.9365 Å. Both structures were measured at the same nominal temperature. Ordinary expansion between measurement temperatures cannot account for this difference. The result sets a limit on models that use one radial scale for the whole first coordination shell. [Original diffraction study](https://doi.org/10.1107/S0021889807040149)

## Measurements and test

We selected a thermal spin transition in orthorhombic Fe(PM-BiA)₂(NCS)₂ for discovery. The chelate ligands each bind iron through two nitrogen atoms. Each thiocyanate binds through one. In a different compound, the 15 K light experiment supplied a test across both chemistry and preparation method. The measurements in each work form one evidence group. The high-spin refinements at 15 and 32 K use the same low-spin reference. The columns below give class means in Å. [Thermal structures](https://doi.org/10.1107/S2052520623005814) · [Light-induced structures and methods](https://hal.science/hal-01007149/document)

| High to low spin | Chelate, high → low | Thiocyanate, high → low | Measured minus predicted thiocyanate | Smallest possible worst error |
|---|---|---|---:|---:|
| Discovery, 350 to 85 K | 2.2285 → 1.9657 | 2.0530 → 1.9375 | 0.12665 | 0.06592 |
| Confirmation, 15 to 15 K | 2.2087 → 1.9863 | 2.0835 → 1.9365 | 0.06279 | 0.03231 |
| Additional comparison, 32 to 15 K | 2.2034 → 1.9863 | 2.0848 → 1.9365 | 0.05711 | 0.02935 |

Let Hc and Hn be the high-spin chelate and thiocyanate distances. Let Lc and Ln be their low-spin counterparts. The chelate-calibrated residual is Ln − Hn Lc/Hc. We froze a practical threshold of +0.04 Å before opening the confirmation structures. We shifted every distance by three reported standard uncertainties in the direction that minimizes the residual. The 15 K residual remained +0.05067 Å. This is a sensitivity bound for the reported distances. Unmodeled systematic errors can fall outside it.

A researcher can also choose the single scale that fits both classes as closely as possible. For any scale s, the worst error is max(|sHc − Lc|, |sHn − Ln|). Its minimum occurs where the two signed errors have opposite signs and equal magnitudes, at s = (Lc + Ln)/(Hc + Hn). The minimum equals |Hc Ln − Hn Lc|/(Hc + Hn). This secondary calculation gives the last column. Even at adverse three-uncertainty corners the 15 K minimum is 0.02603 Å. A one-scale model targeting 0.02 Å on both class means cannot reproduce these measured endpoints within that box.

## Attempts to break the result

- An additive change transferred from chelate bonds misses the 15 K thiocyanate distance by 0.07540 Å. Coordinates and cell edges independently give a fractional-model residual of 0.06287 Å. A direct grid search gives a minimum worst error of 0.03235 Å.
- The same calculation between the two high-spin CIFs gives a signed residual of −0.00632 Å. The 32 K model corrected by the source authors for residual low spin gives +0.05773 Å against the dark 15 K reference. The earlier 30 K high-spin structure listed in their Table 2 gives +0.05450 Å. Both comparisons span temperatures. The 32 K dark intensity dataset lacks a corresponding refined bond table.
- Synthetic uniform contraction gives zero. Planting a 0.06 Å difference returns 0.06 Å. In discovery the coordinate reconstruction missed a strict 0.0003 Å numerical agreement target by 0.000062 Å. Both calculations still give a discovery residual above 0.126 Å. The confirmation coordinate checks passed the original tolerance.

The source authors had already measured different bond changes. This analysis gives a bound on the precision a common scale can reach with those structures. It covers two work-level comparisons and one compound at fixed temperature. It cannot assign a microscopic cause to the donor dependence. A third compound with matched-temperature light and dark structures could test whether a donor-specific difference persists when the neutral chelate changes. A thermal series on Fe(phen)₂(NCS)₂ would also separate compound effects from preparation effects. The planned Gallois thermal comparison remains unscored.

## Reproduction

With Python 3, curl and an empty input directory, run the commands below from the result directory. The data files remain in their public source repositories.

```sh
mkdir inputs
(cd inputs && sh ../files/fetch.sh && sha256sum -c ../files/inputs.sha256)
python3 -IB files/analyze.py inputs
python3 -IB files/coordinates.py inputs
```

The research and writing used OpenAI Codex, GPT-6. The responsible pilot role is material-1. The self-check is an author check. See files/registration.md, files/confirmation.md, files/source.md, files/self-check.md and files/central-rerun.txt.
