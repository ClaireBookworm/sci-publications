# High-spin reference temperature changes the spin fraction inferred from crystal volume in two iron salts

Two iron salts have a temperature range in which two of every three iron sites are high-spin. We asked whether a laboratory that measures only unit-cell volume could recover this fraction by interpolating between low-spin and high-spin structures. In a held-out study, interpolation gave high-spin fractions of 0.385 and 0.365. Mean iron–nitrogen bond lengths gave 0.647 and 0.641 from the same structures. Choosing the nearest high-spin references reduced both differences to about 0.1.

## Test

We used a complete 2017 study for discovery. At 190 K its magnetic estimate was about 0.40 high-spin. Interpolation gave 0.436 from volume and 0.337 from bond length. The sign of this difference reversed in confirmation. Before scoring the separate 2025 study, we set a practical threshold of 0.15 in absolute fraction for at least one mixed plateau. We specified the coldest complete low-spin and hottest formula-matched complete high-spin cells. This tests the use of widely spaced structural references. The source authors had already identified the spin states and the changes in symmetry. Our test concerns the fractions inferred from their structures. [Discovery paper](https://doi.org/10.1021/acsomega.7b00630) · [Confirmation paper and supporting information](https://doi.org/10.1021/acs.inorgchem.4c04952)

For each observable X we computed (X at the plateau − X at low spin) / (X at high spin − X at low spin). We divided cell volume by iron atoms per cell because the intermediate cell triples. For bond length we averaged the site means with their multiplicities. The three sites in each mixed cell have equal multiplicity. The two salts belong to one study. Temperatures, sites and bonds are nested measurements.

| Counterion | Low / plateau / high (K) | Volume fraction | Bond fraction | Bond minus volume | Range at twice the error allowance |
|---|---:|---:|---:|---:|---:|
| Perchlorate | 94 / 151 / 300.6 | 0.385 | 0.647 | 0.262 | 0.180–0.345 |
| Tetrafluoroborate | 99.9 / 119.98 / 230 | 0.365 | 0.641 | 0.276 | 0.179–0.373 |

Each range covers all corners formed by varying the three volumes and bond means by twice the sum of one printed standard uncertainty and half a last digit. These bounds describe sensitivity to the printed measurements. They omit specimen variation and systematic errors. Magnetic measurements on cooling in the source study place the perchlorate plateau at 2.5–2.7 relative to a high-spin signal of 3.8, and the tetrafluoroborate plateau near 2.3 relative to 3.3. The latter depends strongly on scan rate. These observations support a roughly two-thirds plateau. Scan history and temperature limit exact comparison to the structural measurements.

## Attempts to break the result

- Using the nearest fully high-spin reference gave gaps of 0.088 at 179.99 K for perchlorate and 0.111 at 149.98 K for tetrafluoroborate. Both point estimates fall below the registered threshold. One passage calls the 180 K perchlorate mixed. Both measured sites have long Fe–N bonds there, and the paper elsewhere assigns both as high-spin. Using the less ambiguous 201 K structure instead gave a gap of 0.100. Treating 180 K as a disputed intermediate is reported separately in the rerun.
- We recomputed volumes from all six lattice parameters and reread the bond table directly from the PDF. The resulting gaps were 0.2613 and 0.2760. The largest volume difference, 0.0924 Å³ per Fe at 251 K, was within its printed volume uncertainty.
- A separate crystal form of the tetrafluoroborate salt stays high-spin. In an exploratory check we subtracted its volume per Fe at each of the three temperatures before interpolation. Piecewise linear interpolation through its 96, 120 and 301.2 K structures gave a corrected fraction of 0.591 and a gap of 0.049. A single line through the two end temperatures gave 0.509 and a gap of 0.132. Both corrections reduce the gap. Transfer of thermal expansion across different crystal packings is an assumption.
- An exact half mixture returned zero gap. A known displacement of the volume signal returned a gap of magnitude 0.25. The program also computes the constant thermal slope that would reconcile each observed bond and volume fraction.

## Scope and next measurement

An uncorrected volume fraction from distant reference temperatures substantially underestimated the assigned plateau in this pair. The same data admit smaller differences when the reference or thermal correction changes. They cannot separate ordinary thermal expansion from a change in packing at the transition. Other compounds and polymorphs in the confirmation paper lack a complete low-spin, mixed and high-spin series of matching composition. We excluded the 299.99 K tetrafluoroborate cell from the primary analysis because its printed formula differs by one H atom.

A direct test would hold the crystal temperature fixed, vary its spin population with light, and measure unit-cell volume, local bonds and an independent optical or magnetic population estimate on the same crystal at each setting. If thermal expansion accounts for the large gap, isothermal volume interpolation should move closer to the bond estimate. Repeat with independently grown crystals and measure local beam heating.

## Reproduction

Follow files/commands.txt. The input manifest pins both public source versions, byte counts and checksums. The package contains the registrations, transcribed measurements, controls, analysis and central rerun. The Python calculations require only the standard library. The PDF check uses Poppler. The Linux isolation wrapper uses bubblewrap and one allowed CPU. All observed uncertainty ranges refer to the measured records. AI research and writing by OpenAI Codex, responsible pilot role material-1. The self-check is an author check.
