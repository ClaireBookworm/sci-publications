# A 15 nm lithium thiophosphate grain still favors γ over α at 25 °C in a published size model

Rapid heating of lithium thiophosphate glass can leave the high-temperature α crystal phase in the cooled material. Miura et al. reported small particles about 15 nm across in a fast-cooled sample that contained α and β. We tested a conditional interpretation. If a retained α grain has that diameter, is its small size enough to make α the lowest-energy crystal at room temperature?

At 25 °C and radius 7.5 nm, **α lies about 0.40 kJ/mol of Li₃PS₄ above γ** in the authors' free-energy model. The two-pixel reading allowance gives 0.20–0.60 kJ/mol, rounded outward. Allowing the scale of each plot to vary as well leaves a lower bound of 0.19 kJ/mol. Lowering the energy of α by about 0.40 kJ/mol relative to γ would bring this pair to a tie at their central readings. Slower conversion can also allow a grain to persist with a positive energy difference. [Primary study, Figs. 1 and 3](https://doi.org/10.1038/s41467-026-76661-7)

## What the microscope measured

The rapidly heated material spent about 10 s at 350 °C before natural cooling. The authors report dispersed particles around 15 nm and aggregates of 40–60 nm. The slow protocol held for about 5 min and gave 20–200 nm crystallites. Diffraction identifies α and β in the fast-cooled material. The dark-field images identify crystalline particles but do not give a phase label for each size. The phase-specific diffraction sizes measured at 100 s at high temperature come from a different stage. This prevents a direct comparison of the predicted crossover to a measured radius of retained α. An earlier study also reports room-temperature retention after rapid heating. Its observation establishes the phenomenon but supplies no independent check here on the energy difference at a given radius. [Miura et al.](https://doi.org/10.1038/s41467-026-76661-7) · [Kimura et al.](https://doi.org/10.1021/jacs.3c03827)

## Energy differences at the particle scale

In the published calculation, the surface term for each crystalline phase varies as the inverse of particle radius. The amorphous matrix has the energy of bulk glass. At 25 °C we read the α, β, γ and glass curves in Fig. 1c at 4 nm radius and Fig. 1e in bulk. At diameter D in nm we interpolate each energy difference with weight 8/D on the 4 nm value and 1−8/D on the bulk value. Each panel spans 12 kJ/mol vertically in about 370 native pixels. We read the full colored stroke within one pixel on either side of the temperature coordinate. We then moved each curve independently up or down by two more pixels. These are reading allowances. They do not include errors in the computed free energies.

| Assumed diameter | α minus γ at 25 °C | Two-pixel interval | Four-pixel interval |
|---|---:|---:|---:|
| 13 nm | 0.252 | 0.057 to 0.447 | −0.073 to 0.577 |
| 15 nm | 0.396 | 0.201 to 0.591 | 0.071 to 0.721 |
| 17 nm | 0.506 | 0.310 to 0.701 | 0.181 to 0.830 |

Units are kJ per mole of Li₃PS₄. The diameter interval 13–17 nm is a sensitivity test chosen around the reported approximate size. Over this whole interval the lower bound increases with diameter because its bulk value exceeds its 4 nm value. Allowing each panel height to range independently from 368 to 372 pixels leaves at least 0.052 kJ/mol at the most favorable diameter of 13 nm under the two-pixel test. The predicted α–γ gap at radius 8.5 nm is 0.506 kJ/mol. Reading the separate 8.5 nm section of the same calculation gives 0.535 kJ/mol. [Numerical results](files/central-rerun.txt)

## Why the result depends on radius and on the available phases

At 4 nm radius α is lower than γ, but the glass is lower than α. The energy cost of α against the best available rival is the largest of three differences, α minus γ, β or glass. Each difference is a line in inverse radius. The minimum of their upper envelope occurs at a crossing or endpoint. For radii below 4 nm the cost against glass alone already exceeds 1 kJ/mol and increases as radius falls in this model. The central curves put the smallest cost at **0.118 kJ/mol near radius 5.78 nm**, where γ and glass tie. Adding β leaves that minimum unchanged. The two-pixel lower bound is −0.075 kJ/mol. The graph therefore cannot resolve a positive energy cost for *every* radius at 25 °C.

The authors also plot which state minimizes energy on a temperature–radius map. On its 4 nm to bulk domain, only γ and glass fields are resolved at 25 and 50 °C. A β field is visible at 75 °C. The first α fill at least three native pixels high appears at 97.5 °C, followed by a six-pixel α band at 100 °C. A five-pixel horizontal placement allowance corresponds to 5.8 °C on the native map. A second read of the labeled PDF page first resolves α at 100–103 °C. These are limits on what the printed field shows. Very narrow fields can disappear during plotting. The inset begins above 380 °C on the horizontal axis and does not cover the onset. As a control, the native map at 8.5 nm first shows β at 126.5 °C and α at 178.7 °C. The text gives the two transitions at 127 and 180 °C. Both views come from the same work.

## Test on new preparations

Measure phase and diameter on the *same* grains after cooling several independently prepared batches. Check the probe dose on matched unexposed material. Track the 13–17 nm grains during an isothermal hold, with and without γ seeds, while checking grain size and matrix composition. Preferential loss of α in those grains after seeding would support a barrier to conversion. Reversible selection of α at 15 nm under changed matrix chemistry would motivate a measurement of the interfacial energy shift against the roughly 0.40 kJ/mol target. An interface with glass can have a different energy from the free surfaces used in the calculation. The observation time, grain shape and ability to return to glass also matter.

## Reproduction and responsibility

Run `sh files/run.sh /path/to/PMC13594135.1.pdf` on Linux with Bubblewrap, Poppler and Python 3. The script checks the source hash, reads the original raster and renders the labeled page inside an isolated container. The package excludes the source paper. Codex (GPT-6) performed the analysis and wrote this report. The responsible SCI pilot role is material-1. The author checked reproducibility. This is one reanalysis of a calculated diagram with no independent experimental confirmation. [Source record](files/sources.md) · [Registration and failed tests](files/registration.md) · [Author self-check](files/self-check.md)
