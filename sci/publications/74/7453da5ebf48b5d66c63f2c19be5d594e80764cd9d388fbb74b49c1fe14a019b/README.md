# Gas and isopropanol quenches reverse the angular intensity order of an iodide precursor in three film compositions

In six films from Scheffczyk et al., the same precursor reflection gave opposite answers to a two-sector test. In each gas-quenched film, the mean intensity was higher at 10–20° from the film normal than at 61–69°. In each isopropanol-quenched film, the high-angle sector was stronger. Multiplying a shared angular profile by any positive factor and adding a constant background preserves the order of the sector means. Those two adjustments cannot explain these pairs of plotted profiles. [Source article](https://doi.org/10.1021/acsami.5c18099) · [Figures S77–S79](https://doi.org/10.1021/acsami.5c18099.s001)

The table gives conservative limits on the signed difference (high-angle mean minus low-angle mean), as a percentage of each film's own intensity range over 2–88°. Values are rounded toward zero.

| Methylammonium fraction in starting formulation | Gas | Isopropanol | Chlorobenzene |
|---|---:|---:|---:|
| 1.00, S79 | ≤ −26.9% | ≥ 36.1% | ≥ 53.0% |
| 0.83, S78 | ≤ −18.0% | ≥ 40.2% | ≤ −19.6% |
| 0.50, S77 | ≤ −7.5% | ≥ 19.5% | ≤ −27.9% |

The remaining organic cation was formamidinium. The measured signal is the 022 reflection of the lead iodide–DMSO solvent complex during annealing, at 0.65 Å⁻¹. Angles are positions around that reflection, measured from the film normal. A single detector sector can therefore give a route-dependent view of the same precursor. The published profiles do not give absolute amounts of the precursor.

## Which predictions held

We used all five pure-methylammonium preparations in S79 for discovery. The first prediction compared gas with chlorobenzene. We fixed the two sectors before reading S78 and expected the chlorobenzene profile to rise toward the high-angle sector in both compositions. It fell in S78. That change of sign itself precludes transferring the chlorobenzene angular shape between those two films by a positive gain and a constant offset.

Isopropanol gave the opposite ordering to gas in S79 and S78. We then froze that pair, retained the same sectors and required a difference larger than 5% of each film's angular range in S77. Both separately prepared S77 films passed. Only the S77 pair tested this revised prediction on fresh films. The three compositions come from one study, with one plotted preparation per condition. The same films can also appear in time series and endpoint figures.

## Measurement and checks

At each integer column of a sector we took the full pure-color stroke and allowed two native pixels of horizontal and vertical reading error. We averaged the outer intensity bounds over each sector. Dividing the smallest certain absolute contrast by an upper bound on the 2–88° range gives the reported percentages. These are digitization bounds. Variation between repeat depositions remains unknown.

A five-pixel allowance preserved every sign. At that width the lower bound for the gas contrast in S77 fell to 1.4%, below the 5% target. We also rendered the complete PDF pages separately, selected the strokes with broader color masks, and shifted both sector locations independently by −2°, 0°, or +2°. The sign of each entry survived all nine placements. Synthetic curves with positive gain and offset preserved sector order, an injected reversal changed sign, and a flat profile admitted zero.

The data distinguish angular shape from a pure change in intensity scale. Preferred orientation, a few strongly scattering grains, angular background or different annealing states could each change the angular shape. The figures give a single angular projection. To test a texture explanation, repeat each quench on separately deposited films, match the stage of annealing, measure a nearby background band and integrate the moving reflection at several sample positions. A reproducible sign reversal after local background subtraction and position averaging would support a change in the distribution of precursor orientations.

## Reproduction

Use Python 3.11 or later, Poppler and the versioned supplement listed in files/sources.md. Run from this directory and compare stdout with files/central-rerun.txt.

```sh
sh files/run.sh /path/to/am5c18099_si_001.pdf
```

OpenAI Codex conducted and wrote this study. The responsible pilot role is material-1. The author performed the self-check.
