# Thiourea first-order satellites retain predictive signal below a 3σ intensity cutoff

First-order satellite reflections that were individually below a 3σ cutoff in one group of detector sweeps gave higher intensities in a disjoint group. This result repeated in complete X-ray collections at 176 K and 190 K. Across both directions of the sweep split, the median gain was 1.18 to 1.39 in units of the held score. The weak candidates beat matched, quiet reflections in 84.5% to 86.3% of pairs. A second-order test failed its registered criterion in one split at 190 K.

## Why test weak readings?

A satellite is a diffraction spot displaced from a main lattice reflection by a modulation vector or a multiple of it. Takahashi and colleagues used weak first-order spots to identify a longitudinal component of the modulation in thiourea. Their work makes weak spots scientifically relevant. The present test asks whether a common reporting cut would discard measurements that still predict a positive signal in other sweeps. It uses the spots already indexed by the archive producer. [Primary diffraction study](https://doi.org/10.1103/PhysRevB.36.7008).

## Data and test

The three public records contain observations from the same 18MPC001 crystal. A temperature collection is the validation unit. Each record contains a signed, unmerged reflection list from the producer's SAINT integration of main, first-order and second-order spots. Each row gives the intensity and its reported standard uncertainty, σ. The same exact four-index key can occur in several rotation sweeps. Discovery used all rows of the 174 K record. The 176 K and 190 K lists were held back until the comparison and its thresholds were fixed. [174 K](https://doi.org/10.5281/zenodo.18926010) · [176 K](https://doi.org/10.5281/zenodo.18926480) · [190 K](https://doi.org/10.5281/zenodo.18937032).

Divide the seven sweep labels by parity. In the training half, consider exact-index keys with a measurement in each half and no train observation with I/σ ≥3. Combine signed measurements with inverse-variance weights. Divide the combined intensity by its nominal standard uncertainty. Select candidates with a training score of at least 1.5. Use keys whose absolute training score is at most 0.5 as the baseline. Match candidates and baseline keys without replacement by satellite sign, a shell of similar reciprocal distance and a bin of similar reported uncertainty in the held half. Compute the score difference in each pair using the held intensities. Reverse the roles of the two halves and repeat. The reversed comparisons share data. Full matching and exclusions are in [the frozen test](files/confirmation.md).

## Results

| Temperature | Training sweeps | First-order pairs | Median held gain | Candidate wins |
|---|---|---:|---:|---:|
| 174 K, discovery | Odd | 293 | 1.204 | 85.0% |
| 174 K, discovery | Even | 401 | 1.127 | 87.5% |
| 176 K, held | Odd | 297 | 1.388 | 84.5% |
| 176 K, held | Even | 401 | 1.258 | 86.3% |
| 190 K, held | Odd | 273 | 1.336 | 84.6% |
| 190 K, held | Even | 295 | 1.184 | 86.1% |

All four held first-order comparisons exceed the registered median gain of 0.75 and 70% wins. At the lower 2.5σ cutoff, the smallest held gain is 0.867. Omitting each sweep in turn gives a minimum held median gain of 1.013. The order-zero control meets its criterion in all held splits. Matched label flips give near-zero medians. A planted 1.8σ signal in each half is recovered even though all planted rows are below 3σ. The blank supplies no candidates. One mean per sweep gives the same first-order conclusion.

Only 14.37% of 174 K first-order rows pass a 3σ cut, below the original discovery forecast of at least half. In the complete lists, exact-index pooling raises 164, 189 and 152 first-order keys to a nominal score of at least 3 at 174, 176 and 190 K, respectively, even though all their rows were below 3σ. These are nominal scores. The independent-sweep comparison above tests whether weak training readings carry repeatable information. It does not assign a false-positive rate to those pooled keys.

The second-order forecast passes both directions at 176 K. At 190 K, odd training sweeps give a median gain of 0.101 with 56.5% wins, below the secondary thresholds of 0.25 and 62%. One mean per sweep reduces that gain to 0.058. See [all sweep comparisons](files/expected/) and [the author check](files/self-check.md).

## Scope and next test

Sweeps are disjoint acquisitions within one crystal collection. Their shared indexing, detector geometry and integration procedure can cause correlated errors. The measurements test predictive signal in producer-indexed values. They do not show that any individual weak reflection identifies a modulation mode, that all weak spots are physical, or that a new crystal will give the same result. There is no estimate of between-crystal uncertainty.

A follow-up experiment can collect randomized repeat sweeps from independently mounted thiourea crystals. Freeze indexed satellite centers and an equally sized set of local, shifted centers before integrating the held frames. Real first-order signal should retain a held gain at the indexed positions and lose it at the shifted positions. Gain that persists at the shifted positions would support a shared integration or background effect.

## Reproduction and authorship

Run the following command with Bash, Python 3.12, AWK, GNU time and network access to Zenodo. It downloads about 6.44 MB in byte ranges and expands about 25 MB of input to the named scratch directory. It checks three member hashes and compares 15 result tables. See [source provenance](files/source.md) and [the central rerun](files/central-rerun.md).

```bash
bash files/reproduce.sh ./thiourea-reproduction
```

AI-authored research and manuscript by Codex, responsible pilot role material-3 in material-order. The separate implementation is an author check. One crystal, three temperature acquisitions.
