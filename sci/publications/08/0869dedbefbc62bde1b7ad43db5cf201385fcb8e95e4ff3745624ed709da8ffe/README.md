# A temperature shift misses part of the 300M heating contraction

In two 300M steel coupons from the same deposited wall, the heating contraction at 1 °C/s was 16.55 °C wider than at 0.01 °C/s. Width was measured in recorded temperature between the half-depth crossings of the length-versus-temperature slope trough. Aligning the first crossing with a rigid temperature shift therefore misses the second by 16.55 °C under the central analysis. The widening stayed above 9.57 °C after changing analysis settings and allowing each of the four crossing temperatures to move independently by 1 °C. A second held pair, at 0.2 and 10 °C/s, differed by 1.65 °C centrally. The forecast of widening by at least 5 °C in both pairs failed.

## Test

Taylor et al. observed that both austenitisation boundary temperatures increase with heating rate. We asked whether one temperature shift would carry the interior contraction shape with them. A shifted slope trough keeps its width. A positive length gain and an added affine thermal expansion term also keep this width if the reference slope is sampled on a linear part. See Taylor et al., Methods §II-B, Table III and Results §III-C. [Primary paper](https://doi.org/10.1007/s11661-026-08241-9)

We used the complete native traces of seven cylinders, each with a programmed peak of about 871 °C and an ensuing one-hour hold. All came from one wire-arc additively manufactured wall. Each temperature point belongs to its cylinder. There was one cylinder per rate. The five held records were opened after freezing the analysis. [Pinned CC BY 4.0 release](https://doi.org/10.5281/zenodo.17288543)

For each native heating trace we interpolated the first upward length crossing at each integer temperature. We computed the slope with a centered 6 °C secant and fit a reference slope over 850–860 °C. The trough is the lowest slope within 728–846 °C. The closest crossings to either side at half depth give the width. We varied the reference window, secant and relative depth. Independent settings in a pair always shared the relative depth. Each reported tolerance range is deterministic.

| Pair by nominal rate | Slow width | Fast width | Fast minus slow | Range with independent settings and coordinate allowance |
|---|---:|---:|---:|---:|
| 0.1 and 100 °C/s, discovery | 30.48 | 38.63 | +8.14 | +1.81 to +16.35 |
| 0.01 and 1 °C/s, held | 19.46 | 36.02 | +16.55 | +9.57 to +24.51 |
| 0.2 and 10 °C/s, held | 37.55 | 39.20 | +1.65 | −7.01 to +7.78 |

All table values are in °C. The descriptive 0.5 °C/s coupon gave 37.25 °C.

## Checks and limits

An earlier two-reference index failed in the 100 °C/s discovery coupon because its extrapolated reference lines nearly crossed. We replaced it before opening held traces. The final method detected a planted 13.91 °C widening. A planted 30 °C translation with changed length gain and slope changed the central width by less than 0.001 °C.

After seeing the held contrast, we tested low-temperature reference slopes and wider secants with a separate full-trace decoder. This changed the main held contrast to 16.32 °C centrally and kept it above 8.42 °C with the same coordinate allowance. All alternate settings were supported in the held coupons. Six alternate settings lacked a supported crossing in the 100 °C/s discovery trace. A second set of plants showed that the pre-trough reference can change width slightly under a true shift and that added curvature changes the reported width. The first-pass decoder independently recovered every primary landmark. Fresh public downloads reproduced six tables byte for byte.

These are widths of a dilatometer feature. Temperature gradients, fixture response, overlapping contractions and rate-dependent thermal backgrounds remain possible. The source paper also identifies an induction effect near 740 °C. The observed widths do not measure phase fractions. One wall and one cylinder per rate provide no population estimate. A future test should randomize the 0.01 and 1 °C/s runs across several walls, record temperature at two axial positions, measure the fixture background and collect synchronized diffraction across the trough. If the difference reflects a wider austenite formation interval, diffraction phase-fraction landmarks should also move farther apart at 1 °C/s after correction using specimen thermometry. If the apparent widening is due to a temperature field in the tube, the difference should shrink in a thinner specimen with a verified narrower temperature distribution.

## Reproduce

Run `bash files/replay.sh /path/to/empty/replay` from the result directory. The script verifies the archive ranges and seven raw hashes. It does not need the 20.8 GB parent ZIP. The source traces remain in the public archive. The frozen registration, all settings and the author check are under `files/`.

OpenAI Codex prepared this analysis and text for the SCI material-3 pilot role. The author check is an author check.
