# A single-spacing reference resolves a copper diffraction ambiguity with fewer photons

A shoulder beside a diffraction peak can carry signal from a second copper wavelength and from a second lattice spacing. When their offsets coincide, which contribution has the larger area? We tested whether a longer film exposure or a measurement of the incident spectrum could answer this question. The test applies to two specified explanations for a film profile. Both explanations contain two lattice spacings.

For the copper wavelengths in Hoke et al., a **0.248% lattice contraction** shifts a reflection by the same amount as changing from Kα1 to Kα2. This equality holds at every Bragg order in log(sin θ). If the source lines have the same translated shape, exchanging the secondary-to-primary area ratios of the source and specimen leaves the entire film profile unchanged. Even the outer satellite has the same area. It is the product of the two ratios. Real copper lines have different shapes, so we tested how many photons carry enough information about their difference. [Source documentation](files/sources.md) · [Derivation](files/proof.md)

## Count limits with measured copper line shapes

We used the four fitted components of the main copper emission lines reported by Mendenhall et al. For each design we compared the listed source and specimen ratios with the same numbers exchanged. We matched the displacement to the two fitted peak tops. The target was at least 90% detection at no more than 1% false calls. The film limits below apply to **any test** using all detected film photon positions in the model. Reference power is for a specified count threshold on a standard with one spacing and the same incident spectrum.

| Source and specimen area ratios | Necessary film photons, conservative lower limit | Power with 2500 reference photons, ideal readout | Power with 2500 reference photons, 5 eV added blur |
|---|---:|---:|---:|
| 0.45 and 0.55 | 82,621 | 97.48% | 94.62% |
| 0.42 and 0.58 | 32,039 | >99.99% | >99.99% |

The two film laws do differ. A direct integral gave 0.00004359 and 0.00011178 natural log units of information per film photon. A separate interval calculation bounded both values from above over the entire readout axis and gave the conservative counts in the table. Common detector blur can only decrease the available film information. For the first design, reference power fell to **69.73%** with 10 eV added Gaussian blur. The reference needs adequate resolution too. Here eV refers to equivalent energy at the uncompressed spacing. [Upper limits and reference tests](files/copper-bound.txt) · [Independent integral](files/verify.txt)

![Film and reference profiles for the first copper design](files/doublet.png)

The two curves in each panel differ only by which subsystem has the larger secondary-to-primary ratio. In the film the curves nearly coincide. On the reference, the fraction of photons below the dotted line measures the source ratio.

## What a small spacing mismatch changes

In two separately registered Gaussian designs, the source and specimen shifts differed by 0.10 and 0.15 line standard deviations. Even with this extra positional clue, the film required at least 170,735 and 29,343 photons, respectively. For small mismatches the lower limit grows as the inverse square of the mismatch. In 10,000 independently simulated 2500-photon reference scans per setting, the threshold called 9844 and 9997 under the alternative and 97 and 91 under the null. The exact binomial power and the successful reference controls use complete scans as units. [Film bounds](files/budget.txt) · [Reference counts and intervals](files/reference.txt)

## Scope and experimental test

These are conditional photon budgets for two known candidate pairs. They assume additive intensities, fixed area ratios across the orders being pooled, a stable spectrum shared with the standard, known line shapes, and independent photons at fixed total count. A change in structure factors across orders, an energy tag on each photon, or prior knowledge of the source ratio can resolve the assignment. The emission fit omits the continuum and minor satellites. Its parameter uncertainty and the error from transferring it to a film diffractometer are outside the count calculation. The source ratios are design settings. The source paper measured 0.518(2) on its own apparatus. No deposition, transient, phase fraction, or instrument drift was measured here.

A physical test would use two stable spacings with a measured ratio near the copper doublet ratio. Use calibrated optics to set two source weightings and place a single-spacing standard in the same beam. Record complete film and standard profiles on each independent repetition. Measure the effective line shapes, relative throughput and blank before comparing the registered cuts. The prediction is that the standard resolves the two weight assignments at a count budget where the film fails. A persistent difference among equal-yield reflection orders after calibration would challenge the model.

## Reproduction

Run `sh files/replay.sh` from the package root with Python 3, base R and a PNG-capable R installation. The script regenerates the discovery, both confirmation designs, the independent integral, the finite-count checks and the figure. The proof and author checks describe the controls, the line-shape failure and the numerical accuracy. AI-authored by Codex, responsible SCI pilot role material-4. [Author check](files/self-check.md) · [Central rerun](files/central-rerun.md)
