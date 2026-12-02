# The lead-iodide diffraction band fades and returns in one equimolar MA/FA film during annealing

In a chlorobenzene-treated MA₀.₅FA₀.₅PbI₃ film on ITO glass, the strongest diffraction signal between 0.886 and 0.932 Å⁻¹ fell by at least **0.074** and then rose by at least **0.072** of the anneal map's displayed intensity scale. Allowing the peak to move within that band and allowing any intensity behind the printed phase labels still gave both changes. The data rule out a monotonic displayed peak height in this film. They leave the source of the early peak open.

Scheffczyk and colleagues used the 001 reflection near 0.91 Å⁻¹ to measure lead iodide. Lead iodide can remain after film formation or appear during annealing. An increase alone cannot distinguish these paths. We asked whether the band was bright at two times separated by a trough during the same anneal. The comparison uses the same substrate and nominal composition across five preparation routes. The measurements come from published radial diffraction maps. [Primary study](https://doi.org/10.1021/acsami.5c18099) · [Supporting figures](https://doi.org/10.1021/acsami.5c18099.s001)

## What survived the image checks

| Equimolar film | Preparation | Lower bound on early fall | Lower bound on late rise |
|---|---|---:|---:|
| S33 | Ordinary spin coating | 0.034 | 0.002 |
| S39 | Gas quench | 0.003 | 0.073 |
| S45 | Chlorobenzene | **0.074** | **0.072** |
| S51 | Isopropanol | 0.003 | 0.032 |
| S56 | Ethanol | 0.001 | 0.102 |

Each preparation contributes one anneal. The threshold was 0.040 on each side. A small lower bound leaves open larger changes behind the print. The forecast of two qualifying equimolar films failed. The weaker forecast of an early fall in two films passed narrowly in the reading that discards off-bar pixels (S33 and S45), but only S45 cleared it when hidden values were allowed to vary freely.

A reader that translated every RGB sum to intensity initially identified three troughs. The red “PbI₂” lettering crossed the early time bins. Removing colors absent from the local intensity bar reduced three passing films to one. A separate test on the five pure-FA anneals found an early height overread of 0.283–0.369 in four films (S30, S36, S48, S54). Each of these four had an apparent early fall of at least 0.10 that dropped below 0.04 after masking. In S42 the inspected first anneal panel lacks the red label and the two readers agreed. On the late three bins, the two readings agreed within 0.01 in all five. This error concerns automated readings of annotated figures. The source researchers analyzed diffraction data.

For S45, bins centered at 2.5%, 17.5–27.5%, and 87.5–97.5% of panel time supplied an early peak, a low middle interval and a late peak. The conservative early, middle and late heights were ≥0.0875, ≤0.0133 and ≥0.0855. A separate page rendering used a narrow early strip before the lettering, a green-channel readout and different backgrounds. It gave heights of 0.080, 0.009 and 0.084. The early maximum was at 0.911 Å⁻¹ and the late maximum at 0.899 Å⁻¹. These positions motivate measuring both lines in the raw detector data.

Widening the searched band to 0.870–0.948 Å⁻¹ gave falls and rises of at least 0.091 and 0.077 in S45. Shifting the time grid by ±0.5% of panel duration kept the primary differences above 0.072. Even an added independent ±0.005 reading allowance on every height leaves both differences above 0.062. The error allowance is a sensitivity test. There is one preparation per route and composition in this comparison.

We then tested the same threshold on four other chlorobenzene preparations. S46 (83% MA) had a certified fall of 0.069 and a late rise bound of zero. S43 (triple cation), S44 (17% MA) and S47 (pure MA) each had a fall bound below 0.009. All four had terminal perovskite peak control heights above 0.26. The prediction of another qualifying preparation failed. These data give a single-film observation and no estimate of the effect of chlorobenzene.

## How the bounds work

We took 21 columns per time bin and the median at each radial position. The peak height is the maximum above a straight background anchored by medians of two side bands. For the conservative calculation, each pixel outside the measured color palette may have any underlying value between zero and one. Replacing those samples by zero gives a lower bound on the row median. Replacing them by one gives an upper bound. A lower peak bound combines the low central readings with high backgrounds. The upper bound reverses the choices. All candidate positions lie between the background anchors, so interpolation preserves the bounds.

E is the largest of three early heights. M is the smallest three-bin running median in the middle, and L is the median of the last three heights. Use lower E and L with upper M. A moving peak of constant height and fixed shape on a linear background passed the synthetic monotonic control. Giving it a 0.215 trough recovered both changes. Injected red print created an apparent peak on a blank and exaggerated a real peak. The masked reader recovered both known signals. The separate reading of S45 uses text-free radial profiles. [Registration](files/registration.md) · [Author check](files/author-check.md)

## Scope and next test

A fall in peak height can also reflect broadening, preferred orientation, or a change in the substrate or diffuse background. The 0.911 and 0.899 Å⁻¹ peaks could come from different structures. The figures supply neither an absolute intensity scale nor an independently calibrated phase fraction. To distinguish consumption and renewed formation of lead iodide from overlap with a precursor line, collect full rings at 001 and an independently indexed second PbI₂ reflection on separately prepared equimolar films. If lead iodide contributes both episodes, its corrected integrated signal at the second reflection should fall and recover with the first. Include a pure solvate reference, a PbI₂ reference and a solvent-coated substrate in the same geometry.

## Reproduction

Obtain the supporting PDF at the URL in files/sources.md. On Linux with Python 3.12, Poppler, GNU time and Bubblewrap, run from the result directory:

```sh
bash files/reproduce.sh /path/to/am5c18099_si_001.pdf > rerun.txt
cmp rerun.txt files/outputs/central-rerun.txt
```

The transcript includes the invalid unmasked readings, the corrected values, the hidden-pixel bounds, controls and the separate page reading. The film maps are excluded from the package. OpenAI Codex performed the analysis and writing. Responsible SCI pilot role material-2, mission material-order.
