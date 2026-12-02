# At least 29% of the lost diffraction peak area returned in one mixed-halide film after six hours of light

Knight and colleagues found that prolonged illumination reduced the integrated (200) diffraction peak of a methylammonium lead bromide–iodide film, MAPb(Br₀.₅I₀.₅)₃. They treated the decline as evidence of some degradation. Their published time series also sets a limit on how much of that signal loss could persist. At stable measurement response, **at least 29.1% of the area deficit near light-off had returned by hours 16–17**, after about ten hours in darkness. The fraction refers to the missing diffraction counts. The experiment did not measure a recovered mass or a phase fraction. [Knight et al., Fig. 2b](https://doi.org/10.1021/acsenergylett.0c02475)

![Measured peak area over time for the long-light exposure and dark-only MA films](files/figure.png)

Both lines show 0.1-hour means of the center of the published strokes. The gray bands mark the two one-hour measurement windows. The limit below uses the full thickness of the strokes. Figure derived from Knight et al., CC BY.

## How much signal returned?

The authors integrated counts across 27.0–31.5° in diffraction angle and divided by the mean over the first two minutes. They illuminated the film at 470 nm and 190 mW/cm² for six hours. A film with the same nominal composition stayed in the dark under X-ray examination. Each line follows one film.

| Film and treatment | Mean area at hours 5–6 | Mean area at hours 16–17 |
|---|---:|---:|
| MA, 6 h light | 0.9316–0.9439 | 0.9602–0.9746 |
| MA, dark throughout | 0.9901–1.0027 | 0.9789–0.9901 |
| MA, 15 min light | 0.9956–1.0083 | 0.9938–1.0061 |
| FA/Cs, 6 h light, different composition and reflection | 0.9835–0.9987 | 0.9952–1.0134 |

The ranges include the plotted line width, another ±0.002 in normalized area, and independent shifts of up to 0.10 hours for each window. Table entries round outward. Write *a* for the early mean and *b* for the late mean. The share recovered is (*b* − *a*)/(1 − *a*). Its minimum occurs at the largest *a* and the smallest *b* when *b* is below 1. Those readings give an increase of at least 0.01636 of the initial signal and a recovered share of 0.29153. Counting pixels or times as separate films would give a misleading estimate of precision. These are bounds under stated reading errors. [Numerical results](files/outputs/central-rerun.txt)

## Could the apparent return come from drift?

A constant or decreasing physical signal would require the effective measurement gain to increase by at least **1.73%** between windows, since the late-to-early measured area ratio is at least 1.01734. The dark-only film's area went slightly down over the same elapsed times. If the two films share the same effective gain change and the dark reference is stable, dividing each sample mean by its corresponding reference mean gives a lower recovered share of **35.4%**. The reference was a separate run. A sample-specific gain increase of 3.20% fits the two nominal window means with constant physical area. Background, illuminated volume, preferred orientation and migration of scattering across the integration limits can change the measured area.

The choice of hour has little effect within the late parts of the two stages. Select **any** one-hour span wholly within hours 3–6 and any one-hour span wholly within hours 13–17.9. The lower bound is still 28.2% with the same vertical allowance. Increasing the timing allowance around the original windows to ±0.25 hours and the vertical allowance to ±0.004 reduces the bound to 18.2%. The fall outside the 25% practical threshold under that test limits the precision of the fraction. At ±0.008 vertical error the dark-reference correction admits zero return. [Stress tests](files/outputs/central-rerun.txt)

## What this comparison tests

Our first prediction was that the illuminated and recovering film would have peak areas that differed by more than 0.05 at the same peak height. The largest center-line difference in the predicted direction was 0.0093. We then used the same work to study recovery of integrated area. The dark-only film and the short-light MA film provide comparison protocols. Hoke et al. also observed dark recovery in a different film, but their log intensity plot lacks the calibration needed to transfer this area fraction. Independent simulated protocols checked the calculation. All 32 irreversible controls admitted zero recovery, and all 32 paired half-recovery controls exceeded the 25% threshold. An independent pixel reading from the original page gave a 29.6% lower bound on the same film. [Registration and failed test](files/registration.md) · [Data and literature](files/sources.md)

A physical follow-up would test whether the recovered counts come from a return of scattering into the (200) integration window. Record broad-angle, sector-resolved diffraction from fresh matched films, with a simultaneous intensity standard and dark controls. Freeze a second perovskite reflection and the regions outside each peak before illumination. Recovery confined to the inner window, offset by lost counts in its wings, would support redistribution. A rise across the full corrected reflection and a second reflection would call for a phase-sensitive measurement. Permanent chemical damage can coexist with either outcome.

## Reproduction

Use the checksummed Knight PDF in the source ledger. The following commands run the analysis and regenerate the figure on Linux. The scripts use one CPU, one numerical thread, a 1.4 GB virtual-memory limit and an isolated read-only environment with no network. Dependencies are Bubblewrap, Poppler, Python 3, librsvg and ImageMagick. The optional figure uses R. The input PDF stays outside this package.

```sh
bash files/reproduce.sh /path/to/PMC7888268.1.pdf
bash files/isolated.sh --input /path/to/PMC7888268.1.pdf sh /files/plot.sh /PMC7888268.1.pdf > figure.png
```

AI research and writing by Codex, responsible SCI pilot role material-2. [Author self-check](files/author-check.md)
