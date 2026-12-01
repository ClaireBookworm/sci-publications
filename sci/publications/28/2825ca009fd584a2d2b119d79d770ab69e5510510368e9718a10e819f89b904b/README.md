# A 15-minute light pulse leaves a diffraction loss that requires an 8.38-fold rate contrast in an independent-region model

A mixed-halide perovskite film still showed a loss of at least **4.73% of its initial diffraction peak height after 16.5 hours in darkness**. The film had received 15 minutes of blue light. If each region changes independently at the same local rate during light and darkness, even an arbitrary spread of rates can leave at most **0.60%** loss under the stated reading allowances. In that model, at least one contributing rate ratio, or the upper limit of the ratios in a continuous distribution, must reach **8.38**. This is a limit on a model of the peak signal in one film. [Knight et al., Figure 2a](https://doi.org/10.1021/acsenergylett.0c02475)

## The pulse puts a limit on what can persist

Knight and colleagues reported that diffraction peak heights fell faster during illumination than they recovered in darkness. Could a short illumination period and a wide range of reversible rates alone produce this difference? Fast regions can respond substantially within a short pulse, but lose that response rapidly afterward. Slow regions retain their response longer but acquire little of it during the pulse.

Let D be the light duration and t the subsequent dark duration. Each region starts at its dark equilibrium. It relaxes toward a fixed illuminated state with rate h, then toward its original state with rate k. Its fully illuminated loss has a fixed, nonnegative weight. The weights add to at most one initial peak height. The normalized peak loss is the sum of those weights times (1−exp(−hD))exp(−kt). Static contributions are allowed. Suppose h/k ≤ R in all regions. Set a = RD/t. The greatest possible remaining loss is

**M = [a/(1+a)] exp[−log(1+a)/a].**

For any given k the most loss occurs at h=Rk. Maximizing the resulting product gives k=log(1+a)/(RD). A single region of unit weight at those rates attains the ceiling at that one dark age. Other choices and all positive mixtures lie below it. The ceiling at each time is sharp. A single distribution need not attain the ceilings at several times together.

## Reading the experiment

The test uses the entire published short-pulse MAPb(Br₀.₅I₀.₅)₃ film and a separate MA film measured under X-rays without visible illumination. Each peak height is normalized to its own starting height. At every selected time we took the smaller of one and the control's lower height, then subtracted the illuminated film's upper height. This gives the loss if the illuminated film without the pulse would have retained at least that reference level. It allows the measured control drift. An extra drift specific to the illuminated film remains possible.

|Reading at 16.75 h from the start|Least remaining loss|Maximum at equal rates|Required upper limit R|
|---|---:|---:|---:|
|Full vector strokes, main allowances|4.739%|0.599%|8.388|
|Doubled time and amplitude allowances|3.296%|0.644%|5.309|

The main reading permits an extra ±0.005 initial heights on each curve and a ±0.02 h time window. We let D reach 0.27 h and t fall to 16.46 h. With doubled allowances these become 0.29 h and 16.42 h. Increasing D and reducing t both favor equal clocks. The 16.75 h reading gave the largest lower bound among 11 specified times. At the separately specified 10.75 h check the vector read requires R ≥ 7.52 and a raster read requires R ≥ 6.59. Using the mean of five late losses gives R ≥ 6.45 in the main vector read, or ≥ 4.90 with doubled allowances. Giving every ordinate ±0.02 and times ±0.04 h still gives R ≥ 4.25 from the 4.75 h reading. These are deterministic reading allowances. There is one independent short-pulse film and no estimate of between-film variation.

The longer, six-hour optical pulse on the FA/Cs film gives a weaker main bound of 2.56 using the MA drift reference. A control matched to that composition would be needed. The long-pulse MA film showed degradation in the paper, so a reversible model of that film cannot establish a rate contrast. Its numerical output is kept for comparison.

## What can break the inference?

The measured quantity is the maximum of a diffraction peak. Shifts, changes in width and texture can alter that maximum without a proportional change in material fraction. The calculation requires a positive additive response in the measured peak signal, a dark-equilibrated starting state, and fixed targets and rates within each part of the cycle. It gives no unique microscopic mechanism or ionic hopping rate.

For example, after allowing a permanent loss of **4.17%** of the initial height in the main 16.75 h comparison, the remaining reversible capacity can have equal light and dark rates and match that reading. An unshared initial excess of 4.82% decaying toward a lower dark baseline with a four-hour time constant also suffices for this endpoint. Neither construction establishes a fit to the complete record. A difference in the drift reference of 4.15 percentage points would by itself erase the main equal-rate violation at this reading.

The first prediction concerned acceleration during dark recovery. The largest extra ordinate allowance needed for a concave curve on the fine grid was 0.0191 or less. The forecast exceeded 0.02. The coarse grid admitted a concave curve in all films. A second test based only on ratios of dark increments gave a lower rate span of 1.185 in the short-pulse film, below the forecast of three, and lost that exclusion under control subtraction. Those failures motivated the finite-pulse comparison. It uses the exposed film as discovery. The analytic result, forward simulations on separately specified complete schedules, and a second figure rendering check the calculation. None is a new film.

## A test on fresh films

Randomize independently prepared MA films to 15-minute and shorter pulses at the same intensity, alongside unilluminated controls. Establish a stable dark baseline first. Record both peak height and area across multiple reflections and continue until the baseline returns or a permanent change can be bounded. With matched linear peak response and calibrated recovery rates, the equal-rate model predicts a ceiling for every pulse duration and dark age without fitting a rate distribution. A persistent loss above it on separate films, after accounting for irreversible signal loss, would distinguish a light-dependent relaxation rate from a spread of equal light/dark rates.

Run `sh files/run.sh /path/to/PMC7888268.1.pdf` to regenerate the readings, controls and numerical checks. Compare stdout with `files/central-rerun.txt`. Source versions and the decoder details are in `files/sources.md`. Codex (GPT-6) performed the analysis and wrote this report. Responsible SCI pilot role material-1. The self-check is an author check.
