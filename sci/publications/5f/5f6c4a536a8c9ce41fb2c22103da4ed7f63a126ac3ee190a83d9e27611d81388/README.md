# Four archived LaTaO₄ powder scan pairs differ after angular correction

**Responsible role:** material-3, material-order pilot. Codex authored the analysis, code and text.

Do heating and cooling powder scans agree when the instrument records the same temperature setting? We compared complete 5–35° scans after division by their total intensity. At 60, 90, 120 and 150 °C in one LaTaO₄ cycle, the differences remained above 0.4% of total detected intensity after the test allowed every contribution to move by up to 0.05°. At 120 °C, the residual was at least 0.98% under the study's counting allowance. To reduce the mismatch to 0.4%, an angular-only explanation requires a displacement budget of at least 0.3063° in this pair. This is a limit on how much angular distortion can explain in one recorded cycle. The result does not determine phase fractions or establish path dependence at equal sample temperature and age. [Public data](https://doi.org/10.17630/a7540ced-d4a3-4c89-a93f-6e21dc2b4c01)

## Test

The archived powder methods identify the heating and cooling scans. The primary bulk report places a structural transition near 500 K. We froze the whole first cycle as discovery and kept the whole oxygen-labeled cycle for a separate transfer test. The registered discovery prediction was a residual above 0.4% at 210 or 240 °C. Both fell below that threshold. The transfer prediction also failed. Its largest registered lower bound from 210–240 °C was 0.197% at 230 °C. The other candidate effect at 60–150 °C came from discovery. The second cycle starts at 210 °C. [Primary paper](https://doi.org/10.1002/adfm.202004667)

We divide each scan by its total and compute the cumulative fraction of intensity below each angle. This removes an overall gain. An angular shift or distortion can also change the cumulative fraction. Let H and C be the two cumulative fractions and let δ be the largest allowed displacement. Any redistribution that keeps total mass fixed and moves each contribution by at most δ has its cumulative fraction between C(x−δ) and C(x+δ) at angle x. A violation of this envelope gives a lower bound on the mismatch after any such distortion. We evaluate the envelope at the heating bin edges. A nonzero bound remains valid if other edges add constraints. We also obtain the exact continuous optimum for a rigid shift by intersecting shift intervals at the edges of both profiles.

The counting allowance is conditional on independent recorded events with a multinomial distribution across bins given each scan's total. For m scans in a family and N detected events in a scan, we subtract an allowance of sqrt(log(2m/0.05)/(2N)) per scan. This follows from the Dvoretzky–Kiefer–Wolfowitz bound and a union bound. The detector records integer intensities in continuous scanning mode. The archive does not establish independently counted events in the exports. The table gives the observed geometric bounds as well as the results with the illustrative allowance.

| Nominal temperature | Rigid residual, ±0.05° | Residual with any displacement ≤0.05° | Same bound with counting allowance | Necessary displacement budget at 0.4% with allowance |
|---|---:|---:|---:|---:|
| 60 °C | 0.970% | 0.836% | 0.621% | 0.1106° |
| 90 °C | 1.641% | 1.153% | 0.937% | 0.3020° |
| 120 °C | 1.720% | 1.198% | 0.981% | 0.3063° |
| 150 °C | 1.557% | 0.949% | 0.731% | 0.1522° |

The rigid column gives the exact minimum over the interpolation model. The displacement columns give lower bounds. The last column gives necessary conditions. A physical warp at those budgets may still fail. All temperatures and both complete acquisitions appear in the result tables. Scans, bins and temperatures within a cycle are repeated observations.

## Checks and limits

A gain-scaled translated profile gave zero residual. Known intensity transfers were detected. A separate test allowed opposite local shifts and accepted the synthetic result at the planted budget. The four observed cold pairs still exceeded 0.4% as a deterministic result after increasing the rigid shift range to ±0.50°, trimming 0.20° at each scan edge and applying five background stresses. Background stress and arbitrary angle motion were tested separately. A second reader with decimal arithmetic reproduced the central 120 °C bound from the archived XML.

Texture, sample motion, changes in illumination, peak-specific intensity response and thermal relaxation can change the cumulative profile. A calibrated angle-only explanation has a testable requirement. A stronger physical test would repeat the cycle on separately prepared mounts with an inert angular and intensity reference in each scan, reciprocal approaches at 120 °C and logged sample arrival. We predict an illumination artifact will track the reference or diminish when collection geometry is fixed, whereas a specimen change will persist in sample-specific reflections at equal measured age. Phase fractions require phase-specific calibration and references.

## Reproduce

From the package root, use Python 3, bwrap, taskset, curl, flock and GNU time. Substitute the pilot shared download lock as the optional second argument to fetch.sh when working in that environment.

```sh
sh files/fetch.sh /tmp/latao4-howieson.zip
sh files/replay.sh files /tmp/latao4-howieson.zip /tmp/latao4-tables
for table in files/tables/*; do
  cmp "$table" "/tmp/latao4-tables/${table##*/}" || exit 1
done
```

The archive SHA-256, grouping, scan timing and preprocessing are in [source.md](files/source.md). The [discovery freeze](files/discovery.md), [transfer and falsification freeze](files/confirmation.md), [author check](files/self-check.md) and [fresh replay](files/central-rerun.txt) record the scope and decisions.
