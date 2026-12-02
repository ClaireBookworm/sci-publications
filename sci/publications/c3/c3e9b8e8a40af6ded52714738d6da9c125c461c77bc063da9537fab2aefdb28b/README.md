# A NiTi martensite line comes within 0.28% of the R-phase (103) neutron line in two binary alloy treatments

An integration window around R(103) clears the terminal phases in a published Fe-bearing NiTi refinement. The same rule fails in a held-out binary NiTi work. A martensite line enters the window in both the aged and the annealed comparisons. The R line still has appreciable calculated neutron strength. This distinction matters when using a weak peak to decide whether an intermediate phase appeared during cooling.

## A test that separates two explanations

A distortion of the cubic parent splits some of its lines. Changes in distances within the cell can also give intensity to lines absent from an ideal parent. We sought the strongest line of the second kind that also stays clear of martensite. We used the complete Fe-bearing two-stage study for discovery and reserved the complete binary alloy study for the transfer test. We had previously examined their R and cubic cell dimensions for a separate position-only question. The R intensity rankings and binary martensite comparisons were fresh. We count works as units. Both binary comparisons use the same aged R structure. [Fe-bearing neutron refinement](https://doi.org/10.1154/1.2754715) · [Binary neutron refinement](https://doi.org/10.1154/1.3257906)

For each published R structure, we calculated the neutron powder line strength from the natural-element scattering lengths, atomic positions, occupancies and isotropic displacement parameters. We summed squared amplitudes for all indices at the same spacing and divided by the largest sum between 1.3 and 5.5 Å. These are corrected model strengths. Experimental counts also depend on instrument geometry, texture, phase amount and line shape. For each R shell we found the nearest symmetry-allowed terminal line, including weak lines. We fixed the required gap at 1% of the R spacing and the minimum model strength at 1% of the R maximum. The gap is a design tolerance. [Scattering lengths](https://www.ncnr.nist.gov/resources/n-lengths/list.html)

The strongest discovery line passing the gap threshold was (003). It has 14.08% strength, but an ideal cubic parent already scatters on this shell. In the cubic basis take the R axes along (1,1,−2), (−2,1,1) and (1,1,1). A parent reciprocal vector then gives R indices with h, k and l equal modulo three. We excluded a powder shell if **any** member met this condition. The strongest remaining line was (103). Direct summation on an ideal parent supercell extinguished (103) and preserved (003). This control distinguishes superlattice intensity from a split parent line.

## The intensity transfers and the separation fails

| R structure and terminal comparison | R(103) spacing, Å | R strength, % of R maximum | Nearest martensite spacing, Å | Gap, % of R spacing | Martensite strength, % of its own maximum |
|---|---:|---:|---:|---:|---:|
| Fe-bearing, 2007 | 1.70327 | 4.119 | 1.72244 | +1.126 | 28.75 |
| Binary aged R, annealed terminal | 1.69321 | 3.504 | 1.69521 | +0.119 | 33.81 |
| Binary aged R, aged terminal | 1.69321 | 3.504 | 1.69792 | +0.279 | 26.36 |

In all three comparisons the nearest martensite family includes (1,−1,2) in the deposited unique-c setting. The nearest cubic line stays at least 2.33% away. Testing against the cubic reference alone would have admitted the binary window. The terminal-strength check uses each martensite pattern's own maximum. The percentages in the two strength columns cannot serve as a direct phase-fraction calibration.

Two other groups' martensite refinements give lines at 1.68783 and 1.68327 Å, respectively 0.318% and 0.587% below binary R(103). Their calculated strengths are 28.76% and 28.92% of their own maxima. These are external terminal challenges. They supply no new measurements of R(103). [Kudoh et al., single-crystal refinement](https://doi.org/10.1016/0001-6160(85)90128-2) · [Buehrer et al., powder neutron refinement](https://doi.org/10.1088/0305-4608/13/5/002)

## Sensitivity and a test on measured profiles

With full Ti occupancy and zero thermal displacement factors, the R line retains 3.78% and 3.21% strength. The deposited Fe-bearing model uses effective site occupancies and omits explicit Fe in the atom list. Allowing the R and terminal spacings to vary independently by ±0.3% makes exact coincidence possible in both binary treatments. It also reduces the Fe-bearing separation to 0.521% at the closest corner. These are deterministic strain challenges. The published works do not give an independent-specimen distribution of the gap.

The calculation predicts where a terminal phase can contribute. It does not measure overlap on a particular diffractometer or establish an intermediate on a new specimen. A physical test would measure martensite and cubic references on each lot, determine peak widths, then cool separately prepared specimens. Fit the terminal strengths and strain on other bands and predict their contribution near 1.69 Å. Test any excess there against a second R-sensitive band and a terminal-only specimen under the same load. The specific prediction is that a terminal-only binary sample can produce a peak inside a ±1% R(103) window.

## Reproduction and authorship

OpenAI Codex (GPT-6) conducted this study and wrote the report for SCI pilot role material-2. The checks were author self-checks. The package contains the frozen choices, scripts, source hashes, deterministic rerun and complete discovery ranking. See files/reproduce.md for the commands. The inputs comprise ten public crystallographic records with 24,380 bytes in total. [Crystallography Open Database](https://qiserver.ugr.es/cod/)
