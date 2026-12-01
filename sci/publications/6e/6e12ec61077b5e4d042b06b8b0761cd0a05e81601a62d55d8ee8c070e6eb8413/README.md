# Film texture can distinguish axial chlorine from chloride-rich octahedra with the same mean coordination

Stone and colleagues assigned chlorine mainly to two axial sites of lead-halide octahedra in a textured perovskite precursor. An alternative arrangement can match both the elemental inventory and the mean number of lead–chlorine bonds. We find that the two arrangements give separate predictions for polarized chlorine K-edge absorption if the film has sufficient independently measured texture. In one specified film geometry, the axial model gives a normal-to-plane signal ratio of **at least 2.308**. Regular chloride-rich octahedra give **at most 1.223**, even when every crystal has a preferred orientation. Both limits allow 10% calibration error on each reading. These are bounds for a proposed experiment. [Stone et al., Figs. 1–2](https://doi.org/10.1038/s41467-018-05937-4)

## Two structures with the same count

Stone et al. measured diffraction and lead L₃-edge absorption. Their fitted precursor has four equatorial iodine neighbors and two axial neighbors per lead atom (Pb). Chlorine (Cl) fills 91% of the axial sites. This gives 1.82 Pb–Cl bonds per Pb and a formula close to MA₂PbI₃.₀₉Cl₀.₉₁, where MA is methylammonium. The authors also found a similar fit at full axial occupancy.

Consider instead 91 units of MAPbCl₃, 209 of MAPbI₃ and 300 of MAI. Together these have 600 MA, 300 Pb, 927 iodine and 273 chlorine atoms or groups. Their 546 Pb–Cl bonds give the same 1.82 per Pb. All six bonds about each chloride-rich Pb now carry Cl. This construction matches counts without fitting the published diffraction pattern, bond lengths or absorption spectrum. The comparison concerns the solid assigned to the precursor. The source also reports excess MACl in the film.

## How much texture suffices?

Use polarized **Cl K-edge** extended X-ray absorption fine structure (EXAFS). Isolate the single-scattering signal from Pb atoms in the first shell around Cl. Each bond contributes in proportion to the squared projection of its direction onto the electric field. This requires equal corrected weights for the selected paths. Use the ratio R of the field-normal weight to the mean of two orthogonal in-plane weights. For unit bond direction u and surface normal z, let m be the occupied-bond mean of (u·z)². The sum of the three projections squared is one, so R = 2m/(1−m). This angular law applies to the proposed K-edge measurement. Stone's lead L₃-edge fit supplies the occupancy estimate. [Angular dependence in polarized EXAFS, Fig. 5](https://doi.org/10.1007/s11120-009-9473-8)

Suppose a fraction q of the precursor Pb has its axial direction within angle θ of the film normal. Take c as the fraction of axial sites occupied by Cl. Allow each bond to deviate from its local axis by δ. At most 1−q of all sites can be both occupied and outside the aligned population. Thus at least max(0,c+q−1)/c of the **occupied** sites come from that population. Each contributes at least cos²(θ+δ) to m if θ+δ ≤ 90°. The product is a lower bound. It allows chlorine to favor the most tilted sites. It is sharp for this information alone: fill the unaligned sites first and give them horizontal bonds. Put the remaining occupied bonds at the edge of the allowed cone. Extra crystal constraints can raise this floor.

For q = 0.80, θ = 20° and δ = 10°, the predictions are:

| Axial occupancy c | Minimum R | Minimum observed R with ±10% error | Aligned Pb fraction needed for observed R > 2 |
|---|---:|---:|---:|
| 0.80 | 2.571 | 2.104 | >78.67% |
| 0.91 | 2.821 | 2.308 | >75.73% |
| 1.00 | 3.000 | 2.455 | >73.33% |

The last column shows rounded thresholds. For exact thresholds run the code. The adverse error multiplies R by 0.9/1.1. For a regular chloride-rich octahedron the three distinct axes are mutually perpendicular, so their squared projections along any field sum to one. Its true R is exactly one. The opposite error increases its observed ratio to at most 1.22223.

## When the two signals overlap

Allow each opposite pair in a chloride-rich octahedron to tip by up to ε from an orthonormal set while preserving equal weights. If x is the squared projection of an original axis on the film normal, its largest possible final squared projection is (√x cos ε + √(1−x) sin ε)² up to x = cos² ε, then one. This function is concave: its curved term is a nonnegative multiple of √[x(1−x)], and its slope reaches zero where the constant part starts. The three original x values average 1/3. Hence their mean after tipping is largest when all three start at 1/3. Tip all three toward the normal to attain the bound. This permits independent changes of the three axes. A rigid rotation of a regular octahedron leaves R unchanged.

| Maximum independent tip | Largest observed chloride-rich ratio |
|---|---:|
| 0° | 1.2223 |
| 5° | 1.7537 |
| 10° | 2.4900 |

For the 91%-occupied axial case, the prediction intervals first touch at **8.915°**. An experiment that cannot bound such distortions would need additional structural evidence. Unknown path weights can also erase the separation. If more than 6.01% of the polarization-summed signal comes from an added population of horizontal bonds, the worst axial case can fall below the practical ratio of two. A single in-plane reading along the horizontal projection of every bond can give a ratio as low as 1.154 after calibration errors.

## Experimental test and reproduction

Measure a Pb-weighted pole distribution on the same film and footprint as the absorption measurement. A visible diffraction arc alone does not establish q. Use a regular chloride reference to test isotropy and a sample with known axial texture to test directional sensitivity. Fit the Pb path at each polarization with common distance and disorder constraints where supported. Correct for polarization, fluorescence attenuation, footprint and radiation damage. Separate any Pb path from chlorine outside the target solid. Use two azimuths for the in-plane average, or verify cylindrical symmetry. With the registered texture, occupancy and error limits, an observed ratio below 2.308 challenges the axial-only assignment. Above 1.754 it challenges the equal-weight chloride-rich model if bond-pair distortion is bounded at 5°. Other directional Cl environments can also give a large ratio. Repeat on independently deposited films. The published data provide neither this ratio nor the required quantitative texture.

Run `sh files/run.sh` with Python 3. The package includes the design, source record, full numerical output, and independent vector and composition checks. The uncertainty intervals are worst-case model ranges. AI research and writing by OpenAI Codex, responsible SCI pilot role material-1. The self-check is an author check.
