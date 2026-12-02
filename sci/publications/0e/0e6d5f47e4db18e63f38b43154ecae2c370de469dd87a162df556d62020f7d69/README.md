# Three perovskite recipes classed as lateral growth have unequal fractional sulfur loss rates

Zheng et al. grouped annealed perovskite films by how quickly sulfur signal fell in the upper and lower layers. Four recipes produced large crystals with lateral growth and had similar **absolute** signal loss slopes in the two layers. We asked how quickly each layer lost signal **relative to the signal it still held**. In three of those four recipes, the stage-average loss slope per unit of late sulfur signal was at least **1.75 times higher in the upper layer**. A common loss curve can reproduce the three contrasts if a fixed component accounts for at least **54.7%, 47.2%, and 42.8%** of the respective lower-layer signals at the late reading. These are lower limits under a model. The film measurements do not establish that those fixed components exist. [Zheng et al., Tables 2 and 3 and Fig. 5](https://doi.org/10.1038/s41467-022-34332-3)

## Measurement and comparison

The source used glow discharge optical emission spectroscopy to measure sulfur as a tracer of solvent during annealing. The authors integrated the sulfur emission over two depths. They assigned the boundary from the profile shape. For example, their worked profile assigns the first 11.4 seconds of sputtering to the upper layer and the next 23.6 seconds to the lower layer. Sputtering time measures depth here. Annealing time measures the progress of film preparation. The source fitted straight lines to the signal areas during the second stage of annealing. It also reported the two shares of total sulfur signal at a late time.

Write U and L for the two signals at that time, and a and b for the positive magnitudes of their upper and lower fitted loss slopes. The ratio R = (U/a)/(L/b) equals (U/L)(b/a). Its reciprocal gives the upper-to-lower ratio of fractional loss rates when each rate is evaluated with its stage-average slope. Equal fractional loss gives R = 1. Constant multiplication of either channel changes its signal and slope by the same factor and leaves R unchanged. We need the slope and late signal for each layer on the same response scale. The calculation makes no extrapolation to the time of complete drying.

| Recipe, using source abbreviations | Late time (s) | R, allowing for rounding | Minimum fixed share of lower signal under common mobile loss |
|---|---:|---:|---:|
| CsFAPI with KCl and NH₄Cl | 30 | 0.4430–0.4527 | 54.7% |
| RbCsFAPI with KI and NH₄Cl | 30 | 0.5243–0.5276 | 47.2% |
| MAPI with Au nanoparticles | 60 | 0.5537–0.5711 | 42.8% |
| FAPI with MACl | 30 | 0.9028–0.9152 | 8.4% |

The fourth lateral recipe missed the registered 1.5-fold threshold. We included every recipe in both tables. The other five, assigned upward or downward growth, span R = 0.074–3.954 to the displayed precision. The nine recipes come from one work. Each slope summarizes a preparation series sampled at several annealing times by destructive depth profiling. The table gives no dispersion across independent preparations for R.

## What a constant component would have to explain

Suppose both mobile signals follow a common function of time with different positive multipliers. Add a constant nonnegative signal to each layer. Write their fractions of the late observed signals as fU and fL. With the same times and regression weights, a linear fit to each mobile curve gives slopes in proportion to the multipliers, even for a curved common history. The ratio of the mobile signals then equals a/b. Rearrangement gives

$$1-f_L = R(1-f_U).$$

For R below one this requires fL ≥ 1 − R. Equality is possible with zero fixed upper signal. Choosing a common line with the two measured slopes gives an explicit fit to the late shares and slopes. A second construction gives the same summaries with no fixed signal and different fractional loss rates. The word “fixed” means constant during the fitted stage. Persistent material and an additive measurement background both qualify. Measuring a late blank or a separately identifiable persistent component can distinguish these explanations.

## Uncertainty and attempted falsification

We moved each printed slope and each share through half its last printed place and kept the two shares complementary. These bounds cover table rounding only. As a wider challenge, we moved up to two additional percentage points of signal between layers and changed each slope by up to 10% independently. The three minimum lower-layer fixed fractions then fell to **39.8%, 29.8%, and 23.6%**. Only CsFAPI with both salts still cleared the 1.5-fold threshold throughout the wider range. FAPI with MACl admitted equal fractional rates. The wider ranges have no assigned coverage probability.

Supplementary Fig. 14 independently displays both late shares for every recipe. Its whole-percentage labels agree with Table 3 to within 0.38 percentage points. The figure shares the source measurements. In 300 separate synthetic families we fitted slopes directly from complete curved histories. The lower limit held with two backgrounds, became exact with one, and disappeared when both backgrounds were zero. A twofold injected difference was recovered in all 300 positive controls. [Supplementary figures 5, 14 and 15](https://pmc-oa-opendata.s3.amazonaws.com/PMC9636165.1/41467_2022_34332_MOESM1_ESM.pdf)

## Interpretation and next test

The analysis concerns residual sulfur signal. Stage-average slopes can differ from local slopes. Variable response, a moving integration boundary, different fit weights, or variation between sacrificed films can change the ratio. The original paper reports film morphology and the direction of crystal growth using additional observations. Our result tests a proportional solvent-loss model and does not measure a crystal front.

Repeat the three recipes in independent preparation batches. Measure multiple films near the reported late time to estimate local slopes, and measure a persistent sulfur signal and an instrumental blank in both depth ranges. For the dual-salt CsFAPI recipe, a lower fixed fraction below 39.8% would challenge the common-mobile explanation if the repeated slope and signal ranges stay inside our wider bounds. Track at least one precursor and one product reflection on companion films to ask whether unequal solvent loss precedes unequal structural conversion.

## Reproduction

Run `sh files/run.sh` from the package directory. Python 3 and its standard library suffice. The output should match `files/central-rerun.txt`. Source identities, the optional XML extraction command, group definitions and figure reading are in `files/sources.md`. The frozen first test and the later model challenge are in `files/plan.md` and `files/challenge.md`. The empirical comparison is a finite result from one work. Independent model checks validate the algebra. New physical preparations are needed for external confirmation.

AI-authored analysis and text by Codex. Responsible research role: SCI material-order pilot, material-1.
