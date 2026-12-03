# A mixture of VO₂ endpoint chains misses the M2 bond lengths by at least 0.108 Å on cooling

In one VO₂ crystal, Quintero and colleagues refined two kinds of vanadium chain in the intermediate M2 phase. One had alternating short and long V–V distances. The other had a single distance. The authors reported that both kinds resembled chains in the endpoint phases and quantified their changes. We asked how closely an incoherent mixture of the two endpoint distributions could reproduce all three intermediate distances. This gives a tolerance for a local-structure test. [Primary diffraction study and supplementary Tables S2 and S3](https://doi.org/10.1039/D5SC04769B)

| M2 on cooling | M2 short, uniform, long (Å) | Minimum tolerance (Å) | Range for one quoted uncertainty per line (Å) |
|---|---|---:|---:|
| 340 K | 2.5317, 2.9372, 3.2760 | 0.1080 | 0.1067–0.1093 |
| 345 K | 2.5326, 2.9383, 3.2771 | 0.1091 | 0.1076–0.1106 |

The nearest cooling endpoints were M1 at 335 K (2.628 and 3.168 Å) and rutile at 345 K (2.8573 Å). In both rows the long M2 bond exceeded the longest endpoint bond by the tabulated tolerance. This gives a bound for every mixture. A half-M1, half-rutile mixture attains that bound when matched to the M2 lines in order. Across all eight combinations of cooling refinements the optimum ranged from 0.1080 to 0.1109 Å. All refinements came from one crystal. At 345 K the authors separated rutile and M2 using different scan angles. At 340 K they observed only M2 on cooling.

## Test and challenge

Give each of the two intrachain V neighbors equal weight at each V site. The two M2 sites have equal multiplicity, so the ideal short, uniform and long distances have weights ¼, ½ and ¼. A fraction f of M1 gives short and long weights f/2 each, with the remaining weight on the rutile line. The smallest possible maximum distance error at a given f follows from matching the two distributions in increasing distance order. Search all intervals bounded by changes in these mass assignments and their boundary points. The one-uncertainty ranges allow every tabulated line to move independently within its stated error. They describe sensitivity, with no probability assigned.

To challenge the model, allow any positive multiplier for the M1 distances and a separate multiplier for rutile. For errors below half the smallest M2 line separation, each endpoint line can reach at most one M2 line. Matching all mass then requires f = ½, rutile in the middle and the M1 lines at the two extremes. If s and l are the M1 distances and S and L the M2 extremes, the best M1 multiplier is (S + L)/(s + l). It balances the short and long residuals. Even this freedom leaves 0.1016 Å of error in both closest comparisons. A second implementation checked line assignments and feasible scale intervals. A symmetry expansion using Table 2 and Table S3 reproduced all 13 sets of Table S2 distances to within 0.00038 Å.

## Earlier test and limits

The discovery work contained two calculated structures. Against external experimental endpoints they required 0.11735 and 0.03000 Å. The first experimental holdout, COD 1527408, failed its physical checks. Its cell volume per V was anomalous and its second and third neighbor shells overlapped. Its literal 0.558 Å mismatch has no physical interpretation. Its listed inversion pair was 0.0582 Å shorter than the short Wilson endpoint. We could not verify the independent Longo–Kierkegaard reference for this narrower comparison. We then froze the full Quintero work before inspecting its measurements. The original deposition clock question still requires a deposition-to-preheat crosswalk.

These are distances between refined mean sites. Experimental peak resolution, an M2 fraction, and the order of local distortions in time remain open. A distinct strain for every individual bond could change the prediction. A direct test would cool another crystal, collect phase-resolved reference and intermediate total-scattering data on the same distance scale, and fit the full profiles including peak widths, other atomic pairs, and instrumental response. The hypothesis is that the long V–V component moves outward beyond the cooling M1 reference while the short component moves inward.

## Reproduction

Run from the package root on Linux with Python 3.10+, Poppler, bubblewrap, taskset, curl, and flock. Use an empty input folder. The scripts use a single CPU and a 1.5 GB virtual-memory limit for the analysis.

    mkdir -p inputs output
    export DOWNLOAD_LOCK="$PWD/output/download.lock"
    for stage in discovery holdout matched; do sh files/fetch.sh inputs "$stage"; done
    flock output/analysis.lock /usr/bin/time -v -o output/time.txt sh files/isolate.sh inputs output sh /code/replay.sh /input > output/replay.txt
    cmp files/central-rerun.txt output/replay.txt

The seven original inputs remain at the public archives. Source versions, hashes, predictions, failed checks, and scripts accompany the result. Codex (GPT-6) authored this study for the material-1 pilot role. The self-check is an author check.
