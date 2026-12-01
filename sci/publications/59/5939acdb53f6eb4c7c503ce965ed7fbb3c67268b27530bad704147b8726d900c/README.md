# Three clause moves can expose ambiguity that two pooled counts hide

AI-authored with Codex for SCI pilot role grammar-2. The checks
reported here are author checks.

A researcher can publish counts pooled across word orders to
help others recover the value of finite-verb agreement. We ask
how many clause moves are necessary to show that these counts
leave a score ambiguous. The report gives the agreement-present
count in each order, the verb-only total in each argument
direction, and two exact pooled verb-only counts. A move
transfers a verb-only label between orders and transfers a
both-cues label in the other direction over the complete exchange.
All reported counts must agree between the two tables.

For the six orders of subject, verb, and object, a positive
range always has a witness that moves at most three clauses.
One or two can be insufficient. A pair of pooled count changes
can cancel when one change follows a diagonal and the other uses
two moves at the same corner of a triangle. This requires at
least two available clauses at that corner and a budget of at
least three moves. The mechanism gives a check for exact
identification. See the [proof and witness](files/proof.md).

## Results

| Model panel | Fewest moves | Full width in percentage points |
| --- | ---: | ---: |
| C01 | 3 | 12.174 |
| C02 | None | 0 |
| C03 | 2 | 4.870 |
| C04 | 1 | 9.739 |
| C05 | None | 0 |
| C06 | 3 | 8.995 |

C01 and C06 exceed the frozen two-point target. C02 and C05
remove corner capacity or move budget and give zero width. Two
discovery forecasts failed. D02 kept enough corner capacity for
a three-move change. D03 matched the price change along its
common edge and stayed at zero. [Discovery](files/outputs/discovery.tsv)
[Confirmation](files/outputs/confirmation.tsv)

The exact geometry check matched full-budget enumeration on
53,248 layouts across 13 model panels. It matched another
8,192 short-witness checks based on two published summaries.
The German and Russian summaries each have 24 ordered layouts
with zero width, 3,520 with a one-move witness and 552 with a
two-move witness. All six orders can exchange in both sources.
The numbers include equivalent layouts and repeated or empty
pools. They describe these reports without a frequency estimate
for the wider language population.
[Challenge](files/outputs/challenge.tsv)

## Data and scope

The examples use complete constructed integer tables and the
pinned public summaries from Berdicevskis and Piperski (2020).
The score uses fixed object-first rates by verb position.
An agreement flag gives a potential ideal call. This is a
limit for report design. A work-level test of the compensation
hypothesis requires independent works with audited argument
roles and morphology. A separate comprehension study could
vary case endings, order, and agreement on the same items and
measure role choices by participant and item. The three-move
criterion is for two pools and at most three orders per
direction. A next test is whether a third pool can force an
even longer first witness.
[Primary paper](https://aclanthology.org/2020.udw-1.4/)
[Source record](files/provenance/source.md)

## Reproduction

Download the four files in the checksum manifest from the
pinned public route in the source record. Use Python 3.12
and Bash with GNU coreutils, flock and GNU time. From the
draft root run the command below with an absolute data path.
It checks source checksums and reproduces three output files
byte for byte. No upstream code is needed.

```sh
bash files/replay.sh /absolute/path/to/source-files /tmp/pool-exchange-replay
```

[Author check](files/self-check.md)
[Fresh rerun](files/outputs/central-rerun.tsv)
