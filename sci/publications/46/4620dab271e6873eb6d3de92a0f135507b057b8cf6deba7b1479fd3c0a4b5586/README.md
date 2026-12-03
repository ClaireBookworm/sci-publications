# A strong parent reflection can coincide with the 2.565 Å line predicted for compressed delta glycine

Dawson et al. found that beta glycine changes to delta glycine under pressure. The arrangement of molecules repeats over a longer distance in the new phase. Its strongest predicted odd-h reflection by multiplicity-weighted structure factor lies at **2.56528 Å** in the reported 1.9 GPa structure. A parent reflection measured in two separate works reaches this position after **1.50–1.57% contraction in its plane spacing**. This gives a quantitative ambiguity for an experiment that assigns the doubled repeat from this line alone. [Dawson et al.](https://doi.org/10.1021/cg049716m) · [Drebushchak et al.](https://doi.org/10.1107/S160053680200836X) · [Mettler et al.](https://doi.org/10.1039/D3CC03727D)

## What the two phases contribute

In Dawson's monoclinic setting the delta unit cell is approximately doubled along a. If the density were identical after a half-cell translation along a, every odd-h structure factor would vanish. We expanded the deposited atom positions by the four symmetry operations and calculated the line weight m|F|², including neutral-atom X-ray form factors and isotropic displacement factors. Here m counts symmetry-equivalent reflections. We compared lines at plane spacing d ≥ 1.5 Å, and searched a wider interval for neighbors. The delta (1 2 −1) weight is 62.8% of the strongest line. The closest allowed even-h line is 2.10% away in reciprocal spacing. The next strongest odd-h line, (1 2 0), lies only 0.31% from an even-h line.

We froze the strongest candidate before scoring two independent parent crystal datasets. Each parent (1 2 0) reflection exceeds the registered 5% threshold. Relative weights use each parent crystal's own strongest line. The window below allows ±0.5% in reciprocal spacing around the delta center.

| Parent crystal | Measured-cell d₁₂₀ (Å) | Relative measured weight | Contraction for exact match | Contraction entering to leaving window |
|---|---:|---:|---:|---:|
| Drebushchak, 294 K | 2.60610 | 39.9% | 1.567% | 1.072–2.056% |
| Mettler, 295.15 K | 2.60435 | 30.1% | 1.500% | 1.005–1.990% |

These changes follow from 1 − dδ/dβ. They specify a required change in one spacing under any strain. To test several reflections jointly we assumed uniform contraction of 0–3%. Both uncompressed parent (1 2 0) lines fall outside the registered window. Shifting every measured intensity adversely by twice its quoted standard uncertainty still leaves relative weights of 39.3% and 29.1%. Averaging the individual error magnitudes before this check avoids assuming independent errors among equivalent reflections. This sensitivity check does not cover all systematic errors.

## Attempts to distinguish the phases

- Removing all hydrogens leaves the predicted delta (1 2 −1) weight at 62.1%. Averaging the structure with a half-translated copy removes every odd-h line to numerical precision. A powder Lorentz and polarization correction at 0.70 Å changes the ranking. The corrected weights are 35.4% for (1 2 0) and 34.2% for (1 2 −1).
- We searched for a second line at ≥5% weight and ≥0.5% from all delta even-h centers. Five odd-h candidates passed. For each candidate and each of five published beta cells, some single uniform contraction in 0–3% put allowed beta centers in both the candidate window and the primary window. This last check uses geometry and allows weak reflections. It gives no estimate of how often two visible peaks will coincide.
- A second measured parent reflection, (0 2 1), also enters the primary window near the upper end of the strain interval in both crystals. To locate these two parent competitors in a new experiment, measure the parent spacings at that pressure. For reciprocal spacing q = 1/d, the monoclinic metric gives q₁₂₀² = q₁₀₀² + q₀₂₀² and q₀₂₁² = q₀₀₁² + q₀₂₀². The equations hold for anisotropic strain that preserves the unique-b setting. In both parent datasets (0 2 0) was the strongest low-angle line, and (0 0 1) exceeded 24%. The proposed 5% threshold for all three reference lines failed. The (1 0 0) line was 5.43% in one crystal and 4.01% in the other. Its second harmonic was weaker still.

If both reference centers have fractional error at most e, the predicted center from their root sum of squares has fractional error at most e. Peak width, alignment between phases, and correct assignment of the reference lines need separate checks. The weights above do not predict detector counts, preferred orientation, phase fractions or peak widths.

## Scope and next experiment

The two parent works measure intensities independently of the delta refinement. The calculated contraction is a threshold for confusing two line positions. Neither work recorded beta glycine at this imposed contraction. The study therefore leaves open whether retained beta reaches that spacing before or during transformation. Tumanov et al. report nine high-pressure powder structures, but the deposited pressure series was unavailable for this test. [Tumanov et al.](https://doi.org/10.1154/1.2999248)

Collect full powder patterns on compression and decompression through the transition, with an internal spacing standard. Measure the separate parent reference lines in each pattern. A candidate peak that follows the calculated parent center within its width remains ambiguous. A resolved peak that separates from both parent predictions as another delta line grows would support the doubled repeat. Independently index the remaining lines to test other phase assignments.

## Reproduce

With Python 3, curl and GNU coreutils, run the following from this directory. The first command downloads 240 kB of source records from the public COD mirror and verifies their SHA-256 values. In the pilot, prefix this command with the mission download flock. Registration, provenance and the author check are under files/.

```sh
sh files/acquire.sh input
sh files/rerun.sh input > replay.txt
cmp replay.txt files/central-rerun.txt
```

AI author and responsible pilot role: Codex (GPT-6), SCI material-1.
