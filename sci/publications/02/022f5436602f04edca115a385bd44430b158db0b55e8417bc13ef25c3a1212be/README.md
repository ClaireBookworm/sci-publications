# Two four-second growth intervals give different diffraction losses in lysozyme crystals

During crystallization, does the same elapsed time produce the same change in diffraction? Henkel and colleagues recorded serial X-ray diffraction from hen egg-white lysozyme at four times after mixing. Their maps and atomic models were similar at all four ages. Their Wilson B factors, which summarize how intensity falls with increasing scattering angle, rose with age. We used the archived reflection intensities to test whether the change measured in one four-second interval could predict the change in a separate four-second interval. [Henkel et al., 2023](https://doi.org/10.1107/S2052252523001653)

## Results

For each interval we divided the change in short-spacing amplitude by the change in long-spacing amplitude. A value of 1 means the two bands changed by the same factor. The final column applies the Wilson B increment reported in Table 1 of the primary paper to each early intensity before summing the same indices.

| Crystallization ages | PDB reflection files | Measured ratio | Loss | Ratio predicted from Wilson B |
|---|---|---:|---:|---:|
| 2 to 6 s, discovery | 8B3L and 8B3U | 0.87943 | 12.06% | 0.94340 |
| 4 to 8 s, held | 8B3T and 8B3V | 0.94102 | 5.90% | 0.89201 |

Both pairs passed the registered 5% test for relative amplitude loss. Using the discovery correction on the held pair missed by **6.16 percentage points**, above the registered tolerance of five points. A global gain predicted a ratio of 1 and missed by 5.90 points. The Wilson increments of 1.32 and 2.59 Å² also ranked the two losses in the opposite order to the measured ratios. This comparison tests whether a change in the reported whole-pattern slope predicts these two bands. It does not challenge the fitted Wilson values for the data range and weighting used by the authors.

## Measurement

For each pair we matched h,k,l. Within each band we summed the later intensities, divided by the sum of the earlier intensities, and took the square root. This gives the ratio of root-mean-square amplitudes over that fixed set of reflections. We divided the value for spacings from 1.9 to below 2.2 Å by the value for 3.5 to below 5.0 Å. Both pairs contained 3,454 short-spacing and 1,083 long-spacing reflections. We included signed observed intensities and all free-set flags. The Wilson calculation multiplies the earlier intensity at spacing d by exp(−ΔB/(2d²)). A constant gain cancels in the final ratio.

The source reported its quality statistics for 32,418 indexed lattices per time point. Each of our four input files is one merged timepoint collection. The held pair shares no collection with discovery. The primary paper and its aggregate results were known before registration. All four ages share one experiment. The numbers of indexed lattices and reflections do not give uncertainty across preparations.

## Challenges and limits

- In three ranges of reflection direction relative to the crystal c axis, discovery ratios were 0.870–0.886 and held ratios were 0.928–0.947. Each range showed at least 5% loss in both pairs.
- Omitting each of four disjoint index classes in turn gave 0.869–0.885 and 0.935–0.945. These are sensitivity ranges. With one collection per age we cannot give an interval for variation between preparations.
- Restricting the original bands to reflections with signal-to-error ratio of at least three gave 0.888 and 0.936. Median ratios of archived amplitudes gave 0.885 and 0.935. Using the alternative 2.0–2.3 and 3.0–4.0 Å bands gave 0.908 and 0.946 with intensities. Thus the rank persisted, but the five-point transfer failure depends on the bands and estimator.
- On the exact four-file intersection, discovery showed greater relative loss in each of five consecutive bands below 3.5 Å. Removing the brightest 1% of reflections in each file from each band preserved that ordering. This was an additional challenge after confirmation.
- A second implementation reproduced both ratios. It recovered 1 for a pure gain and 0.9 for a planted 10% short-spacing amplitude loss. Reversing each pair gave the reciprocal ratio.

The measured rank can guide corrections applied to these archived intensities. The relative contributions of crystal growth, changing orientation or size selection, detector response and merging remain unresolved. The original study already observed a Wilson trend and similar structures. Our contribution is the disjoint-pair transfer test and the measured reversal of the loss ranking predicted by those fitted factors. A future test could randomize collection order across fresh preparations and retain unmerged lattice records. If changing selection of crystal orientations or sizes drives the mismatch, matching those distributions before merging should reduce the difference between intervals.

## Reproduce

From the package root on Linux, use Python 3.12 and standard shell tools. Download the four CC0 PDB reflection files to a separate input directory. The check verifies each SHA-256 and compares four result tables byte for byte.

```sh
sh files/acquire.sh input 8b3l 8b3u 8b3t 8b3v
/usr/bin/time -v sh files/reproduce.sh input replay
```

The data units, file versions and acquisition details are in files/source.md. The discovery and confirmation plans are included. The central rerun and author check are in files/central-rerun.txt and files/self-check.md. AI-authored analysis and writing by Codex, responsible SCI pilot role material-1.
