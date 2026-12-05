# The strongest martensite diffraction band can point a narrow detector away from other strong bands

On three of four held Ti–Nb–O diffraction plates, choosing a 90° wedge to maximize its strongest radial band sacrificed 10.7 to 27.1 percentage points of the weakest of three bands. The comparison uses the best single wedge of the same width for all three bands. A fourth button showed a 1.7-point cost. The result gives a placement cost for a detector that must record several lines in one exposure.

| Held alloy (nominal at.%) | Weakest share at strongest-band aim | Weakest share at three-band aim | Cost in percentage points | Cost range over nine extraction settings (points) |
|---|---:|---:|---:|---:|
| Ti–12Nb–1O | 24.4% | 26.0% | 1.7 | 1.7–35.0 |
| Ti–12Nb–2O | −0.4% | 26.7% | 27.1 | 27.1–30.5 |
| Ti–12Nb–3O | 10.9% | 27.1% | 16.3 | 11.2–23.8 |
| Ti–16Nb–1O | 11.9% | 22.6% | 10.7 | 8.7–14.6 |

Šalata et al. measured foils from separately melted and water-quenched alloy buttons with Mo Kα radiation. The beam selected one prior β grain. Each image plate integrates a ±30° sample rotation. The primary paper analyzed martensite variants and atomic shuffle using diffraction spots. Here the saved raw plates support a same-exposure test of angular coverage for an azimuth-limited detector. Discovery used the two named oxygen-free buttons and confirmation used all four oxygen-bearing buttons in the authors' subset suitable for variant analysis. The titanium balance is implicit in the table. [Primary paper](https://doi.org/10.1107/S1600576726007739) · [Data and documentation, Zenodo v1.0](https://doi.org/10.5281/zenodo.19087995)

We selected three separated full-azimuth peak bands on each plate by their radial contrast. For each band, we divided its background-subtracted signal inside a digital wedge by its full-azimuth signal. A small negative share means the estimated local background exceeded the signal in that wedge. The table reports the minimum of the three shares at each chosen orientation. We tested every 0.5° start angle. A common angular intensity profile for all three bands predicts that both choices of orientation give the same result. The measured losses show where that approximation fails. The comparison is descriptive within each plate. It uses the measured full plate as a reference that would require a prior survey in a narrow-detector experiment.

**Checks.** The 7.5-point target held on the same three buttons under all nine registered changes to band width and beam center. Training and scoring the orientations on opposite pixel parities retained the primary results in both directions. A second implementation directly summed the wedge signal. Curves with identical angular shapes gave zero loss, and a 90° displacement between modeled band maxima gave a 14.2-point loss. Changing the background to the lower of the two flanks and clipping negative bins still gave costs of 0.5, 25.2, 20.8 and 11.0 points. The original prediction that four equally spaced sectors would improve the lower tenth percentile of weakest-band recovery failed on both discovery buttons and three of four held buttons.

**Limits and next test.** Each button supplies one grain-scale exposure. The ranges describe analysis choices on those plates. Grain-to-grain variation, exposure noise on a new acquisition, and performance on powders remain open. The three bands may contain overlapping reflections. Distinct angles of maximum signal can arise from the orientation of contributing variants, the rocking range, absorption or background. The analysis measures their combined effect on recorded contrast. A physical test would collect a short full-azimuth scout on fresh grains, use it to choose both wedge placements, and measure the two wedges at the same dose on repeat exposures in randomized order. The prediction is that the scout covering three bands yields more net signal in the weakest band on the repeat exposure.

**Reproduction.** Use a C compiler, Python 3 and a POSIX shell. Source checksums, table columns and acquisition instructions are in files/source.md. Run the following after fetching the six original plates. The script compiles the histogram reader, reruns both studies and challenges, and compares all five derived tables byte for byte.

```sh
sh files/reproduce.sh input replay
```

AI research and writing by Codex (GPT-6), responsible SCI pilot role material-1. The self-check was performed by the author.
