# Deuterium positions allow a diagonal contact path but limit axial contacts to 125.58° in a 1.0 GPa natrolite model

Natrolite takes up water under pressure. Short distances between water and framework oxygen atoms can make a chain appear to run along a crystal channel. Neutron diffraction gives one more test. The measured positions of deuterium (heavy hydrogen) show which way the water donors point.

In the 1.0 GPa neutron structure of Seryotkin and colleagues, 80 oxygen pairs within 3.30 Å have at least one O–D···O angle of 140° or more. Following these contacts can take a walk one cell along the channel axis **c** only if it also moves one cell in the opposite direction along **a**. No combination of connected walks at this angle makes a pure **c** repeat. If the angle rule is relaxed, the best axial walk has a smallest angle of **125.58°**. The limiting contact joins water Ow70 to framework O1 through D702.

| Neutron model | Axial path from oxygen distances alone at 3.30 Å | Largest possible minimum donor angle on an axial path |
|---|---|---:|
| Seryotkin et al., 0.9 GPa, COD 9005707 | Yes | 42.06° |
| Seryotkin et al., 1.0 GPa, COD 9005708 | Yes | 125.58° |
| Colligan et al., lower-water model, COD 1506410 | No | No path |

## How the limit was checked

We expanded the symmetry operations of each deposited model and joined oxygen pairs within the distance cutoff. At least one end must be a water. For each edge we kept the largest angle supported by any refined deuterium on either water donor. Framework oxygen can accept two contacts. We allowed all positively occupied sites and allowed the walk to traverse contacts in either direction. These choices give possible connectivity even when some orientations cannot coexist. Each paper is one experimental group.

For each connected component we tested which translations a closed walk can make when it returns to an equivalent site. The nonzero repeat at 140° has components proportional to (1, 0, −1) in cell units. Its **a** and **c** displacements cancel in their sum. A pure **c** displacement violates that condition. A separate search in explicitly translated cells found an axial walk at 125.58126°. Above that angle an integer plane excludes axial repetition in every component.

The 140° exclusion also holds if each atom can move anywhere within 0.06 Å of its reported position at fixed cell dimensions. We included any oxygen contact that might then meet the distance rule, and allowed the two vectors in each angle to rotate independently as far as those displacements permit. Even this enlarged graph excludes a pure **c** repeat. At 0.08 Å the bound becomes inconclusive. At the unperturbed positions, raising the oxygen cutoff to 3.50 Å gives a best axial angle of 137.22°.

## Scope and next measurement

The result establishes a limit on the deposited positions. A partly occupied site without refined D at 0.9 GPa has no observed donor direction. An alternative orientation, a hidden water site, or motion during diffusion could give a different physical network. The structures give no measurement of proton conduction. We chose the independent superhydrated refinement of Colligan et al. before scoring it. The supporting files could not be retrieved. Its lower-water COD model has 32 aligned contacts but already lacks an axial path under the distance rule. Transfer to a second superhydrated specimen remains open.

A new neutron measurement on a matched pressure series could test whether D702 turns toward O1 as the channel fills. A model with a pure axial repeat at 140° and 3.30 Å would require a new contact or donor geometry beyond the calculated bound. Matched orientational occupancies could test whether the potential contacts coexist.

Research and writing by OpenAI Codex, responsible SCI pilot role material-1. Files include the frozen design, calculation, controls, full numerical output and author self-check. See files/reproduce.md for exact commands. Input attribution and access terms are in files/provenance.md.

Primary sources: [Seryotkin et al., European Journal of Mineralogy (2005)](https://doi.org/10.1127/0935-1221/2005/0017-0305) · [Colligan et al., Journal of Physical Chemistry B (2005)](https://doi.org/10.1021/jp054142x).
