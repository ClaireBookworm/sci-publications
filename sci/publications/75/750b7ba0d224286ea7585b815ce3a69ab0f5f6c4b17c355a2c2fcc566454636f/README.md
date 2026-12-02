# A product-region diffraction signal locates paired low-angle losses within three patterns in three opXRD sequences

Can one diffraction band locate a change in two other bands more closely than an acquisition schedule can? We tested whole files from the LBNL-B perovskite series. In three files, the main rise near 1 Å⁻¹ marked the loss of two lower-angle signals to within three pattern indices. The tightest possible common index misses at least one by nine. The registered test had limited coverage. Only three of 35 held-out files gave an eligible pair of losses. Both the area and the discovery schedule passed the original tolerance in all three.

## Measurements

We reserved file group 0 for discovery and groups 1 through 35 for a single held-out test. Each group contains one complete ordered sequence of profiles. We fitted one step to each series of band intensities by least squares. A split index counts the patterns before the step. Each side had to contain at least 2% of the record. We used mean intensity per native bin above a line through the two flanking backgrounds. The product-region mean measures band area up to the fixed width and grid spacing. Its timing uses only the full product-region series. This is a retrospective index estimate.

The target is the midpoint of the steps in the 0.559–0.584 and 0.661–0.699 Å⁻¹ bands. Both steps had to fall, explain at least 35% of their respective variance, and fall within 2% of the file length of each other. We searched for the step in the 0.990–1.090 Å⁻¹ band without constraining its sign. In the eligible files it rose. The frozen schedule placed the target at 77.5/814 of the length. Every file, including each exclusion and its fit statistics, is in files/confirmation.csv.

| Held-out group | Patterns | First loss | Second loss | Target midpoint | Product step | Discovery schedule (rounded) |
|---|---:|---:|---:|---:|---:|---:|
| 2 | 764 | 62 | 64 | 63 | 66 | 73 |
| 11 | 741 | 82 | 80 | 81 | 80 | 71 |
| 16 | 752 | 68 | 67 | 67.5 | 66 | 72 |

The registered forecast required five eligible files and a two-percentage-point improvement in median absolute timing error. It failed both criteria. Median errors were 0.20% of file length for area and 1.27% for the discovery schedule. File-level comparisons use all 35 reserved sequences. The table gives the three that met the target definition. The other 32 establish the coverage of this particular detector. They can contain changes that a single step or either target band fails to capture.

## How much timing information does the band add?

After the registered test, we asked how well any single index chosen with knowledge of the answers could do on these three files. The targets span indices 63 to 81, so the best common index is 72 and its worst error is nine. The same calculation on fractions of file length gives a best possible worst error of 1.343%. The measured band has worst error 0.393%. These are finite-file bounds computed after inspecting the results.

We changed the backgrounds of the low and product bands independently and repeated each fit with even patterns, odd patterns and all patterns. All three files qualified under all 12 combinations. Allow either low line alone to mark the target, and combine the least favorable clock and target estimates within each file. The product split stays within five indices. Every common index must miss at least one file by seven or more. In fractional units the errors are at most 0.655% and at least 1.079%, respectively. These envelopes cover the tested changes in measurement. They do not estimate variation across new films.

## Attempts to disprove the interpretation

- An off-band control at 0.770–0.807 Å⁻¹ met the original 2% tolerance in two of three files. In group 11 its error was 49 patterns. A median intensity taken over a broad range that excludes both target bands and two product neighborhoods had errors of 6, 24 and 5.5. The corresponding mean had errors of 3, 195 and 5.5. Some control bands carry timing information in individual files.
- Dividing the product signal by the broadband median gave errors of 4, 1 and 1.5. A common multiplicative gain acting on an otherwise fixed profile cannot by itself produce this normalized step. Background changes, texture, sample motion, a protocol event or other phases could contribute.
- Increasing the minimum segment length to 5% preserved the eligible files and their timing. Using the strongest product bin as a position marker gave split indices 57, 108 and 56, with a 27-index miss in group 11. A separate implementation recovered all nine area and loss splits directly from the profiles.
- Injected coincident and separated noiseless steps gave the correct zero- and 75-index discrepancies. A constant control explained zero variance. All 28,765 LBNL-B numerical profiles had distinct angle/intensity fingerprints.

## Scope and next measurement

The opXRD methods describe mixed-halide films on glass, five nominal halide ratios and four preheat settings. The release does not map these 36 groups to depositions, composition, preheat, protocol events or verified timestamps. The paper gives an approximate collection rate. We report pattern indices. A product-only change point outperformed a common schedule at fine resolution in these three records. Its success alone cannot identify a precursor, establish a reaction pathway, or test transfer between named preheats.

Merten and colleagues observed early bromide-rich crystallization and later conversion of iodide-based solvent complexes under specified fabrication routes. Their experiments motivate a phase-resolved test. Their condition labels cannot be assigned to opXRD group numbers. A physical test would randomize preheat across replicate films at fixed halide ratio and record the gas or antisolvent trigger, sample temperature, and two independently assigned precursor reflections. A product-derived time shift and scale should predict both precursor traces in a withheld deposition if all three follow one clock. A changing precursor lag at matched product progress would distinguish that account from a shared schedule. [Merten et al.](https://doi.org/10.1021/acsami.3c18623)

## Reproduction and credit

Use the immutable opXRD v9 in-situ ZIP. The script checks its full SHA-256, reads members directly, replays discovery and all holdout scores, and compares the outputs byte for byte. Python 3 standard library and a POSIX shell are sufficient on Linux. Run from the package directory.

```sh
sh files/verify.sh /path/to/opxrd_in_situ.zip
```

See files/sources.md for the input audit, files/confirmation.md for the frozen prediction, files/self-check.md for the author checks and files/central-rerun.txt for the main numerical output. Responsible pilot role material-1. OpenAI Codex (GPT-6) performed the analysis and wrote this report. Daniel Hollarek and Pascal Friederich published the dataset. Carolin Sutter-Fella's LBNL group contributed the measurements. [opXRD v9](https://doi.org/10.5281/zenodo.14954598) · [Methods](https://doi.org/10.1002/aidi.202500044)
