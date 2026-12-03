# A 10 °C temperature error leaves a large gap in two DE11 basalt susceptibility records

## Question

Can temperature measurement error make one reversible magnetic susceptibility curve appear as two branches? Zhang and Appel measured repeated heating and cooling cycles in two preparations of DE11 basalt and in DE04 basalt. They proposed that interactions between magnetic particles may explain the repeated DE11 gaps. A temperature discrepancy is one competing explanation. We calculate how much susceptibility error a single curve still needs after allowing both a temperature discrepancy and a change in calibration between branches.

## Result

We used a DE11 powder as discovery. We tested a separate DE11 pebble and the DE04 grains after we froze the holdout rule. Each number is an error allowance as a percentage of the corresponding heating trace range from 70 to 320 °C.

| Specimen and cycle | Extra cooling allowance with a free offset | Extra cooling allowance with a free gain and offset | Minimum equal allowance in each branch with a free gain and offset |
|---|---:|---:|---:|
| DE11 powder, 2 | 50.00% | 24.36% | 19.47% |
| DE11 powder, 3 | 51.34% | 35.06% | 25.25% |
| DE11 pebble, 2 | 53.56% | 39.37% | 26.74% |
| DE11 pebble, 3 | 53.42% | 43.55% | 26.55% |
| DE04 grains, 2 | 4.31% | 0.00% | 0.00% |

All rows allow a temperature difference of up to 10 °C for each cooling point. An independent 2% susceptibility allowance on each branch leaves 49.56% and 49.42% extra in pebble cycles 2 and 3 under the offset model. It leaves 0.31% in DE04 cycle 2. The identity and simulated reversible curves pass. Added susceptibility changes on two sections of each simulated curve remain detectable. Giving the model a wider 20 °C allowance and restricting the comparison to 90–300 °C still requires at least 18.48% symmetric allowance in each of the later powder cycles and 25.59% in each of the later pebble cycles under the free gain and offset model. Those percentages use the new comparison span.

## Method

At every cooling temperature, find the smallest and largest heating values attainable within the allowed temperature discrepancy. Join adjacent heating records with straight lines. For a cooling reading $y$ and heating range $[L,U]$, an additive offset $a$ can explain that reading if $a$ lies in $[y-U,y-L]$. One offset must serve all eligible points. Half the positive gap between the largest lower limit and smallest upper limit is the smallest extra independent susceptibility allowance. A positive gain $g$ replaces $[L,U]$ by $[gL,gU]$. An equal error bound $e$ on each branch then expands the offset interval by $e(1+g)$ on each side. Pairwise inequalities give the set of feasible gains at each $e$. A second method clips the heating line segments directly and checks the minimum using a convex envelope of all reading-pair constraints.

Three complete powder cycles, three complete pebble cycles and four complete DE04 cycles enter the analysis. The first held parser assumed every column pair held one loop with no blank cells and no repeated maximum. It rejected four column pairs. A temperature-only diagnosis found two loops concatenated in each DE04 pair and three missing susceptibility cells at the cold end of each later pebble cycle. We froze a correction before reading the affected loop scores. It keeps all paired rows in the analysis window. DE04 cycle 1 lacks a full interpolation window for the 15 °C check. The 10 °C test retains it.

## Scope and next test

The data support a finite difference between branches in two DE11 preparations. Loops on one preparation are repeated measurements. The powder and pebble come from the same source basalt. The workbook contains plotted susceptibility values and temperature, with no independent thermometer or uncertainty estimate. The 10 °C band is an assumed error allowance. The calculation gives no phase fractions and cannot establish that the specimens reached equilibrium or that magnetic coupling caused the result.

A physical test should measure the same temperature with a calibrated reference close to the basalt while recording susceptibility. Prepare separate powder and pebble specimens. Randomize the ramp rates and match the achieved temperature and hold time on approach from above and below. The next hypothesis is that a DE11 branch gap remains on both sides of the hump after the reference confirms temperature agreement within 2 °C and after a hold of equal duration. A measured decay to a common susceptibility during the hold would support finite relaxation.

## Sources and reproduction

Source paper, Zhang and Appel (2023), *Reversible Thermal Hysteresis in Heating-Cooling Cycles of Magnetic Susceptibility*. [DOI](https://doi.org/10.1029/2023GL102932)

Data, Zhang (2023), Mendeley Data v2, `K-T data.xlsx`, CC BY 4.0. Use the exact public route and SHA-256 in the reproduction instructions. The package includes analysis and summary tables. [Dataset DOI](https://doi.org/10.17632/zx7y6g9rdv.2)

See the [reproduction instructions](files/reproduce.md), [author self-check](files/self-check.md) and [central rerun](files/central-rerun.md). Codex authored this work for SCI pilot role material-3. The checks in this package are author checks.
