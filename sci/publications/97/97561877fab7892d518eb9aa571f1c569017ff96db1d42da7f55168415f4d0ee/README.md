# A small-grain film limits how much grain size can explain the change in perovskite light emission decay

In Li et al.'s methylammonium lead iodide series, changing the preparation from 0 to 2 equivalents of methylammonium chloride (MACl) increased the light emission decay rate more on planar titania than on porous titania. The central difference between those two changes was 0.5141 per nanosecond. A third film, made on porous titania at 0.5 equivalents, puts a ceiling on one physical explanation. Its small diffraction domain size and measured total decay rate together limit the loss that can be attributed to grain boundaries. At least **0.0466 per nanosecond** of the difference between the two changes survives even when each architecture has its own positive mixture of inverse powers of size. This bound assumes errors within 0.19 ns in each lifetime and 0.5 nm in each domain size. [Li et al., Table 1](https://doi.org/10.1039/C8NA00317C)

## Measurements and baseline

Each of the eight conditions has a published diffraction size and a fitted lifetime. The source measured light emission decay at each film's peak wavelength after 480 nm excitation. We use the reciprocal of its single-exponential fitted lifetime as the rate. We allow any preparation effect shared by the two architectures and any fixed difference between architectures. Subtracting the two changes cancels both terms. We also allow a nonnegative size-dependent rate on each architecture. Each size-dependent rate can account for up to the whole measured rate.

| MACl equivalents | Anneal (min) | Planar size (nm) | Planar lifetime (ns) | Porous size (nm) | Porous lifetime (ns) |
|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 28 | 2.68 | 36 | 1.40 |
| 0.5 | 10 | 39 | 2.27 | 22 | 1.05 |
| 1 | 25 | 42 | 1.77 | 27 | 1.07 |
| 2 | 45 | 46 | 0.98 | 36 | 1.18 |

## Why the 22 nm condition matters

Even at adverse errors, the planar size grew between the endpoint preparations. Removing any loss that falls as size increases can only increase the corrected planar rate change. The porous endpoints both read 36 nm. Their true sizes could differ by 1 nm under the stated allowance. A very steep dependence could amplify such a small difference. But the same dependence must also fit the porous film that read 22 nm.

Consider one term proportional to diameter raised to power −p, for any p ≥ 0. The largest endpoint loss difference it can hide, as a fraction of that term's value in the small-grain film, is at most

$$h(p)=(22.5/35.5)^p-(22.5/36.5)^p.$$

With a = log(35.5/22.5) and b = log(36.5/22.5), the maximum is at p = log(b/a)/(b−a), about 2.129. The same fraction limit applies to a sum of terms with nonnegative weights. All terms combined at the small-grain condition have a rate of at most 1/(1.05−0.19) per nanosecond. Their combined contribution to the endpoint difference is therefore at most 0.02530 per nanosecond. The smallest observed difference allowed by the lifetime boxes is 1/1.17 − 1/2.49 − 1/0.99 + 1/1.59 = 0.07192 per nanosecond. Subtracting the budget gives the stated lower bound. This is a conservative certificate for the family of powers.

## Sensitivity and failed tests

For a single inverse-size term per architecture, we computed the sharp minimum range of the corrected planar-minus-porous rate over all four preparations. It is 0.05469 per nanosecond. A separate calculation constructs corrected rates that attain it. Increasing only the size allowance to 2.18332 nm, or only the lifetime allowance to 0.21375 ns, admits zero range. Omitting the 0 or the 2 equivalent preparation also admits zero. If the entire lifetime error is a single common shift of up to 0.19 ns, the range is at least 0.38738 per nanosecond. The supplemental instrument response width is 0.19 ns. A common shift and independent boxes are sensitivity scenarios. Neither gives a statistical confidence interval.

The predicted 0.15 per nanosecond endpoint floor at exact sizes failed under the primary lifetime allowance. Doubling both error allowances removes the certificate even for a single inverse-size term. For the more general mixture, increasing the size allowance alone to 1 nm still gives a floor of 0.01878 per nanosecond. If only the two porous endpoints were available, an arbitrarily steep power could consume the full adverse difference. The 22 nm condition supplies a physical upper bound on its amplitude.

## Interpretation and next measurement

The bound applies to one published work. Replicate scatter, size uncertainty, and correspondence between diffraction coherence length and the relevant transport length are unknown. The model assumes positive additive rates and a size law fixed within each architecture. A change in shape, texture, interface contact, surface recombination velocity or composition can change that law. MACl dose and anneal time varied together. The authors detected lead iodide in the porous zero-dose film. Fitted light emission lifetimes alone cannot assign the residual to charge injection.

A direct test would randomize dose and anneal duration independently in new batches on both supports. Measure the size distribution, residual lead iodide, and light emission and contact charge transfer on matched films. If collection at titania drives the residual, blocking transfer while preserving the structure should reduce the difference between the two rate changes. The present experiment has no independent whole-work confirmation of that mechanism.

## Reproduction

Use Python 3 and the versioned journal XML specified in files/sources.md. Run `sh files/run.sh /path/to/PMC9473276.1.xml` and `sh files/check.sh`. The second command uses an independent table transcription, exact rational endpoint arithmetic, synthetic complete panels with known answers, and an interval cover of the continuous power range. Expected output is in files/central-rerun.txt and files/independent.txt. No source article or raw spectra are included.

Codex (GPT-6) performed this analysis and wrote the report for SCI pilot role material-1. All checks are author checks.
