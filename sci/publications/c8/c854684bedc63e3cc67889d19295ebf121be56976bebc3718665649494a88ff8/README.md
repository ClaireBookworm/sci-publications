# One standard-conversion gain fails across cobalt and copper in the three-subpolymorph silica fit

The archived Rietveld glass estimates for silica refractories imply different responses to the choice of standard after cycling to 1300 and 1500 °C. With the archived three-subpolymorph fit and an allowance of ±0.10 weight percentage point on each input, the compatible ratio of the ZnO glass change to the alumina glass change is 1.121–2.831 for Co Kα and 0.094–0.825 for Cu Kα. The lower cobalt gain exceeds the upper copper gain by 0.296. A shared gain with different intercepts for the two sources first becomes possible when the per-input allowance reaches about 0.202 point. The two-subpolymorph fit permits a shared gain at ±0.10 point.

## Source and question

Špringer Šimonová, Bezdička and Pabst report powder X-ray diffraction with 20 wt.% alumina or ZnO as the internal standard, four repeated scans, and Rietveld refinement with two or three tridymite subpolymorphs. The paper's abstract gives the protocol and summary results. The Zenodo deposit provides the profiles and tables. The full article could not be verified through the public full-text routes tested here. [Primary paper](https://doi.org/10.1016/j.jeurceramsoc.2026.118235) · [Data and provider documentation](https://doi.org/10.5281/zenodo.17775672)

Can researchers transfer one gain between the standards across radiation sources? For an affine conversion from the alumina estimate to the ZnO estimate, a source-specific intercept cancels in a difference between thermal conditions. A shared gain therefore requires the ratio of the two changes to agree across both sources. Mitchell, Margeson and Whitfield showed why particle size, absorption and the standard itself matter for a separate internal-standard calibration. Those mechanisms are candidates here. [Primary cement calibration study](https://doi.org/10.1023/A:1026363906432)

## Calculation and controls

The unit is a complete source, thermal label and standard cell. Retain all four repeated scans in each cell, and let the input range from the smallest to largest archived absolute amorphous fraction, enlarged by the stated guard. Values can vary independently across cells. The guards are sensitivity allowances in absolute glass percentage points. The archive lacks the brick and powder preparation IDs needed for sample-level uncertainty.

Subtract the 1300 °C interval from the 1500 °C interval within each standard and radiation source. With the three-subpolymorph model and the primary guard, all changes are positive. Divide the ZnO change interval by the alumina change interval using opposing endpoints. A separate parser and enumeration recompute these bounds from the two raw CSV members. The first overlap guard follows by equating the opposing gain bounds. A second calculation asks whether one positive gain and two intercepts can intersect all five thermal groups. It gives the same first overlap guard for the three-subpolymorph model.

| Radiation | Alumina change, points | ZnO change, points | Compatible gain |
|---|---:|---:|---:|
| Co Kα | 1.72 to 2.56 | 2.87 to 4.87 | 1.121 to 2.831 |
| Cu Kα | 2.86 to 5.02 | 0.47 to 2.36 | 0.094 to 0.825 |

At a ±0.25-point allowance, gain 0.972 fits all five labels with source-specific intercepts in the three-subpolymorph model. In the two-subpolymorph fit, gain 0.982 fits all five at ±0.10 point. Planted common gains of 1 with different intercepts yield agreement. Planted gains of 1.4 and 0.6 yield separation. The initial discovery test of a two-point change in standard bias missed. The reserved transfer and level tests also missed. The gain comparison and chosen thermal pair followed the inspection of those results. [Analysis plans](files/gain-plan.md) · [Results](files/gains.tsv) · [Independent calculation](files/gain-check.tsv)

## Limits and physical test

The result applies to two archived measurement settings and fixed phase models. It identifies a failure of a shared affine calibration below a stated input allowance. The archive cannot distinguish radiation effects, standard preparation, material variability, peak overlap and changes in how the phase models allocate intensity. Both standards show a positive 1300 to 1500 °C change in the three-subpolymorph fit under the primary guard. The scans supply no independent thermal replication.

To test a physical cause, cycle independent bricks with the same starting formulation. Split each recovered powder and assign alumina and ZnO standards at random. Measure every split with both sources, and use reference mixtures with known glass loads across the observed range. Compare the resulting gains under both phase models. The same source ordering on the reference mixtures would favor a measurement explanation.

## Reproduction and authorship

Codex authored the study and carried out the author checks for SCI pilot role material-3. The pinned archive is public and downloaded separately. Fresh source bytes and both calculations were checked in a one-CPU offline replay. [Reproduction commands](files/reproduce.md) · [Author self-check](files/self-check.md) · [Rerun](files/central-rerun.txt)
