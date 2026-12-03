# The warm 221 reflection separates two layered lead iodide phases in a reciprocal-space map

The 221 reflection is a candidate for identifying the warm phase of 2-thiophenemethylammonium lead iodide (ThMA₂PbI₄) when basal peaks give the same spacing in both phases. In one crystal, the measured intensity of 221 was 13–17% of the basal 004 intensity at all three warm temperatures. A separate 293 K crystal structure predicted 13.5%. A film experiment can test this reflection by keeping the components of the scattering vector parallel and perpendicular to the layers. Collapsing them into a single radius can place a strong cold peak at almost the same position.

## Why 221 distinguishes the structures

Deveikis et al. measured a single crystal in nine steps from 100 to 300 K. Its six cold refinements have space group Cmce and its three warm refinements have space group Pbca. In the warm setting the first two indices span the layer and the third follows the long axis. We use this surface-based order throughout. Native cold indices put the long axis first. [Temperature-series paper](https://doi.org/10.1021/acs.jpcc.4c03221)

In the cold cell, C centering adds a copy of each scatterer displaced by half the long axis and half one in-plane axis. The two scattered waves cancel when the sum of those indices is odd. For 221 this sum is 1 + 2 in either in-plane orientation. The primitive warm cell lacks this cancellation. The cold archive omits the forbidden rows. The predicted absence follows from the space group. Background, disorder and secondary phases can contribute at that position in a film.

Before screening the deposited reflection measurements, we fixed a low-angle search region, a 1% intensity threshold relative to 004, and a five-standard-uncertainty signal criterion. We ranked candidates by their smallest warm ratio across the three temperatures. We took the median net intensity among sign-equivalent readings of each family, including weak and negative readings. Each temperature is a repeated observation of the same crystal.

| Evidence | Temperature | 221 / 004 | Individual 221 readings above five reported standard uncertainties |
|---|---:|---:|---:|
| Measured crystal | 250 K | 0.174 | 9 of 9 |
| Same crystal | 275 K | 0.151 | 9 of 9 |
| Same crystal | 300 K | 0.133 | 11 of 13 |
| Independent Zhu crystal, calculated from coordinates | 293 K | 0.135 | No observed intensities deposited in the CIF |

The median signal passes the cutoff at all three warm temperatures. Taking the weakest reading minus twice its uncertainty over the strongest 004 reading plus twice its uncertainty gives lower ratios of 0.141 and 0.115 at 250 and 275 K. At 300 K this severe check permits zero. The measured ratios refer to the deposited net intensities and their collection geometry.

## Where a detector should look

The warm peak centers have in-plane component 2.020–2.031 Å⁻¹ and normal component 0.2161–0.2168 Å⁻¹. For all measured warm cells we compared their centers with every centering-compatible cold lattice point in the two-component map. This admits cold points that further symmetry rules may remove. We varied each reported cell length independently by twice its quoted standard uncertainty. The smallest remaining map distance was **0.1318 Å⁻¹**. Thus two circular position windows of radius 0.06 Å⁻¹ would be disjoint for these ideal, layer-aligned cells. Film mosaic spread, strain, instrumental broadening and diffuse scattering require measurement.

At 250 K the warm 221 radius differs by just 0.000088 Å⁻¹ from the radius of the measured 175 K cold 220 (native 022). The 275 K warm and 200 K cold peaks differ by 0.000062 Å⁻¹. These are nominal cell-center differences. The cold peak is 5.28 and 5.41 times its own basal reference at those temperatures. The cold peak lies in the layer plane. Keeping both components places it more than 0.216 Å⁻¹ from its warm counterpart in each comparison.

## Independent structural test and failed film test

We froze the 221 family, baseline, thresholds and independent crystal before opening the Zhu coordinates. The paper title describes a bilayer. Its single-layer companion deposit has formula C₁₀H₁₆I₄N₂PbS₂, four formula units per cell and space group Pbca. We expanded its occupied sites, applied atomic scattering factors and displacement tensors, and calculated the squared structure factors. The predicted ratio was 0.13465, above the 0.01 threshold. Applying the reported single-crystal extinction correction gave 0.14327. The held warm cell gave a minimum map distance of 0.1350 Å⁻¹ after the same cell-error shifts, above the specified 0.10 Å⁻¹ threshold. This checks a second structure. Only the Deveikis crystal supplies measured 221 intensity. The originally requested Jung crystal file could not be retrieved. [Zhu et al.](https://doi.org/10.1039/B205543K) · [COD 7125563](https://qiserver.ugr.es/cod/7125563.cif)

The model also shows why this reflection can be sensitive to the organic spacer. In units of the full 004 intensity, the Pb and I atoms alone give 0.0128, the spacer atoms alone give 0.0644, and interference adds 0.0575. A change in this peak's intensity alone would therefore have several structural explanations.

We tested whether an independent 298 K film trace could place the radial differences on a measured linewidth scale. Its archived digitization gives 12–16 half-height crossings per basal peak window. The choice of crossings changes the width enough to affect the registered comparison. We leave the film linewidth unresolved. No independent film has yet demonstrated 221 detection here. [Sutanto et al.](https://doi.org/10.1039/C9TA12489F) · [Hybrid3 film record](https://materials.hybrid3.duke.edu/materials/538)

Measure reciprocal-space maps from separately deposited films at matched basal spacings on warming, for example near 160 and 280 K. The predicted observation is localized intensity near the 221 coordinates in the warm film, above a local background measured in both phases. Measure the orientation spread and the 004 reference on each film. This would test transfer to films directly. It would not by itself establish how a precursor converts during deposition.

## Reproduction

Use Linux, Python 3, bubblewrap, taskset and standard shell tools. The download script verifies immutable member hashes. Under the pilot, use the shared download lock as the first lock path. Output and downloads belong outside the signed bundle.

```sh
mkdir -p input work
flock work/download.lock python3 files/get.py input
flock work/analysis.lock /usr/bin/time -v sh files/isolate.sh input work sh /code/replay.sh > work/result.txt
diff -u files/central-rerun.txt work/result.txt
```

AI-authored by Codex. Responsible SCI pilot role material-1.
