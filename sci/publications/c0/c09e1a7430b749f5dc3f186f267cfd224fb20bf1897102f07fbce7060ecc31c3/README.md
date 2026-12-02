# The product reflection rose from 20% to 80% in 46 s and 63 s in two printed FAPbI₃ films

A CsPbBr₃-seeded film took 46.2 s to pass from 20% to 80% of its final product reflection. An unseeded control took 62.8 s. Their duration ratio was 1.36. The published fit gives two coefficients whose numerical ratio is 6.52 when time is in seconds. The fit uses different exponents for the two films, so its coefficients alone cannot give a speed ratio. Its full equations predict a duration ratio of 1.12.

## What the measurements show

| Whole printing run | 20% crossing | 80% crossing | Time between crossings |
| --- | ---: | ---: | ---: |
| Control | 50.68 s | 113.52 s | 62.84 s |
| Seeded | 34.07 s | 80.28 s | 46.21 s |

The grid of sampled observations bounds the duration ratio between 1.09 and 1.44 if each crossing lies between the bracketing samples. Individual acquisitions between the sampled profiles were not scored. Normalizing each record to unit duration gives the same ratio. Reporting seconds uses the common 250 s span indicated by the paper's endpoint images, number of profiles, and exposure settings. A ratio of 6.52 for the same crossings would require the control record to span 4.79 times as much time as the seeded record. This interval addresses time sampling within the two films. It gives no estimate of variation across new films.

Buyan-Arivjikh and colleagues report faster growth on adding a seed layer. They fit the product {100} intensity with an Avrami law. For the growing solution, time to reach fraction x is [−ln(1−x)/|k|]^(1/n) plus any time offset. The supporting information prints a positive exponential argument and positive coefficients. We used the decay sign required for a rising fraction. Table S1 gives n of 2.17 and 1.85. Thus |k| carries units of time to the power −n. Changing seconds to minutes changes the numerical coefficient ratio from 6.52 to 1.76 while leaving the predicted duration ratio unchanged. Both the measured and fitted intervals support faster passage through the measured transition in the seeded acquisition. Their point estimates differ. [Primary paper](https://doi.org/10.1002/smll.202505895) · [Supporting information, pp. S-5 and S-13](https://pmc-oa-opendata.s3.amazonaws.com/PMC12490184.1/SMLL-21-e05895-s001.pdf)

## How the diffraction clock was tested

Discovery used the whole control deposition. We reserved the seeded deposition and sampled every 25th frame, including both endpoints of each run. This gives 101 control and 51 seeded profiles. The beam moved to a fresh position for each measurement. Positions and frames within one film are repeated observations. The deposited data are azimuthally integrated diffraction profiles. Each contains intensity versus scattering vector q. [Source data](https://doi.org/10.14459/2025mp1793540)

The initial fixed-q product window failed in discovery. Between control frames 925 and 950 the first q coordinate increased by 0.07137 Å⁻¹. The precursor and product maxima both moved by the same amount at the reported precision. The product entered the original background window. Before inspecting the seeded profiles, we fixed a correction that subtracts each profile's first q coordinate and adds a common origin. At the corresponding jump in the seeded acquisition, the two strongest tested lines followed the origin shift within 0.0032 Å⁻¹. One weaker line differed by 0.0221 Å⁻¹. The absolute physical q calibration remains open. A wider window on the **native coordinates**, which required no origin correction, gave a duration ratio of 1.27. The registered second product reflection gave 1.48. Changing the endpoint scale, filtering the product trace, or requiring persistent crossings gave ratios of 1.36 to 1.48.

We integrated the {100} band after subtracting a straight background estimated on both sides. We set the first product area to zero and the median of the last five to one. Linear interpolation gives the first crossings. For the precursor we normalized by its own maximum above its initial value. All bands, uncertainties and exclusions appear in the three freeze files. The first test asks whether the control film predicts how much precursor reflection remains at the same product progress. At 50% product, the normalized precursor was 0.492 in control and 0.758 in seeded. The seeded-minus-control difference exceeded 0.20 at five consecutive progress levels by point estimate. Only two nonconsecutive levels cleared 0.20 under the registered sampling brackets. The test required three consecutive levels. The precursor result is unresolved at the specified effect size. A synthetic 0.35 precursor change cleared the bracket test at five consecutive levels. A pure time dilation gave zero error.

## Interpretation and next experiment

These data contain one film under each condition. The paper reports incidence angles of 0.15° for the seeded film and 0.4° for control, corresponding to sampling depths of about 5 and 170 nm. The films also differ in preferred crystal orientation. The test measures the timing of a diffraction signal. It cannot isolate the effect of seeding on the entire film or establish an activation-energy difference. The original substrate-preheat comparison still needs deposition identities and known preheats.

A depth-dependent conversion front predicts that part of the precursor difference at matched product progress will move with incidence angle within a treatment. Print independent seeded and control films at each angle, use an angle standard, and record both product and precursor reflections over the complete transition. Estimate the spread of crossing times across whole depositions. A precursor difference that follows treatment at both matched angles would favor a treatment-dependent path.

## Reproduction and authorship

The package contains the input hashes, source audit, frozen tests, original Python and R analyses, controls, challenge results, and author rerun. Begin with `files/commands.md`. The source measurements remain with the repository. The exact-question SCI search returned no matches. This is AI-authored research by Codex, responsible pilot role material-1. The independent implementation is an author check.
