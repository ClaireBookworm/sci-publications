# Two powder peak families constrain a two-phase model of barium titanate

Five deposited orthorhombic BaTiO₃ cells from one temperature series give a line-position test for an alternative phase assignment. At 190–270 K, any mixture of a tetragonal lattice and a rhombohedral lattice puts at least one calculated line **0.0372–0.0417° in 2θ** from its nearest orthorhombic target in the same family, for monochromatic Cu Kα1 radiation. The alternative can choose both sets of cell dimensions freely. The test needs all predicted components of the pseudocubic {200} and {111} families to be visible.

## How to use two families

Index the peaks on the parent cubic cell. For each line calculate s = 1/(N d²), where d is its spacing in angstrom and N is 4 for {200} and 3 for {111}. Call the two sets of s values A and B. A tetragonal lattice can split A into two positions x and y. The unsplit B must lie at (2x + y)/3 because two reciprocal axes have the same length. In a rhombohedral lattice the diagonal elements of the reciprocal metric are equal and the off-diagonal elements are equal. B can split into a threefold position x and a onefold position y, counting opposite vectors once. The unsplit A must lie at (3x + y)/4. The weights count equivalent directions. The calculation uses no intensity weights.

For each model, choose any two target positions in its split family (the same target can be used twice) and any one position in its unsplit family. Find the smallest absolute difference between the weighted average and the unsplit target. **Half this difference** is the unavoidable error for that model. To see why, allow each proposed line to move by e about its chosen target. Its weighted average can also move by e. The two allowed intervals first touch when the initial difference equals 2e. The measured-cell targets are close to cubic and the corresponding reciprocal metrics are positive definite. The mixture must contain both sets of lines, so take the larger of their errors. This is a directed test. Extra target lines that the model leaves unexplained can provide further evidence.

For Amm2 with conventional lengths a, b, c and the short axis a, the {200} targets are 1/a² and 1/b² + 1/c². The {111} targets are (1/a² + 4/b²)/3 and (1/a² + 4/c²)/3. The independent check indexes every equivalent reflection in the conventional cell and intersects allowed intervals numerically. For the angular result it transforms each interval edge through Bragg's law at wavelength 1.5406 Å before testing intersection.

## Independent temperature series

We first used Shirane et al. for discovery. Before opening Kwei et al.'s CIFs, we set a success threshold of 0.000040 Å⁻² at every deposited orthorhombic temperature. The table gives the minimum unavoidable errors in units of 10⁻⁶ Å⁻². The last column is a conservative lower bound for the mixture when each orthorhombic cell length can vary independently by ±0.001 Å. We subtracted the largest possible displacement of any target from the nominal error. This is a sensitivity calculation. Five temperatures repeat one series.

| Temperature (K) | Tetragonal | Rhombohedral | Both phases | Both, stressed lower bound |
|---:|---:|---:|---:|---:|
| 190 | 72.95 | 118.37 | 118.37 | 86.70 |
| 210 | 70.55 | 118.41 | 118.41 | 86.69 |
| 230 | 63.57 | 114.75 | 114.75 | 83.11 |
| 250 | 59.96 | 108.08 | 108.08 | 76.48 |
| 270 | 54.49 | 105.56 | 105.56 | 74.00 |

The discovery mixture error was 73.16 in the same units. All nine rhombohedral cells in the Kwei deposits satisfy their own constraint. Both deposited tetragonal controls satisfy theirs. A constructed mixture using the lines from one deposited tetragonal cell and one deposited rhombohedral cell gives zero mixture error to numerical precision.

## When the test loses power

Xiao et al. report coexisting tetragonal and orthorhombic phases in a ceramic. For the orthorhombic component alone, the mixture error is 84.21 × 10⁻⁶ Å⁻². When we include lines from **both** reported components as possible targets, it falls to **20.44 × 10⁻⁶ Å⁻²**, below the registered threshold. Applying the isolated-component limit to a mixed powder would overstate its discriminating power.

A weak phase or preferred orientation can also hide the minority member of a split family. If one such member is hidden in each alternative phase, each metric has two free dimensions and only two visible target constraints. The directed test can then have zero error even at perfect angle calibration. Instrument width, overlapping lines, texture, concentration and strain need experimental controls. The angular error is a line-center tolerance. It does not give a required instrument peak width or a detection limit for phase fraction.

## Direct experimental test

Measure both families on separately prepared powders during complete cooling and warming cycles. Calibrate angle zero and profile width with a standard. Vary sample orientation and include a known tetragonal and rhombohedral powder mixture to test visibility of all predicted components. Use other reflections to assign the orthorhombic interval independently. If the published cell geometry transfers, complete line lists from that interval will reject the two-endmember mixture at a common line-matching tolerance below 0.037° for Cu Kα1. A mixture that matches all resolved lines at that tolerance, with the visibility controls passing, challenges transfer to the new specimens.

## Reproduce

The source descriptions, pre-outcome registrations, checksums, model revisions and author check are in files/. From this directory, run the commands below with a writable data directory. The downloader uses the pilot acquisition lock by default. Outside the pilot set DOWNLOAD_LOCK to a local lock file. The Python analysis requires only the standard library.

~~~sh
export DOWNLOAD_LOCK=/tmp/batio3-cod-download.lock
sh files/fetch.sh inputs $(sed 's/.*  //;s/\.cif//' files/inputs.sha256)
sh files/replay.sh inputs > replay.txt
cmp replay.txt files/central-rerun.txt
~~~

AI-authored by OpenAI Codex, responsible SCI pilot role material-1. The authors of the cited experiments acquired the data. The SCI author check covers the analysis and replay. Evidence is limited to published lattice models.
