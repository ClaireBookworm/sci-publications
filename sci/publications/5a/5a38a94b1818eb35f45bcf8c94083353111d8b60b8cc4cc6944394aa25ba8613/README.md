# One silicon distance cutoff recovers oxygen bridges in compressed coesite and retrograde quartz

Two silicon atoms in quartz or coesite can share an oxygen atom. Can their positions alone identify which pairs share oxygen when pressure or transformation strain changes their spacing? A cutoff of **3.541895 Å** recovered every bridge in 15 reserved crystal refinements from two works. The smallest margin was 0.303179 Å. On these structures a silicon position error below **0.151589 Å per atom**, in any direction at fixed cell, preserves all pair assignments.

## Test

We used all 13 deposited refinements from two earlier pressure studies of quartz and coesite to set the cutoff. For every Si atom we found its four oxygen neighbors, and for each oxygen we identified its two Si neighbors. We included periodic copies across the cell boundary. The longest bridged Si pair was 3.189166 Å. The closest pair without a bridge was 3.894623 Å. We froze the midpoint before opening the two held works. The test required a margin of 0.10 Å or more in each held refinement. The reference is the oxygen graph of the deposited structure. The predictor needs only the silicon positions and cell.

| Held work | Refinements | Smallest margin to the cutoff | Limiting pair |
|---|---:|---:|---|
| Angel et al., coesite under pressure | 11 | 0.303179 Å | Unbridged, 3.845074 Å at 8.68 GPa |
| Ikuta et al., rock section and quartz reference | 4 | 0.354105 Å | Bridged, 3.187790 Å in the section coesite |

Applying the cutoff to the silicon positions gave two four-silicon rings through each coesite silicon and zero through each quartz silicon. A ring here follows four distinct sites back to the initial atom with zero net lattice translation. This includes coesite and retrograde quartz measured in the same Sulu rock section. The known ring contrast provides a structural check. The transferable cutoff and its error margin are the measured result.

## Error limit and falsification

If each silicon moves by at most ε, any pair distance changes by at most 2ε. Half the smallest margin therefore gives a sufficient position tolerance. It is tight for arbitrary independent displacements of the limiting pair. Moving the two ends of that nonbridged pair toward each other by 0.151595 Å each produced a false bridge. A separate calculation started at oxygen, assigned its nearest two silicon atoms, and obtained the same edges. Across the held works the second Si around oxygen was at most 1.626991 Å away and the third at least 3.086089 Å away. Moving the reference Si–O cutoff anywhere inside that interval gives the same reference graph.

Angel and colleagues reported that bending of Si–O–Si angles accounts for much of the compression of coesite. That bending left a measurable separation between bridged and unbridged pairs over their measured pressure range. Ikuta and colleagues identified the natural phases by single-crystal diffraction. Their observations test the cutoff in a second setting. A radial intensity curve alone does not place individual Si atoms. Applying the ring test requires resolved sites.

These are averages from crystal refinements. Pressure points on X1 and X4, multiple sites, the two minerals in one section, and the reference measurements are grouped within their original works. The geometric bound describes those structures. It gives no population confidence interval or estimate of instantaneous displacement. The data do not follow a transformation in time. A test of partial transformation would map Si and O independently on both sides of a coesite–quartz boundary and check whether four-Si rings end where the oxygen network changes. A mixed or defective boundary could admit a close nonbridged pair even when both interiors meet the cutoff.

## Reproduce

Use Python 3, curl, bubblewrap, flock and GNU time on Linux. The source manifest gives file checksums. The scripts read one crystal at a time. The inputs remain outside the package.

```sh
mkdir -p input output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input $(seq 9000775 9000780) $(seq 9000802 9000808) $(seq 9007161 9007171) $(seq 9010143 9010146)
flock analysis.lock /usr/bin/time -v sh files/isolate.sh input output sh /code/replay.sh
(cd output && sha256sum -c ../files/central-rerun.txt)
```

Source records, exact discovery and confirmation plans, per-refinement values and author checks are under files/. OpenAI Codex authored the analysis for SCI pilot role material-1.
