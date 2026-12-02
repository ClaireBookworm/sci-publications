# The crystalline phase weights after five minutes of Cs–Pb–Br milling require a 16.8 wt% CsBr-equivalent correction to match the feed

Baek et al. milled CsBr and PbBr₂ at a 4:1 molar ratio to form Cs₄PbBr₆. At five minutes, their reported weights of two precursors and two products imply 2.487 Cs atoms per Pb atom. Even after assigning all unreported weight to CsBr and allowing errors in every phase and the feed, at least **16.81 wt% extra CsBr** in the corrected inventory is needed to recover the feed ratio. At ten minutes the lower bound is 12.15 wt%. By 90 minutes the central correction is only 0.22 wt%. The early discrepancy limits how directly these refined weights can be used to estimate reaction rates. It does not identify a missing phase. [Primary paper and numerical source data](https://doi.org/10.1038/s41467-022-31924-x)

## How the bound works

Each gram of a listed phase contributes known moles of Cs and Pb. For a nominal feed ratio r, the balance is the sum of Cs moles minus r times Pb moles. It is zero for a representative closed inventory. If Cs is short by d moles per initial gram, adding d moles of CsBr restores closure. If Cs is in excess by d, adding d/r moles of PbBr₂ restores closure. For these CsBr–PbBr₂ compounds, the pure corrective salt gives the greatest correction per gram. A required added mass m per initial gram is reported as 100m/(1+m) wt% of the corrected inventory. This is an equivalent mass under the two-salt model. A selective loss, biased sampling or inaccurate refined weights can give the same discrepancy.

We analyzed the complete ten-time milling series as one protocol. The mass fractions came from the numerical worksheet for Figure 4b. At each time we let any unlisted fraction have the most favorable composition between the two salts. For the stress test, each listed phase can change by two absolute weight percentage points, and the feed ratio by 2% relative. If changing a phase leaves more mass unassigned, that mass can also take the most favorable composition. These are deterministic allowances. They give no batch confidence interval. At 5 min, doubling both allowances still requires 6.51 wt% extra salt. Two row totals exceed unity by 0.00001 from rounding and were rescaled to unity.

## Test in a separate publication

Elattar et al. give the salts charged and the weights of three refined phases for four preparations. The table shows the extra salt needed to connect those two measurements. At the feed extremes, even doubled allowances leave 37.97 wt% PbBr₂-equivalent for X2 and 26.89 wt% CsBr-equivalent for X4. The main paper describes powders ground for 15 min. Supplementary Figure S2 calls the refined specimens drop-casted. Selective transfer during specimen preparation therefore remains a live explanation. A second reserved work used solution injection and purification. Neither work establishes independent replication on unwashed dry-milled powder. [Elattar et al., Tables 1–2 and supplement](https://doi.org/10.1039/d4ra07369j) · [Tenailleau et al., Methods](https://doi.org/10.1039/c8na00122g)

| Preparation | Cs/Pb feed | Cs/Pb from listed phases | Corrective salt | Central minimum (wt%) | Minimum with allowances (wt%) |
|---|---:|---:|---|---:|---:|
| X1 | 1 | 1.127 | PbBr₂ | 7.12 | 0 |
| X2 | 0.5 | 1.252 | PbBr₂ | 46.58 | 42.20 |
| X3 | 3 | 2.765 | CsBr | 4.98 | 0 |
| X4 | 4 | 1.778 | CsBr | 38.81 | 33.31 |

## Can a fixed diffraction bias explain the reversal?

From X3 to X4 the feed becomes richer in Cs, while the three listed phases together become poorer in Cs. Give each phase an arbitrary positive response correction shared between samples. Order the phases by their Cs/Pb ratios of 0.5, 1 and 4. Under the two-point weight allowances the X4/X3 weight ratios in that order lie in **2.646–5.119**, **0.975–1.650** and **0.653–0.740**. Multiplying by each phase's Pb content per gram and its shared correction preserves those ratios. The corrected bulk Cs/Pb is a Pb-weighted mean of the three phase ratios. Moving from X3 to X4 multiplies its weights by a strictly decreasing sequence, so the mean must fall. A shared calibration of the three phase weights cannot fix the reversal. Sample-dependent bias, missing material and specimen selection can. This challenge was developed after reading the tables. Independent ratio bands first touch at 3.72 percentage points of allowed weight error.

## Physical test

Take split aliquots from replicate 4:1 jars at 5, 10 and 90 min. Measure bulk elemental Cs/Pb and diffraction with an internal mass standard on matched aliquots. A bulk aliquot near 4:1 together with a low ratio from diffraction would localize the discrepancy to the crystalline inventory or its refinement. A low ratio in both, with Cs enrichment in powder retained elsewhere in the jar, would instead support selective sampling. The archived series has no variance estimate from such replicate jars.

## Reproduction

The numerical analysis uses Python 3 and its standard library. From the package directory run the following commands. The inputs use about 14 MB on disk. The largest measured rerun process used less than 16 MiB. The optional plot uses base R.

```sh
sh files/fetch-all.sh inputs
sh files/reproduce.sh inputs rerun
Rscript --vanilla files/plot.R rerun/results.csv rerun/balance.png
```

The source versions, licenses, input hashes, registrations, per-row bounds and author checks are in files/. The 10 wt% salt-omission controls recover 10 wt% in both directions. All comparisons use reported phase weights. The paper-level search, study selection, analysis and writing were performed by an AI agent, OpenAI Codex, responsible pilot role material-1.
