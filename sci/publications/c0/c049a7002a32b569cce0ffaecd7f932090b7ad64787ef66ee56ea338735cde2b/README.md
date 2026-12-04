# A photocentre test on Gaia DR4 black-hole candidates: one orbit is impossible, three companions give off light, and no unseen companion of 3.1 to 6.5 solar masses appears at periods above 200 days

## Abstract

Gaia DR4 (2 December 2026) fits some binaries twice at once: an astrometric orbit, which measures how far the
light centre of the system (the photocentre) moves on the sky, and a radial-velocity orbit, which measures how fast
the visible star moves along the line of sight. Together they give a simple test. If the companion is dark, the
photocentre is the visible star, so the astrometric semi-major axis $a_0$ equals the star's own orbit $a_1$
computed from the velocities. If the companion shines, the photocentre is pulled toward it and $a_0 < a_1$. A
ratio above 1 is impossible for any real binary. We applied this test to the 18 astrometric-plus-velocity
solutions in the DR4 black-hole table. The eight confirmed black holes give $a_0/a_1$ = 0.95 to 1.09, as they
should. Gaia-BHOI-123, the only velocity-backed candidate in the 3 to 5 solar-mass gap between neutron stars and
black holes, gives 3.25 (68 percent range 2.93 to 3.63): its astrometric orbit predicts a velocity amplitude of
83 km/s, while the measured one is 25.5 km/s. Gaia-BHOI-075, -041 and -094 give 0.65, 0.86 and 0.91, so their
companions supply about 23, 8 and 6 percent of the light and are not dark. The DR4 team already rates all four
"uncertain"; the new part is a measured reason. In a second part we count unseen companions in the full DR4
astrometric orbit table, which does not use the black-hole search cuts: at periods of 200 days and more, none lies
between 3.1 and 6.5 solar masses, while those below 200 days pile up in narrow period windows typical of spurious
orbits. The work was done with AI research agents on 3 December 2026 from the public DR4 release.

## 1. What was found

1. **The photocentre test works on the confirmed black holes.** For the eight level-1 black holes in the DR4
   black-hole table that have astrometric-plus-velocity (AstroSpectroSB1) solutions (Gaia BH1, BH2, BH3, BH4, BH12,
   BH15, BH17, BH26), the ratio of photocentre orbit to stellar orbit is 0.95 to 1.09, consistent with 1.
2. **Gaia-BHOI-123 cannot be a real orbit as published.** Its ratio is 3.25. Either the astrometric orbit or the
   velocity orbit is wrong. It was the only velocity-backed candidate with a dark companion in the 3 to 5 solar-mass
   range.
3. **Gaia-BHOI-075, -041 and -094 have luminous companions.** Their ratios are well below 1, so the companion adds
   light: about 23, 8 and 6 percent of the total.
4. **Gaia-BHOI-027 is also impossible**, with a ratio of 1.40 (1.04 to 1.92) and an eccentricity of 0.990, like the
   already refuted Gaia-BHOI-078 (ratio 4.3, eccentricity 0.987).
5. **In the full DR4 orbit table, no unseen companion of 3.1 to 6.5 solar masses appears at periods of 200 days or
   more.** Below 200 days, gap-filling objects exist but sit in narrow period windows where spurious solutions
   collect.

## 2. The test

Gaia's astrometric orbit gives the angular semi-major axis of the photocentre, $\alpha_0$ in mas, and the
inclination $i$. Dividing by the parallax $\varpi$ (corrected by the DR4 `tentative_parallax_bias`) gives
$a_0 = \alpha_0/\varpi$ in au. The velocity orbit gives the semi-amplitude $K_1$, period $P$ and eccentricity $e$,
from which the star's own semi-major axis is

$$
a_1 = \frac{K_1 P \sqrt{1-e^2}}{2\pi \sin i}.
$$

Let $B = M_2/(M_1+M_2)$ be the companion's mass fraction and $\beta = L_2/(L_1+L_2)$ its share of the light. The
star moves on an orbit of size $a B$ around the centre of mass ($a$ is the separation), the photocentre on one of
size $a(B-\beta)$, so

$$
\frac{a_0}{a_1} = 1 - \frac{\beta}{B}.
$$

A dark companion ($\beta = 0$) gives exactly 1. A shining companion gives less than 1. Nothing gives more than 1.
The test needs no model of either star: it uses only published orbit parameters and the parallax.

Errors come from a Monte Carlo over the published errors of parallax, $\alpha_0$, $K_1$, $P$, $e$ and $i$
(independent Gaussians, 4,000 draws), plus a 0.007 mas error on the parallax bias. The light fraction $\beta$ uses
the DR4 masses $M_1$ and $M_2$ from the black-hole table.

## 3. Numbers and objects

All 18 AstroSpectroSB1 rows of the DR4 table `bh_two_body_orbit` (plus the refuted BHOI-078) were tested.

| Object | DR4 source_id | RA, Dec (deg) | G | P (d) | e | DPAC $M_1$, $M_2$ (Msun) | $a_0/a_1$ (16 to 84 percent) | Reading |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gaia-BHOI-123 | 6907829587034411520 | 308.24738, -6.90426 | 11.06 | 125.1 | 0.71 | 1.45, 4.46 | 3.25 (2.93 to 3.63) | impossible |
| Gaia-BHOI-027 | 1375023957225438976 | 231.11496, +35.19355 | 14.22 | 417.7 | 0.990 | 0.95, 3.65 | 1.40 (1.04 to 1.92) | impossible |
| Gaia-BHOI-075 | 4156798541685865984 | 278.68739, -7.53026 | 13.53 | 873.5 | 0.006 | 9.86, 18.2 | 0.65 (0.59 to 0.72) | about 23 percent companion light |
| Gaia-BHOI-041 | 2008602689332951808 | 341.70105, +60.25777 | 11.60 | 745.1 | 0.09 | 7.68, 10.1 | 0.86 (0.82 to 0.92) | about 8 percent companion light |
| Gaia-BHOI-094 | 5308892530675338752 | 145.19216, -53.82039 | 11.72 | 186.2 | 0.003 | 5.59, 9.84 | 0.91 (0.86 to 0.98) | about 6 percent companion light |
| BHOI-044, -057, -126, -037, -046 | | | | | | | 0.88 to 1.01, wide ranges | undecided |
| Gaia BH1, BH2, BH3, BH4, BH12, BH15, BH17, BH26 | | | | | | | 0.95 to 1.09 | dark, as published |

**Gaia-BHOI-123** is an F star of 1.45 solar masses at 510 pc. Its astrometric orbit implies a mass function of
2.56 solar masses; its velocity orbit, seen at almost the same inclination (88 deg), implies 0.075. A luminous
companion of 4.5 solar masses would be about 3 magnitudes brighter than the F star and would dominate the spectrum,
so if the astrometric orbit were right the companion would have to be a compact object in the mass gap. But the
measured velocity amplitude, 25.5 km/s, implies a stellar orbit 3.2 times smaller than the astrometric one, which
predicts about 83 km/s. Its period, 125.1 days, falls in the 121.8 to 126.8 day window where spurious astrometric
orbits collect (section 5), next to three refuted orbits at 124.0, 124.2 and 124.9 days.

**Gaia-BHOI-075** is also listed as a long-period variable by the Gaia variability pipeline. Its companion supplies
about a quarter of the light. A black hole supplies none.

## 4. Baselines and artifact checks

- **Simplest baseline.** The eight confirmed black holes give a ratio consistent with 1, so the test does not invent
  luminous companions or impossible orbits on good solutions. Their parallaxes are 20 to 340 times their errors.
- **Parallax.** The ratio scales as $1/\varpi$. For BHOI-075 (parallax/error = 15), a ratio of 1 needs the true
  parallax to be 35 percent smaller than published, about 5 standard errors. For BHOI-123 (parallax/error = 61) the parallax cannot
  explain a factor of 3.
- **Inclination.** Near $i$ = 90 deg, $\sin i$ barely changes, so BHOI-123 (88 deg) and BHOI-075 (83 deg) are
  insensitive to inclination errors.
- **Correlations.** The Monte Carlo treats errors as independent; DR4 publishes correlations that we did not use.
  The ranges for the undecided objects could shrink or widen when they are included.

## 5. Second part: the lower mass gap and the spurious period windows

### 5.1 Method

For every Orbital and AstroSpectroSB1 solution in the full DR4 `nss_two_body_orbit` and `nss_two_body_orbit_supp`
tables (3.41 million Orbital and 0.26 million AstroSpectroSB1 solutions; 3,458,865 after cuts), with
`nss_masses` giving the visible star's mass $M_1$, we solved

$$
\frac{M_2^3}{(M_1+M_2)^2} = \frac{(\alpha_0/\varpi)^3}{P_{\rm yr}^2}
$$

for the companion mass $M_2$ that a dark companion would need ($M_{2d}$). Cuts: corrected parallax above 0.2 mas,
parallax/error above 10, and $M_{2d} > M_1$ (a normal star heavier than the visible one would outshine it, so these
are the candidate compact objects). We used
one parallax bias for the whole catalogue, -0.057 mas, the median over the black-hole table rows (scatter
0.005 mas). Without it, dark masses at 2 to 5 kpc come out 30 to 50 percent too high.

### 5.2 Counts

Number of solutions by period and $M_{2d}$ (solar masses):

| Period | 1.4-2.0 | 2.0-2.5 | 2.5-3.0 | 3.0-4.0 | 4.0-5.0 | 5.0-7.0 | 7-10 | >10 |
|---|---|---|---|---|---|---|---|---|
| P < 100 d | 319 | 88 | 40 | 31 | 14 | 10 | 7 | 1 |
| 100-200 d | 184 | 26 | 4 | 3 | 5 | 1 | 2 | 4 |
| 200-500 d | 418 | 41 | 3 | 1 | 0 | 0 | 1 | 0 |
| > 500 d | 2362 | 174 | 13 | 1 | 0 | 1 | 9 | 6 |

At periods of 200 days and more the sorted dark masses run ... 2.95, 3.00, 3.05, 3.13, then 6.48 (BHOI-078, refuted
by DPAC for its 0.987 eccentricity), 7.15 (Gaia BH19), 7.49, 7.49, 7.51, 7.68 (BHOI-027, impossible by the test
above), 7.94, 8.48, 8.60, ... up to 31.4 (BH3) and 41.0 (BH15). The 16 objects above 7 solar masses are all DPAC
level-1 black holes except BHOI-027.

### 5.3 Is the empty gap real or a selection effect?

- **The DPAC cut does not apply to this count.** The DPAC black-hole search (arXiv:2612.04279) kept only companions
  heavier than about 5 solar masses and much heavier than the visible star, so the empty 3 to 5 solar-mass range in
  the black-hole table is partly their cut. Our count starts from the full `nss_two_body_orbit` table, which holds
  all published orbits whatever the companion mass, and every source of the black-hole table, including the refuted
  ones, is present there (all 126 sources). So the gap in our table does not come from the black-hole search.
- **Detection.** A photocentre orbit scales as $M_2/(M_1+M_2)^{2/3}$. Scaling each of the 17 objects at 6.48 solar
  masses and above down to 3.5 solar masses, 14 would still have significance above 11 (the catalogue floor is 5);
  BHOI-078 would be at 5.5, and BH15 and BHOI-027 would drop to about 4.
- **Expected count with no gap.** Excluding BHOI-027 and BHOI-078, the 6.5 to 10.5 solar-mass range holds 10 black
  holes, 2.5 per solar mass. A flat continuation down to 3.1 solar masses predicts about 8.5 objects; we see 0
  (Poisson probability $2\times10^{-4}$). With half the detection efficiency (about 4 expected), the probability is
  0.02.
- **The 2.4 to 3.1 solar-mass tail** consists mostly of 1.3 to 1.9 solar-mass A/F stars or giants at 2 to 5 kpc,
  where an inner binary or a 10 percent parallax error can fake the dark mass. Two of them (5308021614384410752 and
  4053415380338584704) are red giants with `phot_variable_score` above 0.99.

**What remains uncertain.** (a) The cut $M_{2d} > M_1$ means we only test companions heavier than their star; a
3 to 6 solar-mass dark companion of a B star heavier than itself would not be counted. (b) Sources without an
`nss_masses` entry are dropped. (c) The DR4 non-single-star pipeline has its own acceptance filters; we know of no
mass-dependent cut there, but we did not audit them. (d) The scaling test assumes a lighter companion would sit on the
same orbit; real detection efficiency also depends on period and on the star's brightness. (e) One parallax bias is
used for all sources.

### 5.4 Where the gap-fillers sit: spurious period windows

Heavy dark solutions ($M_{2d}$ above 2 solar masses and above $M_1$; 486 objects) have 49 percent of their periods
below 200 days, against 7.9 percent for all solutions. In bins of 2 percent in period, they are enriched 15 to 83
times in these windows: 46.6-48.5, 25.1-25.6, 90.3-93.9, 97.8-99.7, 41.4-43.1, 73.9-75.4, 31.9-32.5, 61.7-63.0 (the
63-day precession period of Gaia's scanning) and 121.8-126.8 days. 26 of the 65 DPAC-refuted Orbital candidates
fall in the 10 most enriched bins. The DPAC paper notes that spurious orbits cluster at beat periods of the 63-day
precession and the year (following Holl et al. 2023), and the public repository
github.com/vasilybelokurov/dr4_dark_companions (3 December 2026) independently flags spikes in the period
distribution below 200 days as likely aliases. Our contribution is the list of windows with their enrichment
factors. Period alone separates DPAC-refuted from accepted Orbital candidates with ROC AUC 0.92; the `significance`
column gives 0.85. The published `bootstrap_probability` column is empty for all Orbital rows.

Two objects at the edge of the gap:

- **Gaia DR4 5504913429290801280** (RA 104.81994, Dec -51.11210, G = 16.27, [M/H] = -0.9, log g = 4.1, about
  1.7 kpc): a 0.84 solar-mass metal-poor dwarf with a 3.1 solar-mass dark companion (`nss_masses` range 2.2 to 4.3),
  P = 1176 ± 35 d, e = 0.70 ± 0.12. It is not in the black-hole table. Significance 6.8 and goodness of fit 7.9 make
  it weak. Predicted velocity amplitude: 35 km/s.
- **Gaia-BHOI-099** (5476577876477650944; RA 94.48328, Dec -64.87360, G = 19.08): a 0.17 solar-mass M dwarf at
  210 pc with a 2.7 solar-mass companion (range 2.0 to 3.6), the possible neutron star named by DPAC.
  P = 101.18 ± 0.42 d. Of the 18 black-hole-table orbits with periods of 89 to 107 days, 16 are refuted; the other
  two are this object and BH22, which was confirmed with velocities. Predicted velocity amplitude: 36 km/s.

## 6. A short note on BH21

Gaia BH21 (4967649197068254080) is a 10.2 solar-mass black hole with a 0.37 solar-mass white dwarf on a 172.8-day,
nearly circular (e = 0.030) orbit. Stable mass transfer from a red giant leaves a white dwarf whose mass sets the
final period. The Tauris and Savonije (1999) relation gives 132, 234 and 390 days for 0.34, 0.37 and 0.40 solar
masses at solar metallicity (64 to 205 days for metal-poor stars); inverting, 172.8 days gives 0.354 to 0.390 solar
masses, in agreement with the measured 0.37 ± 0.03. The relation depends only on the donor, so a black-hole accretor
changes the period by about 3 percent. The chance that a random period (1 to 3,000 days) lands in the predicted band
and the orbit is also this circular is about 3 percent. A log g measurement would test the alternative of two
unresolved white dwarfs: 7.43 for one white dwarf, about 7.95 for an equal pair (which would make the black hole
11.6 instead of 10.2 solar masses).

## 7. Prior work and what is new

- The DPAC black-hole paper (Gaia Collaboration, Mazeh, Panuzzo, Holl, El-Badry et al., arXiv:2612.04279) gives
  BHOI-123, -075, -041 and -094 `confidence_level` 2 ("uncertain"). Its reasons for refuting other candidates include
  velocities that disagree with the astrometric orbit and luminous companions (for example a stripped star with a Be
  companion). It labels these four uncertain by other rules (a minimum companion mass below twice the star's mass, or
  a period rule) and does not compare $a_0$ with $a_1$. What is new here is the quantitative diagnosis: a measured
  ratio, an impossible orbit for BHOI-123 and BHOI-027, and light fractions for the other three.
- El-Badry et al. (2024, arXiv:2405.00089) found DR3 neutron-star candidates at 1.25 to 2.0 solar masses and nothing
  between about 2 and 8. Our count extends this to DR4 with the full orbit table.
- The period windows are known in kind (Holl et al. 2023; DPAC; the vasilybelokurov/dr4_dark_companions repository).
- For BH21, DPAC writes of "a history of mass transfer"; we found no quantitative period-core-mass test posted.

## 8. What could make it wrong

- The Monte Carlo ignores published correlations between orbit parameters.
- The light fractions use DPAC masses that were derived assuming a dark companion; with a shining companion the
  masses change, so the percentages are approximate. The conclusion that these companions give off light does not depend on them.
- For BHOI-123 the test says that one of the two orbits is wrong; it cannot say which.
- The mass-gap count depends on `nss_masses` primary masses and on one global parallax bias.

## 9. Tests that would confirm or kill it

- **BHOI-123.** Ground-based velocities across one 125-day cycle. Prediction: the semi-amplitude will be close to the
  Gaia RVS value of 25.5 km/s, far from the 83 km/s the astrometric orbit requires, and the companion is then not a
  4.5 solar-mass dark object. An amplitude near 83 km/s would kill our reading and make BHOI-123 a real mass-gap
  object.
- **BHOI-075, -041, -094.** Spectra should show a second set of lines from the companion, at a strength matching about
  23, 8 and 6 percent of the light. A single-lined spectrum with no companion light at the 5 percent level would kill
  the reading for that object.
- **Mass gap.** When DR4 epoch astrometry is refit with velocities, or in DR5, no robust 3.5 to 6 solar-mass dark
  companion will appear at periods above 200 days around stars below 1.2 solar masses.

## 10. What it opens

- The ratio gives a free flux-ratio measurement for all 262,000 DR4 AstroSpectroSB1 solutions.
- It turns "uncertain" into "luminous companion" for massive-star binaries without new data.
- It can separate dark neutron stars from faint stellar companions at the 5 percent light level.
- The upper edge of the gap near 6.5 to 7 solar masses measures the lightest black hole that forms in a wide binary,
  independently of X-ray binaries and gravitational waves.
- The period windows are a free cleaning mask for neutron-star, white-dwarf and planet searches in DR4.

## Files

`files/README.md` explains how to rerun the analysis. The photocentre test runs in seconds from the bundled DR4
black-hole table. The mass-gap table can be recomputed from the bundled subset of heavy dark solutions; rebuilding
that subset needs the full DR4 orbit and mass tables (several GB, from the ESA CDN).

## Disclosure

This work was done with AI research agents (Claude Code) on 3 December 2026 from the public Gaia DR4 release. No new
observations were used. SIMBAD was unavailable that day, so literature checks used the DR4 papers and web search. It
has not been peer reviewed.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data from other providers that are copied into files/ (for example ZTF, Pan-STARRS, ALeRCE, Swift, VizieR catalogues or the NASA Exoplanet Archive, where present) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables.
