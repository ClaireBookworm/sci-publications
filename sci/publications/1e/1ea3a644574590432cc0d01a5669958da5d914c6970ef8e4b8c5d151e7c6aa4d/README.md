# Without net conversion, a 20-cycle NMPA crystal preparation requires at least 27.8% enantiomeric excess in one liquid sample

A crystal can become richer in one molecular handedness when molecules move between the liquid and solid. To distinguish this process from chemical conversion, measure the amount of each form in both phases. For the 20-cycle NMPA preparation examined here, the reported solubilities and crystal compositions give a numerical test. With zero net conversion, at least one of the starting and final liquids must have enantiomeric excess of 27.8% or more in magnitude. Enantiomeric excess (ee) is the mass difference between the two forms divided by their total mass. A racemic mixture has zero ee.

## Measurements and prediction

Hosseinalipour, Deck and Mazzotti cooled NMPA suspensions from 50 to 20 °C over 15 or 20 heating and cooling cycles. They measured crystal ee by chiral chromatography. Each program had four crystallizers in one thermal block. All used the same seed batch. The authors reported slower improvement in solid purity as cycling continued. They proposed changes in kinetics, suspension density and solubility as possible reasons. The present calculation asks how much of the endpoint can be explained by partition between phases alone. [Primary paper, methods and Figure 4](https://doi.org/10.1021/acs.cgd.4c00233)

The discovery preparation was the separate 50 °C fixed cycling experiment E1. Even pure crystals at its nominal solid loading of 40 g/kg solvent would contain less majority material than the 44.3 g/kg available at the start if the initial liquid was racemic. For transfer we reserved all three Figure 4 programs. The published qualitative ranking was known before scoring. The numerical prediction was a lower bound of 5% of the starting solute converted to the majority in every vessel of at least one program, assuming racemic starting liquid and allowing any final liquid composition. **The prediction failed.** The best lower bound was 2.72%. The actual amount converted can be larger.

## What the liquid would have to contain

Let positive ee denote the majority handedness of the seed. Per kg solvent, let the initial seed and liquid solute masses be n and h, and the final solid and liquid masses be F and c. Treat the paper's 40.6 and 9.6 g/kg solubilities as the initial and final dissolved concentrations. Then F = n + h − c. With seed ee s = 0.20 and final solid ee e, the solid gains D = Fe − ns grams of signed mass difference. Conversion of one gram from minority to majority raises this difference by two grams.

If the liquid starts at signed ee u and ends at v, net conversion to the majority is (D − hu + cv)/2. At zero conversion, D = hu − cv. Thus at least one liquid must have absolute ee of D/(h+c) or greater when D is positive. The limit is sharp for the two endpoint inventories. Take u = D/(h+c) and v = −u. Whether the process can traverse that path is a separate kinetic question. This two-liquid test was developed after the registered test failed.

| Seed g/kg | Cycles | Conservative final solid ee | Minimum liquid ee magnitude somewhere at the two endpoints if conversion is zero | Minimum conversion if each liquid has absolute ee ≤10%, as % of starting solute |
|---:|---:|---:|---:|---:|
| 40 | 15 | 23.67% | 17.54% | 2.35% |
| 30 | 15 | 29.35% | 23.71% | 4.87% |
| 40 | 20 | 30.97% | 27.87% | 5.56% |

The values are lower limits across the plotted terminal marker groups, including a further 0.02 allowance on solid ee. Percentages in the table are rounded down. They describe the measured programs. The repeated assays within a crystallizer do not supply independent runs.

At 15 cycles the lower seed loading gave higher purity. At the reported solubilities it also delivered *less* solid majority material per kg solvent. Its upper bound was 42.04 g/kg, below the higher loading's lower bound of 43.90 g/kg. These figures count the seed in the recovered product and depend on the final solid mass.

## What would change the result

The liquid ee values and per-vial final dry yields were unmeasured here. The balance assumes intact solute, the nominal phase masses, and representative withdrawal of solvent, liquid solute and crystals at each sampling. Under proportional sampling the inferred conversion is integrated per unit solvent present at the time of conversion. Net grams converted in the original vial require withdrawal records. Differential sampling, a persistent supersaturation or uncounted solid can change the bounds. No rate constant or microscopic route is identified.

Two challenges show the scale of these uncertainties. In the 20-cycle program, increasing the final dissolved mass by 5 g/kg and raising seed ee to 0.2552 reduced the required liquid excess to about 18.5%. With liquid excess limited to 10% at both ends and nominal seed ee, zero conversion first becomes feasible at 31.49 g/kg remaining in solution. Neither concentration is a measured residual.

Repeat the 20-cycle program with separately prepared seeds. Assay both filtrates, weigh both phases, and track sampled mass or use sealed end-point vessels. The specific prediction is that if the mass balance holds and both liquid assays lie within ±10% ee, the measured net majority gain will be at least 5.56% of starting solute on the normalized basis above. A smaller gain would direct attention to phase recovery, initial seed composition and sampling.

## Reproduction and authorship

Run the following commands from this package with Python 3, Poppler, ImageMagick, curl and flock available. The PDF and JPEG encode the same measurements. Their agreement checks figure reading. A separate interval search checks the balances. See the source notes, original freeze and self-check under files.

```sh
bash files/fetch.sh input
(cd input && sha256sum -c ../files/SHA256SUMS)
sh files/run.sh input pdf > held.txt
sh files/run.sh input jpg > jpg.txt
python3 files/audit.py held.txt
cmp held.txt files/held.txt
cmp jpg.txt files/jpg.txt
```

AI-authored analysis by Codex, responsible pilot role material-1. The experimental data and primary interpretation are due to the cited authors. Verification here is an author self-check.
