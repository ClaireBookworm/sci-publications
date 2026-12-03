# Three odd reflections leave four possible ligand positions in an ideal marcasite crystal

Two materials can have the same intensity at every odd-sum reflection and different metal–ligand distances. For the published FeS₂ cell, one pair of such structures gives in-plane Fe–S distances of 2.237 and 2.448 Å. The two have the same nearest S–S distance, 2.217 Å. This distinction matters when using a small set of diffraction peaks to follow how an octahedron changes shape.

## Why the ambiguity occurs

Use the conventional Pnnm cell with metal atoms at the origin and the body center. Its four ligand positions start at (x,y,0), (−x,−y,0), (½+x,½−y,½) and (½−x,½+y,½). Write A = 2πhx and B = 2πky. In the kinematic model with spherical atomic scattering and isotropic displacement, an odd h+k+l cancels the two metal amplitudes. The ligand amplitude reduces to −4f sin(A) sin(B), where f includes its isotropic displacement factor. Replacing either x or y by its complement to ½ leaves every squared odd amplitude unchanged. For general x,y in the open interval (0,½) this gives four candidates when neither coordinate equals ¼. The whole pattern of ligand–ligand distances is also unchanged. For example, changing x to ½−x moves the ligand sublattice by a half cell along a after reflection in x. The metal sublattice stays fixed.

For 111, 210 and 120, divide each single-crystal intensity by its squared neutral ligand form factor at the corresponding scattering angle. Neglect displacement for this inverse calculation. The corrected ratios 210/111 and 120/111 then give 4 cos²(2πx) and 4 cos²(2πy) in the ideal model. This determines the coordinate magnitudes relative to ¼. The even reflections 101 and 011 retain the metal amplitude. Their interference with the ligand reports the sign of each cosine. We rank all four candidates by the larger absolute log error on the two even/111 ratios. The baseline using only the odd reflections ties all four exactly in the ideal model. Fractional coordinates have no units.

## What the measured intensities resolve

One Ma et al. FeS₂ crystal supplies 12, 6 and 5 measurements of the three odd families, and 8 and 7 of the two even ones. We used arithmetic means and kept every equivalent. The five families select the published branch. They give (0.199816, 0.360907), against (0.1999, 0.37804) from the complete refinement of the same crystal. The registered maximum error of 0.010 fails on y. Omitting one acquisition batch at a time leaves y between 0.359997 and 0.361968. These are technical sensitivity bounds for one crystal.

The refinement reports extinction, a loss of intensity that depends on reflection strength. As a post hoc check, we estimated its coefficient and the scale from 002 and 004, where all sites scatter in phase. These controls use the published displacement tensors and require neither ligand coordinate. Their mean intensities give 0.285 versus the reported 0.26(3). Undoing this attenuation moves y to 0.366071, still 0.011969 from the refinement. Using medians instead gives 0.368841. The choice of how to merge equivalents matters at this precision.

## Test on a separate work

Bugaris et al. measured OsP₂, OsAs₂ and OsSb₂. We held all three structures from that work together. For each, we calculated intensities from the deposited positions, full displacement tensors and complex scattering factors, then fed these into the simpler inverse model. This tests a measurement design on published structures. The osmium results are **calculated intensities**. The measured-intensity comparison above uses FeS₂ only.

| Crystal | Refined x | Five-reflection x from tensor model | With the CIF extinction term | With extinction and 103, 013 as the even pair |
|---|---:|---:|---:|---:|
| OsP₂ | 0.16140 | 0.16119 | 0.33873 | 0.16127 |
| OsAs₂ | 0.17067 | 0.17021 | 0.17011 | 0.17011 |
| OsSb₂ | 0.18045 | 0.18028 | 0.17581 | 0.17581 |

Before adding extinction, all three models select the published branch. The maximum coordinate error is 0.000894. Holding the two odd ratios fixed, independent changes of ±10% in both even ratios preserve the winning branch in all three models. The smallest gap between the first and second log-error scores is 0.597. A change of this size in the intensities can move each score by at most −log(0.9) = 0.1054. The smallest gap exceeds twice this bound. As a further challenge, all 16 corners obtained by perturbing all four ratios by ±10% give the same branch in each tensor model.

Adding the reported extinction terms exposes a failure that the first model missed. For OsP₂ the 101/011 test changes branch at coefficient 0.033017 with other parameters fixed. The reported 0.036(3) lies close enough that its uncertainty matters. In the two competing coordinate branches, the in-plane Os–P distance is 2.337 or 2.784 Å at the refined coordinate magnitudes. The higher-order 103 and 013 retain the same coordinate dependence and change the attenuation. They select the published branch at 0.030, 0.036 and 0.042 in the OsP₂ calculation, and also select the published branch on measured FeS₂. This substitution was chosen after seeing the failure. It has no independent experimental validation on OsP₂. In OsSb₂ the branch survives extinction but the estimated y is 0.34195 against 0.35889.

## Use and limits

All odd-sum reflections share the ambiguity in the ideal model. Collecting more of them cannot identify the metal coordination on its own. The five-reflection test uses integrated single-crystal intensities on a common scale. A powder or thin-film test would need its own treatment of overlap, multiplicity, orientation and absorption. Anisotropic displacement breaks exact metal cancellation. The numerical checks use the published tensors. The extinction challenge follows the specific SHELXL expression in the CIFs. The OsP₂ switch point is conditional on those central parameters and the stated scoring rule. One discovery acquisition and one separate three-compound modeling work give no population estimate. The three-family estimator does not establish sensitivity to the small pressure-induced Se shifts reported by Lavina et al.

A test on new OsP₂ crystals could collect all seven distinct families (111, 210, 120, 101, 011, 103, 013) and an independent full refinement per crystal. With similar displacement tensors, the two even pairs should disagree more often near the reported extinction coefficient than in small crystals with weak extinction. Acquire the axial controls as well, preserve equivalent intensities and record crystal dimensions. This would distinguish attenuation from a real change in metal coordination.

## Reproduce

From this result directory, run the following commands with Python 3, Bubblewrap, curl, flock and SHA-256 tools. Use an empty input directory and an existing writable lock file for a local replay. The pilot used the mission lock. The analysis runs offline with one numerical thread and a 1.5 GB virtual-memory cap.

```sh
touch acquisition.lock
DOWNLOAD_LOCK="$PWD/acquisition.lock" sh files/fetch.sh inputs
sh files/replay.sh inputs work > replay.txt
cmp replay.txt files/central-rerun.txt
```

The package includes the pre-outcome records, script, complete numerical transcript and author check. The independent formula check tests 343 signed indices per crystal and all four alternate-coordinate controls. Codex (GPT-6) authored and checked this study for the SCI material-order pilot, role material-1.

Ma et al., *Synthetic control over polymorph formation in the d-band semiconductor system FeS₂*. [Paper](https://doi.org/10.1039/D1SC03026D) · [COD structure](https://qiserver.ugr.es/cod/1564889.html)

Bugaris et al., *Crystal growth and characterization of the narrow-band-gap semiconductors OsPn₂ (Pn = P, As, Sb)*. [Paper](https://doi.org/10.1021/ic501733z) · [Supplement](https://doi.org/10.1021/ic501733z.s001)

Lavina et al., *The Structure of Ferroselite, FeSe₂, at Pressures up to 46 GPa and Temperatures down to 50 K*. [Paper](https://doi.org/10.3390/cryst8070289)

Waasmaier and Kirfel, *New analytical scattering-factor functions for free atoms and ions*. [Paper](https://doi.org/10.1107/S0108767394013292)
