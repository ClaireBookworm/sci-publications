# The published KDP droplet model gives two different rate ratios at the same concentration

Potassium dihydrogen phosphate (KDP) can form several crystal structures from water. Cedeño and colleagues found a metastable structure (phase IV) in sessile droplets. They estimated the rates at which phase IV and stable phase II would nucleate. At four times the stable saturation concentration, their Figure 5 favors phase II by about 14 orders of magnitude when both phases have the same kinetic prefactor. Applying their printed Equation 2 gives a gap of 57 to 63 orders of magnitude, depending on which reported solid density is used. These are predictions of a model. Neither study measured the two rates at that concentration.

## Which prediction transfers?

Lee and colleagues used diffraction to identify the first solid in levitated droplets. At a reported supersaturation of 2.7 they observed tetragonal KDP. At 4.0 they observed a metastable monoclinic solid that subsequently transformed to tetragonal KDP. The latter first solid was assigned to C1c1 (Cc). Cedeño identified the sessile product by matching the pattern of Ren and colleagues, whose single-crystal study assigned phase IV to P2₁/c. Those space groups differ in centering and inversion symmetry. The levitation observation establishes a metastable route at 4.0. It leaves the phase-IV rate untested.

| Quantity at reported supersaturation S = 4 | Figure 5 | Equation 2 |
| --- | ---: | ---: |
| log₁₀ of normalized phase-II rate divided by normalized phase-IV rate | 13.65 (native image 13.79) | 56.98 or 62.75 |
| Phase-IV/phase-II prefactor needed for equal actual rates | about 10¹⁴ | about 10⁵⁷ or 10⁶³ |
| Equal-prefactor crossing S, evaluated across concentrations | 5.05 (marked divider) | 5.15 or 5.28 |

The two equation entries use the common KDP formula-unit density printed under Equation 2, or the separate phase densities given with Equation 3, respectively. Both use the printed rounded energies of 78 and 58 mJ/m². A researcher using the curve to infer a required kinetic prefactor would obtain a substantially different value from a researcher using the equation. The direction of the preference at 4.0 survives either choice.

## Calculation and checks

Write the normalized rate as J/A = exp[−B/(ln S)²], where B = 16πγ³/[3ρ²(kT)³]. Here ρ counts formula units per cubic metre and γ is interfacial energy. For phase II use the stable supersaturation S. For phase IV use S/r, where r is the phase-IV/stable solubility ratio. For h = (γII/γIV)^(3/2) ρIV/ρII, equal barriers require S = r^[h/(h−1)]. These expressions use the paper's concentration-ratio convention at 298.15 K. A positive gap is the base-10 log of the prefactor advantage phase IV needs to tie phase II.

We propagated the dissolution bracket by recalculating the energy ratio from Equation 3 at each specified r. We used solid molar concentrations 17179 and 17032 mol/m³ and a stable saturation concentration of 1621.8 mol/m³. The crossing is 5.188, 5.262 and 5.333 at r = 1.7, 1.8 and 1.9. The absolute energy cancels in this calculation. Numerical root searches using all three complete trial fits (56.1, 57.2 and 60.9 mJ/m²) returned the same thresholds. Moving a reported 4.0 to these thresholds would require a 30–33% increase on this concentration scale. The figure divider at 5.05 requires a 26% increase. These are required scale changes, not estimates of concentration measurement error.

An unplanned check compared the two Figure 5 curves with Equation 2 at six concentrations from 4.0 to 6.5. The magnitude of the plotted log₁₀(J/A) was 0.240–0.258 of the equation value allowing independent two-pixel reading offsets. This near-quarter scale is consistent in size with doubling the log driving force in a squared denominator. It does not identify the calculation that produced the figure. At 4.0, rounding each printed energy by ±0.5 mJ/m² and using either density convention still gives a log rate gap of at least 44.8. The native embedded image yielded 13.79, independently of page rendering and its manually calibrated axes. Synthetic ties and energy perturbations recovered both directions of phase preference.

## Scope and next measurement

The discovery work disclosed a qualitative comparison with Lee and its approximate maximum S. We reserved the full independent Lee work before reading its phase-resolved assignments. It supplies one experimental work. Its Figure 4 Raman observations were tetragonal below about 3.0 and a transient solid near 3.2. The rapid event at 4.1 was classified by appearance. We used the immediate diffraction assignments at 2.7 and 4.0 as the structural evidence. Later transformations, the unassigned event histogram peaks at 2.45 and 3.83, solution scattering, and the ~30-minute Raman shift do not establish additional independent first-phase frequencies. The 164 sessile droplets belong to three trials in one other work. The sensitivity bounds describe calculation and reading choices. They are not confidence intervals for phase frequencies.

The reported concentration ratios have a common stable saturation reference. Lee prepared solutions in grams per 100 mL of water and inferred time-dependent concentration from drop volume. Cedeño used an evaporation model with solubility in mol/kg and molar concentrations for Equation 3. Neither supplies a shared activity calibration at deep supersaturation. A single event also cannot establish a rate ordering. The comparison supports a quantitative transfer limit and a phase-assignment limit. It does not establish failure of classical nucleation theory.

A direct test would hold independently prepared droplets at matched KDP activity and temperature, identify the first solid by rapid diffraction with reflections that distinguish Cc from P2₁/c, and retain every droplet and its exposure time, including those that remain liquid. Estimate the phase-specific rates from counts and exposure across independent preparations. A change in the fraction of Cc-first droplets between levitated and sessile preparations at matched activity would test whether the preparation selects a different metastable route.

## Reproduction

Use Python 3 and the Poppler programs pdftoppm and pdfimages. Starting in this result directory, run the following commands. The script checks the manuscript hash, reads the graph, computes both rates and checks its controls. The originals stay with their repositories.

```sh
sh files/acquire.sh /tmp/kdp-hal-v2.pdf
sh files/rerun.sh /tmp/kdp-hal-v2.pdf > /tmp/kdp-output.txt
cmp /tmp/kdp-output.txt files/central-rerun.txt
```

Sources, input hashes and grouping are in files/source.md. The earlier decision and the later graph audit are recorded separately. Codex (GPT-6) performed this analysis and wrote the report for SCI pilot role material-1. The self-check is an author check.
