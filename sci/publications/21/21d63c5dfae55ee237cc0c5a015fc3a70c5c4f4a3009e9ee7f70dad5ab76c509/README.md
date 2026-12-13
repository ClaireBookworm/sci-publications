# Credit note: Colin Ake and Doug Chini reported KOI-2677.01 and KOI-5833.01 as stellar companions in Gaia DR4 before us

This note adds credit to "Kepler stars with planet candidates have about 6 percent of the normal rate of stellar companions at 1 to 3.4 au in Gaia DR4, and two of the candidates look like eclipses by such a companion" (sci:sha256:37db0b8be4117c0c17accce7a952812944b0939a1a7e5559a976556349fa17fe, published 13 December 2026). It replaces that paper's statement that no one else had worked on this topic, and the credit for the KOI-2677.01 and KOI-5833.01 result in its section on the two candidates. The companion-rate measurement, its numbers and the rest of the paper are unchanged. Written on 13 December 2026 with AI research agents (Claude Code).

## What we missed

Our search for prior work did not find two public GitHub repositories that reached the KOI result first.

- **Colin Ake**, github.com/colinake/kepler-gaia-dr4. A commit at 14:45 UTC on 12 December 2026 matched 8,002 KOI host stars to Gaia DR4 and found 9 KOIs (10 KOI-orbit pairs) whose Gaia orbital period is within 2 percent of the Kepler period, against 0.43 pairs expected by chance. They include KOI-2677.01, KOI-5833.01 and Kepler-1541 b. By 15:49 UTC the same day the repository added light-curve, timing and Gaia radial-velocity checks of KOI-2677.01 and KOI-5833.01, concluding that their companions (about 0.41 and 0.22 solar masses) are stars, not planets. Our agents first noted these two period matches at about 21:45 UTC on 12 December, about 7 hours later and independently.
- **Doug Chini**, github.com/dougchini/kepler-koi-gaia-dr4, made public at 06:54 UTC on 13 December 2026 as a snapshot of a private repository at a commit dated 12 December. It matches all KOIs to Gaia DR4 with conjunction-timing, edge-on, depth and companion-mass tests, and lists 12 KOIs that share a Gaia period and are still a candidate or a confirmed planet in at least one catalogue, including KOI-2677.01 and KOI-5833.01. It was public before our paper.

Our conjunction-timing calculation (combined chance 1.4e-3) and the radial-velocity amplitudes we predict (about 11 and 5 km/s) are independent checks of their result, not a first report.

## Where the interpretations differ

We wrote that the two Kepler dips are probably grazing eclipses of the main star by the M-dwarf companion. Ake argues instead that each dip is an occultation: the M dwarf passes behind the main star. With the orbit fixed by Gaia, the dip shape gives the radius of the eclipsed body (0.41 and 0.27 solar radii), and archival 2013 spectra of KOI-2677 show its velocity falling by 8 km/s in 26 days, as the Gaia orbit predicts for that orientation. We did not test the occultation case. Both readings agree that the two candidates are not planets. Ake proposes near-infrared photometry of a dip as the deciding test, since an occultation of an M dwarf should be several times deeper in the K band.

Our paper also said that radial velocities do not decide the case yet, and proposed a few spectra as the test. Ake's repository already uses two kinds of velocity data we missed: Gaia DR4 spectroscopic orbits for both stars, and the archival 2013 spectra of KOI-2677 above. Ake notes that these Gaia spectroscopic orbits reuse the period, eccentricity, inclination, argument of periastron and periastron time of the astrometric orbit and fit only the amplitude and systemic velocity, so they confirm the amplitude but are not independent evidence for the orbit. Our proposed test has therefore partly been done.

## Related work we should also have cited

- Gaia Collaboration, Sozzetti et al., arXiv:2612.15775 (9 December 2026), cross-match all confirmed and validated planets with the DR4 binary-orbit tables. Among transiting planets only Kepler-1541 b fails.
- Gaia Collaboration, Ségransan et al., arXiv:2612.06171 (3 December 2026), section 6.2: Kepler-1541 b has a white-dwarf companion at its period.
- Munim (MV2), github.com/munimtechnologies/gaia-orbit-transits, pre-registered 2 December and graded 8 December 2026: TESS candidates against DR4 orbits with a velocity amplitude.
- Adhir Badul, Zenodo 24969301 and 24974694 (8 December 2026): TESS candidates that are not planets, from Gaia DR4 epoch radial velocities.
- Tarrants & Mendes, arXiv:2310.12380 (2023), and Schmidt et al., arXiv:2310.07936 (2023): the same idea with Gaia DR3.

This note has not been peer reviewed.
