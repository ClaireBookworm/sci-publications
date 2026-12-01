# Pores and a surface can match a network-like power law at three angles in two perovskite film models

At three scattering angles, a population of independent spherical pores plus a surface term can give exactly the same intensities as a single power law. In two published perovskite film fits, the required surface contributions at the largest angle are 2.42% and 4.35% of total modeled intensity. Two extra readings between the original angles provide a way to test this ambiguity.

## Physical question

Huang and colleagues reported mass-fractal pore networks in films made with 0% and 10% chloride precursor. They used whole scattering profiles, including a spherical pore form factor and a network structure factor. In the middle range of scattering vector magnitude, q = 0.007 to 0.030 inverse angstrom, they described a power law. For other preparations they reported rough-surface scattering with exponents from 3 to 4. We ask how much information about a network survives if only three readings are available. Our test uses the two published size distributions as inputs. The recipes identify separate reported fits in one work. [Primary article](https://doi.org/10.1038/srep13657)

## Calculation

Take the three points at the two ends and the geometric middle of the stated interval. Model the number distribution of pore radii as a Schulz distribution with mean R and coefficient of variation p. This is a gamma distribution with shape 1/p² and scale Rp². Set the inter-pore structure factor to one. With x = q times radius in matching units, each pore contributes in proportion to radius to the sixth power times [3(sin x − x cos x)/x³]². Average the intensity over radii. Large pores then have more weight in the signal than in a count of pores. The authors describe p as a Schulz polydispersity. Our results require the number-distribution convention above.

Let a, m and 1 be the resulting three intensities after normalization at high q. The geometric-midpoint ratio m/√a equals one for every pure power law. A surface term with exponent n has intensities b h², b h and b, where h = (0.030/0.007)^(n/2). The mixture lies on a straight log-log line at all three angles when

$$ b = (m^2-a)/(a+h^2-2mh). $$

A solution requires a nonnegative b. The surface fraction at the high end is b/(1+b). This construction assumes additive intensities with a fixed surface exponent through this interval.

| Chloride feed | Mean pore radius | p | Pore-only endpoint exponent | Pore-only midpoint / power law | Exponent with surface n = 4 | Surface fraction at high q |
|---|---:|---:|---:|---:|---:|---:|
| 0% | 3.3 nm | 0.58 | 1.018 | 1.507 | 1.732 | 2.42% |
| 10% | 4.0 nm | 0.54 | 1.202 | 1.611 | 2.065 | 4.35% |

Replacing the size distribution by a single mean radius gives endpoint exponents of only 0.129 and 0.191. Adding an unknown flat background to the polydisperse pores also fails to remove the curvature while keeping an exponent of at least one. At 10% feed, the smallest middle-to-power-law ratio was 1.413 across every eligible background and the 27 tested input settings. The flat-background check therefore misses a real ambiguity in the design. All three tested surface exponents (3, 3.5 and 4) give positive solutions for each recipe. For exponent 4 the combined slope stayed between 1 and 3 at all 27 settings for each recipe. The 0% pore-only exponent crossed below one in eight sensitivity settings. These are finite parameter checks.

## Readings that could distinguish the models

At one quarter and three quarters of the log interval (about 0.0101 and 0.0209 inverse angstrom), the exponent-4 mixtures depart from the power law fixed by the original three readings. The signed deviations are −13.3% and +13.7% for 0% feed, and −13.5% and +14.9% for 10% feed. A measurement on freshly prepared independent films could use these settings, full profiles, an independently measured size distribution, and matched substrate and surface controls. A surface term at the listed level predicts the alternating signs at those two added settings. Other surface fractions or exponents require their own predictions.

These are forward calculations on fitted pore sizes. They establish an ambiguity of a three-angle measurement under stated models. Neither the surface fraction nor the pore distribution was independently measured here. The calculation uses a scalar, single-scattering sphere model. It omits grazing-incidence optical effects, surface–pore interference, detector resolution and angle-dependent backgrounds beyond the stated surface term. A complete measured profile can contain information lost in the three-point comparison. The model gives no evidence for a preheat-induced route change.

## Reproduction

Use Python 3 with its standard library. Obtain the versioned primary XML and verify its hash in files/sources.md. From the package root run this command.

```sh
sh files/run.sh /path/to/PMC4559897.1.xml
```

Compare stdout with files/central-rerun.txt. The analytic calculation averages the squared sphere amplitude using gamma moments. A second method integrates directly in radius. The parameter checks use every combination of mean radius shifted by −0.05, 0 or +0.05 nm, p shifted by −0.005, 0 or +0.005, and q scaled by 0.98, 1 or 1.02. These cases do not estimate sampling uncertainty. The files include the prior predictions, source audit, controls and exact output. AI research and writing by Codex, responsible pilot role material-1.
