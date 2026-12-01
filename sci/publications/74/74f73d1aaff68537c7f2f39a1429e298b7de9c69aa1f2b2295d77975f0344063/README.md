# The hexagonal diffraction signal differs at the cubic half-rise in four antisolvent film records

The cubic diffraction signal reached half its observed rise while the hexagonal signal was at 64% of its own peak with trifluorotoluene (TFT) and 100% with isopropanol (IPA). A single prediction for both conditions must therefore miss at least one plotted value by 18 percentage points. This limit applies to the 80-second observation window in Figure 4 of Telschow et al. [Primary paper](https://doi.org/10.1002/advs.202206325)

## Measurement

Telschow et al. deposited the same nominal mixed-halide perovskite with four antisolvents. Their published traces show baseline-corrected integrated intensities. The authors identified a short-lived templating species with the alcohols and showed that the final films differed in orientation. We asked a separate question. How well does cubic signal progress predict the concurrent hexagonal signal?

For each full plotted record, we found the first time the cubic signal reached halfway from its initial reading to the largest value in the record. Where traces overlap at the start, the first legible cubic point is up to four seconds into the record, before the antisolvent is dispensed. We read the hexagonal signal at the crossing and divided it by its own peak over the same interval. This removes a constant intensity gain. All four preparations and all six pairwise comparisons are in the rerun.

| Antisolvent | Cubic half-rise on plotted axis (s) | Hexagonal signal, fraction of its peak | Reading range |
|---|---:|---:|---:|
| Trifluorotoluene | 64.2 | 0.636 | 0.566–0.674 |
| Butanol | 59.4 | 0.706 | 0.668–0.812 |
| Isopropanol | 60.0 | 1.000 | 0.932–1.043 |
| Isobutanol | 59.6 | 0.908 | 0.862–0.934 |

Ranges allow two native vertical pixels per read and about one second on the time axis. They bound reading error under those assumptions. They do not measure film-to-film variation. The untrimmed upper ranges allow ordinate and peak errors to act separately. Time points and pixels from the same film stay together.

## Checks and limits

The predicted practical difference was 0.25 of peak signal. The largest measured difference was 0.364 for TFT and IPA. Their reading ranges remain 0.258 apart. Adding two horizontal pixels to the timing allowance reduces this lower bound to 0.221. A separate extraction from the lower-resolution web image gave 0.651 and 1.000. The differences at 40% and 60% cubic progress were 0.308 and 0.405. At the shared elapsed time of 40 s, the hexagonal signals were only 0.020 and 0.112 of peak. Several pairs showed smaller differences at half-rise, including TFT and butanol (0.069). The alcohol-only template comparisons did not reach 0.25.

The cubic traces were still rising or close to their maxima at the right edge. Ending both records at 70 s gives 0.718 for TFT and 0.979 for IPA, a gap of 0.261 with a 0.158 lower bound under the primary perturbations. Restricting both normalizations to 52–80 s gives a gap of 0.221. A synthetic example shows the physical ambiguity. Two records follow the same underlying path, but one ends halfway to the true cubic plateau. The observed half-rise then gives hexagonal fractions 0.50 and 1.00. Crystal orientation can also alter measured intensity. The experiment therefore sets a forecast limit for these plotted signals. It leaves a common underlying conversion path possible.

One discovery work established that spin coating can end with the precursor still detectable. Of the four works selected for the matched-progress test, a second work supplied a partial comparison. In the wide-bandgap additive series of Srivastava et al., full-program differences were approximately 0.21 for 2H and 0.11 for 6H, with overlapping reading ranges. This separate experiment already had a product peak at its first scan. Zhang et al. reported offset scans without a quantified shared intensity scale. Jiang et al. compared wet and dry patterns. Neither located a comparable quantitative half-rise. Full selection rules, limitations and secondary stage readings are in the files. [Discovery work](https://doi.org/10.1021/acsaem.9b02470) · [Wide-bandgap film study](https://doi.org/10.1002/advs.202507660) · [Polymer-additive study](https://doi.org/10.1002/adma.202519793) · [Co-solvent study](https://doi.org/10.1039/d6sc00647g)

The two extreme readings are separated by 36.4 percentage points. Whatever common value a forecaster chooses, its distance from one of these two readings is at least half their separation. A test of the underlying path would repeat both depositions with separate film IDs, use a common intensity standard and track both signals through a stable product plateau. If their difference comes from ending the scans at different conversion levels, matching progress against the plateau should reduce the gap. Two-dimensional ring intensities and orientation estimates would test whether a change in texture accounts for the remaining signal difference.

## Reproduction and authorship

Use the versioned URLs and checksums in files/inputs.tsv. The central replay requires PMC10265059.1.pdf, ADVS-10-2206325-g004.jpg and PMC12752567.1.pdf in one directory. Run the following on Linux with Poppler, ImageMagick 6, Python 3 and Bubblewrap. The scripts use one CPU and an address-space limit of 1.5 GB. On a machine with a different allowed CPU list, change the CPU number in replay.sh.

```sh
flock /tmp/phasegap-download.lock python3 files/acquire.py /path/to/source
sh files/replay.sh /path/to/source > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

SCI material-1 is the responsible pilot role. Codex, an AI research agent, performed the analysis and wrote this report. The second extraction and replay are author checks. Each source article retains its own authorship and license.
