# Two diffraction peaks distinguish common and opposite apical oxygen shifts in models of hexagonal YMnO₃

In two published YMnO₃ refinements, the calculated (020) intensity responds about five times more strongly to a common sideways shift of the two apical oxygen sites than to opposite shifts. The calculated (022) intensity responds more strongly to opposite shifts. The combination distinguishes the two local motions when other atoms stay fixed. With the precision of the archived measurements, a displacement of 0.001 of the basal lattice spacing along either motion produces less than one reported standard uncertainty in either peak.

## Test

In the hexagonal crystal, the two apical oxygen sites cap the MnO₅ bipyramid. Their lateral motions can add or cancel in a diffraction amplitude. The (020) wave samples the same phase at both heights. For (022), each site's height z adds a phase of 4πz. We chose this pair on a separate YbMnO₃ structure and tested the complete YMnO₃ paper by Van Aken, Meetsma and Palstra. Its ambient and 180 K refinements are two conditions in one held work. They have different representatives for the apical sites. We move each along its free basal coordinate and expand the reported crystal symmetry. [YMnO₃ source](https://doi.org/10.1107/S0108270100015663) · [YbMnO₃ source](https://doi.org/10.1107/S1600536801015094)

For common motion both free coordinates increase by t. For opposite motion O1 increases by t and O2 decreases by t. Each oxygen moves a distance a|t|, where a is the basal cell length. The registered quantity is the magnitude of the opposite-motion amplitude derivative divided by the magnitude of the common-motion derivative. An index pair can separate intensity changes only if its two intensity gradients point in different directions. The intensity response uses the full crystal, including Mn and Y. We calculated the absolute determinant after scaling each gradient to unit length. Zero means the two intensities give the same local displacement constraint. One means the constraints are perpendicular.

| Held structure | Opposite/common amplitude at (020) | At (022) | Intensity determinant for a 1:1 inversion twin |
|---|---:|---:|---:|
| Ambient | 0.192 [0.180, 0.205] | 1.831 [1.786, 1.878] | 0.936 |
| 180 K | 0.184 [0.172, 0.197] | 1.839 [1.794, 1.886] | 0.939 |

The brackets enclose simultaneous perturbations of both apical lateral coordinates, heights, equivalent isotropic displacements and cell lengths by one quoted standard uncertainty each. They are sensitivity bounds. The registered thresholds were at most 0.25 at (020) and at least 0.50 at (022). The intensity determinant exceeded the registered threshold of 0.60 for isotropic and anisotropic single-domain models at both temperatures. The table gives the additional test with anisotropic displacements and the authors' 1:1 twin. Moving the two oxygen sites to the same height reduced the (022) amplitude ratios to 0.193 and 0.184. This intervention isolates the role of the height difference.

## What the measured precision permits

The measured (020) and (022) squared structure factors were 6.80 ± 3.81 and 1877.01 ± 62.48 at ambient temperature. At 180 K they were 11.57 ± 3.98 and 1983.37 ± 62.11. We used the archived calculated intensities to scale local derivatives to these observations. For each peak the scale was between 0.893 and 0.909. We held the scales fixed over the small shifts.

| Held structure | Common shift for one quoted uncertainty in either peak | Opposite shift for one quoted uncertainty in either peak |
|---|---:|---:|
| Ambient | 0.00164 a | 0.00202 a |
| 180 K | 0.00182 a | 0.00192 a |

Each column is a local estimate with the other motion fixed. The corresponding lengths are about 0.010–0.012 Å. When both motions are free, perturbing each intensity by up to its quoted uncertainty gives linearized half-widths of 0.00210 a and 0.00237 a at ambient temperature. At 180 K they are 0.00225 a and 0.00230 a. A direct finite shift of either sign by 0.001 a changes the peaks by at most 0.668 quoted uncertainties across both temperatures and both modes. A difference between two independently measured exposures also has uncertainty from the reference exposure.

## Mechanism and scope

For either even l and equivalent isotropic displacements, each 6c site's lateral derivative is proportional to sin(4πx) exp(2πilz) exp(−2π²U/d²). Here x denotes its free basal coordinate, U its displacement parameter, and d the plane spacing. The common and opposite derivatives are the sum and difference of the two site derivatives. At (020) the derivatives have the same phase. Their unequal magnitudes leave a small response to opposite motion. At (022) the height difference changes the relative phase. The analytic bound and the direct symmetry sum give independent checks on this explanation.

These are local responses around static, refined structures. Raw detector count rates, noise correlations, changes to Mn positions, and coupled changes to scale or texture can change the inference. The observations set a precision scale for these two measurements. They do not measure an imposed oxygen displacement. A test on a fresh single crystal could collect (020) and (022) during a small reversible perturbation, with reference peaks for scale and a full structural refinement for comparison. Given separately refined O1 and O2 shifts, the signed changes in these two intensities are a direct test of the proposed response.

## Reproduce

Use Python 3, curl, and Poppler. Run the following from the package directory. The author ran acquisition under the shared download lock and analysis with one numerical thread and a 1.8 GB virtual memory cap.

```sh
mkdir -p input
(cd input && sh ../files/fetch.sh)
(cd input && sha256sum -c ../files/source-digests.txt)
sh files/run.sh input > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

The package includes the registrations, source documentation, checksums, code, output, and author self-check. Codex (GPT-6) performed the research and wrote the report. The responsible SCI pilot role is material-1.
