# The dodecane growth clock gives a thermal peak within 10.44 s under the cooling seen in two longer alkanes

Poręba and Kicior measured the growth of a seeded dodecane crystal at 295 K and 0.15(3) GPa. They compared six growth halftimes with temperature peaks at about 24 s for hexadecane (C16) and 19 s for octadecane (C18). A temperature peak occurs when heat generation balances heat loss. How late could it occur if the other crystals grew on the same clock? [Dodecane study](https://doi.org/10.1039/d3ra06957e) · [Independent thermal records](https://doi.org/10.1038/s41467-022-28229-4)

## Observations

We used both specified 150 MPa loading pulses from the separate experiment by Lin et al. The temperature in each trace fell to less than one quarter of its maximum excursion above baseline while the pressure was still applied. The time for this fall was at most 150 s. These are deliberately loose bounds on plotted measurements. The cited 19 and 24 s times were already known from the discovery paper. The return toward baseline in each held record supplies the independent test.

| Material | Temperature | Supplement panel | Minimum excursion in image pixels | Maximum residual in pixels | Upper time bound for decay |
|---|---:|---|---:|---:|---:|
| C16 | 295 K | S7c | 46 | 5 | 133 s |
| C18 | 305 K | S6b | 50 | 5 | 87 s |

The ratio uses a single vertical scale in each panel and needs no gain calibration. We extracted the embedded images from supplement pages 13–14. In the C16 panel the baseline, hot and late trace columns are 259, 263 and 268. In C18 they are 293, 300 and 305. Coordinates start at zero in the top left of each embedded JPEG. A hot point gives a lower bound on the peak. At the late column both traces have returned to the baseline band. The sharp downward excursions on pressure release occur to the right of the late columns. The tabulated bounds allow two pixels per ordinate, two pixels on the total time interval, and round the time-axis scales up to 13.3 and 7.25 s per pixel, respectively. Colored pressure labels are above or below the selected black trace. The panels compress time enough that the onset of nucleation cannot be read from them.

## Bound

Let F(t) be the normalized rise in projected area after growth starts. Transfer the reported Avrami shape F(t) = 1 − exp[−ln(2)(t/h)³], where h is the time for half of the fitted rise. The reported h is 4.45 s. As a test, let heat generation be proportional to F′. For a single thermal reservoir with a constant baseline, its temperature excursion y then satisfies y′ = aF′ − λy with y(0) = 0, any positive gain a, and constant loss rate λ. This tests the combination of the growth clock, heat source, start time and thermometer model.

* Since heat generation is nonnegative, y cannot decay faster than exp(−λt). A fourfold fall within 150 s requires λ ≥ ln(4)/150 = 0.009242 per second.
* At the global peak at time t, aF′(t) = λy(t). Integrating the heat balance gives aF(t) = y(t) + λ∫y. The integral from zero to t is at most t times the peak. Hence λ[F(t) − tF′(t)] ≤ F′(t).
* When the bracket is positive, the upper limit on λ equals 3u / [t(exp(u) − 1 − 3u)], with u = ln(2)(t/h)³. In this range the upper limit falls as t rises or h falls. Solving where it meets the measured lower limit gives **t ≤ 10.44 s** even at h = 5.34 s, a 20% allowance.

Relative to the comparison paper's approximate times, this requires a start at least 13.56 s later for C16 or 8.56 s later for C18, if each quoted peak time is taken at face value. The decimals describe the calculation. The published times do not have that precision. A 2 s shift is too small in either case. Even if the drop were only twofold in 300 s, the corresponding limit would be 11.36 s, rounded outward.

## What the test distinguishes

Passive heat loss alone cannot reconcile the cited times with a simultaneous start and the transferred area-growth law in this one-reservoir model. A delay can. Direct integration using the original 4.45 s halftime and λ = 0.04 per second gives a thermal peak 7.804 s after growth starts. Delays of about 16.2 and 11.2 s reproduce the respective cited times and allow the observed minimum decay. This example fits those two features. Slower growth, heat from compression, a time-dependent heat leak, and a delayed thermometer response also remain possible.

This result applies to two selected pressure pulses from one independent publication. Different chain lengths, sample geometries and seeding protocols limit a material-level interpretation. Frames and pixels provide measurement bounds only. The C12 plateau covers about 42% of the chamber in projection, so its halftime refers to half of that fitted area change. The first proposed test of induction versus growth duration lacked an independent timed C12 loading. No batch uncertainty can be estimated.

A synchronized pressure trace, crystal image series and thermocouple record would separate waiting from heat transport. If a single constant loss describes a calibrated thermal pulse and imaging shows a 4.45–5.34 s cubic-exponent growth halftime, a temperature maximum more than 10.44 s after imaged growth onset would reject the combined model under the measured decay bound.

## Reproduction

From the result directory, use the commands below with Linux, Bubblewrap, Poppler, ImageMagick and Python 3. Set ACQUISITION_LOCK to a readable shared lock file when running outside the pilot. The analysis box uses one CPU, a memory limit below 2 GB, read-only inputs, and an empty temporary filesystem.

```sh
sh files/download.sh input
sh files/run.sh
INPUT_DIR=input sh files/box.sh python3 /files/check.py
```

The frozen protocol, source inventory, central rerun, and separate numerical author check accompany the scripts. AI research and writing by Codex (GPT-6), responsible pilot role material-1.
