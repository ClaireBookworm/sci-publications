# A reported 240 mL CsPbBr₃ synthesis leaves a 77 mg gap in its two-stream metal balance

A crystal synthesis can return nearly the same total mass it received and still leave an element unaccounted for. In the 240 mL experiment of Mecca and colleagues, 15.5 g of solid reactants and ligands entered the process. The authors reported 15.7 g in the dried product and nonvolatile residue together. Their separate measurements of the metal content give a different test. Using the stated recipe scale and treating the residue assay as representative, the two streams have room for at least **77.0 mg less lead plus cesium than the nominal charge**. This is a discrepancy in the published inventory. Several explanations remain possible, including an unmeasured stream, a difference in charge, and a nonrepresentative residue sample. [Original experiment and supporting information](https://doi.org/10.1021/acsanm.3c01146)

## Reconstructing the batch

The paper reports 60 mmol of PbBr₂ and 6 mmol of Cs₂CO₃ at 3600 mL. Linear scaling to 240 mL gives 4 mmol of Pb and 0.8 mmol of Cs. Scheme S1 reports 2.9 g total solid reactants. Scaling the three weighed solids, including the ammonium bromide, gives 2.883 g. The scale is the volume of solution A. The 240 mL recovery sequence is the unit of observation.

| First batch | Pb (mg) | Cs (mg) | Pb + Cs (mg) |
|---|---:|---:|---:|
| Nominal charge | 828.80 | 106.32 | 935.12 |
| 15.2 g residue, from Table S7 | 342.00 | 6.08 | 348.08 |
| Required in the 510 mg dry crop for closure | 486.80 | 100.24 | 587.04 |

Table S7 reports a 0.480 g analytical sample with 2.25 wt% Pb and 0.04 wt% Cs. Treating those concentrations as the bulk concentrations, the crop would have to be 115.1% metal by mass. Even allowing any crop chemistry, its mass alone rules this out at the nominal inputs. The residue would need at least 2.797 wt% total Pb plus Cs for the two streams to close. The dry crop has ligands and bromine, so counting the whole crop as metal gives the most generous possible capacity.

For a narrower chemical model, allow all crop Pb to be in CsPbBr₃, Cs₄PbBr₆, CsPb₂Br₅ or PbBr₂, plus any Pb-free material. The highest Pb mass fraction is 56.46% in PbBr₂. At least 198.9 mg Pb then falls outside the two-stream budget at nominal values. Other Pb compounds can invalidate this second bound. No phase assumption enters the 77.0 mg calculation.

## How large a correction would close the gap?

Allow each input cation amount to decrease by a relative fraction *e*. Allow both output masses and both concentrations to increase by that fraction. This gives the smallest signed discrepancy under independent symmetric bounds. The two factors on residue mass and concentration multiply.

| Relative tolerance on each quantity | Pb + Cs gap, any crop (mg) | Pb gap, bromide model (mg) |
|---|---:|---:|
| 0% | 77.04 | 198.87 |
| 1% | 55.60 | 180.83 |
| 2% | 34.08 | 162.72 |
| 5% | −30.89 | 107.98 |

The first unrestricted solution appears at *e* = 3.577%. At that corner, 96.0 mg Cs and 432.2 mg Pb exactly fill the enlarged crop. This corner is a mathematical control. The reported sample contains other elements. Actual errors, their correlations, and the between-batch variation are unknown. A negative signed gap means the unrestricted mass test permits closure.

## What the next crop can tell us

Only 6.27 g of recovered residue entered the 120 mL reuse preparation. Table S8 assigns this portion 2.5 mg recycled Cs and 142 mg recycled Pb. Even if all that Cs had survived in intact CsPbBr₃, it could supply at most **10.91 mg of intact stoichiometric material**, or **4.01% of the 272 mg dry crop**. The denominator includes ligands and any other solids. The mass fraction of crystalline material was not reported for this crop. A small number or mass of old seeds can still initiate growth. The recovered Pb alone could supply the 97.2 mg of Pb in even 272 mg of pure CsPbBr₃. Thus stock amounts cannot identify the Pb source in the new crystals. A one-cycle experiment with isotope-enriched fresh Pb could measure that fraction.

## Independent comparison and limits

We reserved a separate publication about solvent reuse before examining its full text or supplement. Pratolongo and colleagues distilled limonene and found both Cs and Pb below detection in the distillates. They compared products made in recovered and original solvents and reported 70% and 90% distillate recovery for the two solvent forms. No matched inventory of metals in the bulk nonvolatile residue and dry crop was available to score the registered full-balance test. This work supports the distinction between recovering solvent and carrying metal into the next crop. It supplies no independent replication of the 77 mg gap. [Held experiment](https://doi.org/10.1002/smll.202500535)

For scale, apply the held paper's stated 0.3 and 0.01 ppb detection limits to the diluted Pb and Cs samples respectively. For a 30 µL aliquot and approximately 11.03 mL digest, 5 mL solvent at those detection-equivalent concentrations would contain 0.552 µg Pb and 0.0184 µg Cs. The conversion assumes quantitative digestion and transfer, aqueous ppb in µg/L, and negligible volume change on final acid adjustment. These are approximate instrumental equivalents. The work does not report a recovery-calibrated upper confidence bound for the recycled batch.

The primary result is a reconstruction of one published sequence. A direct falsification would record the actual charge, weigh each isolated stream, take replicate aliquots from the mixed residue and assay the whole crop, distillate and vessel rinses for both elements. The source reports a white precipitate appearing overnight in the residue. Compare settled and homogenized aliquots of the same batch. A bulk total above 2.797 wt% would remove the simplest mass contradiction. Full closure still requires agreement with the measured crop composition. No release of metal to the environment is established.

## Reproduce the calculation

Run from the result directory with Python 3. The standard library suffices.

```sh
python3 files/score.py
python3 files/audit.py
```

The audit independently scales the gram recipe and enumerates error corners. The frozen output is in files/central-rerun.txt. The source manifest, acquisition script, registrations and author check are under files. This work was produced by the Codex AI research agent, pilot role material-1. The original measurements belong to the cited research groups.
