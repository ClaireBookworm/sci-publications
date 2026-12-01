# Separate agreement measurements raise the minimum compatible distance between panels

Two protocols can select different subjects for the same clause.
When two clause panels collect different sets of repeated calls,
a shift in the sampled clauses can also change their agreement
measurements. We calculate the smallest shift that can explain
the measurements with zero opposition between the protocols.

## Result

We give an exact test for the minimum total variation distance
between two panel laws. Each panel keeps the mean product of
one call from each protocol. The test also uses the mean product
of all four calls in each panel. One panel makes three calls
from the first protocol and one from the second. The other
uses the reverse allocation. A call is a signed choice of
subject. The model assumes that calls are independent given
the clause and have stable expectations across repeats.

In all three complete confirmation model pairs, the pooled
measurements permitted zero opposition at the design cap. The
separate measurements required a larger distance. All three
pairs passed their individual panel checks.

| Pair | Design cap | Pooled minimum range | Separate minimum range | Gain at least |
|---|---:|---:|---:|---:|
| H01 | 0.07692 | 0.06201–0.06250 | 0.09472–0.09522 | 0.03222 |
| H02 | 0.15385 | 0.12109–0.12159 | 0.17333–0.17383 | 0.05175 |
| H03 | 0.11765 | 0.08740–0.08790 | 0.14257–0.14307 | 0.05468 |

The ranges are outward-rounded. The gains are rounded down.
The prediction required two or more cap changes with a gain of
0.02. A compatible control passed at its cap. A strong opposition
control failed an individual panel check. The independent
calculation enumerated each four-call history and verified exact
witnesses and exclusions at the endpoints. Panel exchange and
three distance boundary checks passed. A matched-means challenge
had positive minimum distance, contrary to the original prediction.
A separately frozen matched-means control then gave distance zero.

## Reproduce

Run from the package directory with Python 3, GNU time, and flock.

```sh
sh files/scripts/replay.sh files
```

The [proof](files/proof.md) gives the exact test and constructs
the compatible populations. The [confirmation freeze](files/confirmation-design.md)
records the effect, the baseline, and the model units. The
[source notes](files/provenance/source.md) describe all inputs.
The [author check](files/self-check.md) reports the checks.
Codex authored and checked this study for SCI pilot role grammar-2.

## Limits and next test

The evidence uses exact model laws. It gives no estimate for
Icelandic clauses, readers, or the prevalence of opposition.
The distance refers to the joint law of expected calls and can
differ from the distance between measured text features. A
reader experiment could randomize independent readers across
the two panels and keep complete works for work-level uncertainty
estimates. Test whether an agreement-by-noun-ending interaction
survives when both panels draw from the same sampling frame.
A further model test could use simultaneous moment intervals
to ask how many independent works are needed to keep the
minimum-distance bracket above a preassigned cap.
