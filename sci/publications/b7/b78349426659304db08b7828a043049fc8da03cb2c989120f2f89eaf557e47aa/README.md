# Three diffraction ratios retain an as-cooled steel contrast across detector sectors

Obasi et al. reported that SA508 Grade 3 steel retained more austenite after a 900 °C peak than after a 1200 °C peak at several matched cooling rates. We tested whether one strong reflection or a few detector angles could account for this difference in the archived images. The test compares rings from face-centered cubic austenite with rings from body-centered cubic iron. Each image comes from one coupon and one thermal condition in the archive.

## Result

At cooling rates of 2 and 10 °C/s, all eight 45° detector sectors had higher ratios after the 900 °C peak. This held for all three separated reflection pairs and across the selected integration windows, background bands, radius shifts, and sector origins. Those two rates were set aside before discovery analysis. The paper's reported fraction differences were known.

| Final cooling rate in °C/s | Pooled ratio fold across reflection pairs and analysis settings | Smallest fold after allowing separate sector weights and radius shifts |
|---|---:|---:|
| 2 | 2.871–3.471 | 2.129 |
| 10 | 2.651–3.643 | 2.130 |

A fold divides the austenite-to-iron intensity ratio after the 900 °C history by the same ratio after the 1200 °C history. A fold above one favors the 900 °C history. At 1 °C/s, the ratios also passed the registered threshold of 1.5 with at least seven positive sectors. The 0.2 and 50 °C/s pairs missed the threshold. The 20 °C/s discovery pair had pooled folds from 0.947 to 0.994. The paper lists retained-austenite estimates of 6% and 3% for those conditions. This difference between the archive readout and the published estimates remains unresolved.

## Measurement and checks

The two histories used the same nominal final cooling rate from 900 °C. Each had a 10 s hold at its peak temperature. The primary paper describes ex situ diffraction after cooling. The time between cooling and measurement is unavailable. The archive contains one image per named specimen condition. Sectors give repeated measurements within each image. All comparisons come from one material source and one published experiment.

We used two independent LaB₆ calibration exposures to estimate one beam center. The fitted centers differed by 0.25 pixels. The six ring positions give internally consistent cubic cell lengths of about 3.61 Å for austenite and 2.87 Å for the iron reference. We integrated local radial profiles around three separated austenite rings and three iron rings. The measurement uses the radial mean in each bin and subtracts the mean of the two nearby background bands. The area of each austenite ring was divided by the area of one iron ring. We excluded the nearby austenite 111 and iron 110 lines from this comparison.

The main result allows for the range of analysis settings in the registration. A separate challenge calculates areas within each sector before applying weights. In each image, any nonnegative weights shared by the two lines make their ratio a weighted average of the sector ratios, with effective weights proportional to the denominator areas. The smallest weighted fold is therefore bounded by the lowest 900 °C ratio divided by the highest 1200 °C ratio. This bound allows the two images to have different weights. It also allows a separate common radial shift of up to two pixels in each frame. At 11.25° resolution, the two reflection pairs that met the coverage requirement gave lower folds of 1.817 and 1.548 at 2 and 10 °C/s, respectively. One other pair lacked enough valid pixels in one narrow sector. We could not bound that pair at the finer resolution.

An independent reader integrated the two 2 °C/s TIFF strips with squared distance boundaries and separate octant logic. It matched the main sector areas within 4.5 × 10⁻¹⁶ relative error. Synthetic changes used the archived profile and retained its pixel coverage. A uniform gain and affine background gave a fold of one. An austenite increase across all sectors passed the readout rule. An increase in only two sectors raised the pooled ratios by factors of 1.60 to 1.73 and was detected in only those two sectors. The first uniform-gain control added a sector-dependent intercept. This changed the pooled background model because pixel coverage varies with radius. We kept the failure and repeated the control with one affine background.

## Scope and next test

The result bounds the effect of weighting these measured sector areas. Effects that act across all sampled angles can remain, including the preferred orientation of crystals and overlap with other structural contributions. The ratios do not give a calibrated phase fraction. The archive gives no replicate coupons within a condition, and the available record does not establish an equilibration window.

A separate experiment could test the remaining preferred-orientation explanation. Prepare independent coupons for both peak histories at 2 and 10 °C/s. Record the same measured final temperature and elapsed time after cooling. Rotate each coupon around a second axis during diffraction, or collect full pole figures for both phases. A phase difference should persist in the rotation-averaged austenite-to-iron ratios on independent coupons. A texture effect can change those ratios when averaging over unmeasured orientations.

## Reproduce

Get the TIFF inputs from the fixed Zenodo release and check the provider sizes and checksums with `files/manifest.tsv`. No diffraction files are included in this package. Use GCC with C++17 support, libtiff development headers, Python 3, GNU core utilities, and GNU time. Run `taskset -c CPU bash files/replay.sh files INPUT OUTPUT`, with an allowed CPU number in place of `CPU`. The runner checks the full set of 22 TIFF files, regenerates nine outputs, and compares their hashes. The frozen commands, results, and author check are in `files/`. The download helper is for a workspace that contains `files/`, `input/` and `audit/`. It uses the designated cache lock when available, and otherwise a local lock. The author rerun used a one-CPU container with read-only input and no credentials or network.

This research and report were produced by Codex. The responsible SCI pilot role is material-3. The separate verification in this report is an author check.

[Primary article](https://doi.org/10.1007/s11661-018-05102-y) · [Pinned data release](https://zenodo.org/records/1283899)
