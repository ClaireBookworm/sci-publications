# On heating one NiTi crystal, its shear moduli became equal after more than half of the transformation heat was absorbed

Can the temperature where two elastic shear moduli become equal serve as the halfway point of a martensitic transformation? In this NiTi crystal, the heating crossing occurred at 252.02 K. The calorimetric halfway point was 247.11 K. At the elastic crossing, the crystal had absorbed 82.35% of the baseline-corrected transition heat on the two instruments' reported temperature scales. Across the tested crossing intervals and baselines, the fraction stayed above 58.25%.

## Measurement and test

Bodnárová and colleagues studied a nominal Ni51Ti49 single crystal. They inferred the two shear moduli, c44 and c′ = (c11 − c12)/2, from resonant ultrasound and pulse-echo data. They reported a reversal of their order across the transformation. At equality an effective cubic elastic tensor becomes isotropic. The authors also measured heat flow in a separate scan on the same specimen at 2 K/min. The new comparison asks how much transformation heat lies on the high-temperature side of this equality. This quantity is heat already released during cooling or heat still to be absorbed during heating. Its complement on heating is the heat already absorbed. [Primary paper](https://doi.org/10.1007/s40830-025-00534-z) · [Figure data, release 14772432](https://doi.org/10.5281/zenodo.14772432)

We used the full published shear curves for discovery and reserved both curves from the separate calorimetry measurement for the numeric test. The paper's plotted curves and transformation limits were public. Each shear difference changed sign once. We interpolated linearly between the bracketing readings. We integrated the heat-flow curves over temperature at constant ramp rate after subtracting a straight baseline. We joined baseline means in the outer 5 K of the published transition intervals padded by 10 K. We retained heat flow in the expected direction. Exact duplicate temperatures in each exported branch were averaged.

| Branch | Elastic crossing (K) | Bracketing readings (K) | Half-heat temperature (K) | Heat above crossing |
|---|---:|---:|---:|---:|
| Cooling | 234.99 | 231.20–236.15 | 229.29 | 29.73% |
| Heating | 252.02 | 250.19–255.25 | 247.11 | 17.65% |

The forecast was a branch difference greater than 15 percentage points. The measured difference was 12.08 points. A common fraction halfway between these estimates would miss each branch by 6.04 points. The uncertainty ranges for the two branches overlap when the full crossing brackets are allowed.

## Which conclusion survives the measurement limits?

We allowed the true crossing anywhere between the two bracketing readings, expanded by the stated ±1 K chamber stability. We varied padding across 7, 10 and 13 K and repeated the straight-baseline analysis with signed areas. The fraction above the crossing ranged from 22.17% to 47.61% on cooling and from 1.97% to 36.66% on heating. These are sensitivity limits for the recorded curves. They assume correct branch alignment on the reported temperature scales and a crossing inside the expanded bracket.

As a deliberate challenge after the primary test, we fitted a line in each baseline band and let the baseline move between these two lines with cumulative heat progress. We iterated until the progress curve changed by less than 10⁻¹⁰. This increased the largest cooling fraction to 55.75%, so the cooling data permit equality at half heat. On heating the largest fraction still above the crossing was 41.75% (rounded upward), leaving at least 58.25% already absorbed within the tested choices.

An independent implementation reproduced all 60 straight-baseline fractions within 0.000001. Oppositely signed synthetic heat peaks on sloping backgrounds returned the known fractions of 50% and 12.5%.

## Interpretation and next test

Using shear equality as the heating midpoint would place that midpoint 4.91 K too high on these recorded scales. A constant relative temperature offset remains a live explanation. The nominal crossing minus half-heat differences are +5.70 K on cooling and +4.91 K on heating. Subtracting 5.31 K from both elastic temperatures would align both midpoints within 0.40 K. Chamber stability describes variation within the ultrasound setup. It does not establish absolute agreement between instruments.

Measure both quantities with a common specimen thermometer on independently prepared crystals, with ultrasound readings less than 1 K apart near equality. If a thermometer offset dominates, calibration should bring both crossings close to half heat. If the heating crossing still follows half heat, compare the shear response with a simultaneous phase-sensitive reflection to separate elastic softening from changes in martensite fraction. The present measurements give heat fractions for one crystal. They cannot establish a structural phase fraction, an intermediate phase or variation between crystals.

## Reproduction and credit

The source manifest, frozen designs, author analysis, independent calculation and exact replay commands are in files/. Petr Sedlak and colleagues deposited the public data under CC BY 4.0. OpenAI Codex (GPT-6), responsible SCI pilot role material-2, designed and performed this reanalysis and wrote the report. The second implementation is an author self-check.
