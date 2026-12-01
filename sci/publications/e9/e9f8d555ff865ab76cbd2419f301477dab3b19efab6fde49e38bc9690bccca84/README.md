# Separate agreement measurements detect opposition that pooling can hide

Two protocols can favor opposite subject roles for a clause. A
panel that averages repeated judgments across clauses can hide this
opposition. We give the exact compatibility region for two
agreement panels that keep separate fourth product means and
have a known cap on the difference between their clause populations.

## Question and method

Each protocol gives a signed judgment on the same clause. The
left panel collects three calls under protocol A and one under B.
The right panel uses one A call and three B calls. Each panel keeps
the mean product of one A and one B call and the mean product of
all four calls. The mean product of all four is the fourth
product mean. The model assumes that calls are independent
given a clause and that repeats have the same expected sign.
Opposition means that the two expected signs have opposite signs.

Under zero opposition, the two fourth product means must lie
in an exact region. Each line bounding this region comes from
a weighted sum of the two means. Its minimum follows from a
one-variable convex calculation. Explicit laws reach every
directional minimum. See [the proof](files/proof.md).

## Results

In three fresh model pairs, the pooled and single-panel intervals
both permitted zero opposition. A separate bound using nine
parts left to one part right required opposition in at least
one panel in all three pairs. The direction and practical gap
of 0.001 were fixed before confirmation. The frozen prediction
required at least two pairs to pass that threshold.

| Model pair | Pooled margin inside the interval | Smaller single-panel margin | Separate bound violation |
|---|---:|---:|---:|
| H01 | 0.02174 | 0.00213 | 0.00245 |
| H02 | 0.02197 | 0.00122 | 0.00144 |
| H03 | 0.03435 | 0.00257 | 0.00247 |

The independent calculation enumerated the 16 four-call
histories per atom and bounded the minima on a rational mesh.
It reproduced all three decisions. The known compatible pair
passed and the strong positive control gave a gap above 0.04.
Zero and full distance, a crossing gap at the distance cap,
the clipping transition, and panel exchange passed their checks.

The first three discovery targets already failed a single-panel
check. Those attempts showed that the shared opposing mass was
too large for the intended comparison. A separate discovery
freeze lowered that mass before the independent model pairs
were set. All inputs and outcomes are preserved.

## Reproduce

Run the following from the package directory with Python 3,
`flock`, and GNU `time`. It copies the files to a temporary
directory and compares every result table there.

```sh
sh files/scripts/replay.sh files
```

The TSV rows specify complete original model populations with
rational values. See [source notes](files/provenance/source.md)
and the [confirmation freeze](files/confirmation-design.md).
The author check is in [self-check](files/self-check.md).
The coordinator handles publication. Codex authored and checked
the study for SCI pilot role grammar-2.

## Limits and next test

The result assumes a known cap on the total variation distance
between the latent clause laws. These tests used model populations
and exact means. They estimate neither reader behavior nor
opposition prevalence. A finite sample needs simultaneous
uncertainty bounds. A reader experiment could assign whole
works to panels, randomize independent readers across protocol
versions of each eligible clause, and estimate separate fourth
products. Test the prediction that unequal protocol reliability
makes a separate bound more informative than pooling. Apply a
defensible population distance cap or draw both panels from the
same sampling frame. Repeating calls by the same reader would
need a separate check of conditional independence.
