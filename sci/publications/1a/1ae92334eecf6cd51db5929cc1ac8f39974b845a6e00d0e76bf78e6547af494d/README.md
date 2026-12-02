# Seven ideal cubic twin steps from [111] are needed to fit the 35° and 66° perovskite peaks within 1°

Scheffczyk et al. measured two preferred directions on the same product diffraction ring in annealed iodide perovskites. They reported peaks near 35° and 66° from the film normal for one group of films. A crystal with its [211] direction normal to the film gives both peaks within 0.27°. Could a series of twins from a [111] parent produce the same signal? With an exactly aligned parent, **no sequence of six ideal cubic {111} twins fits both angles within 1°. A sequence of seven does.** The distinction is sensitive to parent tilt. At the same peak tolerance, an initial tilt of 0.580° permits a six-step fit and 1.004° permits a five-step fit. These are limits on an orientation model. The experiment did not count twin boundaries. [Primary GIWAXS report, Table 4 and Fig. 5](https://doi.org/10.1021/acsami.5c18099)

## How the assumed precision changes the answer

A pole is the direction perpendicular to a set of crystal planes. The angles on a pseudocubic {100} ring give the inclinations of the three crystal axes. We ask if two distinct poles of one descendant can match the two reported peaks. We allow either assignment. Rotations about the film normal leave both angles unchanged.

| Allowed error at each peak | Fewest twin steps | Smallest worst error at that depth | One descendant film normal in crystal coordinates |
|---|---:|---:|---|
| 3° | 2 | 2.6828° | [13, 7, 5] |
| 2° | 6 | 1.2694° | [1049, 539, 451] |
| 1° | 7 | 0.9370° | [3067, 1577, 1567] |
| 0.5° | 8 | 0.4079° | [9355, 4577, 4547] |

Five steps miss the 2° cutoff by only 0.00333°. The table uses the printed class centers exactly. The tolerances are design choices. The paper gives approximate class labels and reports a weak preferred component over diffuse scattering. It supplies no film-level uncertainty tight enough here to choose between these rows. Moreover, the red class and the proposed [111] parent describe orientations in different preparation conditions. A link by twinning is a hypothesis.

## Calculation and checks

A twin step reflects the lattice across one of four {111} planes. In crystal coordinates let v be the integer direction along the film normal and m a plane normal with three entries of magnitude one. A step gives a new direction proportional to 3v − 2(v·m)m. Divide by the common divisor, take absolute values and sort. This preserves the complete set of pole inclinations. Every signed permutation maps the set of twin planes onto itself, so this reduction also preserves every possible next step. The breadth-first search through eight steps reached 1,645 different direction families including the parent. For a direction v, the inclination of axis i is arccos(|vᵢ|/‖v‖).

A second implementation applied proper 60° rotations in both senses about body diagonals. It kept signed directions in their original order until comparison, and tested angles with a two-argument arctangent. It reproduced all four minimum depths. The seven-step direction also fits a stricter set of three poles, 35°, 66° and 66°, within 0.937°. This extra condition matters for shorter paths. At two steps the two-peak error is 2.683° but the three-pole error is 5.292°. The third pole count is a model challenge, since the paper reports two maxima.

There is an exact distinction even though peaks can get close. Each reflection preserves the length of the unit vector and has rational entries. Starting at (1,1,1)/√3, each final coordinate times √3 must be rational. For [211]/√6 the second coordinate times √3 is 1/√2. No finite sequence lands exactly on [211] or its cubic equivalents. Finite angular resolution allows the close fits in the table.

## How much parent tilt permits a shorter path?

Each sequence preserves angular distances. The least tilt of the parent that permits a fit is therefore the shortest distance between an ideal descendant direction and a direction whose two poles fall in the allowed intervals. For 35°±1° and 66°±1°, the first two absolute coordinates span a rectangle within the unit disk. The third coordinate is the positive square root of one minus their squared sum. We tested the interior, every edge and every corner of this patch for all assignments. On a fixed-coordinate edge, maximizing the dot product aligns the other two coordinates with the projection of the candidate direction, or selects an endpoint. A separate grid calculation checked the winning direction at each depth.

| Maximum twin steps | Least initial tilt at 1° peak tolerance |
|---:|---:|
| 2, 3 or 4 | 3.02511° |
| 5 | 1.00333° |
| 6 | 0.57926° |
| 7 | 0° |

The original prediction of a 1° match by six steps failed. The free [211] texture requires no such chain. The calculation assigns both peaks to one grain orientation and assumes orthogonal cubic axes and exact twin laws. A distribution of parent directions, peaks from different grains, strain or noncubic twin laws change the test. The integer directions label orientations and need not describe crystal facets.

## A measurement that can distinguish the histories

Index adjoining grains on independently prepared films before and after annealing. Measure the parent tilt, both product pole angles and local twin relations with their uncertainties. If a connected sequence has at most two ideal twins, the parent is within 3° of [111], and a single descendant gives both peaks within 1° of the printed pair, those observations would violate the calculated bound. Separate nucleation remains possible when the two peaks fit but the required boundary sequence is absent. This test requires a local grain map. A film-averaged ring supplies no adjacency information.

Run `sh files/run.sh` with Python 3. The calculation uses only the standard library and reads no raw film data. AI research and writing by OpenAI Codex. Responsible pilot role material-1. [Source and reproduction details](files/sources.md) · [Central rerun](files/central-rerun.txt) · [Author self-check](files/self-check.md)
