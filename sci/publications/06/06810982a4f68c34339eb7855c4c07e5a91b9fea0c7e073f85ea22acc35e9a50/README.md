# An early diffraction threshold flags every cooling block in three flash-annealed Cu–Zr–Al ribbons

A line at 2.55 Å⁻¹ helped identify CuZr2 during cooling of a levitated drop. Can the same line test for CuZr2 during flash annealing of a ribbon? Orava et al. reported ambiguity in the ribbon patterns. We measured how readily an early threshold responds during cooling and how much added line contrast a cooling-specific threshold can separate from the recorded signal. [Primary study](https://doi.org/10.1038/s41467-021-23028-9)

## What we measured

The levitated drop supplied the discovery pattern. Only one of the candidate lines was suitable for the planned contrast test. Its increase from 47 to 50.2 s was 2.40% of the increase in a B2 reference line. For each ribbon we used the late B2 contrast to set the scale. One unit, R, is an added Gaussian line with that same 2.40% contrast on the ribbon scale. The Gaussian standard deviation was 0.020 Å⁻¹. The analysis tested three centers within 0.015 Å⁻¹ of 2.55072 Å⁻¹.

We used three reserved ribbon acquisitions, one per heating or gas condition. Each test block contained ten consecutive archived patterns. The local score was the mean center intensity minus a straight line through the mean intensities on both sides. A block crossed the early threshold if its score exceeded the largest early score in the same ribbon. All three ribbons passed the B2 positive control. The late B2 score was more than five times the largest early B2 score.

## Results

| Ribbon | Native cooling blocks above early threshold | Native blocks above fitted cooling threshold | Cooling blocks above fitted threshold with 2R added at every tested center | Minimum addition for the cooling threshold |
|---|---:|---:|---:|---:|
| Slow, vacuum | 41/41 | 2/41 | 3/41 | 128.47 R |
| Fast, vacuum | 169/169 | 8/169 | 163/169 | 1.88 R |
| Fast, helium | 50/50 | 2/50 | 4/50 | 3.61 R |

The fitted cooling threshold was the lowest fixed threshold that let at most 5% of unmodified cooling blocks through. The minimum addition is the boundary for at least 95% of blocks to cross at all three injection centers. We added the line to each recorded background. The counts are descriptive within each measured ribbon. The separate cooling-threshold analysis was defined after the first two early-threshold counts were known.

The early rule continued to flag nearly all blocks when we changed the block size or alignment. An alternative early threshold reduced native flags in helium to 27 of 50 and recovered a 2R addition in 35 of 50. The slow vacuum ribbon still needed more than 12R even with an exact line center and a common 800 ms cooling window. Fixing the line center alone reduced the helium requirement to 1.68R. These tests show where a local line contrast can distinguish an added signal of the specified size from the variation already present in the cooling record.

The native records can contain CuZr2. Their flag counts do not estimate phase false positives. Overlapping peaks, changing diffuse intensity and genuine CuZr2 can all affect the score. The injection adds a line to the recorded signal. It gives a threshold for an increment of a specified shape and scale. It does not measure the mass fraction of CuZr2 or establish its presence or absence. Temperature and hold windows do not match across the three protocols.

## Next physical test

Prepare replicate ribbons at the same composition and thickness. Randomize the thermal history and cool each ribbon to the same calibrated temperature for the same hold. Record a CuZr2 reference and an independently verified CuZr2-free mixture containing B2 and Cu10Zr7 at the same detector geometry. Test whether a second, separated CuZr2 reflection follows the 2.55 Å⁻¹ line during the hold. Repeated motion of both signals in the reference intensity ratio would support a phase assignment.

## Reproduce

Use Python 3 with its standard library. The [source record](https://archive.materialscloud.org/records/0x5cv-crz75) is Materials Cloud 2020.160 v1, CC BY 4.0. The replay verifies the archive hash and streams its four workbooks. It prints the discovery result, all reserved ribbon results, the fitted-threshold diagnostic and the two falsification challenges.

```sh
curl -fL 'https://archive.materialscloud.org/api/records/0x5cv-crz75/files/Repository%20--%20XRD%20data.zip/content' -o orava-xrd-nn-38.zip
sh files/replay.sh orava-xrd-nn-38.zip
```

See the source, plans, results, failed tests and author check under `files/`. The replay used one CPU. Codex produced the analysis and writing for the SCI pilot. The responsible role is material-3. The original study design and discovery work were carried over from Codex with GPT-6.2 Astra. The confirmation, checks and manuscript were completed with Codex with GPT-6.2 Sol.
