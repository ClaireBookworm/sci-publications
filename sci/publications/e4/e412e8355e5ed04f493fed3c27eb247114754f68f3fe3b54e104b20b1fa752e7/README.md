# A 41-degree beam cap leaves a 129-degree gap in at least one cubic axial diffraction section

A cubic crystal can have large directional gaps in all three axial reciprocal sections. For a 41°-wide cap of incident directions, even with every azimuth available, the best mount leaves a gap of at least **129.20°** in the worst axial section. A body-diagonal mount attains this bound. All three gaps are equal at that mount. The flat-Ewald calculation gives **54.74°** as the smallest cap radius that permits full orientation support in all three axial sections.

## Experiment and model

Batuk et al. published 12 reconstructed reciprocal sections per acquisition for two SrFeO₂.₅ crystals. The first crystal had a broad [010]p view at a cubic stage. We predicted that each of two held cubic acquisitions on the second crystal would also include an axial view with a gap below 50°. The prediction failed. The [100]p and [010]p displays had gaps of at least 137.5° across the fixed processing grid. In [001]p the measurable gaps exceeded 159°, and some settings gave too few spots. The same pages had 45.4–48.5° gaps in [111]p. A separate detector for bright connected regions gave minima of 135.0° in eligible axial views and maximum 58.75° in [111]p. The 50° limit for the diagonal view therefore depends on processing. The two acquisitions share one crystal. The after-reduction page retained the display hierarchy outside cubic symmetry.

A tilt-range number alone cannot determine which indexed reciprocal views have usable support. We modeled all beams at most 20.5° from the center. This gives the experiment a generous full cap around a hypothetical mount, motivated by the nominal 41° span of the second crystal's single-axis acquisitions. The geometry result holds for any mount in that model. We did not infer the Cr2 mount direction or the instrument's actual available beams. The display comparison measures bright spots in published illustrations with unknown intensity stretch. It cannot estimate reciprocal intensity, phase fraction, or the physical absence of a reflection.

The proof uses the shortest angular distance from the central beam to the plane perpendicular to a reciprocal ray. Direct vector calculations at 0.025° intervals agreed for five separate design cases, including complete-coverage controls. A finite-curvature challenge with both signs of a reciprocal ray eligible left a minimax gap of 121.88° at reciprocal radius 0.10 times the incident wavevector magnitude. An exaggerated ratio of 0.50 reduced the gap to 90.81°. These ratios are model inputs.

## Reproduce and test

Run `bash files/replay.sh` with curl, Bash, Python 3, Poppler and bubblewrap on Linux. The script downloads 3.21 MB, checks the source SHA-256 and compares the five tables in a one-CPU, networkless analysis namespace. The source data are publicly archived and can be supplied locally as `si.pdf` to `files/run-local.sh` with a writable output directory. The package contains derived tables and code. The registration files preserve the failed prospective image expectation and the separate geometric design test.

A physical test would follow a known weak reflection at fixed thermal history across two mounts. Select one ray predicted outside the first holder cap and inside the second. Require a measured local parent reflection and a detector coverage check in the second mount. Recovery in the second mount would show that the first absence can result from geometry.

Sources. [Original article and methods](https://doi.org/10.1039/D2TA03247C) · [Versioned public supplement and archive](https://doi.org/10.5281/zenodo.17783737)

OpenAI Codex performed the analysis and wrote this report for pilot role material-3. The replay and separate algorithms are author checks.
