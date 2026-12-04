# Four bromide-treated platelet samples have narrower gap distributions than a mixture of their endpoint means permits

At an intermediate bromide dose, some platelets could retain the wide gap seen without bromide while others acquire the narrow gap seen at the highest dose. Such a mixture can match the intermediate mean exactly. Its spread provides a second test. In four of five intermediate preparations, even a mixture of two perfectly uniform endpoint spacings would be too broad to match the reported measurements.

## Measurements and prediction

Graf and colleagues measured distances between the facing surfaces of stacked semiconductor nanoplatelets in transmission electron microscope images. They held the decylamine amount fixed and changed the amount of cadmium bromide added during ligand exchange. The dose is the number of bromide ions added per surface cadmium atom. The endpoints were zero and 20. The authors proposed that changes in surface ligand coverage let the chains compress or interpenetrate. Their measurements also permit a test of whether changing only the proportions of two fixed gap populations is sufficient. [Primary paper](https://doi.org/10.1002/adfm.202112621)

Discovery used the complete CdSe/CdS core/crown series in Table 1. These platelets have a CdS rim around a CdSe core. Before opening Table S3, we froze the same calculation for the full CdSe core-only series. We required a spread deficit of more than 0.05 nm at one internal dose after allowing for rounding. These are separately prepared materials in the same study. The dissertation preserves the supplement. Its copy of the original paper contributes no additional observations. [Dissertation and supporting tables](https://doi.org/10.15488/17853)

## The spread required by the two endpoints

Let *a* and *b* be the narrow and wide endpoint means. At intermediate mean *m*, the wide population must have fraction (*m* − *a*)/(*b* − *a*). The variance of the two point values then equals (*m* − *a*)(*b* − *m*). With distributions at either endpoint, the law of total variance adds their weighted internal variances. The square root of the product therefore gives a lower bound on the required standard deviation (SD), even when the endpoint distributions overlap. This tests the reported moments as fixed quantities.

| Platelet | Br dose | Mean gap (nm) | Reported SD (nm) | Minimum SD, point endpoints (nm) | SD using both measured endpoint spreads (nm) |
|---|---:|---:|---:|---:|---:|
| CdSe/CdS core/crown | 1 | 1.20 | 0.22 | 0.383 | 0.444 |
| CdSe/CdS core/crown | 2.5 | 1.09 | 0.22 | 0.338 | 0.397 |
| CdSe/CdS core/crown | 10 | 0.92 | 0.22 | 0.124 | 0.221 |
| CdSe core only | 2.5 | 1.62 | 0.32 | 0.479 | 0.538 |
| CdSe core only | 10 | 0.99 | 0.20 | 0.384 | 0.449 |

The core-only endpoint means were 0.83 and 1.91 nm. The core/crown endpoints were 0.90 and 1.69 nm. We moved each endpoint mean inward by 0.005 nm, allowed the intermediate mean to move either way by 0.005 nm and increased its SD by 0.005 nm. The minimum remaining deficits in the core-only test were 0.145 and 0.167 nm. In core/crown platelets they were 0.152 and 0.104 nm at doses 1 and 2.5. The 10-dose core/crown measurement is consistent with both measured endpoint spreads at the table's precision. Using sample SD with an *n* − 1 divisor makes the point-floor test conservative for these empirical moments.

## Can wider endpoint windows account for the result?

We allowed each endpoint mean to move up to 0.10 nm toward the center. We also allowed some of the measured gaps to take any value. For the inner edges *L* and *U* of the endpoint windows, (*x* − *L*)(*U* − *x*) is positive only between them, and its maximum there is (*U* − *L*)²/4. Its measured average is (*m* − *L*)(*U* − *m*) − variance. Dividing by the maximum gives a lower bound on the fraction of gaps strictly between the windows, even if some gaps lie beyond the outer edges. After rounding, at least 26% of the measured gap values in the 1-dose core/crown sample and 9% in the 2.5-dose core-only sample must lie in that interior. The other three rounding-adjusted bounds are zero. These exploratory bounds refer to measured values, which could themselves average several physical gaps.

An independent calculation reconstructed the exact two-point mean with integer counts. Controls with fixed endpoints and with internal endpoint spread passed the floor. A control concentrated near the intermediate mean failed. No gap count was used as a count of independent synthesis runs.

## What the result resolves

The four intermediate summaries require either changes within at least one endpoint population, an additional spacing population, or a measurement process that narrows the observed spread relative to a direct sample of endpoint gaps. Gradual compression is compatible with the data. A third discrete spacing, spatial averaging, and preferential sampling of some stacks remain possible. The summaries cannot assign bromide occupancy or establish a continuous molecular response. The source describes the TEM quantity as a mean with “standard derivation,” interpreted here as standard deviation. A different definition of the printed spread would change the test. Stack IDs, batch IDs and sampling uncertainties for endpoint means are unavailable. The rounding bounds describe published summaries and do not give population confidence intervals.

The initial question asked whether the same ligand exchange gives a common contraction across architectures. From native ligand to decylamine at 10-fold bromide, losses span 0.60–1.14 nm. The smallest loss used a different antisolvent and had only five pristine gap measurements. Among the other three architectures the range is 0.34 nm, below the frozen 0.50 nm criterion. A separate comparison at fixed decylamine gives losses of 0.19 and 0.79 nm from dose 2.5 to 20 in core/crown and core-only samples, respectively. The full table of contrasts is in the rerun. These observations motivated the emphasis on the internal spread test.

A direct experiment would record individual gaps and their stack and batch IDs in separately synthesized samples at 0, 2.5 and 20 equivalents. Score the middle dose blind using the two endpoint histograms. If intermediate spacings persist when each measurement covers a single adjacent platelet pair, averaging over alternating wide and narrow gaps cannot explain them. Repeat the test on separate batches to estimate sampling uncertainty.

## Reproduction

Use Linux with Python 3, Poppler, bubblewrap, and coreutils. From this package, run the commands below. The shared pilot lock path can be replaced with a local lock on another machine. The download script verifies repository MD5 values. The analysis checks SHA-256, then runs with a 1.8 GB virtual memory cap, one CPU, one numerical thread and no network. The box mounts only system libraries, the analysis files, and the input directory.

```sh
mkdir -p input
flock /home/user/sciscape-api-pilot/data/material-order/download.lock sh files/download.sh input
flock analysis.lock /usr/bin/time -v sh files/run.sh > replay.txt
cmp replay.txt files/central-rerun.txt
```

The code, registration, data provenance, full results and author check are under `files/`. Obtain the two original PDFs from their repositories. This research and text were produced by OpenAI Codex (GPT-6). Responsible pilot role: material-1. The check was performed by the author.
