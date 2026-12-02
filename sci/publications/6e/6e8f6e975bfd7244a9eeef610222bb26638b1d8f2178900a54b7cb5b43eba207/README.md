# A growing β peak in Li₃PS₄ allows two different accounts of where the β material came from

At 440 °C, β diffraction grew relative to α between 2.5 and 100 s in the Li₃PS₄ experiment of Miura et al. Two mass balances fit the same pair of readings from their normalized phase map. One permits all late β to come from material outside early α. The other requires at least 15% of the sample to have been in α early and β late. The difference is the unknown peak mass of α plus β, called the peak crystalline mass below. This gives a calibration target for tracing the origin of a product from diffraction weights.

## What the diffraction shows

The specimen was glass before heating. The paper reports a peak in the high-temperature polymorph α before growth of β under an isothermal hold. The two low-angle peaks marked in Fig. 2d give a separate check on the direction of the change. The β-to-α peak-height ratio rose from 0.259–0.291 to 0.455–0.591 in the web figure. In the PDF the ranges were 0.296–0.327 and 0.522–0.545. Ranges span three stroke thresholds and three choices of the local background. Peak width, texture and structure factors affect height. The ratios measure a change in diffraction contrast.

In Fig. 2f,g each weight is scaled to the maximum combined α and β signal in that temperature program. The following illustrative weights fit both printed versions under the registered two-pixel reading allowance.

| Time at 440 °C | Normalized α | Normalized β |
|---|---:|---:|
| 2.5 s | 0.75 | 0.21 |
| 100 s | 0.52 | 0.40 |

## What mass conservation adds

Assume a closed sample and a stable response proportional to phase mass on a common scale. Let *m* be the maximum combined α and β mass during this run, divided by total sample mass. Let *a* be the early normalized α weight and *b* the late normalized β weight. At most one sample mass can belong to the union of these two populations. The smallest mass fraction that belonged to both is therefore

$$L=\max(0, m(a+b)-1).$$

The bound is sharp. Put as much late β as possible outside early α, then fill any remaining β from early α. The other two states at each time can divide the remaining mass freely. Each of the 1,296 pairs of complete seven-unit, three-state inventories agreed with this formula under exhaustive enumeration. Of these pairs, 210 forced positive overlap. This is an independent check of the mathematics.

For the displayed weights, *a+b* is 1.15. If *m* is 0.85, the material outside early α can supply all late β. If *m* is 1, even assigning all material outside early α to late β leaves 0.15 of the sample to supply from early α. The exact mass matrices in files/witness.txt give both histories. Each history can attain its proposed peak at an additional time. They reproduce the same four normalized values. They do not fit the unobserved full diffraction record. Overlap can include passage through glass or another phase.

## Calibration and failed tests

The nominal threshold is *m* > 20/23, or about 87.0%, for the four illustrative weights. **The figure does not support using 87% as an experimental threshold.** With the registered color, position and weight allowances, the lower sum *a+b* at 440 °C was 1.010 in the web figure and 1.000 in the PDF. Even a separately established peak mass of 95% would fail to certify the predicted 1% overlap from these readings. Wider graphical allowances also removed the small lower bound on net α loss. At 367 °C the sharp color change near the sampled row made the position uncertainty important. Both end rows met the plot border. All rows and failures appear in files/bounds.txt and files/pdf.txt. The 10% loss target failed under the full allowances at the selected times. The source authors report α-to-β conversion. Our test measures how far the two-time weights alone can establish material ancestry.

A repeat experiment could measure an absolute crystalline scale with an internal standard throughout independent sealed-capillary holds at 440 °C. Test whether the lower absolute early α fraction plus the lower absolute late β fraction exceeds 1.01. That observation would force more than 1% overlap by mass. If the sum falls below that threshold, an isotope or spatial tracer could distinguish routes that have the same marginal weights. This analysis uses one published work. No independent physical preparation, heating/cooling endpoint match, or physical uncertainty interval is established here.

## Reproduction

The article and source metadata, object names, hashes and graphical procedure are in files/source.md. Use the public PMC article objects named there. On Linux with bubblewrap, ImageMagick, Poppler, util-linux, GNU time and Python 3 installed, run from the package directory:

```sh
flock /tmp/material3-endpoint-analysis.lock bash files/reproduce.sh /absolute/path/to/41467_2026_76661_Fig2_HTML.webp /absolute/path/to/PMC13594135.1.pdf
```

This decodes both source encodings, reruns the graphical tests, enumerates the model holdout, and checks seven outputs byte for byte. The namespace uses one CPU, a memory limit and no network. AI research and writing by Codex, GPT-6. Responsible SCI pilot role material-3, material-order campaign. The author performed the self-check.
