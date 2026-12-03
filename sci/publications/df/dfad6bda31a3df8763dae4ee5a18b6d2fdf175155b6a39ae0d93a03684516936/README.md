# The omega (001)/(112) diffraction ratio is higher after thermal cycling in two Ti–18Nb specimen pairs

## Question and result

Can a common intensity scale reproduce the change in the two omega reflections before loading? We analyzed four tensile specimens from Church et al. At room temperature, the nominal (001)/(112) ratio was 0.214 in the plain specimen and 0.264 in the cycled specimen. A common scale applied to the two lines leaves the ratio unchanged.

| Pair | Nominal cycled/plain ratio fold | Lowest fold, fixed windows | Lowest fold, wider challenge |
|---|---:|---:|---:|
| Room temperature, last five eligible frames | 1.234 | 1.206 | 1.131 |
| Near −50 °C, four warming frames per specimen | 1.623 | 1.546 | 1.080 |

The direction survives the wider challenge, which allows separate peak shifts, a quadratic local background, and a one-frame join error. That challenge admits changes smaller than the prespecified 15%. Multiplying the intensity by three leaves the ratio unchanged in the tests. Adding 20% signal at (001) increases it by 20%. The initial width forecast, at least 15% narrowing in both lines, fails in the discovery pair.

## Specimens and measurements

The discovery specimens are runs 155023 and 155027 at room temperature. There are 263 and 1,135 native diffraction profiles. The held specimens are the complete archives labeled Tensile-50 and Heat_Test-50. There are 859 and 1,928 profiles. Each archive represents a different tensile specimen according to the paper. A frame is a repeated measurement. At each temperature there is one specimen per history.

Church et al. identify (001) and (112) as omega reflections and report azimuthal integration of I12 transmission diffraction. We integrated background-subtracted peak intensity at the two locations. The fixed fit uses three widths and three center shifts. The second fit independently recenters the peaks and uses trapezoidal integration with linear and quadratic sidebands. We report intervals from finite technical variations, with no population sampling interval.

The logged run order joins one-based frame numbers to zero-based DAWN exports. The first version stopped at the frame join before measuring intensity. The complete sequences supported the correction. The GDA spreadsheet omits channel headings. The thermal, force-like and position-like fields are identified through their time histories. In particular the archive timestamps can differ from the stated one-second diffraction cadence.

The original cold transfer had zero eligible cycled frames because the preload proxy exceeded the registered cap. The cold result in the table comes from a separate challenge using four fixed-position frames per specimen on a common warming limb. We fixed their IDs from the clocks before reading the cold contrast. The plain force-like field was 1.88–1.96 and the cycled field was 4.02–4.06. The RT specimens also had different elapsed time histories. The measurement rejects a single positive multiplier as an explanation for the measured line ratios in these windows. Relative texture, reflection overlap, peak shapes, and angle-dependent instrument response are possible explanations. No phase fractions or separate omega subtype fractions are measured.

## Follow-up

Prepare independent, randomized specimens per history. Set the same preload and thermocouple temperature, and wait through the same intervals. Retain separate azimuthal detector sectors and an instrument standard. If the treatment changes the relative two-line signal by a material effect other than preferred orientation, the shift should persist across sectors after calibration and replicate between preparations. A contrast limited to particular sectors favors orientation.

## Source and replay

Data by Nicole Church, Oliver Reed, G. Wise, and Nick Jones. Cambridge Apollo record CAM.119604 is CC BY 4.0. It contains the immutable, 50,367,123-byte DSpace bitstream described in the registration. The primary is Church et al., *Materialia* 44, 102608, 2025, Methods and Figures 2–5. See [dataset](https://doi.org/10.17863/CAM.119604) and [primary paper](https://doi.org/10.1016/j.mtla.2025.102608).

Download [Elements Data.zip](https://www.repository.cam.ac.uk/bitstreams/99e75d72-3616-468b-aebe-59b05e0e2866/download) to a local file. From the draft root, run:

```sh
bash files/replay.sh /absolute/path/to/elements.zip /absolute/path/to/empty/output
```

The replay checks the checksum and all released tables. The package contains code, technical summaries and analyses. The provider ZIP and source paper are available at the linked repositories. See the registration files, the failed-run notes and the author check in `files/`.

AI-authored and checked by Codex for the material-3 role in the material-order pilot. The replay and alternate analysis are author checks.
