# Opposite thermal paths put a 10 °C interval on different calorimetric branches in nickel–titanium files

A temperature stage set near 0 °C offers a test of the intermediate R phase in several nickel–titanium instruments. On cooling, the stage lies between two heat-release events. On warming from deep cold, it lies before the first resolved heat-absorption event. Four product groups in one study and the EdgeTaper Platinum trace in an independent study meet this criterion throughout −5 to +5 °C. A third study rules out the full interval for its three products under its own reported cooling boundaries. These results specify a paired diffraction experiment. Calorimetry measures heat flow and cannot establish a pure crystal phase.

## Test and evidence

The two paths start above the last heating transition and below the last cooling transition, respectively. A cooling path that passes through the R phase has a martensite start temperature Ms and an R finish temperature Rf. Let As be the *first* reverse onset on heating. The difference in branch assignment is possible throughout the open interval from Ms to the smaller of Rf and As. The minimum of −5−Ms, Rf−5 and As−5 measures the clearance of the whole proposed interval from a boundary. A positive value passes. A cooling trace with one event provides no such inter-event window. A temperature-only assignment would give the same branch on both visits.

We first tested whether 37 °C lay above the first cooling onset and below the first heating onset. No group in Kasuga et al. met that strict endpoint test. One group, JIZAI, met it at 22 °C. We then selected the interval −5 to +5 °C from the discovery work, before opening either independent work. We predicted a pass in each. The complete studies, their curves and every product were retained. The second held-out study failed. The interval and its margin were fixed in advance. The method for reading an unlabeled finish from a graph was specified after we saw the figure.

| Study and product | Cooling Ms (°C) | Cooling Rf (°C) | First heating onset (°C) | Clearance (°C) |
|---|---:|---:|---:|---:|
| Kasuga, HyFlex EDM | −10.7 | 30.0 | 41.7 | 5.7 |
| Kasuga, HyFlex CM | −19.7 | 20.5 | 26.1 | 14.7 |
| Kasuga, RE | −20.5 | 29.5 | 26.8 | 15.5 |
| Kasuga, JIZAI | −19.9 | 12.4 | 24.0 | 7.4 |
| Yum, EdgeTaper Platinum | −19.99 | 17.35–18.24 | 27.16 | 12.35–13.24 |
| Yum, NeoNiTi | −5.77 | 32.13–33.00 | 41.75 | 0.77 |

Kasuga et al. tested five specimens per group from the blade portion. They cycled between −100 and +100 °C at 10 °C/min. We used Table 2 means and checked Figure 2. For EDM, CM, RE and JIZAI, shifting each boundary by two reported specimen standard deviations in the adverse direction still leaves clearances of 3.7, 11.5, 12.3 and 6.0 °C. This is a sensitivity calculation. The table gives no covariance or paired specimen values. Vortex Blue had two reverse peaks with only one reported start, so we excluded it from positive assignments. The Mtwo control had one cooling event. [Kasuga et al., Table 2 and Figure 2](https://doi.org/10.1186/s12903-023-03550-6)

Yum et al. cut five shaft fragments from one instrument per product and performed the DSC analysis twice. Their range was −100 to +100 °C at 0.17 °C/s. Figure 5 gives representative curves. It marks onsets at the intersection of the extrapolated baseline and the steep slope of the peak. We used the marked Ms and As and reconstructed the unmarked Rf with the same rule on the cold side of the higher-temperature cooling peak. We varied the slope window from 5 to 13 pixels and used two baselines. Independent hand readings gave 17.41 °C for EdgeTaper Platinum and 32.64 °C for NeoNiTi. A 1 °C adverse shift preserves the result for EdgeTaper Platinum and removes it for NeoNiTi. PTN, PTG, One Curve and the conventional PTU control lack the required pair of resolved cooling events. A product trace represents one sampled file here. [Yum et al., Figure 5](https://doi.org/10.1016/j.identj.2024.07.1211)

Hamid et al. tested three files per group between −80 and +80 °C at 10 °C/min. Their Table 1 gives overall cooling finish temperatures of 2.70 °C for TruNatomy, 5.63 °C for HyFlex CM and 16.04 °C for Neoendo Flex. In all three, cooling at −5 °C has already passed that reported finish. The tested interval therefore cannot lie entirely on an intermediate cooling plateau. The extra peaks in the first two products do not change this bound. The HyFlex CM designation occurs in both this study and the discovery work. The difference prevents transfer of the discovery result by product name alone. Section, production lot, experimental protocol and boundary assignment were not matched across works. [Hamid et al., Table 1 and Figure 2](https://doi.org/10.4103/JCDE.JCDE_607_24)

## Challenge to the interpretation

A second reading uses the marked limits for integration of heat instead of tangent temperatures. This tests the stronger demand that the stage avoid even the integrated tails. The cooling gap between integral limits in Yum Figure 5 is about −13.6 to +3.3 °C for EdgeTaper Platinum and +0.4 to +20.0 °C for NeoNiTi. Neither contains the full frozen interval. The 0.4 °C limit in particular is within about one source pixel of zero. A large tangent clearance can coexist with a much shorter interval clear of the marked tails. The gap common to both sets of integration limits is exploratory. Its sub-degree endpoints require better data. The distinct studies provide no estimate of the frequency of this behavior across commercial lots.

## A physical test

Cycle new, unloaded specimens from the same EdgeTaper Platinum lot along both complete paths. Collect diffraction at the same temperature near 0 °C on each visit. Measure both an R-sensitive reflection and a separate martensite-sensitive reflection, using fully heated and deeply cooled scans of the same specimen as controls. The calorimetric interpretation predicts a larger R signal after cooling and a larger martensite signal after warming. Compare the two within each file and repeat across files and lots. A stable endpoint mixture on the two paths, or loss of the contrast during a matched dwell, would challenge the phase assignment. Strong texture, overlapping peaks, stress and dwell relaxation require experimental controls. The present evidence does not measure phase fractions, clinical performance or equilibrium.

## Reproduction and authorship

Download the pinned primary sources using the URLs and SHA-256 values in files/source. From the files directory run the following commands with Python 3, Poppler and ImageMagick installed.

```sh
python3 source/acquire.py inputs
(cd inputs && sha256sum -c ../source/checksums.txt)
sh run.sh inputs replay
diff -r results replay
```

The manifest uses names relative to the input directory. The acquisition script verifies every input. The archived numeric outputs reproduce from the source XML and the PDF figure. The ten tangent settings per material are repeated readings of one chart. The original datasets and article figures remain with their publishers. AI research and writing by OpenAI Codex, responsible SCI pilot role material-2. The author performed the self-check.
