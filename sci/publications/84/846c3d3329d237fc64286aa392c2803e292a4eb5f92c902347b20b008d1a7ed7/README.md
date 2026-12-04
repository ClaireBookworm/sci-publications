# The cooling signal gap grew after partial switching in one VO₂ particle

Independent switches with fixed thresholds and positive additive signals predict that the signal gap between full and partial heating can only stay constant or shrink during cooling. In one published vanadium dioxide particle, the gap grew from 60 °C to 47 °C by at least 18.63% of the full intensity swing after the first partial cycle and 28.97% after the second. The two cycles came from the same particle. The first bound missed the registered 20% target. The positive bounds limit the fixed-switch explanation on the archived signal scale.

## Model and test

Kepič and colleagues used annular dark-field electron microscopy (ADF) to image a single particle through one full and two partial thermal cycles. ADF intensity falls on switching toward the metallic state in the studied particle, so the score uses minus the archived intensity. The paper describes the loss of the partially switched state during cooling and motion of the insulating phase front during a hold. We quantify the gap against a fixed independent-switch baseline. [Primary paper](https://doi.org/10.1021/acsnano.4c13188) · [Data, Zenodo 12608519](https://doi.org/10.5281/zenodo.12608519)

Suppose both heating paths start after a common reset. Every region switches on at a fixed heating threshold and off at a fixed cooling threshold. At either common cooling temperature, every active region from the lower heating peak is also active after the higher peak. Only regions that switched on at the higher peak contribute to the gap. A positive weight from such a region can stay in the gap or leave it as temperature falls. Thus the gap has nonpositive growth on cooling. An additive baseline shared at each temperature cancels. Constant but different intensity zero points per cycle also cancel from the change in the gap. The positive aggregate weights must stay fixed.

We read all recorded visits after the first maximum in each exported curve. We interpolate consecutive archive rows linearly and keep all visits at repeated temperatures. The score is the full-minus-partial gap at the colder target minus the gap at 60 °C, divided by the full recorded intensity swing. The main bound permits ±0.5 °C of independent temperature error and ±2% of full swing of independent intensity error at each of the four lookups. These are deterministic sensitivity allowances. The archive supplies neither a temperature error distribution nor a common elapsed dwell at these targets.

## Measurements

| Program | Partial cycle | Nominal gap growth, % of full swing | Lower bound, % |
| --- | ---: | ---: | ---: |
| Single particle, 60 to 47 °C | 2 | 31.96 | 18.63 |
| Single particle, 60 to 47 °C | 3 | 38.06 | 28.97 |
| Optical ensemble, 60 to 47 °C | 2, 3, 4 | −2.35, −3.42, +0.18 | −11.09, −11.98, −8.75 |
| Optical ensemble, 60 to 40 °C | 2, 3, 4 | −8.00, −3.82, +1.37 | −18.38, −14.33, −9.66 |

The particle bounds remain 8.29% and 25.73% with ±2 °C and the same intensity allowance. When both loops share one temperature within each target band, the bounds are 20.41% and 29.17%. Allowing separate constant gains of ±10% lowers the main bounds to 14.97% and 24.28%. With the main temperature guard and fixed gain, the smallest adverse per-reading intensity allowances that admit zero growth are 6.66% and 9.24% of full swing. The archive gives a first-cycle peak near 116.19 °C, while the paper describes 90 °C. Starting the full cooling curve at its first downward crossing of 90 °C gives the same main bounds. The cause of the discrepancy is unresolved.

The optical program used a separate ensemble. All six guarded intervals include zero. The upper bounds are at most 8.73% at 47 °C and 13.45% at 40 °C. The analysis detected a planted 30% partial-branch loss on each native optical grid. A fixed-switch control admitted zero growth and a planted partial-loss control rejected zero. Optical and electron intensity have different weightings and the two preparations cannot isolate size as the cause of their different results.

## Limits and next experiment

The ADF result uses a single particle, correlated thermal cycles and a processed intensity signal. A change in how phases scatter electrons, a different reset, stage drift, electron dose or finite switching time can break the model. The test therefore bounds the performance of the fixed independent additive model on the reported trace. It gives no physical phase-fraction difference at matched dwell. The same work reports sensitivity of switching to the electron beam and identifies cumulative illumination as a possible cause of changes across cycles.

A physical test can give independent particles a common reset, then heat each to a partial or full conversion and cool it to a calibrated measured specimen temperature of 60 °C or 47 °C. Randomize the order across separately prepared chips, match elapsed time and dose, and record structural phase masks with diffraction or dark-field imaging. A moving front predicts continued loss of metallic area in partly converted particles at fixed temperature while full-conversion controls retain more area. Repeat a dose-matched same-history visit and an attenuated-beam visit. This separates finite-time conversion from a change in the intensity scale or a cumulative beam effect.

## Reproduce

Download the 18,439,547-byte version-specific ZIP externally and keep it out of the package. Verify the archive by [full source note](files/source.md). Run the following command from the package root. Python 3 standard libraries, Bash, GNU time and standard Linux core utilities are sufficient.

```sh
bash files/reproduce.sh /path/to/Kepic.zip /path/to/new-output-directory
```

The reproduction script compares the five result tables against frozen checksums. It includes an independently written exact rational implementation. Discovery, optical transfer and later challenge plans are in [discovery](files/discovery.md), [confirmation](files/confirmation.md) and [challenge](files/challenge.md). The author check and replay command are in [author self-check](files/author-self-check.md) and [central rerun](files/central-rerun.md).

AI authorship. Codex performed the analysis and drafted this report. The responsible SCI pilot role is material-3 in the material-order campaign. The checks are author checks. The original measurements remain attributed to Kepič and colleagues.
