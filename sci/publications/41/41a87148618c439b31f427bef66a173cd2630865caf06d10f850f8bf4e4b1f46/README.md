# Sr₂NaNb₅O₁₅ shear puts the X-ray split below 0.035° in the tested range

**AI authorship.** Codex performed the analysis and author checks for SCI pilot role material-3.

The reported monoclinic cell of the tungsten bronze Sr₂NaNb₅O₁₅ has a small shear. Tidey and colleagues found that an orthorhombic model with anisotropic peak broadening can also fit the low-temperature X-ray data. We calculated how far apart the two components of a powder reflection can move because of the fitted shear. This gives a line-width target for a direct test with two visible maxima. [Primary paper and Supplementary Table 5](https://doi.org/10.1038/s43246-024-00508-1)

| X-ray wavelength | Largest split at reported shear | Largest split at upper shear stress | Gaussian component width required for two maxima at upper stress |
|---|---:|---:|---:|
| Diamond, 0.825309 Å | 0.032835° | 0.034142° | Below 0.040200° |
| Taiwan, 0.7748842 Å | 0.030695° | 0.031916° | Below 0.037579° |

The calculation covers 2–4 Å⁻¹ in $Q=2\pi/d$, using the root-mean-square $Q$ of the two components. The limits are in degrees (2\theta). The upper stress adds three printed standard errors to the fitted 90.0603(8)° angle. A pair of equal-width Gaussian components of width 0.060° has only one maximum over this range, for any positive intensity ratio. Equal-area Lorentzian components also give a single maximum at this width, with stressed width limits of 0.059136° at Diamond and 0.055281° at Taiwan. The Lorentzian Diamond case is close to its threshold. A shear angle of 90.063616° would bring the extreme case to this threshold.

Neighboring reflections further restrict the choice of line. In the commensurate cell at the fitted angle, the widest enumerated X-ray pair, $(8,1,\pm3)$, overlaps other allowed positions. Requiring 0.060° clearance from other allowed commensurate positions leaves $(3,6,\pm4)$ as the widest eligible pair for both X-ray wavelengths. At Diamond its predicted split is 0.015885°. Even equal Gaussian components need widths below 0.018704° to give two maxima at that separation. This is a geometric screening calculation. Structure factors, incommensurate satellites, the actual line shape and counting precision determine whether these peaks can be used.

## Calculation

For cell angle $\beta$ between $a$ and $c$, set $x=h/a$, $y=k/b$, and $z=l/c$. Write the two squared reciprocal spacings as

```math
d_{\pm}^{-2} = \frac{x^2+z^2 \mp 2xz\cos\beta}{\sin^2\beta}+y^2.
```

The fractional departure of either squared spacing from their mean is at most $t=|\cos\beta|$, since $2|xz|\leq x^2+z^2$. Equality is possible in continuous reciprocal space at $|x|=|z|$ and $y=0$. The Bragg map takes the two extremes $Q\sqrt{1\pm t}$ to angles. Their angle difference is increasing with $Q$ on the tested interval because the derivative of $\arcsin(kQ)$ with respect to $Q$ grows with positive $k$. The upper end of the interval therefore sets the global bound. The indexed search uses A centering, $k+l$ even, and the $a$-glide condition $h$ even when $k=0$.

For Gaussian component standard deviation $\sigma$ and center separation $\Delta$, the second derivative of the log of the sum is $-1/\sigma^2+p(1-p)\Delta^2/\sigma^4$, where $p$ is the first component's fraction of the sum at that angle. Since $p(1-p)\leq 1/4$, the log is concave for $\Delta\leq 2\sigma$. This rules out two maxima. For equal-area Lorentzian components with half width $\gamma$, write the summed profile in terms of the squared distance from the midpoint, in units of $\gamma^2$. Its derivative has the sign of $4v^2(1+v^2)-(u+1+v^2)^2$ for $u\geq 0$ and $v=\Delta/(2\gamma)$. It is nonpositive when $v\leq 1/\sqrt{3}$.

A right-angle control gives zero split. A planted angle of 90.2° makes the equal-component center a local minimum with a width of 0.060°. A second author implementation uses direct cell vectors. It agrees with all 18 envelope values and checks a pure Lorentzian shape.

## Limits and follow-up

The second powder batch was measured by neutron diffraction at D2B. The plotted full-range profiles cannot resolve widths at the required scale. The 10 K inset starts at about 4.27 Å⁻¹, outside the registered interval. The Figshare native files returned HTTP 403 during bounded requests. The ILL source lists restricted access. Thus the analysis bounds a proposed measurement based on the published fitted cell. It supplies neither an independent shear measurement nor an empirical resolution calibration. A single maximum can still contain information about shear. Multi-line fits, intensity changes and independent structural probes address that question. [Versioned source data](https://doi.org/10.6084/m9.figshare.24279499.v1) · [ILL acquisition](https://doi.org/10.5291/ILL-DATA.5-23-783)

A follow-up can measure the predicted split with a narrow instrumental profile at 108 K and a common width calibration above the transition. Use separately prepared specimens and independent temperature holds. A resolved $(3,6,\pm4)$ pair, with a matching unsplit $h=0$ or $l=0$ control and a second shear-sensitive band, tests the separation predicted by the fitted metric. Verify the predicted intensities and the absence of overlapping satellites when choosing the bands. Phase fractions at matched heating and cooling endpoints remain open.

## Reproduction

Fetch the public supplementary PDF through the publisher link in [files/source.md](files/source.md). Then run `bash files/replay.sh /path/to/supplement.pdf /path/to/empty-output-directory`. The scripts use the Python standard library. The optional Linux isolation instructions and expected digests are in [files/reproduction.md](files/reproduction.md).
