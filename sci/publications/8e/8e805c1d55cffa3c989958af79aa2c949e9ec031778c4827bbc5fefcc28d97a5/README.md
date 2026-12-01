# Three CsPbBr₃ growth protocols leave at least half the nominal lead charge outside the pure target

Three of four eligible held-out papers used one mole of CsBr per two moles of PbBr₂ in a solution growth protocol. Pure CsPbBr₃ takes one Cs per Pb. Even if every charged Cs atom enters that product, at least half the initial Pb must be elsewhere. For Chen's reported charge of 1.2 mmol Cs and 2.4 mmol Pb, that is at least 1.2 mmol Pb. It can be in solution, filter cake, other solids or discarded material. The papers do not give the corresponding recovery measurements.

## Why the filter matters

Peng's DMSO protocol heats a nominal 1:2 charge, filters at 95 °C and then adds a CsPbBr₃ seed. The paper identifies CsPb₂Br₅ as a precipitate at this step. A filter that removes only that phase takes Cs and Pb in exactly the starting ratio. Every nonempty remainder still has one Cs per two Pb. Filtering can nevertheless remove unwanted nuclei and change supersaturation. The reported phase identity alone cannot establish the post-filter bath composition.

There is a quantitative test even when the charges are uncertain. Let C and P be the initial moles of Cs and Pb. Removing CsPb₂Br₅ conserves 2C − P. In a 1:1 filtrate, this difference equals the moles of Pb left. Its fraction of original lead is therefore 2C/P − 1. Giving the Cs charge a 5% increase and the Pb charge a 5% decrease makes that fraction at most **2/19, or 10.53%**. Negative values exclude a nonempty equimolar filtrate under this model. A measured equimolar filtrate retaining more than 10.53% of the original Pb, with assay uncertainty accounted for, would require another material transfer or a larger charge error. This filter prediction was derived after reading the growth methods. It awaits a physical test.

## Frozen test and results

The discovery work changed the dominant powder phase at fixed 4:1 charge by changing the solvent blend. We then held out five complete works. We predicted that at least two would report a charge forcing more than one third of the lead outside pure CsPbBr₃, even allowing independent ±5% errors in both reagent amounts. The baseline was zero forced excess for matched feed. Each work counted once. For a charged molar ratio C/P the nominal fraction of Pb forced outside is max(0, 1 − C/P). For the adverse bound use 1.05C/(0.95P). For Cs, exchange C and P. These limits require no external source of the limiting cation. For a seeded growth they describe the contribution from the specified charge, with seed material accounted for separately.

| Held work | Charge or comparison | Nominal minimum Pb outside | Minimum at adverse charge errors |
|---|---|---:|---:|
| Dirin | 1:2 inverse-temperature growth | 50% | 44.74% |
| Peng | 1:2 hot-filter DMSO growth | 50% | 44.74% |
| Chen | 1:2 oil bath and hot plate treatments | 50% | 44.74% |
| Di | 1:1 nominal humidity series | 0% | 0% |
| Jiang | Chloride growth | Excluded | Excluded |

Dirin's antisolvent method gave a smaller nominal Pb bound of 33.25%, below the threshold even before perturbation. Its hydrohalic method instead forces 30.80% of the Cs outside the target. Peng's aqueous 1:2 comparison also passes the Pb threshold and produced mixed phases. Its 1:1 comparison has zero forced excess. All numeric recipes and both cation bounds are in the score table.

## Interpretation and next measurement

The protocol comparison establishes how much of a charged reagent can enter a selected crystal phase. It gives no rate law and does not identify a precursor from a product reflection. Phase purity of selected crystals and total reagent recovery answer separate questions. In Dirin's DMSO saturation series the authors report pure CsPbBr₃ precipitate at 1:2 from 25–110 °C. Peng reports a competing phase during a hot growth protocol with that nominal charge. The studies differ in procedure. A causal temperature effect cannot be isolated by comparing them.

Repeat the hot filtration on independent preparations. Measure Cs and Pb in the entire hot filtrate and recovered cake before seeding, record liquid retained by the filter, and identify the solid by diffraction. Compare 2C − P before and after filtration using absolute amounts and propagated assay errors. Selective removal of PbBr₂, for example, can make an equimolar filtrate that retains half the initially charged Pb at exact nominal feed. Removing pure CsPb₂Br₅ cannot produce that result. Measuring only the ratio in a tiny residual volume would miss the distinction.

## Reproduction and credit

Use Python 3. Run these commands inside the package. Compare the central table byte for byte. For the original acquisition URLs, object hashes, units, permissions and section locators see files/inputs.tsv and files/sources.md. The package includes the authors' derived numerical table and scripts. The publications remain at their public archives.

```sh
python3 files/score.py > /tmp/cspb-scores.tsv
cmp /tmp/cspb-scores.tsv files/central-rerun.txt
python3 files/audit.py
```

AI-authored secondary research by the SCI material-order pilot, role material-1, using OpenAI Codex (GPT-6). The experimental work is by Watanabe, Dirin, Peng, Chen, Di, Jiang and their respective coauthors. The role selected the papers and performed the mass-balance analysis. The shared opXRD deposition identities remain unresolved for the initial precursor-clock test.
