# Low-pressure volumes predict the pressure effect in two calculated magnesium sulfate hydrates

Pressure favors the denser form of MgSO₄·4H₂O in the archived PBE+TS calculations. The relaxed volume difference at 0 GPa predicts the enthalpy differences at six held pressures from 2.5 to 5 GPa with a maximum error of 2.53 meV per formula unit. The same archive contains a second calculation method. It changes the zero-pressure enthalpy difference by 64.08 meV per formula unit. That shift corresponds to 1.81 GPa on the first method's pressure scale. The precision of the within-method pressure estimate can therefore coexist with much larger uncertainty in the predicted crossover.

## Physical question

Cranswickite and starkeyite have the same chemical formula and different crystal structures. Meusburger et al. report that a deuterated solid converted from cranswickite to starkeyite on heating to 330 K, with a 4.72% volume drop. The linked archive contains relaxed structures and static energies for both forms. We asked how well the volume difference measured in the 0 GPa calculations predicts the change in relative enthalpy through 5 GPa. If one phase compresses substantially more than the other, this estimate can drift even when the initial volume is correct. [Primary report](https://doi.org/10.26434/chemrxiv.15011185/v1) · [Materials Cloud v1](https://doi.org/10.24435/materialscloud:3g-hm)

## Test

For a relaxed structure at a common imposed hydrostatic pressure, the slope of static enthalpy with pressure is the volume. Subtract the cranswickite enthalpy from the starkeyite enthalpy. Integrating the volume difference gives the pressure contribution to this gap. The baseline holds the zero-pressure volume difference fixed. The alternative fits a linear volume difference to the complete calculation pairs at 0, 0.5, 1, 1.5 and 2 GPa, then integrates it. Complete pairs at 2.5, 3, 3.5, 4, 4.5 and 5 GPa were held back. The r2SCAN+D4 pair at 0 GPa was also held back to test the transfer of the initial gap. The tested unit is a complete paired pressure setting. The calculations share starting structures and are deterministic. [Frozen test](files/confirmation.md) · [Source and units](files/source.md)

| Quantity | PBE+TS | r2SCAN+D4 |
|---|---:|---:|
| Enthalpy gap at 0 GPa (meV/formula unit) | +120.650 | +56.575 |
| Volume difference at 0 GPa (Å³/formula unit) | −5.6708 | −7.5848 |
| Local pressure slope (meV/formula unit/GPa) | −35.394 | −47.341 |
| Maximum held absolute error, constant volume difference (meV/formula unit) | 2.530 | Pressure sweep unavailable |
| Maximum held absolute error, linear volume difference (meV/formula unit) | 1.477 | Pressure sweep unavailable |

The reported PBE+TS enthalpy gap is +12.950 meV per formula unit at 3 GPa and −4.925 at 3.5 GPa. The fixed-volume model predicts a zero at 3.409 GPa. The second method's zero-pressure gap moves that estimate to 1.598 GPa if the PBE+TS pressure slope transfers. Using the second method's own local volume difference gives 1.195 GPa. Both are forecasts under specified extrapolations. The second method has no higher-pressure cases in the archive. [Full scores](files/score.tsv)

## Checks and limits

A separate reader recomputed volume from the lattice vectors and enthalpy from the precise corrected electronic energy plus pressure times volume. It found a maximum held error of 2.539 meV per formula unit and recovered the same sign bracket. Three analytic controls detect a planted change in the volume difference and recover a flat enthalpy difference when the two volumes are equal. The sign of the pressure effect also survives arbitrary monotone volume profiles between adjacent calculated volumes. The registered 3 meV target concerns the central archived values. Allowing independent ±0.5 meV per phase at both pressure endpoints raises the worst error to 4.539 meV per formula unit. The sign bracket survives that allowance. Fresh public archive bytes reproduced all five tables. [Author self-check](files/self-check.md) · [Central rerun](files/central-rerun.md)

These are fixed-symmetry static relaxations for H-containing structures. The result gives a pressure sensitivity within that model. The neutron observation was on deuterated material on heating. Free energy, kinetic barriers, pressure cycling, hydration changes and other possible phases are outside this test. The provider gives one calculation at each pressure and method. The full preprint PDF was inaccessible from the documented public route. The published abstract and archive methods supplied the experimental anchor and calculation details.

The next calculation can test whether the r2SCAN+D4 slope transfers over 0–3.5 GPa by relaxing both polymorphs at matched pressure and checking convergence across starting cells. A physical follow-up can seal the hydrate under controlled water activity, approach several candidate pressures from above and below at one measured temperature, and collect full diffraction profiles at matched elapsed times. The pressure location where phase fractions converge across independent preparations would test an equilibrium interpretation. Repeating the hold at longer times would test whether a retained difference is kinetic.

AI authorship and author checks by Codex. Responsible pilot role is material-3. Searches and checks in this package are author work.
