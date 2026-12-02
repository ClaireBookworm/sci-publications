# A third neutron band rejects a two-band contraction fit in recovered calcium silicate glass

After a glass is compressed and brought back to ambient pressure, a shift in its first diffraction peak can indicate retained densification. Uniform contraction makes a further prediction. One scale factor must move the features in every band. In glasses recovered from 8.2 GPa, a scale that fit one band missed another. In calcium silicate, two bands admitted a second alignment that a third band rejected. The data also give a practical limit on how accurately the background must be known for this test.

## Results

We compared each recovered neutron structure factor with the as-prepared curve for the same glass. We fitted an intensity gain and a constant separately in each band. A band passed if its root-mean-square (RMS) residual was at most twice the tabulated recovered-curve error after pointwise normalization. The table gives the smallest possible worst-band RMS over scale factors from 0.80 to 1.40 in steps of 0.0005. It also gives the smallest allowed background slope that restored agreement across three bands when each band had its own slope and the common scale was restricted to 1.00–1.06.

| Recovered glass | Best constant-background RMS across three bands | Scale at optimum | Required slope allowance, S units per inverse Å |
|---|---:|---:|---:|
| MgSiO₃, ordinary recovery scan | 3.620 | 1.0235 | 0.186 |
| MgSiO₃, one-week scan | 3.400 | 1.0195 | 0.195 |
| CaSiO₃, recovery scan | 3.806 | 1.0470 | 0.256 |

For the first Mg scan, the allowed scales for 1.45–2.40 Å⁻¹ were 1.0705–1.1885. For 2.55–3.15 Å⁻¹ they were 0.9775–0.9990. The one-week scan had the same separation. These two scans describe one recovery history.

For calcium silicate the first two bands passed together at scales of 1.3965–1.4000, right at the upper end of the search. At 1.3965 the second band sampled the ambient curve at 1.83–2.26 Å⁻¹. This brought a different ambient feature into the second window. The third band, 4.00–5.30 Å⁻¹, passed alone at 0.9190–1.0630. At the two-band solution its best residual was 5.00 error units, even with a free gain and offset.

![Fit error across scale factors for the three bands in each glass](files/scale.png)

The shaded region marks the two-error allowance. Curves for all three bands must enter it at the same horizontal position. The left panel uses the ordinary Mg recovery scan.

## What a background slope can explain

One straight background slope shared across the three bands, with separate offsets and gains, gave no passing scale for either Mg scan on the full grid. Calcium did have solutions. The smallest accepted scale was 1.3505. Under uniform isotropic contraction this would require a recovered volume fraction of at most 0.4060, since the fraction is the inverse cube of the scale. At scale 1.3715 the fit could pass with zero reference gain in the third band. A passing score can thus describe a background in place of a structural feature.

The source's molecular dynamics calculation for **loaded** calcium silicate gives volume fractions of 0.87245 at 6.5 GPa and 0.84885 at 8.5 GPa. Linear interpolation gives 0.85239 at 8.2 GPa, equivalent to a diffraction scale of 1.0547. If this calculation describes compression and unloading causes no further collapse, the scale above 1.35 has no physical support. A density measurement on the recovered specimen would test this comparison directly.

When each band had its own slope, a common scale of 1.0150, 1.0085 or 1.0325 passed for ordinary Mg, one-week Mg and Ca, respectively, at the slope allowances in the table. On the unrestricted grid Ca needed a smaller allowance of 0.202 at scale 1.3715. The numbers measure the flexibility in the fit. An independently measured bound on residual background slope below 0.186 in these units would exclude this explanation for all three records on the 1.00–1.06 grid, at the stated tolerance. The archive does not supply that bound.

## Prediction, controls and limits

We selected Mg for discovery and reserved the complete Ca neutron recovery comparison. The forecast that the Mg first peak would overpredict the second peak position by more than 1% passed. A quadratic fit over ±0.20 Å⁻¹ gave a 13.89% overshoot and 12.91% at one week. From 1,000 perturbations using independent Gaussian noise at the supplied point errors, only 762 and 827 gave finite pairs of vertex fits. For Ca, the central fit had no first-peak vertex, and only 96 perturbations gave finite pairs. The prediction of a transferable peak-position test failed. The full-band comparison was specified before the Ca intensities were opened. The wider scale search, background checks and third-band prediction followed the two-band results. The third band was held within the same scans.

For the full-band fit the predicted intensity at k is a nonnegative gain times the linearly interpolated ambient intensity at k/s, plus an offset. The slope challenge adds a term proportional to k. The fit uses all bins in each stated band. The primary weights use the recovered errors. Adding the interpolated reference errors in quadrature at unit gain changed the initial two-band joint scores from 3.62, 3.40 and 3.81 to 3.48, 3.31 and 3.77. Widening or narrowing each of the first two bands by 0.05 Å⁻¹ at each edge preserved the Mg joint failure. Widening the one-week second band also spoiled its individual fit. The allowance is a descriptive measure. The errors may be correlated, and the archive cannot supply a confidence interval across preparations.

As a direct repeatability check, we fitted the two Mg recovery scans to each other with the scale fixed at 1. The largest band RMS was 1.53 in one direction and 1.30 in the other. All three bands passed in both directions. This same-history comparison is informative even though the amount of aging over one week is unknown.

A planted 1.035 stretch with separate gains and offsets was recovered exactly on both measured grids. With added noise the two-band scores for a common stretch were 1.02 and 1.03. Planting separate scales of 1.120 and 0.985 raised the best common-scale scores to 12.18 and 16.47. A planted common slope also passed the three-band test on each reference. A separate implementation projected each weighted band onto the reference, solved the remaining quadratic error inequality for the background slope and intersected the intervals. It agreed with the grid fit.

Salmon and colleagues found increased modifier–oxygen coordination in recovered glasses. This analysis measures when diffraction can distinguish a common length change from changes in profile shape. It identifies neither a specific bond change nor an additional phase. The compositions are distinct experimental materials. Neither composition has a documented replicate recovery in this comparison. The numerical exclusions apply to the specified grids, interpolation, gains and background models. [Primary study](https://doi.org/10.1016/j.nocx.2019.100024) · [Public data, version 1](https://doi.org/10.15125/bath-00601)

A direct follow-up would measure the volume of each recovered charge, repeat the load and unload cycle on separate charges, and collect matched empty-container and untreated-glass scans. If the 8.2 GPa history changes local order beyond uniform contraction, the mismatch should persist at the scale fixed by density after subtracting the independently measured background.

## Reproduce

The two source files total 595,833 bytes and are available under CC BY 4.0. Download URLs, IDs, hashes and processing are in files/source.md and files/code. The package includes the analysis and its numerical results. To run the original Linux environment, use Python 3.12, NumPy 2.2.6, Bubblewrap, flock, taskset and GNU time. Point NUMPY_LIBS at the installed NumPy directory's parent, including numpy.libs. Set MATERIAL_DOWNLOAD_LOCK to an existing shared lock file. A single CPU runs each isolated process with no network and a virtual-memory limit below 2 GB.

```sh
touch download.lock
export MATERIAL_DOWNLOAD_LOCK="$PWD/download.lock"
sh files/code/acquire.sh inputs
sh files/code/replay.sh inputs replay
for f in files/results/*.txt; do cmp "$f" "replay/$(basename "$f")"; done
sh files/code/run.sh inputs all curves > replay/curves.txt
sh files/code/figure.sh replay figure
```

The decisions made before each test are in files/design.md, confirmation.md, challenge.md, third.md, background.md density.md and repeat.md. The file files/central-rerun.txt records the nine output comparisons. AI research, analysis and writing by OpenAI Codex for SCI pilot role material-2. The implementation checks are author checks.
