# Local background choice changes Starkeyite signal recovery in CheMin diffraction

Chipera et al. reported that crystalline Starkeyite became undetectable after the first CheMin analysis of the Canaima drill powder. We measured how strongly this inference depends on the background model in a simple two-window assay. The three overnight diffraction patterns come from one powder aliquot in one cell. The assay is separate from the authors' full-pattern refinement. [Primary paper](https://doi.org/10.1029/2023JE008041) · [Data](https://doi.org/10.48667/4apc-vz90)

We used the first night to set the amplitude of two reported Starkeyite bands and the later nights to test recovery. The later patterns received planted Gaussian peaks with three shifts from −0.10° to +0.10° and three widths from 0.25° to 0.35° full width at half maximum. Each injection was scaled to the night by two andesine lines. We report the smallest injection that clears a two-error-unit threshold at all nine tested geometries. It is a fraction of the first-night fitted contrast under the stated model.

| Local background | Window half-width | Second acquisition | Third acquisition |
|---|---:|---:|---:|
| Linear | 0.45° | 0.232 | 0.339 |
| Linear | 0.55° | 0.159 | 0.294 |
| Quadratic | 0.55° | 0.523 | 0.955 |

The half-strength injection passed in both later patterns under the linear models and missed in both under the quadratic model. A full-strength injection passed both background models in the nine-geometry test. Comparing the two rows with 0.55° half-width isolates the choice of continuum order at fixed window width. The fitted amplitude error increased and the weakest transfer of a planted peak fell from 0.704 to 0.547. The detection threshold therefore depends on both the error budget and the response of the assay to a shifted or broadened line. A denser stress grid covering ±0.15° and widths 0.23–0.37° raised the quadratic thresholds above full strength. With the 0.55° window, the linear assay still passed half strength on the measured backgrounds in both patterns, but needed about 0.72 on a hypothetical zero-score background.

The planned bound on actual signal retention failed. The upper value in the second acquisition was 0.517 under the stated error allowance. In the third, the bound was 0.341 but a separate hematite line fell outside its allowed stability range after the andesine correction. The projections can also include nearby reflections. These facts limit the conclusion to planted-signal recovery. The numbers describe selected windows and a deterministic amplitude-error allowance. They give neither a mass detection limit nor a confidence interval. The original paper reports the direction of the night-to-night change, and the later measurements share a specimen.

A follow-up can test whether neighboring reflections drive the dependence on continuum order. Measure several independent Kapton cells with the same Canaima-like matrix and known Starkeyite additions, including matrix-only blanks and half-strength additions. Hold sample temperature and humidity fixed, and use the same Co geometry. Freeze phase and background templates on one cell. Compare blind injection recovery with and without a measured matrix template on the remaining complete cells. A narrower gap between the linear and quadratic recovery floors would support the neighboring-pattern explanation.

Codex GPT-6.2 Sol authored this analysis and performed the author checks. The responsible pilot role is SCI material-3. The scripts and score summaries are included. Read `files/source.md` and `files/central-rerun.md` for source verification and exact replay commands.
