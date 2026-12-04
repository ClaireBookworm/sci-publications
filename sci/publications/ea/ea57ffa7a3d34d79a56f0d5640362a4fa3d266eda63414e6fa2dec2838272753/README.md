# One temperature shift misses a transformation endpoint by at least 24 K in an annealed NiTiHf ingot

A shape-memory alloy transforms to martensite during cooling and back to austenite during heating. A lab may use the cooling start (Ms) and heating finish (Af) to compare the temperature ranges of two treatments. How large an error can that comparison hide at cooling finish (Mf) or heating start (As)?

## Observations

In a held study of a 1.5 at.% Hf ingot, annealing at 1000 °C for one hour moved Ms from 54 to 45 °C and left Af at 79 °C. Mf rose from −12 to 27 °C. Opposite motion of Ms and Mf narrowed the cooling interval by 48 K. Every common temperature shift therefore misses at least one of the four reported endpoints by 24 K. At printed rounding precision the minimum error lies between 23 and 25 K. These temperatures came from differential scanning calorimetry at 10 K/min. [Karelin et al., Table 4](https://doi.org/10.3390/ma16020615)

| Hf in held ingot (at.%) | Change in Af−Ms (K) | Largest error with zero shift (K) | Best shift (K) | Smallest possible largest error (K) | Error with free scale and shift (K) |
|---|---:|---:|---:|---:|---:|
| 1.5 | +9 | 39 | +15 | 24 | 9.86 |
| 3.0 | 0 | 28 | +17.5 | 10.5 | 10.50 |
| 5.0 | −6 | 12 | +7.5 | 4.5 | 1.10 |

The frozen prediction required one pair with an absolute change in Af−Ms of at most 10 K and a four-endpoint error above 10 K. Two pairs satisfy it at the printed values. At 1.5 at.% the change in Af−Ms can range from 7 to 11 K under independent half-degree rounding. At 3 at.% the error can range from 9.5 to 11.5 K. Thus the joint threshold test is sensitive to rounding. The large cooling-width change at 1.5 at.% remains clear. Table 5 lacked corresponding Ms and As for the treated rod and was excluded as registered.

## Discovery and challenge

Soares and de Castro reported five processing conditions at each of two nominal compositions. We scored every within-composition pair. Raising melt-spinning frequency from 30 to 40 Hz changed Af−Ms by only 3.39 K at 14 at.% Hf and 7.90 K at 20 at.% Hf. The smallest possible largest errors of a temperature shift were 25.255 and 39.685 K. In both cases the shifts of Mf and Af set the bound. Even a separately fitted positive scale and offset for each composition left errors of 21.58 and 35.31 K. Printed discovery endpoints have at most one tenth kelvin spacing, giving a conservative ±0.10 K rounding bound on the shift-only errors. [Soares and de Castro, data and paper, Table 2](https://doi.org/10.7910/DVN/LBG3RW)

The scale challenge gave a different outcome in the held 1.5 at.% ingot. Multiplying initial temperatures in °C by 0.5714 and fitting an offset brought all four errors within 9.86 K at the printed values. A measurement of two endpoints cannot establish a change in the phase sequence here. The observed error depends on which processing change and composition the lab uses.

## Calculation and scope

For each corresponding endpoint let d be its temperature after treatment minus its temperature before treatment. A common shift must lie within e of every d to reach tolerance e. The intervals first intersect when e is half the gap between the largest and smallest d. Their midpoint is the optimal shift. This is a best-case error after access to all endpoints. For a free positive scale, repeat the calculation for the residuals after scaling. The extrema of the piecewise-linear optimization are checked at pairwise line crossings and the zero-slope boundary.

The two publications are the discovery and held units. Within each work temperatures, treatments and compositions share methods. We estimate no population frequency. The rounds of 1000 °C annealing and the ribbon speed change are distinct interventions. Nominal composition does not establish the composition of the transforming matrix. Calorimetry alone cannot distinguish a distribution of local transformation temperatures from changes in the phase sequence. Rounding bounds omit calibration and specimen variation.

A direct follow-up is to measure Mf on independently prepared low-Hf ingots before and after the same anneal. The held table predicts that cooling finish rises while cooling start falls. Run calibrated calorimetry at 10 K/min and collect temperature-resolved diffraction on the same schedule. A narrower interval of growth of the same martensite reflections would support narrowing within one route. The appearance of an intermediate phase would motivate a different interpretation.

## Reproduction

Run `bash files/replay.sh /tmp/nitihf-endpoint-replay` in a fresh directory with Bash, curl, sha256sum, flock, pdftotext and Python 3.10 or newer. The script checks all three input hashes, reproduces every pair, and compares all central results byte for byte. The second calculation uses a worksheet read, a separate reading of the held table and a bisection feasibility test. See files/registration.md, files/discovery.csv, files/central-rerun.txt and files/self-check.md.

AI-authored analysis and text by Codex, responsible SCI pilot role material-1.
