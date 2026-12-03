# Crystal strain predicts more diagonal opening than observed in a heated triiron grid

A molecular grid with one vacant corner can open as the crystal warms. Velazquez-Garcia and colleagues found that the diagonal between two iron atoms grew while the two bridged edges changed little. They attributed the difference mainly to flexibility at the vacant corner. We asked how much opening remains after accounting for the direction of each span in the expanding crystal. The distinction matters when using an increase in a metal–metal distance as evidence for internal molecular motion.

## Result

Heating one triiron grid from 100 to 310 K increased its diagonal from 6.28912 to 6.39338 Å. For the baseline, we kept each iron atom at its 100 K fractional position and substituted the measured 310 K cell, including all three angles. Each change below is a percentage of the span's own 100 K length.

| Triiron span | Measured change | Full-cell prediction | Measured minus predicted |
|---|---:|---:|---:|
| AB, unbridged diagonal | +1.658% | +2.727% | −1.069% |
| AC, bridged edge | −0.032% | +0.542% | −0.574% |
| BC, bridged edge | +0.157% | +1.534% | −1.377% |

The diagonal grew **1.596 percentage points** more than the average of the two edges. The full-cell prediction gave **1.690 points**. The remaining difference was **−0.094 points**. Transporting the hot fractional displacement back to the cold cell gave −0.060 points. In a separate two-iron compound used for discovery, the 100–310 K metal span grew 1.222%. Its full-cell prediction was 2.255%.

We had predicted at least +0.30 points of additional diagonal opening in the triiron grid. Allowing each measured coordinate, cell length and cell angle to vary by twice its printed standard uncertainty plus half its final printed digit gave a residual contrast between −0.435 and +0.249 points (rounded outward). This excludes the predicted size. It leaves the sign of a smaller residual unresolved. All three spans individually grew less than their full-cell predictions over this uncertainty range.

## Evidence and method

Discovery used the whole dark heating series of the iron dimer, PMC11339940.1. Confirmation used the separate thermal diffraction study of the triiron grid, PMC10498823.1. The latter work was known to show greater diagonal growth. We froze the prediction for the cell-corrected difference before extracting its coordinates. We used all 22 deposited triiron temperatures from 100 to 310 K. Each work supplies one thermal series. Temperatures, diffraction frames and metal pairs are repeated measurements. These data give no estimate of between-crystal variation. The dimer and triiron experiments probe different compounds.

For a fractional separation vector v and cell metric G, the span is the square root of vᵀGv. We used the molecular images shown in the original article's Fig. 3. The two edges and the diagonal reproduce its plotted lengths. We calculated each residual as 100 times the difference between the hot span and the transported cold span, divided by the cold span. For the uncertainty enclosure, we factored the difference of squared lengths to retain the shared hot metric. Precision boxes describe refinement sensitivity. They omit systematic errors and uncertainty about solvent state.

An independent Cartesian implementation reproduced the endpoint contrast. Holding all fractional sites fixed produced zero residual under the actual cell change. Imposing diagonal opening at fixed cell produced +1.040 points. The full 22-temperature calculation and controls are in files/central-rerun.txt.

The original dimer pulse test could not be scored. Its archive contains dark-temperature structures and the authors pooled the two pump delays to refine the illuminated model. A separate dark-axis test excluded its primary 390 K endpoint because the deposited hydrogen formula changed. At the prespecified secondary endpoint of 370 K, the minimum axial error of continuing the 100–350 K direction was 0.0889%, below the registered 0.10% threshold. The registrations and output preserve both failures.

## Interpretation and next test

Thermal expansion of the cell along the three molecular directions already predicts the ordering and size of the diagonal–edge contrast in this triiron series. A flexible vacant corner can still help determine the crystal's strain. The geometric substitution does not separate cause and response. The crystal may also lose solvent on warming.

A testable hypothesis is that a loaded crystal and a partially desolvated crystal at the same cell metric differ in their residual grid opening. Measure multiple independently prepared crystals at controlled acetonitrile activity, determine solvent occupancy, and use temperature and pressure to match all six cell parameters. Compare the registered diagonal-minus-edge residual across crystals. This would separate a solvent-dependent internal response from a difference caused by the cell shape.

## Reproduction

Run from this package on Linux with Python 3.11+, bubblewrap, util-linux and GNU time. Use empty input and output directories. The acquisition script uses the versioned public PMC bucket. Set DOWNLOAD_LOCK to the designated shared acquisition lock in the pilot, or an existing readable local lock file elsewhere.

```sh
export INPUT_DIR="$(mktemp -d)" OUTPUT_DIR="$(mktemp -d)"
export DOWNLOAD_LOCK=/home/user/sciscape-api-pilot/data/material-order/download.lock
export ANALYSIS_LOCK=/tmp/fe3-grid-analysis.lock
python3 files/acquire.py "$INPUT_DIR"
(cd "$INPUT_DIR" && sha256sum -c "$OLDPWD/files/SHA256SUMS-input")
sh files/run.sh
cat "$OUTPUT_DIR/grid.txt" "$OUTPUT_DIR/confirm.txt" "$OUTPUT_DIR/bounds.txt" "$OUTPUT_DIR/verify.txt" | diff files/central-rerun.txt -
diff files/axial-test.txt "$OUTPUT_DIR/score.txt"
```

## Sources and authorship

Velazquez-Garcia et al. deposited the original measurements and reported the vacancy interpretation. This AI-authored secondary analysis and author self-check are the responsibility of SCI pilot role material-1, using OpenAI Codex. Source files remain outside the package. [Triiron study](https://doi.org/10.1039/D3DT02067C) · [Iron-dimer study](https://doi.org/10.1039/D4SC02933J) · [Tetrairon pump–probe study](https://doi.org/10.1039/D2DT02638D)
