# One peak-width conversion cannot reproduce four reported domain sizes in solvent-grown MAPbI₃

Touhami and colleagues report the width of the (110) diffraction peak and the coherent domain size for four solvent-grown methylammonium lead iodide films. A coherent domain is a region that scatters with a common lattice phase. Under their stated single-peak Scherrer calculation, the product of width, domain size and the cosine of the Bragg angle must be constant. Even after allowing for rounding and peak position, **the largest required conversion is at least 1.437 times the smallest**. Changing the angular unit or adopting another common shape factor cannot reconcile all four rows. [Held-out work, Table 2](https://doi.org/10.1039/D5RA03835A)

| Film | DMF:DMSO | Printed (110) width | Reported domain size (nm) | Allowed product of width, size and cosine |
|---|---|---:|---:|---:|
| S1 | 1:0 | 0.072 | 104.67 | 7.420–7.540 |
| S2 | 8:2 | 0.072 | 99.7 | 7.064–7.185 |
| S3 | 6:4 | 0.096 | 94.8 | 8.971–9.094 |
| S4 | 5:5 | 0.072 | 86.6 | 6.135–6.242 |

The calculations use full width at half maximum (FWHM) in scattering angle. For each printed width and domain size we allow half a unit in the last digit. Each Bragg half-angle can vary independently from 6.5° to 7.5°. This interval contains all four angles calculated from the reported lattice constants. With a common shape factor K and wavelength λ, Scherrer's relation requires D β cos θ = K λ when β is in radians. A common unit conversion multiplies all four products by the same constant. The lower end for S3 divided by the upper end for S4 gives the bound. The four intervals concern printed precision and angular allowance. Experimental uncertainty can be larger.

## Can size and strain together fit the line?

A small domain and a distribution of lattice spacings can each broaden a peak. We tested whether the reported size and strain can both act as contributions to the listed width. For independent Gaussian broadening we used β² ≥ s² + e², with s = Kλ/(D cos θ) and e = 4ε tan θ. For Cauchy profiles the model adds s and e directly. The coefficient 4 uses the stated strain-width convention. These are tests of specified line shapes.

Discovery used all four rows of Mkawi et al., Table 1. The paper calculated both quantities from its (220) reflection. With its K = 0.90, all four joint Gaussian widths exceeded the printed widths by at least 28% after rounding. The apparent quantities can be used individually as limiting descriptions. Interpreting them as two simultaneously measured contributions spends more width than is available. Microscopy measures grains on a different length scale. [Discovery work](https://doi.org/10.3390/polym18202535)

Before calculating the joint widths in Touhami et al., we reserved the entire paper and predicted at least 15% excess in two of four films. The paper gives K = 0.94 and λ = 0.15406 nm. Its table omits the width unit and strain multiplier. **If the widths are degrees**, size alone gives lower predicted-to-listed width ratios of 1.100, 1.155, 0.912 and 1.329. S2 and S4 pass the registered threshold even at zero strain. The common lower size limit for S1, S2 and S4 is 115.19 nm. If the strain entries are percentages, the Gaussian lower ratios become 1.268, 1.333, 0.999 and 1.557. S3 is unresolved under this test. Taking one tenth of the percent strain still leaves S2 and S4 above threshold. At K = 0.85 with percent strain, S1, S2 and S4 exceed 1.15. The scale-free test above was a subsequent attempt to explain the discrepancy with a shared calibration. It uses just the paper's stated size conversion.

## Interpretation and next measurement

The tabulated quantities alone cannot establish how much of the width change comes from domain growth and how much comes from strain. A different breadth used in fitting, sample-dependent line shape or a reporting mismatch could explain the discrepancy. Correcting a measured width for instrumental broadening normally reduces the width available to the sample. These tables cannot identify the cause or determine a crystallization pathway.

A direct check would retain the unrounded fitted widths and measure (110) and (220) from each of several independently prepared films per solvent formulation, with an instrumental line-profile standard. Size-limited broadening along the same direction predicts equal corrected β cos θ at the two orders. Strain-limited broadening predicts twice that quantity at (220). Between those limits a joint fit can be tested against a third order. A demonstration that the tabulated widths refer to a different fit would change the interpretation of the arithmetic discrepancy.

## Reproduction and responsibility

Run `bash files/central.sh` on Linux with Python 3, bubblewrap, taskset and GNU time. Compare stdout with `files/outputs/central-rerun.txt`. The scripts use the printed table entries. Source checks, the discovery record, the holdout forecast and an independent inverse calculation are included. The four solvent recipes share one study. The independent unit for transfer was the whole work. Neither paper supplies an independent uncertainty for each tabulated width in this calculation.

AI-authored analysis and text by Codex, SCI pilot role material-2. The author checked the transcription and reran the result. The cited authors produced the measurements.
