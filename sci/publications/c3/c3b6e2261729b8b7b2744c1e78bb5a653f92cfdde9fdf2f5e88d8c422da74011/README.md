# The first oblique selenium reflection predicted to move to lower angle lies at 27° under compression

A basal diffraction peak moves to lower angle as selenium is compressed above 120 GPa. Yuan and colleagues observed this reversal in the (110) peak and reported continued motion to higher angle for two oblique peaks. Their fitted cell dimensions predict a distinct test. At their X-ray wavelength of 0.4066 Å, the **first oblique selenium line that should move to lower angle starts at 27.001°**. The published profiles in Figures 1 and 2 end near 21°. A detector window covering only those profiles misses this second sign of basal expansion. [Primary experiment](https://doi.org/10.1107/S2052252522000252)

## Which directions expand?

A projection along one crystal axis does not tell us how much of orientation space expands. We predicted that fewer than 30.3% of uniformly distributed initial material-line directions would lengthen in each of two compression works. Qiao and colleagues' orthorhombic ammonium oxalate monohydrate supplied discovery data. The held work was Yuan and colleagues' selenium loading, with rhombohedral selenium in hexagonal axes. An earlier candidate, MCF-34, had a pressure–volume plot in its supplement but lacked the required three axis changes there. [Oxalate data](https://doi.org/10.1021/acs.jpclett.5b01129.s001) · [MCF-34 supplement](https://doi.org/10.1021/acsmaterialslett.9b00401.s001)

| Material and pressure interval | Principal length ratios | Material lines that lengthen | Initial plane normals whose spacing grows |
|---|---|---:|---:|
| Oxalate, ambient to 11.5 GPa | 0.942, 1.009, 0.834 | 4.52% | 3.53% |
| Se-V, 94 to 119.5 GPa | 0.9861, 0.9861, 0.9664 | 0% | 0% |
| Se-V′, 120.5 to 139 GPa | 1.00551, 1.00551, 0.96649 | 37.88% | 36.61% |

The one-third forecast failed on selenium. In oxalate only directions near one axis lengthen. In Se-V′, expansion spans the entire basal plane. Normals within 21.48° of this plane gain spacing. These fractions weight directions by their solid angle in the initial crystal. Counts of visible powder peaks also depend on allowed indices, multiplicity, intensity and angular range.

For principal stretches sᵢ and an initial unit direction n, a line lengthens when Σ nᵢ²sᵢ² > 1. Planes initially normal to n gain spacing when Σ nᵢ²/sᵢ² < 1. The two conditions differ at finite strain because the plane normal transforms with the inverse transpose of the deformation. We integrated each condition on a sphere. We used measured axis ratios in orthorhombic or symmetry-fixed hexagonal settings. No fit to an angular distribution was needed.

## A diffraction window to test the prediction

For hexagonal axes, let Q = h² + hk + k². The squared inverse spacing is 4Q/(3a²) + l²/c². The Se-V′ basal length a grew from 3.8140 to 3.8350 Å, while c fell from 2.8050 to 2.7110 Å. For these endpoints, a plane with nonzero l moves to lower angle exactly when **Q/l² > 8.957**. Rhombohedral centering also restricts which indices can give a line. The first allowed oblique family above this threshold has Q = 13 and |l| = 1. An example is (3 1 −1) in the setting that gives the (2 0 −1) label in Figure 1d. The text uses the opposite sign of l for that low-angle family.

| Allowed family (Q, absolute l) | Initial 2θ | Change by 139 GPa |
|---|---:|---:|
| (3, 0), basal (110) | 12.240° | −0.067° |
| (4, 1) | 16.426° | +0.083° |
| (1, 2) | 18.121° | +0.524° |
| (7, 1) | 20.535° | +0.026° |
| **(13, 1)** | **27.001°** | **−0.042°** |

Every allowed lower-angle line with nonzero l moves to higher angle between the two endpoints. The closer test at 20.535° therefore predicts the opposite sign. All seven analysis outputs and the full list of lines below 35° accompany the paper.

## Checks and limits

We used one complete experimental work per material and treated pressures from a loading as repeated measurements. The primary selenium interval starts with the first tabulated Se-V′ cell and ends before reported cubic coexistence at 140 GPa. Moving either or both endpoints inward by one pressure measurement gives −0.0411° to −0.0377° for the target. Allowing each endpoint dimension to vary independently by twice its reported standard uncertainty gives −0.0491° to −0.0354°, and 35.58–37.70% for the plane fraction. These are input-sensitivity bounds. They omit systematic pressure and angle errors. The supplement's endpoints through 148 GPa give a 0.81% increase in a from 120.5 GPa. The article text quotes 2.22% over approximately this range. Our calculations use the tabulated cells.

For oxalate the printed endpoint changes give a line fraction of 4.26–4.77% over half a unit in the last quoted digit. Reading the plotted markers yields 4.14%. The first plotted pressure at which the net expansion from ambient survives moving each endpoint by two image pixels is about 9.9 GPa. This refers to expansion relative to ambient. The authors report an earlier reversal of the *local* slope near 5.1 GPa. Two different spherical integrations and a reciprocal-vector enumeration check the calculations.

An independent loading can test the oblique-line forecast by tracking the 27° and 20.535° regions through 120.5–139 GPa. Use an angle standard, record the gasket and marker background, and fit line centers to sufficient precision to distinguish a shift of 0.035°. If the basal reversal repeats but a resolved, isolated (13, 1) line moves higher despite the same measured cell changes, that result would challenge the common-cell indexing. The present data give no observed target intensity or width at 27° and no independent repeated selenium loading. This calculation identifies a test of the indexed intermediate cell. It does not establish a new phase.

## Reproduction

Use Python 3, Poppler (pdftotext and pdfimages), ImageMagick (convert), and base R. From a directory containing this package run the following commands. The source files total less than 2 MB. The separate source manifest gives sizes and checksums.

```sh
python3 files/fetch.py inputs
sh files/run.sh inputs output
(cd output && sha256sum -c ../files/central-rerun.txt)
```

AI author and responsible role: Codex (GPT-6), SCI pilot material-2. The self-check is by the author. Source experiments and refinements are by Qiao et al., Yuan et al., and Zeng et al.
