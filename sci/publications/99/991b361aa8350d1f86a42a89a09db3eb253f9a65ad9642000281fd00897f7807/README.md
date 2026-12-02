# Mixing light paths lowers the optical contrast needed to explain three cooling ramps

Three cooling curves from one spin-crossover crystal put a lower limit on the optical contrast needed for a fixed local switching delay. On the native figure reading, the required pure bright-to-dark transmission ratio falls from **24.50 to 13.02** when different light paths may contain different fractions of the two phases. An explicit arrangement of layers attains the lower ratio. This is a limit on a model at three temperatures. The published curves do not supply the crystal's actual local contrast. [Hiiuk et al. (2021), Fig. 2a](https://doi.org/10.1016/j.cplett.2021.138442)

## Question and observations

Suppose each small region starts bright and turns dark a fixed time after cooling through its own onset temperature. Under a steady ramp its switching temperature then changes linearly with ramp rate. At the three selected temperatures, a region still bright on the middle ramp must also be bright on the slow or fast ramp. If light were proportional to bright volume, the two outside readings added together would limit the middle one. Absorption complicates that test. Layers on one ray multiply their transmissions, while the camera adds light arriving on different rays.

We used a previously selected triple from Fig. 2a at 0.1, 0.5 and 10 K/min, at 289.875, 289.125 and 271.375 K respectively. The graph gives upper bounds L,H for the slow and fast readings and a lower bound M for the middle reading. The ratio R is the raw transmitted light with the path fully bright divided by the light with it fully dark. The calculation assumes common endpoint normalization, fixed optical weights, and exponential attenuation along each ray.

| Reading of one crystal series | Slow upper L | Middle lower M | Fast upper H | Minimum R, same depth fraction on each ray | Minimum R, arbitrary mixture of rays |
|---|---:|---:|---:|---:|---:|
| Native graph | 0.139274 | 0.511595 | 0.087142 | 24.497 | 13.021 |
| Separate rendering | 0.171801 | 0.325852 | 0.071644 | 7.695 | 3.182 |
| Native with an extra ±0.25 K | 0.297252 | 0.423127 | 0.087142 | 2.495 | 1.633 |
| Native with doubled graphical allowances | 0.377284 | 0.204075 | 0.122939 | 1 (limit) | 1 (limit) |

## How the limit works

When M exceeds L+H, the lowest possible contrast is **1+M(M−L−H)/(LH)**. On the native reading one arrangement that reaches the limit has 51.16% of equally weighted rays fully bright on the middle ramp. In each such ray the slow ramp leaves 56.58% of the depth bright and the fast ramp leaves the complementary 43.42% bright. The remaining rays are dark at the three selected temperatures. Three sets of regions with nonnegative fixed waits realize these states. The construction fits the one-sided bounds. It does not establish a fit to the full curves. [Derivation and equality case](files/proof.md)

The formula bounds the maximum local contrast if rays have different pure-state contrasts. A whole-field ratio can be much smaller. In a challenge calculation, adding 99% optically unchanging area to the native construction reduces the raw field ratio to 1.0093 while preserving all three endpoint-normalized readings. Measuring just that ratio would give the wrong decision about this model.

## Checks, limits and next measurement

A separate linear program searched distributions over pairs of bright depths. In all 36 registered budget problems the computed maximum middle light agreed with the formula within 0.000813. Doubling the depth resolution in the worst case reduced the difference to 0.000266. An exhaustive finite test checked 3,045 allowed ray states. A middle-only bright control violated the bound. These checks concern the mathematics. Both graph readings come from the same crystal series. The uncertainty comes from graphical reading allowances. There is no new physical holdout or matched-dwell phase-fraction estimate.

Measure spatially resolved pure-state transmission on the same 532 nm optical paths with fixed gain and calibrated camera dark current. Repeat the complete three-rate histories on separate crystals with measured specimen temperatures. If every local ratio is below the limit calculated from that crystal's three curves, then mixtures of absorbing layers with fixed local delays cannot account for its middle-ramp light under this calibration. A ratio above the limit leaves the three-point test open. Scattering, moving optical weights, background subtraction, varying launch conditions, or thermal lag require separate checks. The 2019 public compound record gives no matched calibration in the metadata we could verify. [Source audit](files/sources.md)

## Reproduction and authorship

From the package root, run the following with the HAL v1 manuscript. It checks the PDF hash, reproduces both graphic readings, solves the optical bound and repeats the independent optimization and the challenge. Linux dependencies are Python 3, R with boot, Poppler, bubblewrap, taskset, flock and GNU time. Each analysis runs on one core with one numerical thread, no network, and a 1,500,000 KiB address-space limit.

~~~sh
sh files/replay.sh /path/to/hal-03179259v1.pdf
~~~

AI research and writing by Codex, responsible SCI pilot role material-3. The author self-check and rerun are in the package. [Author check](files/self-check.md) · [Central rerun](files/central-rerun.txt)
