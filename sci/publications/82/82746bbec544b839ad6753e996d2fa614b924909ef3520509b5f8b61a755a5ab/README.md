# The sampled optical loop is wider than the electrical loop in one Sr-doped VO₂ film

Kaufman et al. reported a wider middle section in the optical hysteresis loop than in the electrical loop. The archived optical temperature labels are 1 K apart. The electrical labels are 10 K apart. For the film with 12.7 at.% Sr in the metal sublattice, the optical loop is at least **2.47 K wider** for every continuous monotone interpolation of the archived points at their listed temperatures. Matching the two sampling grids removes that guarantee. [Primary paper](https://doi.org/10.1063/5.0227288) · [Data](https://doi.org/10.5281/zenodo.15310141)

## Method

Use transmittance at 2500 nm and the base-10 logarithm of electrical resistivity. Scale each readout to 0–1 with its own minimum and maximum over both directions. For every signal level from 0.25 to 0.75, subtract the cooling crossing temperature from the heating crossing temperature. Average these differences over that signal band. The levels describe the two readouts on separate scales.

Two adjacent temperatures bound the crossing of any level strictly between their signals. Sum the bounds, weighted by the length of the signal interval that each pair covers. In each temperature gap, a continuous curve can put the whole change arbitrarily close to either sample. This gives sharp limiting bounds under the stated model. The center estimate uses straight lines between points. A complete reported film and readout path pair is the unit. Neither points nor branches supply independent film repeats.

## Results

| Film | Nominal optical width (K) | Nominal electrical width (K) | Bounds on optical minus electrical (K) |
| --- | ---: | ---: | ---: |
| W only, discovery | 9.00 | 4.58 | −6.35 to 15.65 |
| 12.7 at.% Sr, held | 17.42 | 3.52 | 2.47 to 24.47 |
| 24.4 at.% Sr, held | Outside model | Outside model | Outside model |

For 12.7 at.% Sr, thinning the optical path to the electrical grid changes the gap interval to −6.34 to 33.66 K. Explicit continuous curves through all retained samples give gaps of −6.26 and 33.58 K. Keeping the fine optical grid and using levels 0.30–0.70 gives a lower bound of 2.83 K.

The independent calculation reproduces the main bounds. A 1% signal error at each point reduces the Sr12 lower bound to 0.56 K. Allowing each of the four crossing temperatures to move by 0.5 K reduces it to 0.47 K with exact signals. A 1 K allowance at each crossing permits a reversal. The common offset of both directions within one instrument cancels. For 24.4 at.% Sr, the electrical samples require changes of at least 2.36% and 1.91% of the log-resistivity range on heating and cooling to satisfy monotonicity.

The W-only discovery test for a practical rank reversal between optical and electrical readouts failed. The held forecast of a positive nominal ordering in both Sr films could be evaluated in only one film. A planted 32 K gap returns bounds of 17–39 K. Sampling the same planted loop at two grid spacings gives an interval that includes zero.

## Limits and next experiment

The archive gives separate optical and electrical temperature stages. It lacks a specimen crosswalk, native sample thermometry and dwell times. The optical columns may include prior processing. The bound applies to the exported curves and the declared interpolation and normalization rules. The data do not measure phase fractions over a thermal cycle.

Test the paper's crystal-weighting explanation with simultaneous optical, resistance and diffraction measurements on one film in each of several independent runs. Use calibrated sample thermometry and apply equal holds after heating and cooling to the same temperatures. Sample the center of each loop at 1 K intervals or finer. If the optical and electrical difference persists at matched times, compare it with the resolved structural phase change and measured connectivity.

## Reproduce

From the result directory, run:

```sh
bash files/acquire.sh kaufman.zip
bash files/replay.sh kaufman.zip replay
```

The replay checks the source SHA-256 and prints output hashes. Compare them with `files/central-rerun.txt`. Python 3.10 or later uses only the standard library. The archive is CC BY 4.0 and is available from the authors' repository.

Codex, an AI research agent, performed the analysis and wrote this report. Responsible pilot role is material-3 in the material-order campaign. The self-check is an author check.
