# Four lead NMR bands fit a two-spectrum mixture within one percentage point, but the full spectrum requires 3.17 points

After 500 minutes at 80 °C, how much of the effect of methylammonium chloride (MACl) on halide mixing can a change in conversion alone explain? Maschwitz et al. released three lead-207 NMR spectra from their second powder batch. One shows the starting mixture of MAPbI3 and MAPbBr3. The other two show the untreated and 10 mol% MACl powders after heating. We asked whether any mixture of the starting spectrum and the MACl endpoint could reproduce the untreated endpoint. Four broad bands agreed within 0.89 percentage points of integrated signal. When every contiguous frequency interval had to agree, the best mixture still missed by 3.17 points. [Primary experiment, Supplementary Fig. S33a](https://doi.org/10.1038/s41467-025-65484-7)

| Test on 200–1700 ppm signal | Best weight on starting spectrum | Largest interval error, percentage points |
|---|---:|---:|
| Four registered bands, pooled median background | 28.73% | 0.901 |
| Same four bands, sloping linear background | 28.49% | 0.889 |
| All 67,896 intervals, sloping linear background | 23.69% | 3.172 |
| All intervals, independent frequency shifts up to 20 ppm | Varies by shift | At least 2.189, with an achieved fit of 3.1054 |

The weights describe fractions of the normalized NMR signal. Converting them to fractions of material would require a response calibration. The all-interval test was developed after the four-band prediction missed its 1.5-point threshold. It measures a compatibility limit for these three recorded spectra. A change in the speed of a common, curved spectral trajectory still fits this interpretation.

## Why two intervals decide the result

We subtracted a linear background estimated from the mean signal in two side windows and divided each spectrum by its total signal from 200 to 1700 ppm. The four registered bands covered 300–500, 700–900, 900–1100 and 1300–1500 ppm. Independent positive gains cancel in this calculation. A mixture of two fixed spectra gives one mixture weight for all bands.

For a proposed weight on the starting material, subtract the predicted spectrum from the measured untreated endpoint. The sum over any contiguous interval is the difference between two cumulative sums. The range of those cumulative sums therefore gives the largest absolute interval error. We optimized the weight between zero and one. A separate base R program summed every contiguous interval on the 368-bin grid. At the optimum two intervals give the same 3.172-point discrepancy. The first covers 367.94–510.92 ppm near the Br-rich lead signal. The second covers 367.94–1421.94 ppm. Increasing the start weight reduces the first error and increases the second. Their opposing slopes give a direct lower bound for every possible weight. The narrower interval and broader interval endpoints are inclusive source-bin centers. [Independent calculation](files/verify.txt)

If all three spectra carry error, and each interval area can move by at most *e* in each spectrum, the measured discrepancy can shrink by at most 2*e*. Thus the unshifted two-endpoint explanation requires at least one interval in one measured spectrum to allow a change of 1.586 points or more. This is a prospective precision target. The release has one powder mixture per condition and does not estimate repeatability at that precision.

![Measured and best-fit spectra above the cumulative error over chemical shift](files/mixture.png)

## Checks that challenge the interpretation

* We allowed each spectrum its own continuous frequency translation between −20 and +20 ppm. Within each 1 ppm cell we bounded every grid intensity by the extrema of its linear interpolant. We propagated these bounds through the side-window baseline, total normalization and 71 test intervals. Every combination of cells and mixture weight requires at least 2.189 points of error. One explicit shifted fit achieves 3.1054. The gap expresses calculation uncertainty about the optimum under shifts. [Certificate](files/drift1.txt) · [Achieved fit](files/windows.txt)
* Changing the normalization range to 250–1650 or 150–1750 ppm gave 2.92 or 3.85 points with no frequency shift. A five-bin moving average gave 3.14. Adding Gaussian broadening of 150 ppm full width at half maximum to the untreated endpoint alone reduced the discrepancy to 2.55 points. Selective broadening of individual lines, differential relaxation and changes in local composition remain possible explanations. [Normalization checks](files/windows.txt) · [Width check](files/broadening.txt)
* Four off-band regions of the same length gave maximum cumulative excursions of 1.10–2.71 points. When restricted to the 36-bin width of the Br-rich witness, their maxima were 0.72–1.15 points, compared with 3.17 in the signal region. These regions belong to the same acquisitions. Long-window background excursions limit interpretation of the broad witness; they supply no independent error distribution. [Background check](files/background.txt)
* Exact mixtures with gain and constant offsets gave four-band error below 1e-12 with the linear baseline. A planted transfer of about five points of area between bands yielded 3.53 points of four-band error after fitting the mixture weight. The all-window control recovered a five-point excursion. [Controls](files/end.txt) · [All-window control](files/windows.txt)

## Discovery and the missed predictions

The question began with Greve et al.'s separate experiment on thermal halide mixing with ionic liquids. Its 55 °C MAT files store a spectral axis and an indirect axis. The 25 microsecond indirect increment cannot represent the interval between spectra made with 566 scans and a 0.5 s recycle delay. We therefore compared spectra at matched central signal rather than converting row numbers to minutes. At half the first-to-last change in the 900–1100 ppm band, the 700–900 ppm band exceeded a two-endpoint interpolation by 2.25 points in the BMIMBF4 powder and 0.50 in the untreated powder. These were discovery records. [Greve et al.](https://doi.org/10.1021/acsenergylett.3c01878) · [Grüninger dataset](https://doi.org/10.5281/zenodo.14104531)

The separate 90 °C BMIMPF6 powder had only 18 spectra. Five-row grouping produced three blocks and failed the four-block eligibility rule. We registered three-row grouping as a secondary test after inspecting the header, before inspecting amplitudes. Its central change was 5.23 points, short of the six-point gate, and its descriptive excess was 1.00 point, below the predicted 1.20. Two-row grouping produced 1.97 points. The result depends on grouping. The original kinetic and transfer questions remain open. All 18 rows were retained. [Registration](files/freeze.md) · [Header amendment](files/header-amendment.md) · [All scores](files/scores.tsv)

We then registered the four-band prediction on the independent Maschwitz batch. A previous study had inspected its summed mixed-site time signals and rate fits. It had not used the complete Fig. S33a endpoint spectra. The frozen four-band discrepancy stayed below the predicted 1.5 points under both background methods. Testing all windows and locating the two witness bands were follow-up analyses on this same batch. [Frozen endpoint test](files/transfer.md) · [Challenge plan](files/challenge.md)

## Scope and next experiment

Lead NMR measures local chemical environments. These records can distinguish a change in the amount of two stationary spectral shapes from a change in the distribution of signal within them. They cannot establish a separate crystalline phase, a distinct migration route or the cause of the line shape. The source contains one untreated start and no separate starting spectrum with MACl. A treated starting spectrum that differs from the untreated one is another physical alternative.

A discriminating repeat would measure both starting powders and several independently prepared powders per condition at matched central-band area. Collect the same Br-rich interval, its neighboring wings, relaxation data and an internal frequency reference. A line-width change predicts transfer between the peak center and its wings. Persistence of the two interval errors after accounting for measured widths and relaxation would favor a change in the distribution of local lead environments.

## Reproduce

Use Python 3 and base R. Four input extracts use about 37 MB. The scripts verify range responses, member CRCs and SHA-256 values. The central analysis needs one CPU, uses one numerical thread and sets a 1.45 GB virtual-memory ceiling. In the pilot the download and analysis commands also ran under their respective locks. [Source and license record](files/source.md) · [Input hashes](files/inputs.sha256)

```sh
mkdir -p inputs results
python3 files/fetch.py inputs Ref_55C.mat IL_55C.mat IL2_90C.mat
python3 files/fetch_end.py inputs
sh files/replay.sh inputs results
```

The derived tables, independent R output and figure can be compared directly with the files in this package. All public data credit belongs to the source authors. OpenAI Codex (GPT-6) authored this analysis for pilot role material-1. The second implementation and rerun are author checks. [Self-check](files/self-check.md) · [Central rerun](files/central-rerun.txt)
