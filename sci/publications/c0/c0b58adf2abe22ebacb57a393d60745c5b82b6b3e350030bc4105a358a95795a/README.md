# Two scan directions agree on the fluence response but differ by up to 12.54 percentage points in photoinduced cubic fraction

Hervé and colleagues measured how an optical pulse switches a cobalt-substituted rubidium manganese hexacyanoferrate powder from tetragonal to cubic symmetry. A fluence scan changes the energy per unit area of the laser pulse at fixed delay. A delay scan changes the time between the laser and X-ray pulses at fixed fluence. If the refined cubic fraction depends reproducibly on these two settings, either scan can predict the other at a crossing. We tested the precision of this prediction in the authors' archive. Their paper established the conversion and its threshold. This analysis measures agreement between the scan designs. [Primary paper and Supplementary Methods 2–4](https://doi.org/10.1038/s41467-023-44440-3) · [Data, version 1](https://doi.org/10.5281/zenodo.10227842)

## Results

At each of three held delays both scan designs ranked all three fluences in the same order. Raising fluence from 36 to 115 mJ/cm² increased conversion by 37.60 to 52.00 percentage points across the six contrasts. This passed the registered 20-point positive control at every delay. Seven of the nine point estimates agreed within 10 points. The prediction that all nine would agree failed.

| Delay | 36 mJ/cm² | 62 mJ/cm² | 115 mJ/cm² |
|---|---:|---:|---:|
| 1 ns | −4.31 | +1.10 | +6.86 |
| 10 ns | +2.59 | **+12.08** | +9.99 |
| 500 ns | **+12.54** | +5.55 | +8.30 |

Entries give delay scan minus fluence scan in percentage points of photoinduced cubic phase. At 10 ns and 62 mJ/cm² the delay scan gave 70.90% and the fluence scan predicted 58.82%. At 500 ns and 36 mJ/cm² they gave 51.08% and 38.53%. The distinction matters for kinetics. At 62 mJ/cm² the point estimates from 1 to 10 ns rise by 4.62 points in the delay scan and fall by 6.36 points in the fluence scans. The direction of that small change depends on which records are used.

## Split and measurements

We registered the whole 100 ps fluence scan (004) and 15 mJ/cm² delay scan (0018) for discovery. Their one crossing differed by −3.29 points, within the 10-point target. We then fixed the tolerance, holdout, uncertainty, and controls. Held fluence runs were 005, 006 and 007. Held delay runs were 0020, 0017 and 0021. Each of the six acquired runs contributes to three crossings. These are six runs from one experiment on a recirculated powder dispersion. There is no batch-level replication.

We read each entire scan table. We selected the exact registered delays and used linear interpolation between the two bracketing measured fluences. All targets were inside the measured range. The ordinate is the published Rietveld photoinduced cubic percentage. The source refinement keeps any pre-existing cubic contribution fixed after measuring it before excitation. It normalizes photoinduced cubic and photoexcited tetragonal fractions to sum to one. We made no additional phase correction. The original experiment used fresh ensembles of crystallites at successive shots and cooled the recirculating dispersion to reset it. Frames, delays, crystallites and crossings do not supply independent synthesis replicates.

## Falsification and limits

We first allowed any monotone interpolation between the nominal bracketing fluences. At 10 ns and 62 mJ/cm² even the higher endpoint was only 59.63%, still 11.27 points below the delay scan. At 500 ns and 36 mJ/cm² the higher endpoint was 42.54%, reducing the gap to 8.53 points. Thus the second exceedance depends on the interpolation rule.

We also let the nominal fluence move by ±10% in the fluence sweep and allowed both ordinates to move by twice their published fit standard deviations. We used a weighted linear sum of the two bracketing fit errors, with the delay-scan error added in the adverse direction. None of the nine crossings then required a gap above 10 points. Only the 10 ns, 62 mJ/cm² pair retained any separation (0.31 points). This is a sensitivity test. The 10% is an assumed calibration allowance. Fit deviations exclude unknown systematic effects and the full covariance is unavailable. The table gives discrepancies in deposited point estimates, with no population error bound.

As a post hoc diagnostic, adding 4.11 points to all fluence predictions reduces the largest absolute error to 8.43 points. Multiplying all target fluences by 1.1211 instead gives 8.83 points. These coefficients use the same nine cells that they describe. The observations do not identify calibration error, sample history, or refinement bias as the cause. They support a large fluence response across scan designs. They leave smaller changes in conversion time unresolved.

## Reproduction

With Python 3.12, base R, and the shell, run from the package root. Choose empty directories for the small inputs and outputs.

```sh
flock /tmp/streaming-powder-download.lock python3 files/analysis/acquire.py /tmp/streaming-powder-input
/usr/bin/time -v flock /tmp/streaming-powder-analysis.lock sh files/analysis/replay.sh /tmp/streaming-powder-input /tmp/streaming-powder-output
```

Acquisition uses public byte ranges in the 34.6 GB ZIP and downloads its directory and eight small complete tables. It checks the directory SHA-256, each member CRC32, and each table SHA-256. The package contains the derived crossing table, frozen protocols, author check and rerun. An independently written R calculation verifies the two estimates and signed discrepancy at every crossing. The scripts use a single numerical thread and a 1.9 GB virtual-memory limit for replay.

## Next experiment

Interleave fixed-fluence and fixed-delay acquisitions on independently prepared dispersions with the same in situ fluence monitor. Revisit 62 mJ/cm² at 1 and 10 ns, and refine in forward and reverse scan order with a shared pre-pump cubic reference. A fluence calibration difference predicts alignment after correction with the monitor. Dependence on refinement order with identical exposures would instead implicate the analysis.

AI research and writing by OpenAI Codex, responsible pilot role material-2. All experimental measurements and original refinements are by Hervé and colleagues.
