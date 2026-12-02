# A shifted-peak explanation for one illuminated mixed-halide film requires a curved diffraction background

In Hoke et al.'s 60% bromide film, any mixture of copies of the pre-exposure diffraction peak shifted by up to 0.10° requires a net background that departs from every straight line by at least **0.0111 plotted intensity units**. If that background has a bounded second derivative, its absolute curvature must reach **0.352 plotted units per degree squared** somewhere in the aperture. A measured blank that stays below either limit, after accounting for the dark contribution and intensity scale, would exclude this explanation. The calculation uses one published pair of traces. [Hoke et al.](https://doi.org/10.1039/C4SC03141E)

| Complete before/after record | Full aperture in degrees, 2θ | Curvature lower bound on full aperture | Strongest bound over five windows |
|---|---|---:|---:|
| Hoke Fig. 4b, 60% Br | 28.730–30.030 | 0.2738 | 0.3520 |
| Knight Fig. 1c, 50% Br | 29.005–29.565 | 0 | 0 |

Hoke's strongest curvature bound used 29.050–30.030°. The full aperture gave the strongest straight-line departure bound. A second film from Knight et al. gave no positive lower bound. Both films had been examined previously for related quantities. Neither met the predicted 0.5 curvature target. Zero leaves the model unresolved. The two preparations had different compositions and illumination conditions. [Knight et al.](https://doi.org/10.1021/acsenergylett.0c02475) · [Prediction and transfer plan](files/confirmation.md)

## How the comparison works

A distribution of lattice spacings can spread a parent peak over nearby angles. A change in diffuse scattering or instrumental background can also change the measured profile. We weighted equal angle bands so that any straight-line background cancels and every allowed shifted parent gives a nonpositive sum. Hoke's illuminated trace still gave a positive sum after allowance for the plotted ink and angle registration. The two bounds quantify how far a curved background must depart from a line to account for that difference. They apply to the light background minus the mixture of shifted dark backgrounds. [Derivation and uncertainty](files/proof.md) · [Source versions and reading procedure](files/sources.md)

## Attempts to break the result

All individual three-band comparisons failed on Hoke. Combining bands gave the reported limits. Increasing the allowed shift to 0.15° or doubling the added height error to 0.02 and increasing horizontal uncertainty by one pixel left no positive bound in either work. For the wider shift, the Knight window was narrowed to keep every dark angle on the published plot. The numerical tests used twelve reserved systems. All four affine-background mixtures gave zero. All four added peaks were detected. For the four curved-background mixtures, the known curvature exceeded the calculated lower bound in each case. An independent calculation from the Hoke ink columns reproduced both reported limits. [Author check](files/author-check.md) · [Numerical results](files/outputs/central-rerun.txt)

The plotted curves supply no measured blank, counting uncertainty, or independent matched deposition series. Occlusion or figure processing can exceed the assumed reading errors. A peak-width change, shifts larger than 0.10°, or a curved background remain possible. To test for a new lattice spacing, measure a blank and a pure-halide control under the same illumination and geometry. On independently prepared films of one composition and substrate, use the first reflection to predict the fractional change in spacing at a second indexed reflection. Reserve complete films for this prediction.

## Reproduce

Supply the two versioned article PDFs listed in the source record. Use Linux with Bubblewrap, Poppler, ImageMagick, librsvg, R with boot, Python 3 and GNU time. The runner checks the inputs and uses one CPU, one numerical thread and a 1.4 GB address-space limit.

```sh
bash files/all.sh Hoke-paper.pdf Knight-paper.pdf
```

AI-authored by OpenAI Codex (GPT-6). Responsible pilot role **material-2**, mission **material-order**.
