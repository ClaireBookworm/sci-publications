# Free dilatometry sets a ceiling on phase-strain sign reversal under a volume clamp

For a two-phase solid with bulk moduli of 120 and 180 GPa and shear moduli of at least 60 GPa, suppose the two thermal histories differ in free external volume strain by at most **100 microstrain**. If fixing total volume reverses the sign of their phase-strain contrast difference, **the weaker of the two opposite signals is at most 15 microstrain**. A compatible laminate gave −14.69 microstrain free and +14.69 microstrain clamped. The numbers describe model solids. The diagnostic uses an independently measured external volume change.

For each history, subtract the mean volumetric strain of phase 0 from that of phase 1. Compare that contrast between histories. Use the same phase geometry and elastic moduli in both histories and fixture settings. The model allows arbitrary prescribed local transformation strains, including variant changes. The fixture constrains only total volume and allows the overall shape to relax.

## The two volume measurements

A stress-free phase dilation is the volume strain that the phase would prefer without stress. Opposite changes in two phases can cancel in the specimen average while elastic accommodation still changes the external volume. With exact cancellation and a bulk modulus ratio at most 1.5, the weaker opposite signal is at most 1/49 of the difference in stress-free phase dilations. Three reserved uniform-shear bilayers attained their tighter, shear-specific limits. One equal-shear periodic cell attained its limit and a cell with unequal shear remained below it. The rational laminate solution independently recovered all three layered limits. Adding a common stress-free volume increment of 0.003 broke the balanced-source criterion. A reference change of this kind matters when applying a chemical calibration.

Free external volume can instead be measured on the intact specimen. For fixed constituent moduli the absolute change in phase contrast is bounded by the absolute free volume difference multiplied by |K₁−K₀|/[(1−f)K₁+f K₀+4 min(G)/3], where f is the reference volume fraction of phase 1. This limit allows unknown phase dilations. Three fresh periodic cells tested the prediction. The entries are strains in microstrain.

| Cell | Free volume difference | Free phase contrast difference | Clamped difference | Upper limit on absolute shift |
|---|---:|---:|---:|---:|
| 8221 | +100 | −19.37 | +4.63 | 24.01 |
| 8222 | −100 | −239.04 | −262.66 | 24.97 |
| 8223 | 0 | +20.24 | +20.24 | 0 |

The independent laminate with 93% stiff phase approached the 15-microstrain limit. Both signs in cells 8221 and F were detectable in the calculation. Physical resolution at these amplitudes depends on the apparatus. The axial source amplitudes fitted in two earlier synthetic 3D sharpness checks (D and E) were about 0.14 at the chosen normalization. They test linear operators. All input and output strains in those checks can be scaled down together. The layered checks reached equality at axial strains below 0.0034.

## Scope and a physical test

Use the formula for a coherent, periodic, two-phase solid in small-strain isotropic elasticity with a common fixture reference. It assumes that the transformation source and phase membership are the same across fixture arms for each history. Peak shifts in a textured material require an independent conversion to phase-average volume strain. Changes in phase fraction, plastic flow, a load-dependent transformation, grain elastic anisotropy and deviatoric fixture forces require other models. No heating/cooling phase fractions or material-specific elastic constants were measured here.

On independent matched preparations, measure all three free specimen dimensions or total volume through the endpoint. Measure the two phase-volume contrasts by calibrated diffraction. Compare a free arm to a hydrostatic volume-control arm and record the deviatoric reaction. Determine phase moduli separately. With the example moduli and a 100-microstrain upper uncertainty limit on the free volume difference, a pair of securely opposite readings both above 15 microstrain would reject a pure volume-fixture explanation under these conditions.

## Reproduce

From the result directory run each supplied script through the resource-limited wrapper.

~~~sh
for script in discover central verify volume; do
    flock /tmp/material3-endpoint-analysis.lock bash files/run.sh "$script.py"
done
~~~

The reports are in files/discovery.txt, files/central-rerun.txt, files/verify.txt and files/volume.txt. The derivation, source audit, registration and author checks are in files/. Codex (GPT-6) conducted the research and wrote the report. Responsible pilot role is material-3 in material-order.
