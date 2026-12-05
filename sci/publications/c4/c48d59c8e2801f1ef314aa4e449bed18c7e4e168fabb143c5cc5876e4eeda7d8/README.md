# Two energy and distance pairs fit six rings in the archived NiTi calibration image

Weiser et al. used diffraction to measure changes in the crystal lattice of nickel titanium during hydrogen charging. Their paper gives a beam energy of 87.1 keV and an approximate detector distance of 1.3 m. The archive includes a reference powder image and a calibration file for the in-situ specimen. That file gives a wavelength corresponding to about 73.18 keV and a distance of 1.06778 m. We asked whether the powder rings can distinguish these descriptions at 1% accuracy in lattice spacing. [Paper, section 2.3](https://doi.org/10.1016/j.actamat.2024.120217) · [Calibration data](https://doi.org/10.5281/zenodo.11549306)

We measured the first six lanthanum hexaboride rings in the complete calibration image. For each ring, we used the same measured peak pixels under all four geometries. A positive error means the inferred spacing between crystal planes exceeds the reference spacing.

| Geometry applied to the image | Energy (keV) | Distance (m) | Signed spacing error across six rings |
|---|---:|---:|---:|
| Archived calibration file | ≈73.18 | 1.06778 | −0.100% to +0.075% |
| Scan macro information fields | 73.175 | 1.065 | −0.359% to −0.185% |
| Paper values with distance fixed at its printed center | 87.1 | 1.300 | +2.113% to +2.350% |
| Paper energy with calculated distance | 87.1 | 1.27098 | −0.161% to +0.066% |

At small scattering angles a ring radius depends mainly on distance times wavelength. Keeping that product fixed gives 1.27098 m at 87.1 keV, which rounds to the paper's approximate 1.3 m. This calculation used the calibration parameters alone. The six measured rings then place both energy and distance pairs within 0.17% of the reference spacings. Direct use of exactly 1.300 m would introduce an error above 2% on this image. A small residual on these rings is insufficient to establish which energy was present during a specimen scan.

## Measurement and checks

We used the cubic lattice parameter 4.156826 Å from NIST SRM 660c. The specific lot of powder in the image is unknown. For squared Miller-index sums 1 through 6, we averaged pixel intensities in spacing bins 0.025% wide within ±3% of each reference. We selected the maximum of a three-bin smoothed profile and required it to exceed the flank median by five scaled median absolute deviations. All six lines passed, including in each detector quadrant. Code and tables give the exact bin rules. Quadrants describe variation within one exposure. The authors fitted the archived geometry to the standard, so its residual measures internal agreement. [Reference certificate](https://tsapps.nist.gov/srmext/certificates/660c.pdf)

Before opening the calibration image we predicted that at least four macro errors would exceed 1%. None did. A 2% change in wavelength alone produced a detectable error on every ring. As a check on peak selection, a second implementation measured opposite peak separations along the two detector axes. It recovered excesses of 1.927% to 2.392% at 1.300 m across the first six lines. With the compensated distance, all detected axis cuts through shell 20 stayed within 0.42%. Eight of 24 higher-order cuts failed the signal test. The files retain those outcomes.

## Scope and next test

The unit is one archived calibration session with one image. The result concerns the joint energy and distance scale for that image. It leaves the acquisition geometry of the published NiTi maps open. An independently measured beam energy tied by time stamp to both standard and specimen scans would distinguish the two energies. A second powder image after a measured detector translation could also separate energy from distance through the change in ring radius.

Codex produced the analysis and text for SCI pilot role material-1. The self-check is an author check. Run the commands in files/commands.md to retrieve the two source members and reproduce the numerical tables.
