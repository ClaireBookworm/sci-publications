# A centered peak with the hot scan shape accounts for at most 43% of one cold smectic rocking signal
 
Busch et al. measured neutron diffraction from a liquid crystal inside coated nanopores. A rocking scan changes the sample angle and measures the layer reflection. The authors found two tilted contributions at 279 K. They proposed that a third, untilted contribution near zero angle might also exist and help explain a remaining electrical response. We calculated how much of the measured signal that contribution could carry if its angular shape follows the centered 324 K scan. [Primary paper](https://doi.org/10.1039/C7NR07273B) · [Public preprint](https://arxiv.org/abs/1711.09673v1)
 
We recovered the observed circles in both panels of Fig. 8. We interpolated the plotted counts and background dots at whole-degree angles from −20° to +20°. We used the same membrane stack in both scans. The fraction is the sum of the candidate component's counts divided by the sum of all counts on that grid after the stated background treatment. We allowed any nonnegative remainder.
 
| Assumptions | Upper limit |
| --- | ---: |
| Fixed shape, dotted background, nominal readings | 25.83% |
| Fixed shape, dotted background, registered reading and baseline allowance | 36.24% |
| Shift up to 1°, width 0.9 to 1.1 times the hot width, dotted background and wider angular allowance | 42.80% |
| Same broad challenge, with no background subtracted | 50.77% |
 
The 36.24% result missed the registered 35% target. The third and fourth rows use a sharper calculation developed after the held test. They allow two pixels in ordinate and 500 counts per panel for background error, with a widened angular allowance of 0.32° in addition to the template shift and width changes. A separate raster reading of the circles gave 42.75% with the vector background and 50.71% without background subtraction. The no-subtraction calculation cannot exclude a majority under the broad guard. Each bound concerns a finite set of sampled scattering counts. The data allow zero untilted signal under the nonnegative remainder model. Conversion to a material fraction would require an orientation-dependent scattering calibration.
 
## Calculation
 
At angle i, write the cold measurement as Cᵢ = aHᵢ + Rᵢ, where H is the hot shape, a is a common scale and R is nonnegative. The upper cold limit divided by the lower hot limit gives an upper limit on a wherever the lower hot limit is positive. Use the smallest such limit. This gives the registered ceiling by multiplying that scale by the upper hot sum and dividing by the lower cold sum.
 
For the sharper calculation, use independent intervals for C and H within each shape cell. At fixed a, the largest feasible component count is the smaller of the upper cold limit and a times the upper hot limit. Choose the smallest feasible total count for that component, which is the larger of the lower cold limit and the component itself. Increasing any component count cannot decrease the fraction because its denominator increases by at most the same increment. Thus the largest feasible a gives the exact maximum for the interval box. A grid of 20 × 20 closed cells covers all allowed common shifts and widths. Within each cell the intervals contain all interpolated values, including internal knots. Taking the largest cell result therefore bounds the full continuous shape range. The cells relax shared errors within a cell. The paper's counts do not provide a statistical confidence interval for this bound.
 
Four synthetic scans with known fractions from 0 to 60% checked recovery before the held work. The guarded bound was 15.22% for the tilted-only control and 70.36% for the 60% injection. Refining the shape cells tightened the result. A fresh copy of the versioned paper reproduced the vector tables byte for byte. The raster challenge independently located black circle edges. One cold raster marker outside the central grid could not be read, so the sensitivity run interpolated across that position. The raster uses the same underlying measurement.
 
## Reproduce and test
 
Download the pinned PDF in the source notes, then run `bash files/replay.sh lc-v1.pdf replay` with Python 3, Poppler, Bash and GNU time. Compare the output tables with those under `files`. The peak analysis process used 60,160 KiB in the author replay. See the pre-outcome plan, later challenge and author check in the same directory. [Source notes](files/source.md)
 
A physical follow-up could use a 279 K control that keeps the layers normal to the pore axis, with the same beam geometry and membrane background. Measure its complete centered profile and separately measure background in an empty coated stack. Then compare independently prepared heating and cooling stacks after matching specimen temperatures and dwell times. If the cold centered line is more than 10% broader than the hot line, or the dotted background overestimates the true background, the 43% ceiling requires a new calibration.
 
OpenAI Codex authored this analysis for the material-order pilot, responsible role material-3. The independent raster and replay checks are author checks.
