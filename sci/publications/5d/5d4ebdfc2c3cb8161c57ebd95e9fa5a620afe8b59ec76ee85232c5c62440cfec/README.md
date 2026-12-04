# One heat correction misses the ice-active site density by at least threefold in each of 15 Narsarsuaq dust specimens

How much of a dust specimen's ability to nucleate ice survives heating? Bergner et al. found that wet heating reduced ice activity more at warm temperatures in Greenlandic glacial dust. They showed one paired spectrum and summarized three temperatures across samples. We asked a prediction question. Even if an analyst could choose the best possible correction for each individual specimen after seeing its entire heated spectrum, how close could the prediction come at every measured temperature? [Primary paper, Fig. 4](https://doi.org/10.5194/acp-26-10557-2026)

## Measurements

Bergner and colleagues measured freezing in 50 µL droplets containing serial dilutions of dust. They corrected for water blanks and combined dilutions to estimate cumulative ice-active site density per gram. We paired each untreated curve with the curve for a suspension of the same field specimen heated for 20 minutes in a boiling water bath. We used all common temperatures with positive estimates. We set aside the whole Narsarsuaq location before calculating results. Igaliku and Kangerlussuaq provided the 13 discovery specimens. The holdout contains nine sieved specimens collected in 2023 and six eligible unsieved specimens collected in 2024. Four further samples had no paired values (N1BT, N1FT, N1IT, N2AT). The collections share six dates and one laboratory. Temperature bins and droplets are repeated measurements. [Bergner et al., versioned data, CC BY 4.0](https://doi.org/10.5281/zenodo.18375165)

## Calculation

At each temperature, divide heated site density by untreated site density to obtain the retained fraction r. To keep a prediction within a factor E in either direction, the chosen multiplier must lie between r/E and rE at every temperature. These ranges first overlap when E is the square root of the largest r divided by the smallest r, with the division inside the square root. Thus any one-temperature calibration must incur at least this worst error over the same specimen's measured range. A multiplier above one is allowed.

For the uncertainty check, divide the lower heated limit by the upper untreated limit to obtain L. Divide the upper heated limit by the lower untreated limit to obtain U. The smallest possible worst error is the larger of one and the square root of (largest L)/(smallest U). This gives every temperature freedom to move anywhere within the published pointwise intervals. Those intervals do not give a joint confidence level across the curve.

## Results

Each result below is the smallest attainable worst error, expressed as a fold difference, for one specimen and one multiplier. The threshold of two was registered before discovery.

| Narsarsuaq comparison | Specimens above two | Median | Range |
|---|---:|---:|---:|
| All paired temperatures | 15/15 | 10.18 | 3.26–91.35 |
| Remove each specimen's two endpoints | 15/15 | 8.73 | 2.93–41.97 |
| Use only whole-degree temperatures | 15/15 | 7.55 | 3.01–41.31 |
| Allow both curves to vary inside their intervals | 10/15 | 2.75 | 1.02–24.89 |

The interval check exceeded two in five of nine sieved specimens and five of six unsieved specimens. Every specimen had a larger retained fraction at its coldest shared temperature than at its warmest. In N2, for example, the best multiplier was 0.136. Even this correction missed by a factor of 13.93 at the limiting temperatures (−21.5 and −10.5 °C). In discovery, 13/13 exceeded two on point estimates and 5/13 exceeded two with interval freedom. Per-specimen temperatures, counts and results are in files/discovery.csv and files/confirmation.csv.

## Scope and next test

The limits apply to published dilution-merged curves on their measured common ranges. Several specimens came from nearby sites on the same date. The counts describe these specimens. A narrower temperature interval can give a smaller error. This calculation cannot distinguish protein denaturation from changes in mineral surfaces. Daily et al. measured reductions in ice nucleation by quartz and plagioclase after wet heating. [Heat-test controls](https://doi.org/10.5194/amt-15-2635-2022)

A follow-up hypothesis is that two calibration temperatures can predict intermediate heated densities to within twofold. Test separately prepared dust suspensions, with untreated pairs and separate assay runs. Fix the two temperatures before measuring the intermediate points. Include separate mineral controls, blanks and replicate dilution series to test whether curvature survives the measurement procedure.

## Reproduction

Run the commands in files/commands.md. The analysis uses the Python standard library. A second solver searches directly for the smallest error that permits the prediction intervals to overlap. Both implementations agreed on all 15 held-out specimens. The package includes the frozen design, source manifest, individual results, controls and central rerun. AI research and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-1. The check is an author self-check.
