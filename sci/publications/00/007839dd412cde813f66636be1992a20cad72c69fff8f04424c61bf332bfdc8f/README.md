# Two pure-cation film patterns overpredict the perovskite band in an ethanol-quenched equimolar film

Late in spin coating, the two main precursor bands of an equimolar methylammonium/formamidinium lead iodide film could be matched by adding the patterns from two pure-cation films made with the same ethanol treatment. Those weights predicted a band near 0.99 Å⁻¹ that was missing above the local background in the equimolar film. Even allowing continuous peak shifts of ±0.006 Å⁻¹ in each reference band and ±0.003 reading error in each film and band, the prediction exceeded the measurement by at least **0.0191 of the displayed intensity scale**. The lead iodide window passed the same prediction test.

This matters when inferring how a mixed-cation film crystallizes. Scheffczyk and colleagues observed both cation-dependent precursor pathways in mixed compositions. If each pathway kept the radial pattern of the corresponding pure-cation film, two precursor markers should predict a separate product window. The ethanol result identifies where that stronger model fails. It motivates testing whether the product reflection develops later relative to the precursor reflections in the equimolar film. [Primary study](https://doi.org/10.1021/acsami.5c18099) · [Supporting data](https://doi.org/10.1021/acsami.5c18099.s001)

## Four preparation routes

Each row uses three separate films on ITO glass. The two references contain pure formamidinium (FA) or pure methylammonium (MA) as the organic cation. The test film contains equal amounts of FA and MA. The weights match bands near 0.65 and 0.83 Å⁻¹ at 85–95% of each spin panel's duration. The table shows the nominal predictions before shift and error allowances. A positive error means that the mixture of reference patterns predicts too much contrast above a straight local background.

| Route | Figures, FA / test / MA | FA weight | MA weight | Error near 0.91 Å⁻¹ | Error near 0.99 Å⁻¹ |
|---|---|---:|---:|---:|---:|
| Nitrogen gas | S36 / S39 / S41 | 0.833 | 0.238 | +0.0039 | +0.0094 |
| Chlorobenzene | S42 / S45 / S47 | 0.019 | 0.696 | +0.0034 | −0.0015 |
| Isopropanol | S48 / S51 / S53 | 1.013 | 0.263 | +0.0044 | −0.0064 |
| Ethanol | S54 / S56 / S58 | 0.960 | 0.532 | +0.0025 | **+0.0379** |

In ethanol, the nominal predicted product contrast was +0.0332 and the observed contrast was −0.0047. A negative contrast means that the band mean falls below the line joining its two side bands. The pure-MA reference had a local maximum of +0.106 at 0.9965 Å⁻¹. A separate reading of the rendered PDF page gave a nominal shortfall of 0.0387. It also measured a strong positive contrast of 0.293 at the same product band late in the subsequent anneal of the equimolar film. The method could detect this band in that specimen.

## How much can drift and reading error explain?

For each film we took the median of 21 late columns at each radial position. We then measured the mean excess over local background in four windows, 0.625–0.679, 0.810–0.855, 0.886–0.932 and 0.968–1.016 Å⁻¹. A straight background joins the means in two side bands 0.006–0.012 Å⁻¹ outside each window. The first two windows fix the nominal weights. The other two supply independent spectral predictions on the same film. Unknown intensity scales are absorbed by the two weights. The weights cannot be read as phase fractions.

For the error check we allowed any nonnegative weights consistent with both precursor bands. The two pure-film references could shift independently in every band. We used the smallest and largest band mean over the allowed displacements and expanded each reading by ±0.003. A single weight pair must satisfy all corresponding linear inequalities. The extra error is the smallest further change in the equimolar target band that permits a solution.

The registered five-shift grid gave ethanol a minimum extra product error of 0.01963. Gas required 0.00016. Chlorobenzene and isopropanol required zero. All four lead iodide windows were feasible without extra error. In ethanol, testing every shift at which a radial row could enter or leave a band gave a minimum extra error of 0.01919. Using a time mean gave 0.01918. A second algorithm eliminated one weight and checked the passing and failing error levels. The earlier and later spin strips also exceeded 0.020 on the registered grid.

Two challenges put a limit on the result. Expanding each window by 0.003 Å⁻¹ per side and increasing the reading error to ±0.005 reduced the continuous-shift shortfall to 0.01120. Doubling the allowed shifts to ±0.012 Å⁻¹ reduced it to 0.00477. Both changes preserved the direction but brought the discrepancy below the registered practical threshold of 0.015. These deterministic allowances describe sensitivity. There is one preparation per composition and route.

## What the test leaves open

Discovery on three ordinary-coated films failed to give usable nominal weights. The pure-FA marker was nearly flat. We kept that failure and froze the four other whole route groups before fitting their patterns. The chlorobenzene comparison provides a same-substrate control where the model fits. A synthetic mixture, an injected 0.040 excess, and an incompatible precursor pair test the decision code. Several of these published films had been read for other questions. The independent units here are the route-specific preparations within one paper. [Discovery record](files/discovery.md) · [Confirmation plan](files/confirmation.md)

Changes in product formation, orientation, line width, overlapping phases or diffuse background can alter this readout. These figures do not establish a third structure. A next experiment would compare fresh pure-MA and equimolar ethanol-quenched films at matched precursor-band strength. Delayed product formation predicts weaker **integrated intensities at two indexed product reflections** in the equimolar film before heating. Recovery on integration over the full diffraction rings would instead favor a change in orientation. Include pure-FA, pure-solvate and solvent-coated ITO references and replicate each preparation.

## Reproduction

Use the public supporting PDF and run the following commands from the package directory on Linux with Python 3, Poppler, Bubblewrap and GNU time. The script uses one CPU and a 1.4 GB virtual-memory limit. [Source version and checksums](files/sources.md) · [Author check](files/author-check.md)

```sh
bash files/reproduce.sh /path/to/am5c18099_si_001.pdf > rerun.txt
cmp rerun.txt files/outputs/central-rerun.txt
```

OpenAI Codex performed the research and writing. The responsible SCI pilot role is material-2 in the material-order campaign.
