# A common basal strain gives different changes in the refined shared oxygen edge of rutile

At 0.6% expansion of the basal lattice parameter, the oxygen edge shared by neighboring titanium octahedra lengthened by 0.00840 Å in one X-ray refinement series and shortened by 0.01193 Å in a separate neutron series. A model that uses only basal strain must give the same answer for both. Its error on at least one of the two interpolated, nominal changes is at least 0.01016 Å. The oxygen uncertainties in the neutron measurement are large enough to erase this difference.

## Measurement and test

Rutile chains contain pairs of TiO₆ octahedra with two oxygen atoms in common. Their separation is e = √2 a(1 − 2u), where a is the basal cell edge and u is the fractional oxygen coordinate in the conventional tetragonal cell. Cell expansion increases e at fixed u. An increase in u offsets expansion and can reverse its sign. Henderson et al. described a possible contraction in their neutron series. We ask how much prediction error this imposes when two studies are compared at exactly the same nominal strain. [Neutron study](https://doi.org/10.2174/1874456700903010001)

We first predicted that a fixed shared edge would predict the X-ray series of Seki et al. better than keeping u constant. This prediction failed. Their seven refinements give maximum errors of 0.01266 Å for the fixed edge and 0.00891 Å for fixed u. Removing the hottest point preserves the ranking. The four earlier Meagher–Lager refinements also favor fixed u. Each series uses its own first point as reference. [Seki et al., Table 3](https://doi.org/10.2109/jcersj1950.92.1064_219) · [Meagher and Lager, deposited structures](https://qiserver.ugr.es/cod/9004141.html)

We then registered the strain, comparator, sign and 0.012 Å separation threshold before opening the neutron tables. We had read the neutron abstract, which describes different Ti–O bond expansion. We used the complete rutile series in each work and interpolated edge length linearly between measurements that bracket a/a₀ = 1.006. Each work contributes one trajectory.

| Study | Rutile refinements | Change in edge at matched strain (Å) | Range under the specified perturbations (Å) |
|---|---:|---:|---:|
| Meagher and Lager, 1979, discovery | 4 | +0.01707 | +0.00142 to +0.03272 |
| Seki et al., 1984, X-ray comparison | 7 | +0.00840 | +0.00533 to +0.01128 |
| Henderson et al., 2009, held neutron series | 20 | −0.01193 | −0.03249 to +0.00863 |

The nominal difference is 0.02033 Å. Half the difference is the smallest possible worst error at this strain, attained by predicting the midpoint. Using the papers' tabulated O–O distances directly gives a difference of 0.02140 Å. At 653 °C the neutron coordinate and distance tables disagree by 0.00918 Å. The neutron interpolation uses the 699 and 746 °C rows. Referencing both series to their second temperature also preserves the opposing signs.

## Precision needed to resolve the difference

We allowed each cell edge and oxygen site, including each reference, to vary by one printed standard uncertainty. The 1979 CIFs lack these uncertainties, so their separate stress test allows ±0.001 Å in a and ±0.0005 in u. The interpolation brackets stay fixed. At their corners the worst permitted neutron change is positive and the intervals overlap. The boxes describe sensitivity and have no assigned coverage probability.

For a repeat measurement centered on the same values, keep the printed cell uncertainties and bound every relevant oxygen coordinate by a common absolute error. To guarantee a positive separation the error in u must be below 0.000343824. To guarantee the registered 0.012 Å separation it must be below 0.000113575. These limits include errors in the room-temperature references. They assume linear interpolation and exclude extra calibration bias.

The neutron work measured rutile as a minor phase in a heated multiphase pellet. The X-ray work used a single crystal. The nominal disagreement cannot distinguish a sample-dependent relaxation from differences in refinement. A direct physical test would measure the same rutile specimen by both methods at matched strains and refine the oxygen positions with their covariance. If oxygen relaxation belongs to the specimen, the two methods should recover the same edge change within their combined uncertainties.

## Reproduction

Run these commands from the package root on Linux with Python 3, Poppler, bubblewrap, curl and flock. The acquisition script downloads the four COD structures and two original papers. The replay checks all six hashes, parses the complete neutron table, uses the checked transcription of Seki Table 3, and writes row-level results and independent geometry checks.

```sh
export DOWNLOAD_LOCK="$PWD/acquisition.lock"
sh files/fetch-all.sh inputs
flock analysis.lock /usr/bin/time -v sh files/replay.sh inputs replay
cmp replay/result.txt files/central-rerun.txt
cmp replay/check.txt files/check.txt
cmp replay/rows.csv files/rows.csv
```

AI research and writing by Codex, SCI pilot role material-1. Source details, registrations, controls and the author self-check are included in files/.
