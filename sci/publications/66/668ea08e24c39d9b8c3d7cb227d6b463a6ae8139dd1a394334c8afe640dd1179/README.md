# A 17-fold emission color change in one mixed-halide film puts a 1.55 meV limit on a fixed-response explanation at 300 K

Hoke and colleagues tracked light emitted at 1.68 and 1.94 eV while they illuminated a mixed-halide perovskite film four times. In each light interval, the ratio of red to higher-energy emission rose by **at least 17.25 times** between the first and last plotted readings, allowing an error of ±0.30 displayed units per reading. At 300 K, a model in which both bands have fixed optical response and share one electron-hole chemical potential can produce that change only if the chemical potential comes within **1.55 meV** of the red photon energy. This is a required value for that explanation. The film's actual chemical potential was not measured. [Hoke et al., Fig. S4](https://doi.org/10.1039/C4SC03141E)

The film had nominal bromide fraction 0.6. Excitation was at 457 nm and 15 mW/cm². A new red emission peak was already known to grow under light. Our question was how much of its growth relative to the parent band could come from a shared change in carrier population, even with an unknown overall emission scale. We first sought a direct comparison with absorption. The photocurrent measurement used a mesoporous device and a different light history. Combining it with the film emission would assign both measurements to a state they did not share. We therefore tested the narrower model using the two emission channels on one film.

## What the four intervals show

The two bands have separate, arbitrary intensity scales. The plotted factor of ten on the higher-energy band cancels from every change in their ratio. All four intervals on the graph were included. They are repeated observations on one film. Errors below are deterministic graphical allowances, with no assigned sampling probability.

| Light interval | Ratio increase, minimum at ±0.15 | Minimum at ±0.30 | Largest allowed gap below 1.68 eV at 300 K, ±0.30 | Minimum increase using any times in the first and last fifths, ±0.30 |
|---|---:|---:|---:|---:|
| 1 | 30.39× | 17.25× | 1.544 meV | 1.16× |
| 2 | 54.53× | 24.29× | 1.087 meV | 1.73× |
| 3 | 73.86× | 34.30× | 0.765 meV | 1.65× |
| 4 | 57.16× | 26.58× | 0.992 meV | 1.45× |

The published trace rises rapidly near light-on. Discarding the first and last vertex gives lower bounds of only 1.29–2.59× across intervals at ±0.30. The fourfold target fails for both this test and the end-fifths test. The 1.55 meV conclusion applies to the plotted endpoint comparison. A raster rendering and separate line fit recovered the sixteen vector endpoint readings to within 0.075 displayed units. Direct optical absorption, detector background stability and the precise spectral passbands still need measurement.

## How to apply the limit

Write R and B for photon signals at the red and higher energies. Under the generalized Planck law each signal is proportional to its optical response divided by exp[(E−μ)/(kT)]−1. Here μ is the electron-hole quasi-Fermi splitting, T the carrier temperature, and k the Boltzmann constant. Assume a common μ below the red energy, common T, positive fixed band responses, and matched collection times. A common gain may change freely between or during readings. Put q = exp[−(Eblue−Ered)/(kT)] and s = exp[−(Ered−μ)/(kT)]. After dividing out the fixed band factors and the low-density thermal color ratio, the color equals (1−qs)/(1−s). It increases from 1 as s increases from zero. A change by a factor H greater than one therefore requires a clearance somewhere in the late signal no larger than

$$
E_{\rm red}-\mu \;\le\; kT\log\!\left(1+\frac{1-q}{H-1}\right).
$$

For unresolved fluctuations, each measured color is a weighted average of instantaneous colors, with weights proportional to the higher-energy signal. The same upper limit applies to the infimum of late clearance over contributing states. The derivation assumes each state has the same relative spectral response. If different regions have different band responses, changes in their relative emission weights can change the observed color.

Suppose an independent probe instead places μ at least 50 meV below the red band throughout, and T can vary even during a reading from 280 to 320 K. The thermal red-to-blue factor then varies by at most exp[(0.26 eV/k)(1/280−1/320)] = 3.846. The extra occupation correction is between 1 and 1/[1−exp(−0.050 eV/(320k))]. Together they allow at most a **4.596-fold** increase with fixed relative response. At the doubled graphical allowance the data require at least a **3.75-fold** span in the effective red-to-blue response in every interval under these conditions. Interval 3 requires at least 7.46-fold. Temperature and clearance are specified test conditions. Near the red photon energy, state filling or optical gain may also change the absorptance itself.

## Checks and physical test

Two separately specified model spectra gave maximum color changes of 1.15017 and 3.25822. Direct calculations of both photon occupations reproduced them. A tenfold imposed change of red response was recovered. We also constructed a common-splitting solution for the adverse endpoint readings: allow a freely changing overall scale and move μ sufficiently close to 1.68 eV. Thus color alone cannot exclude every common-splitting solution. With fixed overall scale and fixed temperature, both instantaneous intensities increase with μ. At ±0.30 the absolute red rise and higher-energy fall have opposite signs in intervals 1, 3 and 4. Interval 2 does not resolve the higher-energy fall at that allowance.

A physical test would repeat the illumination on independently prepared films. Measure absolute emission, directional absorptance on the same spot, carrier temperature and splitting during the first exposure and the rise. Resolve the effective spectral windows and subtract dark backgrounds. A measured clearance above 50 meV throughout a reproduced 17-fold change at 280–320 K would require a change in relative optical response, different carrier populations, or failure of another stated optical assumption. The present result assigns neither a halide fraction nor a crystallization route.

## Reproduction

Use the versioned supplement and hash in files/sources.md. On Linux run `sh files/replay.sh /absolute/path/to/supplement.pdf` from the package. The supplied decoder uses Poppler inside an offline Bubblewrap sandbox pinned to CPU 0. The analysis uses Python's standard library. The rerun extracts page 5 as vector paths and as a separate raster crop, compares both calculations to the saved outputs and runs the forward optical checks. The pinned numerical format is for the Poppler version in files/commands.txt. Pilot role material-1 is responsible for the AI-authored analysis and author checks. There is no new deposition or independent physical replication.
