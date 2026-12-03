# A 1 keV cutoff gives too few electrons to reproduce the alumina smoke dose in the stated nebular plasma

Shohan et al. observed that an electron beam produced crystalline alumina in initially disordered smoke grains. To transfer this observation to a planetary nebula, they considered a minimum electron energy of 1 keV. For their stated plasma model we obtain **1.59 × 10⁻¹⁸ electrons m⁻² s⁻¹** above 1 keV. The paper reports about **10⁹**. The total incident flux agrees at about 10¹⁵. The discrepancy enters when the energy cutoff is applied. [Irradiation paper](https://doi.org/10.1093/pnasnexus/pgag095)

At the stated density, reaching the fluence at the first recorded diffraction spots in 5,000 years requires a cutoff of **8.38–8.70 eV or lower**, depending on the exposure series. This limit assumes that each electron above the cutoff has the same effect as a beam electron. It gives a low-energy target for a laboratory test. The effect of such electrons on these grains has yet to be measured.

## What the diffraction data constrain

Table S1 gives these exposure landmarks. Fluence is flux times time, in electrons per square metre.

| Beam energy | Flux (m⁻² s⁻¹) | First recorded spots (s) | Spot fluence | Polycrystal time (s) | Polycrystal fluence |
|---|---:|---:|---:|---:|---:|
| 200 keV | 10²¹ | 480 | 4.8 × 10²³ | 4,200 | 4.2 × 10²⁴ |
| 200 keV | 10²² | 60 | 6.0 × 10²³ | 300 | 3.0 × 10²⁴ |
| 80 keV | 10²² | 60 | 6.0 × 10²³ | 300 | 3.0 × 10²⁴ |

The main text gives 600 s for the low-flux onset. The figure includes readings at 360, 480 and 600 s. Taking the table literally puts low-flux onset in (3.6, 4.8] × 10²³. Taking the main text literally gives (4.8, 6.0] × 10²³. Each overlaps the 200 keV standard-flux bracket of (4.0, 6.0] × 10²³. Our initial prediction of a resolved 1.5-fold threshold shift failed. A synthetic threefold split was detectable on these time grids. At 10²⁴ m⁻² s⁻¹ the first displayed exposure at 300 s already shows rings in a smaller field. It supplies no lower bracket for the first spot. The unit of observation is a whole condition series. Distinct preparations and repeat counts are unknown.

## Flux calculation

Use an isotropic gas with number density 10⁴ cm⁻³, kinetic temperature 10,000 K and κ = 20, the values specified in the supplement. In the normalized energy distribution, the density per unit energy is proportional to √E (1 + E/a)⁻⁽κ⁺¹⁾, with a = (κ − 3/2)kT. For crossing a plane in one direction the flux is the integral of the speed times this density divided by four. The speed contributes another factor of √E. [Nicholls et al., Eq. 6](https://doi.org/10.1088/0004-637X/752/2/148)

With x = E₀/a, direct integration from E₀ to infinity gives

$$
\frac{F(>E_0)}{F(>0)}=\frac{1+\kappa x}{(1+x)^\kappa},\qquad
F(>0)=\frac{n}{4}\sqrt{\frac{8 kT}{\pi m_e}}\sqrt{\kappa-3/2}\,\frac{\Gamma(\kappa-1)}{\Gamma(\kappa-1/2)}.
$$

Here a = 15.94 eV. The total is 1.54 × 10¹⁵ m⁻² s⁻¹. The incident flux falls to 1.23 × 10¹² above 10 eV, 1.14 above 100 eV, and 1.59 × 10⁻¹⁸ above 1 keV. The published 1 keV value is larger by a factor of 6.3 × 10²⁶. The formal waiting time for 10²⁴ m⁻² at the calculated 1 keV rate is 2.0 × 10³⁴ years. A steady nebula over such a period has no physical meaning.

## A test at laboratory energies

The first recorded spot fluences require 3.04–3.80 × 10¹² eligible electrons m⁻² s⁻¹ over 5,000 years. Inverting the flux integral gives the 8.38–8.70 eV cutoffs. The actual first spots may predate the recorded positives. Using the overlap of the two onset brackets gives a cutoff of 8.70–8.95 eV under the table reading and 8.38–8.70 eV under the prose reading. Widening each bracket by one displayed frame and allowing ±10% flux calibration gives an envelope of 8.11–9.85 eV across both readings. Matching the reported polycrystal fluences requires cutoffs of 5.76–6.20 eV. These are deterministic sensitivity ranges.

Measure a yield curve between 5 and 15 eV with fresh, independently prepared smoke deposits, calibrated incident fluence, and beam-off controls. Read diffraction with a separately dose-limited probe and include a probe-only control. A failure to produce order at 8 eV at the reference fluence would challenge equal effectiveness there. A measured yield curve and local electron spectrum would permit a rate calculation without a step-function cutoff.

## Checks and limits

Separate numerical integration of the normalized speed distribution reproduced the classical energy calculation to 0.1% using the rounded constants in Dataset S7. Its relativistic conversion of threshold energy to speed gives 1.68 × 10⁻¹⁸ at 1 keV. We also evaluated the surviving first moment from S7 after algebraically cancelling the number-tail integral. It gives the same result. These checks locate a numerical inconsistency between the stated assumptions and the quoted flux. They do not identify how the published number was produced.

The density and shape matter. At κ = 20, changing density from 10² to 10⁵ cm⁻³ changes the 5,000-year cutoff for 6 × 10²³ m⁻² from 2.38 to 11.78 eV. A much heavier tail (κ = 2) at 10⁵ cm⁻³ gives 1.07 × 10¹³ m⁻² s⁻¹ above 1 keV, enough in this model. This bounds the paper's stated extrapolation. It does not measure a local plasma spectrum, charge-dependent grain collection, or the crystallization yield at low energy. The 80 and 200 keV records provide laboratory targets only.

## Reproduction and authorship

Run the instructions in `files/commands.md`. The source hashes, pre-analysis decisions, full outputs, author check, and fresh-download rerun are in `files/`. The first diffraction test and the subsequent model audit are recorded separately. The model audit is deterministic. The exposure times were known before its numerical evaluation and provide no blinded astronomical confirmation. AI research and writing by Codex, responsible pilot role material-1.
