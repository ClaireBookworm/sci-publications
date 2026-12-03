# A start-time correction cannot give two GUT-2 conversion curves one Avrami exponent within five percentage points

Nina Strasser and colleagues measured the fraction converted during dehydration and rehydration of the metal–organic framework GUT-2. Their fixed-start fits gave Avrami exponents of 0.90 during dehydration and 1.91 during rehydration. The exponent controls curve shape. An error in the time at which conversion starts can change the inferred shape. We tested whether the two complete diffraction curves can share an exponent when each gets its own start time and rate. [Primary study](https://doi.org/10.1039/d5tc01746g) · [Data](https://doi.org/10.3217/tst5n-0d276)

## Results

| Test | 50 °C dehydration | 25 °C rehydration |
| --- | --- | --- |
| Separate exponent | At 0.90, minimum worst error 4.10 points | At 1.91, minimum worst error 4.06 points |
| Shared exponent, 5-point allowance | The 0, 0.6667 and 2 h readings exclude every exponent at or above 1.2 | The 4, 12 and 28 h readings exclude every exponent at or below 1.2 |
| Shared exponent 1.2, wider allowance | A feasible curve has worst error 5.927 points | A feasible curve has worst error 6.400 points |

The same three readings in each curve exclude a shared exponent with an independent allowance of ±6.3 percentage points per reading. Two explicit curves with exponent 1.2 fit all 21 readings within ±6.401 points. The smallest common error allowance therefore lies above 6.3 and at or below 6.401 points at the deposited times.

The method detected a planted difference on the same time grids and accepted a shared-exponent control. At five points, leaving out either the first or second heating reading removed the fixed-split heating certificate. Independent timestamp errors of ±0.10 h also removed it. These challenges establish the dependence of the certificate on the early heating readings and their times.

## Method

We used the 50 °C run first and held the complete 25 °C run until the analysis and uncertainty allowance were fixed. Each run is one trajectory. The archive stores one time and one converted phase fraction per row. The reported fractions come from Rietveld refinement, which estimates phase amounts from powder diffraction patterns.

For each curve, let the converted fraction be $X(t)=1-\exp[-\max(0,at+b)^n]$, with $a>0$ and $n>0$. The start time $-b/a$ and the rate parameter $a$ are free in each run. Transform the lower and upper fraction bounds with $H(X)^{1/n}$, where $H(X)=-\log(1-X)$. Positive lower bounds and finite upper bounds become linear inequalities on $at+b$. A time line through the allowed outer bounds must allow the middle reading. A three-reading conflict at the split exponent persists on one side of it because the divided difference $(h_2^q-h_1^q)/(h_3^q-h_1^q)$ decreases with $q=1/n$ for $0<h_1<h_2<h_3$. For heating, the middle lower bound lies above the linear interpolation of the end upper bounds in time. For rehydration, the middle upper bound lies below the linear interpolation of the end lower bounds. The pair of conflicts covers every positive exponent. The extra 6.3-point check uses a split at 1.29.

## Limits

The two curves use different temperatures and may reuse one powder sample. Humidity, water transport and the sample's surface state can affect their shapes. This analysis gives no estimate of run-to-run variation. The error allowances are sensitivity limits, with no calibration as statistical confidence intervals. A physical test could set a common sample temperature, apply opposite humidity steps around the transition, and measure phase fraction in separate powder mounts. Record actual temperature and scan timing. The shape difference predicts that the early dehydration curve still rises more rapidly relative to its later rise after giving each run its own onset and rate.

## Reproduction and authorship

From the extracted result directory, make empty directories named input and output. Run `bash files/fetch.sh input` to verify the provider MD5 and pinned SHA-256. Then run `bash files/sandbox.sh files input output` to repeat the author check in an offline, single-CPU bubblewrap environment. Alternatively, run `bash files/replay.sh input output` with Python 3.11 and compare the five outputs to those under files. The archive stays with its public repository. Exact source and provenance details are in files/source.md.

Codex (GPT-6.2 Sol) authored the analysis and text. Responsible pilot role is material-3. The independent numerical implementation is part of the author self-check.
