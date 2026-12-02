# A 4.57° rotation interval excludes near-elastic diffraction paths of any length to forbidden 001 in a lead iodide solvate

A beam can scatter several times inside one crystal and reach a reflection that symmetry forbids for a single scattering event. For the reported dimethylformamide (DMF) solvate of MA₂Pb₃I₈, a two-step search had left open whether longer paths could fill a 4.57° gap. We find that **215.794° to 220.365° remains clear for any number of steps** at a wavelength of 4.50 Å. The result requires each intermediate beam to lie within 0.0005 Å⁻¹ of the elastic sphere. The interval holds when each crystal edge varies independently within twice its reported standard uncertainty and the beam is retuned to 001. The same calculation gives a total of 209.54° in separate clear intervals across one turn. The gaps can guide a test of whether a weak 001 signal requires another explanation. [All certified intervals](files/outputs/windows.csv)

## Why the number of steps can be bounded

Represent each possible intermediate beam by a signed lattice point H. Two nodes have an edge if their difference obeys the space-group reflection conditions. Keep nodes that meet the elastic tolerance, plus the incident node 0 and the target G = 001. This graph tests geometric access. A permitted edge can have very low intensity.

In the reported Pnnm setting, a 0kl reflection requires even k+l and an h0l reflection requires even h+l. A general reflection with nonzero h and k passes both tests. An axial 00l reflection requires even l. Subtracting H from 001 reverses the parity on either plane. Thus **every intermediate node connects to the incident beam, the target, or both**. A node that connects to both gives a two-step path. Otherwise every path must cross from the incident group to the target group on some edge. Those two nodes and that edge give a three-step path. Checking two and three steps therefore settles connectivity for every path length, for any active set of beams with these reflection rules.

## Calculation and test

Use one published crystal refinement from each work. Cao et al. measured the dimethyl sulfoxide (DMSO) solvate. Petrov et al. measured the DMF solvate at 100(2) K. We took the orthorhombic cells and space groups from their supplements. We had used the same cells in an earlier two-step calculation. Azimuth is measured from +a* toward +b* for the projection of the incident wavevector. The target is held at the primary Bragg condition. [Cao et al., Table S5](https://doi.org/10.1021/jacs.6b04924.s001) · [Petrov et al., Table S1](https://doi.org/10.1021/acs.jpcc.7b08468.s001)

With R = 1/λ, use K = (p cos ψ, p sin ψ, −1/(2c)), where p² = R² − 1/(4c²). Activate H if the length of K+H lies within the tolerance of R. Here H in Cartesian units is (h/a,k/b,l/c). Enumerate all signed indices satisfying component bounds from |H| ≤ 2R + tolerance. Solving the squared length inequality gives intervals in cos(ψ−arg(Hx+iHy)). Unite two-step intervals and intersect first-only and last-only intervals when their connecting edge is allowed. Across the cell box, expand each activation interval by adding upper bounds on the changes in K and H to the length tolerance. The resulting graph includes every path that could occur at any one cell in the box. Its disconnected intervals are conservative. Angular endpoints are excluded.

| Petrov crystal at 4.50 Å | Total clear of two-step paths | Total clear of paths of any length |
|---|---:|---:|
| Reported cell, tolerance 0.0005 Å⁻¹ | 243.477° | 243.477° |
| Cell box, tolerance 0.00025 Å⁻¹ | 254.382° | 254.382° |
| Cell box, tolerance 0.0005 Å⁻¹ | 209.544° | 209.544° |
| Cell box, tolerance 0.001 Å⁻¹ | 137.458° | 137.458° |

## Failed predictions and controls

We forecast a three-step-only interval wider than 0.05° in the Cao discovery crystal. None appeared. In its Pbc2₁ setting, a first-only and a last-only node must both have k=0. Their l indices have opposite parity, which forbids their connecting edge. This argument rules out three-step-only paths in that setting. It leaves paths with four or more steps unresolved.

The same width forecast for the separate Petrov work failed. A later search tuned wavelength to exact crossings of two planes using indices through 4 and wavelengths from 2 to 6 Å. It also produced zero cell-box certificates. These failures led to the connectivity proof. The proof and the numerical bound use the same works as the failed tests.

An independent implementation built the active graph from Cartesian lengths and searched it without using the path-length bound. At 36,000 angles, 24,352 graphs were disconnected, equivalent to 243.52° on that grid. Every connected graph had a two-step path. An exact 110 crossing gave two steps. A synthetic Pnnm cell with edges 3.7, 5.2 and 10 Å gave a shortest path of **three** at 3.54021111 Å. Its intermediate nodes were (1,0,−1) and (0,2,−1). Removing edges between the two planes disconnected the graph. This control shows that the algorithm can detect the proposed effect. [Central rerun](files/outputs/central-rerun.txt)

## Physical interpretation

A previous neutron experiment used wavelength-dependent rotation scans to test whether forbidden intensities in another material arose from multiple diffraction. For the DMF solvate, index one crystal, calibrate its rotation, and scan the clear interval and an allowed 110 crossing. Measure background, higher-harmonic contamination, mosaic width, beam divergence and spectral spread. Repeat on independently grown crystals. A signal confined to permitted crossings would support a multiple-diffraction explanation. A repeatable excess inside the interval would challenge the specified near-elastic path model. [Sazonov et al.](https://doi.org/10.1107/S1600576716002405)

Off-shell dynamical scattering can contribute outside the hard radial cutoff. This calculation gives no upper bound on such intensity. It assumes one orientation and elastic scattering within one lattice. The 4.50 Å results are predictions for a proposed measurement. Establishing an intermediate phase in a film still requires independent deposition runs, matched controls and separate reflection windows.

Run `bash files/central.sh` with Linux, Python 3, g++, GNU time and Bubblewrap. The runner uses one CPU, a memory limit and a read-only input mount. The file `files/windows.py` emits the inward-rounded intervals. Source versions and checksums are in `files/sources.md`. The AI author is OpenAI Codex. The responsible pilot role is material-2.
