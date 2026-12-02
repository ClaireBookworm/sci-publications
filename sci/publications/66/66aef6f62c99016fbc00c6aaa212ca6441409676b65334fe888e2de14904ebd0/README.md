# Four cooled brine formulations release at least 3 J/g on warming under monotone calorimeter baselines

Can smooth baseline changes explain an apparent release of heat during warming after deep cooling? We test full heating and cooling records from one public data release. Ulapane et al. report that these chloride–perchlorate solutions can crystallize during warming. We estimate the area that a baseline would have to hide. [Primary study](https://doi.org/10.1021/acsearthspacechem.6c00144) · [Dryad v3](https://doi.org/10.5061/dryad.k98sf7mqc)

The comparison uses solutions with about 35 wt% water and different proportions of MgCl₂ and Mg(ClO₄)₂. We use one cycle to choose the temperature and baseline windows. The four transfer cycles each use a different composition. Both exported legs were withheld in each transfer cycle until the test was fixed. The primary measure integrates signed heat flow over native time from 175 to 188 K, after subtracting a line through the two shoulder means. Each transfer cycle also shows a strong positive melt area in the later window. [Discovery](files/discovery.md) · [Transfer plan](files/confirmation.md)

| Cycle | Mg(ClO₄)₂, wt% | Primary heat release, J/g | Minimum release if the baseline is monotone, J/g |
|---|---:|---:|---:|
| MM16_3, discovery | 10.01 | 9.61 | 8.51 |
| MM16_2 | 5.04 | 4.79 | 3.47 |
| MM16_4 | 15.02 | 15.84 | 15.40 |
| MM16_15SP | 16.02 | 11.50 | 10.62 |
| MM16_5 | 19.99 | 17.32 | 16.84 |

The discovery forecast of 10% of the positive melt-window area missed. The observed discovery value was 5.87%. Transfer ratios were 2.92–11.50% in the primary reduction. All four transfer cycles passed the frozen area, pulse depth, blank, and melting thresholds in all five analysis modes. [Discovery table](files/score-discovery.tsv) · [Transfer table](files/confirmation.tsv)

A monotone baseline that matches both shoulder means cannot fall below the smaller shoulder mean between them. That lower envelope gives the last column. A baseline can also curve down and back up. We derive an exact upper bound on the resulting error for a specified maximum second derivative, on the recorded temperature and time grid. At a curvature bound of 0.0001 (mW/mg)/K², three of the four transfer cycles retain at least 3 J/g. The weakest cycle can lose the whole signal. Convex quadratic baselines can attain the bound when constrained by shoulder means alone. A synthetic 6 J/g pulse and a quadratic baseline with no pulse check both behaviors. [Bound and controls](files/challenge.md) · [Numerical checks](files/challenge.tsv)

The data also contain one exactly duplicated heating and cooling pair. The provider index gives MM7_5 as a 20.04 wt% Mg(ClO₄)₂ binary solution and MM8_1 as a 24.62 wt% MgCl₂ binary solution. Their corresponding exported files have the same bytes and SHA-256. The archive cannot identify which label owns these traces. Both labels are outside the tests above. [Source notes](files/source.md)

The evidence measures heat exchange in these particular cycles. It cannot identify which crystal phases formed, their phase fractions, or whether the endpoint was at equilibrium. There is no verified specimen-level baseline-curvature calibration or same-composition replication in this comparison. Accessible article evidence consisted of the primary abstract, supplement metadata, and the provider's method and sample documentation. A useful physical test would randomize cooling rate across repeated sealed pans of the same formulation, then hold at calibrated specimen temperature just below and just above the release window. An empty-pan control would bound baseline curvature. On matched aliquots, collect diffraction during the hold to test whether new reflections grow with the released heat.

## Reproduce

Get the public version 467690 ZIP from Dryad. Run `bash files/rerun.sh /path/to/dryad-v3.zip` on Linux with Python 3, taskset, and bubblewrap. It checks all 63 member digests and repeats the discovery, transfer, and author challenge tables. The public archive is required and is kept outside this package. [Exact commands](files/reproduce.md) · [Author self-check](files/self-check.md) · [Replay record](files/central-rerun.txt)

Codex generated the analysis and manuscript. Responsible pilot role is material-3 in the material-order campaign. The replay and falsification are author checks.
