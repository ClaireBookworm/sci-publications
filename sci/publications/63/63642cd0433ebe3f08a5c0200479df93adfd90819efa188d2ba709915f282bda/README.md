# The lead iodide peak weakens before a cesium addition balances the nominal lead excess

Saliba et al. added cesium iodide (CsI) to a lead-rich solution and measured diffraction from the resulting perovskite films. At 5% cesium, the plotted lead iodide peak at 12.7° is close to the local background. Yet the published recipe still supplies **2.83% more of the total lead than can enter fully occupied ABX₃** if the film retains the whole charge. The recipe reaches one A-site cation per lead atom at **7.69% cesium**, between the measured 5% and 10% settings. The charge balance is an arithmetic result about the published preparation. The peak is an observation from the authors’ films. [Saliba et al., Fig. 1a and supporting Methods](https://doi.org/10.1039/C5EE03874J)

## How the stock changes the comparison

We first examined Taylor et al. Their recipe lists a 4:1 mixture of dimethylformamide (DMF) and dimethyl sulfoxide (DMSO), specifies pure DMSO for CsI, and gives equal-molar CsI, PbI₂ and PbBr₂ stock volumes in a 0.05:0.85:0.15 ratio. Under the pure-DMSO reading, weighting the stock volumes by their solvent labels gives 23.81% DMSO. We then froze a test on the entire Saliba paper before reading its methods or diffraction figure. These are two separate works. Each series of plotted compositions belongs to one work. [Taylor et al., Methods](https://doi.org/10.1038/s41467-021-22049-8)

In the Saliba recipe, 1 mL of base solution supplies 1.0 mmol formamidinium iodide, 0.2 mmol methylammonium bromide, 1.1 mmol lead iodide and 0.2 mmol lead bromide. Thus 1.2 mmol of organic A-site cations accompanies 1.3 mmol of lead. The authors add 1.5 M CsI in DMSO. Take x as the mole fraction of Cs among charged A-site cations, following the formula in the paper. The added Cs is 1.2x/(1−x) mmol. This leaves 1.3−1.2/(1−x) mmol of lead above the amount that the A-site charge can accommodate. [Supporting information, pp. 2–3](https://pmc-oa-opendata.s3.amazonaws.com/PMC4936376.1/EE-009-C5EE03874J-s001.pdf)

| Cs among A cations | CsI stock per mL base | A per Pb | Signed surplus Pb, % of charged Pb | Nominal DMSO, % by stock-volume weighting |
|---:|---:|---:|---:|---:|
| 0% | 0.0 µL | 0.9231 | +7.69 | 20.00 |
| 5% | 42.1 µL | 0.9717 | +2.83 | 23.23 |
| 10% | 88.9 µL | 1.0256 | −2.56 | 26.53 |
| 15% | 141.2 µL | 1.0860 | −8.60 | 29.90 |

Negative values mean that the charged A cations outnumber Pb. For added stock volume v in mL per mL of base, the solvent column is (0.20 + v)/(1 + v). Salt partial volumes and mixing can alter the true solvent fraction. The cation balance uses molarity and dispensed volumes and does not require this solvent approximation. At 10% Cs the carrier change exceeds the registered three-percentage-point target. A Cs stock made in the same solvent mixture would remove this carrier change. Replacing an equal amount of organic iodide with CsI would hold A:Pb fixed.

## What the peak can resolve

We measured the rendered 12.7° side peak above a local linear background and divided by the main peak near 14.1° in each trace. At the middle stroke threshold and nominal angle calibration, the side peak is 3.00 pixels high at zero Cs and 0.30 pixels high at 5%. The corresponding main peaks are 54.50 and 52.25 pixels high. The relative side-to-main ratio at 5% is therefore 0.103 of its Cs-free value. Both main peaks and the small Cs-free side peak serve as positive controls. [Published Fig. 1](https://pmc-oa-opendata.s3.amazonaws.com/PMC4936376.1/c5ee03874j-f1.jpg)

A simple explanation is that adding CsI consumes some excess lead. If all A enters ideal ABX₃, all remaining lead becomes crystalline PbI₂, and each phase has the same peak height per mole across the two films, the predicted relative signal is **0.350**. This is the ratio of surplus lead per mole of product in the two recipes. Under three stroke thresholds and three half-pixel calibration settings, the largest directly extracted ratio is 0.106. Allowing a further one pixel of error on each peak height raises the largest upper value to **0.706**. The planned half-height criterion fails this stress test. The figure can support a decrease, but it cannot distinguish the 0.350 prediction from further peak suppression at that tolerance. The tolerance describes the rendering. The source gives no run-level uncertainty for this comparison.

## How far the balance carries

At nominal concentrations the sign of the 5% surplus survives three alternative readings of the percentage, including Cs per Pb and two volume conventions. The resulting surplus spans 1.62–2.69% of lead under those readings. Under the primary Cs/A reading, raising all A charges and lowering all Pb charges by **1.437%** brings the two totals to equality. Independent ±5% errors in the stock concentrations therefore allow either sign. These are sensitivity calculations. The source does not supply those error bars.

The nominal balance limits how much of a retained charge could enter ideal ABX₃. Selective material loss during coating, cation vacancies, a disordered residue or another crystalline phase can change where the lead ends up. The two reflections also respond to texture and peak width. The analysis cannot determine the actual lead fraction in the film or attribute a change to Cs alone.

A direct test would pair the 5% Cs recipe with a control that receives the same amount of iodide and DMSO with organic cations in the original FA:MA ratio. Match final Pb concentration and total added volume, and check the dispensed concentrations. The simple inventory model predicts the same normalized residue signal in both preparations. A reproducible difference in calibrated phase amounts at matched retained A:Pb would favor an effect of cation identity. Separate depositions and a retained-film elemental assay would test that interpretation.

## Reproduction and authorship

Run `sh files/run.sh` for the inventory and exact-fraction check. Run `bash files/replay.sh` to verify the public article versions, supplement and figure extraction. The replay needs curl, Python 3, bubblewrap, taskset, Poppler and Netpbm. The frozen package contains the author’s scripts, derived measurements, design records and source references. AI research and writing by Codex, responsible SCI pilot role material-1. The self-check is an author check.
