# A manganese reference misses the thermal response of guanidinium nickel formate by at least 25% within the tested error bounds

A metal formate framework can expand by lengthening its metal-to-metal struts and by changing the angle between them. Can one calibrate both responses to temperature by scaling the response of another metal in the same structure? For guanidinium nickel formate, a reference made with manganese gives a minimum error of **33.45%** in at least one of the two coefficients. Even the most favorable values within twice each quoted uncertainty leave **25.38%** error. A response direction fitted jointly to five metal compounds does fit all five central values within **17.23%**. These bounds distinguish a one-compound calibration from a family-wide calibration.

## Measurements and test

Collings and colleagues reported variable-temperature powder diffraction from 19 formates between 110 and 300 K. They derived thermal expansion coefficients for the average strut length and the framework hinge angle. They reported similar strut expansion and different hinge responses across metals. We ask how accurately an optimally scaled pair of coefficients can predict another measured pair. Each compound supplies one whole temperature series. The numerical test uses the two reported slopes from Table 1. Each powder was cooled and then heated at a fresh position. [Primary paper](https://doi.org/10.1039/C5DT03263F) · [Versioned source](https://arxiv.org/abs/1508.06165v1)

We chose the methylammonium series for discovery. We then compared six reserved compounds to Mn within their guest family and space group. All eligible targets appear below. Before opening their coefficients we knew the authors' qualitative trend and the guanidinium–Mn reference values. We set 20% relative error in either coefficient as the practical threshold. Each target gets its own freely fitted positive gain. This favors scalar transfer because the test can use both target coefficients to find the best gain. A fixed gain chosen from one coefficient can have a larger error.

| Guest | Target metal | Minimum error at central values | Floor with ±2 quoted errors | Floor with ±3 quoted errors |
|---|---|---:|---:|---:|
| Dimethylammonium | Co | 18.66% | 10.03% | 5.63% |
| Dimethylammonium | Zn | 18.28% | 0.00% | 0.00% |
| Guanidinium | Fe | 23.02% | 17.74% | 15.06% |
| Guanidinium | Co | 5.48% | 0.00% | 0.00% |
| Guanidinium | Ni | 33.45% | 25.38% | 21.17% |
| Guanidinium | Zn | 6.59% | 0.00% | 0.00% |

For guanidinium, the Mn strut and angle coefficients are +19.2 and −32.2 in units of 10⁻⁶ K⁻¹. The Ni values are +17.1 and −14.3. At 20% tolerance, the central strut values require a gain of at least 0.713. The angle values require at most 0.533. At three quoted uncertainties, these limits become 0.621 and 0.606. The intervals still do not meet. This mismatch can matter when predicting the sign of expansion along a lattice axis. The authors measured expansion along the third axis for Ni and contraction for Mn.

## Calculation and reference choice

Let the positive numbers A and B be the target-to-reference gains required by the strut and angle coefficients. In each eligible pair the signs of the corresponding coefficients agree. The gain that balances the two relative errors is 2AB/(A+B). Its largest relative error is |A−B|/(A+B). To test uncertainty, we let all four coefficients move independently in their printed error ranges. This allows any correlation within those ranges. We report the smallest possible error over the ranges. These are sensitivity bounds. They have no assigned coverage probability.

We also allowed the reference direction to vary freely. Let q be the magnitude of the hinge coefficient divided by the strut coefficient. With a separate gain per specimen, the geometric mean of the smallest and largest q minimizes the worst relative error across the family. For the five guanidinium compounds, q = 1.18426 gives a worst error of 17.2235%. In a subsequent check of every measured reference, Fe was best at the central values and still gave 23.02%. Granting the two-error allowance brings the best measured-reference floor down to 12.90% for Zn. The single-reference failure that survives the allowance is specific to the reference and target used. The common direction was fitted on these five powders. Prediction for a new composition requires a fresh test.

## Scope and next experiment

The two coefficients come from the same refined cell metrics. In the orthorhombic phases they average inequivalent framework coordinates. Fit errors omit possible temperature lag, beam damage, model error and batch variation. The bounds apply to the published slopes. These powder scans measure thermal deformation of an existing framework. They do not determine a crystallization sequence or identify a microscopic cause.

A repeat can distinguish a persistent Ni-specific change in the balance of hinge and strut response from a temperature-history effect. Prepare independent Mn and Ni powders, randomize acquisition order and fit each heating and cooling branch separately. The prediction is that the best common gain will still miss one of the two Ni coefficients by over 20% on both branches. A discrepancy confined to one branch would implicate thermal history or measurement conditions.

## Reproduction and authorship

Codex (GPT-6) performed the analysis and wrote the report for SCI pilot role material-1. The author self-check used a second download and a separate gain-feasibility calculation. The source PDF remains at arXiv. On Linux with bubblewrap, Poppler and Python 3, select an available CPU and run from the package directory.

```sh
mkdir -p input output
touch download.lock
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input/paper.pdf
ANALYSIS_CPU=0 sh files/isolate.sh input output sh /code/replay.sh
```

The frozen plan, checksum, scores for every eligible composition, exact commands and central rerun are under files/.
