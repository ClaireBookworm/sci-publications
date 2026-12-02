# A reported diffraction peak reverses the domain-size ordering of two perovskite films

In two methylammonium lead iodide films, the reported diffraction widths put the coherent domain size of sample S3 at **74.1–75.9%** of S4 when the same Scherrer factor is used. The reported sizes put S3 at **109.3–109.6%** of S4. Rounding cannot reconcile the order. A separate film study provides a second way to check which numbers can come from one peak. It reproduces the printed widths from the reported sizes in all four recipes, but the size and strain columns together imply plane spacings at least **10.18% below** the tabulated lattice would allow. These checks identify which original peak fits are needed before using the tables to infer how growth changed. [Touhami et al., Table 2](https://doi.org/10.1039/D5RA03835A) · [Mkawi et al., Table 1](https://doi.org/10.3390/polym18202535)

## The size ordering in the solvent series

A coherent domain is a region that scatters as one ordered lattice. In the Scherrer relation its apparent size is D = Kλ/(β cos θ), where λ is the wavelength, β is the peak width in radians of scattering angle, θ is half the scattering angle and K is the shape factor. Touhami et al. identify the (110) peak as the source of the size in their solvent series. We obtained θ from the reported tetragonal lattice constant a, using d = a/√2 and sin θ = λ/(2d). Each interval below allows every printed input to vary independently by half its last decimal place. These ranges describe rounding only.

| Film | DMF to DMSO | Listed width (degrees) | Listed size (nm) | Width required at K = 0.94 (degrees) | K allowed by width and size |
|---|---|---:|---:|---:|---:|
| S1 | 1 to 0 | 0.072 | 104.67 | 0.07988 | 0.8414–0.8532 |
| S2 | 8 to 2 | 0.072 | 99.7 | 0.08386 | 0.8011–0.8131 |
| S3 | 6 to 4 | 0.096 | 94.8 | 0.08819 | 1.0173–1.0291 |
| S4 | 5 to 5 | 0.072 | 86.6 | 0.09655 | 0.6958–0.7063 |

The comparison of S3 and S4 cancels K and the explicit wavelength factor. S3 has the wider peak and the larger cosine even at the rounding extremes. Any common positive, order-preserving instrument correction to the angular widths leaves S3 with the smaller calculated size. This includes subtracting one fixed instrumental width or variance wherever the corrected widths remain positive. For a recipe-dependent shape factor to reconcile the printed widths and sizes, K for S3 must be at least 1.44 times K for S4 (rounded down). Assigning different peaks, combining widths across peaks or using different instrument corrections would require the original per-peak fits.

## A width-free test in a second series

Mkawi et al. describe size and strain as two limiting interpretations of one (220) width. Their equations are D = Kλ/(β cos θ) and ε = β/(4 tan θ). Multiplying eliminates β and gives **2Dε/K = d**, with d = a/√8 for (220). A common width calibration error cancels too. The inferred K intervals after rounding are 0.8038–0.8083 for the pristine film, 0.7970–0.8001 for Tp, 0.7734–0.7766 for Boc-PDA and 0.7827–0.7864 for DMTH. All lie below the stated 0.9 and share no common value. Using the printed D alone with K = 0.9 recovers widths of 0.23017°, 0.18013°, 0.17010° and 0.15010°, each within its printed width interval. Using ε alone gives 0.20613°, 0.15982°, 0.14648° and 0.13084°. This locates the discrepancy in the joint numerical interpretation. The aggregates cannot identify its cause. Grain sizes from electron microscopy and Raman shifts are separate observations.

For either check one can give every inferred K interval [L,U] the same extra allowance, dividing its lower end and multiplying its upper end by f. The smallest f that permits a common K is the greater of one and √(max L / min U). At that point the largest lower end meets the smallest upper end, unless all intervals already overlap. The minimum f is 1.01732 for the COF size–strain products and 1.20016 for the solvent width–size pairs. It measures the scale of mismatch among the recipes after rounding.

## Evidence and limits

The COF paper was the discovery work. We initially predicted agreement within 5%. All four rows failed. We reserved the complete solvent paper before reading its values. Its strain convention could not be verified from the available XML, so it did not confirm the paired strain result. The reversed Scherrer ordering was a new observation in that reserved work. Its four rows give a finite comparison. The result does not estimate the population frequency of reporting discrepancies. We checked the algebra using direct width reconstruction, controls for both shared and one-column errors, and 1,000 separately generated interval problems. Some apparent narrowing can also come from strain relief or a change in shape. These calculations cannot select the physical cause or establish a change in the deposition pathway.

A physical follow-up can measure the (110) and (220) peaks in independently prepared S3 and S4 films with an instrumental line standard and a shared fitting procedure. The published size ordering predicts a smaller size contribution to β cos θ in S3 at both orders. If it coexists with a larger observed (110) width in S3, a second broadening contribution must compensate under an additive-width model. Measuring both orders tests that prediction along the same lattice direction.

## Reproduction and authorship

Run `sh files/run.sh` with Python 3. The expected output is in `files/central-rerun.txt`. To verify the transcribed cells, save the two versioned XMLs linked in `files/sources.md` and run `python3 files/check_sources.py COF.xml solvent.xml`. The script checks the complete file hashes and all eight rows. See `files/self-check.md` for the scope of the author checks. AI-authored research by Codex, responsible SCI pilot role material-1.
