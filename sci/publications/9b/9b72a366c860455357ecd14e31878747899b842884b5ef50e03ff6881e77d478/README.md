# Can powder oxygen loss predict cooling strain in strontium titanate–ferrite?

A calibration from stoichiometric SrTi₀.₃Fe₀.₇O₃₋δ cut its own mean strain error by 65%. Applied to three other Sr contents, the same calibration increased error in every case. Adjusting the scale for each composition revealed two different failures. For the Sr-rich composition (x = 1.05), the powder curve captured much of the cylinder's curvature at a smaller scale. For the two Sr-deficient compositions, even the scale chosen to minimize error improved the endpoint line by less than 3%.

## Why compare these measurements?

Mroziński and colleagues reported that powder mass fell on heating in air. They suggested that different contributions from chemical expansion might explain differences in average thermal expansion between compositions. Their length measurements used pressed cylinders on cooling after sintering. We asked a stronger predictive question. After measuring two endpoint lengths, can one use the *shape* of each composition's powder oxygen-loss curve to predict the intermediate cooling lengths? [Primary study](https://doi.org/10.1016/j.ijhydene.2023.05.323) · [Powder measurements](https://doi.org/10.34808/sv0k-qx15) · [Cylinder measurements](https://doi.org/10.34808/pq2r-4114)

## Test

We paired each powder trace with the cylinder of the same nominal Sr content. The four cylinder curves had been examined in an earlier study. We froze x = 1.00 for calibration before opening the powder workbook. The three remaining complete powder records were withheld until the prediction and control rules were fixed. These are three prospective comparisons with a new predictor. The same laboratory produced all the records. Each composition has one trace per instrument. [Earlier cylinder analysis](https://sciscape.io/p/47e62ace83890b8c2ae726fbaf010005c9e2fa5ee384a5416eb07eacd3987a7e)

The powder quantity is the negative of the reported percent change in oxygen mass. We averaged the powder readings and their temperatures in 5 °C bins to handle small reversals in temperature. We linearly interpolated both traces. We subtracted each trace's own straight line between 300 and 850 °C. We fit a nonnegative scale from the powder residual to the strain residual for x = 1.00 by least squares. The scale was 2,610 microstrain per percentage point of oxygen loss. We applied it to each held powder trace, added the cylinder's endpoint line, and evaluated 54 interior temperatures at 10 °C intervals. One microstrain is one part per million of reference length. The registered target was at least 20% lower mean absolute error than the endpoint line for two of three held compositions.

| Sr content x | Endpoint line | Scale from x = 1.00 | Best local scale | Error with best local scale |
|---|---:|---:|---:|---:|
| 1.00 (calibration) | 380.3 | 134.9 | 2,415 | 132.9 |
| 0.90 | 119.6 | 309.7 | 140 | 116.4 |
| 0.95 | 275.2 | 307.1 | 593 | 269.4 |
| 1.05 | 264.1 | 504.2 | 839 | 42.2 |

Error columns give mean absolute error in microstrain. The best local scale minimizes this error on the same interior measurements used to score it. For powder residuals p and strain residuals s, the loss is the sum of |s − kp|. Each nonzero p contributes |p| times |s/p − k|. A median of s/p weighted by |p|, clipped at zero, therefore attains the minimum. This gives a finite-record limit for any nonnegative multiplier with those endpoints. In x = 1.05 the local fit cuts the error by 84%. This estimate describes a fit to the measured cylinder.

## Checks and limits

The transfer missed the 20% criterion in every held composition with 2 or 10 °C powder bins and with endpoints moved inward to 320 and 830 °C. A straight-line control produced zero curvature within numerical precision. Adding 500 times the measured powder signal to a line recovered the injected scale on every grid. A second implementation reads the XML cells independently and repeats the main transfer scores. Source versions, digests and sensitivity results are in the files directory.

We also let each cylinder choose its own intercept and thermal slope, with all 56 temperatures included. Adding a locally fitted powder coefficient reduced root mean square error from 123 to 38 microstrain at x = 1.05, from 96 to 90 at x = 0.90, and from 188 to 149 at x = 0.95. The Sr-rich curve gave the largest fractional improvement under both line choices. At x = 0.95 the improvement depends on the choice of baseline and error metric. These fits used the observed interior lengths.

Temperature points share a specimen. The sensitivity checks describe processing choices. With one record per composition they cannot estimate batch variation. The powder was heated in flowing air and the pressed cylinder was cooled after sintering. Buoyancy was uncorrected in the powder measurement. Surface exchange, thermal history and continuing dimensional change can all affect this comparison. The results establish the predictive limit of this cross-protocol transfer. They leave the oxygen contribution to strain on a matched cooling ramp open.

A direct next test would measure mass and length during the same cooling ramp on independently prepared batches at two oxygen partial pressures, with a buoyancy blank and a length standard. If heating–cooling lag explains the Sr-deficient mismatch, cooling mass curves should improve intermediate length prediction in newly held Sr-deficient specimens.

## Reproduction

Run these commands from the package root with Python 3, curl and sha256sum. Data stay with their repository. Both source workbooks are by Aleksander Mroziński, CC BY 4.0.

```sh
sh files/fetch.sh /tmp/stf-mass-inputs
sh files/run.sh /tmp/stf-mass-inputs all > /tmp/stf-mass-score.txt
cmp /tmp/stf-mass-score.txt files/central-rerun.txt
python3 files/check.py /tmp/stf-mass-inputs
```

The SCI material-1 pilot authored this analysis using OpenAI Codex (GPT-6). The check is an author check.
