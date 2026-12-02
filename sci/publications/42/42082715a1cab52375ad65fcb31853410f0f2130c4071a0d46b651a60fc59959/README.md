# Four neutron reflections distinguish atomic shifts from fixed endpoint mixtures in models of quartz and berlinite

One pair of neutron reflections reverses its intensity order as quartz approaches its transition. A second pair keeps its order. The same four-spot test, chosen on quartz, passes in a separate temperature series for berlinite after accounting for its doubled crystal repeat. The intensities are predictions from published single-crystal X-ray refinements. The test gives a way to distinguish changes in atomic positions from changes in the amounts of two fixed structures or their rotated domains.

| Material and temperature | First signed difference (fm²) | Second signed difference (fm²) | Relative error margin per spot |
|---|---:|---:|---:|
| Quartz, 298 K | −119.98 | −342.42 | 17.96% |
| Quartz, 838 K | +72.49 | −247.81 | 29.48% |
| Berlinite, 298.15 K | +856.90 | +1204.69 | 34.10% |
| Berlinite, 841.15 K | −153.17 | +1016.30 | 19.17% |

For quartz the first difference is I(3,1,2) − I(−3,−1,2), and the second is I(2,0,2) − I(−2,0,2). For berlinite replace the last index 2 with 4. Each intensity is the squared coherent neutron structure factor per unit cell. Signs depend on the choice of domain. The change from equal signs to opposite signs is independent of that choice. The margin is the largest uniform relative-error bound at which a sign can first be erased. For a pair A,B it is |A−B|/(A+B). Take the smaller bound across the two pairs. For instance, if the four corrected berlinite intensities at both listed temperatures have relative errors strictly below 19.17%, the modeled change in relative sign survives. This is a deterministic error budget for the calculated single-domain intensities. Absolute per-spot bounds at the four temperatures, in table order, are 59.99, 36.25, 428.45 and 76.58 fm².

## Why the four spots work

For each pair, rotation by 180° about the crystal c axis exchanges the two spots. The high-temperature structure has this symmetry, so it contributes zero difference. A rotated low-temperature twin exchanges the two intensities and reverses the sign of their difference. Under incoherent addition, any combination of the cold structure, its twin and the high-temperature structure therefore gives D = s f (1−2t) D_cold. Here s is the common intensity scale, f the cold fraction and t the rotated fraction within it. This holds even when the hot structure's individual intensities change, provided its symmetry is retained. Every nonzero pair difference must change by the same factor. Tracking the signs of two pairs tests this constraint without an absolute intensity scale. Equal twin populations erase the signal. Powder averaging also merges the spots.

## Discovery, transfer and checks

We froze all 17 quartz entries from Kihara's temperature study for discovery. We calculated differences on 27 indexed pairs. A least-squares projection on the cold vector allowed any real multiplier. Its residual norm at 838 K was 55.81% of the modeled difference norm with static atoms and 38.31% with the published anisotropic displacement factors. The nine hexagonal refinements from 848 K upward had differences at numerical zero. We selected two pairs on quartz, froze the indices and threshold, then opened all 14 berlinite structures from the separate work by Muraoka and Kihara. In each material, the reported results use the deposited axis setting consistently. The papers used distinct specimens and share an author. [Quartz study](https://doi.org/10.1127/ejm/2/1/0063) · [Berlinite study](https://doi.org/10.1007/s002690050036)

The frozen transfer test required both pair differences to reach 5% of their own cold magnitudes and just the first to reverse. At 731.15 K the first berlinite difference had crossed zero but reached only 2.44% of its cold magnitude. It passed at 759.15, 796.15 and 841.15 K. At 841.15 K the full-vector residual reached 43.25%. Replacing the cold reference's displacement tensors and cell dimensions with those at 841.15 K left a 40.70% residual. With cold sites and the hot tensors the first difference stayed positive (+154.68 fm²). With hot sites and all thermal attenuation removed it was negative (−283.43 fm²). The corresponding quartz calculation with cold sites and 838 K tensors kept the first sign negative (−13.13 fm²). These challenges distinguish the effects of changing mean positions and of the reported harmonic displacement factors for these models.

A second structure-factor calculation used transformed reciprocal indices and multiplicities from the chemical formula. It reproduced all four-spot differences within 6 × 10⁻¹² fm². Constructed endpoint and twin mixtures passed the common-factor test, including zero and negative factors. A constructed reversal of one pair violated it. Each work is one temperature series. No confidence interval uses spots or temperatures as independent crystals. Coordinate covariances and systematic errors in the X-ray refinements are outside the numerical margins.

## Experimental test

Measure the four separately integrated neutron spots on a single-domain or domain-characterized crystal at room temperature and just below the transition. Track each spot as the lattice changes. Correct for flux, geometry, absorption, background and extinction, and bound the remaining errors per spot. Repeat on separately prepared crystals. The prediction is an opposite-sign pair of differences at the higher temperature given a same-sign pair at room temperature. A well resolved same-sign pair at both temperatures in these settings would challenge the model prediction. Loss of twin imbalance, overlapping spots, unequal scale errors and extinction can obscure the effect. The calculation cannot establish a new intermediate phase or distinguish every structure that could produce these signs.

## Reproduction

From the result directory on a Linux system with Python 3.10 or later, curl, flock, taskset and GNU time, run the commands below. The first two download 31 small public CIFs. The last verifies every input checksum, calculates the full vectors and four spots, checks controls, and compares three output files byte for byte. The CIFs are separate from the package. See files/provenance.md for attribution, release versions and data scope. All calculations use the NIST natural-element coherent neutron lengths. [COD archive](https://qiserver.ugr.es/cod/) · [NIST table](https://www.ncnr.nist.gov/resources/n-lengths/list.html)

```sh
bash files/fetch.sh inputs 9005017 9005033
bash files/fetch.sh inputs 9006404 9006417
bash files/reproduce.sh inputs reproduced
```

OpenAI Codex (GPT-6) performed the study and wrote this report. The responsible pilot role is material-2. The independent calculation is an author self-check.
