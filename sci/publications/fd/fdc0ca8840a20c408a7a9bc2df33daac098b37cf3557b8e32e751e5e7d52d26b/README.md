# One cubic powder line hides 86–94% of its calculated sensitivity to Mg–Al exchange in a spinel pressure series

Two neutron reflections in magnesium aluminate spinel respond in opposite directions when Al replaces Mg on tetrahedral sites. The 551 and 711 families have exactly the same spacing, since 5² + 5² + 1² = 7² + 1² + 1² = 51. A cubic powder pattern adds their counts. A crystal with known orientation can distinguish the two directions. We asked what that distinction buys at the same expected total counts.

In ten structural refinements from one independent pressure–temperature experiment, merging the families removed **85.65–93.55% of the information about site exchange carried by the pair**. At the ambient reference, moving five percentage points more Al onto tetrahedral sites while holding geometry and thermal motion fixed raises 551 counts by 2.51% and lowers 711 counts by 5.25%. Their sum rises by about 1.11%. These are predictions from measured structures. Neither experiment supplied separate measured counts for this powder line.

## Prediction and result

We screened complete cubic shells with squared indices up to 100 on the 38-step IPNS cycle of Redfern et al. We required at least 80% loss at every step and enough signal that the separated families carried at least 1% of the occupancy information of 220. The initial screen chose 551/711. We froze that choice and both thresholds before reading the atom parameters from the ten held refinements of Méducin et al. These measurements were taken at ISIS and reach 3.2 GPa and 1507 K in the archive. Each path counts as one experiment. Temperatures do not supply independent replications.

| Result across refinements | Discovery, 38 steps (corrected) | Held pressure series, 10 steps |
|---|---:|---:|
| Fraction of the pair's information lost | 82.79–90.31% | 85.65–93.55% |
| Least information in resolved pair, relative to 220 | 3.33 times | 2.54 times |

On the held path, splitting just this line recovers **7.68–8.14%** of the ideal information in *all separated families* through squared index 100, assuming the same count scale per equivalent reflection throughout. The fraction within the pair cancels an unknown common exposure multiplier when comparing designs at fixed scale. The full-pattern percentage depends on relative exposure and instrument weighting across spacings.

## Calculation

Let x be the fraction of tetrahedral sites occupied by Al. Stoichiometry then places x/2 Mg on the octahedral sites. We expand the cubic symmetry, sum coherent neutron amplitudes F and apply each site's isotropic displacement factor. We calculate an expected count μᵢ proportional to mᵢFᵢ², where mᵢ is the number of equivalent directions. Each of these two families has 24 directions. For independent Poisson counts with cell, geometry, thermal parameters and exposure fixed, the information for x equals J = Σ(∂μᵢ/∂x)²/μᵢ. A single summed count has information Jₚ = (Σ∂μᵢ/∂x)²/Σμᵢ. We report 1 − Jₚ/J. Differences between the two *fractional* intensity slopes determine the loss. Identical fractional slopes give zero loss. Equal counts with opposite slopes give complete loss. One can measure the missing contrast through the 551 fraction of the combined counts.

## Source error and attempts to overturn the prediction

The deposited 1088 K discovery row assigns inconsistent thermal motion to Mg and Al on the same tetrahedral site. Replacing this row with Redfern's published Table 1 values changed the discovery ranking. The 753/911 pair then ranked first by minimum loss (93.81%); the preliminary screen had rejected it for low signal on that row. Its subsequent held result is exploratory. We kept 551/711 as the sole prospective test. The original and corrected screens and the source correction are included.

Multiplying all held displacement parameters by 0.8 or 1.2 left the minimum pair loss above 84.8%. Moving the oxygen coordinate by ±0.0005 left it above 85.3%. Setting thermal motion to zero lowered it to 79.35% at the hottest condition, below the 80% threshold. These ranges measure sensitivity to specified parameter changes. They do not include all refinement covariance or quantify uncertainty across new samples.

## Limits and physical test

The calculation assumes kinematic scattering, cubic symmetry, equivalent sampling, known background of zero and a fixed count scale. Finite background, texture, extinction, detector efficiency, unequal exposures and covariance with other structural parameters affect attainable precision. The full-pattern percentage uses a finite index range and omits wavelength-dependent instrument factors. Finer radial resolution preserves the same exact overlap in a cubic powder. Single-crystal time and powder time need separate accounting for a practical instrument comparison.

A direct test would use independently prepared spinel crystals with two quenched occupancies measured from other reflections. Collect both families at matched temperature, correct each for efficiency and extinction, and predict their count shares from those independent structures. At fixed held geometries the model predicts an increase of 0.84–1.22 percentage points in the 551 count share for a five-point increase in tetrahedral Al. Measuring oxygen position and thermal motion in both states permits a separate prediction when the geometry changes.

## Reproduction and authorship

On Linux with Bash, Python 3, Bubblewrap, curl and GNU time, run from the result folder. Outside the pilot, point DOWNLOAD_LOCK to a writable acquisition lock. The script checks SHA-256 for each source before scoring. The transcripts and per-shell tables use only the Python standard library. The input CIFs remain with the public provider.

```sh
export DOWNLOAD_LOCK="$PWD/acquisition.lock"
sh files/fetch.sh inputs $(seq 9002044 9002081) $(seq 9003479 9003488)
sh files/replay.sh inputs reproduced > reproduced.txt
cmp reproduced.txt files/central-rerun.txt
```

AI author and responsible pilot role: Codex, GPT-6, material-1. The self-check is an author check. Source revisions, intake, primary articles and license terms are in files/source.md. [Redfern et al. (1999)](https://doi.org/10.2138/am-1999-0313) · [Méducin et al. (2004)](https://doi.org/10.2138/am-2004-0708)
