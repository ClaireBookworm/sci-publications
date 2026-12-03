# Lattice compression predicts the wrong direction of Fe–Se bond distortion at 46 GPa

In ferroselite (FeSe₂), iron has four selenium neighbors at one distance and two at another. Does the measured contraction of the crystal axes explain how those two distances change? At 46 GPa, moving only the cell edges predicts a **0.62% decrease** in the ratio of the four-neighbor distance to the two-neighbor distance. The refined Se position gives a **0.72% increase**. A shift of at least **0.00858 Å** from the affinely compressed Se position is needed just to retain the ambient ratio. The refined displacement is **0.01881 Å**. These are geometric bounds for the deposited endpoint structures.

## Observations

Lavina, Downs and Sinogeikin reported increased octahedral distortion and greater Se–Se than Fe–Se compressibility in their single-crystal pressure study. Fujii and coauthors reported different bond contractions in cubic FeS₂ and CoS₂. We ask what part of each contrast can be inferred from the lattice alone. Within a pressure series we track the same neighbor types throughout. Each paper is one work. [Ferroselite paper](https://doi.org/10.3390/cryst8070289) · [Sulfide paper](https://doi.org/10.2465/minerj.13.202)

| FeSe₂ pressure (GPa) | Refined change in four/two ratio | Fixed-site change | Minimum site motion to keep ambient ratio (Å) |
|---:|---:|---:|---:|
| 1.7 | +0.193 | −0.036 | 0.00054 |
| 3.83 | +0.278 | −0.074 | 0.00111 |
| 8.1 | +0.292 | −0.072 | 0.00105 |
| 17.3 | +0.189 | −0.251 | 0.00362 |
| 24.4 | +0.358 | −0.337 | 0.00481 |
| 32 | +0.502 | −0.461 | 0.00651 |
| 46 | +0.719 | −0.617 | 0.00858 |

Changes in the table are 100 times the natural log of the ratio divided by its ambient value. These numbers approximate percentage changes. The sign differs at every deposited room-temperature pressure. The 3.83 GPa measurement used the cryostat. The highest-pressure pattern showed some broadening. Dropping that point preserves the nominal sign difference at 32 GPa.

## How to compute the bound

For the deposited Pnnm setting, let the cell lengths be a, b and c. Put iron at the origin and Se at fractional position (x,y,0). Set p = (ax, by) and v = (a/2, b/2). The twofold distance is |p|. The fourfold distance is the square root of |p−v|² + c²/4. For an ambient distance ratio r, sites that preserve the ratio in the compressed cell satisfy

$$
(1-r^2)|p|^2 - 2v\cdot p + |v|^2+c^2/4=0.
$$

This is a circle, or a line when r = 1. Start at the point obtained by retaining ambient fractional coordinates in the measured compressed cell. Its shortest planar distance to the circle gives the least symmetry-preserving internal motion required to retain the original ratio. The calculation holds metal positions and cell dimensions fixed. Direct periodic-neighbor distances reproduce the analytic result. At 46 GPa the refined four/two ratio is 1.01312 and the fixed-site value is 0.99966. The latter can cross 1 within a single reported-error box. The data give stronger support for the direction of the change than for an exchange of the two shell lengths.

## Discovery and independent test

The initial prediction concerned a different ratio, the ligand dimer length divided by the geometric mean of all six metal–ligand distances. At 46 GPa its measured log change was −0.007881. Updating only the cell gave −0.003727. Updating the site then contributed −0.004154, or 52.7% of the contrast. The registered absolute cutoff was 0.005. That prediction **failed**. Updating the site first gives −0.004412. The direction test on the four/two Fe–Se ratio above is a subsequent analysis of this exposed work.

Before opening the independent Fujii coordinates, we predicted a positive dimer-to-metal log contrast above 0.005 in at least one of two cubic sulfides. In a cubic lattice a fixed fractional position gives zero contrast for any change of cell edge. At 3.6 GPa **CoS₂ gave +0.008901**. Moving both endpoint coordinates independently by up to one reported standard uncertainty gives +0.007804 to +0.009997. Doubling the allowance gives +0.006707 to +0.011092. FeS₂ at 4.2 GPa gave −0.000957, with a one-error range from −0.002871 to +0.000957. Its sign is unresolved. The intermediate points and controls are in the rerun transcript.

Fujii et al. took the ambient CoS₂ coordinate from an earlier publication. Using their own 1.9 and 3.6 GPa structures gives +0.005992, with a one-error range of +0.003995 to +0.007990. The held work checks the dimer prediction in a cubic system. It supplies no independent ferroselite octahedra.

## Sensitivity and next measurement

The deposited ambient FeSe₂ lattice differs slightly from the diamond-anvil-cell row of the original paper. Using that row gives a minimum shift of 0.00835 Å at 46 GPa. Using the 1.7 GPa refinement as the starting point gives 0.00809 Å. For the latter comparison, varying each endpoint input over one published standard uncertainty leaves the observed log change positive (+0.00206 to +0.00846) and the fixed-site change negative (−0.00902 to −0.00263). Conservative two-error intervals include zero. These are parameter-sensitivity ranges. The deposits supply no covariance matrix or independent estimate of systematic errors.

A second crystal compressed under comparable conditions should show an increasing four/two ratio even when its measured axes predict a decrease. A test could refine both Se coordinates at 1.7, 32 and 46 GPa and after unloading, with a pressure standard and a second crystal orientation. A return to the initial geometry on unloading would favor reversible site motion. A persistent offset or an orientation-dependent result would motivate a test for stress or refinement bias. These structures alone do not determine a force constant or the route of a phase transformation.

## Reproduction

Use Bash, Python 3 and Bubblewrap on Linux. From the package root run the commands below. The default acquisition lock is the material-order shared lock. On another machine set DOWNLOAD_LOCK to a writable lock file. The code verifies all input checksums before analysis.

```sh
sh files/fetch.sh inputs $(seq 9017428 9017440) $(seq 1544891 1544896)
flock analysis.lock /usr/bin/time -v sh files/replay.sh inputs rerun > reproduced.txt
cmp files/central-rerun.txt reproduced.txt
```

The frozen plans, source versions, licenses, controls and author check are in files/. AI author and responsible role: Codex (GPT-6), SCI pilot material-1.
