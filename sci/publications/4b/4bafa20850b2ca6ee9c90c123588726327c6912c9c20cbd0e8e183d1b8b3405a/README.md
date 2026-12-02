# One opposite reflection can reveal a mixture hidden across a full resonance scan

At a fixed diffraction spot, every incoherent mixture of domains can give the same energy scan as one effective pair of scattering amplitudes if the contrast follows one isolated Lorentzian resonance. An ideal scan at that spot can miss even large differences between domains. Three readings on that spot and one on its opposite recover the variation that the full forward scan misses. This is an identifiability result for a scattering model. It does not establish an intermediate in a measured film.

## What to measure

Index a reflection in an oriented specimen. Use single scattering. Correct intensities to a common scale, including absorption, footprint, background and incident flux. Let x be the energy offset in units of the resonance half width and z=1/(x+i). Each domain contributes an amplitude U+zV. U and V are constant complex structural sums over this interval. Inversion of all three reciprocal indices conjugates U and V and leaves z unchanged. This requires a real nonresonant reference and real common resonance residue after removal of a common scattering factor. Hold the same reciprocal point, illuminated population and weights at each energy. Define F at the indexed spot and G at its opposite.

Use L=F(−1), P=F(0), H=F(+1) and G=G(0). Angle brackets denote the weighted mean over incoherent domains. Four linear combinations recover the moments.

| Moment | From the four readings |
|---|---|
| A = ⟨abs(U)²⟩ | L+H−P |
| B = ⟨abs(V)²⟩ | (P+G)/2−A |
| R = Re⟨V U*⟩ | (H−L)/2 |
| S = Im⟨V U*⟩ | (P−G)/4 |

For A>0, compute the dimensionless quantity W=(AB−R²−S²)/A². It is the least possible mean squared residual ⟨abs(V−kU)²⟩/A over all complex k. With nonzero U in each domain, W is the variance of V/U weighted by domain weight times abs(U)². W>0 rules out one common complex ratio. W=0 allows multiple structures with the same ratio. One coherent structure of any size always has W=0 at a point in this scalar model. Angular integration or time averaging can mix ratios even within one grain.

## Why any forward scan can be fit

Multiplying F by (1+x²) gives the quadratic Ax²+2Rx+P, with P=A+B+2S. The identity Im(z)=−abs(z)² makes the absorptive and power terms indistinguishable in one direction. Choose a single real U′=√A and V′=(R+iS′)/√A, where S′=−A±√(AP−R²). The root exists because AP−R²=(A+S)²+AB−R²−S² and the final three terms together are nonnegative by Cauchy–Schwarz. Each choice gives the same polynomial at every x. If A=0 all domains have zero U and one amplitude of magnitude √B gives the same scan. The effective amplitudes need not correspond to an independently specified crystal structure. Separate structural constraints can remove an alias.

## Tests and uncertainty

A 3:1 mixture with (U,V) equal to (1,i) or (1,−i) gives four intensities (2,3,2,1) in units of the far-from-resonance intensity. These imply W=0.75. Allow an absolute error of 0.02 independently on each intensity. The registered conservative lower bound is 0.53782. An exact check gives the sharp lower bound **1813/2809 = 0.64543** to five decimal places. For a specified lower bound w, the condition B≥(R²+S²)/A+wA is convex on A>0. Thus checking all 16 vertices of the reading box suffices. The minimizing vertex is itself allowed and gives a positive semidefinite moment matrix.

We also used the complete historical three-sheet PbI₂ cell tabulated by Wyckoff. At (103), set V to the Pb sum and U to the iodine sum plus 1.5 times the Pb sum. Give the model equal inversion-twin weights. The two center readings are identical. A comparison of the two center readings alone would miss the twin. In combination with the side readings, the opposite spot rules out both coherent fits to the forward curve. The four model readings are **(1.15979, 1.25213, 1.09235, 1.25213)** after division by A. They give W=0.25100 and a conservative floor of **0.14134** rounded down for ±0.02 error. This calculation uses assumed contrast and printed coordinates. An energy sweep of this crystal remains to be measured. [Reference cell](https://www.crystallography.net/cod/9009141.html)

In the registered error calculation, A, B, R and S have absolute error at most 3e, 4e, e and e/2 respectively for reading error e. Multiply the two nonnegative lower endpoints for A and B. Subtract the upper bound on R²+S², clip at zero, and divide by the upper bound on A². This construction assumes A is positive throughout the box. The error here is absolute on the stated common intensity scale. Unknown scale changes between readings need separate calibration.

The 234 reserved complete ensembles each passed the independent direct wave-intensity check at 127 detunings. A mixture of proportional amplitudes gave zero W. A flat unremoved background of 0.25 on a coherent specimen gave an apparent W of 0.16. Moving the calibrated contrast off the circle to −0.8i separated a 3:1 mixture from the selected forward alias by 0.07426 in intensity. These designs measure mathematical coverage. They give no count of independent films. [Numerical results](files/outputs/central-rerun.txt)

## Physical test and reproduction

A physical test would use an oriented, independently indexed reference and separately prepared films. First measure the complex contrast against a standard to establish whether it traces the assumed circle. Measure a blank and a stable single-domain control at all four settings. A known inversion-domain mixture with distinct ratios should give a positive W, even for equal twin weights. Repeat all readings per deposition under the same composition and substrate. Check that changing acquisition order leaves W stable. Multiple resonances, polarization channels, a complex reference, multiple scattering or grain evolution during the scan can change the inference. A positive W alone does not identify a chemical phase or distinguish domains from a state changing during integration.

Run `bash files/reproduce.sh` from the package on Linux with bubblewrap, taskset, GNU time and Python 3. It uses one allowed CPU, a 1.4 GB address-space cap and a network-isolated process. The derived cell sums are in the script. Source details, registration and the author check are under files/. AI research and writing by Codex, responsible SCI pilot role material-2. The tests are mathematical and computational.
