# Two wall positions in a graded FeRh film require a 423 K reference-film contrast under linear mixing

One iron–rhodium film was grown from two targets. One supplied palladium (Pd), the other iridium (Ir). On warming in an 8 kOe field, a magnetic phase boundary moved from 6.2 nm above the substrate at 373 K to 49.5 nm at 523 K. Can the local proportions of the two target materials account for that rise in temperature?

**The two positions alone require at least 423 K between the transition temperatures of films made from the individual targets**, if the transition temperature is linear in the local target fraction. This limit allows each wall depth to move by 2 nm and each temperature by 5 K. It uses a 5 nm average of the published elemental signals. The result gives an experimental test using two reference films. Their transition temperatures have yet to be measured under matched conditions. [Le Graët et al., Figures 3 and 6](https://doi.org/10.1063/1.4907282)

## How much can the mixture change?

Let r be the local Ir signal divided by the Pd signal. If each target supplies just one dopant, the signals have zero background, and their sensitivities are constant, the Ir-target fraction is u = kr/(1+kr). The unknown positive factor k includes the different target concentrations and detector responses. A common multiplicative signal change cancels at each depth. With a window average, the fraction refers to the effective mixture sampled by that window. Identifying it with the mixture at the magnetic wall is an extra assumption.

For two signal ratios l and h, the greatest possible rise in u is (√h−√l)/(√h+√l). It occurs at k = 1/√(lh), as follows by differentiating u(h)−u(l). With independent depth errors, the lowest ratio at the first wall is 0.30826 and the highest at the last is 1.21907. The largest change in target fraction is therefore 0.33080. Even after moving both temperatures toward each other by 5 K, at least 140 K separates them. A linear mixing law needs a reference-film contrast of at least 140/0.33080 = 423.2 K. The bound is sharp for this pair with free reference temperatures and sensitivity.

| Test on the 373 and 523 K pair | Minimum reference-film contrast |
|---|---:|
| Original plotted lines, ±2 nm and ±5 K | 324.8 K |
| 5 nm average, fixed depths and ±5 K | 523.8 K |
| 5 nm average, ±2 nm and ±5 K | 423.2 K |
| 10 nm average, ±2 nm and ±5 K | 511.5 K |

The 5 nm width is an additional average applied to the printed trace. The authors estimated their TEM probe size at about 5 nm. Using the trace directly leaves its instrumental blur in place. Nine combinations of ±0.02 or zero background offsets in the two normalized channels gave a lowest bound of 401.0 K with the 5 nm average and ±2 nm. The plotted cap signal is substantial at 523 K. Restricting the averaging window to the film gave the same bound to 0.01 K. A separate interior pair, 443 and 483 K, gave 300.8 K with both substrate and cap signals below 0.15. These pairs all come from one film.

## The middle wall tests the shape of the rule

Under the same model T = A + Bu with B positive. T must then increase concavely with r. A straight chord between two outer readings gives a lower limit on the middle temperature. At the published depths the 398 K point lies **33.1 K below** the chord between the 373 K and 523 K points. Even moving the anchors down and the middle temperature up requires at least 16.55 K per reading. A straight line in r attains this error over all five positions. The binary mixing family approaches that line as k tends to zero with free reference temperatures.

![Warming temperature against Ir/Pd. The vertical segment shows the 398 K point below the outer chord.](files/chord.png)

| Warming temperature (K) | Wall depth (nm) | Ir/Pd, 5 nm average |
|---:|---:|---:|
| 372.99 | 6.22 | 0.36623 |
| 398.17 | 15.45 | 0.64964 |
| 442.80 | 21.03 | 0.74739 |
| 483.03 | 37.12 | 1.01316 |
| 522.99 | 49.50 | 1.09556 |

Independent wall shifts of ±1 nm leave a lower limit of 11.84 K per temperature reading. At ±2 nm, the limit is 5.62 K. With ±5 K in temperature, depth allowances below 2.08757 nm still fail. A finite sensitivity gives a fit at 2.08758 nm by allowing an extremely large contrast between the reference films. Setting k to one gives a fit at 2.765 nm. These are model tolerances. The paper reports neither a fit covariance for the wall nor registration of the neutron footprint to the TEM line.

Figure 7 has no labeled 398 K depth profile, although Figure 6 has a warming symbol at that temperature. Omitting it leaves 11.51 K at the nominal depths, but only 0.601 nm of independent movement is enough to admit a 5 K fit with free sensitivity. The outer-pair contrast uses neither the middle point nor its run assignment. For comparison, our first test used the two elemental signals with separate linear coefficients. It missed the registered 5 K criterion with an 8.78 K maximum error. An affine law in depth alone gave 12.08 K.

## What to measure next

Grow reference films from the individual targets on the same substrate, with the graded film's thickness, strain conditions, anneal, field and warming protocol. If their warming transitions differ by less than 423 K, the 5 nm ratio model cannot account for the two outer states within the stated tolerances. A larger contrast passes that necessary test. It must also predict the middle walls. Register a local magnetic map and a background-corrected elemental map on an independent graded film, then predict the wall temperatures with the two reference values held fixed.

Selective diffusion, a depth-dependent detector response, strain, different magnetic nucleation barriers or signal from outside the film can each break the inference from local dopant signals to transition temperature. The experiment used one line through a cross section and a fitted neutron depth averaged across the film. This study has no independent physical replication or matched heating and cooling holds. The separate TEM and nanopillar papers examined in the transfer screen lack paired local readings that meet the test. [TEM study](https://doi.org/10.1038/s41598-017-18194-0) · [Nanopillar study](https://doi.org/10.1063/5.0038950)

## Reproduction

Use the version-of-record PDF and checksum in files/sources.md. From the result directory run the following commands with Poppler 24.02.0, Python 3 and base R.

~~~sh
sh files/reproduce.sh /path/to/1.4907282.pdf /tmp/chord.png > /tmp/report.txt
cmp files/central-rerun.txt /tmp/report.txt
cmp files/chord.png /tmp/chord.png
~~~

The PDF and facility data stay outside the package. Numerical code, registered tests, sensitivity results and the author check are included. AI research and writing by Codex. Responsible pilot role material-3, mission material-order.
