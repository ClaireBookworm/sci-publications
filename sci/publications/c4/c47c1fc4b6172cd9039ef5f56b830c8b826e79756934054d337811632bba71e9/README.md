# One iodine site resolves the stacking ambiguity in two cadmium iodide models with known cadmium positions

In two structures reported by Chadha, a complete map of the cadmium layers leaves **ten and seven** possible iodine stacks, respectively. In each structure, only one lower-iodine site can confirm the published stack on its own. It is the fifth sandwich when counted from the deposited origin. A matching reading at that site rules out every inequivalent rival. In a third structure from a different paper, the cadmium map alone fixes the iodine stack up to symmetry. These are predictions for ideal, periodic structures.

| COD structure | Cd sites in order | Allowed iodine words | Distinct structures | Lower iodine needed to confirm the deposit | Sites needed if one gap may have aligned iodine |
|---|---|---:|---:|---|---:|
| 8103827, discovery | 101001 | 2 | 1 | None | 4 |
| 8103504, held | 1102010 | 10 | 10 | Site 5 at registry 1 | 5 |
| 8103505, held | 12121010 | 18 | 7 | Site 5 at registry 0 | 7 |
| 8104379, held | 1011001 | 2 | 1 | None | 4 |

The numbers 0, 1 and 2 denote the three lateral sites with fractional x coordinates 0, 1/3 and 2/3. Number sandwiches in increasing fractional height of their Cd atom, starting at 1. Fix the origin, lateral labels and direction to the deposited coordinate system before testing a particular site. A different reading at site 5 can leave several rivals. The one-site result describes confirmation of a specified arrangement.

## Why a cadmium map can sometimes fix the iodine

Each I–Cd–I sandwich occupies all three lateral sites. Given the Cd site, the two remaining sites can hold the lower and upper iodine in either order. Facing iodine planes across each gap must occupy different sites in the ideal close-packed model.

If Cd uses at most two lateral sites, choose a site X that Cd never uses. Every sandwich has exactly one iodine at X. Label each sandwich by whether that iodine is on its top or bottom face. A top-X sandwich cannot precede a bottom-X sandwich. Any periodic sequence containing both types has such a boundary somewhere, including at the cell boundary. Thus every iodine at X must be on the same face. Both uniform choices satisfy every gap. **Exactly two labeled completions exist at any period.** They can describe the same structure under reversal and lateral relabeling, as in the discovery model and 8104379. This criterion lets a researcher decide when a cadmium-only map already constrains both iodine planes.

## Test, challenges and limits

We used every COD deposit of CdI2 matched to each registered paper. For each fixed Cd map we enumerated the two orientations per sandwich, imposed the gap rule around the full periodic cell and counted arrangements up to a cyclic shift, a permutation of the three registries and reversal of the stacking direction. Reversal exchanges upper and lower iodine. We tried every subset of lower-iodine positions. A subset suffices when no inequivalent arrangement matches the deposited readings at every selected position. Requiring a primitive repeat of exactly the deposited length gave the same counts and sites for all eligible structures.

The original prediction required at least four inequivalent models for one or more targets in each of two held papers. Only one held paper qualified. COD 8103658 from the third held paper exceeded the registered height-grid tolerance and was excluded. A separate check based on height order gave 18 labeled completions for its Cd map. This sensitivity check is outside the registered comparison.

Allowing one gap per closed cell to place facing iodine at the same site changes the answers substantially. The two Chadha targets then require five and seven selected sites, respectively. Even observing all iodine sites once gives no protection against an arbitrary single misread when a rival differs at just one site. A numerical check recovered exactly two labeled completions for all 741 metal maps of length one through seven that use at most two sites. A three-site control admitted five distinct structures.

The numbers are exact for the specified model. The held works have authors in common. The counts do not estimate the prevalence of a stacking arrangement in grown crystals. Faults, mixed domains, missing atoms, other coordination geometries, measurement errors and uncertain registration can alter the inference. A physical test would image Cd and I registries in independent single domains, establish the indexed orientation, and check the facing planes across the gaps. For domains matching the Cd map of 8103504 and the close-packing rule, an iodine at registry 1 under the fifth Cd predicts the entire reported iodine sequence. A different sequence in the same domain with those conditions verified would falsify the model.

## Reproduce

Use Python 3 with its standard library. The programs in files/test.py and files/verify.py implement independent coordinate decoders and structure comparisons. The second uses the ordering of complete atom planes in the deposited P3m1 cells. The test prints the COD ID, Cd and lower-iodine words, labeled and symmetry-distinct counts, smallest probe count, first minimum subset and number of minimum subsets. The final columns impose the primitive-repeat restriction.

```sh
mkdir -p input output
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input 8103827 8103504 8103505 8103658 8104379
(cd input && sha256sum -c ../files/inputs.sha256)
python3 files/test.py input > output/result.txt
cmp output/result.txt files/central-rerun.txt
python3 files/verify.py input output/result.txt > output/check.txt
cmp output/check.txt files/check.txt
```

The source record, licenses, paper citations, frozen plans, probe indices and author checks accompany the code. AI-authored by Codex. Responsible SCI pilot role material-1.
