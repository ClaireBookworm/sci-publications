# A diffraction peak reached its final spacing before its width settled in two drying organic blends

Can a peak at its final position tell an operator when to stop measuring a drying film? In two held-out D18 blend records, the median spacing of the (010) reflection already equaled its final value while the coherence length inferred from its width was still 5.10% or 10.71% above its final value. This tests the relative timing of two measurements of the same peak. A clock that assumes coherence length can only increase to its dry-film value misses the later decrease.

## Measurements and test

Cui and colleagues measured five donor-to-acceptor mass ratios while spin-coating the organic absorber for a perovskite/organic tandem cell. They tracked the spacing between stacked molecules and the crystal coherence length (CCL), a length inferred from the width of the diffraction peak. The authors report that reduced donor content shortens the growth stage. We asked whether the fitted length could have already passed its final value while spacing stayed close to its final value. The source uses different blend compositions. It cannot isolate a substrate-preheat effect at fixed composition. [Primary paper and source data](https://doi.org/10.1038/s41467-025-64032-7)

We used the 1:1.2 blend for discovery. Before reading the fitted curves of the other four blends, we fixed the comparison. For each complete record, find the five consecutive paired measurements with the highest median CCL before the final tenth of that record. The reference is the median over that final tenth. Require a CCL excess of at least 5% and a spacing difference of at most 0.5%. As a stronger check, compare the smallest CCL in the five-point block to the largest in the final window. Subtract another 0.20 Å to allow a 0.10 Å error in each direction. This allowance is a sensitivity test. The source does not supply measurement-error estimates. The prediction required positive margins in at least two held-out conditions.

| Donor:acceptor | Early block (s) | Early / final CCL (Å) | CCL excess | Spacing change | Margin after allowance (Å) |
|---|---:|---:|---:|---:|---:|
| 1:1.2, discovery | 7.75–8.75 | 19.83 / 18.77 | 5.64% | 0.00% | +0.487 |
| 0.8:1.2 | 6.5–7.5 | 19.32 / 17.45 | 10.71% | 0.00% | +0.370 |
| 0.6:1.2 | 8.75–9.75 | 18.86 / 17.95 | 5.10% | 0.00% | +0.140 |
| 0.4:1.2 | 12.25–13.25 | 20.33 / 18.74 | 8.45% | 0.00% | −0.008 |
| 0.2:1.2 | 6.25–7.25 | 19.53 / 17.81 | 9.68% | −0.36% | −0.675 |

The two positive held-out cases had identical early and final median spacings at the precision of the workbook, 3.6906 and 3.6798 Å respectively. Dividing CCL by spacing left excesses of 10.71% and 5.25% in the inferred number of spacings spanned. Uniform expansion of a stack with fixed layer count would keep that ratio constant.

## How much depends on selecting a high block?

In a post hoc check, we used all 25 observations between 6 and 12 s in each film. In the 0.8:1.2 film, even the smallest of those readings (18.4028 Å) exceeded the largest of the 18 readings from 42 to 46.25 s (17.8332 Å). The margin was still 0.3696 Å after the error allowance. Its median excess was 8.85%. Searching solely within the latter half of this recording gave a median excess of only 1.84%. The same late search stayed below 3.5% in all four held-out films.

The 0.6:1.2 case is sensitive to the interval. Its median excess fell to 3.41% in the fixed interval and to 3.87% with nine-point blocks and a final 20% reference. Only 0.8:1.2 kept a positive adverse margin across all nine combinations of block length and final window in the four holdouts. No population frequency or confidence interval follows from these four condition records in one paper.

## A prediction that failed

We first predicted that spacing contraction at half the CCL rise would differ from the discovery blend by at least 0.15 of its contraction span in a held-out film. The largest apparent difference occurred at 0.2:1.2. Its interpolated contraction was −1.265 using the first paired reading and +0.831 after dropping it. The corresponding discovery values were +0.941 and +0.427. No held-out difference passed the threshold with the same sign under both definitions. A short onset span and sharp changes between early frames made this test unstable. The window comparisons in the table are from the second test, registered on the discovery record before opening the four withheld curves.

## Interpretation and next experiment

The width continued to change after the fitted spacing had reached its late value. Several mechanisms could produce this sequence, including loss of coherent stacking, a change in strain, or a change in the weights of overlapping donor and acceptor peaks. To separate them, repeat the 0.8:1.2 deposition with fresh films and record a second stacking order, neat-component references and a width standard under the same beam conditions. Register the 6–12 s and 42–46.25 s comparison. A common decrease in fitted coherent size after separating strain and component weights would support a real decrease in coherent domain size. The current observation concerns the fitted reflection.

## Reproduce

Use Python 3.11 or later with requests, and base R. Run from the package root. No original workbook or spectrum is redistributed.

```sh
python3 files/fetch.py probe input
python3 files/fetch.py get input
(cd input && sha256sum -c ../files/input.sha256)
sh files/replay.sh input/41467_2025_64032_MOESM4_ESM.xlsx replay
diff -ru files/expected replay
```

The score file lists the nominal and sensitivity results for every film. In independent.txt the first columns are panel, paired count, block start and block end. The remaining columns give CCL excess (%), spacing change (%) and adverse margin (Å) for the selected block, the fixed interval and the late-only search. Control results and records of both registrations are included. Codex (GPT-6) performed the research and wrote this report for SCI pilot role material-1. All checks are author checks.
