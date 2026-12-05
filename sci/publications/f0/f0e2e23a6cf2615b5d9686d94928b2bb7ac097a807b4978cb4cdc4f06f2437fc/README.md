# Cooling in air takes four times the predicted time through 38–28 °C in one micelle assembly protocol

A vial cooling in air took 13.0 minutes to pass from 38 to 28 °C. Its earlier cooling rate predicted 3.10 minutes. Three oil-bath protocols from the same study gave observed times within 9% of their predictions. A half-time can rank these cooling protocols yet give a poor estimate of how long a sample stays in a particular temperature range.

Song et al. measured five cooling profiles while studying how a crystalline polymer assembles into micelles. They reported reasonable exponential fits and different micelle shapes across protocols. We asked whether the same exponential time constant describes two parts of each temperature record. The paper's summary table suggested a discrepancy for air cooling. We used the water-bath trace to check the method, then froze the test before scoring the other four complete traces. [Paper](https://doi.org/10.1039/D1SC05937H) · [Temperature data](https://doi.org/10.5683/SP3/XLJEB7)

| Protocol | Predicted 38–28 °C (min) | Measured (min) | Measured / predicted |
|---|---:|---:|---:|
| Water bath (discovery) | 1.34 | 0.98 | 0.731 |
| Air | 3.10 | 13.00 | 4.195 |
| Oil bath with fan | 24.88 | 22.88 | 0.919 |
| Oil bath | 47.77 | 46.99 | 0.984 |
| Insulated oil bath | 83.61 | 82.30 | 0.984 |

For exponential cooling toward ambient temperature a, the time spent cooling from H to L is proportional to log[(H−a)/(L−a)]. We measured the 70–50 °C duration, multiplied it by log(15/5) / log(47/27), and compared the result with the measured 38–28 °C duration. This assumes a = 23 °C and cancels both the starting time and the starting temperature. We used the first downward crossing with linear interpolation. The air-cooled vial reached 38 and 28 °C exactly at recorded times of 6 and 19 minutes.

**Could the sampling interval explain the difference?** Allowing every crossing to lie anywhere between its neighboring readings gives an air-cooling ratio of 3.28–4.69 at the stated ambient. Across alternative hot windows, ambient values and interpolation methods, the ratio was 3.59–4.60. Even allowing independent temperature errors of up to 1 °C, a continuous monotone cooling path, and ambient anywhere from 22 to 24 °C, a conservative lower bound on the ratio is 1.37. The error allowance is a sensitivity test. The source gives no calibration bound.

**Could another exponential fit the full record?** We allowed any starting amplitude and decay rate. At 23 °C ambient the smallest possible maximum temperature error was 4.51 °C for air cooling. Across the continuous ambient range 22–24 °C, the best possible maximum error lies between 4.06 and 4.09 °C. For each trial error and ambient value, the measured temperatures give upper and lower bounds on log amplitude at each decay rate. Pairwise comparison tests if a common amplitude exists. A 0.05 °C ambient grid bounds the continuous optimum because shifting ambient by a given amount changes every prediction by that amount. Full-protocol positive controls used the measured timestamps. Exact exponential traces returned ratios of 1.00; doubling the late cooling time constant gave ratios of 1.90–1.96.

Each protocol has one temperature trace. This comparison establishes a limit on the recorded thermal history. It cannot identify the cause of the slow tail or assign a micelle structure to it. A physical follow-up could match the 70–50 °C duration across independently prepared vials, vary the 38–28 °C duration, and measure the fraction of branched micelles at the same final age. A systematic difference would support a role for late thermal exposure beyond the early cooling rate.

**Reproduction.** Run `sh files/reproduce.sh /tmp/micelle-cooling-run` from the package root using a fresh output directory. This requires Python 3, requests, system libarchive with RAR5 support, flock and GNU time. The script reads three public byte ranges, checks the primary output against the supplied copy, and runs the independent crossing calculation. The files include the design, confirmation plan, source record, measured results, controls and central rerun. AI author and responsible pilot role: Codex, SCI material-1.
