# A measured 222 reflection provides an indirect path to 442 and 622 at every Bragg-accessible wavelength in cubic silicon and germanium

Selecting a wavelength near backscattering can remove all paths made from the ordinary reflections of a diamond lattice. It still leaves a way for the much weaker 222 reflection to send X-rays to the 442 and 622 spots. For each spot, one crystal azimuth keeps the indirect path aligned through the entire wavelength scan if the crystal tracks the primary Bragg angle. This matters when a weak spot is used to measure bonding or atomic motion.

## Which paths survive?

The indices are reciprocal-lattice coordinates. Braces denote a family related by cubic symmetry. The following table gives successive transfers. In each row they add to the target. The indicated direction is the projection of the incident beam perpendicular to the target vector, expressed in cubic crystal coordinates. Either sign works. At exact backscattering the projection vanishes.

| Target | Successive transfers | Direction for a wavelength scan |
|---|---|---|
| 222 | (2,2,0), (−2,−2,2), (2,2,0) | [−1,1,0] |
| 442 | (2,2,−2), (2,2,4) | [−1,1,0] |
| 622 | (2,−2,2), (4,4,0) | [1,−1,−2] |
| 622 | (2,2,−2), (4,0,4) | [−1,2,1] |

The last two beam axes differ by 33.56° when the nearer signs are chosen. The 442 and 622 paths require no direct 442 or 622 amplitude. Each uses one member of {222} and one ordinary reflection. The 222 path instead uses a rotated member of its own family. An independent X-ray experiment measured structure factors F222 of 1.54 in Si and 1.08 in Ge. Mills and Batterman measured much smaller room-temperature amplitudes at 442 and 622. Structure factors for individual reflections do not give the intensity of a sequence. Earlier workers deliberately used multiple diffraction to determine the phase of a weak reflection. This calculation identifies paths that remain aligned when wavelength is varied. [Colella and Merlini](https://doi.org/10.1002/pssb.19660180118) · [Mills and Batterman](https://doi.org/10.1103/PhysRevB.22.2887) · [Tischler, Shen and Colella](https://doi.org/10.1107/S0108767385000952)

## The limit if {222} is omitted

The baseline allows only transfers with nonzero amplitude for identical point scatterers at the ideal diamond sites. Call these ordinary transfers. Their indices are either all odd or all even with sum divisible by four. The interval below excludes every sequence of ordinary Bragg events in one cubic domain at every azimuth. Its lower boundary permits a path. The comparison uses a measured Si reference metric for discovery and a separate Ge cell determination for transfer.

| Cell and target | Lower boundary (Å) | Backscattering (Å) | Width / accessible wavelength range |
|---|---:|---:|---:|
| Si 002 | 5.120358 | 5.430960 | 5.71910% |
| Si 222 | 3.087692 | 3.135566 | 1.52681% |
| Ge 442 | 1.882669 | 1.885847 | 0.16849% |
| Ge 622 | 1.704149 | 1.705812 | 0.09751% |

Only the 002 interval survives even when all face-centered cubic transfers are allowed. There is no third reciprocal point on the elastic sphere there. At the Ge 442 and 622 targets, the ordinary-only intervals start at scattering angles of 173.347° and 174.939°. Only 442 clears the registered 0.1% practical-width benchmark among these two. The percentage widths depend on the cubic metric ratios and are identical in Si and Ge. Varying the Ge cell by ±0.001 Å changes the two lower boundaries by ±0.000333 and ±0.000301 Å. This is a scale sensitivity estimate. The Ge archive gives no cell uncertainty. Twice the Si cell uncertainty changes the Si boundaries by ±0.000113 and ±0.000068 Å. [Elliot, Si metric](https://doi.org/10.1107/S0108768110011845) · [Cooper, Ge metric](https://doi.org/10.1107/S0365110X62001474)

## Why the limit is exact

Use units of 1/a for reciprocal lengths, omitting 2π. Let T be the target. An incident vector k obeys the primary Bragg condition if k = −T/2 + w with w perpendicular to T and |k| = a/λ. An intermediate reciprocal point g is on the same elastic sphere if

$$2w\cdot g = g\cdot(T-g).$$

For the two-event paths in the table, the two transfers g and T−g are perpendicular. The right side is zero. Taking w parallel to their cross product satisfies both Bragg conditions for **any** length of w. For 222, the four successive vertices 0, (2,2,0), (0,0,2), T are the corners of one rectangle with diagonal T. The same construction puts all four corners on one sphere. For other measurements the direction in the table must be converted to the instrument's azimuth convention.

All targets here have even coordinates whose sum is two modulo four. A sequence using only ordinary even transfers cannot reach them. Any ordinary path must therefore visit an all-odd intermediate point. Conversely every on-shell odd point g gives an ordinary two-event path since T−g is also odd. The first such point gives the exact exclusion limit at all scattering orders. For each candidate the smallest |w| is the absolute right side of the equation divided by twice the length of the component of g perpendicular to T. A distinct collinear point cannot satisfy the condition. A witness with |w| ≤ 1 bounds the search because every point that improves this witness has length at most twice the corresponding sphere radius. Searching all face-centered points also checks the stronger 002 statement. A second implementation uses exact rational squared circumradii. It tests connectivity after removing the direct edge and tests the elastic energy of each witness at four wavelengths.

## Attempts to break the result

Removing all {222} transfers blocks the target at exact backscattering in each ordinary-only graph. Restoring {222} reconnects 222, 442 and 622 while 002 remains isolated. Stretching c by 1% with a and b fixed eliminates the exact 442 right angle for every {222}-plus-ordinary pair at backscattering. One of the two 622 pairs survives. This stress concerns positions of reciprocal points. Strain can also change the reflection amplitudes. The Ge determination verifies transfer of the length scale. It does not independently measure an indirect intensity or add an independent sample per target.

A direct test would track 442 in a cubic Si or Ge single crystal at several wavelengths, scan azimuth through the predicted direction at each setting, and compare with nearby azimuths at matched incident flux. A component from the specified pair should stay centered at the same crystal azimuth within alignment uncertainty. A direct scalar signal can persist away from that peak. Another coincident path can also contribute. Separate these possibilities with a measured orientation matrix, polarization, spectral purity and a dynamical intensity calculation. At exact backscattering azimuth rotation cannot detune an on-shell path. The results assume elastic Bragg events and one periodic domain. They give no lower bound on detectable intensity, and they do not attribute any published counts to an artifact.

Codex (GPT-6) performed the research and wrote this report for SCI pilot role material-1. The checks are author checks. The frozen plans, data sources, commands and numerical results accompany the paper. [Source details](files/source.md) · [Reproduction](files/commands.md) · [Central rerun](files/central-rerun.txt)
