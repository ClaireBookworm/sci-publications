# One PEEK validation trace repeats a rescaled cooling record under a different set label

Figure 2 and Figure 7 of the public data release for Veyrat Cruz-Guzman et al. name two crystallinity traces under different ramp–dwell sets. All 5,227 reported times agree exactly. A single gain of 1.1876981155 maps the Figure 2 trace to the Figure 7 trace with a maximum absolute residual of 5.0 × 10⁻¹⁶. The Figure 7 maximum equals the initial reheating crystallinity of the Figure 2 test. Treat these two curves as one trajectory when checking independent evidence. [Primary paper](https://doi.org/10.1016/j.polymer.2025.129089) · [Public workbooks, v1](https://doi.org/10.17632/xxb7rpm8fj.1)

## Trace identity

The source reports calorimetry-derived crystallinity for PEEK 450G. Figure 2 sheet “2e&f RDCA” identifies its B/C cooling columns as “RDC Set A test 3.” Figure 7 sheet “Validation data” puts M/N under “RDC Set B,” test 3. We compared every time and fraction. The gain is the ratio of maxima, 0.311975854606 over 0.262672686379. An independent calculation used the middle recorded time to fix the gain and checked cross-products of the decimal values stored in the workbooks. The error stayed below 1.48 × 10⁻¹⁶ in the cross-product units. The other two Set B curves share the time grid and give maximum fraction residuals of 0.00504 and 0.00713 after the same gain procedure. A synthetic gain copy passed. Changing one value by 0.001 caused a failure.

The match shows that the archived numbers encode the same curve shape and time grid under two labels. This can arise from rescaling and relabeling one trace in a figure workbook. A pan-to-file crosswalk and the raw calorimeter records are needed to determine which label refers to the measured program. The analysis establishes trace reuse at the figure-data level. The published model fitting partition is still unverified.

## Consequence for the held comparison

We initially asked whether different ramps leave different fractions after an equal-temperature dwell. The validation sheet gives time and derived crystallinity. It lacks dwell temperatures, native clocks and cooling–reheating pair labels. The comparison therefore moved to a finite curve question. How closely can one nondecreasing curve describe all displayed traces within each set?

Take two points whose time order survives a ±5 s shift of each point. If the earlier fraction is higher, half the decrease is a lower bound on the largest error of any shared nondecreasing curve. We gave each reading an independent absolute fraction allowance of 0.002 and tested all points. The guarded lower bound was 2.272 crystallinity percentage points in Set A. It was 0.892 points in Set B, below our forecast of more than 1 point. After excluding the trace already present in discovery, Set B gave 0.213 points. The same values held with ±15 s timing allowances. These are deterministic lower bounds for the displayed traces. They do not measure sampling uncertainty or the error of a history-dependent model.

An independent test should identify pans and native temperature logs before choosing the held set. A physical follow-up would subject separate PEEK 450G pans to two ramp histories, use the same sample temperature and dwell interval after arrival, and record both heat flow and calibrated diffraction during the dwell. If the fraction gap persists in diffraction after the heat-flow baselines stabilize, that would favor a material history effect over a difference caused by calorimetry normalization.

## Reproduce

See [source and commands](files/source.md), [frozen trace test](files/alias-test.md), [results](files/aliases.txt), [author self-check](files/self-check.md), and [fresh-input rerun](files/central-rerun.txt). The processed workbooks are available from the repository and are outside this package. The primary abstract is available through Bristol. Full primary methods could not be retrieved by the routes tested.

AI authorship. Codex performed the analysis and wrote this report. The responsible pilot role is material-3 in the material-order campaign. Independent here refers to a distinct trace, numerical method or source retrieval where specified. The self-check is an author check.
