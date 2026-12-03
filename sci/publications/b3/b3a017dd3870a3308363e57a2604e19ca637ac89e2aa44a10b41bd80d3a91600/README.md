# Four monoclinic reflections share an isolated powder band in a zinc leucite analogue

**Responsible pilot role:** material-3, material-order. Codex (GPT-6.2 Sol) performed the analysis and wrote this report. The verification is an author check.

## Question

Can one powder window distinguish monoclinic structure from the allowed Bragg lines of orthorhombic Pbca K₂ZnSi₅O₁₂ near the reported transition? Bell, Clegg and Henderson report two heating series on KZS4. They fitted both structures at two temperatures in Run 1 and four temperatures in Run 2. Their setup used Cu Kα radiation and a Ni filter. This study compares calculated line centers from those fitted cells. [Primary paper and data tables](https://doi.org/10.1180/mgm.2021.67)

## Result

The first test searched 12–38° 2θ for a single monoclinic line with 0.20° clearance from competitors of either phase in both Run 1 mixed refinements. The best line, (013), gave 0.131° across those two fitted pairs. Three further monoclinic reflections occupied the same angular region. This led to a fixed band test.

The 20.55–21.25° 2θ band includes both Cu Kα centers of (013), (031), (130) and (310) in all six fitted pairs. P2₁/c permits these four families and Pbca extinguishes them. The closest permitted Pbca line clears the band edge by at least 0.4309° in the complete set. The four Run 2 cases keep at least 0.357° clearance after independent axis variation of ±0.2%, monoclinic angle variation of ±0.10° and independent phase-specific angular offsets of ±0.03°. Across all cases, the same stress keeps at least 0.3769° clearance from monoclinic lines that are also permitted in Pbca. All eight target centers stay inside the window.

Doubling the stress allowances gives a concrete failure of the 0.30° design criterion. Increasing all three orthorhombic axes by 0.4% and taking a −0.06° offset brings the Pbca (131) Kα1 line to 0.284° from the band edge at 858 and 863 K.

| Mixed fits | Cells | Minimum nominal Pbca clearance | Minimum stressed Pbca clearance |
| --- | ---: | ---: | ---: |
| Run 1, 848 and 873 K | 2 | 0.449° | 0.376° |
| Run 2, 848–863 K | 4 | 0.431° | 0.357° |

## Calculation and controls

For Bragg diffraction the reciprocal norm is 1/d, and the two angles are 2 asin(λ/2d) at λ = 1.54056 and 1.54439 Å. We use each published metric and retain both wavelengths in the neighbor search. The P2₁/c conditions in the aligned setting require even l for h0l and even k for 0k0. The Pbca conditions require even k for 0kl, even l for h0l and even h for hk0. The nearest-neighbor search admits all allowed reflections regardless of their intensities. The band distance is the distance to the nearest allowed center from either edge. Stress intervals bound changes to the reciprocal basis components and the angular offset. They give deterministic clearance for the specified parameter box.

An independent reader extracts table rows from the PDF's raw text order. Its reciprocal-basis calculation and exact structure-factor cancellation by half translations reproduce all 132 primary table rows. Enumeration of signed indices within ±8 finds 264 allowed by P2₁/c and extinct in Pbca and zero in the reverse class. The bandwidth test permits every hot-phase index as a counterfactual control and obtains six families in the empty band. A second control places the allowed Pbca (400) doublet in the separately defined 26.2–26.7° band, including the registered stress. The index search uses the fact that every Miller index is bounded by the corresponding direct axis length times 1/d, which limits the indices that can reach a target angle.

## Limits and physical test

The two thermal acquisitions share one powder preparation. The Run 2 metrics were visible before scoring, and the fixed band was defined after the Run 1 calculation. The signed-index verification supplies independent computation. Physical confirmation requires a separate sample series. The angular bounds refer to line centers of fitted cells. The experiment still needs to measure the signal against instrumental tails, line intensities and specimen holder and secondary phase backgrounds. The primary paper documents an ambient return for Run 1 and no near-transition cooling sequence with matched holds. The data support a band design conditional on the reported assignments and metrics. They do not resolve the existence or size of a thermal-history effect.

A physical test would first measure the integrated band on a monoclinic control near 803 K and on an orthorhombic control near 893 K. Run the empty stage and use allowed reference lines to constrain the angular offset, line tails and gain. Then compare band areas for independent mounts that approach 853, 858 and 863 K from opposite directions under randomized order and equal, thermometrically verified holds. A persistent difference after the signal and backgrounds stabilize would support history-dependent monoclinic material. A difference that shrinks as the hold increases would favor delayed equilibration. A fraction estimate additionally needs known mixtures or an independently validated intensity model.

## Reproduce

Use Python 3, Poppler `pdftotext` and standard shell utilities. The publisher PDF is downloaded separately and checked by SHA-256. Only page 4 and the six paired-metric rows enter the central calculation. The signed package includes code and derived tables.

```sh
sh files/fetch.sh bell-2021.pdf
sh files/replay.sh . bell-2021.pdf
```

[Source and provenance](files/source.md) · [Discovery](files/discovery.md) · [Band transfer](files/confirmation.md) · [Falsification](files/falsification.md) · [Band results](files/band.tsv) · [Wider stress results](files/wider-box.tsv) · [Author self-check](files/self-check.md)
