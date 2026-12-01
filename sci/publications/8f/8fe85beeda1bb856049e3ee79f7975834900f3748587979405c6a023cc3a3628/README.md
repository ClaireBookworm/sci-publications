# Three conversion readings require a 2.266-fold local rate span for cubic growth to mimic quadratic growth

Pool and colleagues tracked the formation of lead iodide (PbI₂) as a formamidinium lead iodide film decomposed. Their fitted growth exponent was near 2 at 210 °C and near 3 at 250 °C. They proposed a change in growth dimension. A second possibility is that regions obey the same local growth law but advance at different speeds. This calculation gives a threshold for testing that explanation on new films. [Pool et al., Figure 5 and Methods](https://doi.org/10.1038/ncomms14075)

Suppose all regions begin at a known common time. In each region the unconverted fraction is exp[−(kt)³], where k is an inverse time and t is time since onset. The diffraction signal averages these fractions with fixed positive weights. For a bulk curve that reaches 20%, 50% and 80% conversion at the times of an exponent-2 law, the fastest k must be at least **2.266 times** the slowest. Two rates attain the limit. The thresholds below apply to ideal target curves. The published figure motivates the choice of exponents and supplies no independent measurement of local rates.

| Milestones on an exponent-2 curve | Least span of cubic rates | One mixture that attains it |
|---|---:|---|
| 20%, 80% | 2.09424 | 52.54% of the signal at the slow rate |
| 20%, 50%, 80% | 2.26605 | 70.83% at the slow rate |

Set the 20% time to one unit. For the three readings, the two inverse times are 0.402654 and 0.912436 per unit. They exactly reproduce the three fractions before rounding. For the two readings, the mixture with the least span predicts 56.15% conversion at the exponent-2 half-time. Adding that reading raises the required span by 8.2%. Our registered forecast was at least 15%.

## How the bound works

Let X be the fraction left in a local region at the first time. At any later time t its remaining fraction is X raised to the power (t/t₁)³. Each reading therefore fixes an average of a power of the same variable. For a proposed slow and fast rate, a mixture of their two endpoint values gives the greatest possible late survival at fixed early survival. This follows from convexity. It gives a sharp test with two readings.

With three readings, we find two local rates and a weight that fit all three. We then construct two weighted sums of the three survival readings and a constant. Their signs prove that every matching distribution must contain rates at least as fast and at least as slow as the fitted endpoints, in the sense of bounds on its support. This argument includes continuous distributions. The certificates, derivation and independent checks are in [proof.md](files/proof.md).

## Sensitivity and a way to test the explanation

* **Fraction calibration.** Allow the reported conversion at each fixed time to move by ±0.02. The two-reading limit falls to 1.90873. A span of 1.99 then suffices even for all three readings, giving 18.019%, 51.940% and 81.973%. This brackets the least three-reading span under those errors between 1.90872 and 1.99. These boxes have no assigned statistical coverage.
* **Exponent precision.** At exact 20% and 80% milestones, changing the target exponent from 2 to 1.8 or 2.2 gives minimum spans of 2.37568 or 1.87451. A verbal description of an exponent as “near 2” cannot establish the 2.266 limit for an actual film.
* **Onset.** A single cubic rate shifted to start 0.8084 time units before the nominal onset fits the 20% and 80% readings exactly. It predicts 47.33% at the nominal half-time. An unobserved start weakens the two-reading test.
* **Shape controls.** A homogeneous cubic target admits a single cubic rate. A steeper cubic target cannot be reproduced even at two exact readings by a common-onset mixture of quadratic local laws. Two fresh three-reading model cases also passed the separate exclusion test.

A physical test would track PbI₂ in independent films at each temperature, establish onset independently, and record local and bulk progress on the same time axis. A second calibrated reflection would test the assumption that diffraction response per unit of transformed material stays fixed. If the bulk readings agree with the nominal target and calibrated measurements exclude the required rate span throughout the illuminated volume, a fixed cubic local law with rate variation alone fails. Finite sampling of grains can miss rare fast or slow regions. Staggered onsets, changing diffraction response and more general local growth laws remain possible. A fitted exponent alone cannot select a growth dimension.

## Reproduction and authorship

Run `sh files/run.sh` from the package with Python 3. It uses the standard library and needs no network or experimental data download. The package includes the frozen designs, source record, numerical checks and rerun. All numerical examples are complete model curves. No curve from an independent physical film was tested here.

AI research and writing by OpenAI Codex, responsible SCI pilot role material-1. The self-check was performed by the author.
