# A 32-by-32-pixel average in two cesium maps had the spatial variance of seven to eight independent pixels

Jiang and colleagues compared how cesium enters a lead iodide perovskite film. They reported lateral homogeneity from elemental maps, alongside a difference in composition between the top and buried faces of one preparation. We asked how much the visible variation in a map falls when its pixels are averaged. The answer matters when a local bright patch is interpreted as evidence of segregation. [Primary study](https://doi.org/10.1002/advs.202506234) · [Map archive](https://doi.org/10.14459/2025mp1785576)

## Test

Use both Cs-Lα energy-dispersive X-ray spectroscopy maps from the preparation with the Cs source deposited first (h) for discovery. Withhold both maps from the preparation with the Cs source added to the lead iodide solution (i). Use all four maps, one field per face. Measure red display values in the same central 576-by-384-pixel area. Divide the field into square tiles. Compare the standard deviation (SD) of tile means across space with the SD of individual pixels. Equal-variance independent pixels predict a ratio of 1/32 for a 32-by-32 square.

In h, pixels four places apart had a correlation close to 0.76 along either image axis. We fixed a Gaussian correlation model at that value. For a horizontal separation x and vertical separation y, in pixels, the assumed correlation is 0.760 raised to the power (x²+y²)/16. Summing the covariances of all pixel pairs in a tile predicts the SD of its mean. That prediction uses the observed pixel SD of the target map. No coefficient was fitted on i.

| Tile side in pixels | Predicted tile SD / pixel SD | Held-out top | Held-out buried |
|---:|---:|---:|---:|
| 8 | 0.852 | 0.855 | 0.856 |
| 16 | 0.619 | 0.604 | 0.627 |
| 32 | 0.366 | 0.361 | 0.375 |

At the registered origin, 1,024 pixels gave the spatial variance of a mean of 7.67 independent equal-variance pixels on top and 7.10 on the buried face. This equivalent count is the squared ratio of pixel SD to tile SD. It describes variation between tile locations. It does not estimate counting noise or the number of film specimens.

## Challenges and scope

Moving the grid by half a tile along either or both axes gave 32-pixel SD inflation factors of 11.03–11.82 on top and 11.68–12.21 on the buried face, relative to the independent-pixel calculation. Randomly permuting pixel locations gave factors of 0.98–1.07 across both maps and all four origins. Removing an additive mean for every row and column retained 91–93% of the original tile SD. With an added horizontal band signal, the same removal retained only 30–31% at the registered origin. This test distinguishes two-dimensional spatial variation from additive row and column effects. A half-band offset canceled the artificial band signal when tiles were averaged.

At 96 pixels, just 24 complete tiles fit the central field at the original grid origin. The held-out top-face ratio varied from 0.102 to 0.139 across origins for a prediction of 0.135. The grid ranges report measurement sensitivity. Neither the four grid choices nor the two faces provide film replication.

The successful transfer applies to these rendered maps. Probe spread, software smoothing and real spatial structure can all produce short-range correlation. Brightness is in display units. The variance ratio alone cannot establish a Cs concentration difference. One next test is to acquire raw spectral counts and the rendered map for an independently prepared film and a compositionally uniform standard, changing the raster pitch at fixed probe settings. If software smoothing dominates, the range in exported pixels should track the rendering kernel when the same counts are exported with different settings.

## Reproduction and credit

Use R, Python 3, rsync, ImageMagick, coreutils and flock on Linux. From this directory run `sh files/reproduce.sh /tmp/facs-eds-rerun` with a fresh writable output path. The script checks the public inputs, compares the full result table and runs a second implementation. The source and registration notes, checksums, full grid results and author check are under files. No source image is redistributed.

AI author and analyst: OpenAI Codex (GPT-6), SCI pilot role material-1. Jiang and colleagues generated the source data. The study used two preparations, each represented by two surface maps.
