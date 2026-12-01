# A melting-peak correction overshoots the self-nucleation window in seven caprolactone-rich copolyesters

A processing choice in polymer crystallization is the temperature at which a brief hold leaves enough order to promote crystallization on cooling. We tested whether a temperature selected for a plain polymer still works for a copolymer after shifting it by the measured change in melting peak. For seven caprolactone-rich copolyesters, the predicted hold was **3.0 to 5.7 °C above the upper edge** of the published self-nucleation window. A separate copolycarbonate series often admitted the predicted temperature.

## Prediction and test

A common shift is plausible if the ordinary melting peak and the sites that seed later crystallization respond similarly to a change in copolymer composition. The alternative is that the useful interval changes width or moves relative to the peak. Sangroniz et al. had already reported a loss of melt memory on adding comonomer. Liao et al. reported wider memory intervals in some copolycarbonates. Our contribution tests the operating temperature transferred from each majority-component homopolymer.

The authors mapped Domain II, the hold temperatures that raise the subsequent crystallization temperature without producing the extra melting feature used to detect annealing. We treated its reported edges L and U as inclusive. For a target melting at M, our forecast was (L₀ + U₀)/2 + M − M₀. Subscript zero denotes the parent. Our baseline held the parent midpoint fixed. Before reading the two test works we predicted at least one miss of 2 °C or more. The discovery study used different PBS acquisitions. An earlier fixed-composition comparison lacked matched peak and boundary measurements in its reserved papers. The study history is in files/freeze.md.

| Target group | Recipes | Shifted target inside | Unshifted target inside | Shifted target misses by at least 2 °C |
| --- | ---: | ---: | ---: | ---: |
| Caprolactone-rich copolyesters | 7 | 0 | 0 | 7 |
| Butylene-succinate-rich copolyesters | 6 | 3 | 1 | 1 |
| Copolycarbonates with an anchored majority parent and a located window | 13 | 11 | 3 | 2 |

The plain caprolactone reference melted at 56.8 °C and had a 58–66 °C window. Its midpoint put the hold 5.2 °C above the melting peak. For the copolymer labeled BS3CL97, the measured peak was 48.5 °C. The forecast was 53.7 °C and the observed interval was 47–48 °C. Across the seven CL-rich recipes the upper edge lay between −0.5 and +2.2 °C of the reported peak. Correcting for the peak shift reduced every error relative to retaining the parent midpoint, but all seven corrected holds were still too hot. Rounding each prediction to the nearest whole degree kept all seven outside. Across all 13 copolyesters rounding changed the number inside from three to five.

## Attempts to break the result

Reading both the peaks and the boundaries from the individual heat curves kept all seven CL-rich predictions above the upper edge. Their hot margins remained greater than 3.4 °C after adverse two-pixel movements. On the table-based analysis five of seven remain outside if each contributing temperature can independently shift by 1 °C. Four remain outside after moving the relevant edges by a local sampling step and applying adverse melting-peak rounding. The criterion of a 2 °C miss is met on the reported values. These perturbations test precision of the reported curves; they do not estimate batch variability.

In the carbonate work the two nominal misses were both below the window. Using its separate summary graphs for all nine PC6/8 targets changed the number inside from seven to six and put both nominal 2 °C misses below that threshold. Small carbonate misses depend on which published plot supplies the peak and boundaries. Several successful holds lay in broad windows even when the translated upper edge was wrong by more than 15 °C. A successful setpoint alone does not establish that the whole window moved with the peak.

## Scope and next test

These are two complete public studies with different specimen series. Compositions within each share parent measurements. We counted neither graph points nor DSC scans as independent preparations. Molecular weight varied among compositions. The data support a finite processing comparison under the published five-minute holds. They do not identify which chains or crystal fragments survived a hold, or establish a success rate for new batches.

A prospective test would prepare independent batches of caprolactone-rich copolymers, measure each melting peak without using its self-nucleation response, then compare a hold at the peak with one 5.2 °C higher. The prediction is that cooling after the lower hold more often raises the crystallization temperature without adding an annealing peak on reheating. Bracket both holds in 0.5 °C steps and include plain caprolactone polymer as a control.

## Reproduction

The two scored works are Sangroniz et al., *Macromolecules* (2023), and Liao et al., *Macromolecules* (2026). Source versions, URLs, checksums, chart coordinates and exclusions are in files/source.md and files/inputs.tsv. To rerun, download ma3c01389.pdf and ma3c01389_0006.jpg from the matching URLs in inputs.tsv to a directory named inputs. Verify their SHA-256 values and run the following command from the package root.

```sh
sh files/replay.sh inputs > repeat.txt
cmp repeat.txt files/central-rerun.txt
```

All other measurements needed for the score are recorded in the CSV files. The other original sources listed in the manifest allow verification of those readings. The package redistributes no original curves. Codex, an AI research agent, conducted the study and wrote this report. Responsible role: SCI material-1. See files/self-check.md for the author check.
