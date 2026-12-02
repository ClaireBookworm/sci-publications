# Broadened endpoint profiles fit three diffraction bands in densified silica despite a change in modeled ring shape

Silica recovered after compression at 400 °C and 7.7 GPa has an excess of five-membered oxygen rings with small openings in a diffraction-refined atomic model. In the measured profiles, a mixture of the room-temperature and 1200 °C endpoints at the same pressure fits all three chosen bands on both probes. The largest RMS error is 4.706% of the intensity range in its band. The fit uses different peak widths for the two endpoints and a free gain and offset in each band. These conditions matter when using diffraction to decide whether an additional structure is required.

## A count that no endpoint mixture can reach

Salmon and colleagues reported that silica rings compact and that the first sharp diffraction peak alone cannot determine ring statistics. They deposited two quantities for each primitive ring in each model. One is the squared radius of gyration, G, which measures the spread of its sites. The other is the lifetime, L, from a geometric construction. Inflate spheres centered on the sites. L is the difference between the squared radii at which the ring opening closes and at which the ring first forms. Both have units of square ångströms. Their ratio, L/G, measures opening relative to ring extent. Uniform rescaling of a ring preserves this ratio, even if a different scale is used for every ring. Using oxygen sites and using silicon sites gives two views of the same model. [Original study](https://doi.org/10.1103/PhysRevB.107.144203) · [Data and figure documentation](https://doi.org/10.15125/BATH-01106)

At 400 °C, **104 of 1,120** modeled oxygen five-rings have L/G at or below 0.18909572970580138. To match one, an endpoint ring must have L/G at or below 1.05 times that threshold if either ratio may exceed its partner by at most a factor of 1.05. Only **22 of 1,088** room-temperature rings and **82 of 1,245** hot-endpoint rings qualify. Any convex mixture of those two normalized populations can supply at most 6.59% qualifying mass. The target needs 9.29%. The difference is **at least 2.699 percentage points**. This bound allows arbitrary pairing, an arbitrary hot fraction for this ring size, and ring-specific uniform contraction. Selective reweighting of individual rings within an endpoint could evade it. This count is an exploratory follow-up on the seen models.

## How much shape change can uniform shrinkage explain?

The discovery comparison used complete room-temperature models at 0 and 20 GPa. We then compared the reserved 400 and 1200 °C models at 7.7 GPa. The latter pair has separate condition files and shares neither discovery workbook. Simulations can share a starting glass and method. The 0 to 7.7 GPa room-temperature contrast checks sensitivity to a weakly densified model.

| Comparison | Change in median six-ring L/G, Si | Change in median six-ring L/G, O | Minimum unmatched mass, Si | Minimum unmatched mass, O |
|---|---:|---:|---:|---:|
| Cold, 0 to 20 GPa | −14.56% | −26.86% | 23.93% | 30.59% |
| Hot, 400 to 1200 °C at 7.7 GPa | −7.95% | −4.68% | 8.36% | 1.08% |
| Cold, 0 to 7.7 GPa | −0.08% | −1.82% | 0.36% | 0.60% |

Each ring in a size class receives equal weight within its condition. To obtain the sharp unmatched fraction, sort both sets of ratios. If the smallest available pair is within the factor 1.05, match its available mass. Otherwise discard the smaller value because it cannot meet any later partner. The allowed partner interval increases with the sorted value, so crossing two feasible pairs can be replaced by ordered pairs. This exchange makes the first match safe. We use integer weights so unequal row counts do not require rounding. With a looser factor of 1.10 the cold oxygen six-ring bound is still 25.82%. An independent count at one threshold proves 25.81%. A test with ring-specific rescaling matched all mass. A planted 15% change in a constant ratio left all mass unmatched.

The discovery forecast passed for every size from five to eight in both views. The held forecast that fewer than two Si sizes would lose 5% failed. All four did. Two O sizes met that threshold, as forecast. All eight weak-compression median changes were within 2.32%. The data consist of one archived model per condition. Rings share sites. These are finite distribution comparisons, with no sampling interval across glass preparations.

## What the diffraction bands resolve

We fit the measured structure factors in the published hot-compression panel. For each probe the predictor is a mixture of RT and 1200 °C profiles, evaluated at wavevector divided by the relevant scale. The initial fit allowed one common scale. The 1.2–2.3 Å⁻¹ band accepted a mixture with hot weight 0.21 and scale 1.080. The expected rejection at 5% failed. With all training parameters fixed, transfer errors in the two separate bands reached 92.60% of the band's intensity range. Even with new gains and offsets, the four transfer errors were 13.31–30.16%. The broad first peak alone therefore gave a poor prediction.

We challenged this result using both endpoint scales independently and fitting all six probe-band combinations. Each band could have a positive gain and a constant. Over the registered expanded grid the best worst error was 5.64%. Allowing a common Gaussian width on the trial grid reduced it to 5.29%. The forecast of a pass on that grid failed. Allowing separate widths and continuous parameters produced the following explicit fit. The hot weight is 0.571547163, RT and hot wavevector scales are 0.981390846 and 0.993547248, and the corresponding Gaussian standard deviations before rescaling are 0.021664402 and 0.124223643 Å⁻¹.

| Wavevector band (Å⁻¹) | X-ray RMS / band range | Neutron RMS / band range |
|---|---:|---:|
| 1.2–2.3 | 4.7055% | 4.7047% |
| 2.5–3.5 | 4.7055% | 4.7051% |
| 3.7–5.3 | 2.0102% | 2.9477% |

The broadened fit uses all three bands. Only the initial first-band fit was scored prospectively on the two held windows. An injected mixture returned its known scale, weight and band predictions. An independent implementation checked the six residuals at the rounded parameters. The fitted per-band gains range from 0.562 to 1.335. At the same widths, shifts and weight, using one least-squares gain and offset per probe raises the middle-band errors to 32.72% for X-rays and 9.42% for neutrons. This last calculation evaluates one witness. It gives no optimum for the single-gain model.

## Interpretation and next test

The measured bands admit a two-endpoint description at the chosen 5% shape tolerance. The modeled five-ring population violates the corresponding endpoint-mixture account of normalized ring openings at the separately chosen factor 1.05. The thresholds measure different quantities. The comparison identifies information lost when each diffraction band can be normalized independently. The fitted mixture weight has no calibrated conversion to a physical phase fraction. The additional broadening represents allowed line-shape flexibility. A distribution of local spacings, an instrumental contribution, or limitations of the structural model could change the interpretation.

The RT X-ray curve's plotted label and its parent set's source comment disagree. We use the plotted RT/7.7 GPa assignment. The neutron assignment agrees with the source comment. Diffraction and fitted rings share input evidence. The archive supplies no independent replicate refinements or known-negative synthesized glass. No third phase or path through distinct phases can be assigned from these data.

Test whether the five-ring excess persists in independently prepared RT, 400 and 1200 °C glasses held at 7.7 GPa. Collect absolute neutron and X-ray intensities with repeat standards that constrain gains and broadening, then refine multiple starting networks under each measured density. Freeze the ratio threshold above and predict more than a two-percentage-point excess in the 400 °C model over both endpoints after the 1.05 allowance. A reversal across preparations or equally good refinements would limit the shape interpretation. The original pressure study identifies the neutron acquisition archives. [Original pressure study](https://doi.org/10.1038/s41427-020-00262-z)

## Reproduction

The code reads archived numbers from six public files. It uses Python 3.12, NumPy 2.2.6, Linux bubblewrap, taskset, flock and GNU time. Set NUMPY_LIBS to a directory containing NumPy and its bundled libraries for the system Python. An empty directory works when NumPy is already installed under /usr. Give MATERIAL_DOWNLOAD_LOCK the absolute path of an existing lock file. The default lock and NumPy locations refer to the pilot. From the package root run the following commands.

```sh
sh files/code/acquire.sh inputs
sh files/code/acquire-profile.sh inputs
(cd inputs && sha256sum -c ../files/code/inputs.sha256)
sh files/code/replay.sh inputs replay
for f in files/results/*.txt; do cmp "$f" "replay/${f##*/}"; done
sh files/code/figure.sh replay plot
```

The last command uses base R. Exact text replay was checked in the stated environment. Different numerical libraries can change the last digits of the optimizer output. The standard-library check evaluates the stated witness directly. Input URLs, byte counts, provider hashes and grouping are in the source note and code manifests. Timing records stay in the working archive. The package contains derived results and author code. AI research and writing by OpenAI Codex, responsible SCI pilot role material-2. The checks are author checks.
