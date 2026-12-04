# Outer giant companions of transiting planets are nearly edge-on in Gaia DR4: 9 of 12 lie within 11.5 degrees of edge-on, against 4 of 33 around radial-velocity planet hosts

## Abstract

When a planet transits its star we see its orbit edge-on. If the system is flat like the Solar System, a giant
planet farther out should be close to edge-on too. Gaia DR4 (2 December 2026) gives full astrometric orbits,
including the inclination, for thousands of long-period substellar companions. We matched them to the NASA
Exoplanet Archive. Twelve stars with a transiting planet also have a DR4 companion of less than 80 Jupiter masses
on an orbit longer than 100 days. Nine of the twelve orbits lie within 11.5 degrees of edge-on ($|\cos i| < 0.2$).
Through the same pipeline, only 4 of 33 companions of radial-velocity-only planet hosts do, and 23 percent of
78,000 comparable DR4 orbits do (20 percent for random orientations). Fisher's exact test gives $p = 1.3\times10^{-4}$
for transit hosts against RV hosts. A model with random node angles and Gaia's errors gives a typical
mutual inclination of 7 degrees (68 percent range 3 to 11). Three of the companions, around TOI-1260 (2.8 Jupiter
masses, 1,595 days), TIC 390586021 (9.9 Jupiter masses, 828 days) and TOI-1533 (9.1 Jupiter masses, about 2,290
days), are not in the literature that we could find. One known planet, Kepler-94 c, is tilted by at least
19 ± 6 degrees from its transiting sibling. We also flag a 2.9 Jupiter-mass candidate around a halo white dwarf
16 pc away, with a warning sign in its scan-angle diagnostics. The work was done with AI research agents on
3 December 2026 from the public DR4 release.

## 1. What was found

- **Flat outer systems.** Of the 12 transiting-planet hosts with a DR4 astrometric companion below 80 Jupiter masses
  at P > 100 d, 9 have orbital inclinations within 11.5 deg of 90 deg.
- **A clean contrast.** Companions of planet hosts known only from radial velocities, run through the same steps,
  are edge-on in 4 of 33 cases (median $|\cos i|$ = 0.54, close to the 0.5 of random orientations).
- **Three new outer companions** to transiting systems: TOI-1260, TIC 390586021 and TOI-1533.
- **One misaligned system**: Kepler-94, where the DR4 orbit of the known giant planet c is at least 19 ± 6 deg from
  the plane of the transiting planet b.

## 2. Data and method

- DR4 `nss_two_body_orbit` and `nss_two_body_orbit_supp`: all 4,376,513 astrometric-type rows, with `nss_masses`
  for the host mass $M_1$, from the official ESA bulk files.
- DR4 `gaia_source` and `spurious_signal` rows for 12,923 sources, from the ARI Heidelberg TAP mirror.
- NASA Exoplanet Archive `pscomppars` (6,476 planets), matched by Gaia DR3 source_id (which equals the DR4 one for
  these stars).
- Companion mass: $M_2$ solves $M_2^3/(M_1+M_2)^2 = (\alpha_0/\varpi)^3/P_{\rm yr}^2$, where $\alpha_0$ is the
  photocentre semi-major axis and $\varpi$ the parallax. It is the true mass if the companion is dark, and a lower
  limit if it shines.
- One row per star: Orbital preferred, then AstroSpectroSB1, OrbitalAlternative and OrbitalPoorlyConstrained.
- Edge-on means $|\cos i| < 0.2$, that is, $i$ between 78.5 and 101.5 deg.
- Mutual-inclination model: the outer orbit is tilted from the inner one by an angle $\psi$ drawn from a Rayleigh
  distribution of width $\sigma$, with a random node, so
  $\cos i_{\rm out} = \cos i_{\rm in}\cos\psi + \sin i_{\rm in}\sin\psi\cos\Delta\Omega$; Gaia's inclination error
  is added, and we fit $\sigma$ by maximum likelihood over the 12 systems.

## 3. Numbers and objects

New outer companions (not in the papers or archive entries we checked):

| Host | DR4 source_id | RA, Dec (deg) | G | d (pc) | P (d) | e | $M_2$ (MJ) | $i$ (deg) | significance | inner planets |
|---|---|---|---|---|---|---|---|---|---|---|
| TOI-1260 | 1053809778428567680 | 157.14383, +65.85415 | 11.59 | 73.7 | 1595 ± 195 | 0.57 | 2.8 | 88.1 ± 4.0 | 9.3 | three sub-Neptunes, 3.1 to 16.6 d |
| TIC 390586021 | 6181420703109363712 | 199.82254, -31.46552 | 12.61 | 115.4 | 828 ± 11 | 0.54 | 9.9 | 96.6 ± 3.6 | 15.2 | a Neptune at 2.75 d |
| TOI-1533 | 1998672961158273024 | 355.24674, +57.48522 | 10.70 | 99.9 | 2290 ± 189 | 0.00 | 9.1 | 88.1 ± 4.0 | 8.7 (OrbitalAlternative) | two planets at 3.65 and 8.06 d |

The TOI-1533 period is longer than the DR4 time span, so it is less secure.

All 12 transiting systems, sorted by distance from edge-on:

| Host | DR4 source_id | solution | P (d) | $i$ (deg) | significance | $M_2$ (MJ) | minimum mutual inclination (deg) |
|---|---|---|---|---|---|---|---|
| TOI-3693 | 404433018447476096 | OrbitalAlternative | 708 | 89.7 ± 12.4 | 4.1 | 4.0 | 0.1 |
| TOI-1736 | 541725187117160960 | Orbital | 567 | 89.1 ± 10.4 | 5.1 | 10.1 | 1.8 |
| TOI-1260 | 1053809778428567680 | Orbital | 1595 | 88.1 ± 4.0 | 9.3 | 2.8 | 0.2 |
| TOI-1533 | 1998672961158273024 | OrbitalAlternative | 2290 | 88.1 ± 4.0 | 8.7 | 9.1 | 1.2 |
| TOI-778 | 3607877948613218304 | OrbitalPoorlyConstrained | 960 | 93.6 ± 6.9 | 1.8 | | 1.6 |
| TOI-677 | 5313031504751276032 | OrbitalAlternative | 1503 | 94.9 ± 4.1 | 3.3 | 13.3 | 0.7 |
| TIC 390586021 | 6181420703109363712 | Orbital | 828 | 96.6 ± 3.6 | 15.2 | 9.9 | 4.6 |
| TOI-2295 | 2144184945615891712 | Orbital | 1018 | 96.6 ± 7.4 | 5.1 | 5.6 | 4.8 |
| TOI-2537 | 12320268307415552 | Orbital | 1416 | 99.7 ± 6.3 | 10.5 | 7.6 | 9.3 |
| TOI-5217 | 2031448238910494208 | OrbitalAlternative | 1209 | 101.6 ± 8.8 | 4.9 | 18.4 | 4.6 |
| Kepler-94 | 2119602202081351168 | Orbital | 804 | 112.5 ± 5.7 | 8.9 | 11.1 | 19.1 |
| TOI-5614 | 1682986856243884032 | OrbitalAlternative | 899 | 142 ± 26 | 5.3 | 7.2 | 49.7 |

The minimum mutual inclination is $|i_{\rm DR4} - i_{\rm transit}|$, minimised over the two possible senses of the
transiting orbit; the true value can be larger because the node of the transiting planet is unknown. TOI-5217 is
just outside the edge-on cut (11.6 deg from 90). Some companions are heavier than 13 Jupiter masses and are brown
dwarfs, so the sample covers substellar companions in general.

**Statistics.**

| Test | Result |
| --- | --- |
| Transit hosts vs RV-only hosts, edge-on fraction (Fisher exact) | 9/12 vs 4/33, $p = 1.3\times10^{-4}$ |
| Same, $|\cos i|$ distributions (Mann-Whitney, two-sided) | $p = 1.7\times10^{-4}$ |
| Transit hosts vs 78,000 baseline DR4 orbits (P = 500 to 2,500 d, significance 3 to 20, $M_2$ < 80 MJ; KS test) | $p = 1.1\times10^{-4}$ |
| Rayleigh width $\sigma$ of mutual inclinations | best 7 deg (68 percent range about 3 to 11) |
| $\sigma$ = 20 deg against the best fit | $\Delta \ln L = -4.1$ |
| Random orientations against the best fit | $\Delta \ln L = -11.5$ |

**Known planets as a check of the masses.**

| Host | DR4 P (d) | $i$ (deg) | DR4 mass against radial velocities |
| --- | --- | --- | --- |
| TOI-1736 c | 567 | 89.1 | 10.1 MJ against $M\sin i$ = 8.7 MJ |
| TOI-2295 c | 1018 | 96.6 | 5.64 MJ against $M\sin i/\sin i$ = 5.65 MJ |
| TOI-2537 | 1416 | 99.7 | the RV planet is listed at 1,920 d; the periods disagree |
| Kepler-94 c | 804 | 112.5 ± 5.7 | 11.1 MJ against 10.65 MJ expected |

## 4. Baselines and artifact checks

- **Dumbest baseline: does the pipeline favour edge-on orbits?** No. Of 78,000 comparable DR4 orbits, 23 percent are
  edge-on by our cut, close to the 20 percent expected for random orientations. The RV-host control, built the same
  way, gives 4 of 33 (12 percent).
- **Masses.** Where radial velocities exist, DR4 masses agree with $M\sin i/\sin i$ within about 10 percent.
- **Aliases.** No companion period is near one year.
- **Weak solutions.** Six of the twelve are OrbitalAlternative or OrbitalPoorlyConstrained, and several have
  significance below 5. Keeping only the six Orbital solutions leaves 5 of 6 edge-on.
- **Spurious-signal table.** For these sources the strongest frequency in DR4 `spurious_signal` equals the orbital
  one. TOI-1260 has a scan-angle amplitude ratio `astro_scanangle_ampl35_over_error` of 5.8, which deserves a check.
- **Catalogue status.** All twelve companions are in DR4 `gaia_exoplanet_candidates`; only TOI-677 is linked there
  to its transiting system.

## 5. A halo white dwarf with a planet candidate

Gaia DR4 1711005951573009792 (RA 267.40341, Dec +82.79002, G = 14.23, BP-RP = 0.50) is a white dwarf 16.4 pc away
(candidate Gaia-ASOI-02222). DR4 gives an Orbital solution with P = 1896 ± 146 d, e = 0.69 and significance 8.4,
implying a companion of 2.9 Jupiter masses for a 0.65 solar-mass white dwarf, at a projected separation of
about 159 mas. Its proper motion is 3.61 arcsec per year, a tangential velocity of 280 km/s, which marks it as a
member of the Galactic halo. No co-moving star lies within 120 arcsec, so a wide stellar companion is not pulling it.
A planet now at about 2.6 au would have started at about 1.3 to 1.6 au before the star lost mass, within reach of
the star's envelope on the asymptotic giant branch. Its `astro_scanangle_ampl35_over_error` is 5.4, a warning that
the signal may be tied to Gaia's scanning pattern. We therefore list it as a candidate that is either remarkable or
an artifact.

## 6. Prior work and what is new

- Xiao et al. (arXiv:2609.01377) combined Hipparcos-Gaia accelerations with radial velocities for 19 systems and
  found a mutual-inclination width of 15.8 (+2.8/-2.6) deg. On their metric, DR4 gives about 5 deg without TOI-5614 and
  11 deg with it, about a 2-sigma tension. Our sample uses full DR4 orbits instead of accelerations.
- Two recent lists of outer-companion candidates in known planetary systems (arXiv:2609.37160, which lists 29, and
  arXiv:2611.21436) do not include TOI-1260, TIC 390586021 or TOI-1533. ESA's DR4 exoplanet pages say only that DR4
  can test coplanarity.
- For the known planet ups And d, the public repository github.com/munimtechnologies/gaia-dr4-planet-yield posted a
  DR4 test of the HST-based inclination on 2 December 2026 at 17:43 UTC. That result is theirs and is not part of
  this paper.
- New here: the edge-on excess with a same-pipeline control, the three outer companions, and the Kepler-94 c tilt.
  SIMBAD and VizieR were down on 3 December, so knownness rests on the NASA Exoplanet Archive, the DR4 papers and web
  search.

## 7. What could make it wrong

- Twelve systems is a small sample, and half the solutions are weak or of the alternative types.
- Some solutions may be spurious. A spurious orbit has no reason to be edge-on, so spurious solutions would make the
  excess smaller. The scan-angle flag on TOI-1260 shows that individual objects can still fail.
- An unrecognised selection effect could favour edge-on companions around transit hosts. The RV-host
  control and the 78,000-orbit baseline argue against a pipeline effect, but not against every possible selection.
- The masses assume a dark companion; a faint stellar companion would make them lower limits.

## 8. Tests that would confirm or kill it

- **TIC 390586021.** Radial velocities should show a semi-amplitude of about 300 m/s at a period of 828 days. Little
  or no signal at that level kills the companion.
- **TOI-1260.** From the DR4 mass, period and eccentricity, the expected semi-amplitude is about 65 to 80 m/s at about
  1,600 days, nearly the full value because the orbit is close to edge-on.
- **TOI-1533.** DR5 (longer time span) should keep the orbit within 10 deg of edge-on.
- **The statistical claim.** As new outer companions of transiting systems are found (DR4 epoch astrometry plus
  radial velocities, or DR5), most should again be within about 10 to 15 deg of edge-on. If the edge-on fraction of a
  new, independent sample of at least 12 systems falls to the 20 to 25 percent of random orientations, the result is
  wrong.
- **Halo white dwarf.** A refit of the DR4 epoch astrometry, or DR5, should recover the same 1,900-day orbit if it is
  real; deep infrared imaging at 0.16 arcsec separation (JWST) could detect the planet directly.

## 9. What it opens

- Transit timing and duration variations of TOI-1260's three inner planets can now be compared with a measured outer
  perturber.
- The same test can be run on all TOI hosts with DR4 orbits, about three times this sample, and on small-planet
  systems against giant-planet systems.
- A directly measured planet mass around a halo star, if the white-dwarf candidate survives.

## Files

`files/README.md` explains how to rerun the analysis. The statistics and the mutual-inclination fit run from the
bundled tables; rebuilding the tables needs the full DR4 orbit and mass files (several GB).

## Disclosure

This work was done with AI research agents (Claude Code) on 3 December 2026 from the public Gaia DR4 release and the
NASA Exoplanet Archive. Object names were matched by Gaia source_id and coordinates. It has not been peer reviewed.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data from other providers that are copied into files/ (for example ZTF, Pan-STARRS, ALeRCE, Swift, VizieR catalogues or the NASA Exoplanet Archive, where present) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables.
