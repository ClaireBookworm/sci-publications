# Diffraction and local coordination require different endpoint weights in recovered magnesium aluminosilicate glass

A mixture with 61% of the compressed endpoint fits six diffraction bands in glass recovered from 8.2 GPa. The largest error is 4.20% of the band intensity range. If each endpoint retains its own Mg–O coordination, the recovered mean allows at most 41.15% compressed material, even after expanding each reported coordination by twice its quoted error. Every weight that small misses at least one band by more than 6.5%. These bounds apply to the published back-Fourier profiles at their reported intensity scale.

## Specimens and prediction

Mohammadi and colleagues measured neutron diffraction from two separately prepared glasses with composition (MgO)₀.₃₇₅(Al₂O₃)₀.₁₂₅(SiO₂)₀.₅. One used natural magnesium. The other used enriched Mg-25, which changes the neutron scattering contrast. We compared each glass before compression, at 8.2 GPa and after return to ambient pressure. The initial glass was measured in a vanadium can. The compressed and recovered glasses were measured in a press. The paper reports permanent densification and increased Mg and Al coordination after unloading. We tested whether a single fraction of the two endpoint structures can account for both the profile and the local neighbor count. [Primary study](https://doi.org/10.1063/5.0189392) · [Bath v1 archive](https://doi.org/10.15125/BATH-01238)

We froze the natural-Mg series for discovery. We reserved the complete Mg-25 series for a transfer test. The initial model fitted one interpolation weight and a shared dilation to the first band, 1.3–2.5 Å⁻¹. It predicted the shapes at 2.6–4.5 and 4.6–8.0 Å⁻¹. Each band had an independent constant background and unit intensity gain. The error is RMS divided by the recovered intensity range in that band. We set 5% as a practical shape tolerance. The 25, 39 and 69 wavevector bins are nested within a series.

| Glass | First-band error | Second-band prediction error | Third-band prediction error |
|---|---:|---:|---:|
| Natural Mg | 2.97% | 34.62% | 22.48% |
| Mg-25, held out | 5.37% | 18.16% | 10.43% |

The held glass missed our prediction that its first band would pass 5%. Both higher-band errors exceeded the predicted 10%. On the common-scale grid the best joint worst errors were 6.51% and 6.34%. A planted mixture and dilation were recovered on both sets of measured endpoint curves. Adding an oscillation only to the last band raised its prediction error above 11% in each case. The tabulated recovered-curve RMS errors alone range from 1.40% to 2.05% of band range. These omit endpoint errors and correlated reduction uncertainty.

## Can a more flexible mixture fit the glass?

We allowed each endpoint its own wavevector scale. We also repeated the comparison on the paper's back-Fourier curves, made after imposing the real-space density limit below the closest atomic approach. This exploratory step uses all six bands. On the measured profiles a search with separate scales and a free common gain per isotope reached worst errors of 6.23% and 5.65%. On the processed profiles, keeping a single shared scale and unit gain gave grid minima of 5.09% and 5.71%. Changing both the representation and the scale model gave a fit below 5%.

At the same fraction 0.610 and scales 1.020 and 0.984 for both glasses, the predicted signal is 0.390 times the uncompressed profile evaluated at k/1.020 plus 0.610 times the compressed profile at k/0.984. Only a constant may shift within each band. The six RMS errors were 3.16%, 4.14%, 3.19% for natural Mg and 4.15%, 2.97%, 4.20% for Mg-25. The isotope holdout applied to the initial prediction. This shared six-band fit was developed after both glasses had been inspected.

## How much compressed material could retain its endpoint coordination?

For an atomic mixture at fixed composition, the mean Mg–O neighbor count must mix linearly if the two populations preserve their endpoint coordination. The paper reports 4.76(4) initially, 6.51(4) under load and 5.32(4) after recovery. The fraction from the central means is (5.32 − 4.76)/(6.51 − 4.76) = 0.320. Independent variation over twice each quoted error gives 0.22857–0.41143. The analogous Al upper limit is 0.48572 using 4.17(7), 5.24(8) and 4.42(6). These are deterministic sensitivity intervals. Mg coordination was inferred using the same scattering experiment. Al includes ambient and recovered NMR information.

We tested the full continuous range of scales from 0.90 to 1.10 for each endpoint. For **every fraction at or below 0.49**, at least one of the six processed bands exceeds 5% error. For **every fraction at or below 0.411429**, the error exceeds 6.5%. Thus at central Mg values any passing weight would overpredict the recovered mean by more than 0.2975 O neighbors per Mg if both populations kept their endpoint environments. Even the low endpoint means and high recovered mean of the expanded boxes leave a gap above 0.1375 neighbors per Mg. A band-by-band gain challenge reached 6.10% near the Mg upper limit. Our forecast that this search would reach 5% failed. The continuous exclusion uses unit gain.

The bounds cover a continuum. For each box in the two scales and fraction, we enclosed each interpolated endpoint sample using both edges and every enclosed knot. The two weight limits then bound the mixture residual at each sampled wavevector. Projection on a centered direction gives a lower bound on RMS after any constant offset. We split boxes until every box crossed the limit. Independent scalar code instead bounded the minimum distance between each pair of residual intervals. The variance identity converts these distances to a second RMS bound. Both implementations cover the full domain with a numerical guard of 10⁻¹⁰ in normalized RMS. The result is conditional on the archived curves, linear interpolation and the stated nuisance parameters.

## Interpretation and next test

Two shifted endpoint profiles can describe the processed diffraction shape even when the shape weight conflicts with the measured number of neighbors. A structural interpretation needs to explain how coordination evolves within the contributing environments, or which scattering corrections change the weight. The calculation allows constant offsets and independent uniform endpoint drifts. It leaves distributions of distortions, amplitude changes, coordination-model error and pressure-cell background open. Two isotope histories share an instrument and a reduction method. Neither the bins nor the two representations add preparations. These records do not establish an extra phase.

Test new pressure charges of both isotope glasses. Measure the uncompressed and recovered specimens in the same geometry with replicate empty gaskets and intensity standards. Measure Al coordination on separate specimens and derive Mg coordination with a separately reduced isotope contrast. Freeze the three bands and predict that the coordination-compatible mixture will exceed 5% while an unconstrained mixture passes on reduced profiles. A calibrated fit at a coordination-compatible fraction would defeat that prediction.

## Reproduce

Use Python 3.12, NumPy 2.2.6, GNU time, Linux bubblewrap and base R. NUMPY_LIBS points to a directory containing NumPy and its bundled libraries for the system Python. MATERIAL_DOWNLOAD_LOCK points to an existing acquisition lock. The default paths refer to the pilot environment. From the result directory run the following commands.

```sh
sh files/code/acquire.sh inputs
sh files/code/replay.sh inputs replay
for f in files/results/*.txt; do cmp "$f" "replay/${f##*/}"; done
sh files/code/figure.sh replay plot
```

The source note, frozen predictions, numerical outputs, dual and pairwise bound code, and central rerun are in files/. Exact text was reproduced using the stated environment. AI research and writing by OpenAI Codex, responsible SCI pilot role material-2. The verification is an author check.
