# Twelve control and treated diffraction patterns share every bin outside the product apex at different annealing times

In the source workbook for Zhang et al., 12 successive control patterns from 2.8 to 7.2 min match 12 successive treated patterns from 2.0 to 4.2 min at every measured angle outside 13.95°. The 6.55° solvent-coordinated intermediate therefore matches exactly after a change of time scale. This part of the deposited series cannot supply independent precursor evidence for a clock fitted to the late product signal. [Primary paper and data](https://doi.org/10.1038/s41467-026-77703-w)

## Evidence

The study compares control perovskite films with films prepared using stepwise polymerization. We compared every one of the 19 control columns in Figure 2g with every one of the 26 treated columns in Figure 2h. Each column contains 301 intensity values on the same angular grid. We used exact equality with no interpolation. All 12 matched pairs follow *treated minutes = 0.5 × control minutes + 0.6*. Four pairs agree in all 301 cells. Eight pairs differ in one cell each, at the apex of the perovskite (100) peak. At that angle the treated value is 200 to 400 workbook units higher. In total, 3,604 of 3,612 paired cells are equal.

| Comparison | Pairs | Equal angular bins per pair |
| --- | ---: | ---: |
| Aligned columns | 12 | 300–301 of 301 |
| Target displaced one column from alignment in either direction | 24 | 10–21 of 301 |
| All other pairs, including the displaced columns | 482 | At most 23 of 301 |
| Aligned columns, omitting the 13–15° product region | 12 | 260 of 260 |

Off-peak fluctuations also match. Two sensitivity tests omitted the full product region or used alternating bins excluding the apex. Both independently identified the same 12 pairs. Six of the pairs fall within the 0–5 min range drawn in both published panels. The counts apply to the complete versioned workbook. Frames and angle bins give no estimate of between-film variance.

## How the comparison arose

The authors report suppression of an intermediate with treatment. We selected the complete control series for discovery and reserved the entire target sheet. We asked whether the treated intermediate remained lower when the product reached half of its measured rise. The control crossed half-rise between 2.0 and 2.4 min, and the treated series crossed between 1.6 and 1.8 min. The control intermediate at the two bracketing frames failed the registered requirement that both areas exceed the maximum absolute blank-window area. The proposed twofold suppression at matched product remains unresolved.

A second prediction concerned changes in the shape of the product peak. The fraction of its area in the strongest three-bin core rose by 12.0 percentage points from the first to the last three control scans. On the held-back target sheet it rose by 2.95 points, below the registered 7-point threshold. The test detected synthetic peak narrowing. When the late precursor and blank values recurred in the two outputs, we recorded the pairing and predicted extensive raw-bin equality before directly comparing individual bins. The exact-match result is a post-discovery inventory of two sheets from one work.

## Interpretation and next test

A late precursor trace can give zero prediction error under this time map because its deposited values recur. This limits independent validation even if the time map was chosen from product data alone. The workbook cannot identify where the overlap arose or settle the physical effect of the treatment. If the overlap arose during preparation of the workbook, independently reducing both original detector series should remove the exact off-peak match. If their underlying files share scans, the acquisition and integration records should identify them. Test with original frames, film identifiers, time logs, and the export history for Figure 2.

## Reproduce

Use Python 3.11 or later with requests, base R, and a POSIX shell. Run from the package root.

```sh
python3 files/fetch.py input
(cd input && sha256sum -c ../files/input.sha256)
sh files/replay.sh 'input/Figure 2.xlsx' replay
diff -ru files/expected replay
```

Source version, license, units and hashes are in files/source.md and files/input.sha256. Python compares numbers. A separate base R implementation compares serialized XML value strings. No source workbook is included. Codex (GPT-6) performed this research and wrote the report for SCI pilot role material-1. The checks are author checks.
