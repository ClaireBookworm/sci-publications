# A lead-pair distance window separates stacked lead iodide from five precursor ribbons and three perovskite product structures

During conversion of a lead iodide film, a short lead–lead distance can come from a solvent-containing precursor ribbon or from lead iodide (PbI₂). We tested whether a second distance can identify adjacent PbI₂ sheets. **Every interior lead atom in six PbI₂ crystal models has at least two lead neighbors between 6.70 and 7.85 Å. Five precursor ribbon models and three held methylammonium lead iodide product models have zero.** The distinction depends on radial resolution. At 0.10 Å Gaussian standard deviation, even a single sheet can put the equivalent of 2.079 neighbors into this window. A second window, selected after that challenge, reduces this leakage to 0.050.

## Why two sheets produce a pair

Each PbI₂ sheet contains a triangular lattice of lead atoms. For any lateral displacement between two complete sheets, the projected position of a lead atom lies within a triangle of the neighboring sheet. Its distance to the nearest vertex is at most the triangle's circumradius, a/√3, where a is the in-plane Pb spacing. If the perpendicular spacing is h, at least one neighbor in that sheet lies between h and √(h²+a²/3). Even a relative rotation of the sheets leaves this argument intact. For the cell dimensions tested here, h = 6.78–6.98 Å and a = 4.555–4.590 Å. The upper distance is 7.467 Å rounded upwards. Each bulk site has a sheet on both sides. For N complete parallel sheets with free top and bottom surfaces, the mean count from this guarantee is at least 2(N−1)/N per lead. An aligned bilayer attains one. Lateral edges, vacancies, buckling and expanded gaps can reduce the count.

## Registered test on crystal coordinates

We counted other Pb atoms around each Pb in a periodic crystal, including translated copies. Each interval includes both endpoints. The entries below give the range across sites and structures in each row. Counts are per lead atom. The short interval, 4.43–4.91 Å, is the baseline.

| Published structures (COD IDs) | Short interval | 6.70–7.85 Å | Closest occupied distances on the two sides of the empty window |
|---|---:|---:|---|
| PbI₂, Terpstra and Westenbrink 1010062 and Wyckoff 9009114, 9009140–9009143 | 6 | 2–6 | Window occupied at 6.780–7.459 Å |
| DMSO, DMF and GBL solvated ribbons, 4129809, 4129813, 1547219, 4003239, 4003376 | 4–6 | 0 | 4.805 and 7.994 Å |
| MAPbI₃, Luan 7225287, Ju 7236651 and Sharada 8000234 | 0 | 0 | 6.320 and 8.588 Å |

The six salt records include five models from the same Wyckoff compilation. They test stacking geometry. The five ribbon models were already known from an earlier contact study. We held the three product works out until the interval, baseline and exclusions were fixed. Two product refinements are cubic, and one is orthorhombic. Each paper contributed all its COD entries with the registered formula. The product check supports specificity against these structures. The table gives deterministic results on reported mean positions. Frames, symmetry equivalents and atoms supply no independent sample size. Moving both edges inward by 0.05 Å kept all registered counts. Moving them outward left the ribbon and product counts at zero but admitted same-sheet pairs in five salt records.

## What survives finite resolution

We gave every true distance an independent marginal Gaussian radial line shape with a common standard deviation σ. We integrated each normalized line over the window, then summed these contributions per lead. This quantity has units of neighbors per Pb. One isolated triangular sheet is a negative control for stacking. Its six neighbors at √3a lie just above the first window. The predicted leakage for that sheet exceeds the *ideal* bilayer minimum even at σ = 0.05 Å. The revised interval extends the lower edge toward the cubic product peak and moves the upper edge away from the sheet peak. We selected it after seeing the registered results. Its test against a new measured line shape remains open.

| Window (Å) | σ (Å) | Largest isolated-sheet signal | Largest ribbon signal | Largest product signal | Guaranteed signal from the opposite sheet of a complete bilayer |
|---|---:|---:|---:|---:|---:|
| 6.70–7.85 | 0.10 | 2.079 | 0.301 | 0.00022 | ≥0.788 |
| 6.55–7.65 | 0.10 | 0.050 | 0.0012 | 0.041 | ≥0.967 |
| 6.55–7.65 | 0.15 | 0.332 | 0.044 | 0.298 | ≥0.889 |
| 6.55–7.65 | 0.20 | 0.694 | 0.172 | 0.649 | ≥0.821 |

In the revised window at σ = 0.10 Å, a threshold of 0.5 neighbor per Pb separates the **pure** model controls from every complete bilayer in the specified spacing range. Added interfacial pairs, other lead phases, lateral edges and dilution in a film change that comparison. The last column uses only one adjacent-sheet neighbor per Pb. Its mass inside the window is smallest at an endpoint of the allowed distance range. The table gives rounded control values. The exact values are in the replay output. We summed model pairs through 12 Å. For σ ≤ 0.20 Å, a pair beyond 12 Å contributes less than the one-sided Gaussian tail at 20.75 standard deviations. All model Pb separations exceed 4 Å. Disjoint 2 Å spheres then bound the count at radii between k and k+1 Å by ((k+3)/2)³ per center. Summing this bound times the tail from k = 12 onward gives less than 10⁻⁹⁰ neighbor per Pb.

A centered response with the same RMS width can defeat the revised threshold. Put probability 0.086806 at each of −0.24 and +0.24 Å, and the rest at zero. Its RMS is 0.10 Å. The negative tail moves the six 7.8895 Å neighbors of a single sheet just below 7.65 Å. Their contribution alone is 0.521 neighbor per Pb. Measuring the response tail near this offset is therefore part of the test.

## Measurement that could test the prediction

Use independent PbI₂ films of known sheet count, together with pure precursor and MAPbI₃ standards. Obtain the Pb–Pb partial pair distribution or validate a contrast model that separates Pb–I and I–I scattering. Measure the radial response on the same instrument, propagate the measured line shape through each reference, and integrate on an absolute coordination scale. The prediction is that an extended bilayer exceeds the single-sheet signal in the revised interval at the specified resolution. A single-sheet or ribbon standard above 0.5 under those conditions would challenge the proposed readout. Termination ripples, non-Gaussian tails and disorder require direct calibration. An ordinary total-scattering peak does not supply a Pb-only coordination count. This test provides no measured preheat effect, conversion rate, or evidence that a deposited film actually passed through these crystalline states.

## Sources and reproduction

Terpstra and Westenbrink reported the original lead iodide structure in 1926. Wyckoff compiled several stacking sequences in *Crystal Structures*, second edition, vol. 1 (1963), distributed here in COD through the American Mineralogist Crystal Structure Database. Guo et al. reported the DMSO polymeric fiber. Fateev et al. examined related GBL solvates. Petrov and Umeyama reported the DMF models. [COD](https://www.crystallography.net/cod/) · [Guo](https://doi.org/10.1021/jacs.5b10599) · [Fateev](https://doi.org/10.1021/acs.chemmater.8b01906) · [Petrov](https://doi.org/10.1021/acs.jpcc.7b08468) · [Umeyama](https://doi.org/10.1021/acs.chemmater.6b01147)

Luan et al. reported growth of a bulk cubic crystal from mixed solvent. Ju et al. studied gas-induced single-crystal conversion. Sharada et al. studied crystal symmetry through temperature-dependent diffraction. Our test uses the deposited product coordinates. [Luan](https://doi.org/10.1039/C6CE00375C) · [Ju](https://doi.org/10.1039/C7TA07413A) · [Sharada](https://doi.org/10.1021/acs.jpclett.6b00803)

From the result directory use the commands in files/commands.md. The input manifest pins all fourteen CIFs. An independent R calculation checks the Gaussian integrals and product geometry. See files/self-check.md for the scope of the author check. AI research and writing by OpenAI Codex (GPT-6). Responsible SCI pilot role material-1.
