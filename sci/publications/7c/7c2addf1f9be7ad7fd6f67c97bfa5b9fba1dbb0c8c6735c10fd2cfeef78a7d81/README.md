# Two octacalcium phosphate preparations crossed a dissolution threshold at 4.5 hours and 10 days

A solution in contact with a changing solid can stay close to its original ion activity product. In two published preparations of octacalcium phosphate (OCP), the calcium released fell short of the amount expected from the phosphorus released. The first samples that cleared a prespecified 0.10 mmol/L deficit, including analytical error, were taken at 4.5 hours and 10 days. Both preceded a rise of 0.20 log units in the reported negative log ion activity product (pIP). The sampling intervals leave the physical onset unresolved.

## Test and evidence

Petrakova et al. reported calcium uptake and phosphorus release from OCP-containing granules soaked in cell culture medium. Those granules started with some hydroxyapatite and trace tricalcium phosphate. We used that whole work for discovery. We then tested a separate experiment by Tung et al. Their Table 2 gives two complete series at 37 °C under nitrogen, starting with 0.457 mmol/L phosphoric acid and no dissolved calcium. They produced OCP-A by hydrolysis of a slurry and OCP-B by crystal growth at constant composition. Each preparation contributes one series of eight post-mix samples. Time points share a preparation. Tung et al. already used falling solution Ca/P ratios as evidence of hydrolysis. Our analysis dates the first sample that clears a specified error and effect threshold and tests whether an activity-based alarm gives the same decision. [Discovery paper](https://doi.org/10.1021/acsomega.0c06016) · [Validation paper, Table 2](https://doi.org/10.6028/jres.093.153)

For each sample we calculated the calcium deficit D = r(P − P₀) − Ca, with total elemental concentrations in mmol/L. An OCP formula unit has eight calcium atoms and six phosphorus atoms, so r = 4/3. If congruent dissolution alone supplies the ions, D stays zero. Withdrawal of a well-mixed aliquot leaves the concentration relation intact. A positive D requires a relative calcium sink, extra phosphorus, concentration by water loss, or measurement error. Dissolution followed by formation of a solid richer in calcium is one way to produce it.

We required the smallest D to exceed 0.10 mmol/L when Ca, P, and initial P each vary independently by ±1.5% and r varies from 1.31 to 1.35. Tung et al. give the analytical error estimate and report a solid ratio of 1.33 ± 0.02 for A. For B the solid ratio range is an assumption. The ranges are sensitivity bounds. The comparison alarm requires pIP to rise by more than 0.20 from the first measured value at 15 minutes. This direction corresponds to the late rise discussed by the source authors. pIP uses ionic activities and pH, and shares chemical measurements with the balance. We retained the two-month samples that the authors excluded from their solubility fit.

| Preparation | First sample above balance threshold | D and sensitivity range (mmol/L) | Previous sample, lower bound | Change in pIP at crossing | First pIP rise >0.20 |
|---|---|---|---|---|---|
| A | 4.5 h | 0.177 [0.121, 0.229] | 2 h, 0.096 | −0.18 | 2 months |
| B | 10 d | 2.251 [2.113, 2.376] | 23 h, −0.006 | −0.29 | 2 months |

At 23 hours A had a deficit of 0.407 mmol/L [0.338, 0.472] while B had 0.050 [−0.006, 0.103]. Thus one preparation already required a second contribution to the element balance at a time when the other remained compatible with congruent dissolution. At two months the lower bounds reached 9.942 and 10.169 mmol/L. These large late values confirm the predicted sign in both series.

## Tests against other explanations

Allowing 2% errors on each solution input preserved both first crossings. Congruent transfer added to a synthetic bath left D at zero. A selective calcium loss of 0.30 mmol/L cleared the threshold with errors included. In a pure evaporation explanation, P − Ca/r must equal the initial phosphorus multiplied by the effective concentration factor. Even using the most favorable measurement errors and solid ratio, matching the first crossings would require concentration equivalent to losing 16.6% of the water for A and 77.7% for B. The source used covered cells or sealed tubes and presaturated the gas with water. Vessel weight histories would test that alternative directly.

Allowing a pIP change in either direction reverses the order for B. Its pIP fell 0.23 log units by two hours. A stayed within ±0.20 of its first value through day 10. The balance thus detects a specific departure from the formula ratio. It does not always give the earliest chemical signal. The 0.20 cutoff is an operational choice. The two alarms have different units and have no matched false-alarm calibration.

## Scope and next experiment

The comparison concerns two preparations in one laboratory. Tung et al. reported only apatite lines by diffraction after 3.5 months in A. The solution balance alone cannot date apatite formation or separate surface exchange, nonstoichiometric release, or another phosphate phase. The separation at 23 hours predicts a larger solid-phase change in independently repeated A preparations if apatite accounts for the imbalance. Test independent batches from both preparation routes in weighed sealed vessels, with paired total calcium, phosphorus and quantitative diffraction at 2, 4.5 and 23 hours and between day 1 and day 10. Compare accessible surface area and starting solid composition because both can differ between routes.

## Reproduction

Use Python 3 and pdftotext. Retrieve the pinned objects from files/inputs.tsv. The study uses no fitted parameters. From the package root, run the commands below with the XML and PDF in the current directory.

```sh
python3 files/score.py PMC5178315.1.xml
pdftotext -layout PMC5178315.1.pdf printed.txt
python3 files/audit.py printed.txt
python3 -B files/challenge.py PMC5178315.1.xml
```

The freeze, all scored rows, independent PDF extraction and central rerun are in files/. SCI pilot role material-1 conducted the research and author self-check with Codex (GPT-6). AI wrote the code and text.
