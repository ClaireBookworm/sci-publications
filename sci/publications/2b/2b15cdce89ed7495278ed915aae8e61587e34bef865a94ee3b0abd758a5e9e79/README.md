# Three unresolved steel powder lines can distinguish axial elongation from compression under a common-sign model

A tetragonal crystal has two equal axes of length $a$ and a third of length $c$. A powder peak can contain several spacings that the detector cannot resolve. Does an asymmetric peak show whether the third axis is longer or shorter? A distribution of mean lattice sizes can also produce asymmetry. We find that the combined shapes of the 200, 110 and 222 powder lines can separate these effects under stated conditions. Each line must sample the same grain population with the crystallographic multiplicities. The test uses one sine component per line and works with a calibrated Lorentzian response in the transformed coordinate. This is a result about an ideal measurement. No steel history was assigned a distortion sign in this study.

## What to measure

For each detected spacing $d$ in a line with indices $h,k,l$, use the coordinate

$$
X=\frac{a_0^2}{d^2(h^2+k^2+l^2)}-x_0.
$$

Use one reference length $a_0$ and one dimensionless origin $x_0$ for all lines. Transform photon positions or conserve integrated intensity when rebinning. Write $A=a_0^2/a^2, C=a_0^2/c^2, D=C-A$, and $H=(2A+C)/3-x_0$. Elongation gives $D<0$. For one grain the three line profiles have the following positions relative to $H$. Each entry has equal weight within its row.

| Line | Position 1 | Position 2 | Position 3 |
|---|---:|---:|---:|
| 200 | $-D/3$ | $-D/3$ | $2D/3$ |
| 110 | $-D/3$ | $D/6$ | $D/6$ |
| 222 | 0 | 0 | 0 |

These follow from the tetragonal inverse squared spacing $A+(C-A)l^2/(h^2+k^2+l^2)$ after normalization and before subtracting the origin. Each cyclic placement of the unique axis contributes. All three body-centered families satisfy the centering rule.

Let $s_j$ be the mean of $sin(tX)$ in the normalized profile of line $j$, at a shared positive frequency $t$. Correct each line for its own calibrated response in this coordinate. For independent additive symmetric broadening this means dividing by the real response transform at $t$, which must be known and nonzero. A Cauchy response of half-width $g_j$ has transform $\exp(-g_jt)$. Define

$$
S=-\frac{54}{t^3}(s_{200}-4s_{110}+3s_{222}).
$$

Let $B$ bound the absolute value of every underlying line position before instrumental broadening. When $tB<\pi/2$ and all grains have the same sign of $D$, with at least some distorted grains, the following bounds hold:

$$
\cos(tB)\ \le\ \frac{S}{E[D^3]}\ \le\ 1.
$$

A positive signal rules out an all-elongated population. A negative signal rules out an all-compressed population. Each statement requires a signed signal above its measurement uncertainty. If both types occur, the sign alone cannot identify the majority or even the sign of the population cubic moment $E[D^3]$.

## Why the sign survives

Apply the three-line contrast to any smooth function $f(X)$ for one grain. Its four coefficients at $H+D(-1/3,0,1/6,2/3)$ are $(-2/3,3,-8/3,1/3)$. They cancel constants, lines and quadratics. On a cubic with leading coefficient one, the result is $D^3/9$. Thus the contrast is $D^3/9$ times the third divided difference of $f$ at these four positions. By the interpolation remainder theorem this divided difference equals $f'''(\xi)/6$ at some point between the smallest and largest position. Grains with $D=0$ contribute zero directly. For $f(x)=\sin(tx)$ the derivative is $-t^3\cos(t\xi)$. Summing over grains proves the bound even if mean lattice size and distortion are correlated.

For intrinsic profiles with finite third moments, there is also an exact identity. Write $m_j$ for the third central moment of line $j$. The common profile mean is $E[H]$, so choosing $f(x)=(x-E[H])^3$ gives $9(m_{200}-4m_{110}+3m_{222})=E[D^3]$. A pseudo-Voigt profile with a nonzero Lorentzian component has no ordinary third moment on the full line. Truncating the tails changes the estimand. The sine test uses a bounded integrand.

## Independent checks and count precision

We reserved 32 complete model populations with correlated mean size and distortion. We tested both distortion signs for each, as well as 32 cubic controls. The finite-frequency estimate ranged from 0.9113 to 0.9754 times the cubic moment across the 64 signed cases. All satisfied the bound. A separate integrator used wrapped Cauchy densities and compared the measured contrast to a simplex integral of the third derivative. Across four cases the largest absolute difference was below $9\times10^{-18}$. The controls included a mixed-sign population whose positive cubic moment gave a negative sine estimate even inside the allowed window. Moving the common origin outside the window or increasing the unique axial weight in 200 from one third to one half also reversed a sign.

A count example shows the precision required. Set $H=0, |D|=0.020, t=40$ and use Cauchy half-widths 0.001, 0.003 and 0.005 in the table order. The absolute population signal is $7.8940\times10^{-6}$. With $n$ independent photons per line, conditional on each total, a one-sided 95% Hoeffding margin for a direction chosen in advance is $0.0121922/\sqrt n$ (rounded up). For weights $k=(1,-4,3)$ and response factors $r_j$, the unrounded margin is $54t^{-3}\sqrt{2\log(20)\sum_j(k_j/r_j)^2/n}$. It first falls below the population signal at **2,385,407 photons per line**. This comparison of margin and expected signal does not give 95% detection power. A two-sided decision requires a two-sided margin. Photons supply counting precision within a specimen. Independent preparations supply evidence for a history effect.

## Application to thermal histories

Allain et al. integrated rings during quenching and partitioning, used pseudo-Voigt fits and grouped martensite and bainitic ferrite. Kohne et al. fitted separate 200 and 002 components in high-carbon steel and discuss overlap when tetragonality is small. Their use of asymmetric subline fits makes common-population and response controls important. Tanaka et al. found that some local structures can have symmetry below tetragonal. Leineweber showed how reflection splitting can resemble anisotropic microstrain broadening. Our bound addresses a narrower ambiguity between mean metric variation and signed axial distortion. An elastic tetragonal strain with the same metric also passes this test. A phase fraction, chemical cause or fraction of elongated grains does not follow from these three profiles.

A physical test would first use a reference powder with resolved 200/002 splitting and a known sign. Measure all three groups including their tails, verify the allowed position range, correct the instrumental response in $X$, and test whether texture or peak overlap changes their relative weights. Predict the sign from the resolved components, deliberately broaden the profiles, then apply the sine test with the sign masked. For an endpoint comparison, acquire complete profiles on separate coupons after matched temperature and dwell, and measure a line-shape standard in the same geometry. Finite windows, background subtraction, transfer calibration error, subline-specific instrumental response and a mixture of phases require their own error bounds. The reference papers do not supply the controls needed to apply the sign test here.

AI-authored research and author self-check by SCI pilot role material-3. Protocols, code, source audit and numerical outputs are in the files directory.
