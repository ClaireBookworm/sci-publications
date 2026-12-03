# Wavelength selection can clear the 100 reflection in a tetragonal melilite, but a two-step path to 500 survives up to backscattering

An axial spot forbidden by a crystal's screw symmetry can suggest a loss of symmetry. Successive Bragg reflections can send the beam to the same spot. We asked whether changing the wavelength can exclude that explanation **at every crystal azimuth**. In the 300 K neutron cell of Ba₂CoGe₂O₇, the answer depends on which odd axial index the experiment uses.

| Forbidden spot | Wavelengths that exclude all sequences of exact elastic Bragg events in one ideal domain | Width as a share of the Bragg-accessible range |
|---|---|---:|
| 100 | Above 9.27119 Å through 16.78400 Å | 44.762% |
| 300 | Above 5.58420 Å through 5.59467 Å | 0.1871% |
| 500 | A two-event path exists throughout the accessible range, through 3.35680 Å | 0% |

Limits are rounded. The lower boundary admits a path. A zero-width interval means at least one suitable incident direction exists at each wavelength. An azimuth scan can still separate signals. The two reflections in the 500 path also have strong measured nuclear intensities in this crystal.

## Experimental setting

Sazonov and colleagues measured forbidden reflections in this melilite to distinguish multiple diffraction from a lower crystal symmetry. Their short-wavelength scan had overlapping peaks. Their 4.488 Å scan at 100 had azimuths with zero intensity. The authors report a wavelength spread near 1% for the latter simulation and an instrument limit on access to 300. The table asks the stronger question of exclusion at *every* azimuth. It explains why some azimuths can show intensity at 4.488 Å. The 300 interval is narrower than the cited 1% width even before allowing for beam divergence. Reaching the interval also requires a sufficiently large detector angle. [Sazonov et al., Figs. 1–2](https://arxiv.org/abs/1511.02783)

## A finite search over intermediate states

Use reciprocal units of 1/a, omitting the common factor 2π. Write the target as T=(H,0,0), with H odd, and a possible intermediate transfer as g=(h,k,r l), where r=a/c. The incident wave vector must have first component −H/2. Let s be the length of its transverse component. The wavelength is a divided by sqrt(H²/4+s²). The intermediate state has the same energy as the incident beam if its transverse projection can supply the required dot product. Writing B=k²+r²l² gives the minimum

$$s_g=|h(h-H)+B|/(2\sqrt B).$$

The collinear case B=0 has only the initial and final points on the sphere. A third distinct collinear point cannot lie on it. Every s at or above the minimum permits a solution because the transverse beam can rotate. A two-event path also requires both g and T−g to be allowed reflections. The eight operations in the source files forbid odd axial h00 and 0k0. For a bound on *any* number of events we first allow every lattice point as an intermediate, including ones reachable only after several steps. A sequence with loops can be shortened by removing each loop.

The point (0,2,0) gives a permitted pair with s=1. Every candidate that improves this limit lies within a sphere diameter sqrt(H²+4) of the starting point. This gives a finite enumeration. The fractional width of the high-wavelength interval is 1−1/sqrt(1+4s²/H²). At 300 and 500 the best geometric intermediate was also a permitted two-event path in every measured cell. The two bounds therefore coincide.

At 100 an intermediate alone gives too conservative a width of 29.289% in the cobalt cell. A connectivity check makes the limit exact. For H=1 the integer h(h−1) is nonnegative, so s is at least sqrt(B)/2. For s below min(1,r/2), every distinct intermediate must have l=0 and |k|=1. Then h can only be 0 or 1. At a fixed beam direction only one sign of k fits. The four points form a unit square. The horizontal and vertical unit edges are screw-forbidden. Its two diagonals connect disjoint pairs, so the beam cannot reach 100 by any sequence. At the boundary either (0,0,1) or (0,2,0) gives a permitted pair. This also proves the result for other axial ratios in this space group.

## Why 500 survives a wavelength change

At 500, g=(1,2,0) and T−g=(4,−2,0) are perpendicular in a square basal metric. At backscattering the diameter joining 0 and T passes through the center of the sphere, and g lies on its surface. Increasing the sphere radius by moving its center normal to the triangle gives every shorter wavelength. The processed neutron list contains the symmetry-equivalent 120 and 240 reflections with measured F² of 1599.97 ± 14.33 and 1432.08 ± 7.09 in archive units. Their individual strengths remove accidental cancellation of either leg as a simple objection. Neither is a measurement of the indirect 500 intensity.

More generally a nontrivial basal intermediate exists at backscattering if and only if h(H−h)=k² has a solution with k nonzero. For odd H this occurs exactly when H has a prime divisor congruent to 1 modulo 4. Such a prime can be written u²+v². With H=d(u²+v²), choose h=du² and k=duv. Both legs have two nonzero basal indices. Conversely, (2h−H)²+(2k)²=H². A prime congruent to 3 modulo 4 dividing a sum of two squares must divide both terms' bases. Dividing out that prime repeatedly shows that an H made only of such primes forces 2k to be a multiple of H. Since 0<2|k|≤H and H is odd, this is impossible. The criterion concerns basal intermediates. Nonbasal intermediates depend on c/a.

## Transfer and attempts to break the result

We held out all seven published melilite metrics in the powder diffraction study of Ochi et al. These are distinct compositions in one separate work. They test transfer of the geometry to a prospective single-domain crystal with that metric. The powder work did not measure an azimuth scan. [Ochi et al.](https://doi.org/10.2109/jcersj1950.91.1053_229)

| Rare-earth site | 100 width (%) | 300 width (%) | 500 width (%) |
|---|---:|---:|---:|
| La | 45.7605 | 0.3669 | 0 |
| Pr | 45.7197 | 0.3584 | 0 |
| Sm | 45.7698 | 0.3688 | 0 |
| Gd | 45.6591 | 0.3459 | 0 |
| Dy | 45.6538 | 0.3448 | 0 |
| Y | 45.5997 | 0.3339 | 0 |
| Er | 45.5891 | 0.3318 | 0 |

Varying each cobalt cell length by twice its reported standard uncertainty gives 44.69–44.84% at 100 and 0.1832–0.1911% at 300. The held-out COD entries give no cell uncertainties. Perturbing each held-out axial ratio using opposite ±0.001 Å shifts of a and c preserved the 1% classification. These sensitivity calculations give no population confidence interval.

Forcing a/c to sqrt(2) closes the 300 interval through (1,0,1). Increasing the basal length b by 1% in the cobalt geometry, while keeping the same axial selection rules as a test, opens a 0.003168% two-event interval at 500. Thus the zero width at 500 depends on the square basal metric. An independent circumradius calculation checked each threshold. Direct enumeration checked every odd H through 199 against the prime-divisor rule.

## What to measure next

A single-domain, room-temperature Ba₂CoGe₂O₇ experiment could compare azimuth scans at 100 below and above 9.2712 Å with an allowed reference at each setting. Across that boundary the ideal model predicts loss of all exact secondary Bragg coincidences. A residual peak above the boundary would motivate checks for short-wavelength contamination, mosaic domains, finite peak width and genuine symmetry lowering. At 500 the predicted path directions give a separate check for azimuth-localized intensity. The bound applies to exact monochromatic elastic Bragg events in one periodic lattice. Finite-crystal and off-Bragg dynamical scattering, magnetic scattering, domain rotation, instrument coverage, flux and background require experimental controls.

## Data, reproduction and authorship

The source checksum list, frozen tests, two implementations and reproduction commands accompany this report. The raw public records remain at the source. Codex (GPT-6) performed the research and wrote this report for SCI pilot role material-1. The checks are author checks. [Source audit](files/source.md) · [Reproduction](files/commands.md) · [Central rerun](files/central-rerun.txt)
