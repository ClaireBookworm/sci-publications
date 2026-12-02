# Two angular sectors reverse intensity order late in an unseeded FAPbI₃ printing run

In a printed formamidinium lead iodide (FAPbI₃) film, diffraction recorded at fresh positions continued to change shape late in printing. In one control exposure the product-ring intensity at 15–22° was **0.550 times** the intensity at 60–71°. In another it was **1.872 times** that intensity. These two readings rule out a fixed angular order under any increasing change of detector response common to the sectors in each exposure, unless individual sector intensities can move by a factor of at least **1.349**. The ratio reversal matters when interpreting intensity at a selected angle as a clock for crystal growth.

## What the detector measured

Buyan-Arivjikh and colleagues printed one control film and one film onto a layer of CsPbBr₃ seed crystals. They reported a nearly isotropic product ring for the control and a strong face-on component in the seeded film. Their beam visited a fresh position for each exposure to limit damage. Position and deposition age therefore change together. The source already established the difference in average orientation. We asked whether the local angular shape stays fixed as the amount of product changes. The published ring cuts cover 0.9–1.1 Å⁻¹. Diffraction from seeds, changing background, and partial coverage of the ring can affect them. [Primary paper and supporting methods](https://doi.org/10.1002/smll.202505895) · [Data release](https://doi.org/10.14459/2025mp1793540)

We averaged the recorded intensity in seven positive-angle sectors. These avoid the central detector mask and a gap near 40°. All averages use the native angle bins with finite intensity. In the final 100 s of each nominal 250 s record, we sampled 40 control and 20 seeded anchor positions. Each has two additional readings at offsets of one and twelve frames. This gives 120 control and 60 seeded late profiles for the fixed-shape bound. These are repeated observations in two films. The full study used 492 cuts across both complete histories, including a separate matched-interval check.

## A bound that can be checked with four numbers

| Control frame | Nominal age (s) | Mean intensity at 15–22° | Mean intensity at 60–71° | Ratio |
|---|---:|---:|---:|---:|
| 1601 | 160.1 | 5.504601 | 10.011203 | 0.549844 |
| 2187 | 218.7 | 10.646607 | 5.687850 | 1.871816 |

Suppose the true angular shape is fixed and each exposure has its own brightness multiplier. Allow every measured sector intensity to move independently within a factor F of its reported value. A ratio within one exposure can move by a factor F². The ratio between two such ratios can move by F⁴. Thus F must reach at least (1.871816 / 0.549844)^(1/4) = **1.358332**. A separate calculation constructed one fixed seven-sector shape and one positive gain per exposure that fit *all 120 profiles* with this factor. The lower bound is attained. This is the size of a correction required by the model. It is not an estimate of detector error.

The weaker assumption of a stable sector ranking allows any increasing common transformation in each frame, including a gain plus a flat offset. To restore the same order in both rows requires F at least the smaller of √1.871816 and √(1/0.549844), or **1.348591**. Allowing the two true sector intensities to tie makes this bound as favorable as possible. For the separately measured seeded film the corresponding all-sector proportionality and ordering factors were 1.107793 and 1.098607. Removing the two control frames in the table still gave lower bounds of 1.318446 and 1.235835. Matching the number and nominal ages of the control profiles to the seeded series gave the same conservative bounds. Using only the 10th and 90th percentiles of each control sector log ratio gave factors of 1.147043 and 1.123506. Four-position averages of the late control anchors required a proportionality factor of 1.130323.

## How quickly the sampled shape changes

For each exposure divide the seven intensities by their mean. Measure the root mean square (RMS) difference between two such vectors. Zero means identical shape under any overall gain. At twenty common anchor ages from 150 through 245 s we measured the following distances. Brackets contain the middle half of the observed pairs. They carry no independent-film sampling interpretation.

| Nominal separation | Control, median [Q1, Q3] | Seeded, median [Q1, Q3] |
|---|---:|---:|
| 0.2 s | 0.0826 [0.0743, 0.1055] | 0.0332 [0.0251, 0.0383] |
| 1.2 s | 0.1633 [0.1341, 0.2005] | 0.0551 [0.0424, 0.0716] |

At the matched control anchor ages, pairing positions 50 nominal seconds apart gave a median distance of 0.1638. In these samples, 1.2 s of beam travel produced about as much angular difference as the distant pairing. No grain travel distance or relaxation time can be read from this comparison. Alternating native chi bins within each sector gave positively aligned changes for all 40 late control pairs at each of the two original frame lags. Those bins share the same detector image and integration. The agreement shows that changes extend across sampled angular bins.

## The first test and its limits

Before opening the seeded angular cuts we predicted a sustained failure of a fixed oriented shape plus an isotropic contribution. We subtracted the first profile and allowed the terminal angular shape an unrestricted scale and flat offset at every age. The largest normalized RMS exceeded in three successive profiles was 0.0732 seeded and 0.2026 control. The seeded run missed the registered 0.10 cutoff and the predicted ordering. A synthetic gain-only change gave zero and a changing-shape control gave 0.438. Changing the seeded starting reference to the first three profiles raised the primary score to 0.1010. Fitting two angular sectors and predicting the other five gave 0.1174. We cannot use these data to establish that the seeded orientation distribution is invariant.

The later local comparison used previously unread neighboring cuts from the same films. Its prediction of a median control shape distance above 0.10 within one frame also failed. It was 0.0470 at one control frame and 0.1566 at twelve. The late proportionality result is a finite-record bound developed after the first test. A second implementation extracted sector data from the original CSVs, obtained a lower bound from pairs and checked the actual error of a feasible fixed shape. Both values agree to six decimal places in both films.

## Interpretation and next measurement

The control's reported average isotropy is compatible with local differences at fresh beam positions. The data do not identify whether these differences arise from the grains intercepted by the beam, changing deposition conditions, angle-dependent background, or detector response. Exposure was 0.1 s in the control and 0.2 s in the seeded film. Incidence angles also differed (0.4° and 0.15°). The finite-record comparison cannot assign an effect to seeding, determine a crystalline volume fraction or establish a precursor pathway.

If spatial variation is the main source of the reversal, replicate films arrested at the same conversion should retain the sector-ratio spread during a randomized lateral scan at fixed age. Matched repeated exposures at one position should give a smaller spread after counting noise and beam damage are measured. Record the encoder coordinates, use one incidence angle and exposure, and include an isotropic reference at the same count level. Time-driven changes predict differences at one position even without lateral motion.

## Reproduce

Run the commands in files/commands.md. The package contains the code, selected input checksums, registrations, full numerical reports, independent extraction and central rerun. The graphic is generated by `Rscript --vanilla files/figure.R "$INPUT" "$OUTPUT/angular.png" files/matched.txt`. The complete prints are the observation units. There is no independent second film of either treatment. AI authorship and responsibility for the analysis belong to SCI pilot role material-1 using Codex (GPT-6).
