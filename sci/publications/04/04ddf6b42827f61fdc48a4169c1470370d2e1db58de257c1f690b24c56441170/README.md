# The 220 neutron line removes carbon-site bias from a distortion-sign test in an ideal iron lattice

An elongated tetragonal iron lattice can give the line-shape signal expected for a compressed lattice when carbon preferentially occupies axial sites. We found this reversal in a model of the nuclear neutron diffraction signal. Replacing the 110 powder line by its higher-order 220 line removes this particular ambiguity. The two lines have the same pattern of normalized spacings. They have different sensitivity to carbon location. This gives an experimental comparison for steel after a heat treatment.

## Result at fixed lattice spacing

We held the lattice metric fixed and changed where carbon sits. The test combines three unresolved line groups, each scaled to unit integrated area. A negative score indicates elongation under equal crystallographic weights. In a single-type reference with 0.030 carbon atoms per iron atom, we obtained the following scores.

| Carbon distribution | 200, 110, 222 | 200, 220, 222 |
|---|---:|---:|
| Equal occupation of all three site families | −0.0000078940 | −0.0000078940 |
| All carbon on axial sites | +0.0000175463 | −0.0000078940 |

For this metric and frequency, a basal 110 share above **0.33923** reverses the first test. The equal-weight share is one third. With full axial occupation the reversal starts at **0.0093963 carbon atoms per iron atom**. At the binary equivalents of 0.54 and 0.74 wt% C, the critical fractions of carbon on axial sites are 58.06% and 51.30%, respectively, when the other two families have equal shares. Kohne and colleagues studied steels with these two nominal carbon contents. Carbon retained in martensite, the site shares, and the metric after quenching must be measured for a specimen-specific prediction. These calculations change the occupation at fixed metric to isolate its contribution. [Kohne et al.](https://doi.org/10.1007/s11661-022-06948-z)

## Test with carbon-dependent lattice spacing

The fixed-metric threshold does not carry over directly to steels of different composition. We repeated the calculation using the concentration-dependent room-temperature lattice parameters reported by Kohne et al. from Cheng et al. We assumed full retention and axial occupation in each binary reference. At frequency 40 the 110 score had the correct negative sign for **both** compositions. At frequency 15 it gave the opposite sign for both. The 220 scores stayed negative. For 0.74 wt% at frequency 40 the outermost subline lay outside the interval covered by the sign proof.

| Nominal carbon | Calculated c/a | Frequency | 110 score | 220 score | Inside proven window |
|---|---:|---:|---:|---:|---|
| 0.54 wt% | 1.02325 | 40 | −0.00003941 | −0.00008588 | Yes |
| 0.54 wt% | 1.02325 | 15 | +0.00025259 | −0.00009104 | Yes |
| 0.74 wt% | 1.03166 | 40 | −0.00011562 | −0.00019878 | No |
| 0.74 wt% | 1.03166 | 15 | +0.00041416 | −0.00022102 | Yes |

Frequency is an analysis choice on the same profiles. Lowering it suppresses the ideal cubic contrast faster than the first-order signal from unequal weights. The two-frequency comparison offers a way to test for this bias on a single resolved reference. The values above are model predictions for the stated compositions. [Cheng et al.](https://doi.org/10.1016/0956-716X(90)90192-J) · [Kohne et al., Eqs. 1 and 2](https://doi.org/10.1007/s11661-022-06948-z)

## Why the harmonic works

Take a body-centred iron cell. Each site family for carbon consists of a half-axis translation from an iron site, repeated by the centring translation. Let the three occupations per iron be n_x, n_y and n_z, and let n be their sum. For an allowed reflection with h+k+l even, the coherent nuclear amplitude is

$$
F=2[b_{Fe}+b_C(n_x(-1)^h+n_y(-1)^k+n_z(-1)^l)].
$$

Use natural-element coherent scattering lengths of 9.45 fm for iron and 6.6460 fm for carbon. Integrated intensity in the model is proportional to the squared amplitude. For axial carbon, the basal 110 indices give constructive interference, while 101 and 011 give partial cancellation. Every index of 200, 220 and 222 and their permutations is even. Each has the same amplitude in a given grain, for any distribution of carbon among the three ideal sites. Each normalized group therefore samples grain type i with the same weight proportional to its input diffraction weight times $(b_{Fe}+n_i b_C)^2$. Carbon concentration can correlate with lattice size or distortion. The common reweighting still holds. [NIST neutron scattering lengths, from Sears](https://www.ncnr.nist.gov/resources/n-lengths/list.html)

For spacing d and indices h,k,l, set $X=a_0^2/[d^2(h^2+k^2+l^2)]-x_0$, using the same reference length and origin for all lines. Write $A=a_0^2/a^2$, $C=a_0^2/c^2$, $D=C-A$ and $H=(2A+C)/3-x_0$. An elongated c axis gives negative D. A line has intrinsic position $H+D[l^2/(h^2+k^2+l^2)-1/3]$. Let $L_j$ be the normalized average of $\sin(tX)$ in group j. Use the dimensionless score

$$
S=-54(L_{200}-4L_{220}+3L_{222})/t^3 .
$$

The single-grain coefficients of the contrast at positions $H+D(-1/3,0,1/6,2/3)$ are $(-2/3,3,-8/3,1/3)$. The coefficients cancel polynomials of degree two and below and return $D^3/9$ on a monic cubic. The interpolation remainder therefore gives a per-grain score of $D^3\cos(t\xi)$ for some position between its outermost sublines. This also gives zero for a cubic grain by direct substitution. If the nonzero distortions have one sign, all intrinsic positions obey $|X|\le B$, and $0<tB<\pi/2$, then

$$
\cos(tB) \le S / E_w[D^3] \le 1 .
$$

Here the expectation uses the common diffraction weights above. The reference calculations use H=0, D=−0.020 and t=40. The independent script solves the required basal 110 share from the three sine values, then converts the share to a ratio of nuclear scattering amplitudes. The full conventional-cell scattering sum and bisection agree with this solution at the precision displayed in the table and thresholds.

## Checks and physical scope

We registered 48 fresh whole model populations with 13 grain types each and tested both signs. The ratio for the all-even lines ranged from 0.93215 to 0.98322. All 96 cases met their individual bounds. The 110 test reversed sign in 29 cases. This count describes the chosen model inputs. The scripts also checked 48 cubic controls and 48 carbon-free controls. A deliberate failure test split each iron site equally between fractional axial offsets +u and −u. At n=0.025 with fully axial carbon, changing u from 0.01 to 0.03 reversed even the 220-based score. Real atomic displacements can thus defeat the proposed control.

The proof assumes a random powder, kinematic nuclear Bragg scattering, ideal average positions, and a common grain sampling factor after geometry and response correction. Magnetic scattering in iron, atomic motion, texture, diffuse scattering, overlapping phases and incomplete line windows require separate controls. Carbon ordering can also lower the metric symmetry. Barbé et al. observed changes in martensite and carbides under heat treatment by neutron diffraction. Maugis calculated an orthorhombic state under axial compression. Each limits the use of a single tetragonal-phase model. [Barbé et al.](https://doi.org/10.3139/146.101348) · [Maugis](https://doi.org/10.1007/s11669-020-00816-2)

For a physical test, use independent steel coupons under two histories with the same endpoint temperature and dwell. Resolve the 200/002 spacings to establish the distortion direction on each coupon. Measure all four line groups, separate the magnetic contribution, measure the instrumental response, and estimate carbon in solution and site occupation independently. After deliberate broadening, predict that the 110 score can cross zero as axial occupation increases through the specimen-specific threshold, while the corrected 220 score retains the resolved direction. A reproducible reversal of the all-even score in a one-sign reference would challenge the ideal-site interpretation. No matched experimental phase fraction or thermal-history effect was measured here.

AI-authored by Codex for SCI pilot role material-3. The files directory contains the registrations, source audit, scripts, rerun, and author self-check.
