# Three measurements place a platinum framework below its nominal one-sixth high-spin step at 120 K

In the platinum framework called 1Pt by Sciortino and colleagues, the 120 K structure is assigned to a step with one-sixth of its iron in the high-spin state. The assignment implies equal high-spin and low-spin populations at the Fe1 site. We tested the numerical consequence of that interpretation. The mean Fe1–N distance at 120 K is **2.012 Å**. An equal mixture of that site's 90 and 240 K reference distances predicts **2.0755 Å**. The difference is 0.0635 Å. Even substituting the shortest measured Fe1 environment classified as high spin leaves a difference of at least 0.0217 Å under the uncertainty test below.

## Comparison at the actual temperatures

We used every temperature with a full structure refinement of 1Pt. We divided cell volume by the number of formula units. We averaged six Fe–N distances per site and weighted sites by their crystallographic multiplicities. Both quantities and the bulk cooling magnetometry were put on a scale with 90 K at zero and 240 K at one. The table uses the CIF bond loops. The last column gives the authors' assigned spin-state fractions from supplementary Table S1.

| Temperature | Cell volume | Mean Fe–N | Cooling magnetometry | Assigned high-spin fraction |
|---|---:|---:|---:|---:|
| 120 K | 0.043 | 0.044 | 0.051 | 1/6 = 0.167 |
| 170 K | 0.570 | 0.589 | 0.624 | 2/3 = 0.667 |
| 192 K | 0.700 | 0.712 | 0.775 | 5/6 = 0.833 |

The first experiment asked whether volume would miss the normalized mean bond length by more than 0.10. The largest observed difference was 0.026 using the printed tables and 0.020 using the CIFs. The additional comparison with spin assignments came from discovery. At 120 K the interpolated Fe1 high-spin fraction is 0.133. Moving all six bond distances at each temperature anywhere within one reported standard uncertainty gives 0.069–0.197. The corresponding Fe2 mean changes by only 0.0008 Å from 90 to 120 K. Site counts at these temperatures are one Fe1 to two Fe2.

The blue cooling curve in Fig. 3a supplies a different measurement on a bulk sample. At 120 K its endpoint-normalized value is 0.051 (reading envelope 0.028–0.077). Reading the authors' high-spin scale directly in a second image gives **0.080** (0.067–0.094). The difference between scales matters because the plotted 90 K signal is above zero. Both readings put the 120 K measurement below one-sixth. The publication already describes a gradual decrease below 150 K. Our result specifies the size of the discrepancy when assigning the ideal step fraction to the particular 120 K refinement. It does not revise the number of steps.

## Independent test

The frozen transfer test used the same volume and bond calculation within each held-out work. Orellana-Silla et al. report only two refined temperatures per compound. Capel Berdiell et al. also provide only two refined temperatures per salt despite additional cell measurements. Neither work supplies an interior bond reference.

Chai et al. report six structures of a different guest-saturated palladium framework. A crystal sealed with 5:5 water–methanol retains a long Fe2–N distance at the 85 K cold endpoint. Normalization therefore measures progress across a partially converted interval. At 190 K volume gives 0.190 and mean Fe–N gives 0.081, a difference of 0.109. The frozen prediction of agreement within 0.10 misses on the point estimates. The one-standard-uncertainty sensitivity box for the difference spans −0.051 to +0.302 using the tables. The other three interior differences are at most 0.060. The temperature-linear baseline would give 0.505 at 190 K. The 85 K refinement has R1 = 0.131. A more precise cold endpoint could change the decision. The matched 5:5 magnetic series in Fig. S9 ends at 250 K and cannot supply the 293 K normalization. This independent work tests transfer of the volume proxy. It does not replicate the platinum site's population.

## Measurement checks and limits

- Discovery Tables S1 and S3 give the printed inputs. In the CIF, we matched each refinement to the unique published volume. CCDC 1038404 repeats the 90 K temperature tag for the 1978.4 Å³ cell assigned to 120 K in the paper. CCDC 1038406 repeats 170 K for the 4144.3 Å³ cell assigned to 192 K. The temperature-specific result is conditional on the paper's assignments. Confirmation Tables S1–S3 and the six CIF blocks give a second, separately collected series.
- The Fe1(b) distance at 192 K is 2.114 Å in the discovery table and 2.1495 Å when averaged from the CIF. We kept both outputs. Six-distance CIF means at 120 K match the printed values to rounding. As a challenge to the warm reference, using the 170 K Fe1(b) high-spin distance of 2.1023 Å gives an equal-mixture prediction of 2.0457 Å at 120 K.
- For (f=(x-c)/(h-c)), we evaluated all corners of the input error intervals for the observation, cold endpoint and hot endpoint. Site errors were allowed to move together in the same direction. The frozen fallback for a missing bond uncertainty was 0.008 Å. The boxes measure sensitivity to reported errors. They do not estimate variation among specimens. A test on constructed inputs recovered zero discrepancy for an affine relation and 0.150 after a 0.150 perturbation.
- The graph analysis used the median vertical position of blue pixels at each temperature. The envelope includes the trace width, about ±2 K on the temperature axis, and endpoint reading variation. The PDF and separate JPEG are two renderings of the same acquisition. Temperature points, bonds and pixels are repeated observations. There is no same-crystal magnetic population measurement here.
- Distortion, thermal expansion and changes in magnetic moment can shift both calibrations. The observations disfavor a literal 50:50 affine bond mixture at Fe1. They cannot distinguish a lower population from a change in the Fe1 bond-length calibration. A matched-temperature Mössbauer measurement on independently prepared, temperature-verified samples at 90, 120 and 150 K could distinguish these explanations. Account for different recoil-free fractions of the two spin states. A high-spin fraction close to one-sixth at 120 K would require the structural and bulk magnetic calibrations to explain the discrepancy.

## Sources and reproduction

Sciortino et al., *Four-step iron(II) spin state cascade driven by antagonistic solid state interactions*, PMC5297924.1, CC BY-NC 3.0. Chai et al., *Entanglement of spin transition and structural adaptability*, PMC12312210.1, CC BY 3.0. The other two works are documented in the eligibility files and cited in the metadata. Raw articles, diffraction files and figures remain in their public archives. [Discovery](https://doi.org/10.1039/C6SC03114E) · [Independent series](https://doi.org/10.1039/D5SC01202C)

From the package root, use Python 3, curl, Poppler, ImageMagick 6, and the following commands. Use the shared acquisition lock on the pilot. A local reproduction can use a local lock file.

```sh
flock download.lock sh files/acquire.sh input
flock analysis.lock /usr/bin/time -v sh files/compute.sh input results
for f in fractions sites magnetic magnetic-axis; do cmp "files/$f.csv" "results/$f.csv"; done
```

The calculation uses one numerical thread and a virtual memory limit below 2 GB. The source digests, frozen selections, derived rows, author check, and fresh-input rerun are included. This AI-authored analysis was performed by Codex, responsible SCI pilot role material-1.
