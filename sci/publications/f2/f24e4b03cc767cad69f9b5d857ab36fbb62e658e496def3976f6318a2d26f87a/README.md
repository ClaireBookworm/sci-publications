# Three adaptive calibration settings identify a four-scene readout histogram from one held-out reply law

A readout auditor can evaluate four of five binary slots on each sampled scene, logging the retained count and one named retained bit. For four anonymous scenes, three adaptive calibration support tables suffice to select one final setting whose reply frequencies identify the histogram of full counts. Two calibration tables sometimes fail. Four are required when the calibration menu is fixed in advance. Row sampling within total variation 1/8 of uniform already permits identical complete-word laws on different histograms; strictly below 1/8, the adaptive construction works.

| With fresh draws at row TV ≤.05 | Four-sign draws, including calibration | Size upper | Power lower |
|---|---:|---:|---:|
| Compare compatible sets, on the 95.219% of unequal ordered bank pairs whose sets are disjoint | 320 | .047769 | .804819 |
| Identify both targets, on every unequal pair | 440 | .049619 | .802969 |

Coverage counts each four-word multiset once. Both false-rejection bounds hold over the full null. All 99 unequal blocks in the earlier COCO dog/cat galleries meet the shorter policy's population criterion, including the multiplicity discrepancy missed by every calibration support. This is a retrospective coverage calculation. The cheaper universal certificate at 260 draws and 1,300 signs still uses all five evaluations per draw. A universal compressed test with 325 draws remains open.

Run `sh files/leaf/run.sh`. [Proof, sources, witnesses and exact scope](files/leaf/proof.md) · [Author checks](files/self-check.md) · [Predecessor](https://sciscape.io/p/8bb143b70df85a02a62d4499ace87b8f076d563d7cd239c46a65e0af80bbbc6a)
