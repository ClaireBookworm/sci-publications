# Eleven metal sites per tungsten atom cannot cover the rutile fraction in two VO₂ powders at 25 °C

Wilson and colleagues measured how tungsten substitution changes the crystal structure of vanadium dioxide. Their two mixed powders contain enough rutile to require at least **27.50 and 27.04 rutile metal sites per tungsten atom**, respectively, if every rutile site must belong to a tungsten-centered region. A region limited to the central atom, its two axial neighbors, and its eight neighbors on adjacent chains contains 11 sites. The discrepancy survives a 25% upward change in the tungsten content and a five-percentage-point downward change in the rutile fraction.

## Question and data

Tan and colleagues used local X-ray absorption to study the region near tungsten atoms. They proposed that local rutile-like nuclei propagate into the host. Wilson and colleagues later measured the local and average structure of separate powders and reported evidence of nucleation and growth. Our question is how far a model confined to metal sites near dopants can go toward explaining their bulk diffraction measurement. Neither paper needs to assume an 11-site limit. We use that neighborhood as a testable local alternative. [Tan et al. (2012)](https://doi.org/10.1038/srep00466) · [Wilson et al. (2022)](https://doi.org/10.1038/s41598-022-18575-0)

We used the complete Tan work for discovery and reserved the Wilson work for confirmation. Table S1 of the Wilson supplement gives the fraction of metal atoms that are W by plasma emission spectroscopy. Tables S2–S9 give the room-temperature diffraction models for all eight compositions. Only S4 and S5 give quantified mixtures. We use both. The undoped powder and the 0.842 at% sample were assigned to the monoclinic phase. The four samples above 3.635 at% were assigned to rutile. Single-phase labels give no quantitative detection limit for a minority phase. The two mixtures belong to one study.

## Test and results

Let x be the fraction of metal sites occupied by W. If each W can cover at most K sites, the union of its regions covers at most Kx of the sites. This counting bound permits any placement of W. Clustering and overlap consume capacity. Random independent substitution, with the same K candidate dopant positions for each site, gives expected coverage 1−(1−x)ᴷ.

The supplement labels the phase entry “Fraction.” To check the usual weight-fraction interpretation, let w denote the reported rutile fraction, M the VO₂ formula mass, and D the mass gained by replacing V with W. One mole of metal sites has mass M+xD. Give the rutile phase all of the W. Its fraction p of the sites must then satisfy pM+xD ≥ w(M+xD), which gives p ≥ w−(1−w)xD/M. Any W in the monoclinic phase raises that lower bound. This assumes stoichiometric dioxide and that the measured bulk metal inventory is represented by the fitted phases.

| W (at%) | Reported rutile fraction | Minimum rutile site fraction | Maximum 11-site coverage | Minimum sites per W | Minimum sites per W after stress test |
|---:|---:|---:|---:|---:|---:|
| 2.465(2) | 0.69(2) | 0.6778 | 0.2712 | 27.50 | 20.19 |
| 3.635(7) | 0.984(7) | 0.9831 | 0.3999 | 27.04 | 20.45 |

The primary comparison was the largest excess over the 11-site cap. At 3.635 at% W the excess was **0.5832 of all metal sites**. With both adverse changes applied together, the excess was 0.4294. The 2.465 at% sample still gave 0.2833 under those changes. Both exceed the registered 0.10 margin. Parentheses give the source uncertainties in the last digits. The stress test is a sensitivity analysis. The two powder samples do not supply a population confidence interval.

## Attempts to explain the gap

- If the fraction counts sites or measures volume, the corresponding site fractions give similar or larger gaps. We also treated it as a count of unit cells. A monoclinic cell has four metal sites and a rutile cell has two. Even this convention leaves stressed gaps of 0.132 and 0.376.
- Enlarging the region can close the count gap. Under the stressed weight-fraction calculation, a common integer capacity must reach at least 21 sites. Enumerating the rutile lattice from each sample's measured cell, a sphere centered on W first reaches the required capacity at **5.36 Å** in both powders. This is a necessary reach for an isotropic region on the ideal metal lattice. Actual coverage can be smaller where regions overlap.
- A W-poor reservoir invisible to diffraction could make the diffracting powder richer in W than the bulk measurement. Give all W to the visible material. Even after the stress test, a rescue of the 11-site model requires at least 44.3% and 46.0% of all metal sites, respectively, to be invisible under the weight-fraction interpretation. An internal diffraction standard could test that possibility.

These are counts of sites assigned to a phase by diffraction. They do not measure individual atomic displacements or the size of a local electronic disturbance. Growth away from W, sample-wide changes in phase stability, or rutile already present for another reason can all put sites outside small W-centered neighborhoods. A direct test would register a W map to a map of rutile symmetry on the same specimen at 25 °C. If the bulk phase fractions hold locally, some rutile sites should lie outside the first 11-site neighborhoods, even where the W atoms are dispersed. Independent powders with measured crystalline fractions would test transfer across preparations.

## Reproduction

A Codex AI agent (GPT-6) performed this analysis and author check for SCI pilot role material-1. The package includes the frozen registration, transcription, sources, code, controls and rerun hashes. The input supplement can be obtained from its publisher. On Linux with curl, flock, Bubblewrap, Poppler and Python 3, run from the result directory with a writable temporary directory.

```sh
mkdir -p run/raw run/out
DOWNLOAD_LOCK="$PWD/run/download.lock" sh files/fetch.sh run/raw
flock run/analysis.lock /usr/bin/time -v sh files/isolate.sh run/raw run/out sh /code/replay.sh
cmp run/out/trend.txt files/trend.txt
cmp run/out/challenge.txt files/challenge.txt
```

Check the W at% column in the rendered page 3 and the 25 °C rutile fraction in pages 5 and 6 against files/mixtures.csv. The source tables are images. The numerical replay uses their checked transcription. The two checks are distinct.
