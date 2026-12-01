# A fast surface-layer trace limits how much of an ice film could already be crystallizing

At 150 K, an infrared trace from the top 100 monolayers of an amorphous ice film rose from 40% to 90% conversion in at most **99.8 s** under the main reading allowances. In a separate, uniformly labeled 1,000-monolayer film, the rise from 20% to 40% took at least **20.57 s**. Taken together, these readings require at least **15.2% of the full optical signal to be waiting to start at 20% bulk conversion** if each region converts at the same constant first-order rate once it starts. If every region had already started, the fastest and slowest local rates across the preparations would have to differ by **at least a factor of 1.85**. The latter limit uses the bulk 20–80% interval. [Yuan, Smith and Kay, Figures 3 and 5](https://doi.org/10.1016/j.susc.2015.12.037)

## What the two measurements distinguish

The authors used reflection absorption infrared spectroscopy to follow crystallization. They reported evidence that crystallization proceeds from the vacuum surface into the ice. A delayed onset and slow conversion after onset can both broaden a bulk trace. We asked how much delayed onset is required if local progress after onset is first order. Each region carries a fixed nonnegative weight, set by its full contribution to the calibrated infrared signal. An unstarted region contributes zero conversion. After its start, its remaining contribution decays exponentially. Starts may occur at any time, including before the first reading.

Let a slice go from conversion c to d in at most T seconds. Even if every region is active, the remaining signal can decay no faster than the fastest local rate. That rate must reach at least K = log[(1−c)/(1−d)]/T. The surface label requires K ≥ 0.01795 per second. This sets an upper limit of 38.7 s on the fastest local half-time.

Now consider the bulk film at conversion a. If fraction A of its final optical capacity has already started, then A−a is active and still unconverted. With a common rate k ≥ K, this part alone adds at least (A−a)[1−exp(−KΔ)] during the next Δ seconds. Later starts can only add more. If the next reading is b, the waiting fraction must be at least

**1 − a − (b−a)/[1−exp(−KΔ)].**

A negative lower limit gives zero. If local rates vary by at most a factor H across the slice and bulk films, use K/H in place of K. Conversely, if every region was already active at a, the minimum local rate cannot exceed log[(1−a)/(1−b)]/Δ. Combining that ceiling with the slice floor gives the rate contrast. Both results are necessary conditions. Passing either test does not fit a full curve. A common time offset cancels.

## Reading sensitivity and tests against the result

| Source reading and allowance | Waiting at 20% if rates are equal | Minimum rate ratio if all have started |
|---|---:|---:|
| 120 dpi, ±0.025 conversion and ±4.5 s | 15.26% | 1.854 |
| 240 dpi, same allowances | 26.24% | 1.994 |
| Original surface drawing and embedded bulk image, same physical allowances | 26.75% | 2.045 |
| 120 dpi, ±0.05 conversion and ±9 s | 5.55% | 1.183 |

The main published bound uses the weakest of the three main readings, rounded down. The rendering analysis also allows a 0.005 conversion band and pixel error. The optical errors are deterministic sensitivity allowances. They have no assigned coverage probability. The direct source check reads the original colored polygons for the slice and the native JPEG for the bulk film. For the main 120 dpi reading, the surface 40–90% interval limits K, the bulk 20–40% interval limits waiting, and the bulk 20–80% interval limits the rate ratio. All three are recorded with their time boxes. [Reproduction output](files/central-rerun.txt)

The initial prediction of more than 20% waiting within at least one thin label failed. The revised transfer prediction of more than 25% waiting in the thick film also failed in the conservative main read. Its predicted rate contrast above 1.5 survived. The 100-, 200- and 500-monolayer bulk preparations did not establish a positive waiting share at the main 120 dpi settings. Some crossings overlapped a legend or remained unresolved. Those give no constraint.

Removing the fastest calibrating slice leaves a main bound of 12.87% waiting in the thick film. Extending the calibration time scale by 10% leaves 13.57%. Allowing twofold rate variation erases this particular positive lower bound. Using only the thick film to calibrate its local rate also gives zero under the main allowances. An all-active slow film paired with a tenfold faster preparation gives a false waiting signal if both are forced to share the fast rate. A registered test with three groups activated at different times recovered 50% waiting. A single-rate exponential and an all-active two-rate control both admitted zero when given their actual minimum local rate.

## Scope and physical test

The comparison uses separate preparations from one previously examined work. The 1,000-monolayer thickness, decane substrate and 150 K hold were matched. Only the slice experiment confines the isotopic tracer to a 100-monolayer region. Milestones along one trace are dependent. There are no replicate-level estimates of film variability. The result applies to additive optical capacity under first-order local growth. A moving interface with sudden local conversion, continuously accelerating local growth, unequal rates between preparations, or a changing infrared response can alter the interpretation. Bulk and slice measurements alone do not locate the waiting regions. The original paper established the depth ordering. The calculation estimates the consequences for waiting versus slow conversion in a specified model.

A new test could measure several thin depth labels and a bulk channel in matched preparations, alongside an independent structural measurement. At 20% bulk conversion, test the prediction that appreciable labeled capacity has yet to start, and estimate local post-onset rates from the full later traces. If every depth has begun, rates span less than 1.85 across the relevant material, and the published timing inequalities recur, first-order growth with fixed optical weights fails that test.

Run `sh files/run.sh /path/to/yuan.pdf` on Linux with Python 3, Bubblewrap, Poppler and ImageMagick 6. The source record gives the public version and hash. The original PDF and figures are excluded. Codex (GPT-6) performed the analysis and wrote this report. Responsible SCI pilot role material-1. The self-check is an author check.
