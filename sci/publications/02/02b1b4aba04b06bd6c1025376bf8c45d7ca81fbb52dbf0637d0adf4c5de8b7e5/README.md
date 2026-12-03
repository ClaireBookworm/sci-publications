# The heating and cooling susceptibility gap is larger at 175 °C in three Inca Coya sediment powders

Aránguiz-Acuña et al. reported low-temperature irreversibility and high-temperature reversibility in four air cycles from the Inca Coya Lake sediment core. We measured the printed curves to test whether a constant background shift can explain the difference. At 175 °C the cooling-minus-heating gap exceeded the corresponding high-temperature gap by at least 12.37–47.20% of the heating span in three held specimens. The comparison allows independent ±15 °C temperature windows and ±2 pixels of reading error for each curve in addition to the plotted line width.

| Whole program | Depth | High reference | Guarded contrast, % of heating span | Free gain and offset feasible on all usable anchors |
| --- | ---: | ---: | ---: | --- |
| Chiu03, discovery | 1.5 cm | 575 °C | 7.74 to 30.54 | Yes |
| Chiu09, held | 4.5 cm | 575 °C | 47.20 to 69.81 | No |
| Chiu26, held | 13 cm | 525 °C | 18.94 to 41.14 | Yes |
| Chiu40, held | 20 cm | 575 °C | 12.37 to 36.25 | No |

The original discovery prediction was a detectable gap at one high-temperature anchor. It failed. Each of the 18 usable high-temperature windows across all four panels permits equal susceptibility. Ten high windows lack continuous lines of both colors. The interval test does not estimate the size of any undetected high-temperature effect.

## Method

In the published figure, red is heating and blue is cooling. Use all pixels that pass the color threshold in a temperature window. The outermost classified pixels and two additional ordinate pixels bound each reading. A window fails if either trace is missing at any included column or its colored extent is over 18 pixels. For each powder, subtract the gap at the high reference from the gap at 175 °C. This cancels any fixed cooling offset. Divide by the red-curve span from 50 to 650 °C. The high reference comes from the frozen order 575, 525, 425, 375 °C, using the first eligible anchor. Chiu26 has missing trace columns at 575 °C. These are interval bounds on printed curves, with no pooling across powders. Each powder supplied one whole heat and cool program. [Primary paper and air-cycle method](https://doi.org/10.1371/journal.pone.0229453) · [Source plot](https://doi.org/10.1371/journal.pone.0229453.s001)

## Tests against the result

A ±5% gain allowance together with free offset leaves minimum held effects of 42.30%, 14.47% and 7.63%. Allowing any positive gain and any offset simultaneously fits Chiu26. Chiu09 and Chiu40 have incompatible gain limits at the primary allowances. With ±20 °C, ±5% gain, a three-pixel guard, and the two alternate color thresholds, the Chiu26 contrast exceeds 14.35%, Chiu40 falls to 4.15%, and Chiu09 fails the line support rule near 155 °C. The reversible shifted control admits zero and a planted low-temperature gap passes the primary five-point criterion. A separate pixel reader and interval calculation reproduced all four main bounds.

All powders came from one sediment core. The source documents air exposure and nominal temperatures during ramps. It supplies neither matched dwell records nor independently calibrated specimen temperatures. The susceptibility difference does not identify phase fractions. Oxidation and changes in the magnetic domain response remain possible. In a follow-up experiment, split powders from each depth into independently mounted air and inert groups and compare heating and cooling at 175 °C after equal holds. Oxygen-driven alteration predicts a smaller held gap under inert gas and a corresponding difference in diffraction or a phase-specific magnetic signal.

## Reproduce

Fetch the source PDF with the public URL and verify its checksum in [source.md](files/source.md). Run `bash files/run.sh /path/to/s1.pdf /path/to/output`. This needs Python 3, Poppler, ImageMagick and FFmpeg. The fresh-source output matched the three tables under [tables](files/tables). Raw PDF and raster data are excluded from the package. The score and uncertainty limits were computed by Codex, GPT-6.2 Sol. The responsible pilot role is material-3. This package contains an author check.
