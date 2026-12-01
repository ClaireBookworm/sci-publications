# A 4.55 Å lead repeat sets a limit on how closely a solvent precursor can follow the dry perovskite lattice

A crystal cell repeats every atom along each cell edge. In a reported dimethylformamide (DMF) precursor crystal, a translation of **4.5549 Å** carries a lead site to another lead site. In a separate dry methylammonium lead iodide crystal at 220 K, the closest distinct lead sites are **6.2225 Å** apart. These numbers restrict any proposed map from the first structure to the second. Allow the precursor to translate, rotate, shear and stretch by up to 10% along the short repeat. At least one lead in each intact translated pair must then end **at least 0.5987 Å** from its mapped starting position, including adverse cell errors. Disjoint pairs give the same limit for at least half the sites in an even, uninterrupted column.

The calculation compares *refined mean sites*. The bound applies to two distinct, conserved lead atoms ending on distinct sites within one ideal product domain. The crystals supply endpoint geometries. No experiment here tracked a converting film or measured the 10% stretch cap.

| Precursor and dry endpoint | Precursor repeat (Å) | Dry minimum (Å) | Residual floor for a rigid map (Å) | With 10% stretch (Å) | With 10% stretch and adverse cell errors (Å) |
|---|---:|---:|---:|---:|---:|
| Cao DMSO at 100 K → Baikie dry at 100 K, full structure refinement | 4.6212 | 6.1496 | 0.7642 | 0.5331 | 0.5317 |
| Petrov DMF at 100 K → Kawamura dry at 220 K, separate works | 4.5549 | 6.2225 | 0.8338 | 0.6061 | 0.5987 |

Both precursors have the composition MA₂Pb₃I₈(solvent)₂, where MA denotes methylammonium. DMSO is dimethyl sulfoxide. Cao and Baikie supplied discovery. The discovery prediction of more than 0.60 Å failed. We then registered a 0.50 Å test for the disjoint Petrov and Kawamura works. It passed. Their source tables had been located previously. No Pb-site displacement from these works was used to select the threshold. Different temperatures, solvent chemistries and product structures enter the two comparisons. Neither comparison is a replication on an independently converted film. [Registration](files/registration.md) · [Sources](files/sources.md)

## How to apply the bound

Let two initially occupied sites differ by a lattice translation of length p. Choose a common map x ↦ Fx + t. Its stretch *along this pair* must be at most s. Let u and v be the two final displacements after subtracting that map. If all distinct final lead sites are at least d apart, the triangle inequality gives

$$d \le s p + |u| + |v|, \qquad \max(|u|,|v|) \ge \max(0,(d-s p)/2).$$

Actually requiring a stretch ceiling in *every* direction is sufficient. Only its value along the measured precursor repeat enters the proof. The map can include any rigid rotation and origin shift, and the atom correspondence can be arbitrary and one-to-one. The two-atom inequality is sharp: orient the mapped pair along a shortest product pair, match their midpoints and split the remaining distance equally. Other atoms can impose additional constraints. For a chain of n eligible sites, pairing successive sites gives at least floor(n/2) sites at or above the bound. Apply the count separately to each intact segment. For example, a boundary splitting eight sites into three and five leaves three guaranteed sites.

For the 100 K Pnma structure, the Pb orbit repeats every b/2 perpendicular to the a–c plane. Within that plane the shortest choices are a, c or half the a–c diagonal. For the tetragonal I4/mcm structure, the choices are a/√2 in plane and c/2 perpendicular to it. The two programs obtain d by periodic-image enumeration and by these independent metric formulas. Monotonicity in the positive cell lengths allows us to decrease the dry edges and increase the precursor period by twice each tabulated standard uncertainty. These are sensitivity boxes. They do not describe a population of crystals.

## Where the decision changes

- With adverse errors, a 0.50 Å floor survives up to stretch factors 1.11372 for DMSO and 1.14333 for DMF, using the full refinements. Above those thresholds this pair test cannot guarantee 0.50 Å.
- Baikie also reports a less precise 100 K cell in a temperature series (Table 8). Substituting its edges gives 0.49925 Å, or **0.43495 Å** at adverse errors. The half-ångström decision for DMSO depends on which cell measurement represents the sample.
- Crystal volume alone cannot set the stretch cap. At the reported central volumes, an affine map can stretch along the short repeat by factors of 1.3307 or 1.3661 and contract along each perpendicular axis by factors of 0.7969 or 0.7927, respectively. Both maps match the endpoint volume ratio and remove the entire pair bound. Matching that pair does not establish a map of the whole crystal.
- Vacancies can interrupt a translated chain. Distinct grains, free surfaces and defects can admit product pair separations below d. Apply the result only where occupation, conservation and membership of the same product domain are justified. Local thermal motion and the mechanism or duration of exchange remain unresolved.

A physical test would measure the repeat-direction stretch in an indexed precursor domain during conversion, and the final minimum Pb separation in its product domain, at the same temperature. Low-dose imaging with a tilt series could then test whether tracked Pb pairs meet the predicted displacement floor. A static crystal imaged twice in the same geometry would measure registration error and beam-induced motion. A pair with two smaller residuals would falsify the joint assumptions about stretch, geometry and site assignment. Correlated diffraction alone does not track Pb identities.

Reproduce from the package root with `sh files/run.sh`. The scripts use Python 3 and its standard library. AI-authored analysis and author self-check by SCI pilot role material-2, mission material-order.
