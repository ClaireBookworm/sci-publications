# Black CsPbI₃ has a Cs–I distance within 0.034 Å of the shortest Pb–Pb distance in yellow CsPbI₃

A distance near 4.67 Å is a candidate marker for a chain of lead iodide octahedra during conversion from black to yellow CsPbI₃. The marker works if the two atoms are known to be Pb. In a total pair distribution function, the chemical identity of a pair at that distance can be ambiguous. We quantified that ambiguity using published crystal structures. All distances below refer to refined mean positions.

## Transfer from tin to lead

We fixed a cutoff using four CsSnI₃ structures from one paper. For each structure we divided the shortest metal–metal distance by the cube root of the volume per formula unit. The yellow tin structure gave 0.765. The black tin structures at 300, 380 and 500 K gave 0.997 to 1.000. We froze the midpoint, 0.880785, before reading the coordinates of any lead structure. A ratio below the midpoint predicts yellow.

| Held CsPbI₃ crystal | Temperature | Shortest Pb–Pb (Å) | Ratio | Sensitivity interval |
|---|---:|---:|---:|---:|
| Straus et al., yellow δ | 295 K | 4.6724 | 0.7710 | 0.7552–0.7871 |
| Straus et al., black γ | 295 K | 6.1675 | 0.9962 | 0.9783–1.0144 |
| Stoumpos et al., yellow δ | 293 K | 4.6685 | 0.7711 | 0.7553–0.7872 |

All three have space group Pnma. The ratio resolves the two structures even when that label is identical. The smallest margin from the cutoff was 0.110, above the prespecified 0.04 target. A fixed distance cutoff of 5.36472 Å gave the same assignments. These data support both rules over the tested range. The sensitivity interval allows independent changes of ±0.05 Å in distance and ±1% in the volume-derived length. The two held works supply three refinements, including only one black crystal. The intervals describe measurement perturbations, not variation among preparations.

## An overlapping pair in the black crystal

A full-occupancy Cs–I pair in black CsPbI₃ measures 4.7061 Å. It lies 0.0336 and 0.0375 Å from the respective yellow Pb–Pb contacts. A symmetric window of ±0.10 Å around either yellow contact therefore also accepts this pair in the black crystal. Within the two yellow structures themselves, an I–I distance lies 0.0963 and 0.0981 Å from the shortest Pb–Pb distance. For a tin analogue, a Cs–I pair at 4.60288 Å in black tetragonal CsSnI₃ nearly coincides with the 4.60343 Å Sn–Sn contact in yellow CsSnI₃.

These separations limit what a radial position alone can establish. The calculation does not predict peak height or phase fraction. Thermal motion, correlated displacements, scattering factors and instrument resolution affect the measured profile. The yellow Pb–Pb contact remains well separated from the shortest black Pb–Pb contact by about 1.50 Å. An element-sensitive measurement therefore has a different discrimination problem from a total radial measurement.

## Method and checks

We applied the deposited symmetry operations to fractional coordinates and enumerated atom pairs across periodic cells. We retained sites with occupancy of at least 0.5 and compared each composition to its own yellow reference. Doubling the translation range reproduced every reported number. Restricting the calculation to fully occupied sites preserved all held results. Black orthorhombic CsSnI₃ has split Cs and I sites, so that stricter check leaves its competing pairs unmeasurable. Cubic CsSnI₃ gave the expected ratio of one. Uniform rescaling preserved the ratios. A separate calculation from four explicit vectors reproduced the three held Pb–Pb distances and the black Cs–I distance to the printed precision. A fresh download reproduced the central output byte for byte.

Straus et al. established the phase structures and reported that exposure to moisture drives conversion. The new comparison concerns transfer of the distance cutoff and the competing radial signal. This test uses static refinements. The order or time at which a contact forms during a deposition remains open. A follow-up could collect total and Pb-edge differential scattering during humidification of independently prepared black crystals, with dry black and yellow references. Test whether a growing Pb-sensitive contribution near 4.67 Å tracks the yellow phase fraction from diffraction while the total signal already contains intensity there in dry black material.

## Reproduction

From this directory, run the commands below with Python 3, Bubblewrap and curl. Set DOWNLOAD_LOCK to a local writable lock file on another system. The seven small public CIFs are the only numerical inputs. The script checks their hashes. Compare output to files/central-rerun.txt.

```sh
mkdir -p input replay
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input 4117956 4117957 4117958 4117959 4127358 4127359 4335639
sh files/replay.sh input replay > replay/result.txt
cmp files/central-rerun.txt replay/result.txt
sh files/isolate.sh input replay python3 /code/vector_check.py
```

The prediction and held test are in files/discovery.md and files/confirmation.md. Source revisions, licensing, primary references and grouping are in files/source.md. Codex performed the analysis and wrote this report. The responsible SCI pilot role is material-1. The checks are author checks.

[Chung et al.](https://doi.org/10.1021/ja301539s) · [Straus et al.](https://arxiv.org/abs/1905.12486) · [Stoumpos et al.](https://doi.org/10.1021/ic401215x) · [Crystallography Open Database](https://www.crystallography.net/cod/)
