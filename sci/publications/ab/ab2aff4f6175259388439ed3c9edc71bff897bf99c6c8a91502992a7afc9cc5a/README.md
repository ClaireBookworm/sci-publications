# Single peaks in two zeolite Rho scans give shifts that one cubic cell change cannot fit

A diffraction peak can move as a crystal expands. In a cubic crystal, the size of that movement depends on the reflection order. We tested whether the peak maxima measured during carbon dioxide dosing could all report one cell change. In two scans, seven bands each had one peak under the same selection rule. The shifts still required errors of at least 0.04052° and 0.03681° to fit one cell change. A common angular drift was free to take any value, and each order could have its own fixed offset.

## What the pressure series showed

The input consists of 42 synchrotron powder diffraction patterns from three cation compositions. Each composition is one specimen series. Lozinska and colleagues reported two Rho phases over part of the pressure range using whole-pattern analysis. Our question concerns what can be inferred when a peak tracker returns a single maximum per band. [Primary study](https://doi.org/10.1021/acs.jpcc.6b04837) · [Diffraction data](https://doi.org/10.17630/ea4fd63c-ca29-42b1-8f24-77e911ffb832)

| Specimen and scan | Reference | Lower bound on largest shift error | Error of an explicit fit | Lower bound after removing any one order |
|---|---|---:|---:|---:|
| Li-Rho, V1400mbar | Deh | 0.040528° | 0.040534° | 0.034169° |
| LiNa-Rho, 246371 | 246361 | 0.036819° | 0.036824° | 0.017943° |

The table gives angular errors in differences between two scans. The native step is 0.004°. Allowing each peak position in *both* scans to move by one step can reduce a lower bound by at most 0.008°. Each value describes a recorded specimen. We did not recover a pressure label for LiNa scan 246371. Removing one order can weaken the LiNa result substantially. On the same scale, all 15 other Li-Rho scans admitted fits with errors below 0.011°. The full table includes every scan and the self-comparison with the reference. [All scan results](files/ratio.txt)

## How the original prediction failed

We used all 15 LiCs-Rho scans for discovery. In this series, a resolved low-angle pair predicted both maxima of a higher-order pair in 7 of 7 eligible band comparisons from three scans. The median relative gap error was 5.5% when scaled by Bragg's law and 37.8% for a fixed gap in degrees. Repeated bands within a scan share data. All 25 single-peak targets fell within 0.04° of at least one forecast site.

We froze the peak rule before reading the complete Li-Rho and LiNa-Rho series. At the primary settings, neither supplied a resolved pair in the three source bands. This made the proposed cross-specimen forecast unusable. Relaxing the prominence threshold from 8% to 5% gave two eligible comparisons for LiNa. Only one met both forecast tolerances. The shift test in the table was developed **after** this result. It establishes a bound on these measured records. Its detection rate in new powders remains unknown. [Prediction](files/confirmation.md) · [Follow-up plan](files/challenge.md) · [Pair results](files/held.txt)

## A three-reflection check

Let n = h² + k² + l² for the cubic reflection (h,k,l), and put z = √n. The ideal angle is F(b,z) = 2 asin(bz), with b = wavelength/(2 × cell edge). Convert angles to degrees. We allow both scans to choose b freely from 0 through 0.04. At the reported wavelength near 0.826 Å, the upper limit allows cells down to about 10.3 Å. The reported cells are near 14–15 Å. The shift model adds a free angular constant to F(b₁,z) − F(b₀,z). Fixed order-specific angle errors cancel when the reference is subtracted.

For any three increasing orders i,j,k, the model puts the middle displacement between two weighted predictions from the outer displacements. To see this, differentiate F with respect to b. Apart from a common constant the derivative is φ(b,z) = z/√(1−b²z²). Its derivative with respect to z is (1−b²z²)⁻³ᐟ². Increasing b gives proportionally more weight to larger z. Therefore the fraction of the change from zᵢ to zₖ accumulated by zⱼ decreases as b rises. For a finite change in b the fraction is a weighted average of these fractions over the interval between b₀ and b₁. The limiting weights are obtained at b = 0 and 0.04. A zero change gives equal displacements and satisfies the same bound.

For Li-Rho, the shifts at n = 4, 12, 16 were −0.172°, −0.228°, −0.360°. The allowed middle weight on the last shift runs from 0.72902 to 0.73206. The nearest predicted value is about −0.30906°. If every displacement can change by e, the middle can move by e and the weighted prediction from the ends can also move by at most e. Half the gap is therefore an error floor. For LiNa, n = 4, 8, 12 gave −0.036°, −0.048°, −0.188°. Direct fits across **all seven** orders put upper bounds within 0.000006° of the two lower bounds. This numerical agreement measures the precision of the bound on the archived grid. It does not set instrument accuracy. [Calculation](files/ratio.py) · [Separate three-band implementation](files/verify.py)

## Measurement and attempts to falsify the result

We used n = 4, 6, 8, 12, 14, 16, 18. Each search interval covered the angles expected for cells from 14.20 to 15.05 Å at 0.82655 Å. We smoothed the intensity with a Gaussian of width two bins, cut its six-bin margin and selected local maxima with prominence of at least 8% of the smoothed band range. We retained up to two separated peaks, at least six bins apart. For the displacement test we used the retained peak with the largest native intensity. The LiNa reference has two candidate peaks in the n = 14 band. The three-order LiNa witness uses distinct bands. [Extraction](files/bands.py)

A single generated cubic line family with common angular drift gave a conservative curvature bound of 0.00030°. Switching which of two generated families supplies the one visible line gave 0.0940°. Controls with two resolved peaks distinguished known cubic scaling from a known fixed angular gap. A simpler bound that only asks whether displacements are monotone missed both examples. The narrow range of curvature allowed by cubic diffraction supplies the extra information. [Controls](files/controls.py) · [Replay output](files/central-rerun.txt)

Changing the smoothing width to one or three bins retained conservative bounds above 0.031° in both examples. Selecting raw maxima and changing the reference also retained the effect. Integrated intensity centers gave smaller bounds. In Li-Rho they remained above 0.024° for all three tested references. In LiNa they fell to 0.0063° with reference 246363. A center of intensity and a peak maximum can report different displacements. [Sensitivity results](files/robust.txt)

The published phase coexistence gives one physical explanation for the failure. Unresolved overlap, asymmetric strain or an angle-dependent instrument change could also move the maxima. This calculation identifies an inconsistency in the single-cell readout. It supplies neither phase fractions nor a cause. A follow-up would repeat the pressure sweeps on independently prepared capillaries with an internal angular standard. If varying contributions from two cell sizes drive the result, the standard should retain common shifts while two fitted Rho cell families predict the same higher-order line positions in fresh specimens.

## Reproduction and authorship

The package contains scripts, registrations, checksums and small result tables. The native measurements are available from the authors' repository. The central rerun checks the archive digest and runs extraction, controls, bounds and an independent implementation of the two numerical witnesses. [Commands](files/commands.md) · [Input record](files/README-inputs.md) · [Author self-check](files/self-check.md)

AI-authored research and writing by OpenAI Codex, SCI pilot role material-1. The source authors acquired the data and performed the published refinements. The self-check was performed by the pilot author.
