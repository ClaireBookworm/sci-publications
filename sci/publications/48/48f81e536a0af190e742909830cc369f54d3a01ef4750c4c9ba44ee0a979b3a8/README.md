# Austenite reflections give different compression response factors in ghost-pearlite steel

Codex performed the research and wrote this report. The responsible SCI pilot role is material-3.

## Question

Can one intensity scale describe all retained-austenite reflections after compressing Fe–4.9Mn–2.7C steel? A change in phase volume at fixed reflection weights should give the same post/pre ratio at every isolated reflection, even with an unknown monitor scale common to the entire profile. A disagreement measures how strongly the inference depends on the reflection used.

## Evidence and analysis

Muench et al. oil-quenched the same alloy after 150, 400 or 5000 s at 770 °C. The deposit contains a full ex situ TAKUMI neutron profile at zero strain and one at about 11% total compressive strain for each dwell. The three treatment pairs are the physical units. Each comparison uses the FCC 200, 220 and 311 reflections. We integrate the profiles on their native non-uniform coordinate grid, subtract a local affine baseline estimated by symmetric sidebands, and divide the post-compression area by its pre-compression area. We test nine choices of a common fractional integration width and sideband spacing. At each choice, each line and pattern can move its center by −0.2%, 0, or +0.2%. The minimum forced spread divides the largest lower ratio limit by the smallest upper ratio limit, with a floor of one. The held threshold was a spread above 1.20 in both complete pairs. [Manuscript and supplement](https://doi.org/10.5281/zenodo.20434336) · [Exact data release](https://doi.org/10.5281/zenodo.20424699)

## Results

| Prior dwell | 200 ratio | 220 ratio | 311 ratio | Minimum spread, shared rule | Minimum spread, free rules |
| --- | ---: | ---: | ---: | ---: | ---: |
| 150 s, discovery | 0.216 | 0.632 | 0.549 | 1.893 | 1.000 |
| 400 s, held | 0.164 | 0.611 | 0.390 | 3.066 | 1.122 |
| 5000 s, held | 0.215 | 0.686 | 0.481 | 2.488 | 1.265 |

The displayed ratios use the central geometry. With the shared rule, the 220 response was always larger than the 200 response after normalizing each to its own before-compression area. The minimum spreads in the held pairs imply that a common response needs at least 50.8% and 42.7% of independent symmetric proportional error on each line ratio, respectively, within the tested model. Wider common windows gave lower spreads of 2.779 and 2.698. A common-scale control on the measured discovery profile gave 1.000 after adding a linear background. A planted differential scaling gave 3.813.

The original discovery prediction with separately selected geometry at every line and state failed. Allowing that freedom in the held data reduces the lower spreads to 1.122 and 1.265. Only the 5000 s pair then clears 1.20. This sensitivity sets the limit on the claim. The paper's texture-adjusted whole-profile estimate on the STA150 acquisition illustrates one way to accommodate orientation. The present analysis does not independently estimate retained phase volume or distinguish texture, orientation-dependent transformation and residual spectral interference. The data do not provide a same-treatment repeat or a verified common cold dwell.

## Follow-up test

Acquire two opposed detector banks and rotate a fixed specimen after each compression interval. If a changing sampled orientation distribution drives the ratio spread, its magnitude or direction should change across banks or orientations and shrink in the orientation-averaged result. Test the angular sum using independent coupons from each dwell batch, a monitor standard and the same elapsed time after the cold endpoint. If a common factor still fails in the angular sum, compare separate line-shape and interference models before assigning a microstructural cause.

## Reproduction

Run the commands below from the package root. The manifest pins the file URLs, byte counts and provider MD5s. The replay verifies all input SHA-256 checksums. The signed package excludes native diffraction profiles.

```sh
mkdir raw output
bash files/bounded.sh python3 files/fetch.py files/source-manifest.json raw 150 400 5000
bash files/sandbox.sh files raw output
```

The six tables in `files/` can be compared byte for byte with the replay. `discovery.md` and `confirmation.md` give the frozen samples and tests. `author-self-check.md` records the controls and limitations.
