# Four chlorides per cobalt cannot give a 90% four-chloride reference at 3 mM in a published ionic-liquid model

A spectrum used to identify a precursor needs a known reference composition. We asked whether charging four moles of chloride per mole of cobalt gives 90% of the cobalt in the four-chloride complex, CoCl₄²⁻. In the dry ionic liquid [C₄mim][Tf₂N] at 298.15 K, the central constants of Sanadar et al. predict **59.0%** for their initially 3 mM optical recipe at that charge. The 90% target is impossible at four equivalents throughout a sensitivity range covering one reported standard deviation in each log formation constant, even if analytical cobalt stays at 3 mM. The published optical series ended earlier, at 2.82 equivalents. Four equivalents and 90% are our design choices. [Primary study](https://doi.org/10.1016/j.molliq.2025.128162)

## How much chloride does the reference need?

The analytical cobalt concentration falls as cobalt-free titrant enters the cell. The stock must supply both bound and free chloride. The table gives calculated fractions of cobalt for the two published recipes, assuming additive volumes and the central fit.

| Initial cobalt | Chloride stock | Reported final Cl/Co | CoCl₄ at that endpoint | CoCl₄ at 4:1 | Added volume for 90%, as fraction of initial volume |
|---|---:|---:|---:|---:|---:|
| 3 mM, optical | 33 mM | 2.82 | 13.3% | 59.0% | 0.636 |
| 15 mM, calorimetry | 186 mM | 4.09 | 82.6% | 79.2% | 0.356 |

The central fit requires 5.681 mM **free** chloride for 90%. Vary the four log constants within the sensitivity box and this threshold ranges from 0.623 to 59.607 mM. At the weak-binding corner, adding the 33 mM optical stock in unlimited volume can approach only 83.26% CoCl₄. Changing only the last log constant from 20 to 19 already puts the required free concentration at 55.63 mM. At the favorable corner, the 15 mM calorimeter charge reaches 93.1% at four equivalents. The cobalt concentration therefore matters when interpreting the same analytical ratio.

To retain at least half of the starting cobalt concentration, one can add at most one initial volume of stock. Starting from 3 mM cobalt, a stock of **131 mM** suffices throughout the box. At 15 mM cobalt the sufficient stock is **178 mM**. At the weak-binding corner, 130 and 177 mM respectively both fall short. The published 186 mM stock passes this design test if enough volume can be added. The source used a 250 µL syringe with a 750 µL initial charge. The difficult corner requires about 701 µL of stock, beyond one syringe fill. A separately prepared reference avoids this capacity limit.

## Derivation and check over all constants

Let x be free chloride in mol/L. The species with j chlorides has weight βⱼxʲ for j from 0 to 4, with β₀ = 1. Divide each weight by their sum to get pⱼ. Let n be the mean number of bound chlorides per cobalt. Table 3 gives log₁₀βⱼ of 6.68 ± 0.04, 12.92 ± 0.06, 16.79 ± 0.03 and 20 ± 1. Treat these as conditional concentration constants. The paper fixed the first three when fitting the fourth. The rectangular sensitivity range allows all combinations and has no assigned probability.

At four equivalents, ligand balance gives x = C(4 − n) for final cobalt concentration C. Suppose p₄ ≥ 0.90. Then p₄/p₃ ≥ 9, so x ≥ 9β₃/β₄ ≥ 0.517895 mM. At that lower bound on x, bound the ratios p₂/p₃, p₁/p₃ and p₀/p₃ from above by using the largest numerator constants and smallest β₃. Since the first four states together carry at most 0.10 of all cobalt,

    4 − n ≤ 0.10 × (1 + p₂/p₃ + 2p₁/p₃ + 3p₀/p₃).

For C ≤ 3 mM this gives x ≤ 0.396340 mM. The two conditions on free chloride cannot both hold. This proof covers the entire sensitivity range and also covers the constant-cobalt reading of the optical methods.

For the stock thresholds, p₄ increases with x. At a given x, decreasing β₄ and increasing each other β lowers p₄. These monotonic relations give the two bounding free chloride concentrations without sampling the parameter space. For stock S, initial cobalt C₀ and volume ratio v = Vadded/Vinitial, mass balance at the target is

    v(S − x) = x + C₀ n.

Hence S must exceed x to reach the target at finite volume. At v = 1 the stock requirement is 2x + C₀n. At 90%, n ≤ 3.9, giving sufficient concentrations 130.914 and 177.714 mM rounded upward. A separate decimal polynomial solver checks the fractions on either side of both stock boundaries.

## Check against the measured heat

We compared the model with **all 25 measured cumulative heat markers** in Figure 8b. For each addition we multiplied the initial 11.25 µmol of cobalt by the population-weighted overall formation enthalpy from Table 3. No heat scale or offset was fitted. At fixed first three constants, root-mean-square discrepancies were 0.0343, 0.0281 and 0.0284 J for log₁₀β₄ of 19, 20 and 21. Even at 20, at least one point missed by 0.0094 J after allowing ±0.05 in ratio, ±0.022 J in chart reading and the reported one-standard-deviation enthalpy shifts. These are repeated additions to one calorimeter charge. The central fit reproduces the plotted terminal-species curve but has measurable error against the actual heat. The weak-binding limit is a design stress, and the native joint errors would be needed to assign it a probability.

## Scope and next test

This calculation addresses a reference for a precursor readout. It uses one published equilibrium fit at 298.15 K. It gives no measured fraction for a new preparation, and no phase or rate assignment for a solid. Changes in water, ion pairing, concentration-dependent activities or additional cobalt species can change the thresholds. The source spectra and heats both entered the formation-constant fit, so neither provides independent confirmation.

Prepare separate dry 3 mM cobalt charges. Measure the total cobalt, chloride and water in each preparation. A 4:1 charge tests the bound directly. A second charge with an equal volume of 131 mM chloride stock tests the concentration-preserving reference design. An independently calibrated coordination assay capable of resolving the four-chloride population from lower species is required. A measured lower limit above 90% in the first charge, or an upper limit below 90% in the second, would rule out at least one of the model, inventory or parameter-range assumptions.

Data access, digitization and exact commands are in `files/source.md`. Run `sh files/run.sh` for the complete calculation, independent numeric checks and heat residuals. The discovery choice and design were recorded before scoring. The heat-curve challenge followed the initial result. AI research and writing by OpenAI Codex, responsible pilot role SCI material-1.
