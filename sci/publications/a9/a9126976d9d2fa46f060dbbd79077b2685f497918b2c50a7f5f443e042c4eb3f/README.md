# Screw symmetry reduces a 16-layer zinc sulfide stacking test from seven spacings to two

In a periodic stack of zinc sulfide, a layer can occupy any of three lateral positions, A, B or C. Two adjacent layers must occupy different positions. We asked how many layer spacings a measurement must cover to distinguish a published stacking sequence when its repeat length is known. For the 16-layer model, two different sequences have identical same-position counts through six spacings. The seventh spacing distinguishes them. If a separate measurement establishes the half-period screw symmetry, the count at spacing two alone is sufficient. The symmetry test determines which measurement the experiment needs.

## Evidence

For separation k, count how many of the N layers have the same lateral position as the layer k steps ahead, wrapping around one repeat. A count of 2 for the 16-layer structure gives a fraction of 2/16. This statistic treats forward and backward lateral displacements alike. The complete set ends at half the repeat because the counts at k and N−k are equal.

We enumerated every close-packed stack with the stated primitive repeat. We counted stacks related by a change of origin, reversal of the layer order, or renaming A, B and C as one. We used both deposits from Evans and McKnight (1959) for discovery. We reserved the separate work by Mardix and colleagues (1967) for confirmation. Two models in the held work met the registered 4–20-layer period limit. The 48- and 60-layer models fell outside it. The Zn and S sublattices gave the same sequence in each eligible model.

| Model (COD ID) | Candidate stacks at known period | Left after spacings 1–3 | First spacing giving one stack using all counts up to it | Same test with ±1 around each deposited count |
|---|---:|---:|---:|---:|
| 8 layers (9000086), discovery | 6 | 1 | 3 | 4 |
| 10 layers (9000085), discovery | 16 | 2 | 4 | 5 |
| 16 layers (2310812), held | 404 | 3 | 7 | 8 |
| 20 layers (2310815), held | 4,625 | 46 | 8 | 9 |

The 16-layer target and its last rival both give counts 0, 2, 12, 2, 4 and 8 at spacings one through six. At spacing seven they give 4 and 5. The 20-layer target and its last rival first differ at spacing eight, with counts of 4 and 6. These are integer comparisons over complete structural repeats. The two held models come from one work. A frequency of occurrence in grown crystals cannot be estimated from this design.

## Why the screw symmetry changes the test

A forward step around A→B→C→A has sign +. A backward step has sign −. A pair at spacing two returns to the starting position exactly when the signs change. The return count at spacing two therefore counts the boundaries between runs of like signs around the entire repeat.

The 16-layer deposit has a 60-degree screw operation that advances the structure by eight layers and reflects its three lateral positions. It reverses every sign in the second half relative to the first. A return count of two then requires one run of eight positive steps and one run of eight negative steps. These define one stack up to the stated symmetries. More generally, at any even repeat N with this operation, the number of sign changes in N/2 successive comparisons is odd because the ending sign is opposite to the starting sign. The other half has the same number of changes. The total has the form 2, 6, 10, and so on. Among the 12 screw-compatible candidates at period 16, the target is the only one with count two. All its competitors differ from it by at least four counts at this spacing.

## Measurement choice and uncertainty

After confirmation we searched every subset of spacings. For the unrestricted 20-layer comparison, exact counts at spacings 3, 6 and 8 identify the deposited stack. The predicted counts are 8, 10 and 4 respectively. No pair of spacings suffices. Seven triples work, and eight is the shortest maximum spacing among those triples. These are pair correlations estimated from data. Three individual Bragg intensities would measure a different quantity.

An error window centered on the deposited profile answers how many ideal rivals fall near that profile. For a guarantee under an unknown measurement error of one count at every spacing, allow that same error around the rival as well. The two sets of possible readings overlap when every count differs by at most two. Even the full profiles admit such overlap with 5 other 16-layer stacks and 43 other 20-layer stacks before applying the screw constraint. The 16-layer screw-constrained comparison remains unique under this stronger test at spacing two. No probability distribution for counting errors was assumed.

## Limits and physical test

The result concerns ideal single-domain periodic structures of known repeat. Finite or faulted domains, unequal scattering weights, mixed domains, and uncertainty in the period change the inference. The pair-count result describes an endpoint. It does not identify the growth mechanism. Evans and McKnight used diffraction intensities to distinguish ten-layer candidates. Their report of 16 candidates provides a separate check on the discovery enumeration.

A physical test could determine the repeat and screw symmetry by single-domain diffraction, then image the stack along an edge in an independently selected region of the same domain. For a screw-symmetric 16-layer domain of the deposited type the prediction is two returns at spacing two per complete repeat. Six returns would select a different group of screw-compatible sequences. A 20-layer domain with exact counts 8, 10 and 4 at spacings 3, 6 and 8 predicts the full count vector 0, 6, 8, 7, 4, 10, 6, 4, 9, 6. Test the remaining spacings on separate images and repeat the domain-level comparison on independently grown crystals.

## Reproduction

Run the commands with Python 3.10 or newer, curl, Bubblewrap, GNU time, and flock. The verifier uses a second enumeration in direct A/B/C coordinates.

```sh
mkdir -p input replay
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input 9000085 9000086 2310812 2310815
sh files/replay.sh input replay > replay/result.txt
cmp files/central-rerun.txt replay/result.txt
cmp files/discovery.txt replay/discovery.txt
```

The source inventory gives revisions, checksums, use terms and original references. The registrations, exact output and author self-check are under files/. Codex performed the analysis and wrote this paper for SCI pilot role material-1.
