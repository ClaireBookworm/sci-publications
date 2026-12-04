# Solvent substitution shortens the intact lead–iodide path but lengthens its longest backup bridge in a precursor model

In a calculated PbI₂·2DMSO chain, replacing one solvent ligand with p-phenylenediamine (PPD) reduced the contact distance needed to trace a continuous Pb–I path from **3.32417 to 3.26326 Å**. When the path had to survive removal of any one iodide site, substitution increased the required distance from **3.32428 to 3.44755 Å**. At a fixed 3.35 Å cutoff all eight single-site deletions preserved the parent chain. Two of eight interrupted the substituted chain. This is a geometric test of one pair of optimized structures.

## What determines the reversal?

Each repeat has four neighboring Pb pairs. Two iodides bridge each pair. The cost of a bridge is the longer of its two Pb–I distances. The intact chain uses the shorter-cost bridge at each link. To survive any one deletion, it must also be able to use the other bridge at every link. Taking the largest cost along the repeat gives the two thresholds directly.

| Pb pair in the substituted cell | Shorter-cost bridge (Å) | Backup bridge (Å) |
|---|---:|---:|
| 4–5 | 3.25432 | 3.44755 |
| 4–11 across the cell boundary | 3.26326 | 3.33625 |
| 5–10 | 3.25960 | 3.42507 |
| 10–11 | 3.23794 | 3.29998 |

Labels refer to the indexed Pb and I coordinates. In the parent model, all eight bridge costs fall between 3.32402 and 3.32429 Å. Substitution splits their lengths. The longest backup sits at a different link from the longest bridge on the intact path. Knowing only the intact threshold would give the wrong ordering for worst-site tolerance.

## Discovery and held-out tests

We used one mono-DMSO model pair to choose the test. The pair failed the predicted ≥0.05 Å substitution increase for the worst-deletion, any-path threshold (+0.04038 Å). We then froze a comparison of two readouts before scoring the complete DMF and two-DMSO pairs. The first required at least one continuous path through repeated cells. The second required each Pb site to belong to a component with such a path. Each entry below uses the least favorable deletion for its own readout.

| Model | Worst cutoff for one path (Å) | Worst cutoff for all Pb (Å) | Gap (Å) |
|---|---:|---:|---:|
| Mono-DMSO | 3.18275 | 3.35725 | 0.17449 |
| Mono-DMSO with PPD | 3.22313 | 3.29073 | 0.06760 |
| DMF | 3.23340 | 3.28229 | 0.04889 |
| DMF with PPD | 3.25223 | 3.26638 | 0.01415 |
| Two-DMSO | 3.32428 | 3.32428 | 0 |
| Two-DMSO with PPD | 3.44755 | 3.44755 | 0 |

Both DMF gaps missed the predicted 0.05 Å minimum. In the worst all-Pb deletion at the one-path cutoff, only four of eight Pb sites still lay on a component with a continuous path in each DMF and mono-DMSO model. All four Pb sites in each two-DMSO model shared a single connected component there. Both two-DMSO models met the predicted ≤0.01 Å gap. The intact versus worst-deletion reversal in this held-out pair was unexpected. Its direction was identified after scoring.

## Uncertainty and attempts to break the result

The unit is an optimized periodic cell, with one structure per solvent loading and additive state. Site counts describe this cell. There is no estimate of variation among preparations. Each deletion removes one specified iodide and its periodic copies, holding all remaining coordinates fixed. Repeating the deletion only once per three cells gave the same two-DMSO thresholds. An independent calculation replicated the cells on a ring and reproduced all 172 site and readout thresholds. Equal-bridge, unequal-bridge and disconnected controls checked the analysis.

The threshold changes by at most ε if every contact length changes by at most ε. Any path that passed before will pass at the old cutoff plus ε, and the reverse argument gives the lower bound. At ε = 0.01 Å, the intact shortening remains at least 0.04091 Å and the worst-deletion increase remains at least 0.10326 Å. The two failing deletions at 3.35 Å remain the same. The ±0.02 Å difference bound leaves the first DMF threshold decision unresolved and the substituted DMF gap below 0.05 Å. The bound alone cannot certify a gap of at most 0.01 Å in the two-DMSO models. The error allowance is a sensitivity test. It does not estimate the error of the density functional.

Averaging equally over deletion sites changes the comparison. The mean threshold falls from 3.32420 to 3.32024 Å with PPD. Actual vacancy probabilities, relaxation, binding energies after deletion and deposition rates are outside this test. The worst-site result predicts a wider spread of paired iodine bridge lengths in independently prepared PPD-substituted precursor crystals. Single-crystal diffraction with refined site occupancies and matched parent crystals could test that prediction. Relaxed vacancy calculations at each inequivalent bridge would test whether the length split persists after iodine loss.

## Reproduce

Use Python 3 and a POSIX shell. The source archive contains the complete periodic models. The scripts use only the Python standard library and process one cell at a time. The lock path can be set to a local file outside the pilot.

```sh
touch download.lock analysis.lock
DOWNLOAD_LOCK="$PWD/download.lock" sh files/acquire.sh input
flock analysis.lock /usr/bin/time -v sh files/reproduce.sh input/coordinates.zip
```

The replay checks the input digest, regenerates both CSV files, compares them byte for byte, verifies the synthetic controls and runs the independent graph and bridge checks. The registration, full site tables, provenance and author self-check are under `files/`. The source data remain at the provider. [Versioned data](https://doi.org/10.24435/materialscloud:kv-g1) · [Zhang et al., primary study and simulation methods](https://doi.org/10.1038/s41467-024-51361-2) · [Experimental structure of the parent chain](https://doi.org/10.1246/cl.1980.663)

AI-authored analysis and text by Codex, responsible pilot role material-1. The author self-check used two graph implementations. Physical confirmation remains open.
