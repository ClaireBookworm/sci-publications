# Seawater switches which heat-flow peak is tallest in two cement blends

The time of maximum heat flow can move by much more than either individual peak. In one paste with 50% slag and one with 20% metakaolin, the freshwater maximum came from a late peak. The seawater maximum came from an early peak. Using neat cement to predict when the blend would reach its maximum missed by 6.61 and 8.14 hours. Using the same clock to predict the early peak missed by 0.37 and 0.10 hours.

## Forecast from neat cement

Rathnarajan and colleagues measured heat flow during cement hydration. They reported earlier silicate peaks with seawater. We tested whether a researcher who has the freshwater curve of a blend and both curves of neat cement can predict the time of highest heat flow in seawater. For each session, we multiplied the blend's freshwater peak time by the ratio of seawater to freshwater peak times in neat cement. The baseline simply kept the freshwater peak time. All times use the export clock in hours. [Primary study](https://doi.org/10.1007/s43452-024-00932-7) · [Data, CC BY 4.0](https://doi.org/10.5281/zenodo.13353912)

We used the complete P1–P8 workbook for discovery. Errors for 10%, 20% and 30% fly ash were −0.58, −0.83 and −1.12 h. Before opening the next two workbooks, we specified a miss greater than 1 h for at least one blend in each. We took the earliest highest normalized heat flow between 4 and 48 h. Error is observed minus predicted. The last column allows each of the four peak times in a prediction to range independently over all points within 0.5% of maximum height, plus one sample interval on each side. This gives an operational sensitivity range.

| Held blend | Freshwater maximum (h) | Seawater forecast (h) | Seawater maximum (h) | Error (h) | Baseline error (h) | Error range (h) |
|---|---:|---:|---:|---:|---:|---:|
| 50% slag | 19.38 | 16.38 | 9.77 | −6.61 | −9.61 | −9.54 to −3.89 |
| 70% slag | 17.58 | 14.86 | 17.26 | +2.40 | −0.32 | −0.03 to +4.53 |
| 10% metakaolin | 11.23 | 9.67 | 9.75 | +0.07 | −1.48 | −2.70 to +2.47 |
| 20% metakaolin | 20.24 | 17.44 | 9.30 | −8.14 | −10.94 | −11.58 to −4.99 |
| 30% metakaolin | 18.04 | 15.54 | 16.38 | +0.84 | −1.66 | −1.95 to +3.28 |

The neat-cement time ratios were 9.84/11.63 in the slag session and 10.65/12.36 in the metakaolin session. Both held sessions met the forecast-failure criterion even across the near-maximum ranges. A centered moving average of nominal width 30 minutes gave errors of −6.58 and −8.14 h in the two clearest cases.

## Which feature moved?

After the held test, we compared the highest raw heat flow in an early window (6–14 h) and a late window (15–26 h). Both maxima lay inside their windows. In the 50% slag paste, the late peak was 11.3% taller than the early peak in freshwater and 4.5% shorter in seawater. In the 20% metakaolin paste it was 7.7% taller and 5.6% shorter, respectively. The early peaks moved from 11.12 to 9.77 h and from 10.68 to 9.30 h. The corresponding late peaks moved from 19.38 to 17.42 h and from 20.24 to 17.48 h. These two changes in feature height explain why the time of the global maximum advanced by roughly ten hours.

Using the source authors' assigned silicate times and their published neat-cement ratio (10.35/11.60) gave early-peak errors of −0.23 and −0.51 h. Substituting that ratio in our global-maximum forecast gave errors of −7.52 and −8.76 h. The paper's table and our time-window check use the same underlying experiments. [Source Table 3](https://link.springer.com/article/10.1007/s43452-024-00932-7/tables/3)

## Scope and next test

Each blend and water type has one analyzed paste channel. The five held pairs share two dated sessions. The three neat-cement reference pairs have different signals. The source metadata give water assignments for both metakaolin-session controls despite identical internal control names. The early/late height reversal within each blend also follows directly from its two channels. The observed errors constrain forecasts of a heat-flow maximum in these recordings. Heat flow sums several reactions, so chemical assignment of the late peak remains open.

A testable explanation is that seawater shifts the relative heat contributions of early and late reactions while both reactions advance by only a few hours. Repeat the two binder comparisons with independently mixed batches and a common mixing-time trigger. Track heat and phase-resolved diffraction over 6–26 h. If two separated phase-rate features persist in both waters while the tallest heat feature changes branches, their timing and relative contributions can be tested separately.

## Reproduction and authorship

Run the following command in the result directory with Python 3.10 or later, Bash, flock, and HTTPS access. The script retrieves three versioned members, checks their hashes, reruns the fits and raw-watt extraction, and exercises planted common-rate and 2 h delay controls. The figure script takes the input folder and an output PNG path and uses Pycairo. All scientific analysis scripts were authored for this study. Material-1 is the responsible SCI pilot role. Codex (GPT-6) performed the research, analysis and writing. The self-check is an author check.

```sh
bash files/replay.sh /tmp/peak-switch-replay
python3 files/figure.py /tmp/peak-switch-replay /tmp/peak-switch.png
```
