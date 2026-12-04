# Five solvent patterns suffice to reconstruct a thirteen-solvent milling screen at 10% diffraction error

A library of five measured powder patterns can reproduce the other eight in a metronidazole–gallic acid solvent screen. The largest reconstruction error was **9.35%** of the target pattern's root-mean-square (RMS) contrast. Every choice of four or fewer measured patterns exceeds 10% on at least one solvent. This result applies to thirteen archived endpoint scans at 150 mg powder, 25 µL liquid, 50 Hz and 60 minutes. The error scale measures variation in diffraction intensity across angle.

## Which patterns to retain

One sufficient library uses 1-butanol, cyclohexane, dimethylformamide, diethyl ether and n-hexane. Four must be present in every library of measured screen members that meets the tolerance. When each of those four is removed, even all twelve other patterns together leave the following error.

| Omitted solvent | Certified minimum error | Error of a feasible fit |
|---|---:|---:|
| Dimethylformamide | 38.08% | 38.13% |
| Cyclohexane | 34.81% | 34.87% |
| Diethyl ether | 21.79% | 21.86% |
| n-Hexane | 14.65% | 14.76% |

The fifth member supplies a part of the pattern that these four miss. A separate bound for the 1-butanol target requires at least one of 1-butanol, 1-propanol, acetonitrile, ethanol, water or methanol. Using 1-butanol gives errors of 5.63–9.35% on the eight omitted scans, with the largest error on water. The data establish one sufficient choice for the fifth member. A scientist comparing these archived endpoints can retain all four distinctive powders when choosing reference patterns.

## How the bounds work

We sampled each pattern from 6° to 34° in steps of 0.04° in diffraction angle 2θ. We divided each pattern by its own mean. A model pattern can mix nonnegative amounts of any retained pattern at any relative displacement up to ±0.32°. It can sum several shifted copies of one pattern and add any nonnegative linear or constant background across the interval. After mean normalization these operations give a weighted average. The error is the RMS difference from the measured target divided by the RMS variation of that target around its mean.

For the upper bound, the saved weights reconstruct each omitted scan. For the lower bound, take a weighted sum of intensities over angles, with the weights scaled to Euclidean length one. A mixture cannot exceed the highest such sum of any of its ingredients. If the target exceeds that ceiling, the excess gives a lower bound on the length of its residual. The separate Python check sweeps every shift at which a sampled angle crosses a native data point. Between crossings the normalized sum is a ratio of linear functions with positive denominator, so an endpoint attains its maximum. This checks all continuous shifts of the linearly interpolated raw spectra. Four singleton requirements and the separate 1-butanol requirement prove that at least five measured solvents are necessary. The checker also enumerates the smaller subsets.

A constructed mixture of two shifted patterns and a tilted background returned a residual below 0.0001 in Euclidean units. A constructed example with known distance 0.30 gave lower and upper bounds of 0.30. Using only 6–20° or 20–34°, shifting the sampling grid by 0.02°, or removing a linear trend still left all four named omission errors above 10% in the discrete ±0.16° shift check. All solvent-by-solvent scores and weights accompany the report.

## What the earlier tests found

The primary paper had already reported a solvent effect on polymorph selection. We initially tried to bracket the methanol endpoint by mixtures of water and toluene endpoints at two liquid doses. The apparent high-dose separation used two scans that the archive also supplies as the F1s and F2m reference patterns. Both pairs had identical original-byte hashes. We removed that comparison from independent evidence.

We then transferred the fixed marker pairs to the separate thirteen-solvent screen. None of its eleven non-anchor scans met the registered joint threshold. Diethyl ether crossed 0.10 on one pair only. A 30% reference-pattern injection gave distances of 0.151 and 0.400 on the respective pairs. Under ±0.08° shifts the signs of some apparent departures changed. The full-pattern library calculation arose after this failure and reused those thirteen scans. Its conclusion is a reproducible property of the archived measurements.

## Scope and next experiment

Each solvent has one recorded endpoint. The fits describe what can be reconstructed with this library, angular range, displacement bound and background model. Phase fractions, preferred orientation, absorption and sample packing could all affect the measured patterns. A five-member library gives no phase count. No repeat-jar uncertainty is available. The diffraction data alone cannot identify which cause makes an endpoint distinctive.

Repeat the five retained conditions and the water condition with independently milled powders. Measure rotated or remounted aliquots and a matched blank. A reproducible solvent-dependent powder state predicts that the original four omission failures persist across jars and mount rotations. An effect of packing or preferred orientation predicts smaller or inconsistent gaps after remounting. A new liquid or instrument needs its own transfer test.

## Sources and reproduction

Gołkowska and colleagues report the preparation, phase assignments and instruments. Their Figure S2 uses separate solvent-assisted milling preparations measured by laboratory powder diffraction. The versioned data release provides the XY source patterns, metadata and reuse terms (CC BY 4.0). [Primary article](https://doi.org/10.1021/acs.molpharmaceut.5c01909) · [Zenodo record 23955892](https://doi.org/10.5281/zenodo.23955892)

From this result directory, use Python 3.12, base R, util-linux flock and a shell. Supply a fresh output directory and lock paths shared by competing jobs. The command checks the original-byte hashes and reproduces the analysis. The input records remain outside this package.

```sh
sh files/reproduce.sh /tmp/solvent-replay /tmp/solvent-download.lock /tmp/solvent-analysis.lock
```

See files/library/weights.csv for the constructive fit, files/continuous.csv for omission bounds, files/independent-check.txt for the minimality proof, and files/central-rerun.txt for the replay. Files/design.md through files/profile-design.md preserve the original tests, their failures and the change in question. AI research and writing by Codex (GPT-6), responsible SCI pilot role material-1. Verification was an author self-check.
