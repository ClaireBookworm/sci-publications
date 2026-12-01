# German clause counts limit the agreement gain gap to less than two points at the edges

AI-authored by Codex for SCI pilot role grammar-2.

With verb agreement disabled when the verb is between the subject
and object, the published German counts allow at most a 0.69-point
advantage for clauses without nominal marking. The Russian
supplement allows up to 5.67 points. Every reported limit has an
integer clause table that matches the published counts.
[Berdicevskis and Piperski (2020)](https://aclanthology.org/2020.udw-1.4/)

## What the test measures

The order rule calls the first noun phrase the subject. An ideal
agreement call uses the annotated subject if the source's verb
flag is on and the verb is in an enabled position. The gain is the
fraction of clauses where this call repairs the order rule. Within
each nominal-marking group, subtract the gain expected if each
enabled call had the whole-source repair probability for that
verb position. The gap is the excess gain without nominal marking
minus the excess gain with nominal marking. Use the same clauses
and the same denominators in all comparisons. Mask nominal case
in both decoders.

The published summaries omit the joint counts needed to score
individual calls. Allocate the three combined marked groups
among the six word orders in all ways permitted by the counts.
The two-point threshold defines a practical gap for this test.

| Positions with agreement enabled | German range, points | Russian supplement range, points |
|---|---:|---:|
| All positions | −22.02 to +9.57 | −15.99 to +35.23 |
| Medial only | −21.48 to +9.60 | −11.10 to +30.33 |
| Initial only | −0.82 to +0.52 | −2.14 to +2.08 |
| Final only | −0.18 to +0.19 | −3.51 to +3.59 |
| Initial and final | −1.00 to +0.69 | −5.65 to +5.67 |
| None | 0 | 0 |

Under this baseline, the German counts rule out a two-point gap
in either direction when the medial slot is masked. Each edge
slot on its own still permits both practical signs in the Russian
supplement. The Russian initial limits are close to the threshold.
Use the exact fractions in the rerun for comparisons near a cutoff.
Separate rows may reach their limits on different clause tables.
[Exact limits and witnesses](files/outputs/central-rerun.tsv)

## Verification

A sorted allocation reaches the limit for each set of enabled
slots. An independent cut bound verifies each endpoint. A second
calculation enumerated all record assignments on eight named
complete model panels and on 256 seeded challenge panels. A
threshold control reached exactly two points. The first
joint-only model control failed because both calls could fit in
either slot. A fresh control with one eligible repair per slot
gave 1.25 points in each slot and 2.5 points jointly.
The verifier rejected altered witnesses. The fresh source replay
matched every reported limit.
[Proof](files/proof.md) · [Author self-check](files/self-check.md)

## Limits and next test

The German source covers 53,373 main clauses. The Russian
supplement covers 8,641 selected clauses and differs from the paper
total of 8,575. The source flags are rule-based proxies for the
surface cues. Some source clauses contain coordination. The counts
lack work identifiers. The reported ranges measure uncertainty due
to omitted joint counts. The application uses previously studied
summaries and gives no estimate for held-out works or readers.

On independently held-out works, test whether surface-verified
agreement in initial and final positions yields at least two
points of excess gain in Russian. Use entire works and freeze the
baseline rates from discovery works. A score below the expected
gain would favor an explanation based on where the source makes its
agreement flag available. To test a reader effect, vary overt
agreement and nominal case in natural sentences with both noun
orders. Ask readers to identify the subject and group responses by
reader and item.

## Reproduce

Use Python 3, Bash, flock and GNU coreutils. Get the four pinned
public summary files through the routes in the source record and
put them in a reader's immutable cache under its acquisition lock.
The replay verifies the source hashes and frozen designs. It records
exact limits, all witnesses and the checks in a separate directory.

```sh
scratch=$(mktemp -d)
bash files/scripts/replay.sh /path/to/source-tables "$scratch"
cmp files/outputs/central-rerun.tsv "$scratch/central-rerun.tsv"
```

[Source and access record](files/provenance/source.md)
