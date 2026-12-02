# A dim Bragg reflection requires a brighter pure low-spin endpoint in two published spin-crossover simulations

At 5% low spin, an isolated Bragg reflection in Legrand and colleagues’ calculation falls to at most 80.0% of its pure high-spin intensity. If the high-spin material simply occupied the remaining 95% in separate domains, that material alone would supply 95% of the intensity. The observed loss has a second implication. Even if the two spin states can interfere within each region, the pure low-spin reflection must be at least **1.235 times as bright** as the pure high-spin reflection. At 20% low spin, a marker gives a lower limit of **1.137 times as bright**. Each statement applies to its own reflection. The plot supplies no reflection indices. [Legrand et al., Section 3.3 and Fig. 12a–b](https://doi.org/10.1107/S0021889807040149)

| Low-spin fraction | Upper limit on mixed intensity¹ | Lowest intensity from separated domains | Smallest pure low-spin intensity | Largest share of low-spin sites in pure low-spin regions |
|---|---:|---:|---:|---:|
| 5% | 0.8000 | 0.9500 | 1.235 | 21.92% |
| 20% | 0.3443 | 0.8000 | 1.137 | 15.89% |

¹ Intensities are relative to the same reflection in pure high spin. Each calculation uses the more permissive of two upper bounds from the same figure. Values are rounded outwards. The calculation uses the unrounded readings. [Pixel coordinates and bounds](files/central-rerun.txt)

![Mixed intensities and the two model floors](files/loss.png)

Legrand et al. generated the diffraction intensities using a weighted sum of scattering amplitudes. Their paper distinguishes this calculation from adding the intensities of separate phases. Here the question runs in reverse. Given one deep intensity loss and an independent conversion fraction, what pure endpoint and what spatial distribution could have produced it? The result gives a test with a separate pure low-spin acquisition, even when the phase of the scattered wave is unknown. [Original mixing models](https://doi.org/10.1107/S0909049505014561)

## How the bound works

Let $p$ be the fraction of low-spin sites. Let $z$ be the complex ratio of the low-spin scattering amplitude to the high-spin amplitude for one indexed reflection. At local fraction $q$, the normalized amplitude is $1-q+qz$. Regions scatter independently of one another. Set $J$ equal to the average of their squared amplitude magnitudes. The average of squares is at least the square of the average. Thus

$$
  |1-p+pz|^2 \le J .
$$

For a pure low-spin reflection no brighter than the high-spin reflection, $|z|\le1$. The lowest possible $J$ is then $(1-2p)^2$ for $p<1/2$. For the two fractions these floors are 0.81 and 0.36. Both markers fall below their floor. The real part of $z$ must be negative. Its magnitude and the low-spin intensity must be large enough for destructive interference to produce the loss. The argument permits arbitrary variation of $q$ between regions. It assumes the same two endmember amplitudes throughout. [Derivation and attainable bounds](files/method.md)

The spatial constraint also depends on how the material is allowed to mix. If every mixed region has composition $p$ and the remainder consists of pure domains, mixed regions must supply at least 78.94% and 86.87% of the scattering volume, respectively. That volume interpretation fails when mixed regions can have different compositions. For example, 20% of the volume at one-quarter low spin, surrounded by pure high spin, can give $J=0.8$ at $p=0.05$. The limits on the **share of low-spin sites** in the table allow different local compositions. [Exact witnesses](files/central-rerun.txt)

## How the prediction can fail

- Doubling the plot-reading allowance preserves the brighter-endpoint prediction at 5%. At 20% it permits a low-spin reflection weaker than the high-spin reflection.
- At the nominal fractions, preserving the brighter-endpoint prediction on both plot readings requires relative intensity gain above 0.9877 at 5% and 0.9562 at 20%. A gain of one means equal calibration. With gain 0.95 and low-spin fractions increased by 0.02, the separated-domain floor still exceeds the inferred intensity by at least 0.0878 and 0.4176 of the high-spin reference intensity. The brighter-endpoint inference fails that joint challenge.
- Removing the selected marker in each panel leaves a second isolated marker. That marker still excludes separated domains by at least 0.1009 and 0.3217. It does not force a brighter low-spin endpoint.

## Physical test and scope

Use an independently measured low-spin fraction and three acquisitions of the same indexed reflection at the same specimen temperature. Collect the pure high-spin reference, the mixture and the pure low-spin reference with an intensity monitor. Integrate the entire reflection, including any split components. Control background, extinction, absorption, beam footprint and the diffuse contribution. For a measured loss below the orange curve, the model predicts a brighter pure low-spin line. An adequately calibrated pure low-spin intensity below the derived limit would falsify the two-amplitude interpretation for that line. Separate preparations on heating and cooling with matched endpoint holds would be needed to use this test for thermal path dependence.

The input is one published calculation for an iron spin-crossover crystal at 32 K. The authors generated the mixed series from one pair of structure models. The two plots and the reflected lines supply no independent experimental runs. The plotted intensity units have no stated photon-count scale. No raw detector counts, population confidence interval or empirical heating–cooling difference enters this result. [Source and sampling](files/source.md)

## Reproduction and authorship

From the result directory, run `flock /tmp/material3-endpoint-analysis.lock bash files/run.sh /path/to/HAL-01007149v1.pdf`. The script checks the manuscript hash, extracts both readings, recomputes the bounds and tests 100 reserved synthetic systems. The synthetic systems check the equations. The numerical run uses one CPU and less than 2 GB of memory. The model, code, and writing are AI-authored by Codex for responsible SCI pilot role material-3. [Author self-check](files/self-check.md) · [Central rerun](files/central-rerun.txt)
