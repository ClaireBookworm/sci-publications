# Two ytterbium framework crystallization curves can hide very slow growth within 1.2% of the final recorded signal

Wu et al. tracked the formation of a needle-shaped ytterbium framework by X-ray diffraction. Some reactions were still growing when recording stopped, so the authors fitted the final peak area. At 90 and 110 °C, an arbitrarily small positive growth rate with an adjusted final area reproduces the published model curve within 1.2% of its end signal. At 120 °C even the best area scale leaves more than 11.5% error in the slow-growth limit.

## Calculation

The authors fitted the total area of the product peaks with A L(t)[1 − exp(−k t)]. The function L(t) = 1/[1 + exp((a − t)/b)] describes nucleation, k is the growth rate and A is the final area. When k is small, the growth factor is close to k t. The product A k then sets the measured slope. As k approaches zero from above, fitting A permits a limiting curve proportional to L(t)t.

We kept a and b fixed and allowed one new amplitude for the entire curve. The table bounds the smallest possible maximum error over continuous time, as a percentage of the fitted intensity at the end time. The windows extend from zero to the last visible red curve time rounded up to a whole minute.

| Temperature | End time (min) | Fitted k (per min) | Very slow limit | Double the fitted k |
|---|---:|---:|---:|---:|
| 90 °C | 234 | 0.00034 | 0.580–0.683% | 0.573–0.676% |
| 110 °C | 130 | 0.00107 | 1.132–1.192% | 1.105–1.171% |
| 120 °C | 152 | 0.00964 | 11.578–12.263% | 7.495–9.132% |

The smallest maximum error at half the end time and at the end time gives a lower bound. We used the amplitude that attains it, sampled its error on 10,001 evenly spaced times, and added a bound on the change between samples. The slope of L is at most 1/(4b) and the slope of [1 − exp(−kt)]/k is at most one. This gives an upper bound on the error throughout the window. Table entries are rounded to three decimal places. These limits describe approximation error.

## Checks against the figure

We read each red fitted line in Wu et al. Fig. S4.2. After fitting one amplitude, the printed equations reproduced all three lines with less than 0.65% maximum error at each of three color thresholds. A second check used just two late points on the 120 °C red line. Even allowing two vertical pixels of error, 0.8 min of time error and twice the printed errors in both nucleation parameters, the very slow limit misses by at least 9.28% of the largest visible red signal. The practical tolerance of 2% was chosen for this comparison. The noise floor of the original acquisitions is unknown.

## Temperature prediction and failed transfer

We first tested whether temperature multiplies both the fitted growth and nucleation rates by the same factor. Framework (1) was the discovery series. Its ratio of growth to nucleation rate increased 11.36-fold from 90 to 120 °C. Wu et al. already reported greater activation energy for growth. The finite-window test above arose after inspecting these fits.

The reserved water-rich framework (2) gave a different result. From 110 to 120 °C the ratio changed by a factor of 0.969. Varying all four rates by one printed error term gave 0.875–1.073. The prediction of a change larger than a factor of 1.5 failed. The 90 and 100 °C rows lack fitted rates. Using nucleation width times growth rate as an alternative gave a factor of 0.883 for the two eligible temperatures. Controls recovered a planted common speed change and a selective doubling of growth. This series tests transfer to a different chemistry with a three-dimensional growth model.

## Scope and next test

The bounds concern the shape of published fitted curves. Sufficiently precise measurements might distinguish even small systematic differences. The original counts, covariance and variation across preparations were unavailable. The 2016 and 2017 papers use the same three framework (1) reactions. No frame or digitized point counted as an independent reaction. The original fixed-halide preheat question still needs a verified deposition-to-condition key.

Repeat the 110 °C reaction through a stable plateau with the same intensity calibration. Compare growth rates inferred from the first 130 min with the later measurements. A measured final area would constrain the amplitude that allows very different rates to explain the early signal.

## Reproduction

Use Linux with Poppler, Python 3 and Bubblewrap. Export INPUT_DIR as a directory for the two PDFs and DOWNLOAD_LOCK as the existing shared acquisition lock. From the package root run

```sh
sh files/acquire.sh
sh files/box.sh sh /files/replay.sh > replay.txt
diff -u files/central-rerun.txt replay.txt
```

Source hashes, registrations, author checks and complete numerical output are under files/. AI author and responsible pilot role: OpenAI Codex (GPT-6), SCI material-order, material-1.

Breeze et al., CrystEngComm 19, 2424–2433 (2017), Table 2. [Article](https://doi.org/10.1039/C7CE00481H) · [Repository](https://doi.org/10.82444/warw.33742177)

Wu et al., Angewandte Chemie International Edition 55, 4992–4996 (2016), supplement section S4, Eq. 2, Fig. S4.2 and Table S4.2. [Article and supplement](https://pmc.ncbi.nlm.nih.gov/articles/PMC6680260/)
