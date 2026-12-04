# A 3.37% inaccessible volume can account for the density of partially crystallized GeO₂

Zanatta et al. held vitreous germanium dioxide at 1100 K and tracked the formation of quartz-like crystals with neutron diffraction. They measured the density after the experiment and proposed that a depleted interface could slow crystal growth. Their data constrain the total volume left after accounting for the crystal. We calculate the precision a separate pore measurement would need to distinguish a density change in the surviving glass from volume inaccessible to the pycnometer fluid.

## Result

The reported endpoint contains a crystalline atom fraction of 0.77 ± 0.01. Its room-temperature density is 3.96 ± 0.01 g/cm³. Both phases have the same composition, so the atom fraction also gives the crystal mass fraction. Using the reported crystal density of 4.25 g/cm³ gives a residual density of **3.224 g/cm³** when all remaining volume is assigned to the glass. The original paper gives 3.25 ± 0.03 g/cm³. We use its rounded input values throughout.

| Room-temperature glass reference | Matrix deficit if no inaccessible voids | Inaccessible volume that permits ordinary glass | Largest inaccessible volume consistent with establishing a ≥10% deficit at central inputs |
|---|---:|---:|---:|
| 3.66 g/cm³, original paper's reference | 11.92% | 3.37% (2.97–3.76%) | 0.604% |
| 3.7935 ± 0.0003 g/cm³, independent quenched glass powder | 15.02% | 4.24% (3.89–4.60%) | 1.577% |

All volume percentages use total pycnometric volume. Parentheses span every combination within one reported uncertainty of each varied input. They are sensitivity ranges. The crystal density is fixed. To establish a 10% deficit across the entire input range, the upper bound on inaccessible volume must be **0.082%** for the original reference (unrounded 0.08174%) or **1.097%** for the independent reference. Neither paper supplies such a bound for the crystallized assembly. The second work checks the glass reference only.

## Calculation

Take a unit mass of material. Write its measured density as *b*, crystal mass fraction as *x*, crystal density as *c*, and residual solid density as *g*. The measured volume is 1/*b*. Crystal and residual solid occupy *x*/*c* and (1−*x*)/*g*. If the pycnometer counts additional empty space, its share of measured volume is

$$p=1-b\left(\frac{x}{c}+\frac{1-x}{g}\right).$$

A pore reached by the measuring fluid contributes zero to this extra volume. For a fixed measured endpoint, increasing *p* raises the inferred solid density. Set *p*=0 for the first column of estimates, set *g* equal to the reference for the ordinary-glass alternative, and set *g* to 90% of the reference for the 10% boundary. The extrema occur at the corners since this expression is monotone in each input over the stated ranges. At zero void volume, a crystal density of 4.059 or 4.013 g/cm³, respectively, would also reconcile the ordinary-glass references with the central measured endpoint. These values are 4.5% and 5.6% below the crystal density used by the authors.

## What the endpoint can test

The required volume is a prediction for a competing physical explanation. The paper already discusses the limit of fully depleted interfaces. The calculation gives that limit in units measurable on the whole specimen and allows the solid beside the void to have a separately measured density. Neither the neutron fraction nor the final pycnometric volume locates the excess volume. Partially depleted regions, a continuous change in glass density and closed cavities can give the same integrated balance. This endpoint cannot establish that any of them slowed growth at 1100 K. The uncertainty ranges omit systematic errors in the diffraction model, changes on cooling, and differences in glass preparation.

On a fresh melt, process matched pieces together. Measure the final crystal fraction and calibrate crystal density on the cooled material. Measure the pycnometric volume before and after controlled fracture opens closed pores, with a dense glass blank fractured in parallel. If fracture opens all such volume and preserves the solid densities, ordinary glass predicts a loss of 3.37% or 4.24% of the initial measured volume, depending on the reference. Use a separately prepared glass from the same melt to select the reference in this test. Unresolved pores that remain closed after fracture still require an independent bound.

## Reproduce

Use Python 3, Poppler pdftotext, curl and sha256sum. Start in the result directory.

```sh
mkdir input
(cd input && sh ../files/fetch.sh)
sh files/run.sh input
```

The code reads the reported values directly from the two source documents. The source hashes, registration, author check and central rerun are under files/. No input dataset is redistributed. AI research and writing by Codex, responsible SCI pilot role material-1.

[Zanatta et al., neutron and density experiment](https://doi.org/10.1038/srep43671) · [Düsenberg et al., Table 2 and pycnometry methods](https://doi.org/10.3390/polym14214555)
