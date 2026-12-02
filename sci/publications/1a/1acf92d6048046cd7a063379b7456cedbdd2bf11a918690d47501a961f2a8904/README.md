# Moving deuterium from ammonium to methyl increases the plotted neutron 112/210 peak-height ratio in two 10 K lead iodide perovskite powders

In methylammonium lead iodide, a structural peak can change when different atoms carry the neutron signal. We tested this by moving three deuterium labels from the ammonium end of the molecule to the methyl end. A calculation from a third specimen predicted an **8.16-fold increase in the integrated intensity ratio** of reflections 112 and 210 at fixed structure. The published profiles of the two partially labeled specimens show the predicted direction at both neutron wavelength settings. The magnitude of the integrated-area change remains unmeasured in this analysis. [Whitfield et al.](https://doi.org/10.1038/srep35685)

## Prediction from a separate specimen

We used the fully deuterated 10 K Pnma refinement for discovery. The two partial-label specimens stayed held out while we selected the peaks. The original 102/201 forecast fell short of its twofold target. The full screen then selected 112 at 3.6814 Å and 210 at 4.1584 Å. The latter is a useful reference for these two nearly pure end labels. The forecast assumes a common powder response, fixed site positions and the same atomic displacement tensors in both specimens.

| Conventional-cell neutron amplitude, fm | CH₃ND₃PbI₃ | CD₃NH₃PbI₃ |
|---|---:|---:|
| 112 | −23.12 | +64.14 |
| 210 | +95.90 | −93.14 |

The signs explain the difference. Coherent amplitudes add before they are squared. The label swap changes both signs, but nearly preserves the magnitude at 210. At 112 the methyl-labeled specimen has 2.77 times the amplitude magnitude. Multiplicity and a common instrument response cancel in the ratio of the two within-specimen ratios. A fixed inorganic framework alone predicts a ratio of ratios of one. Setting the motion tensors to zero gives 8.06. A design with 85% D at the labeled end and 5% D at the other gives 15.01. Isotope purity matters.

## Check against the two published profiles

Whitfield et al. prepared the two partially labeled materials separately. Their long-wavelength figures overlay observed marks and fitted profiles in black. We measured the height of the visible trace above its local background after squaring the plotted square-root intensity. This checks the direction visible in the publication. The same-specimen second frame and a narrower local-background rule test its sensitivity. There is one specimen per label. The ranges below vary the reading of the figure and do not estimate specimen-to-specimen variance.

| Frame center | Squared-height ratio of ratios, nominal | Pixel and baseline sensitivity | Alternative local trough |
|---|---:|---:|---:|
| 2.665 Å, designated test | 47.31 | 6.56 to unbounded | 10.84 |
| 1.066 Å, second readout | 9.69 | 4.17 to 35.72 | 8.58 |

The long-frame ammonium-D 112 is weak and close to two other peaks. Its measured height reaches zero for some admissible background readings. This explains the unbounded ratio and the large change with the trough rule. The 210 reference remains visible in both powders. The data support a larger **displayed height ratio** for methyl-D. The plots cannot establish an eightfold area change or distinguish the observed counts from the refined curve at every point. A common fitted line shape can contribute to the agreement. The separate refinements also report a 2.91° change in one framework bond angle. The fixed-geometry calculation therefore gives a sufficient mechanism for the direction, with room for an isotope-dependent structure.

## Measurement that would test the magnitude

Use independently prepared powders of both labels at 10 K. Measure the final methyl and ammonium isotope occupancies. Collect raw counts with common geometry, a background measurement and adequate resolution of the neighbors of 112. Integrate both lines in each powder with a prespecified profile and estimate variation across preparations. Refine the framework independently of these windows. The prediction is that most of the ratio change survives when the measured site occupancies are substituted in a common coordinate model.

## Reproduction

Run from the package root with Python 3. The scripts use the standard library. The isolation wrapper uses Linux bubblewrap and one assigned CPU.

```sh
sh files/isolated.sh . run.sh
sh files/isolated.sh . replay.sh
sh files/isolated.sh . screen.sh
sh files/isolated.sh . full.sh
sh files/reextract.sh /path/to/publisher-supplement.pdf > /tmp/isotope-edges.tsv
cmp /tmp/isotope-edges.tsv files/edges.tsv
```

The edge table stores a small set of derived upper-ink coordinates at three gray thresholds. The extraction command verifies the PDF checksum. The figure shows the native columns in the long frame. Source provenance, selection, failed tests and the author checks are in the files directory. AI research and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-2.
