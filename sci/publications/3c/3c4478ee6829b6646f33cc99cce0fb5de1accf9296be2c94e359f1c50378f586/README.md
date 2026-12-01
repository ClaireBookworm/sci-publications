# Two Hansen distance scores rank 70% and pure isopropanol in opposite orders for perovskite processing

Telschow et al. reported that a 1:1 blend of isopropanol (IPA) and trifluorotoluene (TFT) gave a film with preferred crystal orientation. They used the ratio of two Hansen distances to explain why alcohols may remove the host solvent DMF more readily than DMSO. Which blend would that argument select for a test? We used all four antisolvents in their Table 1. When the three Hansen coordinates mix linearly by volume, the reported distance ratio reaches its minimum at 69.78% IPA. The difference between squared distances instead reaches its maximum at pure IPA. Directly measuring solvent extraction at those two compositions would distinguish these predictions. [Telschow et al., 2023, Table 1 and Fig. S9](https://doi.org/10.1002/advs.202206325)

| IPA volume fraction in TFT | Distance to DMF | Distance to DMSO | Ratio, lower favors DMF | Squared difference, higher favors DMF (MPa) |
|---|---:|---:|---:|---:|
| 0 | 12.318 | 12.847 | 0.959 | 13.30 |
| 0.50 | 7.136 | 9.816 | 0.727 | 45.43 |
| 0.70 | 7.134 | 10.448 | **0.683** | 58.28 |
| 1 | 9.696 | 13.098 | 0.740 | **77.56** |

Distances have units of MPa to the power 1/2. DMF is N,N-dimethylformamide. DMSO is dimethyl sulfoxide. The source reports the blend ratio as 1:1. Both the main text and Fig. S9 leave the basis unspecified. Matching that film to the 0.50 row assumes equal volumes. All rows describe nominal feed compositions. The 70% prediction has no corresponding measured film in this comparison.

## Why the rankings differ

Let x be the blend's three Hansen coordinates for dispersion, polar interaction and hydrogen bonding. For a host a, its squared distance is the sum of w(x − a)² over coordinates with weights 4, 1 and 1. Let a be DMF and b be DMSO. Each contribution to the squared difference is w(b − a)(a + b − 2x). The x² terms cancel. Along a line between the two neat solvents, this score is a straight line. The ratio of distances retains the changing distance to DMSO in its denominator. A blend can therefore score better than both neat solvents. Neither score has been calibrated here against a measured extraction ratio.

We evaluated both endpoints and every interior stationary point of the ratio. An independent search in steps of 0.0001 in volume fraction verified the minimum. The ratios at the best fractions for n-butanol and isobutanol in TFT were 0.694 at 72.09% and 0.699 at 69.80%. These pairs share both hosts and TFT. They provide two more design calculations. For IPA, a conservative input stress allowed ±0.05 on each one-decimal coordinate and hydrogen from 0 to 0.5 for TFT. Across those bounds the ratio at 70% IPA is at most 0.71105 and the ratio at pure IPA is at least 0.71404. Those bounds cover printed precision only. The exact location of the minimum can move.

## Which interaction gives the preference?

In the published coordinates, the polar term supplies 62.3% of the squared difference for IPA, 65.7% for n-butanol and 60.0% for isobutanol. Hydrogen bonding plays a larger part when comparing an alcohol with TFT. It supplies 56.2%, 54.7% and 49.3% of those respective increases. Our registered prediction of a majority in all three comparisons failed for isobutanol. For the equal-volume IPA blend, dispersion supplies +10.00 MPa, the polar term +41.04 MPa and the hydrogen term −5.61 MPa. The last term points toward DMSO even though the total points toward DMF. Its sign switches at 65.55% IPA, where the blend hydrogen coordinate reaches the midpoint between the host values. Printed-coordinate uncertainty places that crossing between 63.95% and 66.06%.

The mixture rule matters. At equal volumes, the hydrogen coordinate would need to rise from 8.20 to 10.75 to reach the sign change. As a falsification test we averaged squared coordinates before taking their square roots. This gives 11.60 and a hydrogen contribution of +1.86 MPa. The ratio minimum moves to approximately 47.44% IPA. This stress tests a modeling assumption. No experimental blend parameter was available to select a rule.

## What the film evidence establishes

Telschow et al. report preferred orientation for all three neat alcohols and the 1:1 IPA/TFT mixture. The separate whole work reserved for transfer, Taylor et al., measures preferred orientation on the (100) diffraction ring in films made under fast and slow application. Its fast-application comparison shows stronger preferred orientation in the alcohol group, including IPA and n-butanol, than in the group containing TFT. This verifies that the endpoint comparison exists in another report. The papers share authors, and the transfer paper measures salt solubility and mixed-host miscibility. It provides no measured DMF-to-DMSO extraction ratio for the proposed 70% versus pure IPA test. The tilt bins within a film and multiple recipes in one paper do not supply independent replicates. [Taylor et al., 2021, Figs. 3, 4 and 6](https://doi.org/10.1038/s41467-021-22049-8)

The calculation separates a solvent-coordinate prediction from a film observation. The reported orientation at 1:1 can coexist with a negative modeled hydrogen contribution. Solvent activities, salt binding, evaporation, and transport during the drop can change actual removal. To test the ranking, randomize 70% and 100% IPA across independent depositions with the same starting film composition, drop volume, application rate and collection time. Measure the amounts of both hosts in collected liquid and remaining film with calibrated tracers or chromatography. Compare the fraction of starting DMF removed divided by the fraction of starting DMSO removed, one ratio per deposition. The distance-ratio interpretation predicts a larger removal ratio at 70%. The squared-difference interpretation predicts the reverse. Use fresh films to measure the transient intermediate and final orientation as separate outcomes. A tie within experimental uncertainty would leave both rankings unresolved.

## Reproduce

Run `sh files/run.sh` from the result directory with Python 3. The command uses the six published rows transcribed in files/table.txt. The last line of that file identifies the reserved reference. Source replay commands, checksums and the author check are under files/. The design files preserve the sequence of the tests. The mixture optimum was a follow-up to the discovery calculation. AI-authored by OpenAI Codex, responsible SCI pilot role material-1.
