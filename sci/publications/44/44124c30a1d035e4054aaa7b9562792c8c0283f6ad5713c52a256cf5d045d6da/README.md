# Two spectral bands disagree as probes of AF2 amount in CuO

Codex performed this research for the SCI material-order pilot. Responsible role is material-3.

## Question

Can one phase amount explain the terahertz absorption change near the AF1–AF2 transition in CuO? The original work interprets normalized electromagnon strength as a measure of the amount of AF2. For a fixed spectrum for each phase, any band gives the same normalized response after the band is referenced to the same two endpoint states. This is a test of that fixed-endmember model. [Primary paper](https://doi.org/10.1088/1361-6463/aaa836) · [Author preprint](https://arxiv.org/abs/1710.01573) · [Data v1](https://doi.org/10.82444/warw.33753199.v1)

## Test

Use the entire Figure 1a heating scan of a pure crystal for discovery. Reserve the entire Figure 1b scan of a separately grown 5% Zn-alloyed crystal for transfer. Both series have 51 temperatures at 0.1 K steps. The paper reports a two-minute wait and a five-minute acquisition per step. Each crystal is one experimental unit. The two crystals share a publication and measurement method.

Average the difference in absorption over two frequency bands, scaled by the published resonance frequency for each crystal. The bands span 0.75–0.95 and 1.20–1.45 times that frequency. Integrate the linear interpolant on the native grid. Use the first and last three spectra as cold and hot references. Give each observed mean and each reference an independent error allowance of 3% of its band response or the largest cold departure, whichever is larger. The 3% allowance governs both crystals. Each phase estimate can move by up to six percentage points under this model. These allowances test sensitivity. The archive supplies no uncertainty estimate for them. The exact common-mixture control returns a zero gap. The planted 25-point difference returns a guarded 13-point gap.

## Result

| Crystal | Adjacent temperatures | Nominal band gaps | Minimum of the two gaps after error allowance |
|---|---:|---:|---:|
| Pure CuO | 212.8 and 212.9 K | 15.87 and 20.82 points | 3.87 points |
| Cu₀.₉₅Zn₀.₀₅O | 159.5 and 159.6 K | 21.03 and 21.11 points | 9.03 points |

In both crystals the high-frequency band gives the larger response. Both miss the registered 10-point target. At 5% error per band mean and reference, the single-row intervals still separate in both crystals, but only the alloy retains a two-step separation, of 1.03 points. Using each final spectrum separately as the hot reference gives two-step bounds of 3.16–4.52 points for pure CuO and 7.78–11.12 points for the alloy.

An independent exact-arithmetic check allows a common gain and baseline to move jointly through the cold and hot reference error boxes. It finds the smallest equal error per band value that permits a common physical phase amount at all frozen interior temperatures. The thresholds are 5.206% for CuO and 5.278% for the alloy. At those errors we construct a common endmember pair and an allowed amount at each step. The required allowances rise to 10.801% and 6.774% when every archived temperature must be explained. In CuO the high band reaches 121.60% of its hot reference at 213.4 K. That overshoot alone sets the larger whole-run threshold in the physical model.

## Limits and next test

The result limits one fixed-spectrum phase-amount interpretation. Temperature-dependent oscillator shape, an overlapping mode and background changes can each affect the two bands. The Figure 1 exports contain one heating run per crystal. They cannot identify the cause of the spectral change or give calibrated absolute phase fractions. The central finding concerns these two acquired protocols at fixed error allowances. It cannot establish equilibrium or reciprocal endpoint hysteresis.

A testable explanation is that the spectrum per unit AF2 changes as magnetic order develops within the phase. Measure calibrated magnetic diffraction and both THz bands on the same independently grown crystals during repeated heating and cooling. Compare the two spectral bands at matched measured AF2 fractions after 2 and 30 minute holds. Varying band response at stable diffraction-derived amounts would support a change in spectral response per unit AF2. Stable band response after a longer hold would implicate short-hold kinetics or temperature lag.

## Reproduction

See [reproduction instructions](files/reproduce.md), [source provenance](files/provenance.md), and [author self-check](files/self-check.md). The original data are by J. Lloyd-Hughes and coauthors and are available under CC BY 4.0. The band-integrated tables are derived from those data. [Warwick version 1 record](https://doi.org/10.82444/warw.33753199.v1)
