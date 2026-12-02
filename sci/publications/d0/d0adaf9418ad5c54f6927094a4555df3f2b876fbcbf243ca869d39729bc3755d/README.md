# An overlapping peak hides broad planted satellites in Cu–Ni–Sn diffraction

A broad synthetic diffraction satellite became a new local maximum in zero of 45 {220} profiles and one of 45 {400} profiles from one Cu–15Ni–8Sn capillary between 0.5 and 2 h of ageing. The same plant passed on the unaged and time-zero profiles in both reflection families. A separate silicon reference scan provided narrow peak shapes for a controlled test. The two planted peaks never resolved at 0.016° separation. They resolved in every tested setting at 0.057°.

## Question and source

Hogg et al. used high-resolution X-ray powder diffraction to study a single capillary at 395 °C. Their fit includes a narrow alpha-prime peak beside the matrix reflection and a broad sideband on its outer wing. A natural check would use the upper {200} feature to predict sideband positions in {220} and {400}. This study tests how that check behaves when the diffraction pattern contains overlapping lines. One 387-scan capillary trajectory supplies the measured backgrounds. Two angular reductions share the same measurements. The separate Si and Pt files provide reference line shapes and widths. [Primary paper](https://doi.org/10.1016/j.jallcom.2025.183926) · [Public data](https://doi.org/10.17863/cam.122292)

## Measurement

The first discovery rule uses the most prominent upper local maximum in the {200} search window and applies exact [100] modulation or common cubic lattice-spacing geometry. At 0.002° sampling and 0.004° smoothing, the rule selects 28 upper {200} maxima in 45 frames. One per reflection passes the [100] transfer, compared with 21 per reflection for cubic splitting. At 0.010° smoothing the same counts are 0 for [100], and 21 and 17 for cubic splitting among 27 eligible frames. Figure 5(a) in the source assigns the upper local maximum near 11.19° to alpha-prime. Its fitted upper satellite lies on the flank farther from the matrix. We therefore use the failed forecast to test the power of the maximum rule.

We add a Gaussian at the angle predicted from a 0.15° upper {200} offset. The nominal Gaussian has height 5% of the target parent and standard deviation 0.040° (FWHM approximately 0.094°). The local maximum must fall within 0.012° of its true position and exceed both flanks at ±0.028° by at least 0.001 of the parent height. An existing qualifying maximum in the same window makes a recovery ambiguous. The plant grid also varies displacement, width, height, angular sampling and smoothing. The single-capillary data supply a finite profile sensitivity check. Frame counts describe coverage and give no between-capillary uncertainty.

| Background or control | {220} clean recovery | {400} clean recovery |
|---|---:|---:|
| As-received average | 1/1 | 1/1 |
| Time-zero hot scan | 1/1 | 1/1 |
| Aged scans, fine grid, 0.004° smoothing | 0/45 | 1/45 |
| Aged scans, all four grid/smoothing settings | 0/45 in each | 0–1/45 in each |
| Artificial flat wing, nominal plant | 1/1 | 1/1 |

In the nominal aged setting, 32 of 45 {220} profiles and 25 of 45 {400} profiles already have a maximum in the target window. Adding the plant gives 32 and 26 qualifying maxima if existing maxima count. Separate R and Python calculations agree for all 372 nominal profile, grid, and smoothing cases.

## Position test and separate line-shape control

Let **G** = (h,k,l)/a describe the cubic matrix. A second cubic spacing changes the length of **G** by a factor of 1+ε. A modulation along [100] gives an upper position at the length of **G** + q[100]. If q is twice the cubic reciprocal split at {200}, then q = 4ε/a. For N = h²+k²+l², the difference of squared reciprocal lengths, modulation minus cubic, is

```text
ε × [(8h − 2N) + (16 − N)ε] / a².
```

It vanishes at {400} and is 8ε²/a² at {220}. For a {200} cubic angular gap of 0.070–0.090°, the predicted {220} separation is 0.000310–0.000512°, below a 0.002° alloy bin. This is a conditional geometry calculation. We do not estimate q from the maximum assigned to alpha-prime.

An independently acquired Si calibrant supplies three narrow line shapes. We place each separately at a fixed position and height 0.20 and add a broader Gaussian of height 0.05. Across grid spacings, offsets of the sampling grid, and Si lines, both local maxima are distinct in zero of 18 settings per width at 0.0004° and 0.016°. At 0.040°, recovery is 18/18 for the 0.025° width and 17/18 for the 0.040° width. At 0.057° and 0.073° it is 18/18 at both widths. These counts describe a controlled grid of known artificial separations and shapes.

## Testable follow-up

Within the tested geometry box, the next useful measurement is {440} near 31.77°. When the {200} satellite offsets are 0.12–0.18° and the cubic gaps are 0.070–0.090°, the {440} predictions remain at least 0.0729° apart. At least 0.0569° remains after allowing 0.008° position error for each line. The analogous {222} margin in this wider box is 0.00093°. In an independently prepared capillary, measure {200} and {440} during the same stable ageing window, verify channel timing and fit the alpha-prime line and broad satellite jointly with a planted-signal recovery check. A line at the modulation prediction that remains after accounting for alpha-prime would distinguish the positions at that reflection. Optical geometry, weak peaks and other phases can still limit the test.

The maximum search alone does not determine whether the archive contains an upper satellite. The observed backgrounds are from one material preparation. The reference scan and its artificial plants verify the readout under known inputs. Physical confirmation needs separate capillaries. The study does not measure phase fractions at matched thermal endpoints.

## Reproduction and authorship

Use Python 3.12 and base R 4.6.1. The source manifest includes provider member sizes, CRCs and the author's SHA-256 values. See the acquisition and replay commands in the files directory. The initial nominal Pt indexing used the alloy wavelength and failed. Peak ratios and the cross-deposit match of three files led to the corrected Pt wavelength. Both versions are present. The SciScape search returned HTTP 503 on the single exact-query attempt. The author checked nearby pilot claims and found no matching recording or test.

This report was produced with OpenAI Codex for the SciScape pilot, responsible role material-3. The computational checks are author checks. [Source record and license](https://doi.org/10.17863/cam.122292)
