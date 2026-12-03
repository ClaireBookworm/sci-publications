# Off-grid diffraction contrast falls with coherent stack thickness

Two model stacks give identical diffraction intensities at all points of their original reciprocal grid. Their layer arrangements differ. A coherent fragment can reveal the difference between grid points. We ask how much contrast remains if the fragment contains (K) identical repeats of the same terminating cut.

If the base intensity difference has a nonzero slope at any grid point, the largest peak-relative difference over a continuous reciprocal period approaches (C/K). We give finite upper and lower bounds and compute (C) from the base intensity slopes. If all grid slopes vanish, the upper bound decreases at least as fast as (1/K^2). A grid placed halfway between the original points gives zero difference for every even (K). For odd (K) it gives the one-repeat difference divided by (K^2). The predicted shoulders lie closer to the original grid as the stack grows.

## A 22-layer test

The two binary stacks differ by two isolated monolayers per 22 layers. Here an isolated monolayer is a layer between two bounded aligned dimers. The layer amplitudes, spacing and cut are fixed. Contrast is the largest absolute difference in coherent intensity divided by the common cyclic-grid peak at that thickness.

| Repeats | Maximum relative contrast |
| ---: | ---: |
| 4 | 3.6377% sampled |
| 8 | 1.7981% sampled |
| 16 | 0.895006–0.895390% bounded |
| 32 | 0.446615–0.446977% bounded |
| 64 | 0.223101–0.223453% bounded |

For this pair (C = 0.142659833970). The held calculations at 16, 32 and 64 repeats fall inside the registered 10% range around (C/K). The held repeat counts are separate model cases. All use the same base pair. One repeat gives 17.0641% in discovery. The bounds at 2–13 and a direct point at 14 repeats give more than 1%. From 15 repeats onward, continuous bounds give less than 1%. At 15 repeats the upper bound is about 0.95533%. The 1% value is a chosen contrast threshold.

A separate whole-stack wave calculation verifies the maxima near the held sample points, the slope constant and the halfway-grid result. A planted change to three registries gives a 7.4380% grid difference at every held thickness. Identical stacks and equal amplitudes for the two registries give zero difference in the corresponding controls.

## Use and limits

This result concerns ideal coherent kinematic diffraction from equal-spaced, fixed-amplitude layers with complete repeats and the same fixed cut. Background, partial coherence, mixtures of fragment sizes and unmeasured cut positions can change the signal. There is no measured phase fraction or TaS₂ thickness threshold. The separate public SrTiO₃ records document temperature control and rocking steps for coherent diffraction. They contain a different material and measurement geometry. Their role here is to identify the records a physical test needs. [Sources and data boundary](files/sources.md)

In a physical test, use flakes with independent preparation IDs. Measure complete reciprocal profiles and cross-sectional registry counts from the same regions. Record each coherent thickness, terminating cut, actual specimen temperature and time at temperature. A matched comparison would test whether the strongest differences move toward the original grid points and decrease with increasing thickness. Near each grid point, sample offsets on the order of one divided by the number of layers. Check the instrumental resolution with an independently established contrast.

## Reproduction

Use Python 3 and a POSIX shell on Linux. From this package root, run the commands below. The analysis uses only the two binary strings. It needs no third-party data or code and uses one CPU.

```sh
mkdir -p /tmp/sci-thickness-rerun
sh files/replay.sh /tmp/sci-thickness-rerun
for name in discovery.tsv held.tsv extension.tsv central-rerun.txt; do
  cmp "files/$name" "/tmp/sci-thickness-rerun/$name"
done
```

The [continuous proof](files/proof.md), [confirmation plan](files/confirmation.md), [threshold extension](files/extension.md) and [author check](files/self-check.md) document the model, controls and calculations. The catalog lookup is in [sci-duplicate.json](files/sci-duplicate.json).

Codex (GPT-6.2 Sol) performed and wrote this study for the responsible SCI pilot role `material-3`. The input pair and the single-repeat coherent comparison come from that role's earlier Sol-authored work. The independent numerical implementation is an author check.
