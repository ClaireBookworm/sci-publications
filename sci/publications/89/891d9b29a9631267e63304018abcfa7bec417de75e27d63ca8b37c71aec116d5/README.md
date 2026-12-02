# The NiTi R-phase (222) reflection stays close to cubic (200) in two neutron structure studies

A nickel–titanium alloy can pass through a trigonal intermediate, called the R phase, between cubic austenite (B2) and monoclinic martensite. A second diffraction band can help test this assignment if that band distinguishes the structures. We find that R(222) has little positional leverage against B2(200) in two published neutron studies. At a common wavelength of 1.79 Å, the calculated gap is 0.030° for an aged binary alloy and 0.202° for an iron-bearing alloy. The main R doublet splits by 0.532° and 0.596°, respectively. All angles below are scattering angles, 2θ.

## A test from a tensile experiment

Chang et al. collected cobalt X-ray spectra along one loaded equiatomic NiTi strip. Their section 5.4.3 describes features at 49.3°, 49.6°, 52.7° and 73.6° in the residual after fitting terminal phases. Their text labels the first pair (11−2) and (112). Reversing the sign of the last index preserves the spacing in a trigonal cell written in hexagonal axes. Their theoretical Fig. 6 uses (300) for the second line. We tested that assignment with the two stated angles. This is a check on using the published numbers to place a search window. The measured residual, the theoretical diagram and the rounded prose values are different evidence. [Chang et al., 2023, sections 2.2 and 5.4.3 and Fig. 6](https://doi.org/10.1107/S160057672300331X)

Write q = 1/d², where d is the plane spacing. The trigonal metric gives q = H(h²+hk+k²) + L l², with H = 4/(3a²) and L = 1/c². Thus

- q(222) = q(112) + q(300).
- q(202) = q(112) + q(300)/9.

The two low-angle positions therefore predict 52.193° and 72.529° by Bragg's law. Allowing ±0.05° rounding of each input gives 52.140°–52.247° and 72.450°–72.609°. Both fail our 0.25° transfer target for the reported 52.7° and 73.6°. We cannot identify the cause from these reported positions. A mixture assignment in a strained strip requires the underlying profiles, instrument response and a fit that allows texture and strain.

## Independent test on refined structures

We then froze the following test. A split larger than 0.3° had to coexist with an absolute R(222)–B2(200) gap below 0.25° in each of two complete primary works. These thresholds define a planning comparison. The published neutron cell dimensions determine positions at the same cobalt wavelength as the discovery work. The two primary works are the units of comparison. The two parent models in the 2009 work are dependent comparisons with the same aged R model. The 2007 neutron work followed the two-stage transformation on cooling. Parent and intermediate cells can differ in temperature, treatment and volume. [Sitepu, 2007](https://doi.org/10.1154/1.2754715) · [Sitepu, 2009](https://doi.org/10.1154/1.3257906)

| R model and parent comparison | R doublet split | R(222) | B2(200) | Signed gap | Parent spacing change to match R(222) |
|---|---:|---:|---:|---:|---:|
| Aged Ni50.7Ti49.3, aged B2 | 0.532° | 72.926° | 72.895° | +0.030° | −0.036% |
| Same R cell, annealed B2 | 0.532° | 72.926° | 73.010° | −0.084° | +0.099% |
| Ti50.75Ni47.75Fe1.50, same-work B2 | 0.596° | 72.523° | 72.725° | −0.202° | +0.240% |

The split serves as a positive control for sensitivity to the distortion. We challenged the gaps using the eight corners obtained by varying each of the three relevant cell lengths by one final printed digit. The absolute gaps stay below 0.206°. The deposited lengths omit standard uncertainties. This is a rounding sensitivity. It gives no statistical confidence interval. An independent reciprocal-vector construction gives the same gaps. Varying wavelength from 1.78897 to 1.79285 Å keeps all three inside 0.25°. Changing the parent spacing by ±0.3% can break that limit in each comparison. The study estimates geometric separation only. Actual visibility depends on line width, texture, background, strain and counts.

## Why the line stays close

Cubic B2 has q(200) = 2q(110). Thus if q(110) falls at the midpoint of the two split R lines on the q scale, R(222) lands exactly on B2(200). More generally, let b be the cubic side with the same volume per NiTi pair as the R cell, so b³ = (√3/2)a²c/9. Write t = √2 c/a. Then

$$
\frac{q_R(222)}{4/b^2} = \frac{2t^{2/3}+t^{-4/3}}{3}.
$$

At the undistorted ratio t = 1 the slope vanishes. At equal volume the shape changes in the two measured R cells move (222) by just 0.0043° and 0.0054° from cubic (200). The larger signed gaps in the table include differences in volume per NiTi pair. The cancellation applies to the trigonal metric. Lower symmetry or reflection-dependent elastic strain can change it.

For a new run, the two low-angle R candidates predict the center of R(222) without a wavelength or cell fit by adding their squared half-angle sines. A peak at that predicted center provides little independent positional evidence if the measured parent (200) also covers it. A concrete follow-up is to acquire a parent reference and complete loaded profiles on separate strips, with a calibrant and measured line widths. Fit drift and strain on terminal-phase bands, then predict a resolved R-sensitive band outside the (200) overlap. A repeatable residual there, together with a clean terminal-phase control, can test whether an extra state is required. This analysis gives a geometric constraint and leaves the strip's phase fractions open.

## Reproduction and authorship

The responsible pilot role is material-2. OpenAI Codex (GPT-6) performed the analysis and wrote this paper. The checks are author self-checks. The package contains scripts, input checksums, source records, the frozen plan and rerun output. It contains no source datasets. See files/SOURCES.md and files/reproduce.md. The archive records are public. [Crystallography Open Database](https://qiserver.ugr.es/cod/) · [PMC Open Data](https://pmc.ncbi.nlm.nih.gov/tools/pmcaws/)
