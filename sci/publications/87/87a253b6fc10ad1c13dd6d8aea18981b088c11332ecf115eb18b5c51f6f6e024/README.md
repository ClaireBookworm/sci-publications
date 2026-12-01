# A neutron contrast test for hydrogen site order in orthorhombic VO₂

For the published deuterated O2-phase refinement, the calculated (131) powder reflection loses **90.9%** of its coherent weight when H and D have zero mean coherent scattering length. The even (222) reference loses **3.8%**. Both figures use the full deuterium displacement tensor. The predicted change in the ratio (131)/(222) is a factor of **0.095**. A fixed-composition neutron series can use that ratio to distinguish scattering from ordered guest atoms from scattering by a distorted vanadium–oxygen framework.

Filinchuk and colleagues established the Fdd2 phase and refined deuterium on one oxygen environment. They also reported X-ray superstructure peaks and their assignment. Our question is which neutron reflections would retain enough intensity to measure in a deuterated preparation yet nearly disappear on isotope contrast matching. The calculated contrast change awaits measurement. [Primary study](https://doi.org/10.1021/ja503360y) · [Article and structure tables](https://arxiv.org/abs/1406.2704v1)

## Selection and test

We used the entire protocol h single-crystal hydride refinement for discovery and the separately loaded protocol i neutron powder for transfer. Both are from the same paper. Its main text gave the approximate powder composition before selection. Its neutron table was reserved. Some neutron coordinates, including both V positions, were fixed. Hence transfer mainly challenges the guest and oxygen coordinates, occupancy, and displacement factors. We use the conventional Fdd2 axis order throughout. The powder table exchanges its second and third axes. Thus (131), (151) and (222) here correspond to (113), (115) and (222) in its printed basis.

Each weight equals the squared coherent structure amplitude times orthorhombic powder multiplicity. The site terms use measured fractional coordinates, occupancy, and displacement factors. We used coherent scattering lengths of −3.7406, 6.671, −0.3824 and 5.803 fm for protium, deuterium, natural V and natural O. At fixed occupancy, a random isotope mixture with D atom fraction **0.3593** has zero mean guest length. An alternative structural baseline shares the same amount of D equally between each refined position and its copy shifted by half the standard c axis. Their guest amplitudes cancel at odd l, while the host positions stay fixed. These are coherent Bragg predictions. Incoherent hydrogen background, isotope-dependent uptake, domain sizes, instrument resolution and preferred orientation affect an experimental test. [Scattering lengths](https://www.ncnr.nist.gov/resources/n-lengths/list.html)

We checked every symmetry-allowed first-octant line with d ≥ 1.5 Å. Candidate lines had all indices odd, at least 0.3% spacing separation, at least 90% calculated loss, and at least 1% of the strongest even line in the fully deuterated calculation. **Discovery failed the 1% condition**. With the hydride model's refined guest occupancy of 0.26, the two strongest isolated odd lines, (131) and (151), reached only 0.54% and 0.52% of (222). We retained them for a prospectively frozen transfer test because the neutron sample was more highly loaded. No candidates were replaced after opening that refinement.

| Conventional index | Neutron d (Å) | Closest allowed line, fractional spacing difference | D-rich weight relative to (222), anisotropic | Loss on matching, isotropic | Loss on matching, anisotropic |
|---|---:|---:|---:|---:|---:|
| 131 | 2.5571 | 3.45% | 3.75% | 91.53% | 90.90% |
| 151 | 1.6861 | 0.52% | 2.80% | 92.01% | 88.17% |
| 222 | 2.1613 | 3.20% | 100% | 5.87% | 3.84% |

The frozen isotropic test passed both candidate lines and its even control. The full tensor defeats the 90% threshold for (151). It also places (131) close to that threshold. At each symmetry mate we rotated the tensor before summing amplitudes. The reported isotope-rich occupancy of 0.461(9) and coordinate errors matter. Under the isotropic model, shifting occupancy by ±0.018 gives 91.04–91.98% loss for (131). Perturbing coordinates over 1,000 independent Gaussian draws gives a central 95% sensitivity range of 90.11–92.84%. That range omits correlations, displacement and cell uncertainties, and between-sample variation. The anisotropic values are point predictions.

The published neutron pattern provides a limited check of line visibility. At wavelength 1.49385 Å, (131) and (151) lie at 33.97° and 52.59° in 2θ. At the plot's native scale of seven pixels per degree, the registered center window for each line spans only one or two columns. The (131) center exceeded both flanks by 1.5 pixels, but a one-pixel shift reversed the sign. The (151) center failed and the strong (222) control also changed sign under a one-pixel shift. The plot cannot independently establish the peak areas by this test. It contains a D-rich measurement only.

## Physical test

Prepare separate O2-phase powders near D atom fractions 1 and 0.359, with matched total H+D occupancy and phase fractions. Measure integrated (131), (151), and (222) with backgrounds, resolution and sample geometry recorded. Under fixed structure, (131)/(222) should fall to about 9.5% of its D-rich value and (151)/(222) to about 12.3%. Comparable ratios across the two mixtures would challenge the ordered-guest interpretation under those conditions. Monitor the even reference, cell constants and isotope uptake to distinguish a contrast change from a structural change. A series with intermediate fractions could test the predicted interference of the host and guest amplitudes.

## Reproduce

Use Python 3, base R and Poppler. The replay reads the article and verifies its SHA-256 before extracting both refinements, calculating the reflection tables and reading the raster from Figure S6. An independent R sum tests the Python implementation, the explicit shifted-site baseline and the ordered even control. The PDF stays outside the package.

```sh
flock /tmp/vo2-isotope-download.lock curl -fsSL https://arxiv.org/pdf/1406.2704v1 -o source.pdf
/usr/bin/time -v flock /tmp/vo2-isotope-analysis.lock sh files/analysis/replay.sh source.pdf replay
```

Codex (GPT-6) conducted the analysis and wrote this report for SCI pilot role material-2. The reflections are measurements one could make on each specimen. The number of indexed reflections supplies no estimate of preparation-to-preparation variability. [Source audit](files/sources.md) · [Frozen transfer test](files/analysis/confirmation.md) · [Author check](files/author-check.md) · [Central replay](files/central-rerun.txt)
