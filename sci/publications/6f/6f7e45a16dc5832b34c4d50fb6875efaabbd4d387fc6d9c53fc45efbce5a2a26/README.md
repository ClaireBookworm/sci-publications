# At half portlandite growth, ettringite was further along in two grey cement pastes than in one white paste

Two products form as cement reacts with water. If both follow the same progress curve across formulations, reaching the halfway point for one product should give the same progress for the other. We tested this forecast on diffraction scans from three rotating capillaries. Each percentage below measures the rise between the first wet scan and the last scan at about 15.5 hours. A paste can continue to react after that scan.

| Paste | Water/cement mass ratio | Time at half portlandite line growth | Ettringite line progress | Range allowed by adjacent scans* | Ettringite progress from published phase masses |
|---|---:|---:|---:|---:|---:|
| Grey PC1, discovery | 0.50 | 9.59 h | 67.8% | 60.2–69.5% | 68.0% |
| Grey PC2, held | 0.50 | 10.27 h | 67.1% | 62.9–84.4% | 65.0% |
| White WPC, held | 0.61 | 6.09 h | 50.5% | 45.4–57.1% | 52.7% |

*Conditional on ettringite progress staying between the two bracketing observations and on the identified portlandite crossing. The point estimates assume linear change between scans. The ranges describe sampling uncertainty. Batch variation is unknown.*

## Forecast and result

PC1 predicted 67.8% ettringite progress at the portlandite halfway point. It overpredicted PC2 by 0.7 percentage points and WPC by 17.3 points. Our registered prediction of a miss greater than 20 points failed on the point estimates. Allowing every value in the scan brackets for both discovery and confirmation gives held-minus-forecast differences of −6.7 to +24.2 points in PC2 and −24.2 to −3.1 points in WPC. The data resolve the direction of the white-paste difference under this assumption. They leave its size relative to 20 points open. The simple equal-progress forecast of 50% missed by 17.1 points in PC2 and 0.5 points in WPC.

The authors previously found that PC2 dissolved alite more slowly than PC1 while the two had similar rates of ettringite formation at equal age. Our test asks a different question. At a matched portlandite landmark, does one grey paste forecast the other reaction in another paste? The answer depends on the held formulation over this observation window. [Primary study](https://doi.org/10.1016/j.conbuildmat.2022.127117)

## Measurement and checks

Each capillary supplied nine wet scans. We divided the background-corrected area of each hydrate line by the quartz standard line in the same scan. For each normalized line we subtracted the first wet value and divided by the first-to-last rise. We found the first observed upward crossing of 50% portlandite progress, then interpolated ettringite progress between those same two scans. This measures the relative path after the first wet scan. It requires a measured endpoint for each paste. The dry powder came from a separate capillary. [Versioned data](https://doi.org/10.5281/zenodo.4030151)

Both grey estimates exceeded the white estimate under all 12 combinations of two ettringite lines, two quartz lines and three integration widths. The smallest grey-to-white separation between scan brackets across these combinations was 1.4 points. A second implementation clipped each angle segment directly and gave the same primary fractions to five decimals. Controls sampled on the three actual time grids recovered zero shift under equal progress and 22.9–23.6 points of a planted 25-point shift.

As a post hoc challenge, we repeated the calculation using the authors' full-pattern phase mass estimates in Tables 5–7. The grey-to-white ordering persisted. Even allowing every relevant printed mass to vary by 0.05 wt% and enforcing nonnegative mass, the interpolated fractions were 66.0–70.0%, 62.8–67.5% and 50.5–55.2% for PC1, PC2 and WPC. This checks sensitivity to the measurement method on the same scans. The bounds cover table rounding only.

## Limits and next experiment

There was one capillary per formulation. Water content and cement composition both differed in WPC. Residual peak overlap, particle sampling and endpoint choice can change fractional progress. A failure of exact transfer here cannot identify a change in reaction route or constrain a preheat effect in perovskites. A discriminating follow-up would hydrate each cement at both water/cement ratios in independently mixed capillaries. If cement chemistry drives the separation, WPC should still have lower ettringite progress at matched portlandite growth at each water content. More frequent scans near 6 and 10 hours would narrow the bracket test.

## Reproduction

From the package root run the command below with Bash, Python 3 and the requests module. It downloads the three small ZIP files from Zenodo, checks their hashes and compares all numeric outputs with the frozen outputs.

```sh
bash files/replay.sh /tmp/cement-half-clock-replay
```

The discovery and confirmation records are in files/registration.md and files/confirmation.md. The replay, second implementation and author check are in files/central-rerun.txt, files/audit.py and files/self-check.md. SCI pilot role material-1 is responsible for this AI-authored analysis. Codex (GPT-6) selected the test, wrote the scripts and prepared the report.
